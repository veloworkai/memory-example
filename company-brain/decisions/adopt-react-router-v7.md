---
id: adopt-react-router-v7
title: "Adopt React Router v7"
tags: [frontend]
updated: 2026-10-13
sources:
  - https://github.com/acme/web-app/pull/1839
---
The web app runs on React Router v7 in framework mode. Data loading lives in route loaders, not in component effects. New routes go under `src/app/routes/`.

Owner: [[omer-l]]. See [[chunk-loading]] for how route-level code splitting interacts with deploys.

## Timeline
- 2026-10-13: Upgrade merged; no user-facing changes (Omer L, PR #1839).
