---
title: Personality pack template and invariant gate
category: personalities
severity: Barrier
---

# Personality pack template

Copy this structure whenever authoring a new Personality Pack in `personalities/<slug>.md` via [dx/authoring-personalities.md](../dx/authoring-personalities.md). Every field below is mandatory, zero framework or markup code is allowed, and all contrast numbers must be mathematically verified before saving.

## Required sections

1. **Identity and lineage:** One short paragraph naming the historical, material, or typographic movement behind the personality, the product domains where it excels, and the product domains where it hurts usability.
2. **Six-axis specification table:** Exact DTCG semantic values across all six orthogonal expression axes:
   - **Axis 1: Corner and stroke geometry** (`radius.*`, `stroke.width.*`, concentric nesting rule)
   - **Axis 2: Depth and material** (`depth.*`, elevation model, blur or texture boundaries)
   - **Axis 3: Perceptual OKLCH palette** (neutral hue temperature, accent coordinate, verified `light` and `dark` polarity token pairs with measured WCAG 2.2 ratios and APCA `|Lc|` values)
   - **Axis 4: Typographic rhythm** (font family roles, weight ceiling, scale jump ratio, tracking, alignment, and whether compact `12` to `14` unit stamped uppercase metadata is authorized)
   - **Axis 5: Motion physics** (curve, spring, or discrete-step mechanism, duration budget, and active press mechanic)
   - **Axis 6: Default spatial density** (`compact`, `balanced`, or `spacious` baseline plus grid discipline)
3. **Four OS preference adaptations:** Explicit deterministic behavior for Reduced Motion, Reduced Transparency, High and Forced Contrast, and 200 percent text scaling.
4. **Component personality hooks:** Concrete rules for how `actions`, `containers-and-cards`, `text-inputs`, `dialogs-and-sheets`, and `feedback-and-status` express this personality without breaking their behavioral state machines.
5. **Anti-caricature and violation to fix audit:** Five to six common parody mistakes agents make when imitating this style and their exact mechanical fixes.

## Invariant verification gate before saving a pack

| Check | Pass threshold |
| --- | --- |
| Body text contrast in both `light` and `dark` polarity | WCAG `>= 4.5 : 1` and APCA `|Lc| >= 75` |
| Secondary UI text contrast in both `light` and `dark` polarity | WCAG `>= 4.5 : 1` and APCA `|Lc| >= 60` |
| Display text and control boundary contrast (`color.stroke.control`, `color.stroke.focus`) | WCAG `>= 3.0 : 1` and APCA `|Lc| >= 45` (`dark` control stroke requires OKLCH `L >= 0.55` on `L = 0.15` canvas) |
| Neutral ramp coherence | Single hue temperature across all neutral steps; zero warm-cool mixing |
| Keyboard and `100+/day` action speed | `0ms` instant across every personality |
| Modality hit-target floors | `44pt` iOS, `48dp` Android, `28` to `32` pointer with `24` absolute floor |
| Zero code blocks and zero AI-slop tells | Pure behavioral and token tables; zero emoji, sparkles, or banned `unslop` prose |
