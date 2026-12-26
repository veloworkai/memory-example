---
type: System
title: Agent card status is dated by the run it speaks of
description: "An agent's card status comes from its instances: running if any instance is RUNNING, else error if any is FAILED (an unresolved failure stays flagged, even when newer runs completed on another instance), else idle."
tags:
  - agents
  - frontend
  - platform-api
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-08
sources:
  - resource: https://github.com/veloworkai/velo/pull/265
    title: veloworkai/velo#265
---
An agent's card status comes from its instances: `running` if any instance is RUNNING, else `error` if any is FAILED (an unresolved failure stays flagged, even when newer runs completed on another instance), else `idle`. A COMPLETED-only agent reads idle ("done, not alarming"). `lastRunId` is the run the status speaks of: the running one, else the failed one, else the latest.

The card's status line and hover are dated by `statusAt`, the time that same run last ran, so a failure reads "Failed 5d ago" and opens that run. `lastRun` is unchanged: still the newest run across all instances, used for the drawer's "Last run" and the `/v1` API. `statusAt` is exposed on the `/v1` agent schema and the shared `Agent` type.

Gotcha this fixed: before, the card dated the status by the newest run, so it showed "Failed 19h ago" when the Runs list had a completed run 19h ago and the failed run 5 days ago.

## Timeline
- 2026-12-08: `aggregateStats` gains `statusAt`; the card's status line and hover use it instead of `lastRun` (nturov-codo-tech, [veloworkai/velo#265](https://github.com/veloworkai/velo/pull/265), merged).
