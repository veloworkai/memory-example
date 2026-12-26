---
type: System
title: Jira inbound webhook renewal
description: Atlassian deletes a Jira dynamic webhook 30 days after it is registered or extended, after which Jira triggers silently stop.
tags:
  - jira
  - connectors
  - webhooks
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-05
sources:
  - resource: https://github.com/veloworkai/velo/pull/260
    title: veloworkai/velo#260
  - resource: https://github.com/veloworkai/velo/pull/89
    title: veloworkai/velo#89
---
Atlassian deletes a Jira dynamic webhook 30 days after it is registered or extended, after which Jira triggers silently stop. Until PR #260 nothing renewed Velo's webhook: it was registered only at install, on an agent-identity change, and from the Connectors drawer button, so an org nobody touched for a month stopped receiving Jira triggers.

Now the Jira connector implements `ConnectorBase.reconcileWebhooks`, which `ConnectorResourceSyncService.sync` runs at connect and on every background refresh (each connection every 6h):

- **Not due** (soonest expiry more than 7 days away): one list call, nothing else.
- **Due** (within 7 days): it extends the webhook in place with `PUT /rest/api/3/webhook/refresh`. Ids and JQL stay and deliveries never stop.
- **Gone, or its JQL names an old agent identity:** it re-registers through `ensureWebhook`. A dynamic webhook's JQL can't be changed, so retargeting means delete and re-register. An org whose webhook already lapsed heals on its next refresh.
- A failure is logged by the resource sync and never affects the connection's health.

How the webhook is set up: there is one dynamic webhook per org, scoped by JQL `assignee = "<active agent accountId>"` (dynamic-webhook JQL supports only a restricted field set, with no date fields). Atlassian allows one webhook URL per OAuth app, so every org shares `<apiBase>/webhooks/jira` and the org is resolved from the site host in the payload. All webhook calls act as the 3LO authorizer, because a 2LO service-account token can't manage dynamic webhooks. The lifecycle lives in `packages/api/src/connectors/platforms/jira/jira-webhook-ops.ts`.

**Known limitation:** Jira has no `teardownWebhooks` on disconnect. When two orgs connect the same Atlassian site their webhooks collide, and a teardown would delete the other org's webhook. That collision still exists: a renewal that re-registers for one org replaces the other org's webhook, as connecting does today.

This is separate from outbound customer webhooks, see [webhook-delivery](/engineering/api/webhook-delivery.md).

## Timeline
- 2026-12-05: PR #260 merged. Jira webhooks are now renewed from `reconcileWebhooks` (extend in place within 7 days of expiry, re-register when gone or stale), and the "needs a background cron" warning was removed from `prerequisites.md` (shahafa, [veloworkai/velo#260](https://github.com/veloworkai/velo/pull/260)).
- 2026-12-05: Earlier attempt #89, which hooked renewal into `refresh()`, was closed unmerged and superseded by #260, because it predates the `reconcileWebhooks` hook (shahafa, [veloworkai/velo#89](https://github.com/veloworkai/velo/pull/89)).
