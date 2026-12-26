---
type: System
title: Solar icon gotchas (close X size, hollow menu dots)
description: The frontend's icons come from Solar (@solar-icons/react/linear).
tags:
  - frontend
  - icons
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/pull/288
    title: veloworkai/velo#288
---
The frontend's icons come from Solar (`@solar-icons/react/linear`). Two glyphs misread next to their neighbours.

**Close X is drawn a size smaller.** Solar's linear `CloseIcon` spans 14 of its 24 units where most glyphs span 20, so in a row of round buttons it reads small. veloworkai/velo#288 (merged 2026-12-18) added a shared `PanelCloseIcon` (`shared/components/PanelCloseIcon`) that crops the viewBox to 20 units and thins the stroke by the same factor. It is for a panel's close among round buttons: side panels, the Runs detail, the run sheet and the assistant. A lone or small X (a chip's remove, a field's clear) keeps Solar's own `CloseIcon`. The author did not check it in a browser, and its size is one number in `PanelCloseIcon.tsx`.

**Menu dots are hollow rings.** Linear's `MenuDotsIcon` is three hollow rings that look faint. Use the filled one from `@solar-icons/react/bold`. The profile row already does, and #288 does the same for a run's Run actions menu. This is one of the few exceptions to "import icons from `/linear`". Never import from the package root, which is BoldDuotone.

The agent drawer's Start button also moved in #288 to a plain play icon (it was a play inside a circle), to match the pen's size.

## Timeline
- 2026-12-18: PR #288 (open) adds `PanelCloseIcon` and moves a run's Run actions menu to the filled `MenuDotsIcon`, with the reasons above (shahafa, [veloworkai/velo#288](https://github.com/veloworkai/velo/pull/288)).
- 2026-12-18: PR #288 merged into main (19:41 UTC): `PanelCloseIcon`, the filled Run actions dots and the plain play icon on the drawer's Start button are live (shahafa, [veloworkai/velo#288](https://github.com/veloworkai/velo/pull/288)).
