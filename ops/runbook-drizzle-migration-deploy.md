---
type: Runbook
title: "Runbook: deploying the Prisma to Drizzle switch (and rolling it back)"
description: Steps for the one-time cutover (see move-api-from-prisma-to-drizzle).
tags:
  - runbook
  - releases
  - database
  - infra
generated:
  by: process:velo-librarian
  at: 2026-11-29
sources:
  - resource: https://github.com/veloworkai/velo/pull/239
    title: veloworkai/velo#239
---
Steps for the one-time cutover (see [move-api-from-prisma-to-drizzle](/decisions/move-api-from-prisma-to-drizzle.md)):
1. Freeze schema changes on `main` until the Drizzle PR merges.
2. Check that prod's newest finished Prisma migration is `20261125120000_agent_created_by_run_triggered_by` and that no row has both `finished_at` and `rolled_back_at` null. If prod is behind, deploy current `main` first.
3. Optionally take an RDS snapshot.
4. Run `tofu plan` (it should show only a new `velo-migrate` revision), then `tofu apply` for `infra/modules/ecs/services.tf`, right before merging.
5. Merge. The migrate task should log `Adopted a Prisma-built database: recorded 20261127000000_baseline as applied`, then `Migrations applied`.

Gotcha: the deploy workflow copies the current `velo-migrate` task definition and swaps only the image, so it keeps the command Terraform set (before the cutover: `prisma:migrate:deploy`, which the new image lacks). Without the apply, the migrate step fails before services restart. After the apply, any other `main` deploy before the merge fails the same way, so merge straight after.

Downtime is optional: the upgrade changes no app tables, it only creates Drizzle's bookkeeping table and one row, and old Prisma tasks keep working during the rolling deploy.

Rollback: point the API and worker services back to their previous task definition revisions. Alternatively revert `services.tf` with `tofu apply` first, then redeploy. Re-running the workflow on an old commit fails at the migrate step, because that command is now `db:migrate:deploy`. General rollback: [runbook-rollback](/ops/runbook-rollback.md).

## Timeline
- 2026-11-29: Created from the PR description (shahafa, [veloworkai/velo#239](https://github.com/veloworkai/velo/pull/239)).
