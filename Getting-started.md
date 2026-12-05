# Getting started

You need Python 3.14, [uv](https://docs.astral.sh/uv/) and Docker.

```sh
git clone https://github.com/ahmershahdev/daftar.git && cd daftar
uv sync
uv run python scripts/make_env.py   # creates .env with fresh secrets, including the database password
docker compose up -d db redis
uv run python manage.py migrate
uv run python manage.py seed_issuers
uv run python manage.py createsuperuser
uv run python manage.py runserver
```

- Site: http://localhost:8000
- Admin: http://localhost:8000/admin/ (set `DJANGO_ADMIN_URL` to move it in production)

`config.settings.dev` is the default. It reads `.env` (and refuses to start without one), uses an in-memory cache
and turns off the ClamAV requirement. Without `RESEND_API_KEY`, emails such as password-reset codes are printed in
the terminal. Staff accounts are asked to set up two-factor on first sign-in; set
`TWO_FACTOR_REQUIRED_FOR_STAFF=false` in `.env` to skip that locally. To scan uploads locally: `docker compose --profile full up -d clamav`.

## Checks

```sh
uv run pytest
uv run ruff check . && uv run ruff format --check .
uv run python manage.py makemigrations --check --dry-run
```
