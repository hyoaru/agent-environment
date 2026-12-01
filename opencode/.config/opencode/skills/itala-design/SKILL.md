---
name: itala-design
description: Itala personal finance PWA design system — DM Sans + Space Grotesk, 8/6/4 radii, lime accent, flat pills, mock seed. Use for any Itala UI work: record From-pays/To-receives, carousel dots, activity filters, statement, detail+reverse, auth/empty. Keeps fonts, radii, colors, thumb-right, plain words, and mock data consistent.
version: 1.0.0
user-invocable: true
---

# Itala Design — tokens from shipped direction

Source of truth: `Projects/Itala/assets/direction.html` (9 phones, `itala-direction-613aa4.html` → `d2a3bd` → `613aa4`, now with design-system block). Mock: `itala-pwa/src/infrastructure/adapters/mock/seed.ts` (4 accounts, 3 txns, `VITE_MOCK_ENABLED=true`). Global CSS: `itala-pwa/src/infrastructure/globals.css`.

## Typography

- Body: **DM Sans** `9..40, 400-700` — `--font-sans: "DM Sans Variable"`
- Figures / headings: **Space Grotesk** `400-700` + `font-variant-numeric: tabular-nums` — `--font-heading`
- Type scale: 40 display (`.big`), 32 statement, 20 card title, 16 row/amt (`font-semibold`), 12 mut/label, 11 cap, 10 badge (`chip.sm`)
- Plain words only: no legs/postings/debit/credit/keys. From-pays → To-receives, split across N, money in/out, sums to, add another account.

## Radii & shape

- Cards / btns **8px** (was 16, halved — rounder but not pill)
- Fields / chips **6px** (was 12)
- Notes **4px**, code **3px**
- Badges (Expense/Reversed) **6px** — `chip.sm` 10px/2×8, was pill 999px, now reduced to match chip token
- Avatars **round** 50%, dots **50%** 6px
- Tokens in direction: `8px cards, 6px fields/chips/badges, 4px notes, 44px targets`

## Color

- Ink `#11181c` — primary btn, headings
- Muted `#71717a` — caps/labels, secondary text
- Surface `#f5f5f6` — cards, To destination bg (`bg-default/60`)
- Lime `#e1f138` — active dot/chip/on, `btn.lime`
- Border `#e2e8f0` · accent-soft `#f2f9c8`
- Flat: `box-shadow:none !important; filter:none !important` on chips/pills, no drop shadow. One lime per screen.

## Layout & interaction

- Dashboard: carousel (one card per account, **4 dots** lime active + grey, 6px) + 5-row Recent activity preview, no tabs. Actions **View insights (ghost, left) + Record (primary, right)** — right for thumb reach, both `flex:1`, 44px.
- Activity: chips flat (`All` lime on), plain filters `Money out/in/Transfers`, feed newest-first, row `d<br><span class="mut">w</span>` + `amt`
- Accounts: 4 mock rows by type — Assets `Cash 6500`, Income `Salary 8000`, Expenses `Groceries 1250 · spent` + `Transport 250`, 3 types — tap row → Statement
- Statement: per account, newest-first, asset badge
- Detail: `Expense`/`Reversed` badges `chip sm` 10px/2×8, 6px — money rows `Cash −1250` / `Groceries +1250`, `Reverse transaction` (409 on replay)
- Record: `From-pays → To-receives` — signs inferred, sum exact, no toggles/gate. Swap `⇄` enabled only when `from && toLegs.length===1 && toLegs[0].accountId`; disabled opacity `.3` for splits. To rows: `Destination` or `Split 1/2` + `Remove` (>1), `₱` prefix, `+ split with another account` (<31). Save `btn.lime` sticky + `Safe to retry` note. Rejects same-account.
- Auth / Empty: kept for completeness, no ledger ticket

## Data

- `mockAccounts()` 4: `mock-cash` asset 6500, `mock-salary` income 8000, `mock-groceries` expense 1250, `mock-transport` expense 250
- `mockTransactions()` 3: `Weekly groceries` Nov20 Cash 1250 expense, `Payday` Nov18 Salary 8000 income, `Bus fare` Nov15 Cash 250 expense — activity feed adds demo split `Cash -850 → Groceries 600 + Transport 250` for display `split across 3`
- Display rule drives `displayAmount / displayAccountId / displayKind / displayAccountCount` — splits read `split across N`
- Notes/caps outside `.ph` (`pw` wrapper + `cap` with left border), table below maps tickets 01-07 + cutover (Categories deleted)

## Rules

- Keep DM Sans + Space Grotesk, 8/6/4/6 radii, flat, 44px.
- Keep dot pagination (no `‹ swipe ›` text), Record right, swap logic, plain words.
- Keep mock seed as source — board counts match seed (4/3), not invented 5.
- Keep caps outside phones; phones show only what ships.
- New visuals: fresh filename per iteration (`itala-direction-{hex}.html`), never overwrite (chat cache), DOM2SVG/inkscape compat, verify in second renderer.

