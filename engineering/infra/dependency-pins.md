---
type: System
title: "Dependency pins: TypeScript 6 in the API, Drizzle on rc.6"
description: When the velo repo is upgraded "to latest", two dependencies are deliberately held back.
tags:
  - dependencies
  - gotcha
  - tooling
  - api
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/pull/296
    title: veloworkai/velo#296
  - resource: https://github.com/veloworkai/velo/pull/263
    title: veloworkai/velo#263
---
When the velo repo is upgraded "to latest", two dependencies are deliberately held back.

- **TypeScript in `@velo/api` stays on 6.** The Nest CLI needs the compiler API that TypeScript 7 dropped, so the API does not move to 7 until the CLI no longer needs it.
- **`drizzle-orm` and `drizzle-kit` stay on `1.0.0-rc.6`.** It is already the newest release. The `1.0.0-rc.5-5935859` that `pnpm outdated` offers is an older build than the rc.6 in use, and npm's `latest` tag is still the 0.x line, so neither is an upgrade. See [api-database-drizzle](/engineering/api/api-database-drizzle.md).

Everything else was moved to its latest release in the same upgrade (pnpm is at 12.30.1).

## Timeline
- 2026-12-06: Upgrade of pnpm and all dependencies to latest merged, with TypeScript (in `@velo/api`) and drizzle-orm/drizzle-kit held back for the reasons above (shahafa, [veloworkai/velo#263](https://github.com/veloworkai/velo/pull/263)).
- 2026-12-19: Second upgrade merged: pnpm 12.26.0 → 12.30.1 and every dependency to latest, with the same two holds. The PR states drizzle's newest release is already rc.6, that `pnpm outdated`'s offer `rc.5-5935859` is older, and that the `latest` tag is still the 0.x line; this replaces the earlier wording that `latest` pointed at an rc.5 build (shahafa, [veloworkai/velo#296](https://github.com/veloworkai/velo/pull/296), merged 2026-12-19).
