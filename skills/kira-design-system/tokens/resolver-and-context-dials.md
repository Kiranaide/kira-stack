---
title: DTCG Resolver and orthogonal context dials
category: tokens
severity: Barrier
---

# DTCG Resolver and orthogonal context dials

To prevent a combinatorial explosion of token files across styles, themes, screen densities, and operating systems, Kira uses the **W3C DTCG `2025.10` Resolver Module** with four orthogonal modifier axes.

## The four orthogonal modifiers

Each modifier operates on a distinct slice of Tier 2 and Tier 3 tokens so axes compose cleanly in deterministic order:

| Resolution order | Modifier ID | Allowed values | Token subset owned by this modifier |
| --- | --- | --- | --- |
| `1` (Base load) | Base & default semantic sets | Always loaded | Tier 1 `base.*` scales and fallback neutral Tier 2 structure |
| `2` | **`personality`** | `minimalism`, `brutalism`, `neobrutalism`, `typewriter`, `tactile-spatial`, `editorial-print`, or user-authored slug | `radius.*`, `stroke.width.*`, `depth.*`, `type.family.*`, `type.scale.*`, `motion.*`, and personality hue/chroma ramps |
| `3` | **`polarity`** | `light`, `dark`, `light-high-contrast`, `dark-high-contrast` | `color.canvas.*`, `color.panel.*`, `color.text.*`, `color.stroke.*`, `color.accent.*`, `color.status.*`, and dark shadow-ring alpha values |
| `4` | **`density`** | `compact`, `balanced`, `spacious` | `space.*` layout multipliers, table row heights, card insets, and section gaps |
| `5` | **`platform`** | `web`, `desktop`, `mobile` | Unit output mapping (`rem`/`px`, `pt`, `dp`/`sp`, `epx`), minimum interactive hit-target tokens (`28` vs `44` vs `48` units), and native font fallback stacks |

## Context dial specifications

### 1. Density dial (`compact` | `balanced` | `spacious`)

- **`compact` (Dense tools, IDEs, trading or operations consoles, desktop multi-pane apps):** Base control height `28` to `32` units on fine pointers (`44` invisible hit target preserved on touch), card inset `12` units, section gap `16` to `24` units, excludes heavy decorative blur.
- **`balanced` (Default product SaaS, consumer apps, settings, workflows):** Base control height `36` units on fine pointers (`44pt` / `48dp` on touch), card inset `16` to `20` units, section gap `24` to `32` units.
- **`spacious` (Editorial reading, portfolios, onboarding, marketing landing pages):** Base control height `40` to `48` units, container inset `24` to `32` units, section gap `48` to `80` units, wide asymmetric margins around `65` character prose columns.

### 2. Polarity dial (`light` | `dark` | `light-high-contrast` | `dark-high-contrast`)

- Every Personality Pack must define verified light and dark polarities plus deterministic high-contrast step-ups.
- Even personalities associated with warm paper (`typewriter` or `editorial-print`) or vivid cream (`neobrutalism`) must define a true dark polarity (such as warm charcoal ink-slate `L = 0.14, C = 0.01, H = 75` with desaturated archival cream ink `L = 0.92`) rather than refusing dark mode or inverting colors blindly.

### 3. Platform dial (`web` | `desktop` | `mobile`)

- Resolves physical ergonomics without breaking the chosen personality's visual identity.
- On `mobile`, enforces `16` unit input text minimum, `44pt` / `48dp` touch targets, `8` unit target separation, and safe-area inset tokens.
- On `desktop`, enables compact `28` to `32` unit pointer controls, window-inactive chrome muting tokens, and keyboard accelerator hints.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Separate monolithic token trees duplicated for `neobrutalism-dark-mobile` and `neobrutalism-light-desktop` | Factor tokens into the four orthogonal Resolver modifiers (`personality`, `polarity`, `density`, `platform`) |
| `density: compact` shrinks touch target hit boxes to `28` units on mobile phones | Keep visual compactness if needed, but let the `platform: mobile` modifier enforce `44pt` / `48dp` minimum hit bounds |
| A custom personality defines only a light cream palette and breaks when OS dark polarity activates | Author both `light` and recalibrated `dark` polarity token sets for every personality |
| `polarity` runs before `personality` in the resolver and gets clobbered by hardcoded light colors inside the personality pack | Keep `personality` palette primitives parameterized so `polarity` resolves after `personality` |
