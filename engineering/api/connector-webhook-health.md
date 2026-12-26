---
type: System
title: Connector webhook health on cards
description: "As of PR #268 (merged to main 2026-12-11), Velo cannot ask most vendors which event types a customer subscribed a webhook to, so it records what arrives and shows it on the connector card (last webhook received, in the footer) and in the…"
tags:
  - connectors
  - webhooks
  - events
  - architecture
generated:
  by: process:velo-librarian
  at: 2026-12-13
sources:
  - resource: https://github.com/veloworkai/velo/pull/270
    title: veloworkai/velo#270
  - resource: https://github.com/veloworkai/velo/pull/268
    title: veloworkai/velo#268
---
As of PR #268 (merged to `main` 2026-12-11), Velo cannot ask most vendors which event types a customer subscribed a webhook to, so it records what arrives and shows it on the connector card (last webhook received, in the footer) and in the drawer's Webhook section (event types seen, plus any hints). The record is three columns on `connections`: `webhook_last_received_at`, `webhook_event_types` (type → last time) and `webhook_tracking_since`. They are columns, not metadata, because metadata is rebuilt on every refresh and install and the webhook path writes far more often.

**Recording.** Only verified deliveries count: an `ok` verdict, or a `reply` the handler marks `received` (an authentic delivery of a type it does not route, as incident.io and Sentry do). Unauthorized, bad requests, handshakes and acknowledged deliveries without `received` (Asana heartbeat, Shopify uninstall) are not recorded. Writes are at most one per org, platform and type per minute, throttled in memory per replica, best-effort and unawaited: a failed write logs a warning and the webhook is answered anyway.

**Judging.** Each platform's event handler declares `webhookExpectations`: `{}` (Velo or its app registers the webhook; the card shows last-received and nothing before the first delivery), `customerEndpoint: true` (the customer makes the endpoint, as with incident.io, Sentry and Google Cloud; shows "no webhook yet" and a hint to send a test event after the grace), `groups` (named sets of vendor event types, `*` wildcards, each with a hint when none has arrived, optionally limited by `appliesTo(metadata)`), or `null` (no webhook, the polling mail platforms). incident.io's alert and escalation groups apply only when the key holds an On-call role (`on_call_viewer`, `on_call_editor`, `schedules_reader` or `schedules_editor`), since those types would otherwise never arrive.

- No hint until 24 hours past the later of `connected_at` and `webhook_tracking_since`; the migration gave existing rows the deploy time so older connections were not flagged silent on deploy.
- Every hint is informational: a quiet org and a misconfigured endpoint look the same from here. None appears after a long silence once something has arrived.
- A reconnect clears the record and restarts tracking, since it may be a new endpoint or secret.

Related: [connector-events-unavailable](/engineering/api/connector-events-unavailable.md), [incident-io-connector](/engineering/api/incident-io-connector.md), [google-cloud-connector](/engineering/api/google-cloud-connector.md).

## Timeline
- 2026-12-11: PR #268 proposes webhook health on connector cards, with the three columns and `webhookExpectations` (nturov-codo-tech, [veloworkai/velo#268](https://github.com/veloworkai/velo/pull/268)).
- 2026-12-11: PR #268 merged into `main`; webhook health is shipped (nturov-codo-tech, [veloworkai/velo#268](https://github.com/veloworkai/velo/pull/268)).
- 2026-12-13: The Google Cloud connector (PR #270, merged) declares `customerEndpoint: true` and records `incident.<state>` deliveries for webhook health (shahafa, [veloworkai/velo#270](https://github.com/veloworkai/velo/pull/270)).
