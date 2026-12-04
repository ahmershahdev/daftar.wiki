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

## Request path

`SecurityMiddleware → SecurityHeaders → CSP → WhiteNoise → Session → Locale → Common → CSRF → Auth → Messages →
Clickjacking → HTMX → RateLimit → view`
