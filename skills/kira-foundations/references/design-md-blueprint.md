---
title: Project DESIGN.md blueprint and standalone operation
category: dx
severity: Friction
---

# Project DESIGN.md blueprint and standalone operation

`kira-foundations` (and the `kira-stack` design suite) operates seamlessly in two modes: **zero-config standalone mode** when a project has no `DESIGN.md`, and **persisted contract mode** when a root `DESIGN.md` exists or the user asks to create one.

## Mode 1: Standalone operation without `DESIGN.md`

Never block work, complain, or auto-write an unrequested `DESIGN.md` file when a repository lacks one:

1. Check the user's prompt first. If the user named a personality (`brutalism`, `typewriter`, `neobrutalism`, `minimalism`, `tactile-spatial`, `editorial-print`, or an ad-hoc aesthetic), apply that personality plus all eight Universal Invariants immediately.
2. Inspect existing product tokens or screens if the project already exists. Preserve an established coherent visual identity on incremental tasks unless the user asked for a redesign, while enforcing all accessibility, ergonomics, and anti-slop invariants.
3. On a brand-new greenfield product or full redesign with no named personality, recommend one fitted personality in a single sentence with its domain rationale and confirm; on quick fixes, reviews, or utility tasks with no style cues, default directly to `minimalism` with `balanced` density.

## Mode 2: Authoring or reading a project `DESIGN.md`

When a root `DESIGN.md` exists, treat it as the project's binding personality and token contract. When the user asks to generate or save a project's design system, write `DESIGN.md` at the repository root (and add a one-line pointer in `AGENTS.md` or `CLAUDE.md` reading `Before designing or changing UI, read DESIGN.md.`) containing these six code-free sections:

1. **Metadata header:** Active Kira Personality Pack slug, active Context Dials (`polarity`, `density`, `platform` targets), neutral ramp temperature (`warm`, `cool`, or `achromatic`), and locked accent OKLCH coordinate.
2. **Product and audience context:** One short paragraph naming who uses the product, their primary daily workflows, and the environmental context (dense desk workstation, sunlit mobile commute, long-form reading).
3. **Resolved semantic token table:** Exact Tier 2 values for `color.*` in both light and dark polarities (pre-verified against `4.5:1` WCAG and APCA `|Lc|` gates), `type.*` font families and role scale, `space.*` density steps, `radius.*`, `stroke.width.*`, `depth.*`, and `motion.*` physics parameters.
4. **Component contracts and local overrides:** Any intentional project-specific deviations or learned taste rules, written strictly at the **component class level** with an explicit `Why` rationale and date stamp so future agents never repeat past corrections.
5. **Copy and terminology glossary:** Canonical domain nouns and action verbs used across menus, buttons, toasts, and empty states, plus capitalization policy (`sentence case`).
6. **Hard exclusions (`Never` list):** Project-specific anti-patterns alongside Kira's universal anti-slop bans.

## Rules for updating `DESIGN.md` from user corrections

- Record only decisions the user stated, edited, or confirmed. Never invent an unconfirmed `Why` rationale; mark any proposed rationale `inferred` and confirm before persisting.
- Generalize corrections to the narrowest component class that prevents the mistake on the next screen (for example, `Raised overlays: cards, popovers, and menus` rather than one single pricing card or an over-broad `never use borders anywhere`).
- Write deterministic verbs (`always`, `never`, exact token paths and numbers) rather than soft hedges (`try to`, `prefer`).

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Agent refuses to apply `kira-foundations` or forces file creation because no `DESIGN.md` exists | Operate directly in standalone mode using the prompt's style, existing project tokens, or `minimalism` fallback |
| Generated `DESIGN.md` pastes framework JSX, Tailwind config code, or raw unverified hex swatches | Keep `DESIGN.md` 100 percent code-free with semantic DTCG token tables and dual-contrast-verified OKLCH values |
| Project `DESIGN.md` exists at repo root, yet `AGENTS.md` never mentions it | Propose adding `Before designing or changing UI, read DESIGN.md.` to `AGENTS.md` |
| Vague rule written in `DESIGN.md` such as `Make cards feel clean and modern` | Rewrite with exact geometric, stroke, depth, and contrast numbers that a fresh agent can check mechanically |
