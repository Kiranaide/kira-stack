---
title: Text inputs and authentication fields contract
category: components
severity: Barrier
---

# Text inputs: fields, textareas, search, and authentication

Text inputs capture freeform or formatted text while preventing entry errors, involuntary mobile zoom, and authentication friction.

## Anatomy and allowed variants

- **Anatomy:** Persistent visible label above the field, optional format helper line above or below the box, bordered input container passing `3.0:1` boundary contrast, optional leading static glyph, editable text value or format-example placeholder, optional clear or visibility toggle button with `24+` pointer / `44+` touch target, and reserved inline error message slot directly below.
- **Allowed variants:** Single-line `text` (with semantic keyboard type for email, URL, phone, decimal, or search), multi-line auto-growing `textarea` with manual resize permitted, `search` with instant clear button and polite result-count live announcement, and `passkey-or-otp` authentication fields complying with WCAG 2.2 `3.3.8`.

## State machine

| State | Visual and behavioral contract |
| --- | --- |
| `idle` | `color.stroke.control` border (`>= 3.0:1` contrast against canvas); persistent visible label; realistic format-example placeholder such as `name@domain.com` |
| `hovered` | Darkens or lightens control stroke by `0.06` OKLCH `L` on fine pointers |
| `focused-visible` | Draws `2` unit `color.stroke.focus` ring without shifting layout dimensions; scrolls field plus label and error slot clear of virtual keyboards and sticky bars |
| `filled` | Primary ink value; never hides the field's label when placeholder disappears |
| `invalid` | Triggered on submit or post-edit blur, never on first keystroke; pairs `color.status.danger.stroke` with a vector warning icon and calm inline recovery text linked programmatically to the input |
| `read-only` vs `disabled` | `read-only` stays focusable and text-selectable for copying; `disabled` dims contrast and blocks editing |

## Modality and platform matrix

| Modality | Behavioral requirement |
| --- | --- |
| **Pointer** | Clicking the visible label focuses the input; text inside remains selectable |
| **Touch** | Effective `16` unit minimum font size prevents mobile browser auto-zoom; virtual keyboard matches data type (`email`, `numeric`, `search`) and return-key action (`Next`, `Search`, `Send`) |
| **Keyboard** | `Tab` enters and exits cleanly, including multi-line textareas (`Tab` must never trap focus unless inside an explicit code editor mode with documented `Esc` exit); paste works unrestricted on passwords and OTP slots |
| **Screen reader** | Links visible label, helper constraint, and invalid message via programmatic label and description relationships; announces invalid state on blur or submit |

## Personality hooks

- `minimalism` & `tactile-spatial`: `radius.sm` (`6` to `8` units), `1` unit `stroke.control` border, `2` unit focus ring.
- `brutalism`: `0` radius structural grid cell with `1` unit solid ink frame expanding to `2` unit inner frame on focus.
- `neobrutalism`: `2` unit solid ink border on crisp light or dark well; focus adds a `3` unit offset accent or ink block.
- `typewriter`: Recessed archival paper well or `1` unit perimeter box with emphasized `2` unit bottom ledger rule on focus; monospace entry font optional.
- `editorial-print`: Crisp `0` to `2` unit rectangular box with generous vertical padding and clear label hierarchy.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Field omits a visible `<label>` and relies on placeholder text that vanishes during typing | Render a persistent visible label above the field and keep placeholder strictly for format examples |
| Mobile input uses `14` unit font size, causing iOS Safari to zoom the entire viewport on tap | Enforce a `16` unit effective text floor on coarse-pointer devices |
| Password or six-digit OTP field blocks clipboard paste or autofill managers | Permit unrestricted paste and password-manager autofill per WCAG 2.2 `3.3.8`, distributing pasted OTP codes across slots automatically |
| Red border appears on the very first character typed into an email field | Delay invalid formatting checks until blur or submit, then validate live to clear the error immediately once fixed |
| Faint `1` unit light-gray input border measures `1.6:1` against white card background | Darken `color.stroke.control` until boundary contrast clears `3.0:1` WCAG and `|Lc| >= 45` |
