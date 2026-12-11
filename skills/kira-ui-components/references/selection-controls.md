---
title: Selection controls behavioral contract
category: components
severity: Barrier
---

# Selection controls: checkbox, radio, switch, and slider

Selection controls toggle boolean states, pick one choice from a small visible set, or adjust bounded numeric values.

## Selection rule by option count and effect timing

- **Switch:** Immediate live effect on toggle, such as turning a setting on or off without pressing a Save button. Label always describes the positive **ON** state.
- **Checkbox:** Single boolean opt-in inside a submitted form, or multi-select list with tri-state (`unchecked`, `checked`, `indeterminate`) parent header control.
- **Radio group:** `2` to `5` mutually exclusive choices that benefit from staying visible side-by-side with descriptions; use a Select picker past `6` items.
- **Slider / Range:** Bounded continuous or stepped value adjustment, always paired with a `tabular-nums` value readout and single-pointer increment controls or direct numeric input per WCAG 2.2 `2.5.7`.

## State machine

| State | Visual and behavioral contract |
| --- | --- |
| `unchecked / off` | Unfilled control box or track with `>= 3.0:1` `color.stroke.control` boundary contrast against background |
| `checked / on` | High-contrast fill PLUS an explicit non-color geometric mark: checkmark glyph for checkbox, inner dot for radio, thumb translated to end of track for switch |
| `indeterminate` | Horizontal dash glyph inside checkbox when a subset of child items is selected |
| `focused-visible` | `2` unit high-contrast ring around the control box, track, or slider thumb |
| `pressed / dragging` | Thumb or box responds on pointer-down; slider captures active pointer ID so dragging stays locked even if pointer drifts vertically off the track |
| `invalid` | Group-level inline recovery message linked to the fieldset or control |

## Modality and platform matrix

| Modality | Behavioral requirement |
| --- | --- |
| **Pointer** | Clicking either the graphic control **or** its text label toggles the state, with zero dead gap between box and label |
| **Touch** | Full row or padded control hit box meets `44pt` iOS / `48dp` Android height; sliders include single-tap step buttons or tappable numeric input so motor-impaired users never need continuous drag |
| **Keyboard** | Checkbox and Switch toggle on `Space`; Radio groups share a single `Tab` stop and cycle selection via arrow keys; Sliders step by `1` unit on arrow keys, `10%` on `PageUp`/`PageDown`, and jump to bounds on `Home`/`End` |
| **Screen reader** | Radio and checkbox groups wrap inside a named group label so assistive tech announces both the question and the option |

## Personality hooks

- `minimalism`: `4` unit radius checkbox, pill switch track with `140ms` ease-out thumb glide, `bounce = 0`.
- `brutalism`: `0` radius square checkbox and square switch track, crisp `X` or solid block fill in `0ms`.
- `neobrutalism`: `2` unit solid ink track and thumb border, hard `2px 2px 0` offset shadow on switch track and slider thumb.
- `typewriter`: Stamped `[X]` or crisp `1` unit ruled box with mechanical `steps(2)` snap.
- `tactile-spatial`: Smooth pill switch and slider thumb with velocity-aware drag response (`bounce = 0` on tap toggle).

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Switch turns a setting on only after the user scrolls down and clicks a form Save button | Use a Checkbox inside submitted forms; reserve Switch for instant-effect toggles |
| Switch distinguishes ON and OFF solely by changing track color from green to red | Translate thumb position end-to-end and ensure off-state track border passes `3.0:1` contrast |
| Clicking a `12` pixel gap between checkbox square and label text does nothing | Bind label and control inside one continuous clickable hit container |
| Slider requires precise pointer dragging with no keyboard step or single-click alternative | Add arrow-key stepping plus tappable step buttons or a synced numeric input box |
| Switch labeled `Don't show notifications` | Rewrite positively for the ON state: `Show notifications` |
