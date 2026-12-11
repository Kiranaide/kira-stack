---
title: W3C DTCG 2025.10 three-tier token schema
category: tokens
severity: Barrier
---

# W3C DTCG 2025.10 three-tier token schema

Kira models all visual and kinetic decisions using the stable **W3C Design Tokens Community Group Format and Color Modules (`2025.10`)** organized in a strict three-tier dependency graph.

## The three-tier contract

1. **Tier 1: Base Values (`base.*`).** Context-agnostic raw scales: OKLCH color ramps, numeric spacing steps, font family stacks, modular type sizes, raw spring constants, and cubic-bezier coordinates. Components never reference `base.*` tokens directly.
2. **Tier 2: Semantic Roles (`color.*`, `type.*`, `space.*`, `radius.*`, `stroke.*`, `depth.*`, `motion.*`).** Intent-driven aliases pointing solely at Tier 1 tokens. Multi-personality and light-dark polarity switches happen almost entirely at Tier 2.
3. **Tier 3: Component Slots (`button.*`, `card.*`, `input.*`, `sheet.*`, `toast.*`).** Narrowly scoped overrides pointing at Tier 2 semantic roles when a specific personality customizes one control class, such as `button.press.translate` in Neobrutalism.

Every DTCG token entry declares an explicit or group-inherited `$type`, a structured `$value` or `{tier.path}` alias reference, an optional `$description` stating usage constraints, and `$deprecated` metadata during migrations.

## Canonical Tier 2 semantic token inventory

### 1. Color roles (`$type: color`, authored in OKLCH)

| Token path | Role | Invariant constraint |
| --- | --- | --- |
| `color.canvas.default` | Root page or window background | Anchors polarity lightness (`L >= 0.96` light, `L = 0.11` to `0.16` dark; `L = 0` or `1` in stark Brutalism) |
| `color.canvas.subtle` | Secondary region, sidebar, or recessed well | Separates from `canvas.default` by `0.03` to `0.05` OKLCH `L` |
| `color.panel.raised` | Cards, dialogs, popovers, menus, floating sheets | Pairs with `depth.raised` or `stroke.default` |
| `color.panel.overlay` | Modal backdrop scrim | Uses pure neutral alpha without hue tint |
| `color.text.primary` | Body copy, headings, primary control labels | Passes `4.5:1` WCAG and `|Lc| >= 75` against its host background |
| `color.text.secondary` | Supporting descriptions, metadata, timestamps | Passes `4.5:1` WCAG and `|Lc| >= 60` against its host background |
| `color.text.muted` | Disabled labels and non-essential hints | Never used for required instructions |
| `color.text.on-accent` | Foreground ink on solid `color.accent.solid` fills | Verified per personality against `color.accent.solid` |
| `color.accent.solid` | Primary filled action background and active selection marker | Assigned to at most one primary action per container |
| `color.accent.hovered` | Pointer hover shift on `color.accent.solid` | Shifts OKLCH `L` by `0.04` to `0.06` while holding `H` constant |
| `color.accent.pressed` | Active press shift on `color.accent.solid` | Shifts OKLCH `L` by `0.08` to `0.10` |
| `color.accent.subtle` | Tinted selection row or subtle accent badge fill | Pairs with `color.accent.text` passing `4.5:1` and `|Lc| >= 60` |
| `color.stroke.subtle` | Structural dividers, table rules, passive card edges | Exempt from `3:1` only when purely decorative |
| `color.stroke.control` | Text input borders, unchecked checkboxes, switch tracks | Must pass `3.0:1` WCAG and `|Lc| >= 45` against adjacent background |
| `color.stroke.focus` | Keyboard `:focus-visible` indicator ring | Must pass `3.0:1` WCAG against adjacent area |
| `color.status.{danger,warning,success,info}.{solid,subtle,text,stroke}` | Semantic validation and system status roles | At least `15` OKLCH hue degrees from `color.accent.solid`; paired with non-color icon or text |

### 2. Geometry, stroke, and depth roles

| Token path | DTCG `$type` | Purpose across personalities |
| --- | --- | --- |
| `radius.{none,xs,sm,md,lg,pill}` | `dimension` | Collapses to `0` in Brutalism, tight `0` to `4` units in Neobrutalism and Typewriter, concentric `6` to `16` units in Minimalism and Tactile-Spatial |
| `stroke.width.{none,hairline,control,heavy,focus}` | `dimension` | `1` unit hairline in Minimalism and Editorial, `2` to `3` units solid in Neobrutalism |
| `depth.{flat,raised,floating,modal}` | `shadow` | Translucent multi-layer ring plus ambient blur in Minimalism; `0` in Brutalism and Typewriter; `4` unit zero-blur solid offset in Neobrutalism |

### 3. Dual motion physics roles

Because personalities span physical springs, fast curves, discrete mechanical steps, and `0ms` cuts, Kira defines two complementary motion token families:

| Token path | DTCG `$type` | Structure and usage |
| --- | --- | --- |
| `motion.duration.{instant,fast,normal,overlay,deliberate}` | `duration` | `0ms` keyboard and Brutalist cuts; `100ms` to `160ms` press; `180ms` to `240ms` popovers; `260ms` to `400ms` sheets; `1800ms` hold-to-confirm |
| `motion.easing.{out,in-out,drawer,linear,step-mechanical}` | `cubicBezier` or `number` step count | Custom strong ease-out `[0.23, 1, 0.32, 1]`, ease-in-out `[0.77, 0, 0.175, 1]`, drawer `[0.32, 0.72, 0, 1]`, or discrete `steps(3..6)` in Typewriter |
| `motion.spring.{snappy,spatial,sheet}` | Composite (`stiffness`, `damping`, `mass`, `bounce`) | Critically damped `bounce: 0` (`stiffness: 420, damping: 38, mass: 1`) by default; momentum `bounce: 0.15` (`stiffness: 320, damping: 28, mass: 1`) strictly for `tactile-spatial` gesture sheets |
| `motion.press.{scale,translate-x,translate-y}` | `number` / `dimension` | `scale: 0.97` in Minimalism and Tactile-Spatial; `scale: 1.0` with `2` unit shadow-collapsing offset in Neobrutalism; `0ms` invert in Brutalism |

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Component contract points directly at `base.blue.600` or a raw hex code | Point the component at a Tier 2 semantic token such as `color.accent.solid` |
| Token file mixes `color.primary` for brand blue with `color.text.primary` for dark ink | Rename brand tokens to `color.accent.*` |
| Motion schema defines only cubic-bezier durations and cannot express spring momentum or discrete Typewriter steps | Include both `motion.spring.*` composite parameters and `motion.easing.step-mechanical` discrete step counts |
| Alias graph contains a circular `{a} -> {b} -> {a}` reference or untyped value | Validate acyclic resolution and explicit DTCG `$type` inheritance across all three tiers |
