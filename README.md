# Kira stack

Curated, modular agent skills for cross-platform product design, visual personalities, W3C DTCG `2025.10` tokens, motion physics, WCAG 2.2/3.0 accessibility, behavioral UI and workflow contracts, pre-delivery audits, and inclusive Bahasa Indonesia writing — unified under the `kira-mode` front-door router.

Every skill in this repository follows the `skills/<skill-name>/SKILL.md` layout so you can install the whole suite or pick individual atomic skills with the `skills` CLI.

## Install

Install all skills from GitHub into `.agents/skills` and link them to your configured coding agents:

```bash
npx skills add Kiranaide/kira-stack
```

To install only the router or specific atomic skills into a project workspace:

```bash
npx skills add Kiranaide/kira-stack --skill kira-mode
npx skills add Kiranaide/kira-stack --skill kira-foundations
npx skills add Kiranaide/kira-stack --skill kira-persona
npx skills add Kiranaide/kira-stack --skill kira-bahasa-guide
```

## Included skills

| Skill | Version | Files | Purpose |
| --- | --- | --- | --- |
| [kira-mode](skills/kira-mode/SKILL.md) | `1.0.0` | `2` | **Front-door router** (`poteto-mode` style) that matches tasks to 8 structured playbooks, copies steps into the task list, loads only required atomic skills on demand, auto-detects Bahasa Indonesia context, and enforces pre-delivery gates |
| [kira-foundations](skills/kira-foundations/SKILL.md) | `1.0.0` | `6` | Universal visual & structural invariants: attention hierarchy, base-4 spatial math, concentric radii, OKLCH dual WCAG 2.2 AA + APCA `Lc` contrast gates, typography/`tabular-nums`, anti-slop rules, and optional root `DESIGN.md` blueprint |
| [kira-persona](skills/kira-persona/SKILL.md) | `1.0.0` | `10` | Seven pluggable visual and kinetic Personality Packs (`minimalism`, `brutalism`, `neobrutalism`, `typewriter`, `tactile-spatial`, `editorial-print`, `japanese-neo-swiss`) plus six-axis authoring and runtime blending |
| [kira-tokens](skills/kira-tokens/SKILL.md) | `1.0.0` | `4` | W3C DTCG `2025.10` three-tier token schema, orthogonal Resolver Context Dials (`personality`, `polarity`, `density`, `platform`), and FigCraft / Figma Variables mapping |
| [kira-motion](skills/kira-motion/SKILL.md) | `1.0.0` | `1` | Frequency-gated motion physics (`0ms` for keyboard/`100+/day`), custom ease-out curves, asymmetric exits, `0.97` press scale, zero default bounce, origin-aware overlays, and Reduced Motion fallback |
| [kira-accessibility](skills/kira-accessibility/SKILL.md) | `1.0.0` | `4` | WCAG 2.2 AA + WCAG 3.0 outcomes, deterministic OS preference adaptations (Reduced Motion, Reduced Transparency, High/Forced Contrast, `200%` text scaling), and Web/Desktop/Mobile Guest-in-OS ergonomics |
| [kira-ui-components](skills/kira-ui-components/SKILL.md) | `1.0.0` | `12` | Eleven cross-platform behavioral contracts for core UI controls and navigation chrome (actions, inputs, selection, menus, containers, dialogs/sheets, popovers/tooltips, disclosure/tabs, navigation shells, command palette, feedback/status) |
| [kira-workflow-patterns](skills/kira-workflow-patterns/SKILL.md) | `1.0.0` | `6` | Five cross-platform behavioral contracts for complex workflows (data tables, accessible OKLCH data visualization, agentic AI streaming/approvals, resizable split-pane workspaces, and local-first offline sync) |
| [kira-design-audit](skills/kira-design-audit/SKILL.md) | `1.0.0` | `1` | Pre-delivery cross-platform verification checklist with zero-tolerance Gate 1 `Barrier` blockers, Gate 2 `Friction` checks, and structured Markdown audit report format |
| [kira-bahasa-guide](skills/kira-bahasa-guide/SKILL.md) | `1.0.0` | `7` | Modular Bahasa Indonesia plain-language (`bahasa polos` / ISO 24495-1), EYD V and pragmatic KBBI VI / PASTI loanwords, register dials, AI-slop bans, inclusive and trauma-informed writing, UI microcopy, optional `COPY.md`, and RASA audit guide |

## Start with `kira-mode`

Invoke `kira-mode` as your single entry point whenever you want disciplined, multi-skill execution across `kira-stack`:

- **Matches one of 8 playbooks** (`new-screen-or-product`, `restyle-or-persona`, `component-or-workflow`, `tokens-and-figma`, `ui-and-a11y-audit`, `bahasa-copy-and-audit`, `id-product-ui-and-copy`, `project-contracts`).
- **Keeps context lean** by loading only the atomic skills listed in the matched playbook.
- **Auto-pairs `kira-bahasa-guide`** whenever you prompt in Indonesian, target Indonesian users/copy, or have a root `COPY.md`.
- **Works standalone** with or without root `DESIGN.md` or `COPY.md` files.

### Common prompts

- **Design a new screen with a personality:** `Use $kira-mode with the typewriter personality and compact density to design the research ledger screen.`
- **Blend or invent a style on the fly:** `Use $kira-mode blending brutalism with typewriter for this CLI telemetry dashboard.`
- **Add a permanent personality pack:** `Use $kira-persona to research Swiss railway signage and add a swiss-railway personality pack.`
- **Build an Indonesian product flow (UI + copy):** `Use $kira-mode dalam register Akrab-lugas untuk merancang alur penghapusan akun lengkap dengan empty state, inline error, dan Undo toast.`
- **Audit an interface before shipping:** `Use $kira-design-audit to run a pre-delivery Barrier/Friction audit against this desktop and mobile flow.`
- **Generate project contracts:** `Use $kira-mode to emit a root DESIGN.md using neobrutalism and a root COPY.md locking Formal-hangat ("Anda").`

## Built-in `kira-persona` packs

| Personality slug | Character | Primary mechanics |
| --- | --- | --- |
| [minimalism](skills/kira-persona/references/minimalism.md) | Quiet Swiss and Linear precision | Low-chroma OKLCH neutrals, concentric radii, `1` unit translucent shadow rings, zero-bounce `< 220ms` ease-out |
| [brutalism](skills/kira-persona/references/brutalism.md) | Raw structural honesty | `0` corner radius, exposed `1` unit collapsed cell grids, stark monochrome plus one signal hue, `0ms` instant polarity cuts |
| [neobrutalism](skills/kira-persona/references/neobrutalism.md) | Graphic offset utility | `2` to `3` unit solid ink borders, `4px 4px 0` zero-blur hard shadows that collapse by `2` units on press, vivid fills on warm cream |
| [typewriter](skills/kira-persona/references/typewriter.md) | Mechanical analog cadence | Archival paper tint, carbon-ribbon ink, `1` unit ledger rules, flush-left two-weight monospace or slab-serif rhythm, discrete `steps(4)` snaps |
| [tactile-spatial](skills/kira-persona/references/tactile-spatial.md) | Physical momentum craft | Composite spring tokens, flick-dismiss sheets, concentric squircles, translucent blur reserved strictly for floating navigation bars |
| [editorial-print](skills/kira-persona/references/editorial-print.md) | Broadsheet typographic authority | High-contrast display serif scale jumps, asymmetric multi-column grids, top-ruled open modules, Tufte high data-ink tables and charts |
| [japanese-neo-swiss](skills/kira-persona/references/japanese-neo-swiss.md) | Architectural grid tension and *Ma* | Sharp `0` radius hairline bands, `35%`–`50%` active void, asymmetric rails, one subject-sampled accent, neo-grotesk + JP Gothic scale contrast, one edge-bleed break |

## Migration from monolithic `kira-design-system`

The former 40-file `kira-design-system` skill has been cleanly split into `kira-mode` plus eight standalone-safe atomic skills:

| Former `kira-design-system` area | New atomic skill |
| --- | --- |
| Top-level workflow & router | `kira-mode` |
| `invariants/` (hierarchy, color, typography, anti-slop) + `dx/design-md-blueprint.md` | `kira-foundations` |
| `invariants/motion-physics-and-frequency.md` | `kira-motion` |
| `invariants/` (accessibility, OS adaptations, cross-platform ergonomics) | `kira-accessibility` |
| `tokens/` (DTCG schema, Resolver dials, Figma/FigCraft mapping) | `kira-tokens` |
| `personalities/` + `dx/authoring-personalities.md` | `kira-persona` |
| `components/` (11 core UI & navigation contracts) | `kira-ui-components` |
| `components/` (data views, data viz, agentic AI, split panes, offline sync) | `kira-workflow-patterns` |
| `dx/pre-delivery-audit.md` | `kira-design-audit` |

## Verify skill file counts

Regenerate and verify skill file counts from the repository root in PowerShell:

```powershell
Get-ChildItem -Path skills -Directory | Sort-Object Name | ForEach-Object { "$($_.Name): $((Get-ChildItem -Path $_.FullName -Recurse -File).Count)" }
```

## License

Released under the [MIT License](LICENSE).
