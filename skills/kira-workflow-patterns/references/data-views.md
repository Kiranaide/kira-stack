---
title: Data views, tables, and virtualized lists contract
category: components
severity: Barrier
---

# Data views: tables, virtualized lists, sorting, and bulk selection

Data views maximize scan speed, numerical comparison accuracy, and keyboard efficiency across large record sets.

## Semantic table vs interactive 2D grid (`Barrier`)

Do **not** slap `role="grid"` onto a standard data table!
- **Semantic Data Table (`table`):** Default for read-mostly tables with sortable headers, row checkboxes, links, and row action menus. Users navigate naturally with `Tab` across interactive controls and standard screen-reader table-cell shortcuts.
- **Interactive 2D Data Grid (`grid` / `treegrid`):** Use **only** when implementing full spreadsheet-style 2D cell-by-cell arrow-key navigation (`Up`, `Down`, `Left`, `Right`, `Home`, `End`, `Enter` to edit cell, `Escape` to exit cell edit). Declaring `grid` without full 2D keyboard navigation breaks screen readers and keyboard users.

## Visual alignment and numeral laws

1. **Alignment by data type:**
   - Text, names, IDs, and status badges: **align start** (left in LTR, right in RTL).
   - Quantities, currency, percentages, durations, and numeric metrics: **align end** (right in LTR) with **`tabular-nums`** enabled and consistent decimal precision so magnitudes compare vertically at a glance.
   - Column headers align to the exact same edge as their column's cell values!
2. **Tufte data-ink restraint:** Prefer horizontal `1` unit row dividers (excluding Raw Brutalism where full exposed cell grids are intentional); avoid zebra striping unless tables exceed `8` wide columns without hover support.
3. **Sortable header mechanics:** Wrap each sortable column header label inside a real `<button>` inside `<th>` (never an unfocusable `onClick` on `<th>` itself!), setting `aria-sort="ascending" | "descending" | "none"` on the `<th>` and keeping sort direction arrows persistently visible on the active sorted column.
4. **Multi-select & bulk action bar:**
   - Header `Select all` checkbox must evaluate to `unchecked` (never `checked`!) when `row_count === 0`, and `indeterminate` when a partial subset is selected.
   - When all rows on page 1 of a 500-row dataset are checked, clearly state `25 rows on this page selected` with an explicit option `Select all 500 matching rows`.
   - Surface bulk actions in a non-obscuring toolbar or docked action bar reachable via keyboard without covering focused rows (`WCAG 2.4.11`).
5. **Virtualization and compact responsiveness:**
   - Virtualize lists and tables exceeding `100` rendered rows while preserving total `aria-rowcount` / `aria-rowindex` metadata and smooth momentum scrolling.
   - On compact Mobile viewports (`< 640` units), either pin the primary identifier column horizontally with visible scroll shadows or transform rows into structured key-value summary cards. Never crush 8 columns into unreadable `8px` vertical slivers.

## Personality hooks

- `minimalism`: Clean `1` unit subtle horizontal hairlines, sticky translucent-free opaque header, `compact` `36` to `40` unit row height on desktop.
- `brutalism`: Full exposed `1` unit vertical and horizontal cell borders, monospace coordinates, `0ms` row selection invert.
- `neobrutalism`: `2` unit solid ink outer table frame and `2` unit header divider with `1` unit internal row lines and bold selected-row fill.
- `typewriter` & `editorial-print`: Classic accounting and broadsheet table with a heavy `2` unit top rule, `1` unit header rule, clean horizontal row hairlines, zero outer side borders, and crisp flush-right `tabular-nums`.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Read-only table with action buttons declares `role="grid"` without 2D arrow-key cell navigation | Use semantic `table` markup and reserve `grid` strictly for full 2D arrow-navigable spreadsheets |
| Sortable column binds `onClick` directly to `<th>` so keyboard users cannot tab to or sort the column | Place a full-width `<button>` inside `<th>` and update `aria-sort` on the `<th>` |
| Currency column (`$1,240.00`, `$8.50`) is left-aligned with proportional numerals | Right-align numeric columns (along with their header) and enforce `tabular-nums` |
| Empty table with `0` rows renders the `Select all` header checkbox in the `checked` state | Guard `allSelected = rows.length > 0 && selectedCount === rows.length` and disable `Select all` when empty |
| Sticky table header hides the focused checkbox when a user tabs backward up the table | Apply `scroll-padding-block-start` equal to the sticky header height |
