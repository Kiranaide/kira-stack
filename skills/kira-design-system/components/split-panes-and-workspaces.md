---
title: Split panes, adaptive workspaces, and direct manipulation contract
category: components
severity: Barrier
---

# Split panes, adaptive workspaces, and direct manipulation

Complex Desktop, Tablet, and Web workspaces organize multi-pane master-detail flows and direct-manipulation canvases that must adapt seamlessly down to single-column Mobile stacks.

## 1. Adaptive split-pane and multi-window law

- **Expanded Desktop & Tablet (`>= 900` units):** Render master-detail or three-pane workspaces (`Navigation Rail -> Entity List -> Detail / Inspector`) separated by resizable `1` unit visual dividers with an invisible **`12` to `16` unit pointer/touch hit gutter** (`24` units minimum on touch tablets).
- **Compact Mobile & Narrow Windows (`< 900` units or `200%` zoom):** Transform the split pane cleanly into a **hierarchical push stack** (`Entity List` pushes `Detail` screen, `Inspector` opens as a Bottom Sheet) while preserving selection state, draft edits, and URL/route addressability when resizing across the threshold!
- **Splitter keyboard and double-click contract (`Barrier`, WCAG `2.1.1` & `2.5.7`):**
  - Every resize divider is focusable via `Tab` (`role="separator"`, `aria-valuenow`, `aria-valuemin`, `aria-valuemax`).
  - `Left`/`Right` (or `Up`/`Down`) arrows resize the pane by `16` to `24` units per press (`Shift+Arrow` jumps `64` units); `Home` / `End` snap to min/max bounds; `Enter` or double-clicking the divider toggles collapse or resets to default split ratio!
  - Enforce sensible minimum pane widths (`min-width: 0` on flex/grid children + content floor such as `240` units) and auto-collapse past a snap threshold rather than crushing pane text into single-letter vertical columns.

## 2. Drag-and-drop, kanban, and canvas manipulation (`Barrier`, WCAG `2.5.7`)

1. **Mandatory single-pointer & keyboard parity:**
   - Every draggable list row, kanban card, tab, or canvas node **must** support keyboard reordering (`Space`/`Enter` to pick up, arrow keys to move with live screen-reader announcements `"Moved item to position 3 of 7"`, `Space`/`Enter` to drop, `Escape` to cancel and restore original slot) **and** a single-click/tap alternative (`Move to...` menu or `Move up` / `Move down` actions) requiring zero pointer dragging.
2. **Physical drag polish:**
   - Capture active pointer ID (`setPointerCapture`) and preserve the exact grab offset from pointer-down so the dragged item never snaps its corner unnaturally under the cursor.
   - Apply `user-select: none` strictly on the drag surface while active (never globally on body prose).
   - Auto-scroll the container smoothly when dragging within `40` units of a scroll edge, accelerating proportionally to edge proximity.
   - Leave a clear placeholder drop slot matching the item's dimensions so surrounding items shift predictably without chaotic layout thrashing.

## Personality hooks

- `minimalism`: `1` unit subtle divider line that illuminates a `2` unit centered pill handle on fine-pointer hover or focus; lifted drag card gains subtle shadow ring and `1.02` scale (`140ms` ease-out).
- `brutalism`: `1` unit stark structural border expanding to `3` unit solid ink bar while focused/resizing; `0ms` dashed or inverted drop slot.
- `neobrutalism`: `2` unit solid ink splitter with visible center grip ticks; lifted drag card expands hard offset shadow from `4px 4px 0` to `8px 8px 0`.
- `typewriter`: Double-rule ledger divider; lifted card shows crisp dashed `1` unit registration marks at target drop slot.
- `tactile-spatial`: Velocity-aware spring settling (`stiffness: 380, damping: 34, bounce: 0`) into the target drop slot on release.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Split-pane resize divider is a `1px` mouse-only `<div>` impossible to grab on touch or resize by keyboard | Expand invisible hit gutter to `12` to `24` units, make `role="separator"` focusable, and wire arrow-key stepping plus `Enter` collapse toggle |
| Shrinking a desktop window from `1200` to `500` units squeezes three split panes into `160` unit crushed columns | Collapse inspector/master panes cleanly into drawers or a stacked navigation view below the container width threshold |
| Kanban card reordering works only by dragging with a mouse | Add keyboard pickup/arrow/drop support with live position announcements plus a single-click `Move to column...` action (`2.5.7`) |
| Grabbing the right edge of a `300` unit card snaps the card's top-left `(0,0)` corner under the cursor | Record initial pointer grab offset on pointer-down and apply relative delta translations |
| Pressing `Escape` mid-drag drops the item in the wrong half-way slot instead of cancelling | Cancel the drag cleanly on `Escape` and return the item to its original index |
