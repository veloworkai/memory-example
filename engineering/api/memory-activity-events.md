---
type: System
title: "Memory Activity: the collected-events chart and a run's Events column"
description: "The Memory Activity page charts what collecting received over the last 30 days: one bar per day in the viewer's time zone, stacked by platform."
tags:
  - memory
  - librarian
  - events
  - api
  - frontend
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/pull/291
    title: veloworkai/velo#291
---
Shipped in veloworkai/velo#291 (merged 2026-12-19). The Memory Activity page charts what collecting received over the last 30 days: one bar per day in the **viewer's** time zone, stacked by platform. Five platforms get the data colours and the rest fold into one "Other" (`foldSeries` in `shared/components/charts`, shared with the Overview's chart). The title carries the window's total and the tooltip names each day's platforms. Data: `GET /memory/events?tz=` (400 "Unknown time zone" for an invalid zone, through the API's single `isValidTimeZone` helper). The window starts at the first day's local midnight, see [dayjs-timezone-window-dst](/engineering/api/dayjs-timezone-window-dst.md).

A collecting run's row has an Events (i), shown on row hover, that lists the events the run took by platform and event, with counts; it loads only when opened. Data: `GET /memory/runs/:id/events`, which answers an empty list for a dreaming run or another org's id. The row drawer and its `memory-run-details` flag were removed. Related: [memory-collecting-skips-bots](/engineering/api/memory-collecting-skips-bots.md), [dreamer-curate-phase](/engineering/api/dreamer-curate-phase.md).

## Timeline
- 2026-12-19: Events chart and the Events column shipped; the row drawer was removed (shahafa / Shahaf Shaked, [veloworkai/velo#291](https://github.com/veloworkai/velo/pull/291), merged 2026-12-19).
