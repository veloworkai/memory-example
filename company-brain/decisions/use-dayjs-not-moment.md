---
id: use-dayjs-not-moment
title: "Use dayjs, not moment"
tags: [frontend, backend, dependencies]
updated: 2026-11-04
sources:
  - https://github.com/acme/web-app/pull/1878
---
All date handling uses **dayjs** with the `utc` and `timezone` plugins. `moment` is removed from both [[repositories]] and [[repo-api]], and native `Date` arithmetic is not allowed in new code.

Why: moment is in maintenance mode and was 18% of the web bundle. dayjs has the same API surface for what we use. See [[date-handling-safari]] for the Safari parsing gotcha that motivated pinning a single library.

## Timeline
- 2026-11-04: moment removed from web-app; last import replaced (Omer L, PR #1878).
- 2026-10-02: Decision taken in the frontend guild to migrate off moment (Omer L, #frontend).
