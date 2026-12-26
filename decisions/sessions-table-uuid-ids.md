---
type: Decision
title: Sessions table moves to uuid ids
description: The sessions table moves from serial ids to uuid v7.
tags:
  - database
  - auth
generated:
  by: process:velo-librarian
  at: 2026-10-28
sources:
  - resource: https://github.com/acme/api/pull/934
    title: acme/api#934
---
The `sessions` table moves from serial ids to uuid v7. The migration is split into two releases: backfill and dual-write first, drop the old column in the next release. A single-release drop was rejected in review because it breaks rollback.

Follows [migration-approval](/policies/migration-approval.md). Owner: [yossi-m](/people/yossi-m.md).

## Timeline
- 2026-10-28: Split into two releases after review flagged the same-release drop (Yossi M, PR #934).
