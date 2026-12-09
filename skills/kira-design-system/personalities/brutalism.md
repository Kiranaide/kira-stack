---
title: Raw Brutalism personality pack
category: personalities
personality: brutalism
default_density: compact
---

# Raw Brutalism: structural honesty

Inspired by 1950s architectural béton brut, Swiss grid manifestos, and early computational terminals. Raw Brutalism rejects fake depth, soft shadows, and decorative gradients by exposing the underlying structural grid directly as the visual interface. Best suited for developer utilities, creative studios, technical archives, cultural registries, and high-density command surfaces.

## Six-axis specification

| Axis | Specification |
| --- | --- |
| **1. Geometry & stroke** | Absolute `0` corner radius across every container, button, input, dialog, and badge (`radius.* = 0`, except circular radio indicators where semantic differentiation requires a circle or `45` degree diamond). Structure is drawn with continuous exposed `1` unit full-bleed structural grid hairlines (`stroke.width.hairline = 1`, `stroke.width.control = 1`, `stroke.width.focus = 2`). |
| **2. Depth & material** | Completely flat `0` shadow (`depth.* = none`) and `0` blur across all layers. Hierarchy and elevation come strictly from grid cell division, solid foreground-background polarity inversion, and double-line or `2` unit outer modal frames. |
| **3. Perceptual OKLCH palette** | Pure achromatic monochrome (`C = 0`) paired with one razor-sharp high-chroma signal hue such as vermilion `oklch(0.56 0.22 28)` or acid chartreuse `oklch(0.86 0.21 128)` paired with dark ink. Light polarity: `canvas.default = oklch(0.99 0 0)`, `canvas.subtle = oklch(0.94 0 0)`, `text.primary = oklch(0.10 0 0)` (`19.1:1`, `Lc +104`), `text.secondary = oklch(0.42 0 0)` (`8.0:1`, `Lc +83`), `stroke.subtle = oklch(0.18 0 0)`, `stroke.control = oklch(0.10 0 0)` (`19.1:1`, `Lc +104`). Dark polarity: `canvas.default = oklch(0.11 0 0)`, `canvas.subtle = oklch(0.16 0 0)`, `text.primary = oklch(0.95 0 0)` (`16.8:1`, `Lc -99`), `text.secondary = oklch(0.74 0 0)` (`7.9:1`, `Lc -71`), `stroke.subtle = oklch(0.38 0 0)`, `stroke.control = oklch(0.68 0 0)` (`6.4:1`, `Lc -61`). |
| **4. Typography** | Stark grotesque display type (`400` and `700` only) paired with exposed tabular monospace for metadata, coordinates, counts, and controls. Extreme scale contrast between dominant display headers (`40` to `72` units, `-0.025em` tracking, `1.05` line-height) and compact `12` to `14` unit tabular data cells. Compact `12` unit visual uppercase column and cell stamps with `+0.05em` tracking are authorized when marking real structural field headers; source strings remain natural case. |
| **5. Motion physics** | Zero decorative transitions. State changes execute as **`0ms` instant hard cuts** (`motion.duration.* = 0ms`). Active press and keyboard selection invert cell background and foreground polarity instantaneously (`canvas` swaps with `text.primary`) so feedback feels instantaneous and mechanical. |
| **6. Default density** | `compact` to `balanced` inside an explicit visible cell grid where adjacent modules share collapsed `1` unit structural borders rather than floating in margins. |

## Four OS preference adaptations

- **Reduced Motion:** Already natively satisfied by `0ms` hard state cuts; strip any scroll-triggered marquee or reveal.
- **Reduced Transparency:** Already natively `100%` opaque across every layer including modal backdrops (use solid stipple or `oklch(0 0 0 / 0.75)` flat dim collapsed to opaque framed overlay when Reduced Transparency is on).
- **High & Forced Contrast:** Native `1` and `2` unit solid borders map directly to OS Forced-Colors system link and button text strokes without loss of structure.
- **200% Text Scaling:** Collapse multi-column exposed grid cells into single-column stacked rows sharing horizontal `1` unit rules down to `320` units wide.

## Component personality hooks

- **Actions:** Rectangular `0` radius cells or buttons bordered by `1` unit solid ink; primary action uses solid ink or signal fill; `:active` press instantaneously inverts fill and label ink in `0ms`.
- **Containers and cards:** No floating cards; content occupies interlocking table-like grid cells separated by `1` unit collapsed rules running edge-to-edge across the container.
- **Text inputs:** Flush `0` radius box or bottom-and-left `1` unit structural cell that inverts header strip or draws a `2` unit solid inner frame on `:focus-visible`.
- **Dialogs and sheets:** Framed `2` unit solid ink rectangle centered over a stark dimmed or crosshatched backdrop, appearing in `0ms` with immediate focus transfer.
- **Feedback and status:** Sharp-cornered `1` unit bordered status bars pinned flush to a grid edge with explicit bracketed or icon status tags such as `[ERROR]` or vector warning glyph.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Brutalist layout breaks WCAG keyboard focus or drops form labels to look "raw and anti-design" | Keep all WCAG 2.2 AA semantics, visible labels, `2` unit focus frames, and modality hit targets intact; Brutalism is structural honesty, never broken usability |
| Soft drop shadows, `8` unit rounded corners, or `300ms` fade transitions leak into Brutalist components | Set `radius = 0`, `depth = none`, and `duration = 0ms` across all slots |
| Adjacent grid cells double up `1` unit borders into accidental `2` unit seams | Collapse shared cell borders so internal structural lines stay a crisp `1` unit |
| Five competing neon colors scattered across cells | Lock the palette to pure monochrome plus one disciplined signal accent |
| Long prose spans `140` characters across a wide full-bleed grid cell | Subdivide wide rows with a vertical structural column rule so prose stays within `60` to `75` characters |
