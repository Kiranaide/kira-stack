---
name: kira-motion
description: Code-free UI motion physics and frequency budget rules across Web, Desktop, and Mobile. Enforces 0ms instant response for keyboard and 100+/day actions, custom ease-out curves, asymmetric enter/exit timing, 0.97 press scale, zero default bounce, origin-aware overlays, tooltip warm-handoff, momentum flick dismissal, and Reduced Motion fallback. Use when specifying, reviewing, or debugging UI transitions, micro-interactions, or gesture physics.
license: MIT
metadata:
  version: "1.0.0"
---

# Kira motion

Motion exists to confirm input, preserve spatial continuity, or mask abrupt state swaps. If an animation lacks a functional job and users see it repeatedly, delete it.

## Non-negotiable floor

- **Reduced Motion always wins:** When OS Reduced Motion is active, strip spatial translation, scale, and parallax motion; keep brief opacity crossfades and instant state updates.
- **Zero decorative input locking:** Never block pointer or keyboard input while an animation or stagger plays.
- **Compositor-only frames:** Animate only GPU-composited `transform`, `opacity`, and `clip-path`; never animate layout dimensions on occupied frames.
- **Theme-switch suppression:** Suppress color transitions for one frame during global polarity or personality switches so controls never lag behind the canvas.

## 1. The frequency gate

Evaluate frequency of use before assigning any non-zero transition duration:

| Daily frequency per user | Required motion decision | Examples |
| --- | --- | --- |
| `100+` times per day or any keyboard-initiated command | **`0ms` instant.** Never animate. | Command palette open and close, keyboard list traversal, tab switching via shortcut, IDE focus jumps |
| `10` to `50` times per day | **Minimal feedback (`80ms` to `160ms`).** | Button press state, hover highlight, checkbox or switch snap, subsequent tooltip switch |
| Occasional (`1` to `10` times per day) | **Standard spatial transition (`150ms` to `280ms`; sheets and drawers up to `420ms`).** | Dropdown open, popover entrance, modal presentation, bottom sheet drag and settle, stacked toast |
| Rare or first-run | **Expressive choreography allowed.** | First-time setup reveal, celebration confirmation, explanatory diagram |

## 2. Universal physics and timing laws

1. **Never use `ease-in` on UI entrances or responses.** `ease-in` starts sluggishly at the exact millisecond the user watches for feedback. Default entrances and responses to strong custom ease-out (`cubic-bezier(0.23, 1, 0.32, 1)`), on-screen morphs to strong ease-in-out (`cubic-bezier(0.77, 0, 0.175, 1)`), and constant progress indicators to `linear`. Personalities that specify mechanical snaps (`typewriter`) or raw cuts (`brutalism`) replace curves with discrete `steps(n)` or `0ms` cuts.
2. **Asymmetric enter and exit timing.** Exits must complete `20` to `25` percent faster than entrances (for example, `200ms` enter paired with `150ms` exit). Slow where the user decides, such as a `1500ms` to `2000ms` linear hold-to-delete fill, and fast (`160ms` ease-out) when releasing or dismissing.
3. **Tactile press response.** Unless a personality defines its own physical press mechanic (such as Neobrutalism's `2` unit shadow-collapsing offset translation or Brutalism's `0ms` polarity invert), interactive buttons and pressable controls scale to **`0.97`** on active press over `100ms` to `160ms`.
4. **Never animate entrances from zero scale.** Nothing physical materializes from `scale(0)`. Scale-based entrances start between `0.95` and `0.98` paired with `opacity: 0` (or subtle `2` unit optical blur on state crossfades).
5. **Zero spring bounce by default.** Spring physics default to critically damped **`bounce = 0`** (damping ratio `1.0`). Subtle underdamped bounce (`0.10` to `0.20`, damping ratio `0.80` to `0.88`) is banned across general controls and permitted exclusively on momentum-driven gesture sheets, drawers, and flick dismissals in personalities that enable spring physics (`tactile-spatial`).
6. **Origin-aware anchored overlays.** Popovers, menus, selects, and tooltips must scale and fade from their trigger anchor point, never from viewport center. Modal dialogs stay centered because they anchor to the viewport rather than a local trigger.
7. **Tooltip warm-handoff.** Apply an initial hover delay (`350ms` to `500ms`) before opening the first tooltip so stray pointer movement does not flash popups. Once one tooltip is open, hovering adjacent controls within `400ms` opens their tooltips in `0ms` with zero animation.
8. **Interruptibility and velocity handoff.** Every interactive animation must retarget smoothly from its live in-flight position and preserve pointer velocity when interrupted mid-motion. Keep stagger intervals tight (`30ms` to `60ms`, capped at `250ms` total cascade).
9. **Momentum flick dismissal.** Drag-to-dismiss sheets, drawers, and toasts must dismiss when flick velocity exceeds `0.11` units per millisecond even if total drag distance has not crossed the static distance threshold, and apply progressive rubber-band friction (`~0.55` damping factor) past hard boundaries.
10. **Compositor-only properties and theme-switch suppression.** Never mutate inherited root tokens on every drag frame; scope transitions explicitly to transform, opacity, or semantic color tokens under `250ms`.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Command palette or keyboard-shortcut action plays a `200ms` fade-and-scale animation | Set duration to `0ms` for all keyboard-triggered and high-frequency actions |
| Dropdown or popover opens with `ease-in` or animates from `scale(0)` at `transform-origin: center` | Switch to strong `ease-out`, start at `scale(0.95)` with `opacity: 0`, and set origin to the trigger anchor |
| Standard button or dialog bounces past `1.0` on click or open | Set spring `bounce = 0` (`damping ratio = 1.0`) |
| Blanket `transition: all 300ms` applied to interactive elements | Scope transitions explicitly to transform, opacity, or semantic color tokens under `250ms` |
| Switching light to dark theme causes text, borders, and cards to fade at uneven rates | Disable transitions across the tree during the theme-mutation frame |

## Sibling handoffs

- Pair with `kira-persona` for personality-specific motion curves (`brutalism` `0ms`, `typewriter` `steps(4)`, `tactile-spatial` momentum springs).
- Pair with `kira-accessibility` for full Reduced Motion and OS preference adaptation specs.
- Pair with `kira-tokens` for DTCG `2025.10` `motion.duration.*`, `motion.easing.*`, and `motion.spring.*` token paths.
