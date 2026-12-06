# Testing

Daftar has five layers of tests. The first three run in CI on every pull request.

| Layer | Command | What it proves |
| --- | --- | --- |
| Unit and integration | `uv run pytest --cov` | Every line of `apps/` and `config/` runs under test. CI fails below 100% coverage. |
| Browser journeys | `uv run pytest e2e` | Real Chrome drives the site the way people do. |
| Smoke | `python scripts/smoke.py https://site [--insecure]` | A running deployment serves its key pages, headers and API. |
| Load | `loadtest/run.sh a 20 3m` | How the production image copes with simulated people. |
| Stress | `loadtest/run.sh a 0 0 stress` | Where it starts to break: 20, 50, 100, 150, 200 and 300 people, one step a minute. |

## Unit and integration tests

They need Postgres (`docker compose up -d db`). They never read `.env`: every run uses throwaway keys, and no test touches the network.

Two parts of `config/` are excluded from coverage: the server entry points (`asgi.py`, `wsgi.py`) and the per-environment settings (`dev.py`, `prod.py`). CI's deploy check loads the production settings instead.

## Browser journeys

Install the browser once with `uv run playwright install chromium`. On Windows, `uv run pytest e2e --browser-channel chrome` uses the Chrome you already have instead.

The journeys:

- A visitor searches, filters, opens a notice and reads its fingerprint.
- The search button lines up with the search box.
- The verify page recognises an archived file and rejects a changed one.
- Urdu and Arabic switch the page to right to left.
- The theme choice survives a reload.
- The phone menu opens, closes with Escape and causes no sideways scroll.
- The offline page follows the connection both ways.
- Unknown pages show the custom 404.
- A reviewer uploads a PDF, sends it for review and publishes it.
- Visitors are sent to sign-in from every staff page.

The journeys also fail on any browser console error.

## Smoke test

`scripts/smoke.py` uses only the Python standard library, so it runs anywhere. Point it at a server right after a deploy:

```
python scripts/smoke.py https://daftar.example.org
```

The CI `smoke` job builds the production image, starts it behind nginx with TLS and runs the script against it.

## Load and stress tests

`loadtest/` starts the production image behind nginx with a self-signed certificate, with Postgres, Redis, the background worker and 300 seeded notices.

[Locust](https://locust.io) then simulates people. Each simulated person sends its own address, so per-visitor rate limits apply as they would in production. The 20-person mix:

| People | Who | What they do |
| --- | --- | --- |
| 10 | Visitors | Home page, search (typed and live), filters, next page, open a notice, download the PDF, about, verify. |
| 3 | Urdu and Arabic phone users | The same journeys under `/ur/` and `/ar/`. |
| 3 | Researchers | API search and detail, holidays by year, citations, preview images, Atom feed, CSV and JSON exports, sitemap, `llms.txt`. |
| 2 | Reviewers | Sign in, upload a new PDF, send it for review, check the desk and the security page. |
| 1 | Publisher | Signs in and publishes what reviewers sent. They are a different person, as the review rule requires. |
| 1 | Abuser | Guesses passwords until rate-limited, sends hostile search input and probes `/.env`, `/admin/` and the staff pages. |

`loadtest/run.sh <variant> 5 90s` runs a lighter mix of 5 people: 2 visitors, 1 phone user, 1 researcher and 1 reviewer.

Variants compare deployments under the same load:

- `a`: one web container with 3 gunicorn workers.
- `b`: two web containers behind nginx (`least_conn`).
- `c`: one container with 6 workers, the same total as `b` but with no load balancing.

Results are written to `loadtest/results/` as CSV and HTML. That folder and the generated `.env` and certificates are ignored by git.

For the load tests only, nginx passes the client's `X-Forwarded-For` through unchanged and staff two-factor is off. Never use `loadtest/` settings for a real deployment.

### Results (6 December 2026)

These numbers come from a Windows laptop (4 CPUs) running Docker Desktop. They show the relative cost of each page, not production capacity.

**Light load test.** 5 people for 90 seconds per variant:

| Variant | Requests | Errors | Median | 95th percentile | 99th percentile |
| --- | --- | --- | --- | --- | --- |
| a: one web container | 209 | 0 | 46 ms | 290 ms | 720 ms |
| b: two containers behind nginx | 195 | 0 | 44 ms | 680 ms | 1300 ms |

- **Every journey worked.** That includes reviewers uploading PDFs and sending them for review, and the API, exports and feed. No request failed.
- **Slowest pages.** The slowest responses were the first visit to an uncached page: the Arabic register, the sitemap and the sign-in page, which uses deliberately slow password hashing. After the first visit those pages were fast. Preview images (`og.png`) are the heaviest page that is served repeatedly, at about 150 ms; they are cached for a day.
- **Load balancing.** A second container did not help at this load. Each container warms its own caches, so variant b served more cold requests. Daftar stays on one web container. Add a second only when CPU, not caching, becomes the limit; re-run variants `b` and `c` to check.
- **Bug found.** Uploads in the production image failed until the media volume was owned by the app user. This is fixed in the Dockerfile.

**Full load test.** Variant a, 20 people for 3 minutes:

| Requests | Errors | Requests per second | Median | 95th percentile | 99th percentile |
| --- | --- | --- | --- | --- | --- |
| 1643 | 0 | 9.2 | 69 ms | 660 ms | 1200 ms |

The slowest requests were sign-in (about 1.9 s, from the deliberately slow password hashing), the JSON export (median 410 ms) and publishing a notice (median 200 ms). The web container was idle again a moment after the run, at 286 MB of memory.

**Stress ramp.** Variant a, 20 to 300 people, one step a minute:

| People | Median | 95th percentile |
| --- | --- | --- |
| 20 to 40 | 370 to 390 ms | 3.3 s |
| 50 to 90 | 1.9 to 2.1 s | 5.6 to 5.9 s |
| 100 to 190 | 3.0 to 5.3 s | 13 s |
| 200 to 300 | 6.1 to 7.5 s | 22 to 25 s |

- **No request failed**, even at 300 people: 3410 requests, 0 errors. Requests queued instead of failing.
- **The limit is CPU.** Throughput levelled off at about 9 to 15 requests per second while the web container used all its CPU (limited to 1.5 CPUs) and the worker used another full CPU. Locust ran on the same laptop and competed for CPU too.
- **Comfortable load** for one container with 3 workers is about 40 people active at once. Beyond that, pages slow down but still load. Each simulated person is far busier than a real visitor, so real traffic can be several times higher.
- **To scale**, give the web container more CPU first, then re-run variants `b` and `c` to see whether a second container helps.
