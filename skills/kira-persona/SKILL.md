---
name: kira-persona
description: Seven pluggable visual and kinetic UI Personality Packs (minimalism, brutalism, neobrutalism, typewriter, tactile-spatial, editorial-print, japanese-neo-swiss) plus a six-axis authoring and blending workflow constrained by universal accessibility and contrast invariants. Use when choosing, applying, blending, or authoring a visual aesthetic or personality pack for Web, Desktop, or Mobile interfaces.
license: MIT
metadata:
  version: "1.0.0"
---

# Kira persona

Pluggable visual and kinetic Personality Packs that lock six orthogonal expression axes together — corner and stroke geometry, depth and material, OKLCH palette polarity, typographic rhythm, motion physics, and default spatial density — while respecting unbreakable accessibility and ergonomics invariants.

## Non-negotiable floor

No personality pack or runtime blend may override these floors:

- **Dual contrast verified:** Both light and dark polarities pass WCAG 2.2 AA (`4.5:1` text, `3.0:1` large text/controls) and APCA (`|Lc| >= 75` body, `>= 60` secondary, `>= 45` display/strokes).
- **Zero muddy averaging on blends:** Assign one clean parent owner per axis when blending styles; never average incompatible physics (such as a `0px` hard shadow and a `20px` blur into a generic `10px` shadow).
- **Four OS preference modes:** Every personality defines deterministic Reduced Motion, Reduced Transparency, High/Forced Contrast, and `200%` text scaling fallbacks.
- **Modality and state completeness:** Touch/pointer hit targets (`44pt`/`48dp`/`28–32px` with `24px` floor) and full interactive state cycles remain intact.

## Resolution rules

1. If the user names a built-in pack below, load that file from `references/`.
2. Otherwise, check the project root for `DESIGN.md` and follow its declared personality and overrides.
3. If the user names an unlisted style or a blend, follow [references/authoring-personalities.md](references/authoring-personalities.md) to synthesize a six-axis profile constrained by invariants, apply it immediately, and offer in one sentence at the end to save it into `references/`.
4. If neither the user nor `DESIGN.md` specifies a style: propose a domain-fitted personality in one sentence for a greenfield product or redesign, and default to [references/minimalism.md](references/minimalism.md) on quick fixes or audits.

## Built-in personality packs (load on demand)

- [references/minimalism.md](references/minimalism.md): Quiet Swiss and Linear precision — low-chroma OKLCH neutrals, concentric radii, `1px` translucent shadow rings, zero-bounce `< 220ms` ease-out.
- [references/brutalism.md](references/brutalism.md): Raw structural honesty — `0px` corners, exposed `1px` collapsed cell grids, stark monochrome plus one signal hue, `0ms` instant polarity cuts.
- [references/neobrutalism.md](references/neobrutalism.md): Graphic offset utility — `2px` to `3px` solid ink borders, `4px 4px 0` zero-blur hard shadows that collapse by `2px` on press, vivid fills on warm cream.
- [references/typewriter.md](references/typewriter.md): Mechanical analog cadence — archival paper tint, carbon-ribbon ink, `1px` ledger rules, flush-left two-weight monospace or slab-serif rhythm, discrete `steps(4)` snaps.
- [references/tactile-spatial.md](references/tactile-spatial.md): Physical momentum craft — composite spring tokens, flick-dismiss sheets, concentric squircles, translucent blur reserved strictly for floating navigation bars.
- [references/editorial-print.md](references/editorial-print.md): Broadsheet typographic authority — high-contrast display serif scale jumps, asymmetric multi-column grids, top-ruled open modules, Tufte high data-ink tables and charts.
- [references/japanese-neo-swiss.md](references/japanese-neo-swiss.md): Architectural grid tension and *Ma* — sharp `0px` hairline bands, `35%`–`50%` active void, asymmetric column rails, one subject-sampled signature accent, extreme neo-grotesk + JP Gothic scale contrast, and one intentional edge-bleed overlap.

## Authoring and blending

- [references/authoring-personalities.md](references/authoring-personalities.md): Research a design movement, decompose it across all six axes, verify invariant compliance, and blend or persist a new Personality Pack.
- [references/_template.md](references/_template.md): Mandatory schema and invariant verification gate for new Personality Packs.

## Sibling handoffs

- Pair with `kira-foundations` for universal contrast, spatial math, typography, and `DESIGN.md` persistence.
- Pair with `kira-tokens` for DTCG `2025.10` Resolver Context Dials (`polarity`, `density`, `platform`).
- Pair with `kira-motion` for frequency-gated timing and physics laws.
- Run `kira-design-audit` to verify personality purity and zero `Barrier` violations.
