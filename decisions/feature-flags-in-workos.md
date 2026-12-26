---
type: Decision
title: Feature flags live in WorkOS
description: Per-organization feature flags are WorkOS feature flags, read from the session token.
tags:
  - process
  - frontend
  - backend
generated:
  by: process:velo-librarian
  at: 2026-09-15
---
Per-organization feature flags are WorkOS feature flags, read from the session token. There is no second flag system. A flag is removed within two releases of reaching 100%.

## Timeline
- 2026-09-15: LaunchDarkly contract not renewed; flags moved to WorkOS (Maya R, #eng).
