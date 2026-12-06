# Game UI Discipline

An [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that keeps AI-generated game interfaces from drifting into SaaS dashboards, wireframe walls, and explainer-text sludge.

It is a **craft and anti-slop discipline** for game UI: diegetic copy, three-tier information hierarchy, real visual elevation, and clean layout hygiene. It works for engine UIs (Godot, Unity, Unreal) and web/desktop stacks (React, Electron, Vite) alike — HUDs, panels, menus, tooltips, tables, dialogs, empty states, and microcopy.

```
Before                                   After
POPULATION 20.31M  TREASURY £843K        [pop-icon] 20.31M  [coin-icon] £843K (+0/d)
Declaring war lowers relations by 50     [relation-icon] -50  [exhaustion-icon] +2.0
and adds 2.0 war exhaustion.
```

## Before and after: Magnate

Real Godot captures from Magnate, a historical strategy game, before and after a UI refactor guided by this skill.

[![Magnate's main view before and after: a compact HUD and rail leave more room for the map.](assets/magnate/01-main-map-hud-comparisons.webp)](assets/magnate/01-main-map-hud-comparisons.webp)

**Main view and HUD.** Recurring labels give way to icons and aligned values, the play control shows the pause state, and the idle research banner no longer covers the map. [Close-up of the HUD](assets/magnate/01-hud-strip-details.webp).

<details>
<summary>Country ledger and diplomacy comparisons</summary>

### Country ledger

[![Magnate's country ledger before and after: a dense list becomes a paper ledger with treasury as the focal value.](assets/magnate/02-country-ledger-details.webp)](assets/magnate/02-country-ledger-comparisons.webp)

Treasury becomes the focal value; related figures are grouped and currency uses a consistent format. Click the image for the full view.

### Country diplomacy

[![Magnate's diplomacy panel before and after: the relationship and available actions lead the new document.](assets/magnate/03-diplomacy-details.webp)](assets/magnate/03-diplomacy-comparisons.webp)

The relationship comes first, actions use natural language, and the map-mode control no longer covers the panel. The new view focuses on the two countries rather than listing the target's third-party treaties and subjects. Click the image for the full view.

</details>

*Capture notes: 1920×1080 Godot 4.7.2 window captures, with the same country, date, camera, map mode, and language. The map colors and labels also changed on the refactor branch; those differences aren't part of the HUD or panel examples.*

## What it enforces

**Part 1 — Copy, diegetic & information discipline (rules 1–11)**

| # | Rule |
|---|------|
| 1 | A game is not a website or SaaS dashboard |
| 2 | Never leak engine internals, architecture, or dataset origins |
| 3 | Zero explanatory copy or disclaimers in main panels |
| 4 | Three-tier hierarchy: HUD → Panel → Tooltip |
| 5 | Prefer icons, tables, and chips over recurring text labels |
| 6 | Show state on the control, not in a status sentence |
| 7 | Disabled reasons go in the hover tooltip, never the panel body |
| 8 | One exact term — no `/`, `&`, or `|` hedging |
| 9 | Specific action verbs and calibrated confirmations |
| 10 | No zero/empty-state clutter (`Active Wars: 0`, `Eliminated: No`) |
| 11 | Consistent number formats, tabular numerals, gameplay-colored deltas |

**Part 2 — Visual craft & layout hygiene (rules 12–17)**

| # | Rule |
|---|------|
| 12 | No overlapping chrome; respect the viewport budget |
| 13 | Surface elevation over box-in-box borders |
| 14 | Real visual hierarchy — no flat key-value walls |
| 15 | Materiality and framed visual assets |
| 16 | Spacing rhythm, alignment, and overflow discipline |
| 17 | Clear affordance and game ergonomics |

Plus a 12-point pre-delivery checklist.

### Scope guard

The skill strips **UI chrome**, not game content. Event narratives, dialogue, diplomatic dispatches, card quotes, and encyclopedia entries stay intact.

### Direction first

If the repo has a `DESIGN.md` (or theme spec), the skill follows its palette, typography, and materiality strictly. It never imposes a fixed palette or generic dark-mode styling.

## Install

### One command, any agent (recommended)

```bash
npx skills add dethrandir/game-ui-discipline
```

The [skills CLI](https://github.com/vercel-labs/skills) (Node.js 22.20+) detects the coding agents on your machine and asks which ones to install into: Claude Code, OpenCode, Codex, Cursor, omp, Gemini CLI, and [75+ more](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

```bash
# Install to every detected agent, no prompts
npx skills add dethrandir/game-ui-discipline --all

# Install for all projects instead of just the current one
npx skills add dethrandir/game-ui-discipline -g

# Pick specific agents
npx skills add dethrandir/game-ui-discipline -a claude-code opencode codex
```

Skills are stored in `.agents/skills/game-ui-discipline/` (globally: `~/.agents/skills/`) and linked into each agent's own directory, so every tool picks them up automatically. Update or remove them later with:

```bash
npx skills update game-ui-discipline
npx skills remove game-ui-discipline
```

### Claude Code plugin

Claude Code users can also install through the plugin marketplace:

```text
/plugin marketplace add dethrandir/game-ui-discipline
/plugin install game-ui-discipline@game-ui-discipline
```

### Manual install

Copy the `skills/game-ui-discipline` folder into your harness's skills directory.

**Claude Code**

```bash
# Personal (all projects)
mkdir -p ~/.claude/skills/game-ui-discipline
curl -fsSL https://raw.githubusercontent.com/dethrandir/game-ui-discipline/main/skills/game-ui-discipline/SKILL.md \
  -o ~/.claude/skills/game-ui-discipline/SKILL.md

# Or project-scoped
mkdir -p .claude/skills/game-ui-discipline
cp skills/game-ui-discipline/SKILL.md .claude/skills/game-ui-discipline/SKILL.md
```

**OpenCode**

```bash
mkdir -p ~/.config/opencode/skill/game-ui-discipline
cp skills/game-ui-discipline/SKILL.md ~/.config/opencode/skill/game-ui-discipline/SKILL.md
```

Use `.opencode/skill/game-ui-discipline/SKILL.md` for a project-scoped install instead.

**Claude.ai / Claude Desktop**

Zip the `skills/game-ui-discipline` folder (with `SKILL.md` at its root) and upload it under **Settings → Capabilities → Skills**.

**Any other Agent Skills harness**

Place the folder wherever that harness discovers skills. Only `SKILL.md` is required.

## Usage

The description is written to trigger automatically when you build, refactor, or review a game interface. You can also invoke it by name:

```
Use game-ui-discipline to review the province panel.
```

Two modes:

- **Building / refactoring** — applies all rules while writing layout, styling, state, and copy.
- **Reviewing** — inspects every visible string, label, empty state, control, and layout region, and reports each violation as `Before -> After` with the rule number.

## Repository layout

```
.
├── .claude-plugin/
│   ├── marketplace.json      # Claude Code plugin marketplace
│   └── plugin.json           # plugin manifest
├── assets/magnate/            # README comparison images
├── skills/
│   └── game-ui-discipline/
│       └── SKILL.md          # the skill itself (frontmatter + rules)
├── README.md
├── LICENSE                   # MIT
└── .gitignore
```

The `skills/<name>/SKILL.md` layout is what `npx skills` scans, so adding another skill later only means adding another folder under `skills/`.

## License

[MIT](LICENSE) © 2026 Bekir Efe Öztürk
