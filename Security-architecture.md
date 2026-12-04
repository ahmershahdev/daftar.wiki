# Security architecture

| Threat | Control | Where |
| --- | --- | --- |
| Password cracking | Argon2id hasher first, 12-character minimum, common-password check | `config/settings/base.py` |
| Credential stuffing | 5 sign-in attempts per 5 minutes per IP, on both sign-in and admin | `RATE_LIMITS`, `LoginView` |
| CSRF | Django CSRF middleware; HttpOnly, SameSite=Lax, `__Host-` cookie in production; HTMX sends `X-CSRFToken` | `base.html` |
| XSS | CSP `script-src 'self' 'nonce-…' 'strict-dynamic'`, `style-src 'self' 'nonce-…'`, `object-src 'none'`, `base-uri 'none'`; autoescaping; JSON-LD escaped | `SECURE_CSP`, `seo.py` |
| Clickjacking | `X-Frame-Options: DENY`, `frame-ancestors 'none'` | settings |
| SQL injection | ORM only; raw SQL must use parameters; ruff `S608` | `pyproject.toml` |
| Malicious uploads | Size limit, extension allow-list, magic bytes must match the extension, PDF JavaScript/Launch/embedded-file scan, image verify and decompression-bomb limit, ClamAV over INSTREAM, failing closed in production | `security/uploads.py`, `security/clamav.py` |
| Metadata leaks | `strip_image_metadata` re-encodes images without EXIF/GPS for derived copies such as thumbnails. Archived originals are never altered, because their SHA-256 must match the issued file. | `security/uploads.py` |
| Race conditions | Unique constraint and `IntegrityError` recovery make ingest idempotent; edits use a compare-and-swap on `version`; rate counters use atomic `add`/`incr` | `notices/services.py`, `security/ratelimit.py` |
| Data at rest | `EncryptedTextField` (Fernet: AES-128-CBC + HMAC-SHA256) with `MultiFernet` key rotation | `security/fields.py`, `security/crypto.py` |
| Transport | HTTPS redirect, HSTS one year with preload, secure cookies | `config/settings/prod.py` |
| SSRF (server-side request forgery) | Link fetching accepts only http(s) without credentials; `PinnedBackend` resolves DNS itself, rejects any private, loopback, link-local or reserved address (IPv4-mapped IPv6 included) and connects to the checked IP so DNS rebinding cannot redirect it; redirects are followed by hand and every hop is re-checked; size and content type are capped | `security/safe_http.py` |
| Unsafe downloads | Originals are served as attachments with `Content-Security-Policy: sandbox` | `notices/views.py` |
| Duplicate background work | Tasks claim a job with a conditional UPDATE, so two workers cannot process the same notice at once | `notices/tasks.py` |
| Spoofed client IPs | `X-Forwarded-For` trusted only for `TRUSTED_PROXY_COUNT` hops | `security/net.py` |
| Browser features | Permissions-Policy denies camera, microphone, geolocation, payment, USB and topics | `security/headers.py` |
| Container | Non-root user, read-only filesystem, all capabilities dropped, `no-new-privileges` | `Dockerfile`, `compose.yaml` |

## Notes on scope

- Daftar uses PostgreSQL through psycopg. `mysqli` is a PHP extension and does not apply; the equivalent protection
  is parameter binding, which the ORM always uses.
- `GZipMiddleware` is deliberately off: compressing pages that contain CSRF tokens enables BREACH. Static files are
  pre-compressed (gzip and Brotli) by WhiteNoise, and HTML compression belongs to the TLS-terminating proxy.
- PDF names hidden inside compressed object streams are not visible to the regex scan; ClamAV parses those.

## Rotating the encryption key

1. Generate a key: `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`.
2. Prepend it to `FIELD_ENCRYPTION_KEYS` and deploy.
3. Re-save encrypted rows (they are written with the newest key), then remove the old key.

## Testing

`apps/core/tests/test_security.py` covers headers, nonce rotation, CSRF enforcement, rate limiting, every upload
rejection path and encryption tampering. `apps/notices/tests/test_services.py` runs six concurrent ingests of the
same file and asserts exactly one row.
