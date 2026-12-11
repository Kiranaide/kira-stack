---
title: Feedback, toasts, badges, and state cycles contract
category: components
severity: Barrier
---

# Feedback: toasts, inline alerts, badges, and full state cycles

Every asynchronous or data-backed view must ship a complete state cycle: `Loading`, `Populated`, `Empty`, `Inline Error`, and `Mutation Confirmation`. Never ship only the happy-path populated screen.

## 1. Stacked toasts and snackbars

- **Purpose:** Non-blocking confirmation of background or completed user actions (`Project archived. Undo`, `Link copied`). Never put long error tracebacks or mandatory multi-field decisions in an auto-dismissing toast.
- **Sonner craft rules:**
  - Anchor toasts consistently to one viewport corner (bottom-end on Desktop/Web, bottom or top safe-area-cleared center on Mobile avoiding bottom tab bars).
  - Use interruptible transitions rather than restarting keyframes when multiple toasts fire rapidly; stack collapsed cards cleanly and expand on hover or focus.
  - Fill invisible gaps between stacked expanded toasts so moving the pointer across the stack never drops hover state.
  - **Timer discipline (`Barrier`, WCAG `2.2.1`):** Default auto-dismiss `4000ms` to `5000ms` for simple confirmations; **toasts containing an `Undo` or action button must wait at least `8000ms` to `10000ms` (or stay persistent under Reduced Motion / accessibility settings)**, and **timers must pause whenever the pointer hovers the stack, keyboard focus enters the stack, or the browser tab/window loses visibility**.
  - Support momentum swipe-to-dismiss (`velocity > 0.11` units/ms) along the exit axis, paired with an accessible keyboard shortcut (`F6` or documented region jump) and visible close button on focus/hover.
  - **Live-region correctness:** Pre-mount a single polite live status region; never pair `role="alert"` with `aria-live="polite"` on the same node, and never interrupt screen readers assertively for routine save confirmations.

## 2. Inline alerts vs badges vs interactive chips

- **Inline Alert / Banner:** Persistent contextual warning, error, or info box placed directly inside the affected section or form; pairs semantic status token with a vector status icon and plain recovery instructions (never Bootstrap-era `4px` thick left-border stripes alone with no perimeter definition in dark/forced-colors mode).
- **Badge (Read-only status):** Static pill or tag displaying status or count (`Active`, `3 pending`). **Never clickable, never focusable, never used for navigation.**
- **Chip / Tag (Interactive):** Filter toggle, removable selection token (`Remove filter: Q4`), or link chip; must meet modality hit-target floors (`28+` pointer, `44+` touch) and expose button/checkbox semantics.

## 3. Skeleton, Empty, and Error state cycle

- **Loading / Skeleton:** Reserve the exact geometric layout of the incoming content (`CLS = 0`) using calm subtle luminance shimmer (disabled to static tonal blocks under Reduced Motion). Delay showing a spinner or skeleton for fast `< 150ms` local responses so fast loads never flash loading chrome; once shown, keep visible for at least `300ms` to avoid flicker.
- **Empty State:** Composed, calm orientation naming what lives here plus **one** clear verb-first creation CTA (or `Clear filters` when filtered to zero results). Zero emoji art, zero apologetic filler.
- **Error State:** Names what failed to load, preserves any unsaved user input, and offers an immediate `Retry` action without `"Oops!"` or exclamation marks.

## Personality hooks

- `minimalism`: Crisp `1` unit shadow-ring toast cards (`radius.md`), subtle neutral fill with small semantic vector status icon.
- `brutalism`: Flush `0` radius `1` unit solid ink status strip, `0ms` snap, high-contrast status tag.
- `neobrutalism`: `2` unit solid ink border + `4px 4px 0` hard offset shadow toast card with crisp `Undo` button.
- `typewriter`: Ruled paper slip notification with tabular timestamp and underlined `[Undo]` action.
- `tactile-spatial`: Smooth stacked pill or `radius.lg` cards with velocity flick dismissal.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Toast carrying an `Undo` button vanishes in `3000ms` even while the user hovers over it or tabs toward `Undo` | Extend actionable toast timeout to `8000ms+` and pause countdown on pointer hover, keyboard focus, and hidden window state |
| Toast element declares contradictory `role="alert"` and `aria-live="polite"` simultaneously | Use `role="status"` (`polite`) for confirmations and reserve `role="alert"` (`assertive`) strictly for urgent errors |
| Read-only `Badge` component is wired with an `onClick` handler to filter a table | Use an interactive `Chip` or `Segmented Control` with button semantics, focus ring, and `28+` / `44+` hit size |
| Skeleton placeholder renders three generic gray bars half the height of the real card, jumping layout downward by `140` units on load | Match skeleton dimensions and grid slots 1:1 to the populated layout (`CLS = 0`) |
| Empty state displays a giant shrugging emoji and says `"Nothing here!"` | Replace with concise orientation copy and one primary creation or filter-reset action |
