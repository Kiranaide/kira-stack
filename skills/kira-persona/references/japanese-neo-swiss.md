---
title: Japanese Neo-Swiss Editorial personality pack
category: personalities
personality: japanese-neo-swiss
default_density: spacious
---

# Japanese Neo-Swiss Editorial: architectural grid tension and *Ma*

Rooted in the cross-cultural dialogue between Josef Müller-Brockmann's International Typographic Style (modular Swiss grids, objective sans-serif clarity, asymmetric rail tension) and postwar-to-contemporary Tokyo graphic and editorial design (Ikko Tanaka's bold color blocks fused with classical proportion, Kenya Hara's *Ma* / 間 as active negative space, *Fukinsei* / 不均斉 calculated asymmetry, and modern Tokyo digital publishing spreads). Every screen behaves like an architectural publication rather than a SaaS card template: strict `1` unit hairline bands, `35%` to `50%` intentional void, extreme typographic scale contrast, exactly one subject-sampled signature accent, and one intentional foreground break (cutout, oversized index, or display title crossing a grid seam). Best suited for editorial web spreads, creative portfolios, cultural exhibitions, character or product showcases, media indices, and art-directed landing experiences. Poorly suited for dense CRUD tables, multi-chart BI dashboards, or compact form-heavy back-office utilities.

## Six-axis specification

| Axis | Specification |
| --- | --- |
| **1. Geometry & stroke** | Strictly sharp architectural print geometry (`radius.none = 0` on all layout bands, poster color blocks, image frames, inputs, and rectangular CTAs; zero pills and zero rounded cards). Structure comes from full-width horizontal band dividers and vertical rail hairlines (`stroke.width.hairline = 1`, `stroke.width.accent = 2` to `4` for solid accent bar markers such as `■───` or metadata highlight underlines). |
| **2. Depth & material** | Flat matte paper plane (`depth.flat = none`, `depth.raised = none`, zero drop shadows, zero glassmorphism, zero gradients). Depth is produced purely through **z-plane graphic overlap**: one foreground visual (portrait cutout, product silhouette, or oversized display title) intentionally crosses a `1` unit hairline or bleeds off one canvas edge. Transient overlays (menus, search dialogs) detach via a crisp `1` unit solid ink border on an opaque surface. |
| **3. Perceptual OKLCH palette** | Cool matte archival paper neutral ramp (`H = 240`, `C = 0.005`) paired with charcoal ink and **exactly one** subject-sampled signature accent (two canonical presets: **Sky Cerulean** `H = 245` or **Vermilion Crimson** `H = 14`; never mix two accents). Separate vivid **poster-fill accent** from deepened **text-on-paper accent** so every readable string clears WCAG 2.2 AA and APCA. Light polarity: `canvas.default = oklch(0.968 0.005 240)`, `canvas.subtle = oklch(0.942 0.006 240)`, `text.primary = oklch(0.16 0.006 240)` (`17.7:1`, `Lc +99`), `text.secondary = oklch(0.43 0.010 240)` (`7.4:1`, `Lc +82`), `stroke.hairline = oklch(0.82 0.008 240)`, `stroke.control = oklch(0.51 0.012 240)` (`5.2:1`, `Lc +72`). Light accents: Cerulean text `oklch(0.47 0.115 245)` (`6.2:1`, `Lc +76`) + Cerulean poster fill `oklch(0.76 0.11 245)` with dark ink (`9.1:1`, `Lc +62`); OR Crimson text `oklch(0.48 0.17 14)` (`6.5:1`, `Lc +77`) + Crimson poster fill `oklch(0.52 0.18 14)` with white ink `oklch(0.985 0.003 240)` (`5.8:1`, `Lc -81`). Dark polarity: `canvas.default = oklch(0.145 0.006 240)`, `canvas.subtle = oklch(0.185 0.007 240)`, `text.primary = oklch(0.94 0.005 240)` (`16.6:1`, `Lc -95`), `text.secondary = oklch(0.78 0.008 240)` (`9.9:1`, `Lc -63`), `stroke.hairline = oklch(0.28 0.008 240)`, `stroke.control = oklch(0.67 0.010 240)` (`6.6:1`, `Lc -45`); Dark Cerulean text `oklch(0.78 0.11 245)` (`10.0:1`, `Lc -64`); Dark Crimson text `oklch(0.78 0.125 14)` (`9.4:1`, `Lc -61`). |
| **4. Typography** | Neo-grotesque Latin sans (`Inter`, `Neue Haas Grotesk`, `Helvetica Neue`) paired with clean Japanese Gothic (`Noto Sans JP`, `Hiragino Sans`) and tabular numerals (`tabular-nums`) for indices and timestamps. Enforce **extreme scale contrast**: monumental display titles (`48` to `96` units, line-height `0.9` to `1.0`, `-0.03em` tracking) juxtaposed with crisp micro-metadata (`11` to `12` units, `+0.08em` to `+0.12em` tracking; stamped uppercase metadata authorized for edition stamps and spec keys). Respect Japanese *kinsoku shori* line-breaking rules (`word-break: normal`), and use bilingual EN/JP pairings or vertical margin text (`vertical-rl`) strictly as purposeful secondary editorial anchors rather than clutter. |
| **5. Motion physics** | Understated architectural precision: crisp strong ease-out (`cubic-bezier(0.22, 1, 0.36, 1)`) over `160ms` to `240ms` (`120ms` to `160ms` exit) for hairline draws, band reveals, and sharp hover polarity/underline shifts. Zero bounce (`bounce = 0`), zero spring wobble, zero glow effects, and `0ms` instant execution for keyboard navigation and high-frequency commands. |
| **6. Default density** | `spacious` (`35%` to `50%` active negative space per spread). Banded composition separated by full-width `1` unit horizontal rules, varying unequal asymmetric column rails per band (for example, `1fr / 1.5fr / 1.5fr` or `25% / 75%`). At least one zone per band must remain open void so the eye is pulled naturally toward focal blocks. |

## Layout grammar and editorial micro-ornaments

- **Minimal top rail:** Single-row hairline-bounded masthead with left title or edition stamp and right-aligned sparse navigation or search trigger.
- **Banded spread rhythm:** Stack distinct horizontal bands separated by full-width `1` unit hairlines — varying column structure per band (asymmetric 3-column feature -> split display hero -> asymmetric editorial copy strip -> tabular timestamp/metadata band -> sharp CTA + edge-bleed visual footer).
- **One intentional grid break:** Lock all text, rules, and poster blocks to crisp hairline intersections, then permit **one** foreground visual (cutout, oversized numeral, or display headline) to overlap a rule or bleed off the canvas edge.
- **Restrained geometric wayfinding:** Use zero-padded numeric indices (`01`, `02`, `0202`), diagonal fraction dates (`01/05`), tabular timestamps (`20:00`, `16.00 ~ 03.59`, `2026.12.11`), and razor-clean geometric markers only: a solid accent bar extending into a hairline (`■───`), a tiny accent square anchoring a quote, a crisp accent underline/band under spec keys, or a single fine-line vector path bridging two zones.

## Four OS preference adaptations

- **Reduced Motion:** Disable hairline draw animations, scroll parallax, and staggered band reveals; use instant state updates and `120ms` opacity crossfades on overlays.
- **Reduced Transparency:** Natively `100%` opaque across all paper canvases, poster blocks, and overlays.
- **High & Forced Contrast:** Deepen all `1` unit hairlines to `text.primary` / `CanvasText`, ensure solid accent poster blocks preserve `>= 7:1` ink contrast, and keep explicit solid borders on rectangular CTAs.
- **200% Text Scaling:** Collapse multi-column asymmetric rails into stacked full-width hairline bands down to `320` units wide, switch any `vertical-rl` margin text back to horizontal reading flow, and clip or reposition overlapping edge-bleed artwork so it never obscures scaled copy.

## Component personality hooks

- **Actions:** Sharp `0` radius rectangular solid-accent or ink-filled primary CTA (`padding: 12` x `24` units) and hairline-bordered or accent-underlined secondary actions; press state shifts opacity or crisp `1` unit ink invert without bounce or pill rounding.
- **Containers and cards:** No rounded or shadowed cards. Use either open hairline-bounded grid cells (`1` unit rules) or flat `0` radius solid-accent poster blocks holding oversized index numerals and concise metadata.
- **Text inputs:** Flat `0` radius rectangular fields with `1` unit bottom hairline or full `1` unit `stroke.control` border, crisp micro-metadata label above, and solid accent focus bar.
- **Dialogs and sheets:** Sharp `0` radius opaque editorial sheets bounded by `1` unit ink rules, hairline-divided header/body/footer bands, and `Batal` / `Cancel` auto-focused on destructive actions.
- **Feedback and status:** Rectangular `0` radius hairline-framed inline alerts and stacked toasts anchored with a `3` unit solid accent leading bar and `tabular-nums` timestamps.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Pastel sky-blue or pale accent micro-metadata (`#5CB2F8` at `11px` on off-white, `~2.2:1`) fails contrast | Reserve vivid light sky-blue for solid poster blocks with dark ink (`oklch(0.76 0.11 245)`), and use deepened `oklch(0.47 0.115 245)` (`6.2:1`, `Lc +76`) for all accent text on light paper |
| Every column in a band is packed equally full of cards, leaving zero *Ma* negative space | Enforce asymmetric column rails (`1fr / 1.5fr / 1.5fr` or `25% / 75%`) and keep `35%` to `50%` of the spread as active, uncrowded void |
| Multiple overlapping cutouts, floating stickers, and curved vector arrows clutter every band | Lock all structure to `1` unit grid hairlines and limit rule-breaking overlap to **one** deliberate foreground subject per spread |
| Decorative fake `01 / 02 / 03` marketing step badges added to generic centered SaaS pricing cards | Use zero-padded indices (`01`, `02`, `0202`) strictly as authentic editorial catalog/edition markers anchored to asymmetric hairline bands |
| Rounded pill buttons, soft drop shadows, or multi-color gradients sneak into hero or CTA blocks | Lock `radius = 0`, remove all shadows and gradients, and restrict color to matte archival paper, charcoal ink, and one signature accent |
| Vertical Japanese text (`vertical-rl`) obscures body copy or breaks at `200%` zoom on mobile | Restrict `vertical-rl` to short secondary editorial margin labels on wide viewports and automatically reflow horizontally on narrow or zoomed screens |
