---
type: System
title: A trigger's scope follows the agent's reach (scopable / followsReach)
description: "Merged in PR #271 (2026-12-15): the agent pane's resource checklist (the \"reach\", definition.context) is the one place a connector's resources are picked."
tags:
  - connectors
  - events
  - agents
  - triggers
  - architecture
generated:
  by: process:velo-librarian
  at: 2026-12-18
sources:
  - resource: https://github.com/veloworkai/velo/pull/280
    title: veloworkai/velo#280
  - resource: https://github.com/veloworkai/velo/pull/271#issuecomment-7698866361
    title: veloworkai/velo#271
  - resource: https://github.com/veloworkai/velo/pull/271
    title: veloworkai/velo#271
---
Merged in PR #271 (2026-12-15): the agent pane's resource checklist (the "reach", `definition.context`) is the one place a connector's resources are picked. A trigger follows it. An event starts a run only from a resource the agent reaches, and the trigger's repository (channel, project) condition only narrows within the reach; its options are the reached resources.

- **Stored data is unchanged.** The scope stays in each binding's `resources`, which the resolver matches as before. The builder settles it on load: a scoped resource outside the reach joins the reach, and a scope equal to the reach reads as no condition. On save, a binding with no condition on a connector whose reach is narrowed is stored scoped to the reach.
- **Rollout gotcha.** A live agent with a narrowed reach and an unscoped trigger keeps firing on any repo until someone saves it in the builder.
- **Empty reach (Everything) at run time.** An empty reach reads as "Everything" in the builder. At run time it still clones and lists no repository except the event's own, by design (cloning every repo on each run would be slow). The credential gap that came with it is fixed: since PR #280 (merged 2026-12-18) an authored agent on Everything may read the credentials of a granted connector's resources and sees their names in the first prompt. See [builder-everything-reach](/engineering/api/builder-everything-reach.md). Still open: saved drafts include a removed `repo` field, which fails validation (review-bot note on #271).

`@Event` options that govern this:
- `scopable: false` when the event's `artifactResourceRef` can never equal a synced resource's id, so a scope on it could never match. Examples: a Slack DM's `im` channel, a Shopify order or refund, a Notion page that is only now created. The builder derives a trigger's scope from the reach only for scopable events, and Memory drops a scope saved against a non-scopable one. PR #271 marks Shopify `orderCreated` / `refundCreated` and Notion `pageCreated` this way. A stored scope on them is left as is, since it never matched before.
- `followsReach: false` keeps a scopable event off the agent's reach, so with no condition of its own it stays org-wide. Set it where the event's resource is not one the agent picks to work on. Mail uses it: only the watched folder sends events, whatever folders the agent may read. The catalog exposes it only when false.

Related: [trigger-event-filters](/engineering/api/trigger-event-filters.md) (the scope is the first condition in the same "Only when" list), [connector-events-unavailable](/engineering/api/connector-events-unavailable.md), [builder-everything-reach](/engineering/api/builder-everything-reach.md).

## Timeline
- 2026-12-14: Introduced in PR #271 (open at time of writing; added in its latest push, "Trigger follows the agent's reach; conditions as one list") (nturov-codo-tech, [veloworkai/velo#271](https://github.com/veloworkai/velo/pull/271)).
- 2026-12-15: PR #271 merged into main with this behaviour unchanged; the empty-reach run-time bug is listed as a separate fix not in the PR (Nikita Turov / nturov-codo-tech, [veloworkai/velo#271](https://github.com/veloworkai/velo/pull/271), [PR description](https://github.com/veloworkai/velo/pull/271#issuecomment-7698866361)).
- 2026-12-18: The empty-reach gap also covers credentials and the first prompt's resource list; a fix is proposed, PR open (shahafa / Shahaf Shaked, [veloworkai/velo#280](https://github.com/veloworkai/velo/pull/280)).
- 2026-12-18: PR #280 merged: the credentials and first-prompt part of the empty-reach gap is fixed; checkouts stay limited to the trigger's repo by design (shahafa / Shahaf Shaked, [veloworkai/velo#280](https://github.com/veloworkai/velo/pull/280)).
