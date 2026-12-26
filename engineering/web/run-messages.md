---
type: System
title: Messaging an agent run (veloworkai/velo#244)
description: A person can write to an agent run from its run page.
tags:
  - runs
  - agents
  - temporal
  - migration
generated:
  by: process:velo-librarian
  at: 2026-11-30
sources:
  - resource: https://github.com/veloworkai/velo/pull/244
    title: veloworkai/velo#244
  - resource: https://github.com/veloworkai/velo/pull/237#issuecomment-7273731882
    title: veloworkai/velo#237
---
Shipped in veloworkai/velo#244, merged into main on 2026-11-30 (it replaced #237, which was closed unmerged because main moved to Drizzle). A person can write to an agent run from its run page. The message goes to that run's own instance (same agent, session and worktree while they last). A running agent takes it mid-turn. A parked, completed or failed run wakes to answer it and is left where it stood. An archived run and Velo's own agents refuse messages. The run page also draws the agent's steps as a graph beside the thread. One state machine: `runPhase` in `@velo/shared` (packages/shared/src/utils/run-phase.ts) tells a run at work from one waiting for a message, and every surface reads it. A message is `queued`, `delivered`, `answered` or `failed`. A failing answer never changes how the run's work ended, and no message is dropped by a failure.

Gotchas when deploying:
- Migration `20261129140946_run_messages` locks four tables (`agent_instances`, `agent_instance_events`, `agent_instance_runs`, `agent_audit_logs`) until its backfill and two index builds finish. Check `count(*)` on the first two in production and deploy off-peak. See [runbook-deploy](/ops/runbook-deploy.md).
- The workflow changes sit behind four `patched()` markers; main's workflow code had none. During a rolling deploy, an old worker that picks up a history a new worker has marked fails its workflow tasks until a new worker takes it.
- Not tested at merge: the run page by eye, a failing answer end to end through Temporal, and the ECS runtime (linger and archive-kill ran on Docker only).

## Timeline
- 2026-11-30: Created from the PR description. #244 opened as the Drizzle port of #237 (nturov-codo-tech, [veloworkai/velo#244](https://github.com/veloworkai/velo/pull/244)). #237 closed unmerged ([comment](https://github.com/veloworkai/velo/pull/237#issuecomment-7273731882)).
- 2026-11-30: Push to #244 (eca17d6): runPhase and message states moved into shared, and a failed answer no longer changes how a run's work ended (nturov-codo-tech, [veloworkai/velo#244](https://github.com/veloworkai/velo/pull/244)).
- 2026-11-30: #244 merged into main; header changed from "proposed" to shipped (nturov-codo-tech, [veloworkai/velo#244](https://github.com/veloworkai/velo/pull/244)).
