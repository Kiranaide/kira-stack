---
title: Navigation shells behavioral contract
category: components
severity: Barrier
---

# Navigation shells: sidebars, bottom bars, breadcrumbs, and back behavior

Navigation tells users where they are, where they can go, and how to get back without losing work.

## Cross-platform navigation adaptation

- **Desktop & Expanded Web (`>= 1024` units):** Persistent collapsible inline-start Sidebar (`220` to `280` units expanded, `56` to `64` units icon-rail when collapsed with instant warm-handoff tooltips) paired with native OS menu bar accelerators on native Desktop apps.
- **Tablet & Medium Viewports (`640` to `1023` units):** Compact Navigation Rail or toggleable drawer sheet that preserves main content measure.
- **Mobile & Compact Viewports (`< 640` units):** Thumb-friendly Bottom Tab Bar holding **`3` to `5` top-level destinations maximum** (never `6+` cramped icons, never horizontal scrolling bottom tabs). Secondary destinations belong in a dedicated `More` or `Profile` hub, never buried in a top-corner hamburger menu alongside a bottom bar.

## Core behavioral laws (`Barrier`)

1. **Skip-to-content bypass:** Web and Desktop views provide a keyboard-focusable `Skip to main content` action as the very first `Tab` stop, visibly sliding or appearing into view on focus.
2. **Active destination encoding:** Mark the current route programmatically (`aria-current="page"`) and visually through a filled icon variant (`outline` resting to `filled` active from the same icon set), background pill or cell highlight, or `2` unit active bar, never color alone.
3. **Predictable Back and state preservation:**
   - Navigating Back returns to the exact scroll offset, filter query, and active tab the user left.
   - Each bottom-tab destination on Mobile maintains its own independent navigation stack; tapping the already-active bottom tab scrolls to top or pops to that tab's root view.
   - Never intercept or break browser Back, mouse Back buttons, or mobile OS left-edge swipe-back gestures.
4. **Breadcrumbs (`3+` hierarchy levels on Desktop/Web):** Show parent trail with natural sentence-case links; render the current page as non-clickable plain text at the trail end; collapse deep middle ancestors into an accessible Popover menu on narrow viewports.
5. **Safe-area and sticky scroll clearance:** Bottom bars pad below their `48` to `56` unit interactive row to clear the mobile home indicator; sticky top headers set document scroll-padding so anchor jumps and keyboard focus never hide behind the bar (`WCAG 2.4.11`).

## Personality hooks

- `minimalism`: Quiet recessed `canvas.subtle` sidebar with `1` unit hairline border and subtle tinted active row.
- `brutalism`: Exposed `1` unit structural rail with `0ms` full-cell polarity inversion on the active route.
- `neobrutalism`: `2` unit solid ink sidebar divider and `2px 2px 0` hard-shadowed active destination pill or block.
- `typewriter`: Ruled ledger index rail with tabular section numbers when sections follow a real sequence.
- `tactile-spatial`: Floating translucent `panel.chrome` bottom tab bar or top toolbar (`Reduced Transparency` collapses to `100%` opaque `panel.raised` + `1` unit border).
- `editorial-print`: Masthead top rule (`2` unit heavy top bar + `1` unit double hairline) with clean horizontal section taxonomy.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Mobile bottom navigation packs `7` tiny icons with truncated `9px` labels overlapping the home indicator | Cap bottom destinations at `3` to `5` with `12` unit minimum labels, `44pt` / `48dp` hit boxes, and bottom safe-area inset |
| Active navigation item changes only from gray text to blue text with the same outline icon | Pair text contrast with a filled icon state, pill background, or `2` unit structural marker plus `aria-current="page"` |
| Clicking Back from a detail view resets the parent list to page 1 at scroll position 0 with filters wiped | Persist filter state in URL or view-model history and restore scroll position on Back |
| Sticky sidebar uses `position: sticky; width: 260` inside a flex row while main content also adds `margin-inline-start: 260`, creating a `260` unit blank gap | Let flex or grid track sizing allocate space once without double-offsetting margins |
|Collapsed icon-only sidebar has no keyboard-accessible tooltips or labels | Attach warm-handoff tooltips and explicit accessible names to every collapsed rail icon |
