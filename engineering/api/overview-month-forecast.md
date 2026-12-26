---
type: System
title: "Overview: the month-end spend forecast (GET /overview `month`)"
description: GET /overview returns a month object, { costUsd, forecastUsd, previousCostUsd }, for the calendar month in the viewer's time zone, whatever date range is picked.
tags:
  - overview
  - api
  - platform-api
  - spend
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/pull/287
    title: veloworkai/velo#287
---
`GET /overview` returns a `month` object, `{ costUsd, forecastUsd, previousCostUsd }`, for the calendar month in the viewer's time zone, **whatever date range is picked**. It uses the same run set and access scope as every other Overview figure (`spendSql`, `monthBounds`), and leaves out refused wakes, runs after now and other orgs' runs. The platform API's Overview schema documents `month`.

**Forecast formula.** `forecastUsd` is this month's spend per day so far (today counted whole) times the number of days in the month, in the manner of AWS's billing summary. The page compares it with `previousCostUsd`, last month's whole spend, as "vs last month".

**Page.** The Overview's Spend cell (labelled **Spend**, it was "Estimated spend"; the bars' tooltip and the footnote still say estimated) shows the forecast at the cell's end, one size smaller, with its change vs last month. `KpiCell` takes an optional `secondary` figure for this. `month.costUsd` is not shown on the page; it is there for API consumers and the forecast's arithmetic.

**Gotcha: the forecast swings early in the month.** On the 1st, one morning's spend is multiplied by 30, so read it with care for the first days.

## Timeline
- 2026-12-18: PR #287 merged into main (19:41 UTC): `month` added to `GET /overview`, the Spend cell shows the month-end forecast and its change vs last month (shahafa / Shahaf Shaked, [veloworkai/velo#287](https://github.com/veloworkai/velo/pull/287)).
