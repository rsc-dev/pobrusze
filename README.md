# Pobruszę

One-page static site for the oldest written Polish sentence (Book of Henryków, c. 1270):
"Daj, ać ja pobruszę, a ty poczywaj."

## Preview

No build step. Open `index.html` in a browser, or serve the directory:

```fish
python3 -m http.server 8000
```

Then visit <http://localhost:8000>.

## Deploy

GitHub Pages serves the repository root. `CNAME` holds the custom domain.

## Structure

- `index.html` — markup, styles and the inline SVG quern. No JavaScript.
- `fonts/` — self-hosted fonts, so the page makes no third-party requests.

## Changing the look

Colours are the custom properties at the top of the `<style>` block in `index.html`:
`--woad` (field), `--stone` and `--furrow` (quern), `--flour` (headline), `--rye` (tagline and handle).

Three values sit outside those properties and need changing by hand if `--woad` or `--flour` changes:
the `theme-color` meta tag, the favicon data URI, and the flour colour in the `feColorMatrix` of the `#dust` filter.

The stone's rotation is the `grind` animation (70 s per turn). It is disabled under `prefers-reduced-motion`.

## Fonts

- Grenze Gotisch (headline) — SIL Open Font License 1.1, see `fonts/OFL-GrenzeGotisch.txt`.
- Instrument Sans (tagline) — SIL Open Font License 1.1, see `fonts/OFL-InstrumentSans.txt`.

The files are the Latin and Latin Extended subsets as distributed by Google Fonts.
