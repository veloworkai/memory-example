---
type: System
title: "DataTable: select and facet filters live in the column header"
description: Since veloworkai/velo#291 (merged 2026-12-19), every DataTable puts its select and facet filters in the column header as a funnel icon, shown on hover and always while a filter is set (with the count of selected values).
tags:
  - frontend
  - data-table
  - convention
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/pull/291
    title: veloworkai/velo#291
---
Since veloworkai/velo#291 (merged 2026-12-19), every DataTable puts its `select` and `facet` filters in the column header as a funnel icon, shown on hover and always while a filter is set (with the count of selected values). The filter bar above the table keeps only text and date filters and draws nothing when a table has none. An unsorted column shows its sort arrows only on hover, and the arrows never shrink. A table that fills its page keeps a two-row minimum and scrolls its rows, not the page; "No results" is centred in the rows' space. The Audit Log lost its Instance filter and gained a Platform column (logo and name, filterable and sortable); its Agent column sorts by the agent's name. API side: [data-table-stable-ordering](/engineering/api/data-table-stable-ordering.md), [data-table-computed-values](/engineering/api/data-table-computed-values.md).

## Timeline
- 2026-12-19: Header filters, hover sort arrows and the filling-table layout applied to every table (shahafa / Shahaf Shaked, [veloworkai/velo#291](https://github.com/veloworkai/velo/pull/291), merged 2026-12-19).
