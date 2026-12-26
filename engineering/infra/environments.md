---
type: System
title: Environments
description: "Three environments: dev (per-developer, local Docker), staging (auto-deploys main), production (Tuesday train, weekly-release-train)."
tags:
  - infra
generated:
  by: process:velo-librarian
  at: 2026-12-01
sources:
  - resource: https://github.com/veloworkai/velo/pull/248
    title: veloworkai/velo#248
---
Three environments: **dev** (per-developer, local Docker), **staging** (auto-deploys `main`), **production** (Tuesday train, [weekly-release-train](/decisions/weekly-release-train.md)). Staging uses anonymized production data refreshed weekly. Owner: [yossi-m](/people/yossi-m.md). A developer can run several local dev checkouts side by side, each on its own ports with its own Postgres and Temporal: see [dev-worktree-stacks](/engineering/infra/dev-worktree-stacks.md) (proposed in PR #248, not yet merged when written).

## Timeline
- 2026-09-22: Staging data refresh moved to weekly (Yossi M, #infra).
- 2026-12-01: Added a pointer to the side-by-side dev worktree stacks described in PR #248 (Nikita Turov, [veloworkai/velo#248](https://github.com/veloworkai/velo/pull/248)).
