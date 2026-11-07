---
id: sessions-table-uuid-ids
title: "Sessions table moves to uuid ids"
tags: [database, auth]
updated: 2026-10-28
sources:
  - https://github.com/acme/api/pull/934
---
The `sessions` table moves from serial ids to uuid v7. The migration is split into two releases: backfill and dual-write first, drop the old column in the next release. A single-release drop was rejected in review because it breaks rollback.

Follows [[migration-approval]]. Owner: [[yossi-m]].

## Timeline
- 2026-10-28: Split into two releases after review flagged the same-release drop (Yossi M, PR #934).
