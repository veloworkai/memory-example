---
type: Decision
title: Web Search For Agent Runs
description: Velo's api offers agent runs a web MCP scope with one tool, web.search, backed by Parallel's search API (fast mode, about $1 per 1,000 searches).
tags:
  - agents
  - mcp
  - web-search
  - parallel
generated:
  by: process:velo-librarian
  at: 2026-11-30
sources:
  - resource: https://github.com/veloworkai/velo/pull/242
    title: veloworkai/velo#242
---
Velo's api offers agent runs a `web` MCP scope with one tool, `web.search`, backed by Parallel's search API (`fast` mode, about $1 per 1,000 searches). Velo pays with its own key, billed through the AWS Marketplace Parallel subscription. The key is `API_KEY` at `/global/parallel/` in Infisical, Production. It stays in the api and never enters the agent container. The tool is hidden wherever no key is set (on-prem, local), so no agent is offered a tool that always fails. Each result has `url`, `title`, `published` and excerpts relevant to the agent's objective, capped at 3,000 characters per result. Every search is audited on the run's steps: rows keep queries and URLs, and excerpts are reduced to length and digest. Failures give the agent a plain message (retry, rephrase, or carry on without search), and the thrown error never includes the axios error, which holds the key header. Code lives in `packages/api/src/mcp/web/`, next to the `credentials` scope. Nothing caps searches per run or per org. Vendor details are in [vendor-parallel](/ops/vendor-parallel.md).

Why: the opencode migration (#230) loses the Claude Agent SDK's built-in web search, and opencode's own `websearch` waits 60 s for an answer nobody gives and then fails. This tool works with every model provider.

Open issue (undecided): Memory agents (Librarian, Dreamer) also get the tool. A query built from vault note text would be stored in `agent_audit_logs` and in the run transcript. That conflicts with Memory's rule that no vault-derived text is stored in Postgres. Options named in the PR, not chosen: redact `objective`/`queries` for all callers, or hide the tool from those two agents. The transcript already stores other unredacted tool inputs the same way.

Status: merged into main on 2026-11-30 (veloworkai/velo#242). opencode's own `websearch` is denied in #230, so `web.search` is the agent's only search.

## Timeline
- 2026-11-29: Decision proposed and described, with the open Memory-agent audit concern raised (shahafa, veloworkai/velo#242 "Add web.search: Velo-paid web search for agent runs").
- 2026-11-30: PR merged into main; the Memory-agent audit concern remains open and nothing caps searches (nturov-codo-tech, [veloworkai/velo#242](https://github.com/veloworkai/velo/pull/242)).
