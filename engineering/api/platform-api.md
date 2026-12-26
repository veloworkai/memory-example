---
type: System
title: Platform API (REST, OpenAPI, MCP)
description: Velo's Platform API lets people and scripts outside the app manage their organization's Velo.
tags:
  - api
  - architecture
  - mcp
generated:
  by: process:velo-librarian
  at: 2026-12-05
sources:
  - resource: https://github.com/veloworkai/velo/pull/258
    title: veloworkai/velo#258
  - resource: https://github.com/veloworkai/velo/pull/252
    title: veloworkai/velo#252
---
Velo's Platform API lets people and scripts outside the app manage their organization's Velo. Each operation is declared once with `@PlatformOperation` (code in `packages/api/src/platform-api/` in veloworkai/velo) and served three ways: REST under `/v1/*`, an OpenAPI 3.1 document at `GET /v1/openapi.json` (public), and MCP tools at `/mcp/platform` (stateless streamable HTTP). It was introduced by veloworkai/velo#252, merged into `main` on 2026-12-02 by shahafa. A call with a real API key or OAuth token had not been tried when it merged, because that needs the WorkOS setup in [runbook-enable-platform-api](/ops/runbook-enable-platform-api.md).

There were 24 operations at the merge: agents (list, get, recent activity, create, update including turning on or off, delete, Run now), a read-only catalog (connectors and their tools, a connector's resources, events), runs (list with filters, get, steps, retry, archive, send a message), audit logs (list with filters), Library skills (list, get, create, update, delete), overview (spend and runs) and plan usage. veloworkai/velo#258 then added `get_agent_spend` (`GET /agents/{agentId}/spend`), which returns an agent's estimated spend this UTC month, its limit, and the period's bounds, and 404s an agent outside the caller's org. See [agent-spend-limit](/engineering/billing/agent-spend-limit.md).

Every operation calls the same service the web app's route calls, so the app's rules apply unchanged: a system agent accepts only `enabled` and `monthlySpendLimitUsd` (it was `enabled` only until #258), deleting a skill an agent still uses is refused, a message to an archived run returns 409. `create_agent` and `update_agent` accept `monthlySpendLimitUsd`, null for no limit.

Deliberately not exposed: connecting connectors (needs browser OAuth redirects and secrets, so connectors are read-only here), settings, Memory admin, the Steward and the chat composers. Memory notes stay on `/mcp/user`, which is unchanged. Sign-in and attribution: [platform-api-auth](/engineering/api/platform-api-auth.md). Public reference page: [platform-api-reference-page](/engineering/api/platform-api-reference-page.md). Setup steps: [runbook-enable-platform-api](/ops/runbook-enable-platform-api.md).

## Timeline
- 2026-12-01: Platform API proposed with 24 operations over REST, OpenAPI and `/mcp/platform`; PR still open (Shahaf Shaked, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252)).
- 2026-12-02: PR #252 was merged into `main` (shahafa, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252)). The merged description still lists 24 operations and says a call with a real key or OAuth token was not yet tried.
- 2026-12-05: Added `get_agent_spend`, and `create_agent` / `update_agent` take `monthlySpendLimitUsd`, a system agent included (shahafa, [veloworkai/velo#258](https://github.com/veloworkai/velo/pull/258), merged).
