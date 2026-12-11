---
title: Containers, cards, panels, and dividers contract
category: components
severity: Barrier
---

# Containers: cards, panels, and structural dividers

Containers group cohesive attributes of a single entity. Do not wrap every heading, paragraph, or form section in a card box by default.

## Interactive boundary law (`Barrier`)

1. **Static container (Default):** Holds text, media, and independent child buttons or links. Never shows a pointer cursor, never elevates or shifts on hover, and never receives keyboard focus as a whole box.
2. **Single-destination actionable card:** Navigates or selects one entity when clicked anywhere. Do **not** wrap an entire multi-sentence card inside a giant `<button>` element, and **never** nest a secondary button, checkbox, or link inside an interactive `<button>` or `<a>` wrapper. Place the semantic link or button on the card's primary title, stretch its hit target across the card box, and elevate any secondary action (`Bookmark`, `More actions`) above the stretched hit plane as a separate sibling tab stop.

## Anatomy and structural math

- **Concentric nesting:** When a card with padding `P <= 24` units contains an inset image, code block, or sub-panel with inner radius `R_in > 0`, set `R_out = R_in + P + stroke_width`. If media bleeds edge-to-edge (`P = 0`), clip top media corners to match the card's inner border edge.
- **Image edge definition:** Apply a `1` unit inset outline of pure neutral `oklch(0 0 0 / 0.10)` in light polarity and `oklch(1 0 0 / 0.10)` in dark polarity around embedded photos and screenshots so pale or dark screenshots never bleed invisibly into matching card backgrounds.
- **Dividers as last resort:** Enforce `outer_gap >= 2 * inner_gap` first. Introduce a `1` unit structural divider only when dense parallel rows or multi-column tables need explicit scan alignment.

## Modality and platform matrix

| Modality | Behavioral requirement |
| --- | --- |
| **Pointer** | Only genuinely clickable cards display hover state; text inside static cards remains freely selectable |
| **Touch** | Actionable cards meet `44pt` / `48dp` minimum dimension and suppress sticky hover highlights after tap |
| **Keyboard** | Tabbing into an actionable card lands once on its primary title link (drawing the focus ring cleanly around the card perimeter) and next on any sibling secondary action button |
| **Screen reader** | Announces only the concise title link text when tabbing onto an actionable card rather than reading 60 words of concatenated body copy as one giant button label |

## Personality hooks

- `minimalism`: Prefer unboxed whitespace first; when raised, use layered `1` unit translucent shadow ring (`oklch(0 0 0 / 0.06)` light, `oklch(1 0 0 / 0.08)` dark) plus `1` unit transparent border, never both a heavy solid border and a drop shadow.
- `brutalism`: Zero floating cards; items sit in `0` radius interlocking cells separated by collapsed `1` unit full-bleed structural lines.
- `neobrutalism`: `2` unit solid ink border + `4px 4px 0` hard offset shadow; static cards remain stationary on hover while actionable cards lift `(-1, -1)` on hover and depress `(+2, +2)` on press.
- `typewriter`: Flat archival index sheet (`panel.raised`) framed by `1` unit ruled hairline or notched top tab.
- `tactile-spatial`: Solid opaque tonal card (`100%` opaque, never translucent glass) with concentric `14` to `20` unit outer radius.
- `editorial-print`: Open top-ruled module (`1` or `2` unit top horizontal rule, zero side or bottom borders, zero shadow).

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| `<Card as="button">` wraps a `<Button>Learn more</Button>` inside it | Make the card a static `<article>` or container, put the link/button on the heading with a stretched hit area, and keep secondary actions as sibling controls |
| Hovering a non-clickable informational metric card highlights its border in accent color | Remove hover effects from all non-interactive containers |
| Card padding is `16` units and both the card and its inner image use `radius = 12` units | Set outer card radius to `28` units or reduce inner image radius to `4` units with `12` unit padding |
| White screenshot inside a white card disappears at the edges | Add `1` unit inset `oklch(0 0 0 / 0.10)` outline in light mode and `oklch(1 0 0 / 0.10)` in dark mode |
| Screen reader reads an entire paragraph, date, author, and tag list as a single button name | Bind the accessible target strictly to the card's primary heading link |
