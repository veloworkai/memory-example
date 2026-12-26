---
type: System
title: Frontend tests always install their own matchMedia stub
description: "The frontend test setup (packages/frontend/app/shared/testing/setup.ts) always replaces window.matchMedia with its own stub, which matches prefers-reduced-motion: reduce and no other query."
tags:
  - frontend
  - testing
  - gotcha
  - graph
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/pull/296
    title: veloworkai/velo#296
---
The frontend test setup (`packages/frontend/app/shared/testing/setup.ts`) always replaces `window.matchMedia` with its own stub, which matches `prefers-reduced-motion: reduce` and no other query. Tests run with reduced motion, so animations settle at once; the graph's engine reads the same preference (see [graph-canvas-zoom](/engineering/web/graph-canvas-zoom.md)).

**Gotcha.** jsdom 31.1 and later ship their own `window.matchMedia`, which matches no reduced motion. The setup used to fill the stub in with `??=`, so it kept jsdom's, the graph animated on `requestAnimationFrame` instead of settling, and 36 graph tests read an unset transform. Assign the stub, do not fill it in.

## Timeline
- 2026-12-19: Setup changed from `??=` to an unconditional assignment during the dependency upgrade that moved jsdom to ^31.3.0 (shahafa, [veloworkai/velo#296](https://github.com/veloworkai/velo/pull/296), merged 2026-12-19).
