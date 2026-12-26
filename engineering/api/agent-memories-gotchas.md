---
type: System
title: Agent memories - known limits and rollout caution
description: "Per PR #266 (merged 2026-12-08), the author lists these known limits of agent-memories."
tags:
  - memory
  - agents
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-08
sources:
  - resource: https://github.com/veloworkai/velo/pull/266
    title: veloworkai/velo#266
  - resource: https://github.com/veloworkai/velo/pull/266#issuecomment-7516084454
    title: veloworkai/velo#266
---
Per PR #266 (merged 2026-12-08), the author lists these known limits of [agent-memories](/engineering/api/agent-memories.md):
- A conversation keeps the list of memories it started with; later writes do not reach it.
- `MEMORY.md` lags a person's own GitHub commit until Velo's next commit to the folder (runs never read it).
- The 200-note cap can be passed by a few notes under concurrent creates.
- Secret masking is prefix-based, so a secret without a known prefix is not masked.
- Prompt injection: an agent-written `org` memory reaches every run's first prompt and nothing enforces that it holds for every agent. The guard is prompt wording only; the review bot's finding was resolved by a person (shahafa) when the PR merged with the guards as they were, and the risk remains; see [agent-memories-prompt-guards-not-trust-layer](/decisions/agent-memories-prompt-guards-not-trust-layer.md).

Rollout: with the merge, authored agents in every org with Memory on can start committing to `agent-memories/` in that org's vault repository. The author says a side-stack check is worth doing before prod.

## Timeline
- 2026-12-08: Known limits and rollout caution recorded in the PR description (nturov-codo-tech, [veloworkai/velo#266](https://github.com/veloworkai/velo/pull/266), open).
- 2026-12-08: Memory-poisoning risk through `org` memories added as a known limit; the bot kept it open after the author's prompt-guard reply (velo-github-connector[bot], [veloworkai/velo#266 comment](https://github.com/veloworkai/velo/pull/266#issuecomment-7516084454)).
- 2026-12-08: PR #266 merged; the poisoning review thread was resolved by shahafa with prompt guards only, so the limit stands (shahafa, [veloworkai/velo#266](https://github.com/veloworkai/velo/pull/266)).
