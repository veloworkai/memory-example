---
type: System
title: "Stateless MCP: GET streams need a lifetime"
description: On the person-facing MCP endpoints (/mcp/user, and /mcp/platform from veloworkai/velo#252), GET is served rather than rejected, because Claude Code 2.1.84+ opens a GET SSE stream on connect and treats a 405 as a failed server.
tags:
  - api
  - mcp
  - gotcha
  - security
generated:
  by: process:velo-librarian
  at: 2026-12-01
sources:
  - resource: https://github.com/veloworkai/velo/pull/252
    title: veloworkai/velo#252
---
On the person-facing MCP endpoints (`/mcp/user`, and `/mcp/platform` from veloworkai/velo#252), GET is served rather than rejected, because Claude Code 2.1.84+ opens a GET SSE stream on connect and treats a 405 as a failed server. In stateless mode the SDK never closes that stream from its side: there is no session to expire, and its one-stream-per-session check is per transport while every request builds a fresh one. So a stream lives until the client disconnects, holding a socket, a server, a transport and a 15s keep-alive interval, and an attacker simply never disconnects. The rate limiter counts an open once and its window resets, so it bounds how fast streams are opened, never how many are held.

Fix: the shared `serveStatelessMcp` (in `packages/api/src/mcp/user/serve-stateless.ts`) destroys the response of a GET after 60 seconds (`SSE_STREAM_TTL_MS`), long enough that a client using the stream re-opens it without noticing. It is the only thing that reclaims a stream. See [platform-api](/engineering/api/platform-api.md).

## Timeline
- 2026-12-01: Lifetime logic moved out of the `/mcp/user` controller into the shared `serveStatelessMcp` for reuse by `/mcp/platform` (Shahaf Shaked, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252), PR still open).
