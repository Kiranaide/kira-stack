---
title: Visual hierarchy and spatial mathematics
category: invariants
severity: Barrier
---

# Visual hierarchy and spatial mathematics

Structure encodes information before color or motion runs. Every screen directs the eye through deliberate differences in scale, contrast, grouping, and breathing room.

## Core laws

1. **One primary action per view.** When filled accent color marks primary emphasis, assign that fill to at most one action per container or view. Keep peer actions neutral or outlined so actions never compete at equal weight.
2. **Base-4 spatial unit grid.** Derive all padding, gaps, margins, and control heights from a base-4 scale: `0`, `2`, `4`, `8`, `12`, `16`, `20`, `24`, `32`, `40`, `48`, `64`, `80`, and `96` units. Map units natively per target platform: `px` and `rem` on Web, `pt` on iOS and macOS, `dp` on Android, and `epx` on Windows. Use `2` and `6` unit micro-steps only for internal badge padding, optical icon offsets, and hairline alignments.
3. **Proximity before dividers.** Group related items by tightening their internal gap, and separate distinct groups with at least twice that internal gap: `outer_gap >= 2 * inner_gap`. Add a visible divider line only when whitespace alone cannot clarify boundary alignment across dense rows or columns.
4. **Concentric corner geometry.** Whenever nested containers share a visible, even inset of `24` units or less and the outer corner radius is greater than zero, compute the outer radius from the inner radius:
   - Formula: `outer_radius = inner_radius + padding + outer_stroke_width`
   - Past `24` units of padding, or where padding is asymmetric by design, treat the two containers as independent layers with their own semantic radius tokens.
   - In `0` radius personalities such as Raw Brutalism, both inner and outer radii resolve to `0`.
5. **Optical alignment overrides raw geometry.** Geometric centering looks lopsided on asymmetric shapes:
   - Reduce button inline padding by `2` units on any side that holds a leading or trailing icon so the label and glyph balance optically.
   - Shift triangular play glyphs toward their point along the horizontal centroid rather than centering their bounding box.
   - Match icon stroke thickness to adjacent label weight: `1.5` units beside regular `400` text, `1.75` to `2` units beside medium and semibold `500` to `600` text, and `2.25` to `2.5` units beside bold `700` text.
6. **Spend visual boldness in one place.** Give each screen one focal anchor and keep surrounding chrome quiet. Remove decorative borders, redundant card wrappers, and extra badges that repeat what proximity already shows.

## Spatial scale reference

| Step token | Units | Standard role |
| --- | --- | --- |
| `space.0-5` | `2` | Optical icon nudge, tight inline chip offset |
| `space.1` | `4` | Icon-to-label tight gap, compact inline grouping |
| `space.2` | `8` | Minimum gap between adjacent touch or pointer targets, related field elements |
| `space.3` | `12` | Compact control padding, dense list row spacing |
| `space.4` | `16` | Default card inset, standard form field gap |
| `space.6` | `24` | Panel padding, subgroup separation, concentric radius cutoff |
| `space.8` | `32` | Major section separation on compact and medium viewports |
| `space.12` | `48` | Page-level region separation on desktop and spacious layouts |
| `space.16` | `64` | Hero and editorial landmark breathing room |

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Two or more peer buttons in one toolbar carry the filled accent background | Keep one primary filled button and demote peers to secondary or ghost treatments |
| Arbitrary spacing value such as `13`, `17`, or `22` units outside the base-4 scale | Snap to the nearest base-4 token and preserve `outer_gap >= 2 * inner_gap` |
| Padded parent card and nested child block share the exact same positive corner radius | Set `outer_radius = inner_radius + padding + outer_stroke_width` |
| Button with a leading icon uses identical left and right padding | Reduce padding on the icon side by `2` units |
| Thin `1` unit stroke icon sits beside bold `700` heading or button text | Match icon stroke weight to `2.25` or `2.5` units |
| Every section sits inside a bordered, shadowed card regardless of content hierarchy | Strip redundant outer cards and separate groups with `outer_gap >= 2 * inner_gap` |
