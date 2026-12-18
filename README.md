# Album Studio — Web & App Templates

A design-studio album showcasing web and app concept templates by Dai Loc.
The album page is the neutral studio front door; each sample inside carries
its own theme and personality.

## Structure

- `index.html` — the Album Studio page (self-contained, no build step).
- `samples/` — one folder per sample, added as each concept is built:
  - `samples/bx-01/` — Bac Xiu Night Café (café / restaurant concept) — **live**: "The Pour", each ingredient flies in and brews the glass on scroll
  - `samples/bx-02/` — Bac Xiu App (mobile app concept) — **live**: "Taste Tuner", sliders crossfade photographic variants of the same glass
  - `samples/bx-03/` — Bac Xiu Bottled Shop (e-commerce concept) — **live**: "Fly to Cart", flavour colour morph with shake-and-swirl bottle
  - `samples/bx-07/` — Slowlight Studio (photography concept) — **live**: draggable photo wall, focus blur, Grid/Index
  - `samples/bx-06/` — Coffee Festival (QR menu concept) — **live**: "Scan, Map, Tear", tear ticket + festival map + QR table menu
  - `samples/bx-05/` — Regulars Club Card (landing page concept) — **live**: "Stamp & Flip", wallet cards + live ink stamps
  - `samples/bx-04/` — Da Lat Homestay (booking concept) — **live**: "Mist & Light", scroll clears mist, time-of-day room

## Status

- Album layout: provisionally approved, English copy throughout.
- Sample preview images on the album are mockups for now; each will be
  replaced with a draft/screenshot of the real sample once it is built.
- BX-01 to BX-07 are live and linked from their Album cards; other demo links are placeholders until those samples ship.

## Viewing locally

Open `index.html` in a browser, or serve the folder with any static server:

```bash
python3 -m http.server 8000
```
