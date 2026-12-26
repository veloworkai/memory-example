---
type: Decision
title: Adopt React Router v7
description: The web app runs on React Router v7 in framework mode.
tags:
  - frontend
generated:
  by: process:velo-librarian
  at: 2026-10-13
sources:
  - resource: https://github.com/acme/web-app/pull/1839
    title: acme/web-app#1839
---
The web app runs on React Router v7 in framework mode. Data loading lives in route loaders, not in component effects. New routes go under `src/app/routes/`.

Owner: [omer-l](/people/omer-l.md). See [chunk-loading](/engineering/web/chunk-loading.md) for how route-level code splitting interacts with deploys.

## Timeline
- 2026-10-13: Upgrade merged; no user-facing changes (Omer L, PR #1839).
