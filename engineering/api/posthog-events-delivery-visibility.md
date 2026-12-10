---
id: posthog-events-delivery-visibility
title: "How Velo knows PostHog events are arriving"
tags: [posthog, connectors, events, gotcha]
updated: 2026-12-10
sources:
  - https://github.com/veloworkai/velo/pull/267
---
Velo cannot see a PostHog destination someone added by hand, so it learns from deliveries (shipped in PR #267, merged 2026-12-10). Every authentic delivery that names a project stamps `deliveries[<project id>]` on the connection, at most once a day (`POSTHOG_DELIVERY_STAMP_HOURS` = 24). A failed stamp is logged and never refuses the delivery.

`eventsUnavailable` returns "No PostHog project sends its errors to Velo yet. Set this up in the PostHog connector." until some project has a Velo-created destination or a stamp. `GET /connectors` carries it as the row's `eventsUnavailable`, and `GET /agents/events` carries it as each event's `unavailable`. The drawer then says the events are off, and the agent builder offers them disabled. Nothing refuses a binding: a saved agent keeps it and wakes once the events arrive. The generic mechanism is in [[connector-events-unavailable]].

Gotcha: a stamp is never cleared. A destination deleted in PostHog still reads as sending, with its last event's age beside it.

See [[posthog-connector]] and [[posthog-webhook-signing-secrets]].

## Timeline
- 2026-12-09: PR #267 proposes delivery stamps and `eventsUnavailable` as the way to know whether PostHog events reach Velo (Nikita Turov / nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
- 2026-12-10: PR #267 merged; delivery stamps and `eventsUnavailable` are live (nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
