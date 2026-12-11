# Kira bahasa guide

Version `1.0.0` is a modular, progressive-disclosure Bahasa Indonesia writing, editing, and copy-audit skill for UI copy, microcopy, documentation, user guides, reports, and public-service communication.

## Architecture and progressive disclosure

Following the Agent Skills specification, `kira-bahasa-guide` keeps its lean core workflow, register dials, ISO 24495-1 plain-language invariants, and RASA framework inside [SKILL.md](SKILL.md), and loads deeper domain modules from `references/` only when a task calls for them:

1. **Core workflow and Register Dials ([SKILL.md](SKILL.md)).** Four-step execution workflow, optional root `COPY.md` resolution, three explicit Register & Tone Dials (`Akrab-lugas`, `Formal-hangat`, `Kritis / sensitif`), ISO 24495-1 plain-language principles, inclusive and trauma-informed design, dyscalculia-friendly numeracy, RASA evaluation (`Ritmis`, `Akurat`, `Sarat makna`, `Alami`), quick `Pelanggaran -> Perbaikan` examples, and a final self-check.
2. **EYD V and pragmatic KBBI VI / PASTI loanwords ([references/eyd-v-and-loanwords.md](references/eyd-v-and-loanwords.md)).** High-frequency EYD V traps (`di` vs `di-`, the 14 joined `pun` conjunctions vs separated `pun`, common *baku* word corrections, Rupiah, percentage, date, and time formatting) plus a three-tier pragmatic hybrid loanword policy.
3. **AI-slop blacklist, jargon dictionary, and RASA copy audit ([references/anti-slop-and-audit.md](references/anti-slop-and-audit.md)).** Indonesian AI-slop fillers, English calques and pleonasms, bureaucratic jargon replacements, an expanded `Pelanggaran -> Perbaikan` table, and a structured `Hambatan` / `Gesekan` audit format tagged by RASA and compliance dimensions.
4. **Modern UI microcopy, accessibility, and Indonesian context ([references/ui-microcopy-patterns.md](references/ui-microcopy-patterns.md)).** Verb-first CTAs, ON-state toggles, Undo-over-confirmation flows, calm inline recovery errors, loading/offline/AI uncertainty states, Indonesian screen-reader `alt` and `aria-label` rules, whole-string localization, and non-Jakarta-centric regional awareness.
5. **Standalone operation and optional `COPY.md` blueprint ([references/copy-md-blueprint.md](references/copy-md-blueprint.md)).** Zero-config standalone mode when no contract exists, plus a six-section `COPY.md` schema for locking product register, terminology glossaries, loanword choices, and brand exclusions.

## Pairing with `kira-mode` and `kira-*` design skills

`kira-bahasa-guide` works standalone for any Bahasa Indonesia writing, editing, or copy-audit task. When designing Indonesian digital products, invoke `kira-mode` (which auto-pairs `kira-bahasa-guide` alongside `kira-foundations`, `kira-persona`, `kira-ui-components`, and `kira-design-audit`) so interface ergonomics, visual hierarchy (`DESIGN.md`), and Bahasa Indonesia voice and microcopy (`COPY.md`) stay aligned.

## Directory map

- [SKILL.md](SKILL.md): Core Bahasa Indonesia workflow, register dials, invariants, RASA lens, and conditional reference router.
- [references/eyd-v-and-loanwords.md](references/eyd-v-and-loanwords.md): EYD V high-frequency traps and pragmatic KBBI VI / PASTI loanword policy.
- [references/anti-slop-and-audit.md](references/anti-slop-and-audit.md): Indonesian AI-slop and calque blacklist, jargon replacements, `Pelanggaran -> Perbaikan` table, and `Hambatan` / `Gesekan` RASA audit format.
- [references/ui-microcopy-patterns.md](references/ui-microcopy-patterns.md): Modern digital UI microcopy, loading/offline/AI states, screen-reader copy, whole-string localization, and regional Indonesian context.
- [references/copy-md-blueprint.md](references/copy-md-blueprint.md): Standalone operation and optional root `COPY.md` project contract blueprint.
- [README.md](README.md): English overview and attribution.
- [CHANGELOG.md](CHANGELOG.md): Release history.

## Attribution

Adapted and expanded for `kira-stack` from the upstream [`bahasa-indonesia-plain.md`](https://gist.github.com/orepras/3e1ca8974fc51d11825f142fa6a66635) gist by `orepras`, incorporating EYD Edisi V and KBBI VI / PASTI Badan Bahasa conventions and ISO 24495-1 plain-language principles.
