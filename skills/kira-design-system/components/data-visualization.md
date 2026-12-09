---
title: Data visualization and live telemetry contract
category: components
severity: Barrier
---

# Data visualization and live telemetry

Charts turn dense numeric relationships into instant spatial comparisons. Decorative chrome, color-only legends, and jittery real-time updates destroy legibility.

## Perceptual color and non-color dual encoding (`Barrier`)

1. **OKLCH chart ramps:**
   - **Sequential / Heatmap series (`1` ordered metric):** Vary **both** OKLCH lightness `L` and subtle hue/chroma progression monotonically so order stays obvious in grayscale and across color-vision deficiencies (`protanopia`, `deuteranopia`, `tritanopia`).
   - **Diverging series (above/below zero or target):** Meet at a distinct neutral midpoint (`canvas` or muted gray) branching into two perceptually balanced hues separated by at least `120` OKLCH degrees (such as blue `H = 255` vs vermilion/amber `H = 45`, avoiding red-green pairs of equal lightness).
   - **Categorical series:** Cap any single chart at **`5` to `6` distinct series maximum** (`Other` aggregates the tail), stepping OKLCH lightness `L` across categories (`0.45`, `0.62`, `0.35`, `0.72`, `0.52`) rather than picking five hues of identical lightness that merge in monochrome. Every graphical mark must clear `3.0 : 1` contrast against the plot background (or wear a `1` unit contrasting halo stroke where series cross).
2. **Never rely on color alone:** Pair multi-series lines and bars with **direct end-of-line labels**, distinct dash/dot stroke patterns (`solid`, `dashed`, `dotted`), or point marker shapes (`circle`, `square`, `triangle`, `diamond`). Direct labels at line endpoints eliminate eye-ping-pong between a chart and a detached legend box.

## Layout, axes, and live telemetry precision

1. **Honest axes and gridlines:** Bar and area charts **must** anchor their baseline at `0`; line charts that zoom into a narrow non-zero band must mark the truncated axis clearly. Keep background reference gridlines quiet (`1` unit subtle hairline at `3` to `5` human-round intervals), omitting vertical gridlines unless pinpointing exact time events.
2. **Tabular-nums everywhere:** Axis ticks, hover crosshair scrubbers, delta badges (`+14.2%`), and KPI headers must enforce `tabular-nums` so scrubbing across 500 data points never shifts tooltip or header layout width by a single pixel.
3. **Live telemetry cadence:** Throttle high-frequency streaming metric readouts to human-legible intervals (`250ms` to `1000ms` text updates, smooth ring-buffer canvas/WebGPU plot scrolling) and suppress decorative entry bounce on functional financial, medical, or operational charts.
4. **Keyboard and screen-reader parity (`Barrier`):** Every chart provides: (a) a concise text summary naming chart type, range, and key trend/extremes, (b) keyboard left/right arrow scrubbing across data points or series with live value readout, and (c) a one-click or collapsible **Accessible Data Table** view exposing the exact underlying numbers.

## Personality hooks

- `minimalism`: Ultra-clean `1.5` to `2` unit strokes, `3` quiet horizontal hairlines, zero outer chart box border, origin-snapped tabular crosshair readout.
- `brutalism`: Sharp step or straight-segment plots inside `1` unit exposed grid frames, hatched monochrome pattern fills on bars, `0ms` instant crosshair snap.
- `neobrutalism`: Bold `2` unit ink-outlined bars and area slices with high-contrast pattern/solid fills and `2px 2px 0` hard-shadowed callout tooltip.
- `typewriter` & `editorial-print`: Tufte newspaper rigor with direct inline series annotations, `0` chart-junk border boxes, hairline horizontal reference ticks, monospace or lining-figure axis labels, and a headline stating the takeaway insight.

## Violation to fix audit

| Violation | Fix |
| --- | --- |
| Multi-line chart uses green, red, and orange solid `1.5px` lines of identical lightness with a detached color-dot legend | Differentiate OKLCH lightness `L` across series, add distinct dash/marker patterns, and place direct series labels at line endpoints |
| Bar chart starts its Y-axis at `92%` instead of `0%`, making a `2%` difference look `4x` taller | Anchor all bar and area chart baselines at `0` (switch to a line or dot-plot if magnifying a narrow band) |
| Scrubbing a time-series chart causes the header KPI and tooltip box to twitch horizontally on every frame | Apply `tabular-nums` and lock fixed minimum widths on readout slots |
| Canvas/SVG chart renders as an unlabeled black box to screen readers and skips keyboard `Tab` entirely | Add concise trend summary label, keyboard arrow point traversal, and an accessible tabular data view toggle |
| Live operational chart plays a `600ms` elastic spring bounce every `2` seconds when new data arrives | Update functional data plots instantaneously or with smooth linear time-window scrolling (`bounce = 0`) |
