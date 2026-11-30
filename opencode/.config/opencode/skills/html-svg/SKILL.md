---
name: html-svg
description: Author visual work in HTML with Tailwind and inline SVG, review it in a real browser, then export native SVG with the vendored dom2svg library. Use for UI screens, wireframes, diagrams, flowcharts, architecture figures, charts, icons, and illustrations. Do not answer visual requests with ASCII art or Mermaid prose.
---

# HTML to SVG

HTML is the source of truth. Tailwind does layout. Chrome renders. `dom2svg` exports native SVG. Never hand-edit the exported SVG.

## Workflow

1. Write the screen as local HTML with Tailwind.
2. Open it in Chrome at the real window size. Screenshot it. Fix layout by looking, not by guessing coordinates.
3. Export the root element to SVG with the vendored library.
4. Open the SVG in Chrome and a second renderer such as `rsvg-convert` or Inkscape. Compare against the screenshot.
5. Keep the HTML. Treat the SVG as a build artifact.

## Source rules

- When `design-taste-frontend` or `impeccable` governs the work, their tokens, type scale, and house rules override every example value in this skill. This skill then owns only layout mechanics and export.
- Use the 4px grid, 8px rhythm, and uniform control heights described below.
- Use hex colour tokens for anything that must survive older SVG renderers. Tailwind v4's default palette emits `oklch()`, which librsvg and older tools ignore. Prefer `bg-[#f8fafc]`, `text-[#0f172a]`, or a custom theme defined in sRGB.
- Use system fonts or a font you control. A missing font changes text width in the SVG.
- Keep one root element with a known id, for example `#app`.
- Do not rely on hover, animation, or script state in the exported artifact.

## Grid

Use a 4px base grid and an 8px rhythm. Every padding, gap, width, and height is a multiple of 4; spacing prefers multiples of 8.

| **Pixels** | **Tailwind** | **Use** |
| --- | --- | --- |
| 4 | `p-1`, `gap-1` | Tight icon offset only |
| 8 | `p-2`, `gap-2` | Row gap, label-to-control inset |
| 16 | `p-4`, `gap-4` | Panel padding, group gutter |
| 24 | `p-6`, `gap-6` | Section gutter |
| 32 | `h-8`, `w-8` | Standard control height |

### Columns

- Give the root a real window width: `w-[1064px]`, not `w-full`.
- Use CSS grid with an explicit template, not absolute positioning.
- Declare the columns once and reuse the same template on every row:

```html
<div class="grid grid-cols-[264px_1fr] gap-6">
```

- A control column keeps one width across all rows, even when values are shorter.
- Size a column for its longest label or value, then add the gutter.

### Rows

- Pick one control height: `h-7` (28px), `h-8` (32px), or `h-9` (36px). Use `h-8` by default.
- Row gap: `gap-2` (8px). Every row in a panel uses the same rhythm.
- Center labels and controls with `items-center`; do not align text tops by eye.
- Checkbox: `h-4 w-4`, `gap-2` to its label.
- Let the panel height come from content. If fixed, compute `padding × 2 + rows × control height + gaps`.

### Text

- Input text starts 8px from the control edge: `px-2`.
- Never center text inside an input, select, or table cell. Use `text-left`.
- Placeholder text keeps body size and muted colour.
- Keep `whitespace-nowrap` off unless the control truly must not wrap.
- Numeric table columns right-align; form inputs and free text left-align.

### Example

```html
<section class="grid gap-2 rounded-lg border border-[#cbd5e1] bg-[#f8fafc] p-4">
  <div class="grid grid-cols-[120px_1fr_64px] items-center gap-2">
    <label class="text-[12.5px] font-semibold text-[#0f172a]">Duration:</label>
    <div class="flex h-8 items-center rounded border border-[#94a3b8] bg-[#ffffff] px-2">
      <span class="text-[12.5px] text-[#0f172a]">60</span>
    </div>
    <span class="text-[12.5px] text-[#64748b]">mins</span>
  </div>
</section>
```

The example values suit app screens and diagrams. For pages, take sizes, case, and type roles from the taste direction instead — the small uppercase labels above would fail its gate.

## Diagrams and charts

Build diagram nodes as HTML boxes. Draw connectors as an inline `<svg>` layer positioned over the same canvas. `dom2svg` handles mixed HTML and SVG trees.

- Put nodes on the grid. Use absolute positioning only for the connector layer.
- Keep the connector `<svg>` last in the DOM so it paints above the nodes.
- Export the whole canvas, not individual nodes.
- Draw chart marks as HTML bars or inline SVG. Use the same hex colour tokens.
- Keep labels as HTML text, not outlined paths.

## Export

Load the page over local HTTP, not `file://`, so browser module imports work.

```js
import { domToSvg } from './vendor/dom2svg/index.js'

const result = await domToSvg(document.querySelector('#app'), {
  background: '#ffffff',
  padding: 0,
  compat: 'inkscape',
})

const svg = result.toString()
```

- `compat: 'full'` keeps filters, shadows, masks, and group opacity. Use for browser-only SVG.
- `compat: 'inkscape'` strips those to portable primitives. Use for files that must open in Inkscape, Figma, print tools, or older renderers.
- `textToPath` stays disabled. The font dependency is not vendored.
- Use `domToSvg`, not the upstream CLI. The CLI disables the Chrome sandbox and bypasses CSP.
- For taste-governed work, export with `compat: 'inkscape'` and run that skill's gate on the final artifact before calling the SVG done.

Capture the serialized SVG with Chrome headless:

```bash
google-chrome-stable --headless=new --disable-gpu --no-sandbox \
  --virtual-time-budget=5000 --dump-dom \
  http://127.0.0.1:8000/capture.html > dump.html
```

Extract the serialized SVG from the dump, write it to the target `.svg`, then render it with a second engine:

```bash
rsvg-convert -o review.png out.svg
```

## Security

- Convert local, trusted HTML only.
- Never point the exporter at a remote or untrusted URL.
- Do not enable `textToPath` until `opentype.js` is reviewed and vendored.
- Do not use the upstream CLI, its `--no-sandbox` flags, or `setBypassCSP`.
- Re-run the review in `vendor/dom2svg/AUDIT.md` before changing the pinned commit.

## Verification

- Every padding, gap, width, and height is a multiple of 4; spacing prefers 8.
- Every row reuses the same `grid-cols` template.
- Control heights are uniform within a panel.
- Input text starts 8px inside the control.
- No label touches or overlaps its control.
- Panel height comes from content, with no leftover sliver.
- SVG opens in Chrome with the same text, spacing, colours, and clipping as the HTML.
- SVG opens in a non-browser renderer without missing text or black `oklch()` fills.
- Text remains selectable unless `textToPath` was deliberately enabled.
- No `<foreignObject>`.
- No external font, image, or stylesheet URL unless intended.
- HTML remains committed and readable; the SVG can be regenerated.

## Bundled vendor

`vendor/dom2svg/` holds the audited browser library, its MIT licence, provenance, and security review. It is pinned to `c65b3994a223e15286334e0c30b3c0cc089e9a94`. Do not auto-update it.

## Related skills

- `design-taste-frontend` for visual direction, browser inspection, and screenshot critique.
- `impeccable` for app-screen craft and review.
- `screenshot-annotation` when the exported screenshot needs documentation callouts.
