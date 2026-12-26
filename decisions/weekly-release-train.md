---
type: Decision
title: Weekly release train on Tuesdays
description: Production releases ship every Tuesday at 10:00 UTC from main.
tags:
  - process
  - releases
generated:
  by: process:velo-librarian
  at: 2026-10-01
---
Production releases ship every Tuesday at 10:00 UTC from `main`. Hotfixes may ship any day with an on-call approver. No releases during a [deploy-freeze](/policies/deploy-freeze.md).

Steps: [runbook-deploy](/ops/runbook-deploy.md). Rollback: [runbook-rollback](/ops/runbook-rollback.md).

## Timeline
- 2026-10-01: Moved from Thursday to Tuesday to keep Fridays quiet (Maya R, #eng).
