---
type: System
title: Trigger event filters (conditions on an event's facts)
description: "Introduced in PR #271 (merged 2026-12-15) and extended to every trigger connector in PR #273 (merged 2026-12-16): an agent's trigger can put conditions on the event that wakes it, for example \"only mail from a colleague whose subject…"
tags:
  - connectors
  - events
  - agents
  - triggers
  - architecture
generated:
  by: process:velo-librarian
  at: 2026-12-16
sources:
  - resource: https://github.com/veloworkai/velo/pull/273
    title: veloworkai/velo#273
  - resource: https://github.com/veloworkai/velo/commit/ff98cf17474968530b3ed35905ddcb81dd4f9caf
  - resource: https://github.com/veloworkai/velo/commit/c30c94c5a1a2834dcee0542b0c16ba1378830371
  - resource: https://github.com/veloworkai/velo/pull/273#issuecomment-7736218262
    title: veloworkai/velo#273
  - resource: https://github.com/veloworkai/velo/commit/89e822d6ba9e1992c1c6a5d86edc4f2dfdf24041
  - resource: https://github.com/veloworkai/velo/compare/b8301a55a6d3664ce398035f2dd9e37c6174156d...8c9dbdd64848993d20911b120e2a36c83f9fbfcd
  - resource: https://github.com/veloworkai/velo/commit/b8301a55a6d3664ce398035f2dd9e37c6174156d
  - resource: https://github.com/veloworkai/velo/pull/272
    title: veloworkai/velo#272
  - resource: https://github.com/veloworkai/velo/pull/271#issuecomment-7698902959
    title: veloworkai/velo#271
  - resource: https://github.com/veloworkai/velo/pull/271#discussion_r4912969271
    title: veloworkai/velo#271
---
Introduced in PR #271 (merged 2026-12-15) and extended to every trigger connector in PR #273 (merged 2026-12-16): an agent's trigger can put conditions on the event that wakes it, for example "only mail from a colleague whose subject contains invoice" or "only PRs into main not by dependabot". It is one shared system, not a per-connector feature.

- **Connectors declare fields.** An `@Event` lists `filters` (`EventFilterField`: key, label, type `text` / `address` / `list` / `enum` / `boolean`, optional options and (i) text). Its matcher reports each field's value in `EventMatch.facts` under the same key.
- **Bindings hold rules.** `AgentEventBinding.filters` are rules over those fields. Ops: `is`, `is_not`, `contains`, `not_contains`, `matches` and `not_matches` (a `*` / `?` glob over the whole value), `is_set` and `is_empty` (no values; not offered for `boolean`). An `enum` field takes only `is` / `is_not`; a `boolean` only `is`. Every rule has to hold (rules are ANDed; the unused match-any mode was removed in PR #273); a rule holds when any of its values does (for a negative op, when none does); case is ignored. A bare domain on an `address` field matches the domain and its subdomains. One shared op list (`EVENT_FILTER_OP_VALUES`) feeds the DTOs, the composer tool, the platform API and the builder.
- **Normalized on save.** Rules are trimmed, deduped, and valueless ops emptied, both on a save (`normalizeEventFilterRules`, then `eventFilterProblem`) and in the composer's draft tool, so the form receives what Deploy stores.
- **Unknown, unavailable, and stale.** A fact the payload lacks reads as unknown: a positive rule on it fails, a negative one (and `is_empty`) holds. A fact the matcher reads from a vendor call that failed is `UNAVAILABLE_FACT` instead, and every rule on it fails, negative ones too, so "author is not the bot" never passes because Velo could not check. Asana's task fetch, Slack's author lookup and a private incident.io escalation read report it; a fact the delivery simply lacks (a private incident.io incident) stays unknown. A rule on a field the event no longer declares fails, so a stale rule never widens a trigger; the builder no longer silently prunes such a rule on load: it shows read-only, says the field is gone, and blocks save until the rule is removed.
- **Checked in the trigger pass only.** The resolver evaluates filters beside `resources`, only when an event would start a new run. An event on something a run already tracks still reaches that run. A rejected event gets a log line naming the first failing rule of the first binding (for example `text not_matches *skip* (no_match)`): a plain no-match logs at `log` level, but a removed field or a failed lookup logs at `warn`, since that is Velo's to look at and not the person's filter working. The builder's Test panel also marks recent events a draft's filters would skip, with the rule in the builder's words behind an (i).
- **Addressed mail is narrowed before filters.** An event that names its recipients (`CanonicalEvent.addressedTo`, a mail's `+tag`, via `agentAddressTag`) is narrowed to the bound agents it names first, counting a named agent as bound whatever its filters say; filters are applied after. So mail addressed to an agent whose filters reject it wakes nobody, rather than falling through to every other bound agent. If none of the named tags matches a bound agent, every bound agent wakes (a message delivered to nobody is lost once the poll watermark has moved). An agent with several bindings on the event fires when any one binding passes; it is logged as "filtered out" only when none does.
- **Glob matching is whole-string and iterative.** `matches` takes `*` (any run) and `?` (one char) and never builds a RegExp from a person's value. Gotcha fixed in PR #271: the matcher once checked the literal comparison before the `*` branch, so a `*` in the text consumed the pattern's star and `globMatches('a*', 'a*b')` returned false, silently dropping events whose subject or title contains `*`. The `*` branch must be tested before the literal compare; tests cover `a*` vs `a*b` and `*fix*` vs `wip* fix`.
- **No frontend code per connector.** The builder renders its "Only when" list from the field definitions alone. The event's scope (repository, channel, project, folder) is the first condition in that list, then the rules, joined by "and".
- **Shared evaluator.** The evaluator and validator live in `@velo/shared` (`utils/event-filters.ts`), used by both the API (which refuses an unknown field, an op the type does not take, or a value outside an enum) and the builder.
- **The builder's assistant can set them.** The agent composer lists each trigger event's filter fields, with their (i) text and enum labels, in its prompt and validates the filters it proposes with the same check; see [agent-composer-trigger-filters](/engineering/api/agent-composer-trigger-filters.md).

Conventions when adding filters to a connector:
- Declare only facts the payload already carries, or that the matcher already looks up. No extra vendor calls.
- Declare fields with `defineFilters([...])` (`shared/events/event-filters.ts`): it returns the event's `fields` for `@Event({ filters })` and a typed `facts()` every matcher passes its facts through, so a missing or misspelt key, or a value of the wrong type, is a compile error (a `list` is `string[]`, a `boolean` a boolean, anything else a string). Helpers: `filterField` (a field shared between sets), `textFact` (empty text reads as unknown), `namesFact` (names off a list: labels, tags, line items), `splitFact` (a separated string: Shopify's tags, Datadog's scope), and `set.unavailable()` for a failed lookup.
- Declare filters only on events with `trigger: true`; a drive-only event's binding has none. `shared/events/event-declarations.test.ts` holds every trigger event to declaring filters and every drive-only event to none, with unique keys per event and `options` only on non-empty `enum` fields. Per the same PR, Datadog `monitorRecovered` and Shopify `orderUpdated` / `productUpdated` are drive-only in code, so the connectors doc's trigger table drops them: Datadog's trigger event is `monitorTriggered` only, Shopify's are `orderCreated` and `refundCreated`.
- **Gotcha: renaming or removing a declared key or enum value breaks saved rules.** Saved rules name those keys and values, so such a change leaves them failing and the builder refusing to save the agent until someone edits it. `event-declarations.test.ts` snapshots every event's keys, types and enum values; update the snapshot only when that break is intended.
- An event's prompt declares only the params it uses. The same test file checks every event handler's prompt; PR #273 trimmed unused params from Google Cloud's closed alert and Sentry's resolved issue prompts, and Google Cloud's alert prompts now name the incident id.
- Use `enum` only for a set the vendor fixes (Linear's priority, Sentry's level). A value each workspace defines or renames (Jira's priority, a status, an incident type) is `text`, because a fixed option list would miss its values. Stated in `packages/api/src/connectors/CLAUDE.md`.
- Never declare the event's resource (repository, project, folder, channel) as a field. It is the scope, stored in the binding's `resources`; see [trigger-follows-agent-reach](/engineering/api/trigger-follows-agent-reach.md).
- An `address` field is what the sender wrote, so it is routing, not identity: [mail-sender-standing-vs-address-filter](/engineering/api/mail-sender-standing-vs-address-filter.md).

Fields by connector (trigger events):
- Email / Gmail / Outlook `received`: sender, recipient incl. To/Cc/Delivered-To with the `+tag` kept, subject, has attachments, sender standing colleague/external.
- Jira issue assigned: key, issue type, summary, labels, priority, reporter (the project is the scope, not a field).
- GitHub, the six events that can start a run: base/head branch, author, labels, title, draft, reviewer, command.
- Slack: channel message (message text, author, has files, thread reply); DM (text, author, has files); member joined (invited).
- Notion: comment (author type: person / integration / Notion AI); page created (author type, in a database).
- Asana assigned: task name, tags. Linear assigned: title, labels, priority (enum), status, assignee.
- Datadog monitor triggered: title, transition (enum), environment, tags.
- Sentry: issue created / regressed (title, level, priority, error type, culprit); alert (rule name, title, level, environment, tags, error type, culprit).
- PostHog error issue created / reopened / spiking: title, description.
- Google Cloud alert opened: policy, condition, severity (enum), resource, resource type, metric type.
- Shopify: order created (payment status (enum), customer email, tags, sales channel, shipping country, products); refund (note, products).
- incident.io: declared / status changed (name, type, status, status category, previous status); follow-up and escalation (title, priority); alert (title).

**Unverified as of the PR #273 merge (2026-12-16):** the PR body says these facts have not been checked against live deliveries, and a missing field reads as unknown, so a positive rule on one would fail: incident.io follow-up and escalation `priority`, Sentry issue `priority`, Linear `labels` / `state` / `assignee` on Issue webhooks, and Notion `data.parent.type` strings. Confirm against live payloads before relying on those filters.

See also [asana-assignment-trigger](/engineering/api/asana-assignment-trigger.md). Limits per binding: 20 rules, 50 values per rule, 200 characters per value.

## Timeline
- 2026-12-14: Introduced in PR #271 (open at time of writing; head 91c1e0f moved the folder, project and repository out of the fields and into the scope condition) (nturov-codo-tech, [veloworkai/velo#271](https://github.com/veloworkai/velo/pull/271)).
- 2026-12-14: Later pushes (head 5661037): filters now apply after addressed mail is narrowed, so mail for a filtered-out agent wakes nobody; glob matcher fixed to test `*` before the literal comparison after a High review finding that `globMatches('a*','a*b')` was false, fix and tests added, thread resolved (Nikita Turov / nturov-codo-tech, [veloworkai/velo#271](https://github.com/veloworkai/velo/pull/271), [review thread](https://github.com/veloworkai/velo/pull/271#discussion_r4912969271), [compare 69d937b...5661037](https://github.com/veloworkai/velo/compare/69d937b13327b973e26d6de1c93f910d204e7f01...5661037c1d0abedeba964af79faa398bded8eac6)). PR still open with a merge conflict with main.
- 2026-12-15: PR #271 merged into main. The last two pushes were a main-into-branch merge (clearing the conflict) and a tab-spacing tweak; no change to the filter design, and the final review found no open findings (Nikita Turov / nturov-codo-tech, [veloworkai/velo#271](https://github.com/veloworkai/velo/pull/271), [review summary](https://github.com/veloworkai/velo/pull/271#issuecomment-7698902959)).
- 2026-12-15: PR #272 merged: the builder's agent composer can now add and remove trigger filters, checked with the same `eventFilterProblem`; see [agent-composer-trigger-filters](/engineering/api/agent-composer-trigger-filters.md) (nturov-codo-tech, [veloworkai/velo#272](https://github.com/veloworkai/velo/pull/272)).
- 2026-12-15: PR #273 opened (open, unmerged): adds filter fields and facts for every remaining trigger-eligible connector event, a new test holding trigger events to declaring filters and drive-only events to none, and the rule that `enum` is for vendor-fixed sets only, with workspace-defined values (Jira priority, statuses, incident types) as `text`. The enum rule landed in the third push (nturov-codo-tech / Nikita Turov, [veloworkai/velo#273](https://github.com/veloworkai/velo/pull/273), [commit b8301a5](https://github.com/veloworkai/velo/commit/b8301a55a6d3664ce398035f2dd9e37c6174156d)).
- 2026-12-15: PR #273 (still open) head moved to 8c9dbdd: the declarations test was renamed `event-declarations.test.ts` and now holds both the filter rule and the prompt-params check, the old `event-filters.test.ts` was removed, and Slack's has-files fact was moved into one shared helper (Nikita Turov / nturov-codo-tech, [commit 89e822d](https://github.com/veloworkai/velo/commit/89e822d6ba9e1992c1c6a5d86edc4f2dfdf24041), [compare b8301a5...8c9dbdd](https://github.com/veloworkai/velo/compare/b8301a55a6d3664ce398035f2dd9e37c6174156d...8c9dbdd64848993d20911b120e2a36c83f9fbfcd), [veloworkai/velo#273](https://github.com/veloworkai/velo/pull/273)).
- 2026-12-15: PR #273 (still open) head moved to 818da92, hardening the filter system: new ops `not_matches`, `is_set`, `is_empty` and the match-any mode removed; `UNAVAILABLE_FACT` so a failed lookup fails every rule on it, negative ones included; a rule on a no-longer-declared field shows read-only in the builder and blocks save instead of being pruned; the resolver logs the first failing rule (warn for a removed field or failed lookup) and the Test panel marks events a draft would skip; the declarations test snapshots keys, types and enum values, so a rename or removal breaks saved rules. The PR body lists four facts as unverified against live payloads (Nikita Turov / nturov-codo-tech, [commit c30c94c](https://github.com/veloworkai/velo/commit/c30c94c5a1a2834dcee0542b0c16ba1378830371), [commit ff98cf1](https://github.com/veloworkai/velo/commit/ff98cf17474968530b3ed35905ddcb81dd4f9caf), [veloworkai/velo#273](https://github.com/veloworkai/velo/pull/273), [bot review summary](https://github.com/veloworkai/velo/pull/273#issuecomment-7736218262)).
- 2026-12-16: PR #273 "Trigger filters on every connector" merged into main at head 818da92 (merged by nturov-codo-tech). Everything described as proposed above is now shipped: filter fields for Slack, Notion, Asana, Linear, Datadog, Sentry, PostHog, Google Cloud, Shopify and incident.io; the new ops; `UNAVAILABLE_FACT`; typed `defineFilters` declarations; normalization on save; first-failing-rule logging. PR-reported testing: real deliveries on a local stack filtered correctly for Slack, Jira and Linear; unit suites passed (api 5780, frontend 1736, shared 484, agent 185). The four unverified facts above remained unverified at merge (nturov-codo-tech, [veloworkai/velo#273](https://github.com/veloworkai/velo/pull/273)).
