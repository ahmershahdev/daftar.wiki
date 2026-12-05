# Security architecture

| Threat | Control | Where |
| --- | --- | --- |
| Password cracking | Argon2id hasher first, 12-character minimum, three character types or a 16+ character passphrase, common-password check | `config/settings/base.py`, `accounts/validators.py` |
| Account takeover | TOTP two-factor (RFC 6238, ±1 step, replay blocked by `last_step`), required for staff; 10 hashed single-use recovery codes; 5 attempts then a fresh sign-in | `accounts/totp.py`, `accounts/middleware.py` |
| Password reset abuse | Random 6-digit code from `secrets`, stored as a salted HMAC, 10-minute expiry, single use, 5 guesses, earlier codes invalidated; same answer for unknown addresses; 3 requests per address per 15 minutes | `accounts/codes.py`, `accounts/views.py` |
| Stolen sessions | Every session is a `UserSession` row: listed on `/accounts/security/`, revocable by the user or an admin; 30-minute idle and 8-hour absolute timeouts; a password change or deactivation ends the other sessions | `accounts/sessions.py`, `accounts/signals.py` |
| Duplicate identities | Unique email ignoring case, enforced by a partial unique index on `lower(email)` | `accounts/migrations/0001_initial.py` |
| Unnoticed changes | Email alerts for new-device sign-ins, password, two-factor and permission changes; a hash-chained `AuditEvent` table that a trigger makes append-only; `verify_audit_log` recomputes the chain | `accounts/alerts.py`, `accounts/audit.py` |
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
| Hostile documents | PDF and OCR parsing runs in a child process with a timeout, a minimal environment (no database URL or keys) and, on Linux, memory, CPU, file-size and process limits; the worker container also has memory and PID limits | `notices/sandbox.py`, `compose.yaml` |
| SSRF (server-side request forgery) | Link fetching accepts only http(s) without credentials; `PinnedBackend` resolves DNS itself, rejects any private, loopback, link-local or reserved address (IPv4-mapped IPv6 included) and connects to the checked IP so DNS rebinding cannot redirect it; redirects are followed by hand and every hop is re-checked; proxy variables are ignored; size and content type are capped | `security/safe_http.py`, `core/tests/test_ssrf.py` |
| Unsafe downloads | Originals are served as attachments with `Content-Security-Policy: sandbox` | `notices/views.py` |
| Duplicate background work | Tasks claim a job with a conditional UPDATE, so two workers cannot process the same notice at once | `notices/tasks.py` |
| Spoofed client IPs | `X-Forwarded-For` trusted only for `TRUSTED_PROXY_COUNT` hops | `security/net.py` |
| Browser features | Permissions-Policy denies camera, microphone, geolocation, payment, USB and topics | `security/headers.py` |
| Container | Non-root user, read-only filesystem, all capabilities dropped, `no-new-privileges` | `Dockerfile`, `compose.yaml` |
| Leaked secrets | No keys in the repository, `.env` ignored, keys generated at run time in tests and CI; GitHub secret scanning with push protection; gitleaks over the full history | `.github/workflows/security.yml` |
| Vulnerable dependencies | Locked with uv; Dependabot for Python, Actions and Docker; pip-audit, Bandit, CodeQL and Trivy on every pull request and weekly | `.github/dependabot.yml`, `.github/workflows/security.yml` |

## Notes on scope

- Daftar uses PostgreSQL through psycopg. `mysqli` is a PHP extension and does not apply; the equivalent protection
  is parameter binding, which the ORM always uses.
- `GZipMiddleware` is deliberately off: compressing pages that contain CSRF tokens enables BREACH. Static files are
  pre-compressed (gzip and Brotli) by WhiteNoise, and HTML compression belongs to the TLS-terminating proxy.
- PDF names hidden inside compressed object streams are not visible to the regex scan; ClamAV parses those.

## Rotating the encryption key

1. Generate a key: `python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"`.
2. Prepend it to `FIELD_ENCRYPTION_KEYS` and deploy.
3. Run `manage.py rotate_keys` to re-encrypt every encrypted column with the new key, then remove the old key.

See [docs/operations.md](https://github.com/ahmershahdev/daftar/blob/main/docs/operations.md) for the other keys,
database roles and backups.

## Testing

`apps/core/tests/test_security.py` covers headers, nonce rotation, CSRF enforcement, rate limiting, every upload
rejection path and encryption tampering. `apps/notices/tests/test_services.py` runs six concurrent ingests of the
same file and asserts exactly one row. `apps/core/tests/test_ssrf.py` tries encoded, IPv6 and metadata addresses and
DNS rebinding; `apps/notices/tests/test_sandbox.py` covers broken and hanging documents; `apps/accounts/tests/` covers
reset codes, session revocation, two-factor and the audit chain; `apps/notices/tests/test_access.py` checks that drafts
never leak and restricted routes refuse anonymous and unprivileged users.
