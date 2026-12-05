# Deployment

1. Run `uv run python scripts/make_env.py` to create `.env` with fresh secrets, then fill in the rest (hosts, Resend, Google).
2. `docker compose --profile full up -d --build`
3. `docker compose exec web python manage.py migrate` (as the database owner role; see below)
4. Put a TLS-terminating reverse proxy (Caddy, nginx) in front, forwarding `X-Forwarded-Proto` and
   `X-Forwarded-For`, and set `TRUSTED_PROXY_COUNT=1`.
5. Run `python manage.py check --deploy` and fix anything it reports.

## Checklist

- [ ] `DJANGO_ADMIN_URL` changed from the default
- [ ] HSTS preload submitted once HTTPS is stable on every subdomain
- [ ] ClamAV signatures updating (the official image runs `freshclam`)
- [ ] Separate owner and application database roles, so the app cannot disable the append-only triggers
- [ ] `DJANGO_ADMINS` set, so permission changes are emailed
- [ ] Every staff account has two-factor set up
- [ ] `verify_audit_log` scheduled weekly
- [ ] Backups of the database and the `media` volume, with a tested restore

Database roles, encrypted backups and key rotation are described step by step in
[docs/operations.md](https://github.com/ahmershahdev/daftar/blob/main/docs/operations.md).
