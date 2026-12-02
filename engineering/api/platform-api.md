---
id: platform-api
title: "Platform API (REST, OpenAPI, MCP)"
tags: [api, architecture, mcp]
updated: 2026-12-02
sources:
  - https://github.com/veloworkai/velo/pull/252
---
Velo's Platform API lets people and scripts outside the app manage their organization's Velo. Each operation is declared once with `@PlatformOperation` (code in `packages/api/src/platform-api/` in veloworkai/velo) and served three ways: REST under `/v1/*`, an OpenAPI 3.1 document at `GET /v1/openapi.json` (public), and MCP tools at `/mcp/platform` (stateless streamable HTTP). It was introduced by veloworkai/velo#252, merged into `main` on 2026-12-02 by shahafa. A call with a real API key or OAuth token had not been tried when it merged, because that needs the WorkOS setup in [[runbook-enable-platform-api]].

There are 24 operations: agents (list, get, recent activity, create, update including turning on or off, delete, Run now), a read-only catalog (connectors and their tools, a connector's resources, events), runs (list with filters, get, steps, retry, archive, send a message), audit logs (list with filters), Library skills (list, get, create, update, delete), overview (spend and runs) and plan usage.

Every operation calls the same service the web app's route calls, so the app's rules apply unchanged: a system agent accepts only `enabled`, deleting a skill an agent still uses is refused, a message to an archived run returns 409.

Deliberately not exposed: connecting connectors (needs browser OAuth redirects and secrets, so connectors are read-only here), settings, Memory admin, the Steward and the chat composers. Memory notes stay on `/mcp/user`, which is unchanged. Sign-in and attribution: [[platform-api-auth]]. Public reference page: [[platform-api-reference-page]]. Setup steps: [[runbook-enable-platform-api]].

## Timeline
- 2026-12-01: Platform API proposed with 24 operations over REST, OpenAPI and `/mcp/platform`; PR still open (Shahaf Shaked, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252)).
- 2026-12-02: PR #252 was merged into `main` (shahafa, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252)). The merged description still lists 24 operations and says a call with a real key or OAuth token was not yet tried.
