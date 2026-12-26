---
type: Incident
title: "Known issue: ChunkLoadError after deploys"
description: Users with the app open during a deploy hit ChunkLoadError when navigating, because old chunk hashes are gone.
tags:
  - incident
  - frontend
  - known-issue
generated:
  by: process:velo-librarian
  at: 2026-10-16
---
Users with the app open during a deploy hit `ChunkLoadError` when navigating, because old chunk hashes are gone. Tracked in OPS-301; SEV3, no action per occurrence. The fix is in [chunk-loading](/engineering/web/chunk-loading.md).

## Timeline
- 2026-10-16: New Sentry issue WEB-APP-1KD matched to OPS-301 rather than filed again (Velo, #incidents).
- 2026-09-11: First seen after the router upgrade (Omer L, OPS-301).
