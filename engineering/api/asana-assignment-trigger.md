---
id: asana-assignment-trigger
title: "Asana assignment trigger fires only for the agent's tasks"
tags: [asana, connectors, triggers, gotcha]
updated: 2026-12-15
sources:
  - https://github.com/veloworkai/velo/commit/374328489e55541485cf64ffd7197f2ca17d3755
  - https://github.com/veloworkai/velo/pull/273
---
Proposed in PR #273 (open, not merged at time of writing). Today the Asana "assigned" trigger matches every assignee change in the workspace, to anyone, including an unassignment. The PR narrows it so it matches only when the new assignee is the connection's agent user: the delivery's `new_value` gid, or, when the delivery names none, the assignee of the task the matcher already fetches. This is how Jira's assignment trigger already behaves.

- **Fails closed.** If the connection names no agent user, nothing matches. If the delivery names no assignee and the task fetch fails, nothing matches either. Neither path logs anything, so an operator whose Asana assignment triggers stop firing gets no signal. A bot review on the PR suggested a debug or warn log on the missing-agent-user path (low finding, still open).
- **Assignee is not a filter.** The task fetch (`opt_fields`) reads project, name, tags and the assignee gid. Task name and tags are the declared filter fields; an earlier push had an `assignee` filter and the later push removed it, since the trigger itself already means "assigned to the agent". Gate and filter field set: see [[trigger-event-filters]].
- **Routing is on assignee, not actor.** `actorIds` stays empty, so a human assigning a task to the agent does not self-filter.

If the trigger seems dead after this ships, check that the Asana connection has an agent user set.

## Timeline
- 2026-12-15: Gate added in PR #273 (open): Asana assignment trigger starts only for tasks assigned to the connection's agent user, replacing the workspace-wide match (Nikita Turov / nturov-codo-tech, [commit 3743284](https://github.com/veloworkai/velo/commit/374328489e55541485cf64ffd7197f2ca17d3755), [veloworkai/velo#273](https://github.com/veloworkai/velo/pull/273)).
