---
id: text-with-tooltip
title: "Text cut with an ellipsis shows a tooltip (TextWithTooltip)"
tags: [frontend, tooltip, convention]
updated: 2026-12-18
sources:
  - https://github.com/veloworkai/velo/pull/288
---
Text the frontend cuts with an ellipsis shows the whole text in a tooltip on hover, and only while it is cut. Use the shared `TextWithTooltip` for it. Since veloworkai/velo#288 it renders a `<span>`, so it is valid inside a heading or a paragraph.

Where it is applied: every side panel's title and description; the agent drawer's trigger events, platforms, skills and recent runs; a memory note's path and its linked notes; and the grouped Runs list's agent names. The same PR stopped the agent drawer's long role from spilling out of its header.

For icon sizing in the same panels see [[solar-icon-gotchas]].

## Timeline
- 2026-12-18: PR #288 merged into main (19:41 UTC): `TextWithTooltip` renders a `<span>` and is applied to the places above; the author notes the change was not checked in a browser (shahafa / Shahaf Shaked, [veloworkai/velo#288](https://github.com/veloworkai/velo/pull/288)).
