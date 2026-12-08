---
id: dreamer-curate-phase
title: The Dreamer's fifth phase, Curate, tidies agent memories
tags: [memory, dreamer, agents]
updated: 2026-12-08
sources:
  - https://github.com/veloworkai/velo/pull/266
---
Per PR #266 (open as of 2026-12-08), the Dreamer's maintenance run goes from four phases (Survey, Dig, Reconcile, Publish) to five. The new **Curate** phase runs on the org's tier and tidies the agent memories in `agent-memories/`: it merges duplicates, lets the newer memory win a contradiction, and deletes stale ones. It cannot create a memory or write the `MEMORY.md` index. Health, the Librarian and the memory chat leave the folder alone. See [[agent-memories]]. The design is in `docs/memory-maintenance.md` of the velo repository, updated in the same PR.

## Timeline
- 2026-12-08: Curate added as the Dreamer's fifth phase; `docs/memory-maintenance.md` changed from "Four phases" to "Five phases" (nturov-codo-tech, [veloworkai/velo#266](https://github.com/veloworkai/velo/pull/266), open).
