# Kira design system

Version `2.0.0` is a universal, code-free design system specification for Web, Desktop, and Mobile interfaces.

## Architecture

Kira separates invariant human-factors requirements from swappable visual and kinetic personalities:

1. **Universal Invariants (`invariants/`).** Eight non-negotiable specifications covering visual hierarchy, base-4 spatial geometry, OKLCH color mathematics, dual WCAG 2.2 AA and APCA `Lc` perceptual contrast gates, typography and numerals, motion frequency budgets, Guest-in-OS cross-platform ergonomics, OS preference adaptations, and anti-slop visual and copy discipline.
2. **Universal Tokens (`tokens/`).** Three-tier W3C Design Tokens Community Group `2025.10` token schema, orthogonal Resolver Modifiers for `personality`, `polarity`, `density`, and `platform`, and bi-directional variable-mode mapping for FigCraft and Figma Variables.
3. **Personality Packs (`personalities/`).** Six starter packs covering `minimalism`, `brutalism`, `neobrutalism`, `typewriter`, `tactile-spatial`, and `editorial-print`, paired with `_template.md` for researching and adding new personalities via prompt.
4. **Behavioral Contracts (`components/`).** Sixteen code-free component and workflow specifications defining anatomy, allowed variants, state machines, input-modality behavior across Pointer, Touch, Keyboard, and Screen Reader, personality hooks, and mechanical violation checks.
5. **Designer and Agent DX (`dx/`).** Playbooks for operating with or without a project `DESIGN.md`, researching and authoring new personalities, and executing a pre-delivery audit across Web, Desktop, and Mobile.

## Directory map

- [SKILL.md](SKILL.md): Entry router and four-step execution workflow.
- [CHANGELOG.md](CHANGELOG.md): Release history.
- `invariants/`: Eight universal human-factors, perceptual, accessibility, and anti-slop specifications.
- `tokens/`: Three-tier DTCG `2025.10` schema, Resolver modifiers, and FigCraft and Figma mapping.
- `personalities/`: Six built-in Personality Packs plus `_template.md`.
- `components/`: Sixteen universal component and workflow contracts.
- `dx/`: Project `DESIGN.md` blueprint, personality research and authoring guide, and pre-delivery audit.

## Standards referenced

- W3C Web Content Accessibility Guidelines 2.2 Recommendation
- W3C Accessibility Guidelines 3.0 Working Draft, September 2026 outcome and severity model
- Advanced Perceptual Contrast Algorithm `Lc` readability thresholds
- W3C Design Tokens Community Group Format, Color, and Resolver Modules `2025.10`
- Apple Human Interface Guidelines 2026
- Google Material 3 Expressive Motion Physics and Token System 2026
- Microsoft Fluent 2 Desktop and Cross-Platform Ergonomics
