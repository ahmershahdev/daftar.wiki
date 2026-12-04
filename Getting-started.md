# Getting started

You need Python 3.14, [uv](https://docs.astral.sh/uv/) and Docker.

```sh
git clone https://github.com/ahmershahdev/daftar.git && cd daftar
docker compose up -d db redis
uv sync
uv run python manage.py migrate
uv run python manage.py seed_issuers
uv run python manage.py createsuperuser
uv run python manage.py runserver
```

- Site: http://localhost:8000
- Admin: http://localhost:8000/admin/ (set `DJANGO_ADMIN_URL` to move it in production)

`config.settings.dev` is the default. It uses an in-memory cache, turns off the ClamAV requirement and sets a
throwaway field-encryption key. To scan uploads locally: `docker compose --profile full up -d clamav`.

## Checks

```sh
uv run pytest
uv run ruff check . && uv run ruff format --check .
uv run python manage.py makemigrations --check --dry-run
```
