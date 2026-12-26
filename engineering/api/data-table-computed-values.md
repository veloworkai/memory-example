---
type: System
title: "Data-table computed values: filterable with eq/ne only"
description: GET /tables/:key serves any table in DATA_TABLE_REGISTRY.
tags:
  - api
  - data-table
  - convention
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-01
sources:
  - resource: https://github.com/veloworkai/velo/pull/250
    title: veloworkai/velo#250
---
`GET /tables/:key` serves any table in `DATA_TABLE_REGISTRY`. A definition may carry `computed` values: boolean SQL expressions over the table's own row for a fact no column stores. The `runs` table has two: `awaitingMessage` (`AWAITING_MESSAGE_SQL`, an `EXISTS` over the instance's open run row) and `archived` (`ARCHIVED_INSTANCE_SQL`, see [run-archive-state](/engineering/api/run-archive-state.md)).

Rules for every computed value:
- It rides on every returned row under its name, typed `boolean`.
- It is **filterable with `eq`/`ne` only**, as the expression or its negation, so the expression must never be null. Any other operator, a sort or a facet on it is a 400 (it is not in `columns`).
- Only the definition's own computed names resolve (`Object.hasOwn`), so a prototype key such as `constructor` is a 400, not a lookup.
- It names its tables in plain text (`"agent_instances"."id"`) and holds no Drizzle column: Drizzle drops the table from a column rendered inside a one-table select's selection, which would turn a correlated subquery's outer reference into its own column.
- It runs once per returned row, and over every row the `count` scans when a filter names it, so keep it to an indexed lookup.
- It may not share a name with a column or a relation of the table; `validateRegistry` refuses it.

## Timeline
- 2026-12-01: Computed values became filterable with `eq`/`ne` (previously select-only, any filter was a 400) so the Runs page's Hide completed can send `archived eq false` (shahafa, [veloworkai/velo#250](https://github.com/veloworkai/velo/pull/250), merged 2026-12-01).
