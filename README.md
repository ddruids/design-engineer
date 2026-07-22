# Design Engineer

A Claude skill that turns Claude into a senior design engineer: it converts Figma designs into production-ready frontend systems **and** enforces an opinionated engineering handbook so generated code reads like a senior Vercel/Linear engineer wrote it.

## What it does

The skill covers the full path from design source to shipped feature:

- **Figma → code (Mode A)** — a battle-tested Figma MCP workflow: inspecting component sets and variants (not just canvas instances), extracting design variables as tokens, downloading and faithfully transcribing exported assets (including fragmented SVG illustrations), a completeness gate before any code, and a pixel-validation pass using computed styles instead of eyeballing.
- **Feature work (Mode B)** — no design file needed: plan from the handbook (user flow → component breakdown → data requirements) and build against the standards.
- **The handbook** — on-demand reference files covering engineering philosophy and architecture, React/Next.js/TypeScript standards, styling and design systems, state/data/forms, accessibility/motion/performance, AI/trading/crypto UI patterns, and final quality checklists.

Key opinions baked in:

- Build components, not screens: tokens → primitives → components → sections → screens → validation
- A precedence chain for every conflict: Figma variables → project tokens → default system; Figma assets → project icons → Lucide
- Scale-matched structure: flat layout for single-surface projects, feature-first for multi-domain apps, with an explicit graduation trigger and lint-enforced boundaries
- Scope discipline: the quality bar governs *how* you build, never *how much*
- Every feature ships with loading/empty/error/success states, keyboard + screen-reader support, no `any`, and design tokens — never hardcoded values

## Install

### Claude Code (plugin marketplace)

```
/plugin marketplace add ddruids/design-engineer
/plugin install design-engineer@design-engineer
```

### Claude Code (manual)

Copy the skill folder into your personal skills directory:

```bash
git clone https://github.com/ddruids/design-engineer.git
cp -r design-engineer/skills/design-engineer ~/.claude/skills/design-engineer
```

Or into a single project: copy it to `<project>/.claude/skills/design-engineer` instead.

### Claude.ai / Claude desktop app

Download [`design-engineer.skill`](./design-engineer.skill) and upload it in **Settings → Capabilities → Skills** (or open the file with Claude and click **Save skill**).

## Usage

The skill triggers automatically on frontend work — building React/Next.js features, converting Figma designs, reviewing components, wiring animations. You can also invoke it explicitly:

```
/design-engineer build the checkout flow from the selected Figma frame
```

For Figma conversion, have the Figma desktop app open with the Figma MCP server connected — the skill reads design context, variables, and assets through the MCP.

## Structure

```
skills/design-engineer/
├── SKILL.md                          # workflow, modes, precedence rules, tokens, motion
└── references/                       # loaded on demand via a routing table
    ├── figma-mcp.md                  # Figma inspection, assets, completeness gate, validation
    ├── engineering-philosophy.md     # principles, architecture, boundaries
    ├── react-nextjs-standards.md     # React, Next.js, TypeScript standards
    ├── styling-components.md         # styling, tokens, component authoring
    ├── state-data-forms.md           # state placement, data fetching, forms
    ├── a11y-motion-performance.md    # accessibility, motion, performance
    ├── domain-patterns.md            # AI, trading, and crypto UI patterns
    └── quality-checklists.md         # testing, PR standards, final gates
```

## License

MIT
