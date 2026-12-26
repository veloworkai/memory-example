---
type: Decision
title: Keep archived runs listed, reading as archived
description: Archiving a run reclaims its compute and disk, not the record.
tags:
  - runs
  - archive
  - data-table
  - frontend
generated:
  by: process:velo-librarian
  at: 2026-12-20
sources:
  - resource: https://github.com/veloworkai/velo/pull/299
    title: veloworkai/velo#299
  - resource: https://github.com/veloworkai/velo/pull/250
    title: veloworkai/velo#250
  - resource: https://github.com/veloworkai/velo/pull/249
    title: veloworkai/velo#249
---
Archiving a run reclaims its compute and disk, not the record. An archived run therefore stays in the run lists (the Runs page, an agent's runs, and Memory › Runs) and reads as archived through `runPhase`, instead of disappearing. The `runs`, `memoryRuns` and `agentInstanceRuns` data-table scopes no longer filter on `LIVE_INSTANCE_WHERE`. The exception is a run a person has **deleted** (since veloworkai/velo#299): it is archived first and then hidden from those three lists and from `GET /runs/tasks/:id` (404), while still counting in totals and keeping its audit log; see [run-delete](/engineering/api/run-delete.md).

What is still filtered, and what never was:
- The agent card's instance include still filters on `LIVE_INSTANCE_WHERE`, so an old archived failure does not paint the card as errored.
- `GET /runs/tasks/:id` (`getTaskDetail`) and `agentAuditLogs` are unfiltered for an archived run, so its permalink resolves and its connector-call history stays, since archiving does not unmake those calls. (A deleted run's permalink 404s, but its audit log stays.)
- The Overview's `listedRuns` badge reads through the `runs` scope, so it counts archived runs too, and its drill-down opens as many runs as the badge says.

The one place the Runs page hides them: the **Hide completed** toggle hides COMPLETED runs and also archived runs, whatever their status (an archived FAILED or IDLE run used to stay listed). It sends two base rules, `status ne COMPLETED` and `archived eq false`, where `archived` is a computed value on the `runs` table (see [data-table-computed-values](/engineering/api/data-table-computed-values.md)). A status picked in the Status filter turns off both rules, so an Overview drill-down lists what the Overview counted, archived runs included. The toggle's state lives in the `runs-show-completed` cookie (anything but `false` is on).

In the frontend, `RunDetail` no longer takes `onClose` and stays open after Archive, now reading archived. (Delete, by contrast, closes the run.) For how "archived" is decided, see [run-archive-state](/engineering/api/run-archive-state.md).

## Timeline
- 2026-12-01: Archived runs kept in the `runs`, `memoryRuns` and `agentInstanceRuns` lists and shown as archived, with the agent card's instance include still filtered; `RunDetail` stays open after Archive (shahafa, [veloworkai/velo#249](https://github.com/veloworkai/velo/pull/249), merged 2026-12-01).
- 2026-12-01: Hide completed now also hides archived runs, via `status ne COMPLETED` plus `archived eq false`; a status picked in the Status filter still turns both rules off (shahafa, [veloworkai/velo#250](https://github.com/veloworkai/velo/pull/250), merged 2026-12-01).
- 2026-12-20: Deleted runs are now the exception: hidden from the three run lists and 404 on the run's routes, though counted in totals and kept in the audit log (shahafa, [veloworkai/velo#299](https://github.com/veloworkai/velo/pull/299), merged 2026-12-20).
