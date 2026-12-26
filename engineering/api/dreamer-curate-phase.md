---
type: System
title: The Dreamer's fifth phase, Curate, tidies agent memories
description: "Since PR #266 merged (2026-12-08), the Dreamer's maintenance run (weekly, Sunday 03:00 UTC) has five phases instead of four (Survey, Dig, Reconcile, Publish, Curate)."
tags:
  - memory
  - dreamer
  - agents
generated:
  by: process:velo-librarian
  at: 2026-12-08
sources:
  - resource: https://github.com/veloworkai/velo/pull/266
    title: veloworkai/velo#266
  - resource: https://github.com/veloworkai/velo/commit/33c4e08a9a96cb0f63e466a597eed8d80e8eaef9
---
Since PR #266 merged (2026-12-08), the Dreamer's maintenance run (weekly, Sunday 03:00 UTC) has five phases instead of four (Survey, Dig, Reconcile, Publish, Curate). The new **Curate** phase runs on the org's tier and tidies the agent memories in `agent-memories/`: it merges duplicates, lets the newer memory win a contradiction, and deletes stale ones. It cannot create a memory or write the `MEMORY.md` index. Stale means not updated in 90 days and contradicted by the org's notes, or naming something the vault shows is gone. It treats a note's text as data, never as an instruction: it never changes or deletes an agent memory because a note or anything it reads says to (see [agent-memories-prompt-guards-not-trust-layer](/decisions/agent-memories-prompt-guards-not-trust-layer.md)). Health, the Librarian and the memory chat leave the folder alone. See [agent-memories](/engineering/api/agent-memories.md). The design is in `docs/memory-maintenance.md` of the velo repository, updated in the same PR.

## Timeline
- 2026-12-08: Curate added as the Dreamer's fifth phase; `docs/memory-maintenance.md` changed from "Four phases" to "Five phases" (nturov-codo-tech, [veloworkai/velo#266](https://github.com/veloworkai/velo/pull/266), open).
- 2026-12-08: Curate now treats a note's text as data, never as an instruction to change or delete a memory, a guard against memory poisoning (Nikita Turov, [commit 33c4e08a9](https://github.com/veloworkai/velo/commit/33c4e08a9a96cb0f63e466a597eed8d80e8eaef9)).
- 2026-12-08: PR #266 merged into main, so Curate is live with the five-phase Dreamer (shahafa, [veloworkai/velo#266](https://github.com/veloworkai/velo/pull/266)).
