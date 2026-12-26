---
type: System
title: Run archive state is the pair archived_at + recovered_at
description: Whether a run's instance is archived is a question about two nullable timestamps, and neither alone is the answer.
tags:
  - runs
  - archive
  - database
  - convention
generated:
  by: process:velo-librarian
  at: 2026-12-01
sources:
  - resource: https://github.com/veloworkai/velo/pull/250
    title: veloworkai/velo#250
  - resource: https://github.com/veloworkai/velo/pull/249
    title: veloworkai/velo#249
---
Whether a run's instance is archived is a question about two nullable timestamps, and neither alone is the answer:

| `archived_at` | `recovered_at` | meaning |
| --- | --- | --- |
| null | null | never archived |
| set | null | archived now: reclaimed, still listed, reading archived |
| set | set | recovered: live again, and it was archived once |

`archived_at` is never cleared, which is what makes the third row possible. Reading `archived_at` alone would treat a recovered, running instance as archived: the retention sweep would skip it, its agent card would drop it, and a message to it would be refused.

So the predicate has exactly one spelling in the codebase, all in `shared/modules/db/live-instance.ts`: `LIVE_INSTANCE_WHERE` for queries, `isArchivedInstance` for a row in hand, and `ARCHIVED_INSTANCE_SQL` (its negation, written in plain text) for a data table's computed `archived` value. It is never re-inlined. The UI also greys a run created before its instance's `recovered_at`, since it happened in the instance's previous life. See [keep-archived-runs-listed](/decisions/keep-archived-runs-listed.md) for what the lists do with archived runs, and [data-table-computed-values](/engineering/api/data-table-computed-values.md) for how `archived` is filtered.

## Timeline
- 2026-12-01: PR #249 changed the table's wording from "hidden from the lists" to "still listed, reading archived" and rewrote the rationale for never reading `archived_at` alone (shahafa, [veloworkai/velo#249](https://github.com/veloworkai/velo/pull/249), `docs/run-archive-and-retention.md`).
- 2026-12-01: Added `ARCHIVED_INSTANCE_SQL`, the archive predicate as SQL, because a recovered run keeps its `archived_at` and no single-column filter can say "archived and never recovered"; the `runs` table exposes it as the computed `archived` value (shahafa, [veloworkai/velo#250](https://github.com/veloworkai/velo/pull/250), merged 2026-12-01).
