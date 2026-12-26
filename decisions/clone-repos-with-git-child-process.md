---
type: Decision
title: Clone repos with a git child process, not isomorphic-git (veloworkai/velo#295)
description: The worker clones repos by running git as a child process (workspace/git-clone.ts), not with the in-process isomorphic-git library, which is removed.
tags:
  - decision
  - worker
  - git
  - infra
  - reliability
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/pull/295
    title: veloworkai/velo#295
---
The worker clones repos by running `git` as a child process (`workspace/git-clone.ts`), not with the in-process isomorphic-git library, which is removed. Reason: in-process cloning hung the prod worker, see [incident-worker-hang-in-process-git-clone](/ops/incident-worker-hang-in-process-git-clone.md).

- The pack streams to disk, and the child is killed after 10 minutes.
- A fresh clone is staged and renamed into place, with no working tree. A refresh is one fetch.
- `git-env.ts` is shared with the PR-refs fetch.

**Worker health check.** While its Temporal worker is `RUNNING`, the worker touches `/tmp/velo-worker-alive` every 15 seconds. The `velo-worker` task definition's `healthCheck` fails when the file is more than 90 seconds stale, so ECS replaces a worker that stops making progress. Before this there was no health check and nothing replaced a hung worker. Worker memory went from 1 GB to 2 GB. The health check comes from Terraform and must roll out after the code that writes the file: see [deploy-pipeline](/engineering/infra/deploy-pipeline.md).

## Timeline
- 2026-12-19: Clones moved to `git` child processes, isomorphic-git removed, worker health check and 2 GB memory added (shahafa, [veloworkai/velo#295](https://github.com/veloworkai/velo/pull/295), merged 2026-12-19).
