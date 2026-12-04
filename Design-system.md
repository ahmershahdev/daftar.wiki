# Design system

The identity is an archive: ivory paper, black ink, and the red of an official seal.

## Colour

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `--paper` | `#F3EFE6` | `#0F0E0B` | background |
| `--ink` | `#15140F` | `#EDE7DA` | text |
| `--ink-2` | `#57534A` | `#ABA493` | secondary text |
| `--seal` | `#A6301C` | `#E25C43` | accent, focus, selection |
| `--brass` | `#9A7B3F` | `#C9A866` | status details |

## Type

- **Instrument Serif**: headings; italic for the single emphasised word.
- **Geist**: interface and body text.
- **Geist Mono**: reference numbers, hashes, labels.
- **Noto Nastaliq Urdu**: the calligraphic دفتر. It is only downloaded when Arabic-script glyphs appear.

All fonts are self-hosted WOFF2, so the CSP needs no third-party font origin.

## Logo

A geometric D drawn as a register page, with a folded corner, a binding line and three ledger rules, set inside a
perforated seal. The favicon drops the seal rings so it stays legible at 16 px. Source: `templates/partials/logo_mark.html`
(uses `currentColor`) and `static/img/logo.svg`.

## Motion

| Interaction | Behaviour |
| --- | --- |
| Theme switch | View Transition: the new theme opens from the centre like curtains |
| Buttons | Fill grows from the pointer's entry point, label rolls up, arrow exits and re-enters, slight magnetic pull |
| Header | Floats, condenses to a glass pill on scroll, hides on scroll down and returns on scroll up |
| Navigation | A soft pill follows the hovered link |
| Mobile menu | Two curtains close, then links rise in sequence |
| Hero | Lines rise from masks; the calligraphy is revealed right to left, the direction it is written; the specimen stamp lands |
| Password | The eye closes like a blind and a slash is drawn when the password is hidden |
| Back to top | A ring fills with scroll progress; on click the arrow launches up and a new one rises |

Every animation is disabled under `prefers-reduced-motion`.

## Details

- `::selection` uses seal red on paper.
- Thin custom scrollbar; the thumb turns seal red on hover.
- Footer: small text only, with a perforated top edge like a tear-off register stub.
- Logical CSS properties throughout, so right-to-left layouts need no extra stylesheet.

## Components

Use `{% include "partials/button.html" with label=... href=... variant="ghost" size="sm" magnetic=True %}`. Without
`href` it renders a `<button>`; pass `type="submit"` for forms.
