---
id: keep-archived-runs-listed
title: "Keep archived runs listed, reading as archived"
tags: [runs, archive, data-table, frontend]
updated: 2026-12-01
sources:
  - https://github.com/veloworkai/velo/pull/250
  - https://github.com/veloworkai/velo/pull/249
---
Archiving a run reclaims its compute and disk, not the record. An archived run therefore stays in the run lists (the Runs page, an agent's runs, and Memory › Runs) and reads as archived through `runPhase`, instead of disappearing. The `runs`, `memoryRuns` and `agentInstanceRuns` data-table scopes no longer filter on `LIVE_INSTANCE_WHERE`.

What is still filtered, and what never was:
- The agent card's instance include still filters on `LIVE_INSTANCE_WHERE`, so an old archived failure does not paint the card as errored.
- `GET /runs/tasks/:id` (`getTaskDetail`) and `agentAuditLogs` are unfiltered, so an archived run's permalink resolves and its connector-call history stays, since archiving does not unmake those calls.
- The Overview's `listedRuns` badge reads through the `runs` scope, so it counts archived runs too, and its drill-down opens as many runs as the badge says.

The one place the Runs page hides them: the **Hide completed** toggle hides COMPLETED runs and also archived runs, whatever their status (an archived FAILED or IDLE run used to stay listed). It sends two base rules, `status ne COMPLETED` and `archived eq false`, where `archived` is a computed value on the `runs` table (see [[data-table-computed-values]]). A status picked in the Status filter turns off both rules, so an Overview drill-down lists what the Overview counted, archived runs included. The toggle's state lives in the `runs-show-completed` cookie (anything but `false` is on).

In the frontend, `RunDetail` no longer takes `onClose` and stays open after Archive, now reading archived. For how "archived" is decided, see [[run-archive-state]].

## Timeline
- 2026-12-01: Archived runs kept in the `runs`, `memoryRuns` and `agentInstanceRuns` lists and shown as archived, with the agent card's instance include still filtered; `RunDetail` stays open after Archive (shahafa, [veloworkai/velo#249](https://github.com/veloworkai/velo/pull/249), merged 2026-12-01).
- 2026-12-01: Hide completed now also hides archived runs, via `status ne COMPLETED` plus `archived eq false`; a status picked in the Status filter still turns both rules off (shahafa, [veloworkai/velo#250](https://github.com/veloworkai/velo/pull/250), merged 2026-12-01).
