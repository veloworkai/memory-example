---
type: System
title: Agent monthly spend limit and how a wake is refused
description: "Every agent can carry a monthly spend limit: agents.monthly_spend_limit_usd, a nullable double precision, in USD per UTC calendar month."
tags:
  - billing
  - architecture
  - agents
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/pull/290
    title: veloworkai/velo#290
  - resource: https://github.com/veloworkai/velo/pull/275
    title: veloworkai/velo#275
  - resource: https://github.com/veloworkai/velo/pull/261
    title: veloworkai/velo#261
  - resource: https://github.com/veloworkai/velo/pull/258
    title: veloworkai/velo#258
---
Every agent can carry a monthly spend limit: `agents.monthly_spend_limit_usd`, a nullable `double precision`, in USD per UTC calendar month. Null means no limit. Spend is the agent's summed `total_cost_usd` (opencode's own estimate) for the month, derived by `AgentSpendService` over its run rows and never stored. Exceeded means at or past the limit (`spentUsd >= limitUsd`). This sits beside the plan's monthly run limit ([plan-resolution](/engineering/billing/plan-resolution.md)); the code for both is under `packages/api/src/tiers/` in veloworkai/velo. Test runs ([eval-runs-excluded-from-reports](/engineering/evals/eval-runs-excluded-from-reports.md)) count toward neither the spend limit nor the plan's run count (per PR #261, open as of 2026-12-05).

**How a wake is refused.** `RunLimitsService.check` asks the plan's run limit first (a spent plan stops every agent, so it is the one to fix first) and then the agent's spend. It runs at dispatch, on retry, on a person's message and in `prepareTurn`. A retry or a message is refused with a 409. A refused wake is recorded by `recordRefusal` as a failed run with `durationMs: 0` and `subtype: 'spend_limit_exceeded'` (the plan's refusal is `quota_exceeded`). Refused rows count toward neither run totals nor spend. The agent stays enabled, the run restarts on its next trigger once the limit allows, and the limit resets at the start of the next UTC month. `isRefusedRunSubtype` and `REFUSED_RUN_SUBTYPES` in `@velo/shared` are the one list of refusal subtypes. The orchestrator, failed-answer attribution and the run timeline all read it.

**Gotcha: a run can go over its limit by at most the query it was in.** The limit is checked before work, never mid-query. `decideQuery` also checks spend after every query (the transcript is drained first, so the sum includes that query). A spent agent's move is handed off to the next wake, `prepareTurn` refuses that wake, and the run fails on that node with its session kept. A spent agent gets no linger waiting for a person's next message.

**Live spend does not count toward the limit.** A running query's spend so far is shown on the run (`live_cost_usd`), but the limit, the between-query check and every report read the totals alone, see [run-live-spend](/engineering/api/run-live-spend.md). A wake that ends with no result folds the live spend into the totals, so a killed container's spend now counts toward the month.

**Where it is set.**
- A builder-authored agent: the builder's Spend limit row (above Web pages), or `monthlySpendLimitUsd` on create and update. Deploy is held while the amount doesn't parse.
- Changing a limit needs the `agents:budget` permission, held by Admins only ([roles-and-permissions](/engineering/api/roles-and-permissions.md)). A Builder's save leaves the limit unchanged, and the builder shows the row read-only.
- System agents are capped too, through Settings: Memory › Collecting (the Librarian, `memory.collectingSpendLimit`), Memory › Dreaming (the Dreamer, `memory.tidySpendLimit`) and Runs › Watch (the Steward, `runs.watchSpendLimit`). These go through the `agent_spend_limit` settings store onto the anchor row's column. Setting a limit on a feature never turned on creates its anchor row, disabled. `PATCH /agents/:id` on a system agent accepts `enabled` and `monthlySpendLimitUsd`. Watch's first turn-on leaves an edited spend limit for Save.
- Read it with the platform API's `get_agent_spend` ([platform-api](/engineering/api/platform-api.md)).

## Timeline
- 2026-12-05: Per-agent monthly spend limit added: the column, the gates, the between-query check, the refusal subtype, Settings rows for the Librarian, Dreamer and Steward, the builder row and `get_agent_spend` (shahafa, [veloworkai/velo#258](https://github.com/veloworkai/velo/pull/258), merged).
- 2026-12-05: Test runs exempted from the spend limit and the plan's run count (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261), open).
- 2026-12-18: Setting spend limits restricted to Admins (`agents:budget`); Builders see the row read-only (nturov-codo-tech, [veloworkai/velo#275](https://github.com/veloworkai/velo/pull/275), merged 2026-12-18).
- 2026-12-19: Live running cost shipped; the spend limit and reports still read the totals only, and a killed container's live spend is folded into the totals when its wake settles (shahafa / Shahaf Shaked, [veloworkai/velo#290](https://github.com/veloworkai/velo/pull/290), merged 2026-12-19).
