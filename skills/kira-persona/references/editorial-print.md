---
title: Editorial Print personality pack
category: personalities
personality: editorial-print
default_density: spacious
---

# Editorial Print: typographic broadsheet authority

Rooted in European broadsheets, literary journals, Penguin book typography, and art-directed publications such as Bloomberg Businessweek and Works In Progress. Editorial Print rejects the SaaS card kit altogether: hierarchy comes from dramatic serif-to-sans scale jumps, asymmetrical multi-column grids, crisp column hairlines, and generous breathing room around long-form prose. Best suited for publications, research reports, essays, executive briefings, portfolios, and content-first knowledge products.

## Six-axis specification

| Axis | Specification |
| --- | --- |
| **1. Geometry & stroke** | Sharp print geometry (`radius.none = 0` on layout frames, media crops, and rules; `radius.xs = 2` units maximum on compact inline buttons and inputs). Zero boxed cards around text. Structure is defined by directional `1` unit horizontal section rules and `1` unit vertical column hairlines (`stroke.width.hairline = 1`, `stroke.width.heavy = 2` for masthead top rules). |
| **2. Depth & material** | Completely flat on the page canvas (`depth.flat = none`, `depth.raised = none`). Only transient overlays (menus, footnotes popovers, citation drawers) carry a crisp `1` unit border plus minimal `0 4 16 oklch(0 0 0 / 0.08)` elevation so they detach clearly above the reading sheet. |
| **3. Perceptual OKLCH palette** | High-legibility warm newsprint or alabaster paper neutral ramp (`H = 82`, `C = 0.008`) with rich press-black ink and one restrained editorial accent such as oxblood `oklch(0.45 0.16 22)` light / `oklch(0.68 0.14 22)` dark or deep forest `oklch(0.44 0.11 155)`. Light polarity: `canvas.default = oklch(0.982 0.008 82)`, `canvas.subtle = oklch(0.948 0.010 82)`, `text.primary = oklch(0.15 0.006 80)` (`16.1:1`, `Lc +99`), `text.secondary = oklch(0.44 0.010 80)` (`7.1:1`, `Lc +79`), `stroke.subtle = oklch(0.80 0.010 80)`, `stroke.control = oklch(0.52 0.010 80)` (`4.9:1`, `Lc +65`). Dark polarity: `canvas.default = oklch(0.14 0.005 80)`, `canvas.subtle = oklch(0.18 0.006 80)`, `text.primary = oklch(0.93 0.008 82)` (`13.9:1`, `Lc -94`), `text.secondary = oklch(0.73 0.008 82)` (`6.9:1`, `Lc -67`), `stroke.subtle = oklch(0.28 0.006 80)`, `stroke.control = oklch(0.56 0.008 80)` (`3.6:1`, `Lc -50`). |
| **4. Typography** | **Type is the primary visual architecture.** High-contrast editorial display serif for headlines and pull quotes (`36` to `84` units, line-height `1.05` to `1.15`, `-0.02em` tracking, balanced wrapping) paired with either a book-grade text serif (`17` to `19` units, line-height `1.62`, `62` to `72` character measure) or a clean neo-grotesk UI sans (`14` to `16` units) for navigation, captions, tables, and controls. Underlines derive thickness and offset from font metrics (`from-font`). True italic cuts are loaded for citations and titles, never synthesized oblique. |
| **5. Motion physics** | Quiet, dignified page composure. Zero scroll-jacking, zero section-by-section fade-up gimmicks, zero bounce. Functional UI overlays fade and settle over `160ms` to `200ms` strong ease-out (`120ms` exit); inline footnote disclosures and TOC jumps settle cleanly while respecting scroll-padding offsets. |
| **6. Default density** | `spacious` (`48` to `80` unit vertical section rhythm, asymmetric multi-column desktop grids such as a narrow `200` unit metadata/sidenote rail beside a `68` character primary reading column) collapsing cleanly into a single serene reading column on mobile. |

## Four OS preference adaptations

- **Reduced Motion:** Keep reading navigation instantaneous and limit overlay reveals to `120ms` opacity fades.
- **Reduced Transparency:** Natively `100%` opaque across all reading canvases and footnote popovers.
- **High & Forced Contrast:** Strengthen hairline column dividers and link underlines so structural divisions remain unambiguous.
- **200% Text Scaling:** Collapse multi-column broadsheet rails and margin sidenotes into inline callout blocks within a single vertical reading column down to `320` units wide.

## Component personality hooks

- **Actions:** Restrained sharp or `2` unit cornered ink-filled primary CTA and clean `1` unit outlined or underlined text actions; never oversized candy-colored pill buttons.
- **Containers and cards:** Replace enclosed 4-sided cards with **top-ruled editorial modules** (`2` unit heavy top rule for primary lead stories, `1` unit hairline top rule for secondary items, open sides and bottom).
- **Text inputs:** Clean `1` unit bordered rectangular fields (`radius.xs = 2`) with generous block padding and crisp serif or sans labels positioned above.
- **Dialogs and sheets:** Footnote, citation, and TOC drawers open as clean ruled panels anchored to the reading margin on desktop or bottom sheets on mobile.
- **Data views and charts:** Tufte-style high data-ink ratio tables and charts with horizontal `1` unit row rules only, zero vertical grid cages around every cell, flush-right `tabular-nums` figures, and direct inline series labels instead of detached color-only legends.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Articles or summaries chopped into `3 x 3` grids of rounded shadowed SaaS cards | Remove four-sided card boxes and organize items with asymmetric columns, scale hierarchy, and top horizontal rules |
| Every heading topped with a tracked-out ALL-CAPS eyebrow and middle-dot metadata chain (`NEWS · 5 MIN · →`) | Use natural sentence-case section kickers only where real taxonomy exists, without decorative arrows or dot chains |
| One word in every serif headline italicized in accent color for fake editorial flair | Keep headline emphasis unified; reserve italics strictly for real linguistic emphasis, book titles, or defined terms |
| Every paragraph or image fades and slides upward on scroll | Delete scroll-entrance animations so reading remains calm and immediate |
| Browser synthesizes fake slanted italics on a serif family whose italic face was never loaded | Load the authentic italic font cut or use upright weight hierarchy |
