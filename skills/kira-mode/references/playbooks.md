---
title: Kira mode playbooks
category: router
---

# Kira mode playbooks

Copy the matched playbook's steps into your active task list for multi-step work. Load only the atomic skills and reference files required by the current step.

---

## 1. `new-screen-or-product`

Use when designing or building a brand-new screen, flow, or product.

1. **Check contracts and language:** Read root `DESIGN.md` and `COPY.md` if present. If targeting Indonesian users or prompting in Indonesian, add `kira-bahasa-guide` to this run.
2. **Lock invariants (`kira-foundations`, `kira-accessibility`):** Set base-4 spatial math, OKLCH dual-contrast floors, typography scale, hit targets, and OS preference adaptations.
3. **Resolve persona and Context Dials (`kira-persona`, `kira-tokens`):** Load the named personality or `DESIGN.md` pack (or propose one domain-fitted pack in one line for greenfield work); set `polarity`, `density`, and `platform`.
4. **Apply behavioral contracts (`kira-ui-components`, `kira-workflow-patterns`, `kira-motion`):** Load only the component and workflow references in scope, specifying full state cycles (`Idle`, `Hover`, `Focus-Visible`, `Pressed`, `Disabled`, `Loading`, `Empty`, `Error`) and frequency-gated motion.
5. **Run pre-delivery audit (`kira-design-audit`):** Fix every `Barrier` and `Friction` violation (plus RASA self-check if Indonesian copy is present) before handoff.

---

## 2. `restyle-or-persona`

Use when applying a visual personality, blending styles, or adding a new Personality Pack.

1. **Resolve mode (`kira-persona`):** Determine whether the user wants a built-in pack, an ephemeral runtime blend, or a permanent new pack in `kira-persona/references/`.
2. **Decompose all six axes:** Lock geometry/stroke, depth/material, OKLCH palette (light + dark), typographic rhythm, motion physics (`kira-motion`), and default density. On blends, assign one clean parent owner per axis — never average incompatible physics.
3. **Verify invariant floor (`kira-foundations`, `kira-accessibility`):** Confirm dual WCAG 2.2 AA + APCA `Lc` contrast, four OS preference adaptations, and hit-target floors remain unbroken.
4. **Apply and audit (`kira-design-audit`):** Check personality purity across all six axes and offer in one sentence to save an ephemeral blend if reusable.

---

## 3. `component-or-workflow`

Use when specifying, building, or reviewing specific UI controls or complex workflows.

1. **Scope the contracts:** Load only matching files from `kira-ui-components` (core controls/chrome) and/or `kira-workflow-patterns` (data tables, charts, agentic AI, split panes, offline sync).
2. **Lock modality and keyboard rules (`kira-accessibility`):** Verify focus order, `:focus-visible`, non-nested interactives, touch/pointer targets, and single-pointer alternatives (`2.5.7`).
3. **Lock motion and feedback (`kira-motion`):** Enforce `0ms` on keyboard/`100+/day` actions, origin-aware overlays, tooltip warm-handoff, and calm inline error/Undo recovery.
4. **Verify states (`kira-design-audit`):** Confirm all applicable interactive and data states are covered with zero `Barrier` violations.

---

## 4. `tokens-and-figma`

Use when designing, migrating, auditing, or syncing design tokens and Figma/FigCraft variables.

1. **Structure three tiers (`kira-tokens`):** Separate Base Values (Tier 1), Semantic Roles (Tier 2), and Component Slots (Tier 3) in W3C DTCG `2025.10` format.
2. **Verify perceptual color and typography math (`kira-foundations`):** Validate OKLCH ramps against dual WCAG 2.2 AA + APCA `Lc` floors in light, dark, and high-contrast modes; enforce role isolation.
3. **Apply Resolver modifier order (`kira-tokens`):** Sequence `personality` -> `polarity` -> `density` -> `platform`, and map collections/modes for FigCraft or Figma Variables.
4. **Audit token hygiene (`kira-design-audit`):** Flag raw hex overrides, mixed-gray temperatures, or `color.primary` / `color.text.primary` collisions.

---

## 5. `ui-and-a11y-audit`

Use when reviewing an existing interface, flow, prototype, or `DESIGN.md` before shipping.

1. **Run Gate 1 `Barrier` sweep (`kira-design-audit`, `kira-accessibility`):** Check dual contrast, modality hit targets, keyboard/focus/drag alternatives, screen-reader integrity, and all four OS preference modes.
2. **Run Gate 2 `Friction` sweep (`kira-design-audit`, `kira-foundations`, `kira-motion`, `kira-persona`):** Check six-axis personality purity, spatial/optical math, typography/`tabular-nums`, motion discipline, state completeness, anti-slop, and Guest-in-OS respect.
3. **Report honestly:** Output a single Markdown table sorted with `Barrier` items before `Friction` items. Label any unmeasured or unrendered check `Not verified` and state why.

---

## 6. `bahasa-copy-and-audit`

Use when drafting, rewriting, localizing, or auditing Bahasa Indonesia UI copy, docs, guides, or reports.

1. **Resolve register and `COPY.md` (`kira-bahasa-guide`):** Read root `COPY.md` if present; otherwise select `Akrab-lugas`, `Formal-hangat`, or `Kritis / sensitif`.
2. **Load only needed references:** Pull `eyd-v-and-loanwords.md`, `anti-slop-and-audit.md`, `ui-microcopy-patterns.md`, or `copy-md-blueprint.md` only as needed.
3. **Draft or audit with ISO 24495-1 + plain language:** Remove AI-slop, calques, stigma, and dyscalculia traps; apply EYD V and pragmatic KBBI VI / PASTI loanwords.
4. **Run RASA pass:** Verify `Ritmis`, `Akurat`, `Sarat makna`, `Alami` (and emit `Hambatan` / `Gesekan` findings if an audit was requested).

---

## 7. `id-product-ui-and-copy`

Use when designing, building, or auditing an Indonesian digital product that combines UI design and Bahasa Indonesia microcopy.

1. **Check contracts (`kira-tokens`, `kira-bahasa-guide`):** Read root `DESIGN.md` and `COPY.md` if present; lock Context Dials (`polarity`, `density`, `platform`) and Bahasa register (`Akrab-lugas`, `Formal-hangat`, or `Kritis / sensitif`).
2. **Lock visual, accessibility, and persona foundations (`kira-foundations`, `kira-persona`, `kira-accessibility`):** Enforce dual contrast, spatial math, six-axis personality, hit targets, and OS adaptations.
3. **Specify UI components, motion, and Indonesian microcopy together (`kira-ui-components`, `kira-workflow-patterns`, `kira-motion`, `kira-bahasa-guide`):** Pair behavioral state machines and frequency-gated motion with plain-language verb-first buttons, calm inline errors, Undo toasts, empty states, and Indonesian screen-reader labels.
4. **Run dual exit gate (`kira-design-audit` + `kira-bahasa-guide` RASA):** Clear all `Barrier`/`Hambatan` and `Friction`/`Gesekan` issues before handoff.

---

## 8. `project-contracts`

Use when creating or updating a project's root `DESIGN.md` and/or `COPY.md`.

1. **For `DESIGN.md` (`kira-foundations`, `kira-persona`, `kira-tokens`):** Follow `kira-foundations/references/design-md-blueprint.md` to emit a code-free contract with metadata header, audience context, dual-contrast-verified Tier 2 token table, component overrides with `Why` rationales, glossary, and `Never` list.
2. **For `COPY.md` (`kira-bahasa-guide`):** Follow `kira-bahasa-guide/references/copy-md-blueprint.md` to lock sapaan (`kamu`/`Anda`), register, loanword policy, and product glossary.
3. **Link in agent instructions:** Suggest adding a one-line pointer in `AGENTS.md` or `CLAUDE.md` (`Before designing or changing UI, read DESIGN.md.` / `COPY.md`).
