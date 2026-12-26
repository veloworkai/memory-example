---
type: Incident
title: "Incident: prod worker hung on an in-process git clone"
description: A memory-collecting run sat in setup for over an hour and hung the whole prod worker.
tags:
  - incident
  - worker
  - git
  - reliability
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/pull/295
    title: veloworkai/velo#295
---
Axioma's memory-collecting run sat in setup for over an hour and hung the whole prod worker. There were no logs, Temporal heartbeats failed and database connections dropped, so every org's runs and schedules stalled until someone restarted the worker by hand. The incident date is not stated in the source.

**Cause.** Repos were cloned in-process with isomorphic-git. One clone of the 83 MB `popular-saas-app` repo left the 1 GB worker about 500 MB heavier for good, and the next refresh hit the memory limit. There was no ECS health check, so nothing replaced the worker.

**Fix.** Clones now run as `git` child processes, and the worker has a liveness health check: see [clone-repos-with-git-child-process](/decisions/clone-repos-with-git-child-process.md). Follow-ups named in the PR but not done there: a heartbeat on `prepareTurn` (its timeout is 50 minutes), a cap on concurrent clones, and a timeout on the instance clone.

**If a run is stuck in setup.** The PR added a "stuck in setup" checklist to the prod-debug skill; its contents are not recorded here.

## Timeline
- 2026-12-19: Incident and fix described in PR #295 (shahafa, [veloworkai/velo#295](https://github.com/veloworkai/velo/pull/295), merged 2026-12-19).
