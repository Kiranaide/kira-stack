---
title: Command palette behavioral contract
category: components
severity: Friction
---

# Command palette

The command palette is a high-frequency keyboard launcher (`Cmd+K` on macOS, `Ctrl+K` on Windows and Linux) for jumping to destinations, executing actions, and searching entities from anywhere in the app.

## Zero-animation speed law

Because power users open and close the command palette dozens to hundreds of times per day, **its open, filter, traversal, and close transitions must execute in `0ms` across every personality**. Even a `150ms` scale-fade adds perceptible lag when typing immediately after `Cmd+K` (`Cmd+K` followed within `30ms` by query keystrokes must never drop a single character).

## Anatomy and behavioral state machine

- **Anatomy:** Centered upper-third modal container (`top: 15%..20%` of viewport so result list height changes never shift the search input vertically!), auto-focused search field with zero-lag input buffering, scrollable grouped result list (`Recent`, `Actions`, `Navigation`, `Entities`), right-aligned keyboard shortcut hints per row, and optional footer key legend (`↑↓ Navigate`, `↵ Run`, `Esc Close`).
- **State transitions:**
  1. `open`: Captures focus into search input immediately on the same frame (`0ms`), displays `5` to `8` recent or contextual actions before typing starts, marks background `inert`, and contains overscroll inside the result list.
  2. `filtering`: Fuzzy-matches command names, synonyms, and category keywords synchronously; pins the input top edge fixed while the list below resizes; keeps the first match pre-highlighted so `Enter` executes immediately.
  3. `nested-page` (Multi-step commands such as `Change theme -> Dark`): Pressing `Enter` on a parent command drills into child options with a breadcrumb chip; pressing `Backspace` when the input is empty pops back to the parent level; pressing `Escape` closes or pops cleanly per consistent documented rule.
  4. `empty`: Displays `No commands matching '<query>'` with an optional fallback action such as `Search full text for '<query>'`.
  5. `close`: Dismisses in `0ms` and restores focus to the exact element active before `Cmd+K` unless the chosen command navigated to a new view.

## Modality and platform matrix

| Modality | Behavioral requirement |
| --- | --- |
| **Keyboard** | `Up`/`Down` arrows wrap or clamp cleanly through results; `Enter` executes active row; `Cmd+Enter` / `Ctrl+Enter` runs secondary action (such as open in new tab/split); pointer hover **must not** steal active row highlight while the user is actively typing or arrowing until the pointer physically moves! |
| **Pointer** | Clicking a visible header search/command trigger button opens the palette for mouse discoverability; moving the pointer highlights rows; clicking backdrop closes |
| **Touch** | On Mobile or iPad without hardware keyboard, expose the same search-and-action launcher as a full-height or top-anchored search sheet with virtual keyboard clearance and hidden footer keycap legends |
| **Screen reader** | Input exposes `combobox` controlling `listbox` via `aria-activedescendant`, announcing the active command name, group, and shortcut hint cleanly |

## Personality hooks

- `minimalism` & `tactile-spatial`: `radius.lg` (`12` to `16` units), `1` unit shadow ring + crisp modal elevation, `0ms` open/close, subtle `canvas.subtle` keycap badges.
- `brutalism`: `0` radius `2` unit solid ink terminal box, `0ms` open/close, inverted active command row.
- `neobrutalism`: `3` unit solid ink frame with `8px 8px 0` hard offset shadow, `0ms` open/close, vivid accent fill on active row.
- `typewriter`: Ruled index card command slip with monospace shortcut stamps in brackets `[CMD+K]`.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Command palette fades and scales open over `220ms`, dropping the first two letters typed right after `Cmd+K` | Enforce `0ms` instant mount and synchronous input focus |
| Vertically centering the palette (`align-items: center`) causes the search box to jump up and down as filtered result counts shrink from 10 to 2 | Pin the palette top edge at a fixed upper-third offset (`15%` to `20%` from viewport top) |
| Resting stationary mouse cursor happens to sit over row 4 while user arrows down, snapping highlight back to row 4 on re-render | Ignore pointer-over events until actual pointer movement coordinates change (`pointermove` delta > 0) |
| Command palette is reachable only via undocumented `Cmd+K` shortcut with zero clickable UI trigger | Provide a visible search/command button displaying the platform shortcut (`⌘K` or `Ctrl+K`) |
