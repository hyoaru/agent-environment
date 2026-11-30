---
name: html-ui-svg
description: Author UI screens and wireframes in HTML with Tailwind, review them in a real browser, then export native SVG with the vendored dom2svg library. Use for desktop app mockups, forms, settings screens, dashboards, and any UI that must become a portable SVG artifact. Do not use for architecture diagrams or hand-authored SVG.
---

# HTML UI to SVG

HTML is the source of truth. Tailwind does layout. Chrome renders. `dom2svg` exports native SVG. Never hand-edit the exported SVG.

## Workflow

1. Write the screen as local HTML with Tailwind.
2. Open it in Chrome at the real window size. Screenshot it. Fix layout by looking, not by guessing coordinates.
3. Export the root element to SVG with the vendored library.
4. Open the SVG in Chrome and a second renderer such as `rsvg-convert` or Inkscape. Compare against the screenshot.
5. Keep the HTML. Treat the SVG as a build artifact.

## Source rules

- Use the 4px grid, 8px rhythm, and uniform control heights from the `svg-diagram` UI grid rules.
- Use hex colour tokens for anything that must survive older SVG renderers. Tailwind v4's default palette emits `oklch()`, which librsvg and older tools ignore. Prefer `bg-[#f8fafc]`, `text-[#0f172a]`, or a custom theme defined in sRGB.
- Use system fonts or a font you control. A missing font changes text width in the SVG.
- Keep one root element with a known id, for example `#app`.
- Do not rely on hover, animation, or script state in the exported artifact.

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
- `svg-diagram` for diagrams only. Do not use it to hand-build UI screens.
- `screenshot-annotation` when the exported screenshot needs documentation callouts.
