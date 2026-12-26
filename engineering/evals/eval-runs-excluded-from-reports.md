---
type: System
title: "Test runs are not the org's work: kept out of reports and limits"
description: "Per PR #261 (merged 2026-12-13), a test run (agent-evals-overview) never counts against the plan's monthly run count (runs_per_month, here or in prepareTurn) or an agent's spend limit (agent-spend-limit). productionInstanceSql() /…"
tags:
  - evals
  - convention
  - billing
generated:
  by: process:velo-librarian
  at: 2026-12-13
sources:
  - resource: https://github.com/veloworkai/velo/pull/261
    title: veloworkai/velo#261
---
Per PR #261 (merged 2026-12-13), a test run ([agent-evals-overview](/engineering/evals/agent-evals-overview.md)) never counts against the plan's monthly run count (`runs_per_month`, here or in `prepareTurn`) or an agent's spend limit ([agent-spend-limit](/engineering/billing/agent-spend-limit.md)). `productionInstanceSql()` / `PRODUCTION_INSTANCE_FILTER` (`shared/modules/db/live-instance.ts`) keep `EVAL` instances out of Overview spend, the Runs tables, agent stats and activity, the Steward's `runs.*`, the resolver's drive pass and proof publishing. Any new report or query over `agent_instances` that reports or routes work should use it, or test runs will show up as the org's work. A test run also refuses a person's message and Retry (409).

## Timeline
- 2026-12-05: Test runs exempted from run and spend limits and filtered out of production reads (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261), open).
- 2026-12-08: Spelled out the filter's location and the full list of reads it covers, and that a test run refuses messages and Retry with 409, from `packages/api/src/evals/CLAUDE.md` at the PR head 08dfa9a (Shahaf Shaked, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261), open).
- 2026-12-13: PR #261 merged, so this exclusion is in effect on main (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261)).
