---
name: kira-design-audit
description: Code-free pre-delivery cross-platform UI, accessibility, token, motion, personality, and anti-slop verification checklist across Web, Desktop, and Mobile. Produces a structured Barrier vs Friction audit report and blocks handoff on zero-tolerance accessibility or contrast failures. Use before shipping or when auditing any UI design, specification, DESIGN.md, or token set.
license: MIT
metadata:
  version: "1.0.0"
---

# Kira design audit

Run this verification checklist before declaring any design specification, `DESIGN.md`, token set, or built interface complete. Never claim a visual, contrast, or device check passed if you did not measure or render it; label any unrun check `Not verified` and state why.

## Gate 1: Barrier blockers (zero tolerance)

Fix every `Barrier` violation before handoff:

- **Dual contrast verified:** Every rendered foreground-background pair passes WCAG 2.2 AA (`4.5:1` text, `3.0:1` large text and control boundaries) **and** APCA floors (`|Lc| >= 75` body, `>= 60` secondary UI, `>= 45` display and control strokes) in **both** light and dark polarities.
- **Modality hit targets and spacing:** Touch targets meet `44 x 44 pt` on iOS and `48 x 48 dp` on Android with `8` unit gaps; fine-pointer targets meet `28` to `32` units (`24 x 24` absolute minimum); mobile text inputs hold a `16` unit font-size floor against involuntary zoom.
- **Keyboard, focus, and drag alternatives:** Full keyboard traversal reaches every interactive element in logical reading order; `:focus-visible` indicator passes `3.0:1` contrast and is never obscured by sticky bars (`2.4.11`); every drag, swipe, or pinch gesture has a single-pointer and keyboard alternative (`2.5.7`); no interactive control nests inside another interactive control.
- **Screen-reader integrity:** Every control has an action-oriented accessible name; forms keep persistent visible labels and inline actionable error messages; no `aria-hidden` or accessibility-ignored flag sits on an ancestor of a focusable control or active modal; live status containers exist prior to announcements.
- **Four OS preference modes:** Deterministic behavior verified for Reduced Motion (spatial motion stripped, opacity fades preserved), Reduced Transparency (opaque panel fallback + `1` unit border), High and Forced Contrast (`>= 7:1` / `|Lc| >= 90` step-up + transparent structural border under shadow rings), and `200%` text scaling down to `320` units wide with zero horizontal scroll or clipped labels.

## Gate 2: Craft, personality coherence, and anti-slop checks (`Friction`)

- **Personality purity across all six axes:** Geometry, stroke width, depth treatment, OKLCH neutral temperature, type pairing, and motion physics all match the active Personality Pack with zero mixed-gray temperatures, zero raw hex overrides, and zero `color.primary` / `color.text.primary` collisions.
- **Spatial and optical precision:** Base-4 spacing grid respected; `outer_gap >= 2 * inner_gap`; concentric corner math (`outer_radius = inner_radius + padding + stroke_width`) applied on nested rounded layers up to `24` units; `-2` unit icon-side button padding nudge; icon stroke weight matched to text weight; at most one primary filled action per container.
- **Typography and numeral discipline:** At most two font families; descending heading scale; unitless line-height (`>= 1.4` on 3+ wrapped lines); `60` to `75` character reading measure; `tabular-nums` on every dynamic figure, timer, price, and numeric column; typographic punctuation rendered cleanly; `<bdi>` / bidi isolation on mixed-direction values.
- **Motion discipline:** `0ms` on keyboard-initiated and `100+/day` actions; zero `ease-in` entrances; exits `20` to `25` percent faster than enters; zero `scale(0)` entrances; `0.97` press scale (or personality-specific physical press mechanic); `bounce = 0` everywhere except `tactile-spatial` momentum sheets; hover gated to hover-capable fine pointers; overscroll contained inside overlays; transitions suppressed during global theme switches.
- **State cycle completeness:** Every data-backed or interactive view specifies `Idle`, `Hovered`, `Focused-Visible`, `Pressed`, `Disabled`, `Loading` (layout-matched skeleton or calm indicator), `Empty` (orientation + next action), and `Error` (calm inline recovery instruction, zero `"Oops!"`).
- **Anti-slop visual and copy sweep:** Zero emoji or AI sparkles in chrome; zero unrequested purple/indigo glow meshes; zero fake `01 / 02 / 03` sequence numbers; zero mandatory ALL-CAPS eyebrows; zero banned AI vocabulary; verb-first action buttons matching outcome toasts; ON-state toggle labels; Undo over confirmation on reversible edits; "remove one unnecessary accessory" pass completed.
- **Guest-in-OS respect:** Safe areas, notches, home indicators, virtual keyboard clearance, OS edge-swipe back gestures, and desktop window chrome / inactive-window states respected.

## Required audit report format

When reporting a design or UI review, output a single markdown table sorted with `Barrier` items before `Friction` items:

| Severity | Location | Violation (Measured / Observed) | Required Fix |
| --- | --- | --- | --- |
| `Barrier` | Named control or screen region | Exact measured contrast, size, state, or missing contract | Concrete token, geometry, or behavioral change |
| `Friction` | Named control or screen region | Exact personality drift, motion violation, or copy tell | Concrete token, timing, or copy rewrite |

## Sibling handoffs

- Escalate contrast, hierarchy, typography, or copy fixes to `kira-foundations`.
- Escalate WCAG 2.2/3.0, focus, hit-target, or OS adaptation fixes to `kira-accessibility`.
- Escalate motion timing or curve violations to `kira-motion`.
- Escalate visual drift to `kira-persona` and token issues to `kira-tokens`.
- Pair with `kira-bahasa-guide` for RASA `Hambatan` / `Gesekan` audits on Bahasa Indonesia copy.
