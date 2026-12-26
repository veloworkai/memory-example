---
type: System
title: Watch in Settings › Runs (not renamed Run Monitor)
description: Watch keeps its name on screen.
tags:
  - settings
  - runs
  - naming
  - watch
generated:
  by: process:velo-librarian
  at: 2026-11-30
sources:
  - resource: https://github.com/veloworkai/velo/pull/247
    title: veloworkai/velo#247
  - resource: https://github.com/veloworkai/velo/pull/243
    title: veloworkai/velo#243
---
Watch keeps its name on screen. The "Run Monitor" rename proposed in veloworkai/velo#243 was left out on purpose when #247 took that design pass, so do not look for a feature called Run Monitor.

Watch is now a card in Settings › Runs, beside Archive, with a switch. Its setting keys moved from `watch.*` to `runs.watch*`: `runs.watchSchedule`, `runs.watchWaitingAfterDays`, `runs.watchChannel` and `runs.watchModel`. Stored values are unaffected, and `?settings=watch` still opens Runs. Its text says what it follows up on. Watch's schedule is UTC only: see [settings-schedules-utc](/engineering/api/settings-schedules-utc.md).

## Timeline
- 2026-11-29: Proposed renaming Watch to Run Monitor on screen only, as a card inside Runs with one switch (tomer-codo, [veloworkai/velo#243](https://github.com/veloworkai/velo/pull/243)).
- 2026-11-30: Superseded. #243 was closed unmerged. #247 left out the Run Monitor rename, moved Watch into Settings › Runs beside Archive with a switch, and renamed its keys to `runs.watch*` (shahafa, [veloworkai/velo#247](https://github.com/veloworkai/velo/pull/247)).
