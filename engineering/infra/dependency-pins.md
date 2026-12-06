---
id: dependency-pins-typescript-drizzle
title: "Dependency pins: TypeScript 6 in the API, Drizzle on rc.6"
tags: [dependencies, gotcha, tooling, api]
updated: 2026-12-06
sources:
  - https://github.com/veloworkai/velo/pull/263
---
When the velo repo is upgraded "to latest", two dependencies are deliberately held back.

- **TypeScript in `@velo/api` stays on 6.** The Nest CLI needs the compiler API that TypeScript 7 dropped, so the API does not move to 7 until the CLI no longer needs it.
- **`drizzle-orm` and `drizzle-kit` stay on `1.0.0-rc.6`.** Their npm `latest` tag points at `1.0.0-rc.5-…`, which is older than the rc.6 in use, so taking `latest` would be a downgrade. See [[api-database-drizzle]].

Everything else was moved to its latest release in the same upgrade (including pnpm 12.26.0).

## Timeline
- 2026-12-06: Upgrade of pnpm and all dependencies to latest merged, with TypeScript (in `@velo/api`) and drizzle-orm/drizzle-kit held back for the reasons above (shahafa, [veloworkai/velo#263](https://github.com/veloworkai/velo/pull/263)).
