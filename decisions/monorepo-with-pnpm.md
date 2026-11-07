---
id: monorepo-with-pnpm
title: "pnpm workspaces for JavaScript repos"
tags: [tooling]
updated: 2026-07-30
---
JavaScript repos use pnpm workspaces. npm and yarn lockfiles are not committed. CI caches the pnpm store keyed on the lockfile.

See [[deploy-pipeline]].

## Timeline
- 2026-07-30: api migrated from yarn to pnpm (Dana K, #eng).
