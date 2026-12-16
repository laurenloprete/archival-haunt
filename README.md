# archival haunt

Splash page. Static HTML, no build step, no dependencies beyond two Google Fonts.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: a desktop layout and a mobile layout, styles and script inline. |
| `favicon.png`, `icon-512.png`, `apple-touch-icon.png` | The icon: Barlow Bold "ah" on paper, the a soft and the h sharp, like the toner type. Drawn on a canvas with the Google Fonts Barlow and exported at 32, 512 and 180px. |
| `.claude/launch.json` | Local preview config. |

## The page

The memo is set as type across a sparse grid, words spread with wide gaps, on warm paper (`#f4f3ef`).

- **Two layouts.** `.vd` is a 12-column desktop grid, `.vm` a 6-column phone grid. One shows at a time: the switch is at 760px.
- **Scale.** The desktop layout's fixed sizes (type, margins, gaps, row heights, the footer) are set at 90% of their first values, matching how the page looked at 90% browser zoom. The grid columns still fill the window, so the type sits smaller within the same spread.
- **Fonts.** Headers in Barlow Bold, body in Courier Prime, both from Google Fonts.
- **Live date.** The date under the name is filled in by script with the visitor's current month and year, lowercase ("december 2026").
- **Drift.** Each block sits at one of three depths (`--near`, `--mid`, `--far`) and follows the pointer a few pixels, more on desktop than on the phone. The easing runs in script with `requestAnimationFrame` and stops once it settles; there is no CSS transform transition, which would slide the blocks by fractional pixels and soften the text while it ran. Offsets are snapped to whole device pixels, and each block has `will-change: transform`, so a move is a pixel-aligned translate of an already-drawn layer. Off under `prefers-reduced-motion`.
- **Paper.** Two `feTurbulence` layers: fine grain over the page and faint large mottling under it.
- **Show-through.** A second page, mirrored with `scaleX(-1)`, very faint and blurred, as if printed on the back of the sheet. It is decoration only (`aria-hidden`).
- **Hover.** Only links turn orange (`#CF5A16`). Blocks of type sharpen out of their blur on hover or tap.
- **Title.** On desktop "archival haunt" is fixed to the top-left corner of the window, laid on the same 12 columns as the grid so "haunt" keeps its column. The first grid row stays empty beneath it, so nothing below moves.
- **Footer.** On desktop the sign-up form and the signature are fixed to the bottom corners of the window, inside the page margins, so they are never below the fold. On a short window they sit over the text. On the phone they stay in the flow at the end of the page.

## Toner type

The Barlow words carry `data-toner="<scale>"`. On load, a script splits each into one span per letter with its own blur. Each letter also carries a tight double `text-shadow` (0.3px), which thickens it without softening its edge. There is no filter on the whole word: a word-level blur softened every stem too, and read as plain blur on Chromium and WebKit.

- Stems (i, l, t, n, h, v...) stay nearly sharp. Bowls and curves (a, c, o, r, s, u, d...) go soft.
- Only every other `e` softens.
- When the same letter sits directly under itself on the next line (the stacked "we watched"), only one of the two is soft.
- `scale` raises the blur for larger type: 1.2 for the bold passage on desktop.
- The word keeps an `aria-label`, so screen readers read it whole, not letter by letter.

## Sign-up and email

- The label sits 10px above the input's text, set like the typewriter paragraphs.
- The form posts straight to Substack's subscribe endpoint, `https://archivalhaunt.substack.com/api/v1/free`, with the field named `email`, and opens Substack's confirmation in a new tab.
- `info@archivalhaunt.com` is a `mailto:` link.

## Running it locally

```bash
python3 -m http.server 4173
```

Then open http://localhost:4173.

## Safari and iOS

Every browser on iOS, and Safari on the Mac, renders filters on HTML text at low resolution and redraws them soft when the element moves. On WebKit the script adds `wk` to `<html>`, and the styles then swap the blur on the typewriter blocks for a soft `text-shadow`. The per-letter CSS blur on the Barlow words stays.
