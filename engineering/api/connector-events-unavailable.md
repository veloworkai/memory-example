---
id: connector-events-unavailable
title: "Connector events that need setting up (eventsUnavailable)"
tags: [connectors, events, agents, architecture]
updated: 2026-12-11
sources:
  - https://github.com/veloworkai/velo/pull/268
  - https://github.com/veloworkai/velo/pull/267
---
A connector whose events reach Velo only after a step the customer takes at the vendor overrides `ConnectorBase.eventsUnavailable(metadata)`. It answers why from the connection's metadata alone (no vendor call), or `null` once events can arrive. `GET /connectors` carries it as the row's `eventsUnavailable`, and `GET /agents/events` (`AgentsService.listEventsFor`) carries it as every event's `unavailable` for the caller's org. The drawer says the events are off, and the agent builder offers them disabled, with the reason behind an (i).

Nothing refuses a binding on it: a saved agent keeps the event and wakes once events arrive, and deploy is not blocked. Per the connectors docs, a declarative capability like this is added to `ConnectorBase` only once a second platform needs the identical interaction; per-platform panels (`DRAWER_PANELS`) are for interactions no schema can express. PostHog is the reference implementation: [[posthog-events-delivery-visibility]], [[posthog-connector]]. A separate, generic mechanism records what webhook deliveries arrive for any platform and shows it on the card: [[connector-webhook-health]].

## Timeline
- 2026-12-10: PR #267 merged and introduced `eventsUnavailable`, `listEventsFor` and the shared `EventsCard` (nturov-codo-tech, [veloworkai/velo#267](https://github.com/veloworkai/velo/pull/267)).
- 2026-12-11: PR #268 (open) adds a complementary generic webhook-health record on the connector card; cross-linked (nturov-codo-tech, [veloworkai/velo#268](https://github.com/veloworkai/velo/pull/268)).
