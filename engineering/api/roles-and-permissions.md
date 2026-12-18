---
id: roles-and-permissions
title: "Roles and permissions: Operator, Builder, Admin"
tags: [api, auth, permissions, architecture, gotcha]
updated: 2026-12-18
sources:
  - https://github.com/veloworkai/velo/pull/275#issuecomment-7845812410
  - https://github.com/veloworkai/velo/pull/275
---
Merged in veloworkai/velo#275 (2026-12-18). Velo has three roles, read from WorkOS roles and permissions:

| | Operator (`member`) | Builder (`builder`) | Admin (`admin`) |
|---|---|---|---|
| Agents, Runs: see and start reachable agents | yes | yes | yes |
| Create, edit, delete, test agents; who reaches them | | yes | yes |
| Overview, Audit Log | | yes | yes |
| Memory (read, edit notes), Library | | yes | yes |
| Connectors | | read-only | yes |
| Agent spend limits, model credentials, Settings | | | yes |

Priority in WorkOS is admin > builder > member. Operator holds `agents:read` and `agents:run`; Builder adds manage, skills, memory read/write, overview and audit; Admin holds all 12 environment permissions. Who reaches which agent ([[agent-access]]) is unchanged: permissions decide what a person may do with the agents they reach.

**Rollout.** The 12 permissions and the `builder` role were created in staging and prod before deploy, and every active `member` membership was moved to `builder` (37 in prod, 13 in staging) so nobody lost access. A `member` today is therefore an Operator, the narrowest role, and anyone who should build has to be set to Builder.

**App API enforcement.** A global `PermissionGuard` (default deny) reads the session token's `permissions` claim. Every route must declare `@RequirePermission` or `@AnyMember`; a wiring test fails on an undeclared route. Finer checks (spend limit via `agents:budget`, system agents via `settings:manage`, chat agents, per-table reads, settings writes) use `demandPermission`, which fails closed: `AgentsService` and `ChatService` default `permissions` to `[]`, so a caller that omits it holds nothing.

**Platform API and MCP.** Every Platform API operation declares a permission, checked on REST and MCP, and `tools/list` hides what the caller lacks ([[platform-api]], [[platform-api-auth]]). `/mcp/user` requires `memory:read`. `PermissionResolver` resolves OAuth callers through WorkOS membership, an org API key by the key's own permissions, and a user API key by key ∩ owner. API keys may carry only agents read/run/manage/budget, skills, overview and audit.

**Frontend.** `PermissionsProvider`, `useCan` and `RequirePermission` gate nav, pages and controls; Settings is admin-only. A 403 refreshes the token (at most every 30s, concurrent 403s share one refresh and retry under the new token), and a permissions change revalidates the app without a reload.

**Known gaps (stated in the PR).** Run detail still shows each step's connector calls to Operators, although the org-wide Audit Log is hidden from them. Overview is scoped to the agents the viewer reaches; runs of deleted agents show only to admins and org API keys.

## Timeline
- 2026-12-18: Roles and permissions shipped: three roles, global default-deny guard, per-operation Platform API permissions, frontend gating, and the WorkOS rollout moving every `member` to `builder` (nturov-codo-tech, [veloworkai/velo#275](https://github.com/veloworkai/velo/pull/275), merged 2026-12-18).
- 2026-12-18: Review findings fixed before merge: the permission cache evicts only its oldest entry; permission checks given no permissions fail closed; concurrent 403s share one token refresh (nturov-codo-tech, [PR comment](https://github.com/veloworkai/velo/pull/275#issuecomment-7845812410)).
