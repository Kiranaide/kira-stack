---
title: Accessibility outcomes and severity model
category: invariants
severity: Barrier
---

# Accessibility outcomes and severity model

Kira enforces **WCAG 2.2 Level AA** as its normative floor across Web, Desktop, and Mobile, structured under the cross-platform outcome and severity model from the **WCAG 3.0 September 2026 Working Draft**.

## Severity classification

Every accessibility rule in Kira carries one of two severity tags:

- **Barrier:** Blocks a person from perceiving, reaching, operating, or completing a flow. Zero `Barrier` findings may ship.
- **Friction:** Adds avoidable cognitive, motor, or screen-reader effort without fully blocking completion. Document and resolve before release.

## Mandatory cross-platform outcomes

1. **Semantic roles, names, and states (`Barrier`).** Every interactive control exposes an accurate platform accessibility role, a concise action-oriented accessible name, and live state properties for checked, expanded, pressed, selected, busy, disabled, and invalid states. Never nest an interactive button or link inside another interactive button or link.
2. **Full keyboard and switch reachability (`Barrier`).** Every action reachable with a pointer or multi-finger gesture must be reachable with keyboard `Tab`, `Shift+Tab`, arrow keys inside composite groups, `Enter` or `Space` activation, and `Escape` dismissal. Never trap keyboard focus outside an active modal layer.
3. **Visible, unobstructed focus (`Barrier`, WCAG 2.2 `2.4.7` & `2.4.11`).**
   - Every focused control displays a focus indicator with at least `3.0 : 1` contrast against adjacent areas and a clear `2` unit minimum ring or offset outline.
   - Sticky headers, floating toolbars, bottom bars, and cookie banners must never fully obscure the focused element. Reserve scroll padding equal to sticky bar height so tabbing brings focused targets completely into view.
4. **Single-pointer alternatives to dragging (`Barrier`, WCAG 2.2 `2.5.7`).** Every drag-and-drop list, kanban card, slider, split-pane divider, map pan, or swipe-to-action row must provide an explicit single-tap, click, menu, or arrow-key equivalent that requires zero pointer dragging.
5. **Target size minimum (`Barrier`, WCAG 2.2 `2.5.8`).** No pointer target may fall below `24 x 24` units unless equivalent `24` unit spacing separates its center from every adjacent target center. Coarse touch targets follow the `44pt` iOS and `48dp` Android ergonomic minimums.
6. **Non-color state encoding (`Barrier`, WCAG 2.2 `1.4.1`).** Never convey validation errors, status badges, active tabs, chart series, or required fields through hue alone. Pair every semantic color with an icon, text label, border weight, underline, or stroke pattern.
7. **Pre-mounted status announcements (`Barrier`, WCAG 2.2 `4.1.3`).** Screen-reader live status containers must exist in the accessibility tree prior to the message arriving. Use polite announcements for toasts, search result counts, and background completions, and reserve assertive interruptions strictly for time-critical failures. Never nest an assertive region inside a polite region, and never place `aria-hidden` or accessibility-ignored flags on an ancestor of a focusable element or active dialog.
8. **Frictionless forms, redundant entry, and authentication (`Barrier`, WCAG 2.2 `3.3.1`, `3.3.2`, `3.3.7`, `3.3.8`).**
   - Every input requires a persistent visible label. Placeholder text never substitutes for a label.
   - Validate on submit or after field blur, never while the user is typing their first value, and keep the submit button enabled so pressing it moves focus to the first invalid field with a linked inline fix instruction.
   - Auto-populate or let users select previously entered data within the same multi-step session rather than forcing re-entry.
   - Never block login or verification on cognitive puzzle tests, and never block password managers, paste, or passkeys on credential and OTP fields.
9. **Consistent help placement (`Friction`, WCAG 2.2 `3.2.6`).** When a product provides support links, documentation triggers, or contact actions across screens, keep them in the same relative navigation position everywhere.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Active modal backdrop wrapper marks the entire container tree hidden from assistive tech | Hide background sibling views via platform inert state while keeping the modal container fully exposed |
| Clickable card container wraps an inner action button | Make the card container static and stretch the primary heading link's hit area, keeping secondary buttons separate siblings |
| Sticky top bar covers a button when the user tabs backward up the screen | Set scroll-padding offset equal to sticky chrome height plus `8` units |
| Kanban board or sortable list supports drag handles with no button or keyboard reorder path | Add move-up, move-down, or position-picker actions operable by single click and keyboard |
| Password or six-digit verification field blocks clipboard paste | Allow paste on all authentication fields and auto-distribute pasted OTP digits across slots |
| Submit button stays disabled until every hidden form rule passes, giving zero feedback on click | Keep submit enabled, validate on activation, and focus the first invalid field with an inline recovery message |
