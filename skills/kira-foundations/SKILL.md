---
name: kira-foundations
description: Universal, code-free visual and structural UI foundations covering attention hierarchy, base-4 spatial math, concentric corner geometry, OKLCH dual WCAG 2.2 AA and APCA contrast gates, typography and tabular-nums, anti-slop visual and microcopy red lines, and optional root DESIGN.md contracts. Use when establishing visual hierarchy, color ramps, typography scales, copy rules, or authoring a project DESIGN.md.
license: MIT
metadata:
  version: "1.0.0"
---

# Kira foundations

Universal, code-free visual, spatial, typographic, color, and anti-slop invariants that apply across Web, Desktop, and Mobile regardless of visual personality or framework.

## Non-negotiable floor

Every screen, token set, or `DESIGN.md` must clear these rules before any aesthetic override applies:

- **Dual contrast:** Pass both WCAG 2.2 AA (`4.5:1` text, `3.0:1` large text and control boundaries) and APCA (`|Lc| >= 75` body, `>= 60` secondary UI, `>= 45` display/strokes) in both light and dark polarities.
- **Spatial precision:** Use base-4 spacing, `outer_gap >= 2 * inner_gap`, and concentric corner math (`outer_radius = inner_radius + padding + stroke_width` up to `24` units).
- **Typography discipline:** Cap at two font families, descending heading scale, unitless line-height (`>= 1.4` on 3+ wrapped lines), `60` to `75` character reading measure, and `tabular-nums` on dynamic numbers.
- **Anti-slop red lines:** Zero emoji or AI sparkles in chrome, zero unrequested purple/indigo glow meshes, zero fake `01 / 02 / 03` sequence numbers, verb-first action labels, ON-state toggles, calm inline errors (zero `"Oops!"`), and Undo over confirmation for reversible edits.
- **Zero-config operation:** Read a root `DESIGN.md` if present, but never require or auto-create one unless the user asks.

## Reference guides (load on demand)

Load only the references needed for the current task:

- [references/hierarchy-and-spatial-math.md](references/hierarchy-and-spatial-math.md): Attention order, base-4 unit math, concentric corner geometry, optical alignment, and divider spacing.
- [references/color-and-dual-contrast.md](references/color-and-dual-contrast.md): Perceptual OKLCH ramps, role isolation, dual WCAG 2.2 AA and APCA `Lc` contrast gates, dark halation control, and Display P3 gamut discipline.
- [references/typography-and-numerals.md](references/typography-and-numerals.md): Two-family cap, role scale, unitless line-height, size-coupled `em` tracking, reading measure, `tabular-nums`, and punctuation rules.
- [references/anti-slop-and-copy.md](references/anti-slop-and-copy.md): Visual anti-slop red lines, banned AI prose vocabulary, verb-first action labels, ON-state toggles, calm inline recovery errors, and Undo-over-confirmation flows.
- [references/design-md-blueprint.md](references/design-md-blueprint.md): Operate with or without a root `DESIGN.md`, and emit or update a compact code-free `DESIGN.md` contract when asked.

## Sibling handoffs

- Pair with `kira-persona` to apply or author a six-axis visual personality on top of these invariants.
- Pair with `kira-tokens` for W3C DTCG `2025.10` token schemas, Context Dials, and Figma/FigCraft variable mapping.
- Pair with `kira-accessibility` for WCAG 2.2/3.0 outcomes, OS preference adaptations, and touch/pointer ergonomics.
- Pair with `kira-bahasa-guide` when writing or auditing Bahasa Indonesia UI copy or `COPY.md`.
- Run `kira-design-audit` before final handoff.
