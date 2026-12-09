---
title: Cross-platform ergonomics and Guest-in-OS boundary
category: invariants
severity: Barrier
---

# Cross-platform ergonomics and Guest-in-OS boundary

Kira governs Web, Desktop, and Mobile from one design language without fighting the host operating system's muscle memory.

## 1. The Guest-in-OS boundary

Separate what the brand personality owns from what the host platform owns:

| Layer | Owner | Rule |
| --- | --- | --- |
| In-app canvas, typography, palette, cards, buttons, inputs, data views, in-app motion | **Active Kira Personality** | Express the selected Personality Pack (`minimalism`, `brutalism`, `neobrutalism`, `typewriter`, `tactile-spatial`, `editorial-print`, or custom pack) across the entire application canvas |
| Window titlebars, traffic-light or caption controls, OS menu bars, system tray, taskbar | **Host Desktop OS** (macOS, Windows, Linux) | Respect native window chrome, standard keyboard accelerators (`Cmd` on macOS, `Ctrl` on Windows and Linux), window snapping, and multi-window focus states (active versus inactive window dimming) |
| Status bar, Dynamic Island / camera cutouts, home indicator, system share / permission / biometric sheets, edge-swipe back gesture | **Host Mobile OS** (iOS, iPadOS, Android) | Extend background fills edge-to-edge behind translucent system bars, inset all interactive controls clear of safe areas and gesture zones, and never hijack OS edge-swipe back or home gestures |
| System font-size scaling, high-contrast mode, reduced motion, reduced transparency, screen readers | **Host OS & Browser** | Honor every host accessibility and display preference automatically |

## 2. Input-modality targets and ergonomics

Adapt hit targets and hover behavior by **input capability** rather than viewport width alone, because laptops have touchscreens and tablets attach hardware pointers and keyboards:

| Input modality | Minimum hit target | Minimum gap between targets | Hover behavior |
| --- | --- | --- | --- |
| **Coarse touch (iOS / iPadOS)** | `44 x 44 pt` | `8 pt` | Disable sticky `:hover`; provide immediate pointer-down press state |
| **Coarse touch (Android / Mobile Web)** | `48 x 48 dp` (`44 x 44 px` minimum web touch target) | `8 dp` / `8 px` | Gate hover effects out; suppress default tap gray flash when custom active state exists |
| **Fine pointer + hover (Desktop / Web)** | `28 x 28` to `32 x 32` units default; **`24 x 24` absolute WCAG 2.2 AA floor** | `4` to `8` units | Enable hover states exclusively when hover-capable fine pointer is present |
| **Hybrid touch + pointer devices** | Size primary chrome to `36` to `44` units or pad invisible hit bounds to meet target minimums | `8` units | Expand invisible hit area around compact `16` to `20` unit icons without bloating visual density |

## 3. Viewport, safe areas, and scroll containment

1. **Dynamic viewport height.** Size full-height mobile and web shells against the dynamic or small viewport height rather than static viewport height so retractable browser toolbars and virtual keyboards never clip bottom actions.
2. **Virtual keyboard clearance.** When an on-screen keyboard opens on mobile or tablet, resize or scroll the active container so the focused field, its label, its inline validation message, and its submit action remain unobstructed.
3. **Scroll containment in overlays.** Every scrollable modal, sheet, drawer, menu, and side panel must contain overscroll chaining so reaching the end of the overlay never scrolls the underlying canvas.
4. **Pointer capture on drag.** Capture the active pointer ID on drag start and ignore secondary fingers introduced mid-drag so sliders, splitters, and sheets never jump or drop tracking when the pointer leaves control bounds.
5. **Component-level container adaptation.** Adapt reusable components to their parent container's available inline width rather than global screen width alone so the same card or toolbar works inside a narrow desktop split-pane and a mobile full-width column.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Icon button renders a `20 x 20` visual icon with a `20 x 20` clickable box | Keep the `20` unit glyph and expand the hit area to `44` / `48` units on touch or at least `28` (`24` minimum) on fine pointer |
| Touch tap leaves a button stuck in its hover highlight state | Gate all hover visuals behind fine-pointer hover capability |
| Bottom navigation bar or sticky CTA overlaps the mobile home indicator or rounded screen corners | Add bottom and horizontal safe-area insets inside the bar's outer background |
| Custom horizontal carousel placed flush against the `0` to `20` unit left screen edge on mobile blocks OS swipe-back | Inset gesture surfaces or allow native edge-swipe precedence within the OS edge zone |
| Scrolling past the last item of an open modal scrolls the background page | Contain overscroll behavior on the modal scroll container |
