---
id: solar-icon-gotchas
title: "Solar icon gotchas (close X size, hollow menu dots)"
tags: [frontend, icons, gotcha]
updated: 2026-12-18
sources:
  - https://github.com/veloworkai/velo/pull/288
---
The frontend's icons come from Solar (`@solar-icons/react/linear`). Two glyphs misread next to their neighbours.

**Close X is drawn a size smaller.** Solar's linear `CloseIcon` spans 14 of its 24 units where most glyphs span 20, so in a row of round buttons it reads small. Open veloworkai/velo#288 adds a shared `PanelCloseIcon` (`shared/components/PanelCloseIcon`) that crops the viewBox to 20 units and thins the stroke by the same factor. It is for a panel's close among round buttons: side panels, the Runs detail, the run sheet and the assistant. A lone or small X (a chip's remove, a field's clear) keeps Solar's own `CloseIcon`. The author did not check it in a browser, and its size is one number in `PanelCloseIcon.tsx`.

**Menu dots are hollow rings.** Linear's `MenuDotsIcon` is three hollow rings that look faint. Use the filled one from `@solar-icons/react/bold`. The profile row already does, and #288 does the same for a run's Run actions menu. This is one of the few exceptions to "import icons from `/linear`". Never import from the package root, which is BoldDuotone.

Until #288 merges, `PanelCloseIcon` and the filled Run actions dots are proposed, not shipped.

## Timeline
- 2026-12-18: PR #288 (open) adds `PanelCloseIcon` and moves a run's Run actions menu to the filled `MenuDotsIcon`, with the reasons above (shahafa, [veloworkai/velo#288](https://github.com/veloworkai/velo/pull/288)).
