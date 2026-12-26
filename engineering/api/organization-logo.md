---
type: System
title: Organization logo setting
description: An org sets its logo in Settings › General as a link, never an upload. general.logoUrl is a registry setting, https only (LogoUrlSchema), stored in organization_settings.logo_url through the branding settings store (Drizzle migration…
tags:
  - api
  - settings
  - frontend
generated:
  by: process:velo-librarian
  at: 2026-12-05
sources:
  - resource: https://github.com/veloworkai/velo/pull/257
    title: veloworkai/velo#257
  - resource: https://github.com/veloworkai/velo/pull/241
    title: veloworkai/velo#241
---
An org sets its logo in Settings › General as a link, never an upload. `general.logoUrl` is a registry setting, https only (`LogoUrlSchema`), stored in `organization_settings.logo_url` through the `branding` settings store (Drizzle migration `20261129061706_organization_logo_url` added one nullable column). `GET /me` returns `logoUrl`. The sidebar workspace cell shows the logo in place of Velo's mark, and falls back to the mark if no logo is set or the link fails to load. While `/me` loads the mark is a skeleton, so Velo's mark never flashes first.

The demo reseed keeps the logo. `seedOrg` reads `logo_url` before it wipes the org and writes it into the fresh `organization_settings` row, so a logo set in Settings (for example EY's on the EY demo org) survives the 03:00 UTC reseed and a local `pnpm db:seed`. The rest of that row still resets: run retention to the seed's window and the Steward configuration to unset. The reason given is that a logo is set by a person for real, like a real connection, which the reseed already keeps. See [demo-seed-stories](/engineering/api/demo-seed-stories.md) and [runbook-demo-seed-reseed](/ops/runbook-demo-seed-reseed.md).

## Timeline
- 2026-11-29: Shipped (shahafa, [veloworkai/velo#241](https://github.com/veloworkai/velo/pull/241)).
- 2026-12-05: Demo reseed no longer clears the org's logo; before this, the wipe deleted the whole settings row and the seed wrote one with only run retention, so the logo vanished at every reseed (shahafa, [veloworkai/velo#257](https://github.com/veloworkai/velo/pull/257), merged).
