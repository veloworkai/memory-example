---
type: System
title: "Demo seed: one failed Standup Digest a month, on a weekday"
description: The demo seed (packages/api/src/demo-seed/seed/scenarios-standup.ts) schedules one Standup Digest per weekday and fails exactly one a month, so the Overview's "Needs attention" card has a failed run to show.
tags:
  - demo-seed
  - overview
  - gotcha
  - testing
generated:
  by: process:velo-librarian
  at: 2026-12-01
sources:
  - resource: https://github.com/veloworkai/velo/pull/251
    title: veloworkai/velo#251
---
The demo seed (`packages/api/src/demo-seed/seed/scenarios-standup.ts`) schedules one Standup Digest per weekday and fails exactly one a month, so the Overview's "Needs attention" card has a failed run to show. The failure falls on the first weekday occurrence from `FAILS_DAYS_AGO = 9` days into each 30-day stretch. It was once pinned to the exact day `daysAgo % 30 === 9`; that day is a weekend some days of the week, when no digest runs, so the failure vanished from the list. A seed test (`seed-org.test.ts`) now seeds on each of 7 weekdays and asserts one failed digest per month, the latest within the last 30 days.

With this fix, Needs attention lists 8 runs for the last 30 days in the demo seed (up from 5), including WEB-435 (a Ticket to PR run waiting 9 days for review) and a Hooli support thread waiting 6 days on the customer.

## Timeline
- 2026-12-01: Failed digest moved from a fixed day to the first weekday from 9 days back in each 30-day stretch; seed test added; Needs attention now lists 8 runs (shahafa, [veloworkai/velo#251](https://github.com/veloworkai/velo/pull/251), merged 2026-12-01).
