# archival haunt

Splash page. Static HTML, no build step, no dependencies beyond two Google Fonts.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole page: a desktop layout and a mobile layout, styles and script inline. |
| `.claude/launch.json` | Local preview config. |

## The page

The memo is set as type across a sparse grid, words spread with wide gaps, on warm paper (`#f4f3ef`).

- **Two layouts.** `.vd` is a 12-column desktop grid, `.vm` a 6-column phone grid. One shows at a time: the switch is at 760px.
- **Fonts.** Headers in Barlow Bold, body in Courier Prime, both from Google Fonts. The typewriter lines are broken by hand and never re-wrap; their size eases from 12.5px down to 10.5px on narrower desktop windows so they fit.
- **Live date.** The date under the name is filled in by script with the visitor's current month and year, lowercase ("december 2026").
- **Drift.** Each block sits at one of three depths (`--near`, `--mid`, `--far`) and follows the pointer a few pixels, more on desktop than on the phone. The easing runs in script with `requestAnimationFrame` and stops once it settles; there is no CSS transform transition. Off under `prefers-reduced-motion`.
- **Paper.** Fine grain over the page and faint large mottling under it, painted once into canvas images on load. (They were `feTurbulence` SVG filters, which Safari recalculated every frame the page moved.)
- **Show-through.** A second page, mirrored with `scaleX(-1)`, very faint and blurred, as if printed on the back of the sheet. It is decoration only (`aria-hidden`).
- **Hover.** Only links turn orange (`#CF5A16`). Blocks of type sharpen out of their blur on hover or tap.
- **Footer.** On desktop the sign-up form and the signature are fixed to the bottom corners of the window, inside the page margins, so they are never below the fold. On a short window they sit over the text. On the phone they stay in the flow at the end of the page.

## Toner type

The Barlow words carry `data-toner="<scale>"`. On load, a script splits each into one span per letter with its own blur, then the `#toner` SVG filter on the whole word blurs slightly and pushes the soft edge back toward solid, so letters thicken and stay dense instead of fading to grey.

- Stems (i, l, t, n, h, v...) stay nearly sharp. Bowls and curves (a, c, o, r, s, u, d...) go soft.
- Only every other `e` softens.
- When the same letter sits directly under itself on the next line (the stacked "we watched"), only one of the two is soft.
- `scale` raises the blur for larger type: 1.2 for the bold passage on desktop.
- The `#toner` filter lives outside both layouts, since a filter inside a hidden layout would not render.
- On screens at 1.5x density or more, the letter blur and the blur on the typewriter blocks are scaled to 60%, and the toner filter is lightened (blur 0.3, edge gain 1.35). The same blur covers twice the pixels there and otherwise reads heavier.
- The letter spans are hidden from screen readers, and a visually hidden copy of the word or passage is read instead.

## Sign-up and email

- The form posts straight to Substack's subscribe endpoint, `https://archivalhaunt.substack.com/api/v1/free`, with the field named `email`, and opens Substack's confirmation in a new tab.
- `info@archivalhaunt.com` is a `mailto:` link.

## Running it locally

```bash
python3 -m http.server 4173
```

Then open http://localhost:4173.

## Safari and iOS

Every browser on iOS, and Safari on the Mac, renders SVG filters on HTML text at low resolution and redraws them soft when the element moves. On WebKit the script adds `wk` to `<html>`, and the styles then swap the `#toner` filter for a double 0.3px `text-shadow` on each letter, and the blur on the typewriter blocks for a soft `text-shadow`. The per-letter CSS blur stays.

