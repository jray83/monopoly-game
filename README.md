# 🎩 Monopoly — Browser Edition

A fully playable Monopoly game built as a single HTML file. No dependencies, no server — just open `monopoly.html` in any modern browser and play.

---

## File Structure

```
monopoly-game/
├── monopoly.html   ← entire game (HTML + CSS + JS, single file)
└── README.md
```

## Development Notes

- Single-file architecture: all CSS, JS, and HTML live in `monopoly.html`
- No external dependencies or build tools required
- Board layout uses CSS Grid (11×11) with `writing-mode` + `flex-direction: column/column-reverse` for left/right cell orientation
- Token movement is DOM-based (currently instant; step animation is a planned feature — see Phase 4)
- Game state is pure in-memory JavaScript — no localStorage or backend

---

## Git Workflow

```bash
# Feature branches follow this naming pattern:
git checkout -b feat/housing-rules
git checkout -b feat/trade-auction
git checkout -b feat/ux-polish
git checkout -b feat/bankruptcy-endgame

# Commit convention:
# feat: new feature
# fix: bug fix
# ux:  visual/animation change
# docs: readme / documentation
```

---

## How to Play

1. Open `monopoly.html` in Chrome, Firefox, or Safari
2. Set the number of players (2–4), enter names, and toggle house rules
3. Click **Roll** on your turn
4. Buy properties you land on, build on color groups, collect rent from opponents
5. Use **Trade** to negotiate; last player standing wins

---

## Backlog

Items are listed by phase. Each phase is designed to be a self-contained unit of work that can be picked up independently. Read the phase intro, implement each numbered item in order, verify in the browser, then commit.

---

### ✅ Phase 1 — Jail & Movement Rules  *(COMPLETE)*

All items shipped. Summary of what was built:

| ID | Feature | Notes |
|----|---------|-------|
| 1.1 ✅ | Jail: offer Pay $50 or Roll for doubles (turns 1–2); force $50 on turn 3 | `showJailChoiceModal()` / `payJailBail()` / `rollForDoubles()` |
| 1.2 ✅ | Rolling doubles 3× in a row → jail | `doublesCount` variable; resets each `endTurn()` |
| 1.3 ✅ | Going to jail ends the turn immediately | `setTimeout(() => endTurn(), 1200)` in `landOnSpace` and 3-doubles path |
| 1.4 ✅ | Pre-game toggle: award $200 for *landing* on GO (default off) | `landOnGoAward` flag; wrappedAround check fixes old double-pay bug |
| 1.5 ✅ | GO award consistency — card-triggered advances pay $200 exactly once | Cards bypass the toggle; physical-pass and card-advance are independent |

Also fixed in this phase: left/right board column CSS (`flex-direction: column / column-reverse`) so property names display correctly.

---

### ✅ Phase 2 — Housing Rules & Limits  *(COMPLETE)*

All items shipped. Summary of what was built:

| ID | Feature | Notes |
|----|---------|-------|
| 2.1 ✅ | Even building — all properties must reach N before any reach N+1 | `buildHouse()` checks every sibling has `>= currentHouses`; button disabled in modal with tooltip |
| 2.2 ✅ | Hotels require all 4 houses on every group property first | Covered by 2.1 even-build check (building hotel = house #5 requires all siblings at 4) |
| 2.3 ✅ | Global house bank: 32 houses total | `housesInBank` decrements on build, increments on sell/hotel-upgrade; blocks at 0 |
| 2.4 ✅ | Global hotel bank: 12 hotels total | `hotelsInBank` decrements on hotel build, increments on hotel sell; 4 houses return to bank on hotel build |
| 2.5 ✅ | "Build Evenly" button — 1 house on every property at the minimum level | `buildEvenly(group)` / purple ⚖️ button in modal; `confirm()` shows total cost |
| 2.6 ✅ | Selling a property blocked if any group property has houses | `sellProperty()` guard + "Sell Property" button disabled in modal; new `sellHouse()` function added |
| 2.7 ✅ | Properties with houses eligible for trade; houses transfer with property | Houses stored on `space` object (not player) — naturally transfer in any ownership change |

New functions: `sellHouse(id)`, `buildEvenly(group)`. New state: `housesInBank`, `hotelsInBank`.

---

### ✅ Phase 3 — Trade & Auction  *(COMPLETE)*

All items shipped. Summary of what was built:

| ID | Feature | Notes |
|----|---------|-------|
| 3.1 ✅ | Two-player trade approval — receiving player must Accept or Reject | `proposeTrade()` stores `pendingTrade`; trade offer modal shows summary; `acceptTrade()` / `rejectTrade()` |
| 3.2 ✅ | Auction triggered on decline or can't-afford | Buy button gated on `pendingSpace !== null`; "🔨 Auction" button always shown when landing on unowned; can't-afford shows error text |
| 3.3 ✅ | Open auction — rotate all non-bankrupt players, pass or raise, highest bidder wins | `startAuction()` / `placeBid()` / `advanceAuction()` / `endAuction()`; last bidder standing wins at their bid |
| 3.4 ✅ | Any player may pass (including landing player) | `passAuction()` adds to `auction.passed` set; landing player goes first in rotation |

Also fixed: Buy button no longer appears when browsing unowned properties mid-turn (gated on `pendingSpace`). Backdrop click blocked when a purchase decision is pending.

New functions: `openTradeModal`, `closeTradeModal`, `populateTradeProps`, `proposeTrade`, `acceptTrade`, `rejectTrade`, `startAuction`, `renderAuction`, `placeBid`, `passAuction`, `advanceAuction`, `endAuction`. New state: `pendingTrade`, `auction`.

---

### Phase 4 — UX & Board Visuals

**Entry point:** Start at the bottom of the `<style>` block for CSS additions; for JS, look for `renderPlayers()`, `log()`, and `landOnSpace()`.

#### Rules fixes (do these first — they affect correctness)

| ID | Feature |
|----|---------|
| 4.1 | Income Tax = min(10% of player's net worth, $200). Net worth = cash + (property prices ÷ 2) + house/hotel values. Currently always charges flat $200. Fix in `landOnSpace` tax branch. |
| 4.2 | Players can only **purchase** a property they just landed on. Gate the Buy button on `pendingSpace !== null` (see Phase 3 note). |

#### Visual & interaction improvements

| ID | Feature |
|----|---------|
| 4.3 | Roll and End Turn buttons visually disabled (grayed, `pointer-events:none`) when they cannot be used |
| 4.4 | End Turn button moves to the **board center** (alongside Roll Dice) instead of the player card |
| 4.5 | Active player's token pulses / glows to show whose turn it is |
| 4.6 | Token **step-by-step movement animation** — move token one space at a time (~100 ms/space) so it visibly traverses the board |
| 4.7 | Doubles rolled — flash a banner on the board center ("🎲 Doubles! Roll again") |
| 4.8 | Money / rent transaction flash **on the board** (not in log/card) — show a ±$N floating label near the affected cell for ~1.5 s |
| 4.9 | Chance / Community Chest card reveal — animated card graphic in the board center showing card text before applying the effect |
| 4.10 | Community Chest cell icon changed to 🏆 or 💰 (treasure chest feel instead of 📦 box); also make Chance and Community Chest cell name labels uniform in size and style |
| 4.11 | Board status banner when all purchasable properties are owned |
| 4.12 | Mortgaged properties show a clear visual indicator on the board cell (e.g. red diagonal overlay / "MORT" label) |
| 4.13 | Mortgaged properties clearly distinguished in the **active player's** sidebar section |
| 4.14 | Player's owned properties listed and clickable in the sidebar (opens property modal for that player's own property) |
| 4.15 | Fix GO arrow direction — currently points wrong way; should point counter-clockwise (←) matching board travel direction |
| 4.16 | Token disappears on Pacific Ave, Park Place, and right-column spaces — regression to verify/fix after Phase 4 CSS changes |

---

### Phase 5 — Bankruptcy & End Game

**Entry point:** `checkBankrupt(p)` function and the rescue modal logic (search `Bankruptcy Rescue`).

| ID | Feature |
|----|---------|
| 5.1 | Bankruptcy **to a player**: all properties transfer to the creditor, not the bank |
| 5.2 | Auto-sell all houses before transferring properties; house/hotel sale proceeds go to the creditor |
| 5.3 | Creditor presented with option to unmortgage any received properties (pays 110% face value) |
| 5.4 | Bankrupt player's turn ends immediately; player removed from rotation |
| 5.5 | Game fully ends on win — Roll/End Turn disabled, winner overlay displayed |
| 5.6 | Before declaring bankruptcy, player **must** be offered the chance to sell houses and mortgage properties to raise funds (rescue modal already exists — make it mandatory before `bankrupt = true`) |

---

## Features (Current Build)

### Board & Gameplay
- Full 40-space board with accurate layout, color strips, and names on all four sides
- 2–4 player support with custom names and tokens
- Dice roll animation with randomized faces; doubles allow an extra roll
- Cell highlight persists on the active player's landed space
- No $200 GO bonus on each player's very first lap

### Jail
- Landing on Go To Jail immediately sends the player to jail and ends their turn
- On jail turns 1–2: choose Pay $50 Bail or Roll for Doubles
- On jail turn 3: $50 automatically deducted
- Rolling doubles in jail frees the player but does **not** grant a bonus roll
- Rolling doubles 3× in a row during a turn sends the player to jail

### GO
- Passing GO pays $200 (once per crossing); landing on GO pays $200 by default (same as passing)
- Pre-game toggle: award an **extra** $200 for landing exactly on GO (house rule, default off)
- Card-triggered advances to GO pay $200 exactly once, independent of the toggle

### Properties & Buildings
- Click any property to view rent table, purchase price, and house/hotel costs
- Buy properties when landing on them; ownership dot appears on the board cell
- Build houses and hotels (requires full color group ownership)
- Mortgage and unmortgage properties (110% buyback)
- Sell houses and properties back to the bank at half price

### Trading
- Any player can propose a trade during their turn via the **Trade** button
- Select properties to offer and receive, plus optional cash on either side

### Bankruptcy
- When a player goes negative, a **Bankruptcy Rescue** modal appears
- Player can sell houses, mortgage, or sell properties to recover
- Declaring bankruptcy returns all properties to the bank

### Taxes
- Income Tax = flat $200 *(fix to min(10% net worth, $200) is Phase 4.1)*
- Luxury Tax = flat $100

### Cards
- Chance and Community Chest cards trigger log entries with result text

---

## Author

Johnny Ray · [@jray83](https://github.com/jray83)
