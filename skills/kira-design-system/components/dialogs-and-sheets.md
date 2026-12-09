---
title: Dialogs, drawers, and bottom sheets contract
category: components
severity: Barrier
---

# Dialogs, side drawers, and bottom sheets

Modal overlays interrupt the main canvas and demand focus containment until dismissed. Choose the lightest overlay that fits the task; prefer inline expansion or non-modal popovers whenever background context remains useful.

## Pattern selection by task and platform

- **Modal Dialog:** High-stakes confirmation, short focused creation form, or blocking decision. Anchors centered in the viewport on Desktop and Web (`transform-origin: center`); converts to a bottom sheet or full-screen modal on compact Mobile viewports when content exceeds three fields.
- **Side Drawer / Inspector:** Multi-section detail view, filter panel, or settings inspector (`320` to `560` units wide) sliding from the inline-end edge on Desktop and Tablet.
- **Bottom Sheet:** Thumb-friendly mobile and tablet overlay supporting snap detents (for example, `50%` half-sheet and `92%` expanded sheet) and momentum flick dismissal.

## State machine and focus contract (`Barrier`)

| Phase | Required behavior |
| --- | --- |
| `opening` | Stores previously focused trigger reference; marks background canvas `inert` (never place `aria-hidden` on an ancestor wrapping the dialog itself!); locks background scroll and contains overscroll inside the dialog body; Modal scales `0.96 -> 1.0` (`transform-origin: center`, `180ms` to `240ms` ease-out), Sheet/Drawer translates from `100%` of its own axis size (`240ms` to `360ms` drawer curve `[0.32, 0.72, 0, 1]` or spring) |
| `active` | Moves initial focus to the first primary input (forms), the Cancel button (destructive confirmations, preventing accidental `Enter` destruction), or the dialog heading/close button; traps `Tab` and `Shift+Tab` inside the active layer |
| `dragging` (Sheets) | Tracks pointer 1:1 via `setPointerCapture`, ignores secondary touch fingers, applies `0.55` rubber-band damping past the top detent, and dismisses immediately if downward flick velocity exceeds `0.11` units/ms |
| `closing` | Triggered by explicit Close button, `Escape` key, backdrop click (disabled only when unsaved user input would be lost without a prompt or draft save), or sheet flick; exits `20%` to `25%` faster than entrance and **restores focus directly to the original trigger** |

## Modality and platform matrix

| Modality | Behavioral requirement |
| --- | --- |
| **Pointer** | Backdrop click dismisses non-destructive overlays; close button sits in a consistent top-end corner (`>= 28` pointer / `44` touch target) |
| **Touch** | Bottom sheets include a visual drag grabber handle **plus** an explicit accessible close button or tap-scrim action so users never depend solely on swipe gestures (WCAG `2.5.7`); respects bottom safe-area and virtual keyboard resize |
| **Keyboard** | `Escape` dismisses the topmost open overlay layer only; `Tab` cycles strictly within the modal |
| **Screen reader** | Exposes `dialog` or `alertdialog` role with programmatic title link (`aria-labelledby` with unique runtime ID, never hardcoded static IDs that collide across instances) |

## Personality hooks

- `minimalism`: `radius.lg` (`14` units), `1` unit shadow ring + soft ambient elevation, `180ms` ease-out scale from `0.97`, neutral `40%` dark scrim.
- `brutalism`: `0` radius, `2` unit solid ink frame, `0ms` instant presentation, stark flat scrim.
- `neobrutalism`: `3` unit solid ink border, `8px 8px 0` hard offset shadow, crisp `160ms` entrance.
- `typewriter`: Crisp index-sheet frame with `1` unit outer border and `1` unit inset rule, `120ms` mechanical snap.
- `tactile-spatial`: Concentric `20` to `28` unit top sheet corners matching device screen curvature on mobile, velocity-handed spring (`bounce: 0.15` on flick sheets, `bounce: 0` on centered desktop modals).

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Backdrop wrapper around the modal sets `aria-hidden="true"`, hiding the modal itself from screen readers | Mark sibling background containers `inert` and keep the modal tree fully exposed to assistive tech |
| Destructive confirmation modal auto-focuses the red `Delete` button so pressing `Enter` destroys data by reflex | Auto-focus `Cancel` on irreversible destructive confirmations, or use optimistic Undo instead |
| Mobile bottom sheet can only be closed by dragging the grabber bar downward | Pair drag-to-dismiss with a tappable backdrop and a `44 x 44` Close button (`2.5.7`) |
| Dialog hardcodes `id="modal-title"` so two mounted dialogs collide | Generate a unique instance-scoped ID per dialog instance |
| Closing a modal drops keyboard focus back to `document.body` at the top of the page | Restore focus to the exact trigger element (or the next logical sibling if the trigger was deleted) |
