# Contributing to ARA 2997 · Home Chronicler

Thanks for helping the Home Safety Chronicler keep accurate, private home records.

## Ground rules
- **Local-first:** no trackers/analytics/external fonts/CDNs or network calls for core features; works offline from `index.html`.
- **Trilingual parity (i18n):** EN, Português (pt-BR) and Español ship together; update all three READMEs with behaviour changes.
- **Privacy first:** chronicles are sensitive — fictional examples only, never real addresses, codes, serials, incident or insurer references.
- **Accessibility:** semantic HTML, visible focus, contrast, keyboard operation.

## Development
Fork/clone, open `index.html` (no build/install), focused commits, then run:

```bash
node tests/run.mjs
```

## Pull requests
Describe change/reason/test output; EN/PT/ES screenshots for visual changes; one topic per PR; update `CHANGELOG.md` Unreleased. Issues in any of the three languages, fictional data only.
