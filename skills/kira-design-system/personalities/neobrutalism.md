---
title: Neobrutalism personality pack
category: personalities
personality: neobrutalism
default_density: balanced
---

# Neobrutalism: graphic offset utility

Synthesizes Memphis print poster boldness, classic Macintosh 1-bit outline clarity, and modern digital utility products such as Gumroad and Figma Jam. Neobrutalism pairs heavy solid ink strokes and zero-blur geometric offset shadows with vivid unblended fills and physical press displacement. Best suited for creator tools, commerce, interactive education, collaborative workspaces, and bold consumer products.

## Six-axis specification

| Axis | Specification |
| --- | --- |
| **1. Geometry & stroke** | Crisp geometric corners (`radius.none = 0`, `radius.sm = 4`, `radius.md = 6`, `radius.pill = 9999` units; pick either sharp `0` or tight `4` to `6` units and lock consistently across the app). Heavy solid ink strokes frame every raised container, button, input, and badge (`stroke.width.control = 2`, `stroke.width.heavy = 3`, `stroke.width.focus = 3` units). |
| **2. Depth & material** | Zero blur anywhere. Elevation is expressed strictly through **hard solid offset shadows**: `depth.raised = 4px 4px 0px 0px color.stroke.ink`, `depth.floating = 6px 6px 0px 0px color.stroke.ink`, `depth.modal = 8px 8px 0px 0px color.stroke.ink`. Flat embedded wells use `depth.flat = none` with a `2` unit stroke. |
| **3. Perceptual OKLCH palette** | Warm archival cream light canvas paired with deep carbon ink strokes and one primary unblended vivid accent (plus distinct status fills when needed, each `>= 15` OKLCH degrees apart). Light polarity: `canvas.default = oklch(0.98 0.014 88)` (warm cream), `panel.raised = oklch(1 0 0)`, `text.primary` and `stroke.ink = oklch(0.14 0.010 85)` (`16.7:1`, `Lc +100`), `text.secondary = oklch(0.42 0.015 85)` (`7.5:1`, `Lc +81`), `accent.solid = oklch(0.78 0.17 85)` (vivid amber-gold with dark `oklch(0.14 0.010 85)` `on-accent` at `11.2:1`, `Lc +86`) or electric cobalt `oklch(0.53 0.21 262)` (with white `on-accent` at `6.1:1`, `Lc -77`). Dark polarity: `canvas.default = oklch(0.15 0.010 260)`, `panel.raised = oklch(0.21 0.012 260)`, `text.primary = oklch(0.95 0.008 88)` (`14.5:1`, `Lc -95`), `text.secondary = oklch(0.75 0.012 88)` (`7.2:1`, `Lc -69`), `stroke.ink` and hard offset shadow = `oklch(0.88 0.015 88)` or high-contrast `oklch(0.06 0 0)` paired with a `2` unit `oklch(0.85 0.012 88)` outline so offset blocks remain legible against dark backgrounds. |
| **4. Typography** | Expressive bold geometric sans or display grotesque (`600` and `700` headings, `-0.015em` tracking) paired with clean humanist sans or crisp monospace body (`400` and `500`, `1.5` line-height). Never set body copy in ultra-bold display weights. |
| **5. Motion physics** | Tactile mechanical button travel rather than scale shrinking: on `:hover` (fine pointer only), lift `translate(-1, -1)` expanding shadow by `1` unit over `100ms` strong ease-out; on `:active` press, **translate `+2, +2` units while collapsing the `4` unit hard shadow to `2px 2px 0px`** over `80ms` so the button physically depresses into its own shadow! Zero spring bounce (`bounce = 0`). |
| **6. Default density** | `balanced` with slightly generous internal padding (`16` to `24` units on cards, `12` to `16` units on controls) so `2` to `3` unit thick borders and `4` unit offset shadows never crowd text or collide with neighbors (minimum `12` unit gap between adjacent offset-shadowed controls). |

## Four OS preference adaptations

- **Reduced Motion:** Keep instant color state feedback and replace animated hover/press translations with an immediate `0ms` pressed shadow-collapse state on activation.
- **Reduced Transparency:** Natively `100%` opaque across all cards, menus, and popovers.
- **High & Forced Contrast:** Heavy `2` to `3` unit solid borders translate natively into Forced-Colors outlines with maximum clarity; step dark-polarity outlines to `oklch(0.96 0 0)`.
- **200% Text Scaling:** Maintain `min-height` padding buffers and `12` unit minimum control separation so offset shadows never overlap adjacent wrapped controls at `320` units wide.

## Component personality hooks

- **Actions:** Primary button wears `accent.solid` fill, `2` unit `stroke.ink` border, and `4px 4px 0` hard shadow; pressing translates `(+2, +2)` and halves shadow offset; ghost buttons omit resting shadow and reveal a `2` unit box on hover/focus.
- **Containers and cards:** `panel.raised` fill with `2` unit `stroke.ink` border and `4` to `6` unit hard offset shadow; non-interactive cards never translate on hover so users never confuse static cards for buttons.
- **Text inputs:** White or dark-well `panel.raised` box with `2` unit solid `stroke.ink` border and `0` resting offset shadow; `:focus-visible` adds a `3` unit high-contrast focus ring and `3px 3px 0` accent or ink offset.
- **Dialogs and sheets:** Framed `3` unit solid border with `8px 8px 0` hard shadow over a flat dimmed backdrop, entering from `scale(0.97)` + `opacity: 0` in `160ms` ease-out (`120ms` exit).
- **Feedback and status:** Distinct semantic fill blocks (`status.success.subtle`, `status.danger.subtle`) with `2` unit solid ink borders, vector status icon, and `4px 4px 0` hard shadow.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Static non-clickable cards shift and animate their offset shadow on hover like buttons | Reserve shadow-translation hover/press mechanics strictly for interactive clickable controls |
| Dark mode keeps a pure black `#000000` offset shadow with a dark border on a `#18181B` background, making borders and depth invisible | Use a light high-contrast `2` unit stroke (`L >= 0.82`) in dark polarity so the container boundary and offset block stay crisp |
| White text placed on bright yellow or lime Neobrutalist accent fill (`1.4:1` contrast) | Pair high-lightness vivid fills (`L >= 0.72`) with dark `oklch(0.14 0.01 85)` ink so `4.5:1` and `|Lc| >= 75` pass |
| Soft blurred drop shadows mixed alongside `3px` hard ink borders | Set shadow blur radius to `0` across every elevation token |
| Adjacent buttons spaced `4` units apart so their `4` unit offset shadows touch and merge | Enforce at least `12` units of gap between offset-shadowed controls |
