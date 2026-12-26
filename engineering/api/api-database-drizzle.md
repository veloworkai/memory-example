---
type: System
title: API database layer (Drizzle)
description: "Schema: one file per domain in packages/api/src/shared/modules/db/schema/, plus relations.ts."
tags:
  - api
  - database
  - drizzle
  - testing
generated:
  by: process:velo-librarian
  at: 2026-12-03
sources:
  - resource: https://github.com/veloworkai/velo/pull/254
    title: veloworkai/velo#254
  - resource: https://github.com/veloworkai/velo/pull/247
    title: veloworkai/velo#247
  - resource: https://github.com/veloworkai/velo/pull/239
    title: veloworkai/velo#239
---
Schema: one file per domain in `packages/api/src/shared/modules/db/schema/`, plus `relations.ts`. It is identical to the former Prisma-built database. The 57 Prisma migrations are squashed into one baseline, `packages/api/drizzle/20261127000000_baseline`, which also seeds the `connectors` and `org_tiers` catalogues.

Upgrading an existing database: `db:migrate:deploy` (`migrate.main.ts`) adopts a Prisma-built database only if it is at `20261125120000_agent_created_by_run_triggered_by` with no failed migration. It records the baseline as applied without running it and logs `Adopted a Prisma-built database: recorded 20261127000000_baseline as applied`. A database short of that is refused. On-prem installs must be on the last Prisma release first (`docs/infrastructure-on-prem.md`); on-prem runs Postgres 16.

Creating a migration: `pnpm --filter @velo/api db:migrate:create --name <name>`, or `--custom --name <name>` for a hand-written one. Gotcha: do not put `--` before the arguments. With the pnpm in use, the `--` reaches drizzle-kit, which refuses it. Data seeds are hand-written and must be idempotent, because the catalogue is seeded by every migration run. Example: `20261130194529_arena_connector` adds Arena (id `arena`, category `plm`) with `marketplace_status` `COMING_SOON` using `ON CONFLICT (id) DO NOTHING`, so a row someone already has keeps its own name and status.

Gotcha: snapshot heads can fork. When two migrations branch off the same snapshot on main (`arena_connector` and `agent_session_id` both branched off `92c6a8e6`), the next migration's `snapshot.json` must list both in `prevIds` to merge them. Veloworkai/velo#254 does this for `20261202184830_coming_soon_connectors` (open and not merged when recorded). For the catalogue it seeds, see [connector-catalog](/engineering/web/connector-catalog.md).

Behaviours to know: dates passed into raw SQL are always sent as UTC. A dropped idle database connection is logged and replaced instead of crashing the process. A tool that returns `null` gets an audit row with a JSON `null` result. The runs-table text filter treats `%`, `_` and `\` literally. An update or delete on a missing row still fails, but in a few race-only paths that is now a 404 or quiet success instead of a 500. The demo reseed 120 s timeout is per statement, not per transaction, because Postgres 16 has no whole-transaction timeout. The API image no longer installs `openssl`.

Tests run against a real Postgres, not mocks: PGlite in process by default, emptied between tests. With `TEST_DATABASE_URL` set, the same suite runs on a real server through the production driver.

Why: [move-api-from-prisma-to-drizzle](/decisions/move-api-from-prisma-to-drizzle.md).

## Timeline
- 2026-11-29: Created from the PR description (shahafa, [veloworkai/velo#239](https://github.com/veloworkai/velo/pull/239)).
- 2026-11-30: Documented that `db:migrate:create` takes no `--` before its arguments (the root and API docs were corrected), and added the idempotent Arena catalogue seed as the example of a data-seed migration (shahafa, [veloworkai/velo#247](https://github.com/veloworkai/velo/pull/247)).
- 2026-12-03: Added the forked-snapshot-heads gotcha: a merging migration lists both heads in `prevIds` (tomer-codo, [veloworkai/velo#254](https://github.com/veloworkai/velo/pull/254)).
