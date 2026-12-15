---
id: trigger-event-filters
title: "Trigger event filters (conditions on an event's facts)"
tags: [connectors, events, agents, triggers, architecture]
updated: 2026-12-15
sources:
  - https://github.com/veloworkai/velo/commit/b8301a55a6d3664ce398035f2dd9e37c6174156d
  - https://github.com/veloworkai/velo/pull/273
  - https://github.com/veloworkai/velo/pull/272
  - https://github.com/veloworkai/velo/pull/271#issuecomment-7698902959
  - https://github.com/veloworkai/velo/pull/271#discussion_r4912969271
  - https://github.com/veloworkai/velo/compare/69d937b13327b973e26d6de1c93f910d204e7f01...5661037c1d0abedeba964af79faa398bded8eac6
  - https://github.com/veloworkai/velo/pull/271
---
Merged in PR #271 (2026-12-15): an agent's trigger can put conditions on the event that wakes it, for example "only mail from a colleague whose subject contains invoice" or "only PRs into main not by dependabot". It is one shared system, not a per-connector feature.

- **Connectors declare fields.** An `@Event` lists `filters` (`EventFilterField`: key, label, type `text` / `address` / `list` / `enum` / `boolean`, optional options and (i) text). Its matcher reports each field's value in `EventMatch.facts` under the same key.
- **Bindings hold rules.** `AgentEventBinding.filters` are rules over those fields. Ops: `is`, `is_not`, `contains`, `not_contains`, `matches` (a `*` / `?` glob). An `enum` field takes only `is` / `is_not`; a `boolean` only `is`. Every rule has to hold; a rule holds when any of its values does; case is ignored. A bare domain on an `address` field matches the domain and its subdomains.
- **Unknown facts.** A fact the payload lacks reads as unknown: a positive rule on it fails, a negative one holds. A rule on a field the event no longer declares fails, so a stale rule never widens a trigger.
- **Checked in the trigger pass only.** The resolver evaluates filters beside `resources`, only when an event would start a new run. An event on something a run already tracks still reaches that run. A rejected event gets a log line and nothing else.
- **Addressed mail is narrowed before filters.** An event that names its recipients (`CanonicalEvent.addressedTo`, a mail's `+tag`, via `agentAddressTag`) is narrowed to the bound agents it names first, counting a named agent as bound whatever its filters say; filters are applied after. So mail addressed to an agent whose filters reject it wakes nobody, rather than falling through to every other bound agent. If none of the named tags matches a bound agent, every bound agent wakes (a message delivered to nobody is lost once the poll watermark has moved). An agent with several bindings on the event fires when any one binding passes; it is logged as "filtered out" only when none does.
- **Glob matching is whole-string and iterative.** `matches` takes `*` (any run) and `?` (one char) and never builds a RegExp from a person's value. Gotcha fixed in the PR: the matcher once checked the literal comparison before the `*` branch, so a `*` in the text consumed the pattern's star and `globMatches('a*', 'a*b')` returned false, silently dropping events whose subject or title contains `*`. The `*` branch must be tested before the literal compare; tests cover `a*` vs `a*b` and `*fix*` vs `wip* fix`.
- **No frontend code per connector.** The builder renders its "Only when" list from the field definitions alone. The event's scope (repository, channel, project, folder) is the first condition in that list, then the rules, joined by "and". `EventFilterMatch` (`all` / `any`) keeps an "or" a binding-level switch away; stored lists read as `all` today.
- **Shared evaluator.** The evaluator and validator live in `@velo/shared` (`utils/event-filters.ts`), used by both the API (which refuses an unknown field, an op the type does not take, or a value outside an enum) and the builder.
- **The builder's assistant can set them.** The agent composer lists each trigger event's filter fields in its prompt and validates the filters it proposes with the same `eventFilterProblem` check; see [[agent-composer-trigger-filters]].

Conventions when adding filters to a connector:
- Declare only facts the payload already carries, or that the matcher already looks up. No extra vendor calls.
- Declare filters only on events with `trigger: true`; a drive-only event's binding has none. Proposed in PR #273 (open): `shared/events/event-filters.test.ts` holds every trigger event to declaring filters and every drive-only event to none.
- Use `enum` only for a set the vendor fixes (Linear's priority, Sentry's level). A value each workspace defines or renames (Jira's priority, a status, an incident type) is `text`, because a fixed option list would miss its values. Stated in `packages/api/src/connectors/CLAUDE.md` in PR #273 (open).
- Never declare the event's resource (repository, project, folder, channel) as a field. It is the scope, stored in the binding's `resources`; see [[trigger-follows-agent-reach]].
- An `address` field is what the sender wrote, so it is routing, not identity: [[mail-sender-standing-vs-address-filter]].

Shipped for: Email / Gmail / Outlook `received` (sender, recipient incl. To/Cc/Delivered-To with the `+tag` kept, subject, has attachments, sender standing colleague/external); Jira issue assigned (key, issue type, summary, labels, priority, reporter; the project is the scope, not a field); GitHub, the six events that can start a run (base/head branch, author, labels, title, draft, reviewer, command). Slack, Linear, Asana and the other event connectors have no filter fields on main yet; PR #273 (open, not merged) proposes them for every remaining trigger event (Slack, Notion, Asana, Linear, Datadog, Sentry, PostHog, Google Cloud, Shopify, incident.io). See also [[asana-assignment-trigger]]. Limits per binding: 20 rules, 50 values per rule, 200 characters per value.

## Timeline
- 2026-12-14: Introduced in PR #271 (open at time of writing; head 91c1e0f moved the folder, project and repository out of the fields and into the scope condition) (nturov-codo-tech, [veloworkai/velo#271](https://github.com/veloworkai/velo/pull/271)).
- 2026-12-14: Later pushes (head 5661037): filters now apply after addressed mail is narrowed, so mail for a filtered-out agent wakes nobody; glob matcher fixed to test `*` before the literal comparison after a High review finding that `globMatches('a*','a*b')` was false, fix and tests added, thread resolved (Nikita Turov / nturov-codo-tech, [veloworkai/velo#271](https://github.com/veloworkai/velo/pull/271), [review thread](https://github.com/veloworkai/velo/pull/271#discussion_r4912969271), [compare 69d937b...5661037](https://github.com/veloworkai/velo/compare/69d937b13327b973e26d6de1c93f910d204e7f01...5661037c1d0abedeba964af79faa398bded8eac6)). PR still open with a merge conflict with main.
- 2026-12-15: PR #271 merged into main. The last two pushes were a main-into-branch merge (clearing the conflict) and a tab-spacing tweak; no change to the filter design, and the final review found no open findings (Nikita Turov / nturov-codo-tech, [veloworkai/velo#271](https://github.com/veloworkai/velo/pull/271), [review summary](https://github.com/veloworkai/velo/pull/271#issuecomment-7698902959)).
- 2026-12-15: PR #272 merged: the builder's agent composer can now add and remove trigger filters, checked with the same `eventFilterProblem`; see [[agent-composer-trigger-filters]] (nturov-codo-tech, [veloworkai/velo#272](https://github.com/veloworkai/velo/pull/272)).
- 2026-12-15: PR #273 opened (open, unmerged): adds filter fields and facts for every remaining trigger-eligible connector event, a new test holding trigger events to declaring filters and drive-only events to none, and the rule that `enum` is for vendor-fixed sets only, with workspace-defined values (Jira priority, statuses, incident types) as `text`. The enum rule landed in the third push (nturov-codo-tech / Nikita Turov, [veloworkai/velo#273](https://github.com/veloworkai/velo/pull/273), [commit b8301a5](https://github.com/veloworkai/velo/commit/b8301a55a6d3664ce398035f2dd9e37c6174156d)).
