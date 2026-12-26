---
type: System
title: Date parsing differs in Safari
description: Safari parses new Date('2026-10-09 10:00') (a space instead of T) as Invalid Date, while Chrome accepts it.
tags:
  - frontend
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-10-09
---
Safari parses `new Date('2026-10-09 10:00')` (a space instead of `T`) as Invalid Date, while Chrome accepts it. The date picker showed the wrong month in Safari because of this (WEB-412). Always parse with dayjs and an explicit format; see [use-dayjs-not-moment](/decisions/use-dayjs-not-moment.md).

## Timeline
- 2026-10-09: Root cause of WEB-412 recorded (Velo, PR #1841).
