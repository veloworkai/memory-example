---
type: System
title: "Memory page: Connect your agent guide (Memory MCP URL)"
description: Every Memory page that has a vault gets a "Connect your agent" button in the page bar (MemoryMcpGuide; not offered while there is no vault).
tags:
  - frontend
  - memory
  - mcp
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-01
sources:
  - resource: https://github.com/veloworkai/velo/commit/2488b0f8a5c6b67fb0d33ad3f8b45bfdbc020750
  - resource: https://github.com/veloworkai/velo/pull/252
    title: veloworkai/velo#252
---
Every Memory page that has a vault gets a "Connect your agent" button in the page bar (`MemoryMcpGuide`; not offered while there is no vault). It opens a guide to the Memory MCP server at `/mcp/user`: the server URL, and how to add it to Claude Code (`claude mcp add --transport http velo-memory <url>`, then run `/mcp` and choose Authenticate), Claude (Settings › Connectors › Add custom connector), Cursor (`~/.cursor/mcp.json`) and any other MCP client that supports OAuth. Access is read-only to the company's notes, as the signed-in person. It was added in veloworkai/velo#252, which was still open on 2026-12-01.

The URL shown is the `resource` field of the server's RFC 9728 discovery document (`/.well-known/oauth-protected-resource/mcp/user`, read by `useMemoryMcpServer`). It is never built from `VITE_API_BASE_URL`, because it must be the exact string the server's OAuth audience is bound to ([authkit-audience-check](/engineering/api/authkit-audience-check.md)). That document answers 404 until the API has `WORKOS_MCP_RESOURCE` set; the guide then still opens, with the URL missing (placeholder text, copy disabled, snippets show `<server URL>`). The Platform API's own endpoint is separate: [platform-api](/engineering/api/platform-api.md).

## Timeline
- 2026-12-01: Guide added to the Memory pages (Shahaf Shaked, [commit 2488b0f](https://github.com/veloworkai/velo/commit/2488b0f8a5c6b67fb0d33ad3f8b45bfdbc020750), [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252), PR still open).
