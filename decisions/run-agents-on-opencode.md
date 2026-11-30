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
- The migration adds `session_id` and keeps the old `sdk_session_id` column, so api and worker tasks of the previous release keep working while a deploy rolls. The release after this one drops `sdk_session_id`. Parked runs start a fresh conversation, with state, artifacts and node intact.
- Pricing: runs are priced from the catalogue built into opencode, never a fresh fetch (`OPENCODE_DISABLE_MODELS_FETCH=1`). Prices change only with an opencode bump, and a wake needs no network to start (an air-gapped on-prem start does not wait on the fetch). A subscription run reports $0: the claude-agent provider reports the subscription's own cost rather than pricing tokens from the catalogue (found with a real subscription run; an earlier version of this note said subscription runs were estimated at the API price).
- Bedrock runs the same 5.5 models as the API key, through the us, eu or au inference profile where the region is in one, else global. It had mapped every tier to the 4.5 ids, which opencode's catalogue does not list (no Sonnet 4.5, and no Opus 4.5 in the live one), so a Bedrock wake failed before its first prompt.
- opencode runs a subagent in a background child session. A query follows every session created under it (spend and tool calls, never text or failures) and waits until the whole family is idle; a failed compaction's spend is counted too, and opencode automations are off.
- `OPENCODE_DISABLE_PROJECT_CONFIG` also dropped the repo's AGENTS.md, CLAUDE.md and `.claude/skills`, so agents ran without the repo's conventions. Velo's config now names them by path. Plugins, tools and MCP servers from the repo still never load.
- Node's fetch gives up after 300s without headers or with a silent body. `session.wait` answers only when the session is idle, so every query past five minutes was reported failed while opencode kept working. The opencode client now fetches through an undici dispatcher with no timeouts (loopback only).
- The agent's shell tool inherited `OPENCODE_SERVER_PASSWORD` and the config, so a command could drive opencode's API (rewrite the agent's permissions, add an MCP server) and reach the org's model credential, which is not run-scoped. opencode's shell setting now points at `velo-shell`, which unsets them and keeps `VELO_MCP_TOKEN` for connector downloads.
- A tool call whose naming event was lost reaches the transcript as 'unknown'; api redacts it whole, because it may have been a vault tool.
- Cutover plan: on merge `deploy-agent` (:latest) and `deploy-api` (migration, api, worker) fire separately, and until both finish runs record nothing. Plan: pause runs, deploy the api, deploy the agent, smoke-test, unpause.
- Open before merge: end-to-end run, amd64/Fargate smoke test (only arm64 tested), an end-to-end Bedrock run under opencode (the Bedrock model mapping is fixed, per the Bedrock item above), and confirming agent tasks can reach models.dev (pricing no longer fetches from it, per the pricing item above).

See [[velo-agents-for-ticket-work]] for how agents are used.

## Timeline
- 2026-11-30: Created from the PR description. Head pushed from 90f190e to c8216ba; the push diff was not read (nturov-codo-tech pushed; PR author shahafa, [veloworkai/velo#230](https://github.com/veloworkai/velo/pull/230)).
- 2026-11-30: Head pushed c8216ba to ed21e23 (five commits). The migration no longer renames and clears `sdk_session_id`; it adds `session_id` beside it and a later release drops the old column. Added the pricing-from-built-in-catalogue decision and the project-config, fetch-timeout, shell-secrets and unnamed-tool-call-redaction gotchas (Nikita Turov, commits 719bc5b, 456cf53, 05f0429, ed21e23 on [veloworkai/velo#230](https://github.com/veloworkai/velo/pull/230)).
- 2026-11-30: Head pushed ed21e23 to 9de926e. A real subscription run reported $0, which supersedes the earlier "estimated at API price" statement. Added the Bedrock 5.5 model mapping and the subagent child-session accounting (Nikita Turov, commits aa1741c, ae91c31, f6981d9 on [veloworkai/velo#230](https://github.com/veloworkai/velo/pull/230)).
