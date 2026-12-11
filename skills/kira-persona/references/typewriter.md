---
title: Typewriter and Analog personality pack
category: personalities
personality: typewriter
default_density: balanced
---

# Typewriter: mechanical analog cadence

Inspired by Olivetti Valentine and Braun industrial instruments, archival index cards, carbon-ribbon correspondence, and Swiss technical ledgers. Typewriter replaces sterile SaaS cards and floaty animations with warm tactile paper contrast, ruled ledger hairlines, disciplined two-weight monospace or slab-serif rhythm, and crisp discrete mechanical snaps. Best suited for writing environments, research notebooks, personal knowledge vaults, journaling, changelogs, and focused analytical ledgers.

## Six-axis specification

| Axis | Specification |
| --- | --- |
| **1. Geometry & stroke** | Crisp sheet corners (`radius.none = 0`, `radius.xs = 2` units maximum; zero pill buttons). Separation relies on `1` unit ruled horizontal and vertical ledger hairlines (`stroke.width.hairline = 1`, `stroke.width.control = 1`), double-rule section headers (`3` unit gap between twin `1` unit rules), and `1` unit inset focus brackets or outlines. |
| **2. Depth & material** | Flat tactile sheet model (`depth.flat = none`); floating menus, dialogs, and index popovers use a razor-crisp `1` unit ink border plus a tight low-blur contact shadow (`0 2 4 oklch(0.15 0.02 75 / 0.14)`) that mimics one sheet of card stock resting on another. Never use floaty `30` unit ambient clouds or backdrop glass blur. |
| **3. Perceptual OKLCH palette** | Warm archival paper neutral ramp (`H = 78`, `C = 0.016` light; warm carbon-slate `H = 75`, `C = 0.010` dark) paired with carbon-ribbon ink and a single stamp-ink accent such as Olivetti signal red `oklch(0.52 0.19 27)` (light) / `oklch(0.66 0.16 27)` (dark) or fountain-pen Prussian blue `oklch(0.46 0.13 252)`. Light polarity: `canvas.default = oklch(0.968 0.016 78)` (archival bond paper), `panel.raised = oklch(0.985 0.010 78)` (index card), `text.primary = oklch(0.18 0.012 75)` (carbon ink, `13.8:1`, `Lc +94`), `text.secondary = oklch(0.45 0.016 75)` (`6.4:1`, `Lc +75`), `stroke.control = oklch(0.55 0.018 75)` (`4.3:1`, `Lc +60`). Dark polarity: `canvas.default = oklch(0.155 0.008 75)` (warm platen charcoal), `panel.raised = oklch(0.195 0.010 75)`, `text.primary = oklch(0.92 0.014 80)` (`12.8:1`, `Lc -91`), `text.secondary = oklch(0.72 0.014 80)` (`6.4:1`, `Lc -64`), `stroke.control = oklch(0.57 0.014 78)` (`3.5:1`, `Lc -49`). |
| **4. Typography** | Mechanical monospace or humanist typewriter slab-serif for headings, metadata, inputs, and controls, optionally paired with a high-legibility editorial serif or clean sans for long continuous reading passages. Strict **two-weight discipline (`400` Regular and `700` Bold)**; strict **flush-left, ragged-right alignment** (centered body blocks prohibited); line-height `1.6` to `1.68` on monospace or serif body copy; `60` to `70` character measure. Compact `12` unit stamped uppercase field tags with `+0.05em` tracking are authorized for authentic index-card metadata headers while source strings stay natural case. |
| **5. Motion physics** | Mechanical carriage and switch precision with zero floaty cubic curves or rubbery springs. Short micro-transitions (`80ms` to `140ms`) use **discrete `steps(3)` or `steps(4)`** mechanical snaps or instant `1` unit rule shifts. Active button press shifts downward by `1` unit (`translateY(1)`) or snaps an inset `1` unit ink frame in `60ms`. Cursor and active focus indicators use crisp unblurred geometry. |
| **6. Default density** | `balanced` to `spacious` around reading columns (`66` character measure with generous margin gutters for annotations and metadata stamps), stepping to crisp ruled tabular rows in ledger views. |

## Four OS preference adaptations

- **Reduced Motion:** Replace `steps(3..4)` carriage reveals with instant `0ms` state changes or a single `120ms` opacity swap.
- **Reduced Transparency:** Natively `100%` opaque paper and slate layers across the entire system.
- **High & Forced Contrast:** Deepen `text.primary` to pure ink `oklch(0.10 0 0)` on `oklch(0.99 0 0)` light paper and `oklch(0.97 0 0)` on `oklch(0.10 0 0)` dark slate while preserving `1` and `2` unit ruled borders.
- **200% Text Scaling:** Reflow margin annotation columns inline above or below the primary reading column down to `320` units wide without clipping monospace strings.

## Component personality hooks

- **Actions:** Crisp `0` to `2` unit cornered rectangular keys or stamped text actions; primary button uses solid carbon-ink or stamp-red fill; secondary actions use `1` unit ruled borders; hover activates a `1` unit inner underline or border weight shift rather than a blurred glow.
- **Containers and cards:** Index-card panels separated by `1` unit ruled hairlines, subtle paper-step lightness (`0.968` to `0.985`), or notched top index tabs, never bubbly rounded SaaS cards.
- **Text inputs:** Underlined ruled ledger entry (`1` unit bottom rule expanding to `2` units stamp-accent or ink with full visible `1` unit perimeter box or `3:1` background well so control boundaries always meet WCAG `3:1` non-text contrast) with `16` unit minimum mobile size.
- **Dialogs and sheets:** Crisp index-sheet overlay framed by a `1` unit outer border and `1` unit inset rule `3` units inside, snapping open in `120ms` (`steps(4)` or crisp ease-out).
- **Feedback and status:** Stamped margin slips or top/bottom ledger strips with crisp `1` unit borders, tabular timestamp prefix, and clear action verbs.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Warm `#F4F1EA` cream paired with Anthropic's `#D97757` terracotta clay cliché by default | Use genuine carbon-ribbon ink plus Olivetti signal red, Prussian ink blue, or forest stamp green chosen specifically for the product brief |
| Text input styled as a faint `1px` bottom underline alone that fails `3:1` boundary contrast | Use a `3.0:1` high-contrast ink rule (`oklch(0.55 0.018 75)` or darker) paired with a distinct recessed paper well or full `1` unit box |
| Floaty `400ms` spring bounce or blurred glassmorphism layered over archival paper | Replace with `1` unit opaque index-card borders, contact shadows, and `80ms` to `140ms` crisp or `steps(4)` transitions |
| Entire `800`-word article set in cramped `1.25` line-height bold monospace centered on screen | Set prose flush-left ragged-right at weight `400`, `1.6` to `1.68` line-height, capped at `66` characters |
| Faded sepia ink (`2.8:1` contrast) used to simulate old paper aging | Keep paper warmth in the canvas (`L = 0.968`) and keep ribbon ink crisp (`L = 0.18` primary, `L = 0.45` secondary) so `4.5:1` and `|Lc| >= 75` pass |
