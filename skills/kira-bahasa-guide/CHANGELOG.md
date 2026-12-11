# Changelog

All notable changes to `kira-bahasa-guide` appear in this file.

## 2.0.0 - 2026-12-11

### Changed

- Refactored [SKILL.md](SKILL.md) into a lean progressive-disclosure router aligned with the Agent Skills specification, offloading specialized lookup tables and playbooks into four on-demand files in `references/`.
- Upgraded plain-language guidance to explicitly integrate ISO 24495-1 reader outcomes (`Relevan`, `Mudah ditemukan`, `Mudah dipahami`, `Dapat digunakan`) alongside the RASA evaluation lens.

### Added

- **Register & Tone Dials:** Explicit `Akrab-lugas` (`kamu`), `Formal-hangat` (`Anda`), and `Kritis / sensitif` presets with context-inferred fallback rules.
- **[references/eyd-v-and-loanwords.md](references/eyd-v-and-loanwords.md):** EYD V high-frequency trap cheat sheet (`di` vs `di-`, all 14 joined `pun` conjunctions vs separated `pun`, common KBBI VI *baku* traps, Rupiah, percentage, date, and time formatting) and a three-tier pragmatic hybrid KBBI VI / PASTI loanword policy.
- **[references/anti-slop-and-audit.md](references/anti-slop-and-audit.md):** Indonesian AI-slop and English calque/pleonasm blacklist, bureaucratic jargon replacement table, expanded `Pelanggaran -> Perbaikan` audit table, and an operationalized RASA copy audit format using `Hambatan` (Barrier) and `Gesekan` (Friction) severities.
- **[references/ui-microcopy-patterns.md](references/ui-microcopy-patterns.md):** Modern UI microcopy rules (ON-state toggles, Undo-over-confirmation flows, specific loading/offline/AI uncertainty states, Indonesian `alt` and `aria-label` screen-reader guidance, whole-string localization, and non-Jakarta-centric Indonesian context).
- **[references/copy-md-blueprint.md](references/copy-md-blueprint.md):** Standalone operation rules and an optional root `COPY.md` voice and terminology contract blueprint mirroring `kira-design-system`'s `DESIGN.md`.

## 1.0.0 - 2026-12-11

### Added

- Initial `kira-stack` release adapted from the upstream [`orepras/bahasa-indonesia-plain.md`](https://gist.github.com/orepras/3e1ca8974fc51d11825f142fa6a66635) gist.
- Self-contained Bahasa Indonesia [SKILL.md](SKILL.md) covering content design, plain language (`bahasa polos`), inclusive language, trauma-informed communication, dyscalculia-friendly numeracy, EYD conventions, text formatting, natural Indonesian sentence structure, UI microcopy, regional Indonesian context, the RASA evaluation framework (`Ritmis`, `Akurat`, `Sarat makna`, `Alami`), and a final self-check.
- Bilingual Agent Skills frontmatter and four-step execution workflow aligned with `kira-stack` conventions.
- Skill [README.md](README.md) with overview, optional `kira-design-system` pairing guidance, and source attribution.
