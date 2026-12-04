# Architecture

Daftar is a server-rendered Django monolith. HTMX adds partial updates where they help; there is no SPA and no build
step for front-end assets.

```
config/settings/   base → dev, test, prod (12-factor, configured by environment variables)
apps/core/         pages, SEO, sitemap, error views, context processors
apps/core/security request-level and data-level protections
apps/notices/      domain models, services, admin
templates/         base.html + partials; each page extends base and sets a Meta
static/            one stylesheet, one ES module, self-hosted fonts
```

## Principles

- **Services hold the rules.** Views and the admin call `apps.notices.services` (`ingest`, `update_notice`) so
  deduplication and concurrency are handled in one place.
- **The database enforces invariants.** Unique SHA-256, unique issuer slug per country, a notice cannot amend itself,
  a holiday cannot end before it starts.
- **Files are content-addressed.** Documents are stored at `documents/<sha[:2]>/<sha>.<ext>`; the uploaded name never
  reaches the filesystem.
- **Fragments are cached, pages are not.** Each page carries a CSP nonce and a CSRF token, so caching whole HTML
  responses would reuse them. Only the sitemap is cached whole.
- **Settings fail loudly.** A missing secret raises `ImproperlyConfigured` at start-up instead of falling back.

## Ingest pipeline

1. A reviewer submits a link or a file on `/desk/new/`.
2. Links are fetched by `safe_http.fetch` (SSRF-safe). Files and fetched links both pass `SafeUploadValidator`.
3. `services.ingest` hashes the file and stores it once; a duplicate returns the existing record.
4. After the transaction commits, two tasks are queued:
   - `archive_notice`: Save Page Now with keys, otherwise the newest existing capture (availability API, then CDX).
   - `extract_text`: embedded PDF text with pdfium; pages with little text go to Tesseract OCR (`eng+urd+ara`).
5. The notice page polls its status with HTMX every 2 seconds until both jobs finish.

Tasks use Django's tasks framework. Development runs them inline; production uses `django-tasks-db` and the
`worker` service (`manage.py db_worker`).

## Request path

`SecurityMiddleware → SecurityHeaders → CSP → WhiteNoise → Session → Locale → Common → CSRF → Auth → Messages →
Clickjacking → HTMX → RateLimit → view`
