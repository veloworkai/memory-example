---
id: deploy-pipeline
title: "Deploy pipeline"
tags: [infra, releases]
updated: 2026-11-29
sources:
  - https://github.com/veloworkai/velo/pull/239
---
GitHub Actions builds images on merge to `main`, pushes them to ECR, and the `release` workflow in [[repo-infra]] rolls ECS services one at a time. Migrations run as a one-off `velo-migrate` task before the API rolls; its command is now `db:migrate:deploy` (Drizzle), not the old Prisma one. The workflow copies the current `velo-migrate` task definition and swaps only the image, so the command comes from Terraform (`infra/modules/ecs/services.tf`). Steps for humans: [[runbook-deploy]]. Drizzle cutover: [[runbook-drizzle-migration-deploy]].

## Timeline
- 2026-10-01: Release workflow now gated on a version tag (Yossi M, #infra).
- 2026-11-29: Migrate task command changed from Prisma's to `db:migrate:deploy` with the Drizzle move (shahafa, [veloworkai/velo#239](https://github.com/veloworkai/velo/pull/239)).
