---
title: Disclosure, tabs, and accordions contract
category: components
severity: Barrier
---

# Disclosure: tabs, accordions, and progressive reveal

Progressive disclosure keeps screens calm by showing primary controls upfront and revealing secondary details on demand without losing spatial context.

## Choosing between Tabs and Accordions

- **Tabs (`2` to `6` peer views):** Switch between mutually exclusive views of the same entity at the same hierarchy level (for example, `Overview`, `Activity`, `Settings`). Never stack tabs into two wrapped rows; scroll horizontally with visible overflow cues or switch to a sidebar/picker when items exceed horizontal space, especially at `200%` zoom.
- **Accordion / Collapsible Disclosure:** Vertically stacked sections that expand inline so users can scan all headings at once or compare two open sections simultaneously (prefer independent multi-open disclosures unless exclusive single-open mode saves critical vertical viewport space).

## State machine and keyboard contract (`Barrier`)

| Pattern | Keyboard and focus mechanics |
| --- | --- |
| **Tabs** | Tab list is **one** `Tab` stop (`tablist`); `Left`/`Right` arrows (or `Up`/`Down` on vertical tabs) move across `tab` items, skipping disabled tabs; `Home`/`End` jump to first/last tab; auto-activate tab panel immediately when panels load instantaneously from memory, or require `Enter`/`Space` manual activation when switching triggers heavy network loads; next `Tab` moves into the active `tabpanel` |
| **Accordion** | Each disclosure header is an ordinary semantic heading wrapping a full-width `<button>` (`Enter`/`Space` toggles `aria-expanded`); arrow keys remain free for normal page reading unless grouped as an explicit toolbar; never hide required form fields silently inside a collapsed section when validation fails. Auto-expand and scroll to any collapsed section containing an invalid field on submit. |

## Visual and motion precision

1. **Seamless active tab indicator:** For pill or filled tab bars where text color must invert smoothly as the active pill slides across items, use a clipped duplicate active layer (`clip-path: inset(...)` over `180ms` ease-out) or instant state switch (`0ms` when keyboard-triggered) so text never flashes illegible mid-transition contrast.
2. **Non-color active tab marker:** Mark the selected tab with a `2` unit bottom bar, raised pill fill, or bold weight plus border, never hue alone.
3. **Accordion height expansion:** Expand disclosure content smoothly (`160ms` to `220ms` ease-out, `0ms` in Brutalism or Reduced Motion) without content text squishing vertically during reveal.

## Modality and platform matrix

| Modality | Behavioral requirement |
| --- | --- |
| **Pointer** | Full accordion header row (label + chevron + spacer) is clickable |
| **Touch** | Tab triggers and accordion headers meet `44pt` / `48dp` minimum height; horizontal tab strips never hijack OS edge-swipe back gestures |
| **Keyboard** | Full roving tabindex on Tabs; `Tab` traversal on Accordion header buttons |
| **Screen reader** | Tabs link `tab` to `tabpanel` via `aria-controls` / `aria-labelledby` and announce `selected, 2 of 4`; Accordions announce `expanded` or `collapsed` |

## Personality hooks

- `minimalism`: Hairline bottom border under tab bar with `2` unit crisp ink active underline or subtle concentric pill track.
- `brutalism`: Interlocking `1` unit bordered grid tabs; active tab inverts fill or drops bottom border seamlessly into the panel cell in `0ms`.
- `neobrutalism`: `2` unit solid bordered folder-style or block tabs; active tab wears `accent.solid` fill or `2px 2px 0` hard offset lift.
- `typewriter`: Index-folder notched tabs or numbered ruled ledger disclosures with `+` / `−` monospace state markers.
- `editorial-print`: Clean serif or sans section kickers separated by `1` unit horizontal rules with quiet disclosure toggles.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Pressing `Right Arrow` in a tab list lands on and activates a disabled tab | Skip disabled tabs during arrow-key traversal |
| Seven tabs wrap onto two jagged rows on mobile or at `200%` text zoom | Cap tabs at `2` to `6` concise labels and switch to a sidebar or picker when space overflows |
| Form submit fails silently because an invalid field sits inside a collapsed accordion section | Auto-expand any collapsed disclosure containing an error and focus the first invalid field |
| Active tab differs from inactive tabs solely by blue text versus gray text (`< 3:1` difference) | Add a `2` unit active underline, pill container, or border change alongside text contrast |
| Accordion chevron icon is a tiny `16 x 16` button while clicking the heading text does nothing | Wrap the entire header row label and chevron inside one full-width `<button>` inside the heading |
