---
title: Motion physics and frequency gate
category: invariants
severity: Friction
---

# Motion physics and frequency gate

Motion exists to confirm input, preserve spatial continuity, or mask abrupt state swaps. If an animation lacks a functional job and users see it repeatedly, delete it.

## 1. The frequency gate

Evaluate frequency of use before assigning any non-zero transition duration:

| Daily frequency per user | Required motion decision | Examples |
| --- | --- | --- |
| `100+` times per day or any keyboard-initiated command | **`0ms` instant.** Never animate. | Command palette open and close, keyboard list traversal, tab switching via shortcut, IDE focus jumps |
| `10` to `50` times per day | **Minimal feedback (`80ms` to `160ms`).** | Button press state, hover highlight, checkbox or switch snap, subsequent tooltip switch |
| Occasional (`1` to `10` times per day) | **Standard spatial transition (`150ms` to `280ms`; sheets and drawers up to `420ms`).** | Dropdown open, popover entrance, modal presentation, bottom sheet drag and settle, stacked toast |
| Rare or first-run | **Expressive choreography allowed.** | First-time setup reveal, celebration confirmation, explanatory diagram |

## 2. Universal physics and timing laws

1. **Never use `ease-in` on UI entrances or responses.** `ease-in` starts sluggishly at the exact millisecond the user watches for feedback. Default entrances and responses to a strong custom ease-out (`cubic-bezier(0.23, 1, 0.32, 1)`), on-screen morphs to strong ease-in-out (`cubic-bezier(0.77, 0, 0.175, 1)`), and constant progress indicators to `linear`. Personalities that specify mechanical snaps (`typewriter`) or raw cuts (`brutalism`) replace curves with discrete `steps(n)` or `0ms` cuts.
2. **Asymmetric enter and exit timing.** Exits must complete `20` to `25` percent faster than entrances (for example, `200ms` enter paired with `150ms` exit). Slow where the user decides, such as a `1500ms` to `2000ms` linear hold-to-delete fill, and fast (`160ms` ease-out) when releasing or dismissing.
3. **Tactile press response.** Unless a personality defines its own physical press mechanic (such as Neobrutalism's `2` unit shadow-collapsing offset translation or Brutalism's `0ms` polarity invert), interactive buttons and pressable controls scale to **`0.97`** on active press over `100ms` to `160ms`.
4. **Never animate entrances from zero scale.** Nothing physical materializes from `scale(0)`. Scale-based entrances start between `0.95` and `0.98` paired with `opacity: 0` (or subtle `2` unit optical blur on state crossfades).
5. **Zero spring bounce by default.** Spring physics default to critically damped **`bounce = 0`** (damping ratio `1.0`). Subtle underdamped bounce (`0.10` to `0.20`, damping ratio `0.80` to `0.88`) is banned across general controls and permitted exclusively on momentum-driven gesture sheets, drawers, and flick dismissals in personalities that enable spring physics (`tactile-spatial`).
6. **Origin-aware anchored overlays.** Popovers, menus, selects, and tooltips must scale and fade from their trigger anchor point, never from viewport center. Modal dialogs stay centered because they anchor to the viewport rather than a local trigger.
7. **Tooltip warm-handoff.** Apply an initial hover delay (`350ms` to `500ms`) before opening the first tooltip so stray pointer movement does not flash popups. Once one tooltip is open, hovering adjacent controls within `400ms` opens their tooltips in `0ms` with zero animation.
8. **Interruptibility and velocity handoff.** Every interactive animation must retarget smoothly from its live in-flight position and preserve pointer velocity when interrupted mid-motion. Never lock input while decorative stagger plays, and keep stagger intervals tight (`30ms` to `60ms`, capped at `250ms` total cascade).
9. **Momentum flick dismissal.** Drag-to-dismiss sheets, drawers, and toasts must dismiss when flick velocity exceeds `0.11` units per millisecond even if total drag distance has not crossed the static distance threshold, and must apply progressive rubber-band friction (`~0.55` damping factor) when dragged past hard boundaries.
10. **Compositor-only properties and theme-switch suppression.** Animate only GPU-composited transform, opacity, and clip-path properties; never animate layout width, height, padding, or margin on occupied frames, and never mutate inherited root tokens on every drag frame. Suppress all color transitions for one frame during global polarity or personality switches so controls never lag behind the canvas at mismatched speeds.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Command palette or keyboard-shortcut action plays a `200ms` fade-and-scale animation | Set duration to `0ms` for all keyboard-triggered and high-frequency actions |
| Dropdown or popover opens with `ease-in` or animates from `scale(0)` at `transform-origin: center` | Switch to strong `ease-out`, start at `scale(0.95)` with `opacity: 0`, and set origin to the trigger anchor |
| Standard button or dialog bounces past `1.0` on click or open | Set spring `bounce = 0` (`damping ratio = 1.0`) |
| Blanket `transition: all 300ms` applied to interactive elements | Scope transitions explicitly to transform, opacity, or semantic color tokens under `250ms` |
| Switching light to dark theme causes text, borders, and cards to fade at uneven rates | Disable transitions across the tree during the theme-mutation frame |
