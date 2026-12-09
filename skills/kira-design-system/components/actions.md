---
title: Actions behavioral contract
category: components
severity: Barrier
---

# Actions: buttons, icon buttons, hold-to-confirm, and segmented controls

Actions trigger immediate state changes, mutations, or mode switches. Navigation to a new destination belongs to links rather than buttons.

## Anatomy and allowed variants

- **Anatomy:** Hit container, optional leading glyph, verb-first text label, optional trailing disclosure glyph or keyboard shortcut hint, and loading overlay slot that preserves container width.
- **Allowed variants:**
  - `primary`: Filled `color.accent.solid` or high-contrast ink fill. At most **one** `primary` action per view or dialog footer.
  - `secondary`: Neutral background or `color.stroke.control` outline for peer actions.
  - `ghost`: Borderless resting frame for dense toolbars; reveals background tint on fine-pointer hover and `2` unit focus ring on keyboard focus.
  - `destructive`: Reserved exclusively for data-loss or revocation mutations; uses `color.status.danger.*` or a `1800ms` linear hold-to-confirm fill wipe.
- **Icon-only button:** Must carry an explicit action-oriented accessible name such as `Delete draft`, never `Trash icon`, and must expand its hit box to modality minimums even when the glyph measures `16` to `20` units.
- **Segmented control:** Mutually exclusive view or filter switcher with `2` to `5` segments of equal height, single-tab-stop roving arrow-key navigation, and an animated or snapped active selection indicator.

## State machine

| State | Visual and behavioral contract |
| --- | --- |
| `idle` | Base semantic fill and stroke; `2` unit optical padding reduction on any side holding an icon |
| `hovered` | Active exclusively on hover-capable fine pointers; shifts fill lightness by `0.04` OKLCH `L` |
| `focused-visible` | High-contrast `2` unit minimum `color.stroke.focus` ring passing `3.0:1` against surroundings |
| `pressed` | Immediate pointer-down or `Space`/`Enter` response: `scale(0.97)` in Minimalism and Tactile-Spatial, `(+2, +2)` shadow-collapsing offset in Neobrutalism, `0ms` polarity invert in Brutalism, or `1` unit downward key shift in Typewriter |
| `loading` | Locks duplicate submission without collapsing width; announces busy status politely; replaces or fades label into a centered indicator |
| `disabled` | Avoid disabling form submit buttons; when genuinely unavailable, expose disabled semantics and explain why via adjacent text or keyboard-reachable help |

## Modality and platform matrix

| Modality | Behavioral requirement |
| --- | --- |
| **Pointer** | Responds on pointer-down, fires action on pointer-up inside bounds, cancels cleanly if dragged outside before release |
| **Touch** | Minimum `44 x 44 pt` on iOS, `48 x 48 dp` on Android, `8` unit gap between neighbor actions, zero sticky hover after tap |
| **Keyboard** | Focusable via `Tab`; activates on `Enter` and `Space`; segmented controls move selection with `Left` and `Right` arrows |
| **Screen reader** | Announces verb-first label, role `button` or `radio` inside segmented groups, and `busy` or `pressed` toggle states |

## Personality hooks

- `minimalism` & `tactile-spatial`: Concentric `radius.sm` or `radius.pill`, `scale(0.97)` press over `120ms` ease-out, zero drop shadow on primary fill.
- `brutalism`: `0` radius, `1` unit solid border, `0ms` full foreground-background polarity invert on press.
- `neobrutalism`: `2` unit solid ink border, `4px 4px 0` hard offset shadow collapsing by `2` units on press.
- `typewriter` & `editorial-print`: `0` to `2` unit sharp corners, `1` unit ruled borders on secondary actions, mechanical `1` unit press shift.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Toolbar or dialog footer renders two `primary` filled buttons side by side | Demote the secondary choice to `secondary` or `ghost` |
| Button width jumps narrower when entering `loading` state | Preserve the resting label width and overlay the indicator inside the locked box |
| Hold-to-delete button releases slowly over `2000ms` when the user lets go early | Fill slowly (`1800ms` linear) while held, and snap back fast (`160ms` ease-out) on release |
| Icon-only close button lacks an accessible name or measures `20 x 20` hit area | Set accessible name `Close dialog` and pad hit area to `44` / `48` touch or `28+` pointer units |
| Action button labeled `Submit` or `Yes` | Rename to verb plus object such as `Save profile` or `Delete workspace` |
