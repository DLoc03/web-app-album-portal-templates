# Album Studio — Web & App Templates

A design-studio album showcasing web and app concept templates by Dai Loc.
The album page is the neutral studio front door; each sample inside carries
its own theme and personality.

## Structure

- `index.html` — the Album Studio page (self-contained, no build step).
- `samples/` — one folder per sample, added as each concept is built:
  - `samples/bx-01/` — Bac Xiu Night Café (café / restaurant concept)
  - `samples/bx-02/` — Bac Xiu App (mobile app concept)
  - `samples/bx-03/` — Bac Xiu Bottled Shop (e-commerce concept)
  - `samples/bx-04/` — Da Lat Homestay (booking concept)

## Status

- Album layout: provisionally approved, English copy throughout.
- Sample preview images on the album are mockups for now; each will be
  replaced with a draft/screenshot of the real sample once it is built.
- Demo links are placeholders until the corresponding sample ships.

## Viewing locally

Open `index.html` in a browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
```
