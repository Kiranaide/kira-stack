---
name: kira-design-system
description: Universal, code-free cross-platform design system for Web, Desktop, and Mobile with pluggable visual personalities, W3C DTCG 2025.10 OKLCH and motion-physics tokens, WCAG 2.2 AA plus APCA perceptual contrast gates, 16 behavioral component contracts, and Designer DX playbooks. Use when designing, reviewing, specifying, or auditing interfaces, design tokens, visual personalities, accessibility, motion, copy, or DESIGN.md files across any platform or stack.
license: MIT
metadata:
  version: "2.0.0"
---

# Kira design system

Universal, code-free design, token, accessibility, motion, and behavioral specification for Web, Desktop, and Mobile.

This skill separates unbreakable **Universal Invariants** from swappable **Personality Packs** across six expression axes. It requires zero framework code and works whether a project has a root `DESIGN.md` file or none at all.

## Execution workflow

Follow these four steps in order on every design, specification, generation, or review task:

1. **Enforce Universal Invariants first.** Every screen and control must clear the invariant floor before any personality rule applies. No personality overrides accessibility, modality hit targets, state completeness, or anti-slop copy rules.
2. **Resolve the active Personality Pack and three Context Dials.**
   - If the user names a built-in pack in `personalities/`, load that file.
   - Otherwise, check whether the project root has a `DESIGN.md` file and read its declared personality and overrides. Do not require or create `DESIGN.md` unless the user asks to persist decisions.
   - If the user names an unlisted style or a blend of styles, follow [dx/authoring-personalities.md](dx/authoring-personalities.md) to synthesize a six-axis profile constrained by all invariants, apply it immediately, and offer in one sentence at the end to save it into `personalities/`.
   - If neither the user nor a `DESIGN.md` specifies a style: propose a domain-fitted personality with a one-line confirmation when starting a brand-new product or redesign, and default to [personalities/minimalism.md](personalities/minimalism.md) on quick fixes or audits.
   - Set the three orthogonal Context Dials from [tokens/resolver-and-context-dials.md](tokens/resolver-and-context-dials.md): `Polarity` as light, dark, or high-contrast; `Density` as compact, balanced, or spacious; and `Platform` as web, desktop, or mobile.
3. **Apply Component Behavioral Contracts.** Load only the files in `components/` that match the controls and workflows in scope. Follow their anatomy, state machine, modality matrix, and personality hooks.
4. **Run the Pre-Delivery Audit.** Walk the finished specification, design, or screen against [dx/pre-delivery-audit.md](dx/pre-delivery-audit.md) and fix every `Barrier` and `Friction` violation before handoff.

## 1. Universal invariants

All eight files below apply to every task regardless of personality or platform:

- [invariants/hierarchy-and-spatial-math.md](invariants/hierarchy-and-spatial-math.md): Attention order, base-4 unit math, concentric corner geometry, optical alignment, and divider spacing.
- [invariants/color-and-dual-contrast.md](invariants/color-and-dual-contrast.md): Perceptual OKLCH ramps, role isolation, dual WCAG 2.2 AA and APCA `Lc` contrast gates, dark halation control, and Display P3 gamut discipline.
- [invariants/typography-and-numerals.md](invariants/typography-and-numerals.md): Two-family cap, role scale, unitless line-height, size-coupled `em` tracking, reading measure, `tabular-nums`, and punctuation rules.
- [invariants/motion-physics-and-frequency.md](invariants/motion-physics-and-frequency.md): Frequency gate, custom `ease-out` and spring physics laws, asymmetric exit timing, `0.97` press scale, zero default bounce, and origin-aware overlays.
- [invariants/cross-platform-ergonomics.md](invariants/cross-platform-ergonomics.md): Guest-in-OS boundary across Web, Desktop, and Mobile, pointer versus touch hit targets, hover gating, safe areas, and scroll containment.
- [invariants/accessibility-outcomes.md](invariants/accessibility-outcomes.md): WCAG 2.2 Level AA normative rules unified with WCAG 3.0 outcome categories and `Barrier` versus `Friction` severity tags.
- [invariants/os-preference-adaptations.md](invariants/os-preference-adaptations.md): Deterministic adaptations for Reduced Motion, Reduced Transparency, High and Forced Contrast, and 200 percent text scaling.
- [invariants/anti-slop-and-copy.md](invariants/anti-slop-and-copy.md): Visual anti-slop red lines, banned AI prose vocabulary, verb-first action labels, ON-state toggles, calm inline recovery errors, and Undo-over-confirmation flows.

## 2. Universal tokens and tool sync

- [tokens/dtcg-three-tier-schema.md](tokens/dtcg-three-tier-schema.md): Three-tier W3C DTCG `2025.10` token hierarchy covering Base Values, Semantic Roles, and Component Slots across OKLCH color, type, space, geometry, depth, and dual motion physics.
- [tokens/resolver-and-context-dials.md](tokens/resolver-and-context-dials.md): Orthogonal DTCG `2025.10` Resolver modifier order for `personality`, `polarity`, `density`, and `platform`.
- [tokens/design-tool-mapping.md](tokens/design-tool-mapping.md): Variable collection and mode mapping for FigCraft and Figma Variables.

## 3. Personality packs

Each pack locks six orthogonal axes together: corner and stroke geometry, depth and material, OKLCH palette polarity, typographic rhythm, motion physics, and default spatial density.

- [personalities/_template.md](personalities/_template.md): Schema and invariant verification gate for new or blended personalities.
- [personalities/minimalism.md](personalities/minimalism.md): Quiet Swiss and Linear precision with low-chroma neutrals, concentric radii, `1px` translucent shadow rings, and zero-bounce `< 220ms` motion.
- [personalities/brutalism.md](personalities/brutalism.md): Raw structural honesty with `0px` corners, exposed `1px` grid dividers, stark monochrome plus one signal hue, and `0ms` instant state cuts.
- [personalities/neobrutalism.md](personalities/neobrutalism.md): Graphic utility with `2px` to `3px` solid ink strokes, hard zero-blur offset shadows that collapse by `2px` on press, and vivid unblended fills on warm cream.
- [personalities/typewriter.md](personalities/typewriter.md): Mechanical analog cadence with archival paper tint, carbon-ribbon ink, `1px` ledger hairlines, flush-left monospace or slab-serif rhythm, and discrete step snaps.
- [personalities/tactile-spatial.md](personalities/tactile-spatial.md): Physical spring momentum on gesture sheets and flick interactions, concentric squircle and pill shapes, and translucent blur reserved strictly for floating navigation chrome.
- [personalities/editorial-print.md](personalities/editorial-print.md): Broadsheet and magazine storytelling with dramatic display-serif scale jumps, asymmetric column grids, hairline column rules, and zero card boxes around prose.

## 4. Component and workflow behavioral contracts

- [components/actions.md](components/actions.md): Button, Icon Button, Hold-to-Confirm destructive action, Segmented Control.
- [components/text-inputs.md](components/text-inputs.md): Text Field, Textarea, Search, Passkey and OTP verification, mobile keyboard and zoom rules.
- [components/selection-controls.md](components/selection-controls.md): Checkbox, Radio, Switch, Slider and Range with single-pointer step controls.
- [components/menus-and-pickers.md](components/menus-and-pickers.md): Fixed-option Select, Searchable Combobox, Dropdown Menu, Context Menu.
- [components/containers-and-cards.md](components/containers-and-cards.md): Card, Panel, Structural Divider, non-interactive versus actionable container rules.
- [components/dialogs-and-sheets.md](components/dialogs-and-sheets.md): Modal Dialog, Side Drawer, Mobile Bottom Sheet with velocity flick dismissal.
- [components/popovers-and-tooltips.md](components/popovers-and-tooltips.md): Origin-aware Popover, Tooltip with skipped subsequent delay and touch parity.
- [components/disclosure-and-tabs.md](components/disclosure-and-tabs.md): Tabs, Accordion, Progressive Disclosure group.
- [components/navigation-shells.md](components/navigation-shells.md): Desktop Sidebar and Menu Bar, Mobile Bottom Tab Bar, Breadcrumbs, Back behavior.
- [components/command-palette.md](components/command-palette.md): Zero-animation keyboard launcher, instant filtering, grouped commands, shortcut display.
- [components/feedback-and-status.md](components/feedback-and-status.md): Stacked Toast with hover and focus pause, Inline Alert, Badge versus Chip boundary, Skeleton, Empty State, and Error recovery cycle.
- [components/data-views.md](components/data-views.md): Data Table, Virtualized List, Sort, Filter, Multi-select, and 1D table versus 2D grid keyboard contracts.
- [components/agentic-and-ai-flows.md](components/agentic-and-ai-flows.md): Step status indicators, zero-shift streaming blocks, risk-tiered approval gates, provenance chips, diff blocks, and steer or interrupt controls.
- [components/data-visualization.md](components/data-visualization.md): OKLCH chart ramps, non-color dual encoding, throttled `tabular-nums` telemetry readouts, and accessible data-table fallbacks.
- [components/split-panes-and-workspaces.md](components/split-panes-and-workspaces.md): Resizable master-detail splitters, mobile stack adaptation, and drag reordering with single-pointer move alternatives.
- [components/offline-sync-and-recovery.md](components/offline-sync-and-recovery.md): Local-first sync state machine, optimistic Undo windows, and side-by-side conflict resolution flows.

## 5. Designer and agent DX playbooks

- [dx/design-md-blueprint.md](dx/design-md-blueprint.md): Operate with or without `DESIGN.md`, and emit a compact root `DESIGN.md` contract when asked to save project decisions.
- [dx/authoring-personalities.md](dx/authoring-personalities.md): Research a design movement, decompose it across the six axes, verify invariant compliance, and blend or persist a new Personality Pack from a user prompt.
- [dx/pre-delivery-audit.md](dx/pre-delivery-audit.md): Master code-free verification checklist across Web, Desktop, and Mobile before handoff.
