---
title: Operating system preference adaptations
category: invariants
severity: Barrier
---

# Operating system preference adaptations

Every Kira Personality Pack and component contract must define deterministic behavior across four host OS and browser preference modes. These adaptations are structural rules, never optional enhancements.

## The four mandatory preference modes

| Host preference | What stays intact | What changes deterministically |
| --- | --- | --- |
| **1. Reduced Motion** | Opacity crossfades (`120ms` to `200ms`), semantic color state shifts, focus indicators, and subtle `0.98` active press confirmation | Strip all spatial translation, sliding, spring travel, parallax, auto-playing loops, and scroll-linked movement; gate spatial motion behind an explicit `no-preference` check |
| **2. Reduced Transparency** | Layout geometry, elevation hierarchy, borders, and focus indicators | Replace all translucent glass, backdrop blur, and low-alpha floating panels with solid `100%` opaque semantic background tokens and crisp `1` unit structural borders |
| **3. Increased & Forced Contrast** | Interactive states, hit areas, layout density, and iconography | Step muted text and border tokens up to high-contrast values (`>= 7.0 : 1` WCAG and `|Lc| >= 90` body text) per polarity; pair every shadow-based card or focus ring with a `1` unit transparent structural border so Forced-Colors OS modes render a real outline when shadows strip out |
| **4. 200% Text & Dynamic Type Scaling** | Full content legibility, complete control reachability, and single-axis vertical scrolling | Scale typography in relative platform units (`rem`, Dynamic Type styles, `sp`); reflow multi-column rows to vertical stacks down to `320` units wide without horizontal scrolling, text clipping, or fixed-height button overflow |

## Engineering constraints for preference resilience

1. **Opt-in spatial motion, never nuclear `0ms` destruction.** A global reset that forces all transition durations to zero destroys helpful opacity fades and breaks completion callbacks. Keep non-spatial state fades intact and opt into spatial movement only when Reduced Motion is off.
2. **Never lock container heights around text.** Badges, buttons, table rows, banners, and navigation items must use minimum height plus vertical padding rather than fixed height so `200%` scaled text expands the box cleanly instead of clipping.
3. **Separate light and dark high-contrast overrides.** Increased contrast in light polarity darkens ink and borders toward `L = 0`, whereas increased contrast in dark polarity lightens ink and borders toward `L = 1`. Never share a single contrast override block across both polarities.
4. **Zero-flicker preference hydration.** Resolve initial polarity, contrast, and motion preferences synchronously before first paint so dark-mode or reduced-motion users never witness a bright flash or an unwanted entrance slide on startup.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Global reduced-motion rule strips every opacity transition and breaks animated state listeners | Opt into spatial transforms only when reduced motion is off, and keep `150ms` opacity transitions |
| Floating navigation bar uses translucent blur with no fallback when OS Reduce Transparency is active | Provide an opaque semantic panel background token plus a `1` unit border when transparency is reduced |
| Card or focus ring relies solely on drop shadows and disappears completely in Windows Contrast Themes | Pair every shadow ring with a `1` unit transparent structural border |
| Fixed `36` unit height button clips its label when OS text size increases to `200%` | Replace fixed height with `min-height: 36` units and symmetric block padding |
| Two-column settings row forces horizontal scrolling on a `320` unit viewport at `200%` zoom | Wrap label and control into a single-column vertical stack when inline space runs out |
