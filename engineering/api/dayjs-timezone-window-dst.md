---
type: System
title: "dayjs timezone: subtract before startOf('day') across DST"
description: "Gotcha with dayjs's timezone plugin (see use-dayjs-not-moment): dayjs().tz(tz).startOf('day').subtract(N, 'day') keeps the UTC offset through subtract, so a window that crosses a DST change starts an hour off local midnight."
tags:
  - api
  - dayjs
  - timezone
  - gotcha
  - memory
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/commit/e78764a1ca3cac1e58aab215b87db36fa0583ae7
  - resource: https://github.com/veloworkai/velo/pull/291
    title: veloworkai/velo#291
---
Gotcha with dayjs's `timezone` plugin (see [use-dayjs-not-moment](/decisions/use-dayjs-not-moment.md)): `dayjs().tz(tz).startOf('day').subtract(N, 'day')` keeps the UTC offset through `subtract`, so a window that crosses a DST change starts an hour off local midnight. Step back first, then take the day's start: `dayjs().tz(tz).subtract(N, 'day').startOf('day')`. The Memory events window (`collected-events.service.ts`, 30 days, see [memory-activity-events](/engineering/api/memory-activity-events.md)) had this bug and was fixed in veloworkai/velo#291, with a test for New York across the March change (the window's first day, 19 February, is EST while the run date is EDT). See also [date-handling-safari](/engineering/web/date-handling-safari.md).

## Timeline
- 2026-12-19: Window start fixed to subtract first, then `startOf('day')`, with a New York DST regression test (shahafa / Shahaf Shaked, [veloworkai/velo#291](https://github.com/veloworkai/velo/pull/291), push [e78764a](https://github.com/veloworkai/velo/commit/e78764a1ca3cac1e58aab215b87db36fa0583ae7)).
