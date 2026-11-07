---
id: migration-approval
title: "Database migration approval"
tags: [policy, database]
updated: 2026-10-28
---
A migration must be reversible or idempotent, and must not drop a column in the same release that stops writing it. [[yossi-m]] approves every migration PR.

## Timeline
- 2026-10-28: Same-release drop rule added (Yossi M, PR #934).
