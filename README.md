# Kira stack

Curated agent skills for cross-platform product design, perceptual design tokens, accessibility verification, and design-engineering workflows.

Every skill in this repository follows the `skills/<skill-name>/SKILL.md` layout so you can install it across coding agents with the `skills` CLI or link it locally with directory junctions.

## Install

Install `kira-design-system` from GitHub into `.agents/skills` and link it to your configured coding agents:

```bash
	npx skills add Kiranaide/kira-stack
```

To install only `kira-design-system` into a specific project workspace:

```bash
	npx skills add Kiranaide/kira-stack --skill kira-design-system
```

## Included skills

| Skill | Version | Files | Purpose |
| --- | --- | --- | --- |
| [kira-design-system](skills/kira-design-system/SKILL.md) | `2.0.0` | `40` | Universal, code-free Web, Desktop, and Mobile design system with six pluggable visual personalities, W3C DTCG `2025.10` OKLCH and motion-physics tokens, dual WCAG 2.2 AA and APCA `Lc` contrast gates, 16 component and workflow behavioral contracts, and Designer DX playbooks |

## Use `kira-design-system`

`kira-design-system` operates with or without a root `DESIGN.md` file in your project. It enforces eight unbreakable [Universal Invariants](skills/kira-design-system/SKILL.md#1-universal-invariants) first, then applies a visual and kinetic [Personality Pack](skills/kira-design-system/SKILL.md#3-personality-packs) across six orthogonal axes.

### Built-in personalities

| Personality slug | Character | Primary mechanics |
| --- | --- | --- |
| [minimalism](skills/kira-design-system/personalities/minimalism.md) | Quiet Swiss and Linear precision | Low-chroma OKLCH neutrals, concentric radii, `1` unit translucent shadow rings, zero-bounce `< 220ms` ease-out |
| [brutalism](skills/kira-design-system/personalities/brutalism.md) | Raw structural honesty | `0` corner radius, exposed `1` unit collapsed cell grids, stark monochrome plus one signal hue, `0ms` instant polarity cuts |
| [neobrutalism](skills/kira-design-system/personalities/neobrutalism.md) | Graphic offset utility | `2` to `3` unit solid ink borders, `4px 4px 0` zero-blur hard shadows that collapse by `2` units on press, vivid fills on warm cream |
| [typewriter](skills/kira-design-system/personalities/typewriter.md) | Mechanical analog cadence | Archival paper tint, carbon-ribbon ink, `1` unit ledger rules, flush-left two-weight monospace or slab-serif rhythm, discrete `steps(4)` snaps |
| [tactile-spatial](skills/kira-design-system/personalities/tactile-spatial.md) | Physical momentum craft | Composite spring tokens, flick-dismiss sheets, concentric squircles, translucent blur reserved strictly for floating navigation bars |
| [editorial-print](skills/kira-design-system/personalities/editorial-print.md) | Broadsheet typographic authority | High-contrast display serif scale jumps, asymmetric multi-column grids, top-ruled open modules, Tufte high data-ink tables and charts |

### Common prompts

- **Build or redesign with an explicit personality:** `Use $kira-design-system with the typewriter personality and compact density to design the research ledger screen.`
- **Blend or invent a style on the fly:** `Use $kira-design-system blending brutalism with typewriter for this CLI telemetry dashboard.`
- **Add a permanent personality pack to the skill:** `Use $kira-design-system to research Swiss railway signage and add a swiss-railway personality pack.`
- **Generate a project contract:** `Use $kira-design-system to emit a root DESIGN.md for this repository using neobrutalism.`
- **Audit an interface before shipping:** `Run the $kira-design-system pre-delivery audit against this desktop and mobile flow.`

## Repository structure

- [LICENSE](LICENSE): MIT license.
- [skills/kira-design-system/SKILL.md](skills/kira-design-system/SKILL.md): Router and four-step execution workflow.
- [skills/kira-design-system/invariants/](skills/kira-design-system/invariants): `8` universal human-factors, OKLCH dual-contrast, typography, motion, Guest-in-OS, WCAG 2.2 and WCAG 3 outcome, OS adaptation, and anti-slop laws.
- [skills/kira-design-system/tokens/](skills/kira-design-system/tokens): `3` W3C DTCG `2025.10` three-tier token, Resolver modifier, and FigCraft and Figma variable-mapping specs.
- [skills/kira-design-system/personalities/](skills/kira-design-system/personalities): `6` starter Personality Packs plus `_template.md`.
- [skills/kira-design-system/components/](skills/kira-design-system/components): `16` cross-platform behavioral contracts covering core controls, agentic AI workflows, data visualization, split-pane workspaces, and offline sync recovery.
- [skills/kira-design-system/dx/](skills/kira-design-system/dx): `3` Designer and Agent DX playbooks for `DESIGN.md`, personality authoring, and pre-delivery audits.

Regenerate and verify the skill file count from the repository root in PowerShell:

```powershell
	(Get-ChildItem -Path skills/kira-design-system -Recurse -File).Count
```

## License

Released under the [MIT License](LICENSE).
