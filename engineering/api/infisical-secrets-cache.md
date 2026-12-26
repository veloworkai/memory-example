---
type: System
title: Infisical secrets cache is per process
description: Infisical secrets are cached per process for 5 minutes (SECRETS_CACHE_TTL), with in-flight fetch dedup.
tags:
  - engineering
  - api
  - infisical
  - secrets
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-11-30
sources:
  - resource: https://github.com/veloworkai/velo/pull/247
    title: veloworkai/velo#247
  - resource: https://github.com/veloworkai/velo/pull/246
    title: veloworkai/velo#246
---
Infisical secrets are cached per process for 5 minutes (`SECRETS_CACHE_TTL`), with in-flight fetch dedup. A write (for example `setOrganizationSecrets`) invalidates only the writing process's cache, so another process (the worker, another api replica) can serve a stale or empty map for up to the TTL.

This matters because Settings writes credentials from the api while runs resolve them in the worker. The consequences:
- A newly saved token is not seen, and runs fail with "No inference credentials". In prod, a token saved at 16:20:35 still failed at 16:20:42, and the worker kept serving its cached empty map until about 16:24.
- A replaced or removed token keeps being used by launched runs for up to 5 minutes.

A read that must see a write made in another process passes `{ fresh: true }` to `resolveOrganizationSecrets`. See [read-agent-credentials-fresh](/decisions/read-agent-credentials-fresh.md). Connector secrets are read in the api process, which invalidates its own cache on write, so they are not affected. Reads of a never-written path (Infisical 404 "folder not found") return an empty map, not an error.

Local dev: on 2026-11-30 shahafa reported that Memory's pages fail to load on a local setup because the dev Infisical rejects the API's credentials. This is a single report, so treat it as a known local-dev limitation rather than a confirmed cause.

## Timeline
- 2026-11-30: Documented the per-process cache gotcha after a prod incident: a Tally run failed with "No inference credentials" at 16:19:11 and the worker cached the empty map, a Claude token was saved at 16:20:35, and the run at 16:20:42 still failed (nturov-codo-tech, [veloworkai/velo#246](https://github.com/veloworkai/velo/pull/246)).
- 2026-11-30: Noted that Memory's pages could not be checked locally because the dev Infisical rejects the API's credentials (shahafa, [veloworkai/velo#247](https://github.com/veloworkai/velo/pull/247), Testing section).
