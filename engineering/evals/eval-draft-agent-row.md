---
type: System
title: A new agent's tests live on a hidden DRAFT agent row
description: "Per PR #261 (merged 2026-12-13), test cases belong to an agent (agent-evals-overview)."
tags:
  - evals
  - architecture
  - agents
  - data-model
generated:
  by: process:velo-librarian
  at: 2026-12-13
sources:
  - resource: https://github.com/veloworkai/velo/pull/261
    title: veloworkai/velo#261
---
Per PR #261 (merged 2026-12-13), test cases belong to an agent ([agent-evals-overview](/engineering/evals/agent-evals-overview.md)). A new agent has no row yet, so its first test creates one with `agents.kind = 'DRAFT'` and `enabled = false`. It is listed nowhere (`listAgents` and `requireRow` skip it) and matched by no trigger. The builder keeps its id as `draftAgentId`, and each later test updates the row's fields.

Deploy sends `draftAgentId` on `POST /agents`, which promotes the row to `USER` (`packages/api/src/agents/draft-agent.ts`). The id stays, so the cases stay with it. If the deploy then fails, the row is demoted back to `DRAFT`. A draft that is never deployed stays as a hidden row, and deleting it is not offered. System agents are never tested (`eval-agent.ts` refuses them).

## Timeline
- 2026-12-08: Recorded the `DRAFT` row's lifecycle (hidden, promoted on Deploy keeping its id and cases, demoted on failed deploy, system agents refused) from `packages/api/src/evals/CLAUDE.md` and `packages/api/CLAUDE.md` at the PR head 08dfa9a (Shahaf Shaked, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261), open).
- 2026-12-13: PR #261 merged; the PR description still states that a new agent's cases live on a hidden `DRAFT` row which Deploy promotes (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261)).
