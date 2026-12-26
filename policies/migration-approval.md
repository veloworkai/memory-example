---
type: Policy
title: Database migration approval
description: A migration must be reversible or idempotent, and must not drop a column in the same release that stops writing it. yossi-m approves every migration PR.
tags:
  - policy
  - database
generated:
  by: process:velo-librarian
  at: 2026-10-28
---
A migration must be reversible or idempotent, and must not drop a column in the same release that stops writing it. [yossi-m](/people/yossi-m.md) approves every migration PR.

## Timeline
- 2026-10-28: Same-release drop rule added (Yossi M, PR #934).
