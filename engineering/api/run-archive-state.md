---
id: run-archive-state
title: "Run archive state is the pair archived_at + recovered_at"
tags: [runs, archive, database, convention]
updated: 2026-12-01
sources:
  - https://github.com/veloworkai/velo/pull/249
---
Whether a run's instance is archived is a question about two nullable timestamps, and neither alone is the answer:

| `archived_at` | `recovered_at` | meaning |
| --- | --- | --- |
| null | null | never archived |
| set | null | archived now: reclaimed, still listed, reading archived |
| set | set | recovered: live again, and it was archived once |

`archived_at` is never cleared, which is what makes the third row possible. Reading `archived_at` alone would treat a recovered, running instance as archived: the retention sweep would skip it, its agent card would drop it, and a message to it would be refused.

So the predicate has exactly one spelling in the codebase: `LIVE_INSTANCE_WHERE` for queries and `isArchivedInstance` for a row in hand. It is never re-inlined. The UI also greys a run created before its instance's `recovered_at`, since it happened in the instance's previous life. See [[keep-archived-runs-listed]] for what the lists do with archived runs.

## Timeline
- 2026-12-01: PR #249 changed the table's wording from "hidden from the lists" to "still listed, reading archived" and rewrote the rationale for never reading `archived_at` alone (shahafa, [veloworkai/velo#249](https://github.com/veloworkai/velo/pull/249), `docs/run-archive-and-retention.md`).
