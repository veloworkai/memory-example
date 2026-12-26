---
type: System
title: Deploy pipeline
description: GitHub Actions builds images on merge to main, pushes them to ECR, and the release workflow in repo-infra rolls ECS services one at a time.
tags:
  - infra
  - releases
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/pull/295
    title: veloworkai/velo#295
  - resource: https://github.com/veloworkai/velo/pull/239
    title: veloworkai/velo#239
---
GitHub Actions builds images on merge to `main`, pushes them to ECR, and the `release` workflow in [repo-infra](/engineering/infra/repo-infra.md) rolls ECS services one at a time. Migrations run as a one-off `velo-migrate` task before the API rolls; its command is now `db:migrate:deploy` (Drizzle), not the old Prisma one. The workflow copies the current `velo-migrate` task definition and swaps only the image, so the command comes from Terraform (`infra/modules/ecs/services.tf`). Steps for humans: [runbook-deploy](/ops/runbook-deploy.md). Drizzle cutover: [runbook-drizzle-migration-deploy](/ops/runbook-drizzle-migration-deploy.md).

**The worker's task definition works the same way.** CI's deploy copies the newest `velo-worker` task definition and swaps only the image, so anything in the task definition itself, such as the container `healthCheck`, comes from Terraform (`infra/`). The worker's health check (see [clone-repos-with-git-child-process](/decisions/clone-repos-with-git-child-process.md)) reads `/tmp/velo-worker-alive`, which the new worker code writes. The order matters: deploy the code that writes the file first, then `tofu plan` / `tofu apply` in `infra/`, then roll the worker with the next API deploy or `update-service --force-new-deployment` on `velo-worker`. If the health check lands before the code that writes the file, ECS restarts the worker every few minutes.

## Timeline
- 2026-10-01: Release workflow now gated on a version tag (Yossi M, #infra).
- 2026-11-29: Migrate task command changed from Prisma's to `db:migrate:deploy` with the Drizzle move (shahafa, [veloworkai/velo#239](https://github.com/veloworkai/velo/pull/239)).
- 2026-12-19: Documented the worker task-definition behaviour and the rollout order for its new health check. #295 was merged and deployed; the `tofu apply` and the worker redeploy were not confirmed done when recorded (shahafa, [veloworkai/velo#295](https://github.com/veloworkai/velo/pull/295), merged 2026-12-19).
