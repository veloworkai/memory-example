---
id: keep-archived-runs-listed
title: "Keep archived runs listed, reading as archived"
tags: [runs, archive, data-table, frontend]
updated: 2026-12-01
sources:
  - https://github.com/veloworkai/velo/pull/249
---
Archiving a run reclaims its compute and disk, not the record. An archived run therefore stays in the run lists (the Runs page, an agent's runs, and Memory › Runs) and reads as archived through `runPhase`, instead of disappearing. The `runs`, `memoryRuns` and `agentInstanceRuns` data-table scopes no longer filter on `LIVE_INSTANCE_WHERE`.

What is still filtered, and what never was:
- The agent card's instance include still filters on `LIVE_INSTANCE_WHERE`, so an old archived failure does not paint the card as errored.
- `GET /runs/tasks/:id` (`getTaskDetail`) and `agentAuditLogs` are unfiltered, so an archived run's permalink resolves and its connector-call history stays, since archiving does not unmake those calls.
- The Overview's `listedRuns` badge reads through the `runs` scope, so it counts archived runs too, and its drill-down opens as many runs as the badge says.

In the frontend, `RunDetail` no longer takes `onClose` and stays open after Archive, now reading archived. For how "archived" is decided, see [[run-archive-state]].

## Timeline
- 2026-12-01: Archived runs kept in the `runs`, `memoryRuns` and `agentInstanceRuns` lists and shown as archived, with the agent card's instance include still filtered; `RunDetail` stays open after Archive (shahafa, [veloworkai/velo#249](https://github.com/veloworkai/velo/pull/249), merged 2026-12-01).
