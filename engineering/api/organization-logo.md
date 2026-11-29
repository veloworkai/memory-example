---
id: organization-logo
title: "Organization logo setting"
tags: [api, settings, frontend]
updated: 2026-11-29
sources:
  - https://github.com/veloworkai/velo/pull/241
---
An org sets its logo in Settings › General as a link, never an upload. `general.logoUrl` is a registry setting, https only (`LogoUrlSchema`), stored in `organization_settings.logo_url` through the `branding` settings store (Drizzle migration `20261129061706_organization_logo_url` added one nullable column). `GET /me` returns `logoUrl`. The sidebar workspace cell shows the logo in place of Velo's mark, and falls back to the mark if no logo is set or the link fails to load. While `/me` loads the mark is a skeleton, so Velo's mark never flashes first.

## Timeline
- 2026-11-29: Shipped (shahafa, [veloworkai/velo#241](https://github.com/veloworkai/velo/pull/241)).
