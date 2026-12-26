---
type: System
title: "Data-table measures: shown-only numeric values per row"
description: GET /tables/:key definitions may carry measures beside the boolean computed values (data-table-computed-values).
tags:
  - api
  - data-table
  - convention
  - memory
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/pull/276
    title: veloworkai/velo#276
---
`GET /tables/:key` definitions may carry `measures` beside the boolean `computed` values ([data-table-computed-values](/engineering/api/data-table-computed-values.md)). A measure is a numeric SQL expression per row, named in plain text like a computed value, for a figure the row's own table does not store. It is typed `number | null` on the generated `<Key>Row`.

Rules:
- **Shown only.** A sort, filter or facet on a measure is a 400, because it is not in `columns`.
- `validateRegistry` refuses a measure name already used by a column, a relation or a computed value.
- The measure runs once per returned row, so keep it an indexed lookup.

First user: `memoryRuns.costUsd`, behind the Cost column of Memory › Activity. The table lists `agent_instances`, but cost is stored per wake in `agent_instance_runs.total_cost_usd`, so the measure is a correlated `sum()` over the wakes, using the `agent_instance_runs_agent_instance_id_idx` index. The column shows the run's estimated cost summed over its wakes (`$0.41`), and a dash (`NoValue`) while no wake has reported a cost: a run still running, or one that failed before reaching the model. Docs: `packages/api/src/data-table/CLAUDE.md` (§ Measures) and `packages/frontend/app/memory/CLAUDE.md`.

## Timeline
- 2026-12-18: Measures added to the data-table registry, and Memory › Activity gained a Cost column between Type and Status (shahafa, [veloworkai/velo#276](https://github.com/veloworkai/velo/pull/276), merged 2026-12-18).
