---
id: trigger-event-filters
title: "Trigger event filters (conditions on an event's facts)"
tags: [connectors, events, agents, triggers, architecture]
updated: 2026-12-14
sources:
  - https://github.com/veloworkai/velo/pull/271
---
Proposed in PR #271 (open, not merged as of the last check): an agent's trigger can put conditions on the event that wakes it, for example "only mail from a colleague whose subject contains invoice" or "only PRs into main not by dependabot". It is one shared system, not a per-connector feature.

- **Connectors declare fields.** An `@Event` lists `filters` (`EventFilterField`: key, label, type `text` / `address` / `list` / `enum` / `boolean`, optional options and (i) text). Its matcher reports each field's value in `EventMatch.facts` under the same key.
- **Bindings hold rules.** `AgentEventBinding.filters` are rules over those fields. Ops: `is`, `is_not`, `contains`, `not_contains`, `matches` (a `*` / `?` glob). An `enum` field takes only `is` / `is_not`; a `boolean` only `is`. Every rule has to hold; a rule holds when any of its values does; case is ignored. A bare domain on an `address` field matches the domain and its subdomains.
- **Unknown facts.** A fact the payload lacks reads as unknown: a positive rule on it fails, a negative one holds. A rule on a field the event no longer declares fails, so a stale rule never widens a trigger.
- **Checked in the trigger pass only.** The resolver evaluates filters beside `resources`, only when an event would start a new run. An event on something a run already tracks still reaches that run. A rejected event gets a log line and nothing else.
- **No frontend code per connector.** The builder renders its "Only when" list from the field definitions alone. The event's scope (repository, channel, project, folder) is the first condition in that list, then the rules, joined by "and". `EventFilterMatch` (`all` / `any`) keeps an "or" a binding-level switch away; stored lists read as `all` today.
- **Shared evaluator.** The evaluator and validator live in `@velo/shared` (`utils/event-filters.ts`), used by both the API (which refuses an unknown field, an op the type does not take, or a value outside an enum) and the builder.

Conventions when adding filters to a connector:
- Declare only facts the payload already carries, or that the matcher already looks up. No extra vendor calls.
- Declare filters only on events with `trigger: true`; a drive-only event's binding has none.
- Never declare the event's resource (repository, project, folder, channel) as a field. It is the scope, stored in the binding's `resources`; see [[trigger-follows-agent-reach]].
- An `address` field is what the sender wrote, so it is routing, not identity: [[mail-sender-standing-vs-address-filter]].

First shipped for Email / Gmail / Outlook (`received`), Jira (issue assigned) and GitHub (the six events that can start a run). Slack, Linear, Asana and the other event connectors have no filter fields yet.

## Timeline
- 2026-12-14: Introduced in PR #271 (open at time of writing; head 91c1e0f moved the folder, project and repository out of the fields and into the scope condition) (nturov-codo-tech, [veloworkai/velo#271](https://github.com/veloworkai/velo/pull/271)).
