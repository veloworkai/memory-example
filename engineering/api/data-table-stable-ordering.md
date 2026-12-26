---
type: System
title: Data-table queries always end their order on the row id
description: "GET /tables/:key ends every order on the row's id (orderOf in packages/api/src/data-table/data-table.utils.ts): the caller's sort rules first, then id ascending."
tags:
  - api
  - data-table
  - convention
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/commit/e78764a1ca3cac1e58aab215b87db36fa0583ae7
  - resource: https://github.com/veloworkai/velo/pull/291
    title: veloworkai/velo#291
---
`GET /tables/:key` ends every order on the row's `id` (`orderOf` in `packages/api/src/data-table/data-table.utils.ts`): the caller's sort rules first, then `id` ascending. Rows tied on the sort (for example every audit-log call to one platform) would otherwise come back in any order, so offset paging could repeat or skip a row. Because of this, **every registered table must have an `id`**; `validateRegistry` throws when one does not. Nulls count as the lowest value: a nullable column, or any field of an optional (left-joined) relation, sorts `asc nulls first` / `desc nulls last`; required columns use the bare direction. A field of an optional relation (the audit log's `agent.name`) now sorts as nullable. Related: [data-table-computed-values](/engineering/api/data-table-computed-values.md), [data-table-header-filters](/engineering/web/data-table-header-filters.md), [pagination-conventions](/engineering/api/pagination-conventions.md).

## Timeline
- 2026-12-19: Stable ordering added after the audit log's Platform sort exposed tied rows; a test pages five tied rows across three pages (shahafa / Shahaf Shaked, [veloworkai/velo#291](https://github.com/veloworkai/velo/pull/291), push [e78764a](https://github.com/veloworkai/velo/commit/e78764a1ca3cac1e58aab215b87db36fa0583ae7), merged 2026-12-19).
