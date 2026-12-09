---
title: Design tool variable mapping for FigCraft and Figma
category: tokens
severity: Friction
---

# Design tool variable mapping for FigCraft and Figma

Design tools and token resolvers must share exact variable names and mode axes so handoff requires zero guesswork or manual hex copying.

## Collection architecture

Map Kira's three token tiers and four Resolver modifiers into four variable collections in **FigCraft** and **Figma Variables**:

| Collection name | Modes | Variables contained | Visibility rule |
| --- | --- | --- | --- |
| `01 Base Primitives` | Single mode (`Value`) | Raw OKLCH / P3 / sRGB ramps, base-4 numeric scale, font family names, modular scale numbers | Hide from component property pickers so designers cannot bind raw primitives directly |
| `02 Personality` | One mode per installed pack (`Minimalism`, `Brutalism`, `Neobrutalism`, `Typewriter`, `Tactile Spatial`, `Editorial Print`, plus custom packs) | Corner radius tokens, stroke widths, shadow offset and blur parameters, display/body/mono font bindings, and motion timing/spring metadata | Exposed for frame-level or page-level aesthetic switching |
| `03 Polarity` | `Light`, `Dark`, `Light High Contrast`, `Dark High Contrast` | All `color.canvas.*`, `color.panel.*`, `color.text.*`, `color.accent.*`, `color.stroke.*`, and `color.status.*` semantic aliases | Exposed on root frames and preview matrices |
| `04 Ergonomics` | `Desktop Fine`, `Web Balanced`, `Mobile Touch` combined with `Compact`, `Balanced`, `Spacious` | Control min-heights, hit-target padding, card insets, section gaps, and input font-size floors | Applied per target device frame |

## Naming and hygiene rules

1. **Slash-path parity with DTCG dot-paths.** Convert DTCG dot paths directly to design-tool slash groups (`color.accent.solid` maps one-to-one with `color/accent/solid`). Never invent tool-only names such as `Primary Blue Button` that diverge from the DTCG schema.
2. **Zero unbound literals on production frames.** Every fill, stroke, corner radius, gap, padding, and text style in a component or screen frame must bind to a semantic variable or text role. Rounded exceptions exceeding `2` units must be flagged for review rather than silently added as new one-off variables.
3. **Color space fidelity.** In FigCraft, author colors natively in OKLCH or Display P3 with verified sRGB fallbacks. In Figma, sync wide-gamut Display P3 documents from the DTCG OKLCH source via Tokens Studio or DTCG import/export so perceptual lightness steps remain mathematically uniform across hues.
4. **State matrix completeness on canvas.** Every master component set in FigCraft or Figma must draw all behavioral states (`Idle`, `Hovered`, `Focused-Visible`, `Pressed`, `Selected`, `Disabled`, `Loading`, `Invalid`) plus a realistic worst-case string length variant and an empty/error state for data containers.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Component layer in Figma or FigCraft binds directly to `01 Base Primitives/blue/500` | Rebind to `03 Polarity/color/accent/solid` and hide `01 Base Primitives` from publishing |
| Design tool variable named `Brand/Main-Color` while DTCG schema uses `color.accent.solid` | Align slash path exactly to `color/accent/solid` |
| Component sticker sheet draws only the default `Idle` state with three-word placeholder labels | Draw all interactive states plus long-label overflow and `Invalid` / `Loading` states |
| Shadows defined as local unbound layer effects that vanish when switching from Minimalism to Neobrutalism | Bind elevation effects to `02 Personality` depth tokens (`depth/raised`, `depth/floating`) |
