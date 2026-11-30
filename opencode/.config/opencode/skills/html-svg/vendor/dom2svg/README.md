# Vendored dom2svg

Browser-side DOM to SVG converter. Native SVG output, no `<foreignObject>`.

## Provenance

| **Field** | **Value** |
| --- | --- |
| Upstream | https://github.com/milanofthe/dom2svg |
| Commit | `c65b3994a223e15286334e0c30b3c0cc089e9a94` |
| Version | `0.1.0` |
| License | MIT, see `LICENSE` |
| Built | 2026-11-30, Node `v24.19.0`, npm `11.17.0` |
| Build | `npm install && npm run build` (`tsup`) |
| Source changes | None |

## Vendored files

| **File** | **SHA-256** |
| --- | --- |
| `index.js` | `3300b38700fce78f09128f5326ca9457a238c941d4fa577b6b744ad5a9bd75bd` |
| `index.d.ts` | `d3e4f2048727213950d45a7da4c6f5e578073bc8d90b38748354cdb7c89bde7b` |
| `LICENSE` | `94887cb141f7d4277f64ba89865d053a24111b8bf62c37920314c55012a0c8bf` |

Not vendored: upstream CLI, `node_modules`, source maps, demo assets, tests.

## Usage

```js
import { domToSvg } from './vendor/dom2svg/index.js'

const result = await domToSvg(document.querySelector('#app'), {
  background: '#ffffff',
  padding: 0,
  compat: 'full',
})

const svg = result.toString()
```

Use `compat: 'inkscape'` for portable output that strips filters, shadows, masks, and group opacity. Use `textToPath` only after `opentype.js` is audited and vendored.

Use hex colour tokens in the source HTML. Tailwind v4's default `oklch()` colours do not render in older SVG consumers such as librsvg.

## Update policy

No automatic updates. Pin a new commit only after repeating the review in `AUDIT.md` and rebuilding from source.

## Related Readings

- [AUDIT.md](AUDIT.md)
- [dom2svg upstream](https://github.com/milanofthe/dom2svg)
