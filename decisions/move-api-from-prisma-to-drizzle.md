---
id: move-api-from-prisma-to-drizzle
title: "Move the API from Prisma to Drizzle"
tags: [decision, api, database]
updated: 2026-11-29
sources:
  - https://github.com/veloworkai/velo/pull/239
---
`@velo/api` moved from Prisma to Drizzle (`drizzle-orm` / `drizzle-kit` 1.0.0-rc.6, node-postgres) so the org doesn't take on Prisma 8. Prisma is removed from code, dependencies, Docker images, CI and infra. Details: [[api-database-drizzle]]. Deploy and rollback steps: [[runbook-drizzle-migration-deploy]].

## Timeline
- 2026-11-29: Merged; Prisma removed from the API (shahafa, [veloworkai/velo#239](https://github.com/veloworkai/velo/pull/239)).
