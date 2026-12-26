---
type: System
title: "Eval sandbox: what a test run records, replays and refuses"
description: "Per PR #261 (merged 2026-12-13), test runs (agent-evals-overview) call tools through the MCP sandbox EVAL_SANDBOX."
tags:
  - evals
  - mcp
  - gotcha
  - security
generated:
  by: process:velo-librarian
  at: 2026-12-13
sources:
  - resource: https://github.com/veloworkai/velo/pull/261
    title: veloworkai/velo#261
---
Per PR #261 (merged 2026-12-13), test runs ([agent-evals-overview](/engineering/evals/agent-evals-overview.md)) call tools through the MCP sandbox `EVAL_SANDBOX`. The MCP adapter routes every call of a sandboxed principal (set from the instance's `kind`) through it, and a sandboxed call with no sandbox bound is refused, so a process that forgot the module fails closed.

What it does with each call:
- `workflow.*` and `runs.*` are sent: they move or read the test run itself.
- `memory.*` is sent and never recorded, since no vault data rests in Postgres.
- `credentials.*` is refused and recorded, because a secret in the container would escape the sandbox.
- A connector write is recorded and not sent; the agent is told it succeeded.
- A live read is sent (and audited like any call, since it reached the platform on the org's credentials) and its result recorded for a case to replay.
- A saved read is answered from the case's recorded reads, else "not available".

A call it does not send writes no audit row. Sandboxed reads are recorded with their full args, so grading and replay see what was sent. A read that failed or was cut short is never replayed and never kept in a case's fixtures, so a failure is not replayed as success.

Gotcha: the sandbox covers only calls made through MCP, not anything the container does itself. A test run's checkout is a real clone and `web` fetches are real. The container holds no credential to push or post with, and proof publishing is skipped for `EVAL` instances.

Gotcha: tool results are kept whole in `eval_tool_calls` and in case fixtures, including fields the audit log redacts, because replaying a read needs its result. `packages/api/src/evals/CLAUDE.md` says so, and this shipped as the behavior with the merge. An earlier version stored blocked writes' args through `auditRedact`, which made criteria and `argsInclude` checks about a message body impossible to pass. The PR author had left it as a product call whether keeping unredacted results is acceptable (open as of 2026-12-05); the merged PR description states it as the standing behavior.

## Timeline
- 2026-12-05: Sandbox recorded reads with their full args and stopped replaying failed or truncated reads; unredacted tool results kept in `eval_tool_calls` flagged as an open product decision (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261), open).
- 2026-12-08: Added the per-call handling list (`workflow.*`/`runs.*`/`memory.*` sent, `credentials.*` refused, fail-closed when no sandbox is bound) and the gotcha that checkout clones and `web` fetches in a test run are real, from `packages/api/src/evals/CLAUDE.md` at the PR head 08dfa9a (Shahaf Shaked, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261), open).
- 2026-12-13: PR #261 merged; its final description restates that tool results stay whole in `eval_tool_calls` and case fixtures, including fields the audit log redacts (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261)).
