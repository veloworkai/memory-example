---
type: System
title: "AuthKit tokens: the audience check is the security boundary"
description: For AuthKit OAuth tokens on Velo's MCP endpoints, the aud (audience) check, not the signature, is the security boundary.
tags:
  - api
  - auth
  - mcp
  - security
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-01
sources:
  - resource: https://github.com/veloworkai/velo/pull/252
    title: veloworkai/velo#252
---
For AuthKit OAuth tokens on Velo's MCP endpoints, the `aud` (audience) check, not the signature, is the security boundary. AuthKit issues tokens for many resources, so a valid signature and issuer only prove the token came from our WorkOS environment. Each endpoint (`/mcp/user`, `/mcp/platform`) therefore needs its own Resource Indicator registered in the WorkOS dashboard; without one, AuthKit silently issues the client id as the audience and the check is void.

Consequences, as documented in `AuthKitTokenVerifier` (introduced for sharing between both endpoints in veloworkai/velo#252, still open on 2026-12-01):
- The resource has no default. If it is unset (`WORKOS_MCP_RESOURCE`, `WORKOS_PLATFORM_MCP_RESOURCE`), that endpoint serves nobody; accepting tokens with the audience check disabled is never an option, since it would admit every token in the environment.
- The resource string must match character for character in three places: the Resource Indicator registered in WorkOS, the `resource` in the RFC 9728 metadata document, and the `aud` the verifier requires. A trailing slash or host difference is the classic silent break.
- Error responses never reveal the JWKS host, expected audience or key state (those go to logs only).
- A 401 carries `WWW-Authenticate: Bearer resource_metadata="…"` (via `AuthKitChallenge` and `McpChallengeFilter`) so an MCP client can start OAuth. `/mcp` (agent containers) must never emit one: there is no browser or OAuth flow there.

See [platform-api-auth](/engineering/api/platform-api-auth.md) and [platform-api](/engineering/api/platform-api.md).

## Timeline
- 2026-12-01: Verifier extracted and shared between `/mcp/user` and `/mcp/platform`; audience-check rationale recorded in code docs (Shahaf Shaked, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252), PR still open).
