# Changelog

All notable changes to `kira-stack` appear in this file.

## 1.0.0 - 2026-12-11

### Added

- **Added `japanese-neo-swiss` Personality Pack** to `kira-persona`: fuses Josef Müller-Brockmann's Swiss International Typographic grid with contemporary Tokyo editorial *Ma* / *Fukinsei* spatial tension, sharp `0px` hairline bands, one subject-sampled signature accent (dual-contrast-verified Sky Cerulean and Vermilion Crimson presets), neo-grotesk + Japanese Gothic scale contrast, and restrained geometric editorial wayfinding.

### Modular architecture & front-door router

- **Added `kira-mode` (`v1.0.0`)**: Front-door orchestrator and playbook router inspired by `poteto-mode`. Matches tasks against 8 structured playbooks, copies steps into the active task list for multi-step work, loads only required atomic skills on demand, auto-detects Bahasa Indonesia context (`kira-bahasa-guide`), and enforces pre-delivery audit gates.
- **Split `kira-design-system` into 8 standalone-safe atomic skills (`v1.0.0`)**:
  - `kira-foundations`: Hierarchy, spatial math, OKLCH dual contrast, typography, anti-slop rules, and `DESIGN.md` blueprint.
  - `kira-persona`: Six built-in visual Personality Packs plus six-axis authoring and runtime blending.
  - `kira-tokens`: W3C DTCG `2025.10` three-tier schema, Resolver Context Dials, and FigCraft/Figma variable mapping.
  - `kira-motion`: Frequency-gated motion physics, easing/spring laws, and Reduced Motion floor.
  - `kira-accessibility`: WCAG 2.2 AA + WCAG 3.0 outcomes, four OS preference adaptations, and Guest-in-OS ergonomics.
  - `kira-ui-components`: Eleven core UI control and navigation shell behavioral contracts.
  - `kira-workflow-patterns`: Five complex workflow contracts (data views, data visualization, agentic AI flows, split panes, offline sync).
  - `kira-design-audit`: Pre-delivery `Barrier` / `Friction` verification checklist and report format.
- **Standalone safety**: Embedded concise non-negotiable invariant floors inside every atomic `SKILL.md` and replaced cross-folder relative links with sibling skill-name handoffs.
- **Unified versioning**: Normalized `kira-bahasa-guide` to `v1.0.0` and updated its pairing documentation for `kira-mode` and the atomic `kira-*` suite.
- **Removed legacy monolith**: Removed `skills/kira-design-system/` to eliminate duplication and router ambiguity.
