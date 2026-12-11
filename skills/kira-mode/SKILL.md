---
name: kira-mode
description: Front-door orchestrator and playbook router for the entire kira-stack suite (cross-platform UI design foundations, visual personas, W3C DTCG tokens, motion physics, WCAG 2.2/3.0 accessibility, core UI components, complex workflow patterns, pre-delivery audits, and Bahasa Indonesia plain-language copy). Use when starting any product design, UI review, token architecture, accessibility audit, DESIGN.md/COPY.md contract, or Indonesian copy task so the right atomic skills and verification gates run in order.
license: MIT
metadata:
  version: "1.0.0"
---

# Kira mode

Front-door router and execution discipline for `kira-stack`. Matches your task to a focused playbook, loads only the atomic `kira-*` skills needed for that job, and enforces unbreakable invariant and verification gates before handoff.

## Non-negotiables

1. **Invariant floor first.** Visual contrast (WCAG 2.2 AA + APCA `Lc`), hit targets, keyboard/focus integrity, OS preference adaptations, and anti-slop rules outrank every aesthetic preference.
2. **Load only what the playbook needs.** Practice strict progressive disclosure. Never dump all nine companion skills into context when a task only needs two or three.
3. **Copy playbook steps into the task list.** For any multi-step task, copy the matched playbook's steps from [references/playbooks.md](references/playbooks.md) into your active checklist and complete them in order.
4. **Verify before declaring done.** Run `kira-design-audit` on UI/design deliverables and the RASA self-check on Bahasa Indonesia deliverables. Never claim a visual, contrast, or device check passed if you did not measure or render it; label unrun checks `Not verified` and state why.
5. **Zero-config contracts.** Read root `DESIGN.md` and/or `COPY.md` if they exist, but never require or auto-create them unless the user asks.

## Execution loop

Follow these four steps whenever `kira-mode` is invoked:

1. **Detect context and language.**
   - Check the project root for `DESIGN.md` (visual contract) and `COPY.md` (Bahasa Indonesia voice contract).
   - Check the **Bahasa Indonesia auto-trigger**: if the user prompts in Bahasa Indonesia, targets Indonesian users/copy, or a root `COPY.md` exists, automatically pair `kira-bahasa-guide`.
2. **Match one playbook** from the router table below. For targeted Indonesian component or audit tasks (rather than a full screen/product), match `component-or-workflow` or `ui-and-a11y-audit` and let the Bahasa auto-trigger pair `kira-bahasa-guide`. If a task spans two playbooks, combine their atomic skills without duplicating steps.
3. **Load the matched playbook** from [references/playbooks.md](references/playbooks.md), copy its steps into your task list (for multi-step work), and load each required atomic skill on demand.
4. **Clear the exit gate** (`Barrier` zero-tolerance + `Friction` sweep, and/or RASA check) before handing off.

## Playbook router

| User goal | Playbook | Atomic skills loaded |
| --- | --- | --- |
| Design or build a new screen or product | `new-screen-or-product` | `kira-foundations`, `kira-persona`, `kira-tokens` (Context Dials), `kira-ui-components` (+ `kira-workflow-patterns` if data/AI/workspace/offline), `kira-motion`, `kira-accessibility`, `kira-design-audit` |
| Restyle an interface, blend styles, or author a personality pack | `restyle-or-persona` | `kira-persona`, `kira-foundations`, `kira-motion`, `kira-design-audit` |
| Specify, build, or review UI controls or complex workflows | `component-or-workflow` | `kira-ui-components` and/or `kira-workflow-patterns`, `kira-accessibility`, `kira-motion`, `kira-design-audit` |
| Design, audit, or sync DTCG `2025.10` tokens or Figma/FigCraft variables | `tokens-and-figma` | `kira-tokens`, `kira-foundations`, `kira-persona` (if multi-theme), `kira-design-audit` |
| Audit an existing UI, flow, token set, or `DESIGN.md` before shipping | `ui-and-a11y-audit` | `kira-design-audit`, `kira-accessibility`, `kira-foundations` (+ `kira-motion` / `kira-persona` if violations found) |
| Write, rewrite, localize, or RASA-audit Bahasa Indonesia copy or docs | `bahasa-copy-and-audit` | `kira-bahasa-guide` |
| Build or audit a full Indonesian digital product or screen (UI + Bahasa microcopy) | `id-product-ui-and-copy` | `kira-foundations`, `kira-persona`, `kira-tokens` (Context Dials), `kira-ui-components` (+ `kira-workflow-patterns` if needed), `kira-motion`, `kira-accessibility`, `kira-bahasa-guide`, `kira-design-audit` |
| Create or update a project `DESIGN.md` and/or `COPY.md` contract | `project-contracts` | `kira-foundations`, `kira-persona`, `kira-tokens` (for `DESIGN.md`); `kira-bahasa-guide` (for `COPY.md`) |

See [references/playbooks.md](references/playbooks.md) for the exact step-by-step checklists for all eight playbooks.

## Companion skill catalog

- `kira-foundations`: Hierarchy, base-4 spatial math, OKLCH dual contrast, typography, anti-slop rules, and `DESIGN.md` blueprint.
- `kira-persona`: Seven built-in visual personalities (`minimalism`, `brutalism`, `neobrutalism`, `typewriter`, `tactile-spatial`, `editorial-print`, `japanese-neo-swiss`) plus six-axis authoring and blending.
- `kira-tokens`: W3C DTCG `2025.10` three-tier token schema, Context Dials (`personality`, `polarity`, `density`, `platform`), and FigCraft/Figma variable mapping.
- `kira-motion`: Frequency gate (`0ms` for keyboard/`100+/day`), easing/spring physics, asymmetric exit timing, press scale, and Reduced Motion floor.
- `kira-accessibility`: WCAG 2.2 AA + WCAG 3.0 outcomes, four OS preference adaptations, and Web/Desktop/Mobile ergonomics.
- `kira-ui-components`: Eleven core UI and navigation behavioral contracts.
- `kira-workflow-patterns`: Five advanced workflow contracts (data tables, data viz, agentic AI flows, split panes, offline sync).
- `kira-design-audit`: Pre-delivery `Barrier` / `Friction` verification checklist and report format.
- `kira-bahasa-guide`: Plain-language (`bahasa polos` / ISO 24495-1), EYD V, KBBI VI/PASTI loanwords, register dials, inclusive/trauma-informed writing, `COPY.md`, and RASA audit.
