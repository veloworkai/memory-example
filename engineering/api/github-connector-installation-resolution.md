---
type: System
title: "GitHub connector: choosing which installation to connect"
description: A GitHub connection's externalAccountId is the GitHub App installation id (buildExchangeInstallationResult sets it to String(data.id) from GET /app/installations/{id}).
tags:
  - github
  - connectors
  - oauth
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-13
sources:
  - resource: https://github.com/veloworkai/velo/pull/269
    title: veloworkai/velo#269
  - resource: https://github.com/veloworkai/velo/pull/269#issuecomment-7673891730
    title: veloworkai/velo#269
  - resource: https://github.com/veloworkai/velo/commit/e8002f82c03f8a7a0a33b3dbaa3d7af476821137
---
A GitHub connection's `externalAccountId` is the GitHub App installation id (`buildExchangeInstallationResult` sets it to `String(data.id)` from `GET /app/installations/{id}`). One installation may be connected to several Velo orgs on purpose: webhooks fan out per org through `findOrganizationsByExternalAccount`, so a unique constraint on the installation would break that.

**Gotcha: connect failed for a user in several GitHub orgs.** When a user belongs to several GitHub orgs with the Velo app installed, each connected to a different Velo org, connecting GitHub in a new Velo org failed once an install request was pending. The authorize-URL callback carries a `code` but no `installation_id`, so `connectWithUserToken` lists `GET /user/installations` and `resolveInstallationId` refused with "Multiple GitHub App installations are accessible; cannot determine which to connect."

**Fix (merged to main in PR #269 on 2026-12-13).** With no `installation_id` hint and more than one accessible installation, `resolveInstallationId` drops the installations already connected to a different Velo org. If exactly one is left, it is connected. If none or several are left, it still fails, and the error lists the remaining installation ids.
- A hinted `installation_id` still wins even if another org holds it, because GitHub sent it for this exact install. It must still be in the user's own accessible list.
- A sole accessible installation connects as before.
- It stays membership-safe: candidates come only from the user's own `/user/installations`, and the new step only removes from that list.
- The decision stays in the pure helper `resolveInstallationId`. The lookup is `ConnectorsDao.findExternalAccountsConnectedElsewhere(organizationId, platformId, ids)`, one query that matches on `externalAccountId`. It excludes accounts this org also holds, so a reconnect is never blocked.
- Both installer call sites go through one private helper: `performExchange` (stateful, uses the state's org) and `recoverStatelessInstall` (stateless approval, uses the pending request's org).
- The taken-elsewhere check only narrows the choice and does not claim ownership. It is not atomic with the upsert; the author judged that not a regression.

**Known open issue (not fixed by #269): approver is not the requester.** When an org owner approves the install request, GitHub's callback carries `code` + `installation_id`, but the `code` belongs to the approver. `recoverStatelessInstall` looks up the pending request by that GitHub user (`findPendingInstallRequestByGithubUser`), finds none because the request belongs to the requester, and returns `invalid_state`. The install is not attached to a Velo org until the requester clicks Connect again, which is the path #269 fixes.

Related: [connector-webhook-health](/engineering/api/connector-webhook-health.md), [posthog-connector](/engineering/api/posthog-connector.md).

## Timeline
- 2026-12-13: PR #269 opened to connect the one installation no other Velo org holds; documents the symptom, cause, proposed rule and the known approver-not-requester follow-up (qballer, [veloworkai/velo#269](https://github.com/veloworkai/velo/pull/269)).
- 2026-12-13: Follow-up commit e8002f8 makes the error list the remaining installation ids and adds installer wiring tests for both callback paths (commit by Doron Tsur / qballer, [commit e8002f8](https://github.com/veloworkai/velo/commit/e8002f82c03f8a7a0a33b3dbaa3d7af476821137)).
- 2026-12-13: Author recorded that one installation connected to several Velo orgs is supported by design (webhook fan-out), so no unique constraint, and that the non-atomic check/upsert is not a regression (qballer, [comment on veloworkai/velo#269](https://github.com/veloworkai/velo/pull/269#issuecomment-7673891730)).
- 2026-12-13: PR #269 merged into main; the fix is live and the approver-not-requester case remains a known follow-up (qballer, [veloworkai/velo#269](https://github.com/veloworkai/velo/pull/269)).
