---
name: kira-workflow-patterns
description: Five code-free cross-platform behavioral contracts for complex product workflows covering data tables and virtualized lists, OKLCH accessible data visualization, agentic AI streaming and approval flows, resizable split-pane workspaces, and local-first offline sync and conflict recovery. Use when designing or reviewing data-heavy, AI-native, multi-pane, or offline-capable interfaces.
license: MIT
metadata:
  version: "1.0.0"
---

# Kira workflow patterns

Cross-platform, code-free behavioral contracts for complex application workflows beyond atomic UI controls. Load only the pattern files that match the screen or workflow in scope.

## Non-negotiable floor

- **Dual encoding and numeral stability:** Never rely on color alone for chart series or status; apply `tabular-nums` on every dynamic telemetry readout, price, timer, and numeric column; provide accessible data-table fallbacks for charts.
- **Keyboard and single-pointer parity:** Respect 1D table versus 2D grid keyboard navigation; provide single-pointer and keyboard alternatives for every split-pane resize or drag-reorder operation (`2.5.7`).
- **Zero-shift streaming and safe AI control:** Reserve stable layout geometry for streaming AI output, gate risky agent actions by risk tier, surface provenance chips, and provide clear steer or interrupt controls.
- **Calm recovery and Undo:** Surface explicit local-first sync state, offer optimistic Undo windows for reversible mutations, and present side-by-side conflict resolution without blaming the user.
- **Contrast and OS adaptations:** Maintain WCAG 2.2 AA + APCA contrast and full Reduced Motion, High Contrast, and `200%` zoom resilience across dense workspaces.

## Pattern contracts (load only what is in scope)

- [references/data-views.md](references/data-views.md): Data Table, Virtualized List, Sort, Filter, Multi-select, and 1D table versus 2D grid keyboard contracts.
- [references/data-visualization.md](references/data-visualization.md): OKLCH chart ramps, non-color dual encoding, throttled `tabular-nums` telemetry readouts, and accessible data-table fallbacks.
- [references/agentic-and-ai-flows.md](references/agentic-and-ai-flows.md): Step status indicators, zero-shift streaming blocks, risk-tiered approval gates, provenance chips, diff blocks, and steer or interrupt controls.
- [references/split-panes-and-workspaces.md](references/split-panes-and-workspaces.md): Resizable master-detail splitters, mobile stack adaptation, and drag reordering with single-pointer move alternatives.
- [references/offline-sync-and-recovery.md](references/offline-sync-and-recovery.md): Local-first sync state machine, optimistic Undo windows, and side-by-side conflict resolution flows.

## Sibling handoffs

- Pair with `kira-ui-components` for core buttons, menus, dialogs, toasts, and navigation shells inside these workflows.
- Pair with `kira-foundations` for OKLCH contrast gates, typography, and `tabular-nums` rules.
- Pair with `kira-accessibility` for WCAG 2.2/3.0 outcomes and single-pointer gesture alternatives.
- Run `kira-design-audit` before final handoff.
