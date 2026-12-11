---
title: Popovers and tooltips behavioral contract
category: components
severity: Friction
---

# Popovers and tooltips

Anchored non-modal overlays display contextual controls (Popovers) or brief supplementary labels (Tooltips) near a trigger without blocking the whole screen.

## Strict separation of roles

- **Tooltip:** Short, read-only plain text clarification (such as an icon button's name plus keyboard shortcut `Archive (E)`). **Never** place links, buttons, inputs, or essential instructions inside a Tooltip because tooltips vanish when the pointer moves away and have no natural touch hover equivalent.
- **Popover:** Non-modal anchored card containing interactive controls, rich formatting pickers, citation previews, or quick filters. Light-dismisses on outside click or `Escape`.

## Timing, origin, and positioning rules

1. **Origin-aware entrance:** Both Popovers and Tooltips must set their scale transform origin to the exact anchor edge/point facing the trigger (`scale(0.96 -> 1.0)` + `opacity(0 -> 1)`), never viewport center.
2. **Tooltip warm-handoff cadence:**
   - First hover waits `400ms` before opening (`125ms` ease-out) to prevent accidental popup noise during pointer travel.
   - Once one tooltip in a group is open, moving across sibling triggers within `400ms` opens subsequent tooltips in **`0ms` with zero animation** (`instant` state).
   - Pressing `Escape` or clicking the trigger dismisses an open tooltip immediately without requiring pointer movement (`WCAG 1.4.13` Content on Hover or Focus: hoverable, dismissible, persistent).
3. **Collision-safe anchoring:** Automatically flip or shift along the viewport edge keeping `8` units of breathing room from window bounds and safe areas.

## Modality and platform matrix

| Modality | Behavioral requirement |
| --- | --- |
| **Pointer** | Tooltip remains open if the user moves the pointer onto the tooltip box itself (`WCAG 1.4.13`); Popover opens on click |
| **Touch** | Never rely on tooltips for critical information on touch screens; expose icon meanings via visible labels, secondary captions, or an explicit info Popover button (or OS native long-press hint where standard) |
| **Keyboard** | Focusing a trigger via `Tab` reveals its Tooltip without stealing focus, and `Escape` dismisses it; opening a Popover moves focus inside on next `Tab` (or immediately when triggered) and returns focus to trigger on `Escape` |
| **Screen reader** | Tooltip text binds to the trigger as its accessible name (if icon-only) or accessible description (if supplementary), avoiding duplicate double-announcements |

## Personality hooks

- `minimalism` & `tactile-spatial`: Compact `radius.sm` (`6` to `8` units) tooltip in inverted high-contrast or raised panel token, `125ms` origin-aware scale-fade (`160ms` for Popover).
- `brutalism`: `0` radius `1` unit solid ink box, `0ms` instant show after hover delay.
- `neobrutalism`: `2` unit solid ink border with `3px 3px 0` hard offset shadow on Popovers and `2px 2px 0` on Tooltips.
- `typewriter` & `editorial-print`: Crisp `1` unit ruled slip with footnote/marginalia typography.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Tooltip contains a `Learn more` link or `Copy` button that disappears before keyboard or touch users can reach it | Upgrade the overlay to a click-triggered Popover |
| Moving across five toolbar icons forces the user to wait `400ms` plus a fade animation five separate times | Implement tooltip warm-handoff so subsequent sibling hovers open in `0ms` |
| Tooltip vanishes when a screen-magnifier user moves their pointer onto the tooltip text to read it | Keep the tooltip persistent while pointer hovers either the trigger or the tooltip body, and dismiss on `Escape` (`WCAG 1.4.13`) |
| Popover scales in from `transform-origin: center`, appearing to drift sideways away from its button | Bind transform origin to the computed trigger anchor corner |
| Icon button sets both `aria-label="Archive"` and `aria-describedby` pointing to a tooltip reading `"Archive"`, making screen readers say `"Archive, Archive"` | Use the tooltip solely as the accessible name when identical, adding `aria-describedby` only when extra shortcut or detail text is present |
