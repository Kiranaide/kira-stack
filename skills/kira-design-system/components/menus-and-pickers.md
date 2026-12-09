---
title: Menus and pickers behavioral contract
category: components
severity: Barrier
---

# Menus and pickers: select, combobox, dropdown menu, and context menu

Separate value-picking form controls from action-triggering command menus. Never build an action menu with select semantics or a form picker with menu-link semantics.

## Choosing the right pattern

- **Fixed-option Select (`6` to `25` static options):** Form control choosing a value; prefer native platform picker controls first, restyled visually only when full keyboard typeahead, mobile wheel or sheet ergonomics, and screen-reader parity stay intact.
- **Searchable Combobox (`20+` options, dynamic server filtering, or multi-tag picking):** Text input paired with an anchored suggestion listbox supporting instant filtering, clear selection, and empty-match feedback.
- **Dropdown Menu & Context Menu:** Transient command list triggered by a menu button, right-click, touch long-press, or `Shift+F10` / `ContextMenu` key; items trigger commands, toggle menu checkmarks, or navigate, never form value bindings.

## State machine

| State | Visual and behavioral contract |
| --- | --- |
| `closed` | Trigger shows current selected label (Select) or action label plus disclosure indicator (Menu) |
| `opening` | Scales from `0.96` to `1.0` with `opacity: 0 -> 1` anchored to trigger corner (`transform-origin` at trigger anchor) in `150ms` to `200ms` ease-out (`0ms` in Brutalism or when opened via keyboard arrow) |
| `open & navigating` | Focus moves into list or stays in Combobox input with active-descendant highlight; collision-flips cleanly within viewport bounds with `8` unit edge clearance and contained overscroll |
| `empty-filter` | Combobox shows calm inline `No matches for '<query>'` inside the popup rather than collapsing abruptly |
| `closing` | Exits `25%` faster than open (`110ms` to `150ms`), restores focus directly to the trigger control unless focus moved intentionally to the next field via `Tab` |

## Modality and platform matrix

| Modality | Behavioral requirement |
| --- | --- |
| **Pointer** | Single click opens, or drag-press-and-release selects in one motion; diagonal pointer movement toward an open submenu uses a safe triangle grace delay so submenus do not snap shut prematurely |
| **Touch** | Option rows meet `44pt` / `48dp` height; long lists or multi-column pickers on compact mobile screens may present inside a bottom sheet rather than a cramped floating box; right-click context menus have an explicit visible `More actions` three-dot button |
| **Keyboard** | `Down`/`Up` arrows traverse items while skipping disabled entries; typeahead characters jump to matching items in Selects and Menus; `Home`/`End` jump to bounds; `Enter` selects; `Escape` closes and returns focus to trigger |
| **Screen reader** | Select exposes `combobox` / `listbox` with selected state; Action Menu exposes `menu` / `menuitem` / `menuitemcheckbox`; Combobox announces filtered match count politely |

## Personality hooks

- `minimalism`: `radius.md` floating panel, `1` unit translucent shadow ring, `4` unit inner item radius (`outer = inner + 4` padding), origin-aware `160ms` scale-fade.
- `brutalism`: `0` radius flush dropdown sharing `1` unit solid border with trigger, `0ms` instant open, inverted active row.
- `neobrutalism`: `2` unit solid ink border, `6px 6px 0` hard offset shadow, bold active highlight fill.
- `typewriter`: Crisp `1` unit ruled index slip with contact shadow and `1` unit left stamp bar on highlighted item.
- `tactile-spatial`: Concentric squircle menu (`14` unit outer radius, `8` unit inner item radius, `6` unit padding) with smooth origin-aware spring (`bounce = 0`).

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Custom `<div>` and `<ul>` replaces native `<select>` for a basic 8-item country or sort field and drops typeahead and mobile wheel support | Use native platform select semantics first, or enforce full WAI-ARIA APG listbox keyboard, typeahead, focus-return, and touch parity |
| Menu scales open from `transform-origin: center` instead of the corner touching its trigger button | Anchor transform origin dynamically to the trigger attachment edge |
| Every action hidden solely inside a right-click context menu with no touch or button discovery path | Provide a visible `More actions` trigger alongside right-click and `Shift+F10` support |
| Arrow-key navigation lands on and activates disabled menu items | Skip disabled items or allow focus read-only inspection without activation |
| Scrolling a 50-item select list scrolls the document behind the popup | Apply overscroll containment to the popup scroll viewport |
