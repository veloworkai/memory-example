---
type: System
title: "Graph canvas zoom: crisp at rest, cheap per step"
description: The graph canvas (app/shared/components/graph) is shared by the agent builder, a run's graph and Memory, so a change to its zoom reaches all three.
tags:
  - frontend
  - graph
  - performance
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-01
sources:
  - resource: https://github.com/veloworkai/velo/pull/249
    title: veloworkai/velo#249
---
The graph canvas (`app/shared/components/graph`) is shared by the agent builder, a run's graph and Memory, so a change to its zoom reaches all three.

**Crisp at rest, a bitmap mid-zoom.** Do not put `will-change: transform` on every card. Chrome draws such a layer once, at the scale it opened at, and stretches that bitmap, which left zoomed-in text blurry. Only the one zoomed layer is `will-change`, and only while the scale is moving: the host carries `data-graph-zooming`, cleared 150ms after the scale holds still. Mid-pinch the graph moves as a cheap bitmap, and at rest Chrome redraws it at the scale it shows. Putting it on the one layer rather than each card means Memory's thousands of notes flip no layers of their own.

**A zoom step touches only the transform, the `--graph-view-*` properties and the popover anchor** (`SceneEngine.viewChanged`). It must not:
- run the engine's full frame (arrange, route every edge, rewrite every node and edge) just to counter-scale the edge popover;
- write inherited custom properties, which restyles every card (`--graph-k` was removed since nothing read it, and `--graph-view-x`, `--graph-view-y` and `--graph-view-scale` are registered non-inherited in `app.css`);
- read client rects, which forces a layout (the popover's open-above-or-below choice is worked out from the view's offset).

## Timeline
- 2026-12-01: Fixed blurry text and zoom stutter in the shared graph canvas: `will-change` only on the zoomed layer while zooming, and a zoom step no longer runs the engine frame, writes inherited properties or reads client rects (shahafa, [veloworkai/velo#249](https://github.com/veloworkai/velo/pull/249), merged 2026-12-01). The manual Chrome checks in its test plan were unchecked at merge.
