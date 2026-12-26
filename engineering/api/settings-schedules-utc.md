---
type: System
title: Settings schedules are UTC only
description: Schedule settings (runs.watchSchedule, memory.tidySchedule) are ScheduleSchema values, and the API refuses any timezone but UTC.
tags:
  - engineering
  - api
  - settings
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-11-30
sources:
  - resource: https://github.com/veloworkai/velo/pull/247
    title: veloworkai/velo#247
---
Schedule settings (`runs.watchSchedule`, `memory.tidySchedule`) are `ScheduleSchema` values, and the API refuses any timezone but UTC. The workspace has no timezone of its own, so the frontend edits every schedule in the viewer's browser zone and sends UTC back. As a result a schedule's local hour shifts by one across a daylight-saving change. See [run-monitor](/engineering/web/run-monitor.md) for Watch's settings.

## Timeline
- 2026-11-30: Recorded in the settings module docs, with the Watch schedule key renamed from `watch.schedule` to `runs.watchSchedule` (shahafa, [veloworkai/velo#247](https://github.com/veloworkai/velo/pull/247)). The behaviour itself predates this PR.
