# Deployment

1. Copy `.env.example` to `.env` and fill it in. Generate `DJANGO_SECRET_KEY` and `FIELD_ENCRYPTION_KEYS` freshly.
2. `docker compose --profile full up -d --build`
3. `docker compose exec web python manage.py migrate`
4. Put a TLS-terminating reverse proxy (Caddy, nginx) in front, forwarding `X-Forwarded-Proto` and
   `X-Forwarded-For`, and set `TRUSTED_PROXY_COUNT=1`.
5. Run `python manage.py check --deploy` and fix anything it reports.

## Checklist

- [ ] `DJANGO_ADMIN_URL` changed from the default
- [ ] HSTS preload submitted once HTTPS is stable on every subdomain
- [ ] ClamAV signatures updating (the official image runs `freshclam`)
- [ ] Postgres user owns only the `daftar` database
- [ ] Backups of the database and the `media` volume, with a tested restore
