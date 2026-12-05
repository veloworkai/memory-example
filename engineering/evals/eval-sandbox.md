---
id: eval-sandbox
title: "Eval sandbox: what a test run records, replays and refuses"
tags: [evals, mcp, gotcha, security]
updated: 2026-12-05
sources:
  - https://github.com/veloworkai/velo/pull/261
---
Per PR #261 (open as of 2026-12-05), test runs ([[agent-evals-overview]]) call tools through the MCP sandbox `EVAL_SANDBOX`. It records connector writes instead of sending them, records reads for a kept case so they can be replayed, and refuses `credentials.*`. A call it refuses writes no audit row. Sandboxed reads are recorded with their full args, so grading and replay see what was sent. A read that failed or was cut short is never replayed and never kept in a case's fixtures, so a failure is not replayed as success. A saved case replays recorded reads and a live case sends them.

Gotcha: tool results are kept whole in `eval_tool_calls` and in case fixtures, including fields the audit log redacts, because replaying a read needs its result. `packages/api/src/evals/CLAUDE.md` says so. An earlier version stored blocked writes' args through `auditRedact`, which made criteria and `argsInclude` checks about a message body impossible to pass. The PR author left it as a product call whether keeping unredacted results is acceptable (open as of 2026-12-05).

## Timeline
- 2026-12-05: Sandbox recorded reads with their full args and stopped replaying failed or truncated reads; unredacted tool results kept in `eval_tool_calls` flagged as an open product decision (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261), open).
