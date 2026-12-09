# Changelog

All notable changes to `kira-design-system` appear in this file.

## 2.0.0 - 2026-12-09

### Breaking changes

- Removed all 50 legacy React, Vue, Tailwind v3, BEM, CSS Module, Storybook, and Vitest `rules/*.md` files. Framework implementation belongs to stack-specific development skills rather than the design system specification.
- Reorganized the skill into five code-free domain directories: `invariants/`, `tokens/`, `personalities/`, `components/`, and `dx/`.

### Added

- Eight Universal Invariant specifications covering spatial math, concentric corner geometry, OKLCH dual WCAG 2.2 AA and APCA `Lc` contrast gates, typography and `tabular-nums`, motion frequency budgets, Guest-in-OS ergonomics across Web, Desktop, and Mobile, WCAG 2.2 and WCAG 3 outcome accessibility, four mandatory OS preference adaptations, and anti-slop visual and microcopy guardrails.
- Three universal token specifications built on W3C DTCG `2025.10` Format, Color, and Resolver Modules with orthogonal modifiers for `personality`, `polarity`, `density`, and `platform`, plus FigCraft and Figma Variables mode mapping.
- Six built-in Personality Packs (`minimalism`, `brutalism`, `neobrutalism`, `typewriter`, `tactile-spatial`, and `editorial-print`) plus `personalities/_template.md` and `dx/authoring-personalities.md` for researching, blending, and persisting new personalities from a prompt.
- Sixteen code-free cross-platform Component and Workflow Behavioral Contracts, adding Command Palette, Popovers and Tooltips, Navigation Shells, Selection Controls, Agentic and AI Flows, Data Visualization, Split Panes and Workspaces, and Offline Sync and Recovery.
- Standalone execution workflow in `SKILL.md` and `dx/design-md-blueprint.md` that operates whether a target repository has a `DESIGN.md` file or none at all, paired with `dx/pre-delivery-audit.md`.

## 1.0.0 - 2026-01-01

- Initial 50-rule web React and Vue design system guidelines.
