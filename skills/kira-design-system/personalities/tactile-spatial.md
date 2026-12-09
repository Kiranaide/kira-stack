---
title: Tactile and Spatial personality pack
category: personalities
personality: tactile-spatial
default_density: balanced
---

# Tactile and Spatial: physical momentum craft

Synthesizes 2026 **Google Material 3 Expressive** composite spring physics, **Apple HIG 2026 Liquid Glass** strict navigation-over-content layering, and Emil Kowalski's direct-manipulation component craft. Tactile-Spatial makes touch and pointer interfaces feel physically alive through continuous concentric shapes, velocity-preserving springs, and strict separation between floating navigation chrome and solid content canvases. Best suited for mobile-first consumer apps, media and creative tools, spatial dashboards, and gesture-rich cross-platform products.

## Six-axis specification

| Axis | Specification |
| --- | --- |
| **1. Geometry & stroke** | Continuous smooth concentric curves: `radius.sm = 8`, `radius.md = 14`, `radius.lg = 20`, `radius.xl = 28`, `radius.pill = 9999` units. Strict concentric nesting (`outer_radius = inner_radius + padding + stroke_width` up to `24` units). Primary action bars and grouped toggles use pill or morphing squircle geometry; borders stay whisper-thin `1` unit specular or translucent rings (`oklch(0 0 0 / 0.07)` light, `oklch(1 0 0 / 0.10)` dark) backed by `1` unit transparent borders for Forced-Colors. |
| **2. Depth & material** | **Strict two-plane material law (Apple HIG 2026):** Translucent refractive blur (`panel.chrome = 75%..82%` opaque background + backdrop blur `16` to `20` units + `1` unit top specular highlight) is **reserved exclusively for floating navigation bars, tab bars, and floating toolbars** sitting above scrolling content. Content cards, lists, forms, and tables stay **100% solid opaque** tonal layers (`canvas.default`, `canvas.subtle`, `panel.raised`). Never stack translucent glass on top of translucent glass. |
| **3. Perceptual OKLCH palette** | Tonal elevation neutral ramp (`H = 250` cool or `H = 70` warm, `C = 0.010`) paired with a rich Display-P3-capable accent (with sRGB baseline) such as indigo-violet `oklch(0.52 0.21 272)` light / `oklch(0.67 0.17 272)` dark or emerald `oklch(0.51 0.15 162)`. Light polarity: `canvas.default = oklch(0.975 0.005 250)`, `panel.raised = oklch(1 0 0)`, `text.primary = oklch(0.16 0.010 250)` (`15.6:1`, `Lc +98`), `text.secondary = oklch(0.45 0.012 250)` (`6.9:1`, `Lc +78`), `stroke.control = oklch(0.58 0.012 250)` (`3.8:1`, `Lc +57`). Dark polarity: `canvas.default = oklch(0.14 0.008 250)`, `panel.raised = oklch(0.19 0.010 250)`, `text.primary = oklch(0.94 0.005 250)` (`14.8:1`, `Lc -96`), `text.secondary = oklch(0.73 0.010 250)` (`7.1:1`, `Lc -68`), `stroke.control = oklch(0.56 0.012 250)` (`3.6:1`, `Lc -50`). Any text over floating translucent chrome must maintain `4.5:1` and `|Lc| >= 75` against the worst-case scrolling background behind the bar. |
| **4. Typography** | Optical-size-aware variable sans (`font-optical-sizing: auto`) across display, UI, and captions (`400`, `500`, `600`, `700`), using optical cap-height box trimming inside pill buttons and badges so labels sit dead-center vertically. |
| **5. Motion physics** | **Composite spring tokens:** Standard controls and popovers use critically damped springs (`stiffness: 420, damping: 38, mass: 1, bounce: 0`) with `scale(0.97)` press feedback on pointer-down. Gesture-driven bottom sheets, drawers, drag reorder cards, and expandable islands use physical momentum springs (`stiffness: 320, damping: 28, mass: 1, bounce: 0.15`), preserving live flick velocity (`> 0.11` units/ms dismisses immediately) and rubber-band boundary resistance (`0.55` damping factor). Keyboard actions stay `0ms`. |
| **6. Default density** | `balanced` with generous touch ergonomics (`44pt` iOS, `48dp` Android, `36` unit web/desktop controls, `16` to `20` unit container padding). |

## Four OS preference adaptations

- **Reduced Motion:** Replace all spring travel, sheet sliding, and morphing geometry with `150ms` opacity crossfades and `0.98` active press feedback.
- **Reduced Transparency:** Collapse floating navigation and toolbar `panel.chrome` translucency immediately to `100%` opaque `panel.raised` with a solid `1` unit `stroke.subtle` divider.
- **High & Forced Contrast:** Disable translucent chrome, step borders to solid high-contrast strokes, and expose transparent structural borders in Forced-Colors mode.
- **200% Text Scaling:** Allow pill buttons and floating toolbars to wrap or switch icon-plus-label pills into stacked or overflow layouts down to `320` units wide.

## Component personality hooks

- **Actions:** Pill or `radius.md` concentric buttons that respond immediately on pointer-down to `scale(0.97)` and smoothly reverse mid-spring on release; hold-to-confirm fills linearly via `clip-path` wipe over `1800ms` and snaps back in `180ms` on early release.
- **Containers and cards:** Solid tonal cards with concentric inner media corners (`outer = inner + padding`) and `1` unit inset `oklch(... / 0.10)` outlines on photos.
- **Text inputs:** Tonal recessed or `1` unit bordered `radius.md` fields with `16` unit mobile font floor and smooth focus-ring expansion.
- **Dialogs and sheets:** Mobile and tablet favor velocity-aware bottom sheets with `0.55` top rubber-band resistance; desktop uses centered modals (`scale(0.96)` to `1.0`, `bounce: 0`) or anchored origin-aware popovers.
- **Feedback and status:** Floating pill or concentric stacked toasts that support swipe-to-dismiss with velocity handoff and pause timers on hover or focus.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Translucent blurred glass applied to every content card, list row, and nested widget | Restrict translucent blur exclusively to floating navigation and toolbar chrome above solid content |
| Underdamped `bounce: 0.35` spring applied to routine checkboxes, hovers, or keyboard menus | Keep `bounce = 0` on all routine controls, `0ms` on keyboard commands, and cap sheet momentum bounce at `0.15` |
| Padded `20` unit outer card and inner thumbnail both use `16` unit corner radius, creating pinched corners | Set outer card radius to `36` units or inner thumbnail radius to `8` units with `12` unit padding so curves stay concentric |
| Translucent bottom tab bar renders unreadable low-contrast labels when bright imagery scrolls behind it | Increase bar background opacity and tint saturation so worst-case scroll contrast still clears `4.5:1` and `|Lc| >= 60` to `75` |
| Dragging a sheet updates an inherited root CSS variable every frame, causing child style-recalc jank | Apply drag translation directly to the sheet container's GPU transform layer |
