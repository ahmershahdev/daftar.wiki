# SEO

Every public view passes a `Meta` (`apps/core/seo.py`) to its template. It refuses to build if:

- the title is over **60** characters, or
- the description is outside **50 to 160** characters.

From one `Meta`, `base.html` renders the `<title>`, meta description, robots, canonical URL, Open Graph and Twitter
cards, and one JSON-LD `@graph` with `WebSite`, `Organization`, `WebPage` and, when the page has breadcrumbs,
`BreadcrumbList`. Breadcrumbs are also shown on the page.

## Other files

| URL | Source |
| --- | --- |
| `/robots.txt` | `views.robots_txt`; blocks `/accounts/` and `/media/`, points to the sitemap |
| `/sitemap.xml` | `django.contrib.sitemaps`, cached for an hour |
| `/.well-known/security.txt` | `views.security_txt` |
| `/static/site.webmanifest` | web app manifest |
| `/static/img/og.png` | 1200×630 social card |

## Headings

Exactly one `<h1>` per page, then `<h2>` for sections and `<h3>` inside them. `test_seo.py` checks the `<h1>` count.

## Languages

`LANGUAGES` lists English, Urdu and Arabic. `hreflang` alternates will be added once the translated pages exist.
