---
type: Decision
title: Run agents on opencode instead of the Claude Agent SDK (veloworkai/velo#230)
description: "Merged into main on 2026-11-30 (veloworkai/velo#230): the agent container swaps the Claude Agent SDK for opencode, started as one opencode serve per wake and driven over @opencode/client."
tags:
  - agents
  - opencode
  - infra
  - decision
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/pull/296
    title: veloworkai/velo#296
  - resource: https://github.com/veloworkai/velo/pull/230
    title: veloworkai/velo#230
---
Merged into main on 2026-11-30 (veloworkai/velo#230): the agent container swaps the Claude Agent SDK for opencode, started as one `opencode serve` per wake and driven over `@opencode/client`. Reason: the SDK runs only Anthropic models, while opencode runs any provider's. Providers stay Anthropic (API key or Claude subscription) and Bedrock for now; OpenAI and choosing a model in Settings come in follow-up PRs.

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
- Model mapping: a Claude subscription runs `claude-agent/<tier>` (reports $0), an API key runs `anthropic/claude-<tier>-5-5`, and Bedrock runs the 5.5 model through the region's profile. `model_usage` is keyed by the tier's Anthropic id on every provider.
- Compaction before a park is Velo's own and keeps #207's focus. A summary prompt runs, then the session is recreated under the same id from the summary. The summary waits in the session inbox, so the session store also keeps `pending`. Compaction drops step procedures and keeps findings.
- Velo's config is applied last, repo `opencode.json` files are ignored, free models and session sharing are off, and the `question` tool is denied because it would hang a run. Repo instruction files that resolve outside the worktree are not loaded.
- `velo-shell` keeps secrets out of agent commands by accident, not by force: the same uid can read /proc/<pid>/environ. Subagents may start subagents, bounded by the wake deadline. opencode's own `websearch` is denied, so [web-search-for-agent-runs](/decisions/web-search-for-agent-runs.md) is the only search.
- Cutover (short downtime agreed): pause every agent Temporal Schedule, wait until nothing is RUNNING, merge, wait for both `deploy-api` and `deploy-agent`, smoke-test an API-key run, a Bedrock run and a park-and-wake run, then unpause. A run started while only one deploy has finished can lose its transcript.
- Open after merge: Bedrock 5.5 is unverified on a live account (the only key at hand was rejected by AWS, on main too). To verify, set Amazon Bedrock with a valid ABSK key in eu-central-1 in Settings > Model on an account with Claude 5.5 access, and remove any Claude Code token because it outranks Bedrock. Expect COMPLETED, `model_usage` keyed `claude-<tier>-5-5` and non-zero cost. Also check eu-west-2, which may not be a source region for the `eu.` profiles. The emulated amd64 smoke test passed.
- Client and server versions differ: `@opencode/client` is at 2.6.4 while the image's `opencode` stays pinned at 2.4.1 (`OPENCODE_VERSION`). Every client call the agent makes (model and skill lists, session create, synthetic, inbox list and cancel, a steered prompt, interrupt, wait, export, import, remove, the event stream) was run against a local 2.4.1 server and worked. No real model turn ran there, so the text and tool events of a live run under this pairing were untested, and the real-run check of the Smoke Test agent on the rebuilt `velo-agent` image was left unchecked at merge.

See [velo-agents-for-ticket-work](/decisions/velo-agents-for-ticket-work.md) for how agents are used.

## Timeline
- 2026-11-30: Created from the PR description. Head pushed from 90f190e to c8216ba; the push diff was not read (nturov-codo-tech pushed; PR author shahafa, [veloworkai/velo#230](https://github.com/veloworkai/velo/pull/230)).
- 2026-11-30: Head pushed c8216ba to ed21e23 (five commits). The migration no longer renames and clears `sdk_session_id`; it adds `session_id` beside it and a later release drops the old column. Added the pricing-from-built-in-catalogue decision and the project-config, fetch-timeout, shell-secrets and unnamed-tool-call-redaction gotchas (Nikita Turov, commits 719bc5b, 456cf53, 05f0429, ed21e23 on [veloworkai/velo#230](https://github.com/veloworkai/velo/pull/230)).
- 2026-11-30: Head pushed ed21e23 to 9de926e. A real subscription run reported $0, which supersedes the earlier "estimated at API price" statement. Added the Bedrock 5.5 model mapping and the subagent child-session accounting (Nikita Turov, commits aa1741c, ae91c31, f6981d9 on [veloworkai/velo#230](https://github.com/veloworkai/velo/pull/230)).
- 2026-11-30: PR marked ready for review and merged into main; open items reduced to live Bedrock verification (nturov-codo-tech, [veloworkai/velo#230](https://github.com/veloworkai/velo/pull/230)).
- 2026-12-19: Dependency upgrade merged with `@opencode/client` 2.4.5 → 2.6.4 and the image's opencode left at 2.4.1; client calls checked against a local 2.4.1 server only, with the real-run Smoke Test item unchecked (shahafa, [veloworkai/velo#296](https://github.com/veloworkai/velo/pull/296), merged 2026-12-19).
