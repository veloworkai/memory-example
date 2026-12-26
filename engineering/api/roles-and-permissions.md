---
type: System
title: "Roles and permissions: Operator, Builder, Admin"
description: Merged in veloworkai/velo#275 (2026-12-18).
tags:
  - api
  - auth
  - permissions
  - architecture
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-20
sources:
  - resource: https://github.com/veloworkai/velo/pull/299
    title: veloworkai/velo#299
  - resource: https://github.com/veloworkai/velo/pull/282
    title: veloworkai/velo#282
  - resource: https://github.com/veloworkai/velo/pull/275#issuecomment-7845812410
    title: veloworkai/velo#275
  - resource: https://github.com/veloworkai/velo/pull/275
    title: veloworkai/velo#275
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

Priority in WorkOS is admin > builder > member. Operator holds `agents:read` and `agents:run`; Builder adds manage, skills, memory read/write, overview and audit; Admin holds all 12 environment permissions. Who reaches which agent ([agent-access](/engineering/api/agent-access.md)) is unchanged: permissions decide what a person may do with the agents they reach. `agents:run` covers starting an agent and retrying, messaging, archiving and deleting its runs (delete since veloworkai/velo#299, see [run-delete](/engineering/api/run-delete.md)), while `agents:manage` covers changing, testing and deleting the *agent* itself and its access.

**Rollout.** The 12 permissions and the `builder` role were created in staging and prod before deploy, and every active `member` membership was moved to `builder` (37 in prod, 13 in staging) so nobody lost access. A `member` today is therefore an Operator, the narrowest role, and anyone who should build has to be set to Builder.

**App API enforcement.** A global `PermissionGuard` (default deny) reads the session token's `permissions` claim. Every route must declare `@RequirePermission` or `@AnyMember`; a wiring test fails on an undeclared route. Finer checks (spend limit via `agents:budget`, system agents via `settings:manage`, chat agents, per-table reads, settings writes) use `demandPermission`, which fails closed: `AgentsService` and `ChatService` default `permissions` to `[]`, so a caller that omits it holds nothing.

**Platform API and MCP.** Every Platform API operation declares a permission, checked on REST and MCP, and `tools/list` hides what the caller lacks ([platform-api](/engineering/api/platform-api.md), [platform-api-auth](/engineering/api/platform-api-auth.md)). `/mcp/user` requires `memory:read`. `PermissionResolver` resolves OAuth callers through WorkOS membership, an org API key by the key's own permissions, and a user API key by key ∩ owner. API keys may carry only agents read/run/manage/budget, skills, overview and audit.

**Frontend.** `PermissionsProvider`, `useCan` and `RequirePermission` gate nav, pages and controls; Settings is admin-only. A 403 refreshes the token (at most every 30s, concurrent 403s share one refresh and retry under the new token), and a permissions change revalidates the app without a reload.

**Landing page.** After sign-in an Operator lands on Runs (`/runs`); Builders and Admins land on Overview (`/overview`). The rule is `landingPath(permissions)` in `auth/paths.ts`: `/overview` for anyone with `agents:manage`, else `/runs`. It is keyed on the permission, not the role slug, per the frontend's permissions convention. The root loader redirects `/` by it, from the permissions it already read; the redirect is not in the index route's own loader because that would read the session in parallel with root's, and a WorkOS refresh token is single-use. `index.tsx` applies the same rule for in-app navigation to `/`, `/login` and `/callback` return to `/`, and sign-up and onboarding still go to Overview since whoever makes a workspace is its admin. PR #282 said it was not yet tried in a browser.

**Known gaps (stated in the PR).** Run detail still shows each step's connector calls to Operators, although the org-wide Audit Log is hidden from them. Overview is scoped to the agents the viewer reaches; runs of deleted agents show only to admins and org API keys.

## Timeline
- 2026-12-18: Roles and permissions shipped: three roles, global default-deny guard, per-operation Platform API permissions, frontend gating, and the WorkOS rollout moving every `member` to `builder` (nturov-codo-tech, [veloworkai/velo#275](https://github.com/veloworkai/velo/pull/275), merged 2026-12-18).
- 2026-12-18: Review findings fixed before merge: the permission cache evicts only its oldest entry; permission checks given no permissions fail closed; concurrent 403s share one token refresh (nturov-codo-tech, [PR comment](https://github.com/veloworkai/velo/pull/275#issuecomment-7845812410)).
- 2026-12-18: Operators now land on Runs; Builders and Admins keep Overview (shahafa / Shahaf Shaked, [veloworkai/velo#282](https://github.com/veloworkai/velo/pull/282), merged 2026-12-18).
- 2026-12-20: Deleting a run is gated by `agents:run`, so Operators can delete the runs of agents they reach (shahafa, [veloworkai/velo#299](https://github.com/veloworkai/velo/pull/299), merged 2026-12-20).
