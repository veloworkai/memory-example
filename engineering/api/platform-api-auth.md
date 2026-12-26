---
type: System
title: Platform API sign-in and attribution
description: "The Platform API (platform-api, shipped in veloworkai/velo#252, merged 2026-12-02) takes Authorization: Bearer with one of two credentials: a WorkOS API key (created in Settings › API keys; WorkOS validates it and Velo stores nothing…"
tags:
  - api
  - auth
  - mcp
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/pull/275
    title: veloworkai/velo#275
  - resource: https://github.com/veloworkai/velo/pull/252
    title: veloworkai/velo#252
---
The Platform API ([platform-api](/engineering/api/platform-api.md), shipped in veloworkai/velo#252, merged 2026-12-02) takes `Authorization: Bearer` with one of two credentials: a WorkOS API key (created in Settings › API keys; WorkOS validates it and Velo stores nothing about a key), or an AuthKit OAuth token issued for `/mcp/platform`'s own Resource Indicator. The bearer's form picks the check: a JWT goes only to AuthKit, anything else goes only to WorkOS API Keys, and neither falls back to the other. A `/mcp/user` token is refused on `/mcp/platform` and the other way round. Since veloworkai/velo#275 every operation declares a permission, checked on REST and MCP, and the caller needs it: the caller's role or key permissions decide what it may do ([roles-and-permissions](/engineering/api/roles-and-permissions.md)). Before that, any org member could use every operation, as in the web app.

This is a deliberate exception to the rule in `packages/api/CLAUDE.md` to keep two separate guards (agent JWT on `/mcp`, `WorkOsMcpGuard` on `/mcp/user`) because one guard branching on token shape risks principal confusion. The platform guard (`PlatformAuthGuard`) takes two credentials because both are people-or-org principals with the same reach, and no Velo-minted token passes (the agent JWT is HS256 with Velo's secret and is refused by algorithm and key).

Gotchas:
- A valid API key is cached 60 seconds per replica (keyed by its SHA-256; invalid keys are never cached; a burst of requests with one key asks WorkOS once). A revoked key can keep working for up to a minute.
- If WorkOS cannot be reached the API answers 503, not 401, so an outage is not read as a bad key.
- If `WORKOS_API_KEY` is unset on the API, every API key is refused.

Attribution: an organization-owned key has no person behind it, so `userId` is null and `createdBy` / a Run now's `triggeredBy` are left unset. A skill's `updatedBy` and a run message's `senderId` record `api_key:<id>`, and the message shows as `<key name> (API key)`. A user-owned key acts as its owner in the owner's organization. Rate limiting buckets by the raw bearer ([rate-limiting](/engineering/api/rate-limiting.md)). Why the audience check matters: [authkit-audience-check](/engineering/api/authkit-audience-check.md).

## Timeline
- 2026-12-01: Sign-in design, 60s key cache, 503-on-WorkOS-outage and attribution rules described in the PR (Shahaf Shaked, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252), PR still open).
- 2026-12-02: PR #252 was merged into `main` with the two-credential sign-in, the 60s cache, 503 on WorkOS outage and `api_key:<id>` attribution as described (shahafa, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252)).
- 2026-12-18: Superseded "any org member can use every operation": each operation now declares a permission, resolved per caller (OAuth via WorkOS membership, org key by its own permissions, user key by key ∩ owner) (nturov-codo-tech, [veloworkai/velo#275](https://github.com/veloworkai/velo/pull/275), merged 2026-12-18).
