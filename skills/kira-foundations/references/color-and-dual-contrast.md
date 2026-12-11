---
title: Perceptual color and dual contrast
category: invariants
severity: Barrier
---

# Perceptual color and dual contrast

Author all color ramps in perceptual **OKLCH** (`L` perceived lightness `0` to `1`, `C` chroma `0` to `0.4`, `H` hue angle `0` to `360` degrees, plus `alpha`). Never build ramps by shifting HSL lightness by eye.

## Ramp and role discipline

1. **Ramps, not loose swatches.** Every palette consists of one neutral ramp, one locked accent ramp, and only the semantic status ramps the product actually renders for danger, warning, success, and info. Add a second accent ramp only when two non-status concepts must remain distinguishable at a glance.
2. **One neutral temperature per palette.** Lock the neutral ramp to a single hue temperature across the entire interface: warm stone around `H = 60` to `85` with `C <= 0.015`, cool zinc or slate around `H = 240` to `265` with `C <= 0.015`, or pure achromatic `C = 0`. Never mix warm grays and cool grays on the same screen.
3. **Constant perceived hue and finer light-end steps.** Hold `H` constant across a ramp, peak `C` in the mid-tones, and step `L` finely by `0.03` to `0.05` at the light background end so subtle fills, hover states, and hairlines stay distinct without muddiness.
4. **Minimum `15` degree hue separation.** Keep every status hue at least `15` OKLCH degrees away from the brand accent hue. If the brand accent is red or amber, distinguish destructive or warning actions through explicit iconography, shape, and border treatment in addition to contrast.
5. **Reserve `primary` for hierarchy, `accent` for brand.** Name brand tokens `color.accent.*` and hierarchy tokens `color.text.primary` and `color.text.secondary`. Never define both `color.primary` and `color.text.primary`, which creates ambiguity between brand hue and default ink.
6. **Role isolation.** Never borrow a border token for text or a text token for a fill just because its current value looks right. Repointing themes breaks borrowed tokens immediately.
7. **Dark polarity is recalibrated, never inverted.** Do not reverse the light ramp step order for dark mode. Lower accent chroma by `10` to `20` percent in dark polarity to prevent optical vibration, widen dark background steps between `L = 0.12` and `L = 0.24`, and remeasure every pair.
8. **Wide-gamut Display P3 discipline.** Every color token with chroma exceeding sRGB gamut boundaries must declare a verified sRGB fallback alongside its wide-gamut P3 value so standard displays never clip unpredictably.

## Mandatory dual contrast gate

Measure every foreground against the exact rendered background behind it, accounting for alpha blending, elevation tints, and state overlays in every supported polarity. Every personality palette must pass **both** WCAG 2.2 AA luminance ratios and APCA perceptual lightness contrast floors:

| Content class | WCAG 2.2 AA minimum | APCA `|Lc|` minimum | Notes |
| --- | --- | --- | --- |
| Body copy and primary controls (`< 18pt` regular, `< 14pt` bold) | `4.5 : 1` | `|Lc| >= 75` (`>= 90` preferred for long reading) | Raise lightness separation if either metric fails |
| Secondary UI labels, metadata, captions (`12` to `14` units) | `4.5 : 1` | `|Lc| >= 60` | Weight must stay `400` or heavier |
| Large headlines and display text (`>= 24` units regular or `>= 19` units bold) | `3.0 : 1` | `|Lc| >= 45` | Check across both light and dark polarity |
| Interactive control boundaries, inputs, focus indicators, meaningful icons | `3.0 : 1` against adjacent area | `|Lc| >= 45` | Decorative dividers are exempt; input bounds are not |
| Pure black on pure white (`L=0` on `L=1`) in dark reading views | Allowed in light Brutalism; avoid `L=1` text on `L=0` dark canvas for long prose | Cap dark-mode body text near `L = 0.92` to `0.95` on `L = 0.11` to `0.16` | Prevents dark-mode halation and astigmatism blur, except in explicit High-Contrast OS mode |

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Raw hex or Tier-1 color literal referenced directly inside a component specification | Map to a Tier-2 semantic role token or Tier-3 component slot |
| Both `color.primary` and `color.text.primary` exist in the token set | Rename brand hue tokens to `color.accent.*` |
| Warm cream or stone cards sit on cool blue-gray backgrounds | Unify all neutrals under one OKLCH hue angle or pure `C = 0` |
| White text sits on a mid-tone `500` step accent fill without measurement | Measure both WCAG ratio and APCA `|Lc|`; darken fill `L` or switch foreground ink until `4.5:1` and `|Lc| >= 60` to `75` pass |
| Contrast failure fixed by shifting hue while keeping OKLCH `L` unchanged | Adjust perceived lightness `L`, which drives real contrast |
| Content image lacks edge definition against matching light or dark backgrounds | Add a `1` unit inset outline using pure neutral `oklch(0 0 0 / 0.10)` in light polarity and `oklch(1 0 0 / 0.10)` in dark polarity |
