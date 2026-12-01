---
name: design-system
description: Capture and reuse a product's design tokens — typography, radii, color, layout, interaction, data, and copy — from shipped UI decisions. Use when you need to lock a direction board into reusable tokens, keep future screens consistent, or generalize a project-specific system (like Itala's) for other apps. Derives 8/6/4 radii, flat, thumb-right, plain-words patterns.
version: 1.0.0
user-invocable: true
---

# Design System — from shipped decisions to reusable tokens

Turn a shipped direction board into a token set that survives the next screen. This skill generalizes what was learned on Itala (9 phones → `design-system` block) into a pattern you can apply to any product.

## When to use

- Direction board is approved and you need tokens that keep the next 10 screens consistent
- New feature would drift from fonts/radii/color/interaction and you want a check
- Project-specific system (e.g. `itala-design`) should become reusable

## How it works

1. **Collect shipped truth** — direction board HTML, `globals.css`/`tokens.css`, mock `seed.ts`/`fixtures`, and one real rendered screen. Don't invent tokens.
2. **Extract tokens** into four groups: typography, radii & shape, color, layout & interaction, data & copy. Halve or scale radii explicitly (e.g. 16/12/8 → 8/6/4) and note what was pill vs not.
3. **Record decisions** that aren't tokens: thumb-right primary, dot pagination vs text, flat vs shadow, caps outside phones, mock alignment, plain-words mapping.
4. **Freeze** as a block in the board and as this skill. New visuals get a fresh filename (`{project}-direction-{hex}.html`), never overwrite (chat cache).

## Token template (copy, then fill)

```md
Typography
- Body: DM Sans 9..40 400-700 — --font-sans
- Figures/headings: Space Grotesk 400-700 + tabular-nums — --font-heading
- Scale: 40 display, 32 statement, 20 title, 16 row/amt semibold, 12 mut/label, 11 cap, 10 badge (chip.sm)
- Copy: plain words — no legs/postings/debit/credit; From-pays→To-receives, split across N, money in/out

Radii & shape
- Cards/btns 8px (was 16, halved — rounder but not pill)
- Fields/chips 6px (was 12)
- Notes 4px, code 3px, badges 6px (was pill 999px → 6px to match chip)
- Avatars round 50%, dots 50% 6px — flat: box-shadow:none; filter:none

Color
- Ink #11181c, Muted #71717a, Surface #f5f5f6, Lime #e1f138 (one per screen), Border #e2e8f0
- Flat, 44px min target

Layout & interaction
- Dashboard: carousel + 4 dots (lime active), 5-row preview, no tabs; actions ghost left + primary right (thumb)
- Activity: chips flat, plain filters Money out/in/Transfers, newest-first
- Record: From-pays→To-receives, Swap enabled only when from && toLegs.length===1; Split N≤32, Split 1/2 + Remove, ₱ prefix, + split CTA
- Detail: badge 10px/2×8 6px + one Reverse (409 on replay), no edit/delete
- Caps outside .ph (pw wrapper + cap with left border); table maps tickets

Data & copy
- Mock seed as truth (e.g. 4 accounts, 3 txns, VITE_MOCK_ENABLED) — board counts match seed
- Display rule drives displayAmount/AccountId/Kind/Count; splits read “split across N”
```

## Itala example (instantiation)

- Fonts: DM Sans body + Space Grotesk figures (see above)
- Radii: 8/6/4/6 badges, avatars round
- Color: ink/muted/surface/lime/border, one lime per screen, flat
- Layout: dots 6px, Record right, swap logic, flat pills, 44px, notes outside, 9 phones reordered 1-9

## Rules

- Keep tokens and shipped board in sync — board change → token update.
- Keep caps outside phones; phones show only what ships.
- Fresh filename per iteration, DOM2SVG/inkscape compat, verify in second renderer.
