---
type: System
title: Route chunks and deploys
description: Each route is its own chunk (adopt-react-router-v7).
tags:
  - frontend
  - deploys
generated:
  by: process:velo-librarian
  at: 2026-10-16
---
Each route is its own chunk ([adopt-react-router-v7](/decisions/adopt-react-router-v7.md)). After a deploy the old chunk files are deleted, so a long-open tab fails to load the next route. The planned fix keeps the previous release's assets for 24 hours and reloads the page on a chunk error. Tracked as a known issue: [incident-2026-09-chunk-load-errors](/ops/incident-2026-09-chunk-load-errors.md).

## Timeline
- 2026-10-16: Fix approach agreed (Omer L, OPS-301).
