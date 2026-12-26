---
type: Decision
title: Read agent credentials past the secrets cache
description: Agent inference credentials are read fresh, past the Infisical cache, on every wake.
tags:
  - decision
  - api
  - worker
  - infisical
  - secrets
generated:
  by: process:velo-librarian
  at: 2026-11-30
sources:
  - resource: https://github.com/veloworkai/velo/pull/246
    title: veloworkai/velo#246
---
Agent inference credentials are read fresh, past the Infisical cache, on every wake. `InfisicalService.resolveOrganizationSecrets(scope, { fresh: true })` reads past the cache and refreshes it with what it found. It never joins a fetch already in flight, because that fetch may have started before the write. `SettingsService.resolveAgentAuthEnv` reads the Anthropic and Bedrock secrets this way.

Reason: Settings writes from the api, runs resolve credentials in the worker, and a write invalidates only the writer's cache. See [infisical-secrets-cache](/engineering/api/infisical-secrets-cache.md). The cost is one or two Infisical reads per wake, which was judged noise next to launching a container.

Convention: a read that must see a write made in another process passes `{ fresh: true }`. Other cached reads are unchanged, and connector secrets stay cached because they are read in the api process. The change shipped to `main`, and the Infisical sections of `packages/api/CLAUDE.md` and `runner/CLAUDE.md` document it.

## Timeline
- 2026-11-30: Decided and shipped: agent credentials are read fresh in `resolveAgentAuthEnv`, merged to main at 16:35:54Z (nturov-codo-tech, [veloworkai/velo#246](https://github.com/veloworkai/velo/pull/246)).
