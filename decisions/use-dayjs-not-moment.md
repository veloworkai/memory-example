---
type: Decision
title: Use dayjs, not moment
description: All date handling uses dayjs with the utc and timezone plugins. moment is removed from both repositories and repo-api, and native Date arithmetic is not allowed in new code.
tags:
  - frontend
  - backend
  - dependencies
generated:
  by: process:velo-librarian
  at: 2026-11-04
sources:
  - resource: https://github.com/acme/web-app/pull/1878
    title: acme/web-app#1878
---
All date handling uses **dayjs** with the `utc` and `timezone` plugins. `moment` is removed from both [repositories](/engineering/repositories.md) and [repo-api](/engineering/api/repo-api.md), and native `Date` arithmetic is not allowed in new code.

Why: moment is in maintenance mode and was 18% of the web bundle. dayjs has the same API surface for what we use. See [date-handling-safari](/engineering/web/date-handling-safari.md) for the Safari parsing gotcha that motivated pinning a single library.

## Timeline
- 2026-11-04: moment removed from web-app; last import replaced (Omer L, PR #1878).
- 2026-10-02: Decision taken in the frontend guild to migrate off moment (Omer L, #frontend).
