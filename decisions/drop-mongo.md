---
type: Decision
title: Postgres is the only primary database
description: All product data lives in Postgres.
tags:
  - database
  - architecture
generated:
  by: process:velo-librarian
  at: 2026-08-19
---
All product data lives in Postgres. The last MongoDB collection (activity feed) was migrated in August 2026 and the cluster is decommissioned. New features do not introduce a second primary store; a cache or queue is fine.

See [postgres-connection-limits](/engineering/infra/postgres-connection-limits.md) and [environments](/engineering/infra/environments.md).

## Timeline
- 2026-08-19: Mongo cluster decommissioned after the activity feed migration (Yossi M, #infra).
- 2025-11-03: Decision to consolidate on Postgres (Maya R, architecture review).
