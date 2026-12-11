---
title: Minimalism personality pack
category: personalities
personality: minimalism
default_density: balanced
---

# Minimalism: quiet precision

Rooted in Swiss International Typographic rationalism and modern high-craft software tools such as Linear, Raycast, and Vercel. Minimalism strips away decorative borders and chromatic noise so data, hierarchy, and instant responsiveness take center stage. Best suited for daily-use productivity tools, developer consoles, analytical workflows, and settings-heavy applications.

## Six-axis specification

| Axis | Specification |
| --- | --- |
| **1. Geometry & stroke** | Subtle concentric radii: `radius.xs = 4`, `radius.sm = 6`, `radius.md = 10`, `radius.lg = 14`, `radius.pill = 9999` units. Nested padded containers follow `outer_radius = inner_radius + padding + stroke_width` up to `24` units. Structural dividers use `1` unit hairlines; raised cards omit solid borders in favor of translucent shadow rings paired with a `1` unit transparent structural border for Forced-Colors resilience. |
| **2. Depth & material** | Zero pervasive glassmorphism on cards. Elevation uses layered translucent shadow rings: in light polarity, a `1` unit `oklch(0 0 0 / 0.06)` perimeter ring plus `0 2 6 oklch(0 0 0 / 0.04)` and `0 8 20 oklch(0 0 0 / 0.04)`; in dark polarity, an inner or perimeter `1` unit `oklch(1 0 0 / 0.08)` highlight ring plus `0 8 24 oklch(0 0 0 / 0.36)`. |
| **3. Perceptual OKLCH palette** | Cool zinc neutral ramp at `H = 255`, `C = 0.008` (or pure achromatic `C = 0`). Single surgical accent such as cobalt `oklch(0.54 0.19 258)` in light and `oklch(0.64 0.16 258)` in dark with white or near-black `on-accent` verified. Light polarity: `canvas.default = oklch(0.985 0.003 255)`, `panel.raised = oklch(1 0 0)`, `text.primary = oklch(0.17 0.008 255)` (`15.2:1`, `Lc +97`), `text.secondary = oklch(0.46 0.010 255)` (`6.8:1`, `Lc +77`), `stroke.control = oklch(0.60 0.010 255)` (`3.6:1`, `Lc +55`). Dark polarity: `canvas.default = oklch(0.145 0.006 255)`, `panel.raised = oklch(0.185 0.008 255)`, `text.primary = oklch(0.935 0.004 255)` (`14.1:1`, `Lc -94`), `text.secondary = oklch(0.72 0.008 255)` (`6.7:1`, `Lc -66`), `stroke.control = oklch(0.56 0.010 255)` (`3.5:1`, `Lc -49`). |
| **4. Typography** | Clean neo-grotesk variable sans for UI and headings paired with a crisp geometric monospace solely for code, IDs, and shortcut keys. Weights limited to `400`, `500`, and `600`. Display tracking `-0.02em`; body tracking `0em`. Stamped ALL-CAPS eyebrows are forbidden; all labels use natural sentence case. |
| **5. Motion physics** | Fast, invisible responsiveness. Strong custom ease-out `[0.23, 1, 0.32, 1]`; `0ms` on keyboard commands; `120ms` button press to `scale(0.97)`; `160ms` enter and `120ms` exit on menus and popovers from `scale(0.96)` anchored to trigger origin; `bounce = 0` everywhere. |
| **6. Default density** | `balanced` (`36` unit pointer controls, `16` unit card insets) stepping cleanly to `compact` (`28` to `32` unit controls, `12` unit insets) on desktop multi-pane tools. |

## Four OS preference adaptations

- **Reduced Motion:** Strip `scale(0.96)` popover travel and slide transforms; keep `120ms` opacity crossfades and `0.98` active press feedback.
- **Reduced Transparency:** Replace any translucent sticky header or modal scrim alpha with `100%` opaque `color.panel.raised` plus a `1` unit `color.stroke.subtle` border.
- **High & Forced Contrast:** Raise `text.secondary` to `oklch(0.32 0.008 255)` in light and `oklch(0.86 0.005 255)` in dark; rely on the `1` unit transparent border beneath shadow rings to draw crisp OS High-Contrast outlines.
- **200% Text Scaling:** Expand control boxes vertically via `min-height` and collapse horizontal toolbars into overflow menus or stacked rows down to `320` units.

## Component personality hooks

- **Actions:** One dark neutral or single-accent filled primary button per view; secondary actions use subtle `color.canvas.subtle` fill or `1` unit ring without drop shadows; press scales to `0.97`.
- **Containers and cards:** Prefer whitespace grouping (`outer_gap >= 2 * inner_gap`) over card boxes; use raised shadow-ring cards only when lifting interactive modules off a subtle canvas.
- **Text inputs:** Crisp `1` unit `color.stroke.control` border with `radius.sm = 6`, transitioning to a `2` unit `color.stroke.focus` ring with zero layout shift.
- **Dialogs and sheets:** Centered modal scales from `0.97` to `1.0` over `180ms` ease-out (`135ms` exit) over a quiet neutral `oklch(0 0 0 / 0.40)` scrim.
- **Feedback and status:** Stacked Sonner-style toasts anchored consistently to one corner, pausing timers on hover or keyboard focus, using subtle `1` unit rings rather than thick colored side stripes.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Minimalist card combines a heavy `1px` solid gray border with a fuzzy dark drop shadow | Use the layered translucent `1` unit shadow ring plus transparent structural border, or flat subtle background fill alone |
| Low-contrast gray-on-gray text (`#9CA3AF` on `#FFFFFF`) used to look sleek | Enforce `text.secondary` at `oklch(0.46 0.010 255)` light and `oklch(0.72 0.008 255)` dark so `4.5:1` and `|Lc| >= 60` pass |
| Hovering a card turns its border bright accent blue | Shift background lightness subtly by `0.02` OKLCH `L` on fine-pointer hover instead |
| Bouncy spring overshoot applied to dropdowns or tabs | Lock all Minimalism springs and curves to `bounce = 0` under `220ms` |
| Every metric and paragraph wrapped in its own rounded white box | Delete redundant outer boxes and separate sections with `24` to `32` unit whitespace |
