---
type: System
title: PostHog disconnect leaves destinations behind
description: Disconnecting PostHog wipes /organizations/<org>/posthog/ in the vault, both webhook secrets included.
tags:
  - posthog
  - connectors
  - gotcha
  - webhooks
generated:
  by: process:velo-librarian
  at: 2026-12-10
sources:
  - resource: https://github.com/veloworkai/velo/pull/267
    title: veloworkai/velo#267
---
Disconnecting PostHog wipes `/organizations/<org>/posthog/` in the vault, both webhook secrets included. The base token cannot delete destinations, so the connector declares no `teardownWebhooks`. Every destination, whether added by hand or created by Velo, keeps posting to Velo and gets 401s until the customer deletes it in PostHog.

What to do: run **Remove alerts** (the alerts teardown) before disconnecting, which deletes the destinations Velo created ([posthog-alerts-setup-flow](/engineering/api/posthog-alerts-setup-flow.md)). After a later reconnect, the customer makes a new signing secret for the destinations they added by hand, pastes it into them, and sets alerts up again. A plain reconnect keeps the Velo secret, and signing in again over a live connection (the connector's `reauth`) keeps `alertDestinations` and `deliveries` when the PostHog organization is the same.

This is the behaviour shipped in PR #267 (merged 2026-12-10).

See [posthog-connector](/engineering/api/posthog-connector.md) and [posthog-webhook-signing-secrets](/engineering/api/posthog-webhook-signing-secrets.md).

## Timeline
- 2026-12-09: PR #267 documents the disconnect behaviour and the teardown-first procedure (Nikita Turov / nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
- 2026-12-10: PR #267 merged; this is the live behaviour (nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
