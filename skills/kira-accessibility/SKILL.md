---
name: kira-accessibility
description: Code-free accessibility, OS preference adaptation, and cross-platform ergonomics specification. Unifies WCAG 2.2 Level AA normative rules with WCAG 3.0 outcomes, Barrier vs Friction severity tags, deterministic Reduced Motion, Reduced Transparency, High/Forced Contrast, and 200% text scaling adaptations, plus Guest-in-OS hit targets and safe areas across Web, Desktop, and Mobile. Use when designing, reviewing, or fixing accessibility, focus, keyboard, touch targets, or OS adaptations.
license: MIT
metadata:
  version: "1.0.0"
---

# Kira accessibility

Normative accessibility outcomes, deterministic OS preference adaptations, and Guest-in-OS ergonomics across Web, Desktop, and Mobile. No visual personality or brand override may break these rules.

## Non-negotiable floor

- **Hit targets and spacing:** Touch targets meet `44 x 44 pt` (iOS) and `48 x 48 dp` (Android) with `8` unit gaps; fine-pointer targets meet `28` to `32` units (`24 x 24` absolute minimum); mobile text inputs hold a `16` unit font-size floor.
- **Keyboard and focus integrity:** Every interactive control is keyboard reachable in reading order; `:focus-visible` passes `3.0:1` contrast and is never obscured by sticky chrome (`2.4.11`); never nest interactive controls.
- **Single-pointer alternatives:** Every drag, swipe, or pinch gesture has an equivalent single-pointer and keyboard control (`2.5.7`).
- **Screen-reader integrity:** Persistent visible labels, action-oriented accessible names, pre-mounted live regions, and zero `aria-hidden` on ancestors of focusable elements or active modals.
- **Four OS preference modes:** Deterministic behavior for Reduced Motion, Reduced Transparency, High/Forced Contrast (`>= 7:1` / `|Lc| >= 90`), and `200%` text scaling down to `320` units wide with zero horizontal scroll.

## Reference guides (load on demand)

- [references/accessibility-outcomes.md](references/accessibility-outcomes.md): WCAG 2.2 Level AA normative rules unified with WCAG 3.0 outcome categories and `Barrier` versus `Friction` severity tags.
- [references/os-preference-adaptations.md](references/os-preference-adaptations.md): Deterministic adaptations for Reduced Motion, Reduced Transparency, High and Forced Contrast, and 200 percent text scaling.
- [references/cross-platform-ergonomics.md](references/cross-platform-ergonomics.md): Guest-in-OS boundary across Web, Desktop, and Mobile, pointer versus touch hit targets, hover gating, safe areas, and scroll containment.

## Sibling handoffs

- Pair with `kira-foundations` for OKLCH dual WCAG 2.2 AA and APCA `Lc` contrast gates and typography floors.
- Pair with `kira-ui-components` and `kira-workflow-patterns` for per-control keyboard and modality state machines.
- Run `kira-design-audit` to emit a structured `Barrier` / `Friction` pre-delivery verification report.
