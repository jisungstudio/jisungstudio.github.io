# Jisung Studio — free browser tools hub

**Live site:** https://jisungstudio.github.io/

This repository hosts the Jisung Studio hub and its free, no-sign-up browser tools:

| Path | What it is |
|---|---|
| `/` (`index.html`) | Hub: all six free tools, paid kit links (Gumroad, $19 / $29 / $39), FAQ, privacy/contact links. |
| `/rate-check/` | Solo Studio Rate Check — free freelance hourly rate calculator (moved here from the old root URL). |
| `/invoice-generator/` | Free Freelance Invoice Generator — line items, tax rate, currency → live A4 invoice, print / save as PDF. |
| `/utm-qr-builder/` | Free UTM Link & QR Code Builder — all five UTM parameters + PNG/SVG QR download. |
| `/scopeguard-lite/` | ScopeGuard Lite — scope-creep percentage and the change-order figure for the extra work. |
| `/about.html` | About Jisung Studio. |
| `/privacy.html` | Privacy policy (local processing, no collection). |
| `/contact.html` | Contact email (`jisung9854@gmail.com`). |
| `/sitemap.xml` | Sitemap for all pages, including the three project-page tools. |
| `/robots.txt` | Allows all crawlers and points to the sitemap. |

Other free tools live in their own GitHub Pages project repositories and are linked from the hub:

- `/capsule-studio-lite/` → repository `jisungstudio/capsule-studio-lite`
- `/brand-kit-lite/` → repository `jisungstudio/brand-kit-lite`

## Notes

- Each tool page is a single self-contained HTML file with no external requests of its own; the QR library (MIT, Kazuhiko Arase) is embedded inline in `/utm-qr-builder/index.html`.
- The hub page (`/`) is the one exception: its footer loads two small directory badge images (Tool List, approved.tools). No tool page requests anything external.
- All inputs are processed in the browser and drafts are stored only in `localStorage`.
- Built and tested by the studio's assistant on 2026-12-16. Playwright tests: see `handoffs/🌐-무료-웹도구-허브-확장-및-검색-등록/evidence/`.
