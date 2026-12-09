---
title: Typography and numeral discipline
category: invariants
severity: Barrier
---

# Typography and numeral discipline

Typography carries the voice and scannability of an interface. Fewer sizes and weights produce stronger hierarchy than bloated scales.

## Core laws

1. **Two-family ceiling.** Use one or two typeface families per product view. When pairing two families, pair for clear structural contrast such as a display serif or mechanical monospace against a quiet UI sans-serif. Never pair two near-identical neo-grotesques.
2. **Role-bound type tokens.** Bind size, unitless line-height, weight, and `em` tracking together into semantic type roles such as `type.display.lg`, `type.heading.md`, `type.body.md`, `type.label.sm`, and `type.code.sm`. Choosing a role must settle all four properties in one decision.
3. **Descending heading hierarchy.** Visual heading sizes descend monotonically with semantic heading depth inside each section. Subordinate headings never overpower parent headings.
4. **Weight and size floors.**
   - Long-form reading body starts at `16` units. Dense product controls and menus may drop to `14` units, compact metadata to `12` or `13` units, and never below `12` units.
   - Text below `18` units must use weight `400` or heavier. Thin weights `100` to `300` are restricted to `28` units and larger.
   - Interactive text inputs on touch devices must maintain an effective `16` unit font size floor, or an equivalent transform-scaled `16` unit layout box, so mobile browsers never trigger involuntary viewport zoom on focus.
5. **Unitless line-height by role and wrap count.**
   - Display headlines: `1.05` to `1.15`
   - Section headings: `1.2` to `1.3`
   - Single-line controls: `1.0` to `1.25` paired with optical cap-height box trimming where the platform supports it
   - Body copy: `1.5` to `1.6` for sans-serif, `1.55` to `1.68` for serif or monospace prose
   - Wrapping rule: any text block that can wrap to three or more lines must use a unitless line-height of at least `1.4`, even inside compact cards or table cells.
6. **Size-coupled `em` tracking.**
   - Display and headings at `24` units and above: `-0.01em` to `-0.025em`
   - Body copy and standard controls: `0em`
   - Compact uppercase metadata stamps at `12` to `14` units, solely inside personalities that explicitly authorize stamped metadata: `+0.04em` to `+0.06em`
   - Never disable native font kerning, and never synthesize bold or italic faces that the loaded font family does not ship.
7. **Reading measure and deliberate wrapping.**
   - Cap continuous prose between `60` and `75` characters per line.
   - Balance multi-line headings up to six lines so ragged lines have similar width; apply orphan-preventing pretty wrap on body paragraphs.
   - Align interface text to the reading start edge. Full justification is banned in application UI and allowed only in multi-column `editorial-print` layouts with automatic hyphenation enabled.
   - Every truncated single-line or multi-line string must provide a non-hover-only path to read the full value.
8. **Strict `tabular-nums` on dynamic and aligned figures.** Enable tabular lining numerals on all timers, counters, live telemetry, prices, percentages, timestamps, and numeric table columns so values never jitter horizontally as digits change. Keep figures proportional inside narrative prose.
9. **Natural-case strings, typographic punctuation, and bidi safety.**
   - Store all source strings in natural case. Apply uppercase visually only where authorized, never by hardcoding uppercase source text.
   - Render real typographic characters in UI copy: ellipsis `…` instead of three periods, curly quotation marks instead of straight code quotes, and proper minus signs `−` on negative numbers.
   - Declare document language and reading direction explicitly, and isolate mixed-direction names, URLs, and numbers so bidirectional runs never scramble adjacent punctuation.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Line-height specified in fixed pixels rather than a unitless multiplier | Convert to a unitless ratio matched to the role (`1.1` display, `1.25` heading, `1.5` body) |
| Card description wrapping to three lines uses `1.2` tight line-height | Raise unitless line-height to at least `1.4` |
| Live counter, price column, or progress percentage shifts width as numbers update | Apply `tabular-nums` numeric variant |
| Font weight `300` light applied to `14` unit secondary caption | Raise weight to `400` and control hierarchy via semantic text color token |
| Mobile text field uses `14` unit font size without zoom protection | Use `16` unit input text on coarse-pointer viewports or scale down optically from a `16` unit base |
| Paragraph stretches across a `1200` unit wide desktop panel without a measure cap | Constrain prose container to `60` to `75` characters per line |
