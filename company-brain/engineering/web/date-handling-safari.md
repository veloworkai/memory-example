---
id: date-handling-safari
title: "Date parsing differs in Safari"
tags: [frontend, gotcha]
updated: 2026-10-09
---
Safari parses `new Date('2026-10-09 10:00')` (a space instead of `T`) as Invalid Date, while Chrome accepts it. The date picker showed the wrong month in Safari because of this (WEB-412). Always parse with dayjs and an explicit format; see [[use-dayjs-not-moment]].

## Timeline
- 2026-10-09: Root cause of WEB-412 recorded (Velo, PR #1841).
