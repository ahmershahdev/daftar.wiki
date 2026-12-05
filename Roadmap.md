# Roadmap

1. **Foundation**: design system, public pages, security, models and admin. *Done.*
2. **Ingest**: fetch from a URL, request a Wayback snapshot, extract text from PDFs and images. *Done.*
3. **Search**: PostgreSQL full-text search for English, trigram search for Urdu and Arabic, filters, cursor pagination. *Done.*
4. **Public pages and translations**: notice pages, Urdu and Arabic interface. *Done.*
5. **API and review**: public JSON API, Atom feeds, CSV and JSON exports, citations, review workflow with edit history. *Done.*
6. **Hardening**: accounts (reset codes, sessions, two-factor, audit log), sandboxed parsing, SSRF tests, security CI,
   link preview images, offline page, SHA-256 verification page, SEO and accessibility pass. *Done.*
7. **Testing**: 100% line coverage, Playwright journeys and a Docker smoke test in CI, Locust load tests with a
   simulated mix of visitors, staff and an abuser. *Done.*
8. **Next**: the full 20-person load test and stress ramp on a bigger machine, native-speaker review of the Urdu and
   Arabic translations, country and year timelines, hosting.
