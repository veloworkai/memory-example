---
type: Decision
title: Move the API from Prisma to Drizzle
description: "@velo/api moved from Prisma to Drizzle (drizzle-orm / drizzle-kit 1.0.0-rc.6, node-postgres) so the org doesn't take on Prisma 8."
tags:
  - decision
  - api
  - database
generated:
  by: process:velo-librarian
  at: 2026-11-29
sources:
  - resource: https://github.com/veloworkai/velo/pull/239
    title: veloworkai/velo#239
---
`@velo/api` moved from Prisma to Drizzle (`drizzle-orm` / `drizzle-kit` 1.0.0-rc.6, node-postgres) so the org doesn't take on Prisma 8. Prisma is removed from code, dependencies, Docker images, CI and infra. Details: [api-database-drizzle](/engineering/api/api-database-drizzle.md). Deploy and rollback steps: [runbook-drizzle-migration-deploy](/ops/runbook-drizzle-migration-deploy.md).

## Timeline
- 2026-11-29: Merged; Prisma removed from the API (shahafa, [veloworkai/velo#239](https://github.com/veloworkai/velo/pull/239)).
