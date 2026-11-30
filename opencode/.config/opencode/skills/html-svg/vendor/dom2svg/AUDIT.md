# dom2svg security review

**Date:** 2026-11-30
**Upstream:** https://github.com/milanofthe/dom2svg
**Commit:** `c65b3994a223e15286334e0c30b3c0cc089e9a94`
**Verdict:** Pass for the vendored browser library. Do not vendor or use the upstream CLI.

## Scope

Reviewed the source tree at the pinned commit, the production dependency set, and the generated browser bundle. Did not run a formal SAST or penetration test.

## Findings

| **Severity** | **Finding** | **Disposition** |
| --- | --- | --- |
| High | Upstream CLI launches Chrome with `--no-sandbox`, `--disable-setuid-sandbox`, and `setBypassCSP(true)`. | CLI not vendored. Use a constrained local export page instead. |
| Medium | Upstream CLI accepts an arbitrary URL and lets the browser load network or local resources. | Never point the converter at untrusted HTML or remote URLs. Local, source-controlled mockups only. |
| Medium | `textToPath` fetches a caller-supplied font URL. | Not used in the vendored path. Re-audit `opentype.js` before enabling it. |
| Low | Bundle keeps a dynamic `import("opentype.js")` for `textToPath`; that package is not vendored. | Only reached when `textToPath` is enabled. Treat as unsupported. |
| Info | Development dependencies report 19 advisories, including critical `tinypool` issues under Vitest. | Not shipped. `node_modules` was not vendored. |
| Info | Project is young, single-maintainer, and low-adoption. | Pin the commit, vendor the built artifact, and never auto-update. |

## Checks passed

- Production dependency audit: `0 vulnerabilities`.
- Runtime dependency tree: `opentype.js` only, plus its two MIT dependencies.
- No `eval`, `new Function`, obfuscation, telemetry, cookies, local storage, IndexedDB, or beacon calls.
- Only network request is the optional font fetch under `textToPath`.
- No install scripts in runtime dependencies.
- Output is native SVG, not `<foreignObject>`.
- Fonts and images are not fetched unless the input asks for them.
- MIT license, copyright retained.

## Conditions of use

- Vendor the browser library only.
- Convert local, trusted HTML.
- Keep `textToPath` disabled.
- Keep the source map comment pointing at an absent file; it is harmless and preserves the upstream artifact byte-for-byte.
- Re-run this review before changing the pinned commit.
