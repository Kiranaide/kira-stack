---
name: kira-ui-components
description: Eleven code-free cross-platform behavioral contracts for core UI controls and navigation shells across Web, Desktop, and Mobile (actions, text inputs, selection controls, menus/pickers, containers/cards, dialogs/sheets, popovers/tooltips, disclosure/tabs, navigation shells, command palette, and feedback/status). Use when specifying, building, or reviewing interactive UI components, states, keyboard contracts, or modality behavior.
license: MIT
metadata:
  version: "1.0.0"
---

# Kira UI components

Cross-platform, code-free behavioral contracts for core UI controls and navigation chrome across Web, Desktop, and Mobile. Each contract defines anatomy, complete state machines, keyboard and touch modality rules, and personality hooks.

## Non-negotiable floor

- **Complete state cycles:** Every interactive control specifies `Idle`, `Hovered` (gated to fine hover-capable pointers), `Focused-Visible` (`>= 3.0:1`), `Pressed`, `Disabled`, `Loading`, `Empty`, and `Error` as applicable.
- **No nested interactives:** Never place a button, link, or checkbox inside another interactive container.
- **Modality hit targets:** `44 x 44 pt` (iOS), `48 x 48 dp` (Android) with `8` unit gaps; `28` to `32` units fine pointer (`24 x 24` absolute floor); `16` unit font-size floor on mobile text inputs.
- **One primary action per container:** At most one primary filled button per container; verb-first action labels matching outcome toasts; Undo over confirmation for reversible edits.
- **Frequency-gated motion:** `0ms` on command palettes and keyboard-initiated commands; origin-aware popovers and menus; tooltip warm-handoff.

## Component contracts (load only what is in scope)

- [references/actions.md](references/actions.md): Button, Icon Button, Hold-to-Confirm destructive action, Segmented Control.
- [references/text-inputs.md](references/text-inputs.md): Text Field, Textarea, Search, Passkey and OTP verification, mobile keyboard and zoom rules.
- [references/selection-controls.md](references/selection-controls.md): Checkbox, Radio, Switch, Slider and Range with single-pointer step controls.
- [references/menus-and-pickers.md](references/menus-and-pickers.md): Fixed-option Select, Searchable Combobox, Dropdown Menu, Context Menu.
- [references/containers-and-cards.md](references/containers-and-cards.md): Card, Panel, Structural Divider, non-interactive versus actionable container rules.
- [references/dialogs-and-sheets.md](references/dialogs-and-sheets.md): Modal Dialog, Side Drawer, Mobile Bottom Sheet with velocity flick dismissal.
- [references/popovers-and-tooltips.md](references/popovers-and-tooltips.md): Origin-aware Popover, Tooltip with skipped subsequent delay and touch parity.
- [references/disclosure-and-tabs.md](references/disclosure-and-tabs.md): Tabs, Accordion, Progressive Disclosure group.
- [references/navigation-shells.md](references/navigation-shells.md): Desktop Sidebar and Menu Bar, Mobile Bottom Tab Bar, Breadcrumbs, Back behavior.
- [references/command-palette.md](references/command-palette.md): Zero-animation keyboard launcher, instant filtering, grouped commands, shortcut display.
- [references/feedback-and-status.md](references/feedback-and-status.md): Stacked Toast with hover and focus pause, Inline Alert, Badge versus Chip boundary, Skeleton, Empty State, and Error recovery cycle.

## Sibling handoffs

- Pair with `kira-workflow-patterns` for data tables, charts, agentic AI flows, split panes, and offline sync.
- Pair with `kira-persona` for visual personality hooks on buttons, cards, inputs, dialogs, and feedback.
- Pair with `kira-accessibility` for full WCAG 2.2/3.0 and OS preference adaptation rules.
- Pair with `kira-bahasa-guide` for Indonesian button labels, errors, empty states, and screen-reader copy.
- Run `kira-design-audit` before final handoff.
