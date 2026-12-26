---
type: Decision
title: pnpm workspaces for JavaScript repos
description: JavaScript repos use pnpm workspaces. npm and yarn lockfiles are not committed.
tags:
  - tooling
generated:
  by: process:velo-librarian
  at: 2026-07-30
---
JavaScript repos use pnpm workspaces. npm and yarn lockfiles are not committed. CI caches the pnpm store keyed on the lockfile.

See [deploy-pipeline](/engineering/infra/deploy-pipeline.md).

## Timeline
- 2026-07-30: api migrated from yarn to pnpm (Dana K, #eng).
