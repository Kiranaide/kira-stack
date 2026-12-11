---
title: Researching, blending, and authoring personalities
category: dx
severity: Friction
---

# Researching, blending, and authoring personalities

Kira's Personality Registry is extensible by prompt. Users can request a brand-new Personality Pack (`Add a swiss-railway personality to kira-persona`) or invoke an ad-hoc aesthetic or blend at runtime (`Use typewriter blended with brutalism`).

## Workflow 1: Adding a new Personality Pack to the skill

When asked to add a new personality `<slug>` into `references/<slug>.md`, never invent superficial clichés from memory. Follow this five-step research and verification protocol:

1. **Research primary visual lineage.** Investigate historical and contemporary primary references for the requested design movement: physical materials, print or hardware origins, canonical typography pairings, spatial grid ratios, and kinetic behavior. Identify what makes the movement authentic versus what looks like a cheap parody.
2. **Decompose across the six orthogonal axes.** Map every finding into the exact six axes defined in [_template.md](_template.md):
   - Axis 1: Corner and stroke geometry (`radius.*`, `stroke.width.*`)
   - Axis 2: Depth and material (`depth.*`, layering, texture or translucency boundaries)
   - Axis 3: Perceptual OKLCH palette across both `light` and `dark` polarities (plus high-contrast step-ups)
   - Axis 4: Typographic voice, font pairing, weight ceiling, tracking, and alignment rules
   - Axis 5: Motion physics (`motion.duration.*`, `motion.easing.*` or discrete steps, `motion.spring.*`, and `motion.press.*`)
   - Axis 6: Default spatial density and grid structure
3. **Run the Invariant Gate.** Verify that the candidate personality breaks zero universal invariants (see `kira-foundations`, `kira-accessibility`, and `kira-motion`):
   - Compute both WCAG 2.2 AA luminance ratios and APCA `|Lc|` perceptual contrast across every text and control pair in both light and dark polarity. If an authentic historical palette uses low-contrast gray ink on cream paper, adjust OKLCH `L` until `4.5:1` and `|Lc| >= 75` pass while preserving the paper's hue `H` and low chroma `C`.
   - Define deterministic behaviors for all four OS preference modes: Reduced Motion, Reduced Transparency, High and Forced Contrast, and 200 percent text scaling.
   - Confirm hit-target floors (`44pt`, `48dp`, `28` to `32` pointer with `24` minimum) and anti-slop exclusions remain intact.
4. **Define Component Personality Hooks and Anti-Patterns.** Specify how core components (`actions`, `containers-and-cards`, `text-inputs`, `dialogs-and-sheets`, `feedback-and-status`) express the personality, and list 4 to 6 caricatures or anti-patterns that agents must avoid when applying the style.
5. **Register the pack.** Write `references/<slug>.md` following [_template.md](_template.md), add a one-line entry under `## Built-in personality packs` in [SKILL.md](../SKILL.md), and record the addition in the repository `CHANGELOG.md`.

## Workflow 2: Ephemeral runtime synthesis and blending

When a user asks for an unlisted style or a blend on a task without asking to modify the skill:

1. Designate **one dominant parent axis owner** per axis rather than averaging numbers into mud. For example, when blending `typewriter` with `brutalism`, take `brutalism`'s `0` radius, exposed `1` unit full-bleed structural grid, and `0ms` hard polarity-invert active states, while taking `typewriter`'s archival paper-and-ribbon OKLCH palette and monospace two-weight typographic rhythm. Never average a `0` unit shadow and a `20` unit soft blur into a generic `10` unit drop shadow.
2. Verify the blended six-axis profile against the dual contrast gate and all Universal Invariants before applying it.
3. Deliver the work using the synthesized profile, and close with one concise line offering to persist the profile into `references/<slug>.md` if the user wants to reuse it.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| New personality authored from stereotypes without primary-source lineage research | Research real physical, print, or interface exemplars first and anchor all six axes in concrete mechanics |
| Blended style averages soft shadows with hard Neobrutalist borders, producing muddy Franken-UI | Assign one clean archetype mechanism per axis instead of averaging incompatible physics |
| Aesthetic pack ships a moody low-contrast palette (`3.1:1`, `|Lc| = 48`) for body copy in the name of style | Shift OKLCH `L` separation until `4.5:1` WCAG and `|Lc| >= 75` pass; invariants always outrank style |
| New pack written to `references/<slug>.md` without linking it in `SKILL.md` | Register every new pack in `SKILL.md` so future runs discover it |
