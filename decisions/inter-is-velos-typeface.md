---
id: inter-is-velos-typeface
title: "Inter is Velo's typeface; the overused-font design check is ignored for it"
tags: [frontend, design, convention]
updated: 2026-12-01
sources:
  - https://github.com/veloworkai/velo/commit/92dc0fb7d8328ca08fd19b96e30c8f854e9a215b
  - https://github.com/veloworkai/velo/pull/252
---
Velo's design system uses Inter for all text: `packages/frontend/CLAUDE.md` sets it, and `root.tsx` only loads it. The design hook (impeccable) flags Inter with an `overused-font` finding, so that finding is ignored for the value `inter` in `.impeccable/config.json` (`detector.ignoreValues`), with the reason recorded there. This is a deliberate choice, not a lint oversight; do not swap the font to silence the check. See also [[design-system]].

## Timeline
- 2026-12-01: Ignore rule for `overused-font` / `inter` added (Shahaf Shaked, [commit 92dc0fb](https://github.com/veloworkai/velo/commit/92dc0fb7d8328ca08fd19b96e30c8f854e9a215b), [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252), PR still open).
