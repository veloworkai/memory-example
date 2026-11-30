---
id: run-agents-on-opencode
title: "Run agents on opencode instead of the Claude Agent SDK (veloworkai/velo#230)"
tags: [agents, opencode, infra, decision]
updated: 2026-11-30
sources:
  - https://github.com/veloworkai/velo/pull/230
---
Proposed in veloworkai/velo#230 (draft, not merged when recorded; conflicts with main): the agent container swaps the Claude Agent SDK for opencode, started as one `opencode serve` per wake and driven over `@opencode/client`. Reason: the SDK runs only Anthropic models, while opencode runs any provider's. Providers stay Anthropic (API key or Claude subscription) and Bedrock for now; OpenAI and choosing a model in Settings come in follow-up PRs.

Gotchas and changes:
- opencode's SQLite database uses WAL mode, which is unsafe on EFS, so it never leaves the container. The session is exported to the session store as JSON after every query and imported on the next wake.
- The session mount moves from `/velo/.claude` to `/velo/session` (env `VELO_SESSION_DIR`).
- The migration renames `sdk_session_id` to `session_id` and clears it. Parked runs start a fresh conversation, with state, artifacts and node intact.
- Cutover plan: on merge `deploy-agent` (:latest) and `deploy-api` (migration, api, worker) fire separately, and until both finish runs record nothing. Plan: pause runs, deploy the api, deploy the agent, smoke-test, unpause.
- Open before merge: end-to-end run, amd64/Fargate smoke test (only arm64 tested), Bedrock under opencode, and confirming agent tasks can reach models.dev.

See [[velo-agents-for-ticket-work]] for how agents are used.

## Timeline
- 2026-11-30: Created from the PR description. Head pushed from 90f190e to c8216ba; the push diff was not read (nturov-codo-tech pushed; PR author shahafa, [veloworkai/velo#230](https://github.com/veloworkai/velo/pull/230)).
