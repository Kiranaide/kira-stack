---
name: kira-tokens
description: W3C DTCG 2025.10 three-tier design token architecture, orthogonal Resolver Context Dials (personality, polarity, density, platform), and FigCraft/Figma Variables collection mapping across OKLCH color, typography, spacing, geometry, depth, and dual motion physics. Use when designing, auditing, exporting, or syncing design tokens and design-tool variables.
license: MIT
metadata:
  version: "1.0.0"
---

# Kira tokens

Three-tier W3C DTCG `2025.10` token hierarchy, orthogonal Resolver modifier order, and code-free design-tool variable mapping for FigCraft and Figma Variables.

## Non-negotiable floor

- **Strict three-tier separation:** Tier 1 (`Base Values`) never appears directly in components; Tier 2 (`Semantic Roles`) carries intent and polarity; Tier 3 (`Component Slots`) binds controls to semantic roles.
- **Perceptual OKLCH color:** Author color ramps in OKLCH with verified dual WCAG 2.2 AA and APCA `Lc` contrast across light, dark, and high-contrast polarities; zero raw unverified hex overrides.
- **Deterministic Resolver order:** Resolve orthogonal modifiers in fixed order: `personality` -> `polarity` (`light`, `dark`, `high-contrast`) -> `density` (`compact`, `balanced`, `spacious`) -> `platform` (`web`, `desktop`, `mobile`).
- **Role isolation:** Never collide `color.primary` (interactive accent) with `color.text.primary` (body copy), and never mix neutral gray temperatures inside one polarity.

## Reference guides (load on demand)

- [references/dtcg-three-tier-schema.md](references/dtcg-three-tier-schema.md): Three-tier W3C DTCG `2025.10` token hierarchy covering Base Values, Semantic Roles, and Component Slots across OKLCH color, type, space, geometry, depth, and dual motion physics.
- [references/resolver-and-context-dials.md](references/resolver-and-context-dials.md): Orthogonal DTCG `2025.10` Resolver modifier order for `personality`, `polarity`, `density`, and `platform`.
- [references/design-tool-mapping.md](references/design-tool-mapping.md): Variable collection and mode mapping for FigCraft and Figma Variables.

## Sibling handoffs

- Pair with `kira-foundations` for OKLCH contrast gates, spatial math, and `DESIGN.md` semantic token tables.
- Pair with `kira-persona` for six-axis personality token sets.
- Pair with `kira-motion` for frequency-gated duration, easing, and spring physics token values.
