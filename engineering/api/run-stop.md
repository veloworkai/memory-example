---
id: run-stop
title: "Stopping a run without archiving it (POST /runs/tasks/:id/stop)"
tags: [runs, agents, api, architecture, gotcha]
updated: 2026-12-19
sources:
  - https://github.com/veloworkai/velo/pull/290#issuecomment-7863109379
  - https://github.com/veloworkai/velo/pull/290
---
Shipped in veloworkai/velo#290 (merged 2026-12-19). While an agent is at work on a run, a Stop button takes Send's place in the run's message box (typing brings Send back). Stop cuts the agent's reply short **without archiving**: the run keeps its conversation, parks where it stands, and waits for the person's next message on the same container (a message within about 5 minutes runs on it) or for its step's events. Compare [[run-archive-state]] and [[run-messages]].

**How it works.**
- `POST /runs/tasks/:id/stop` stamps the wake's run row (`stop_requested_at`, `stopped_by`). It answers 409 while no wake is at work, and for a system agent's run or a test run.
- The container reads `stop: true` from `/messages`, aborts its running query and lingers. `/query` then parks the wake through `decideNext`'s stopped row (the answer is `wait` with `lingerMs`).
- However the container ends, the wake settles COMPLETED with `subtype: 'stopped'`.
- The reconciler stops a container still at work 15 seconds after the stop, which covers an agent image that predates the change.

**Gotcha: deploy skew.** The agent image must be redeployed with the API. With the new API and an old image, Stop still works, but only through the reconciler's kill after 15 seconds. See [[run-live-spend]] for the migration that shipped with it and [[runbook-drizzle-migration-deploy]].

## Timeline
- 2026-12-19: Stop a run shipped; the PR's walkthrough comment names the stop service, `decideNext`'s stopped row and the reconciler's 15s kill (shahafa / Shahaf Shaked, [veloworkai/velo#290](https://github.com/veloworkai/velo/pull/290), merged 2026-12-19; [walkthrough comment](https://github.com/veloworkai/velo/pull/290#issuecomment-7863109379)).
