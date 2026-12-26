---
type: System
title: A live run's cost grows as it works (live_cost_usd, velo_usage)
description: The agent container reports its running query's spend so far as a velo_usage snapshot (a replacement, not a delta) into live_cost_usd / live_model_usage on the run's row in agent_instance_runs, so a live run's cost and tokens grow while…
tags:
  - runs
  - billing
  - agents
  - architecture
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/pull/290
    title: veloworkai/velo#290
---
Shipped in veloworkai/velo#290 (merged 2026-12-19). The agent container reports its running query's spend so far as a `velo_usage` snapshot (a replacement, not a delta) into `live_cost_usd` / `live_model_usage` on the run's row in `agent_instance_runs`, so a live run's cost and tokens grow while it works. (On a subscription org that reports $0, the tokens still grow.) The query's `velo_result` then adds its spend to the totals and clears the live columns. A wake that settles without a `velo_result` folds the live spend into the totals, so a killed container's spend is no longer lost. The display adds the live snapshot to the totals (`spendSoFar`, `foldLiveSpend` in `runner/spend.ts`), but the spend limit and every report still read the totals alone, see [agent-spend-limit](/engineering/billing/agent-spend-limit.md).

**Deploy.** One migration, `20261219064419_run_live_spend_and_stop`, adds four nullable columns to `agent_instance_runs` (the live cost, the live model usage, and the stop stamps of [run-stop](/engineering/api/run-stop.md)). The agent image must be redeployed: with the new API and an old image, cost updates once per query, as before. See [runbook-drizzle-migration-deploy](/ops/runbook-drizzle-migration-deploy.md).

## Timeline
- 2026-12-19: Live running cost shipped together with Stop (shahafa / Shahaf Shaked, [veloworkai/velo#290](https://github.com/veloworkai/velo/pull/290), merged 2026-12-19).
