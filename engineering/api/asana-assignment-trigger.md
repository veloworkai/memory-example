---
type: System
title: Asana assignment trigger fires only for the agent's tasks
description: Before it, the Asana "assigned" trigger matched every assignee change in the workspace, to anyone, including an unassignment.
tags:
  - asana
  - connectors
  - triggers
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-16
sources:
  - resource: https://github.com/veloworkai/velo/pull/273
    title: veloworkai/velo#273
  - resource: https://github.com/veloworkai/velo/compare/8c9dbdd64848993d20911b120e2a36c83f9fbfcd...818da92cda6f6e318c6e3b7552252b67870482b8
  - resource: https://github.com/veloworkai/velo/commit/374328489e55541485cf64ffd7197f2ca17d3755
---
Shipped in PR #273 (merged 2026-12-16). Before it, the Asana "assigned" trigger matched every assignee change in the workspace, to anyone, including an unassignment. It now matches only when the new assignee is the connection's agent user: the delivery's `new_value` gid, or, when the delivery names none, the assignee of the task the matcher already fetches. This is how Jira's assignment trigger already behaves.

- **Fails closed.** If the connection names no agent user, nothing matches. If the delivery names no assignee and the task fetch fails, nothing matches either. Neither path logs anything, so an operator whose Asana assignment triggers stop firing gets no signal. A bot review on the PR suggested a debug or warn log on the missing-agent-user path (low finding, still open at merge).
- **A failed task fetch fails every filter on the task.** The facts (task name, tags) come from that same fetch. When it fails they are reported as `UNAVAILABLE_FACT`, so any filter rule on them fails, negative ones too: a rule such as "tags do not contain wontfix" cannot pass because Velo could not read the task. See [trigger-event-filters](/engineering/api/trigger-event-filters.md). A project-scoped trigger also misses such an event, since the project comes from the same fetch; an org-wide trigger with no filters still fires.
- **Assignee is not a filter.** The task fetch (`opt_fields`) reads project, name, tags and the assignee gid. Task name and tags are the declared filter fields; an earlier push had an `assignee` filter and the later push removed it, since the trigger itself already means "assigned to the agent". Gate and filter field set: see [trigger-event-filters](/engineering/api/trigger-event-filters.md).
- **Routing is on assignee, not actor.** `actorIds` stays empty, so a human assigning a task to the agent does not self-filter.

If the trigger seems dead, check that the Asana connection has an agent user set.

## Timeline
- 2026-12-15: Gate added in PR #273 (open): Asana assignment trigger starts only for tasks assigned to the connection's agent user, replacing the workspace-wide match (Nikita Turov / nturov-codo-tech, [commit 3743284](https://github.com/veloworkai/velo/commit/374328489e55541485cf64ffd7197f2ca17d3755), [veloworkai/velo#273](https://github.com/veloworkai/velo/pull/273)).
- 2026-12-15: PR #273 head moved to 818da92: a failed Asana task fetch now reports the task facts as unavailable, so any filter on them fails the event, negative rules included (Nikita Turov / nturov-codo-tech, [compare 8c9dbdd...818da92](https://github.com/veloworkai/velo/compare/8c9dbdd64848993d20911b120e2a36c83f9fbfcd...818da92cda6f6e318c6e3b7552252b67870482b8), [veloworkai/velo#273](https://github.com/veloworkai/velo/pull/273)).
- 2026-12-16: PR #273 merged into main; the gate is now live. The silent-drop log suggestion was still open at merge (nturov-codo-tech, [veloworkai/velo#273](https://github.com/veloworkai/velo/pull/273)).
