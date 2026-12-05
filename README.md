# Game UI Discipline

An [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that keeps AI-generated game interfaces from drifting into SaaS dashboards, wireframe walls, and explainer-text sludge.

It is a **craft and anti-slop discipline** for game UI: diegetic copy, three-tier information hierarchy, real visual elevation, and clean layout hygiene. It works for engine UIs (Godot, Unity, Unreal) and web/desktop stacks (React, Electron, Vite) alike — HUDs, panels, menus, tooltips, tables, dialogs, empty states, and microcopy.

```
Before                                   After
POPULATION 20.31M  TREASURY £843K        [pop-icon] 20.31M  [coin-icon] £843K (+0/d)
Declaring war lowers relations by 50     [relation-icon] -50  [exhaustion-icon] +2.0
and adds 2.0 war exhaustion.
```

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

The skill is a single `SKILL.md` file. Copy the folder into your harness's skills directory.

### Claude Code

```bash
# Personal (all projects)
mkdir -p ~/.claude/skills/game-ui-discipline
curl -fsSL https://raw.githubusercontent.com/dethrandir/game-ui-discipline/main/SKILL.md \
  -o ~/.claude/skills/game-ui-discipline/SKILL.md

# Or project-scoped
mkdir -p .claude/skills/game-ui-discipline
cp SKILL.md .claude/skills/game-ui-discipline/SKILL.md
```

### OpenCode

```bash
mkdir -p ~/.config/opencode/skill/game-ui-discipline
cp SKILL.md ~/.config/opencode/skill/game-ui-discipline/SKILL.md
```

Use `.opencode/skill/game-ui-discipline/SKILL.md` for a project-scoped install instead.

### Claude.ai / Claude Desktop

Zip the `game-ui-discipline` folder (with `SKILL.md` at its root) and upload it under **Settings → Capabilities → Skills**.

### Any other Agent Skills harness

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
├── SKILL.md      # the skill itself (frontmatter + rules)
├── README.md     # this file
├── LICENSE       # MIT
└── .gitignore
```

## License

[MIT](LICENSE) © 2026 Bekir Efe Öztürk
