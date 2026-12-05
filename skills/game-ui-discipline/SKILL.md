---
name: game-ui-discipline
license: MIT
description: Enforce diegetic, scannable, visually crafted, anti-slop game UI design and copy. Use when designing, building, refactoring, or reviewing any game interface—whether in a game engine (Godot, Unity, Unreal) or web/desktop stack (React, Electron, Vite)—including HUDs, panels, menus, tooltips, buttons, tables, empty states, dialogs, and microcopy. Strips explanatory UI chrome, backend leakage, SaaS dashboard habits, slash-hedging labels, zero-state clutter, overlapping layouts, and flat wireframe styling while preserving real in-world game content.
---

# Game UI Discipline

A game interface is played, not read. Players act intuitively: they scan icons, numbers, bars, and controls, and open tooltips only when they want depth. Every unnecessary sentence on a main screen is friction, and every flat, colliding, border-heavy box breaks immersion.

**Modes:**
- **Building / Refactoring:** Apply all rules below while writing UI layout, styling, state, and copy.
- **Reviewing:** Inspect every visible string, label, empty state, control, and layout region. List each violation as `Before -> After` with the rule number.

## Direction First (`DESIGN.md`)

This skill is a craft and anti-slop discipline—it does not prescribe a fixed palette or font.
- Before designing or refactoring UI, check the repository for `DESIGN.md` (or an existing UI/theme spec). Follow its palette, typography, materials, and visual direction strictly.
- If no `DESIGN.md` exists, stay faithful to the game's dominant visual language and theme rather than introducing generic dark-mode SaaS styling.

## Scope: UI Chrome vs. Game Content

Never delete legitimate game content. Apply copy-stripping rules strictly to **UI chrome**:
- **Strip (UI Chrome):** Sentences explaining what a panel or control does, backend/engine behavior, dataset caveats, redundant status lines, and disclaimers.
- **Preserve (Game Content):** Event narratives, dialogue, diplomatic or story dispatches, card quotes, and in-world historical/flavor descriptions inside a dedicated **detail view** (e.g., inspecting a specific technology, trade good, building, unit, or encyclopedia entry).

---

## Part 1 — Copy, Diegetic & Information Discipline

### 1. A game is not a website or SaaS dashboard
Even when built with React, Electron, or HTML/CSS—and even in panel-heavy strategy games—the interface must look and read like a game, not an admin dashboard.
- Preserve one cohesive game theme and tone across every screen.
- Ban corporate/database phrasing (`Submit`, `Configure`, `Settings`, `Status: Idle`, `No recorded relations`, `Eliminated: No`).

### 2. Never leak internals, architecture, or dataset origins
Player-facing UI lives inside the game world (diegetic). Engine names, servers, queues, ticks, masks, schemas, IDs, or source-dataset years belong in logs, tests, or docs—never on screen.

Before:
```text
All treaties and declarations of war route through Core's authorized server command gate (sender #1).
Each completed advance rewrites the owner's recipe mask on the next day.
GDP (1816): £70.37B
```

After:
```text
(delete both explainer lines completely)
GDP: £70.37B
```

### 3. Zero explanatory copy or disclaimers in main panels
If a basic panel needs a sentence to explain what it does, redesign the panel.
- Never put an intro sentence under a panel heading ("Manage taxes, tariffs, and expenses here").
- Never repeat the panel title or navigation context inside the panel body.
- Never put disclaimers or hedging caveats in gameplay UI. If legal or data attribution is truly required, place it in About/Credits.

### 4. Three-tier information hierarchy: HUD -> Panel -> Tooltip
Keep every piece of information in its proper layer:
- **HUD / Top bar:** Only the 4–6 metrics needed for split-second decisions.
- **Panel body:** Scannable values, icon-led rows, tables, charts, and direct controls. No UI-explainer paragraphs.
- **Tooltip (hover):** Deep mechanics, formulas, modifier breakdowns (`+10% Literacy`, `-5% War Exhaustion`), full metric names, and disabled-button reasons.

### 5. Prefer icons, tables, and visual chips over text labels
In HUDs and compact rows, replace recurring metric words (`Population`, `Treasury`, `Food`, `Research`) with clear icons + values; reveal the full name and breakdown on hover. Show action effects as icon-led rows or chips, never prose sentences.

Before:
```text
POPULATION 20.31M   TREASURY £843K (£0/d)
Declaring war lowers relations by 50 and adds 2.0 war exhaustion.
```

After:
```text
[pop-icon] 20.31M   [coin-icon] £843K (+0/d)   (hover shows "Population", "Treasury")
[relation-icon] -50   [exhaustion-icon] +2.0
```

### 6. Show state visually, not with status sentences
Pending, queued, active, or locked states belong on the control itself—via disabled styling, label change, icon, badge, or animation—not a helper line underneath.

Before:
```text
[ Declare War ]
War declaration queued (applies next day).
```

After:
```text
[ War Pending ]  (disabled button state)
```

### 7. Never leave a disabled control silently locked
Do not write the reason a button is disabled in the panel body. Put the single-line reason (led by an icon) inside that disabled control's hover tooltip (e.g., `[truce-icon] Truce until 1819` or `[coin-icon] Requires £500`).

### 8. One exact term—no slash, pipe, or ampersand hedging
Never hedge between two labels with `/`, `&`, or `|`, and drop unnecessary over-qualifiers. Pick the single clearest word.

Before:
```text
STATES / PROV.
Debt / Credit Limit
Dominant Culture
Economy & Realm
```

After:
```text
States
Debt
Culture
Economy
```

### 9. Use specific action verbs and calibrated confirmations
Name the exact game action (`Declare War`, `Construct Mill`, `Play Card`) instead of generic verbs (`Manage`, `Configure`, `New`, `OK`).
- Never show confirmation dialogs for reversible actions.
- Do not explain how to undo when the same control undoes it.
- For irreversible or high-stakes actions (declaring war, disbanding armies, deleting saves), keep the warning to one short, icon-led critical consequence.

### 10. Eliminate zero and empty-state clutter
Do not stack lines stating what does not exist (`No active research`, `Queue empty`, `No national modifiers`, `Active Wars: 0`).
- Hide default/absent flags (never show `Eliminated: No` on a living nation).
- Collapse empty sections, use `—`, or show a single direct action control (`+ Select Research`).

### 11. Standardize numbers, units, and delta colors
- Use one global format for currency symbol placement, `K`/`M`/`B` abbreviations, and decimals (never mix `3464`, `£3464`, and `1660 £`).
- Use tabular numerals (`tabular-nums`) for values that update on ticks so columns never jitter.
- Color deltas by gameplay desirability, not raw sign (e.g., rising debt or unrest is red; falling debt is green).

---

## Part 2 — Visual Craft & Layout Hygiene

### 12. No overlapping chrome and respect the viewport budget
- Floating HUD widgets (e.g., research bar, map-mode switcher, notifications) must never collide with or sit on top of open side panels. Dock them to safe zones or shift/hide them cleanly when panels open.
- Open panels must not suffocate the playfield (map, board, or world). Respect strict panel width budgets and allow quick dismissal.

### 13. Surface elevation over box-in-box borders
Avoid wrapping every group in a 1px rectangle inside another 1px rectangle ("wireframe fatigue").
- Separate hierarchy with 2–3 tonal surface steps (base canvas, panel surface, inset/elevated card), generous spacing, and subtle dividers.
- Float panels above the playfield with a soft outer drop shadow and a subtle inner top highlight so they feel physically layered over the world.

### 14. Build real visual hierarchy—no flat key-value walls
Never stack 8–12 key-value rows in identical font size, weight, and spacing.
- Give each panel a clear primary focal point (a hero metric, summary bar, portrait/emblem, or primary action) followed by grouped secondary data.
- Create clear contrast between muted labels and bright, scannable values.

### 15. Materiality and framed visual assets
Game interfaces should not feel like flat `#111` digital rectangles.
- Honor the theme's materiality (subtle gradients, grain/parchment/metal texture, or refined header rules per `DESIGN.md`).
- Frame flags, portraits, and emblems with subtle borders, shadows, or overlays so they integrate into the UI instead of looking pasted on.

### 16. Spacing rhythm, alignment, and overflow discipline
- Follow a consistent 4px/8px spacing grid and uniform alignment across bars (never box one top-bar metric while leaving neighbors bare unless it is a distinct interactive button).
- Handle long names intentionally (clean wrapping rules, sensible max-width, or ellipsis + full name on hover) so headers never break awkwardly.

### 17. Clear affordance and game ergonomics
- Interactive controls must look interactive (hover, press, focus, and disabled states); read-only readouts must never look like buttons.
- Use spacing, grouping, borders, and icons for structure—never ASCII separators like `->`, `>`, `|`, or `:` as decorative bullets.
- Support expected game ergonomics (`Esc` closes active panels, predictable keyboard/focus navigation).

---

## Pre-Delivery Checklist

Run every screen, panel, and string through this list before finishing:

1. Did I read `DESIGN.md` (if present) and match the game's visual identity rather than SaaS habits?
2. Does any string leak engine internals, queues, ticks, schemas, or dataset years?
3. Is there any UI-explainer sentence or disclaimer in a main panel (outside real game content/flavor)?
4. Should any mechanical breakdown or formula live in a hover tooltip instead of the panel body?
5. Can a recurring text label or effect sentence be replaced by an icon + value?
6. Is every pending/locked state shown on the control itself, with disabled reasons in its hover tooltip?
7. Are there any `/`, `&`, or `|` hedged labels or over-qualified terms?
8. Are redundant "none / empty / 0 / no" lines hidden, collapsed, or replaced by a direct action?
9. Are currency symbols, units, decimals, tabular numerals, and delta colors consistent across the screen?
10. Do any floating HUD elements overlap open panels or suffocate the playfield?
11. Are panels layered with tonal elevation, shadows, and clear hierarchy instead of box-in-box borders and flat key-value walls?
12. Are flags, icons, spacing, and long-text overflow cleanly framed and aligned?

If nothing remains in a helper-text slot after this checklist, leave it empty.