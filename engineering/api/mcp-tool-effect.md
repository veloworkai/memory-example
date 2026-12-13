---
id: mcp-tool-effect
title: "Every MCP tool declares an effect: read or write"
tags: [mcp, convention, agents]
updated: 2026-12-13
sources:
  - https://github.com/veloworkai/velo/pull/261
---
Per PR #261 (merged 2026-12-13), every `@McpTool` must declare `effect: 'read' | 'write'`. The agent builder groups an agent's tools by it and can narrow a grant to reads only. See [[eval-sandbox]] for the test sandbox, which treats reads and writes differently.

## Timeline
- 2026-12-05: `effect` made mandatory on `@McpTool` (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261), open).
- 2026-12-13: PR #261 merged, so the mandatory `effect` is in force on main (shahafa, [veloworkai/velo#261](https://github.com/veloworkai/velo/pull/261)).
