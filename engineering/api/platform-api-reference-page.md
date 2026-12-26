---
type: System
title: Platform API reference page (/v1/docs, Scalar)
description: GET /v1/docs (public) renders the Platform API's OpenAPI document with Scalar, so a key can be pasted and an operation tried (platform-api).
tags:
  - api
  - security
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-02
sources:
  - resource: https://github.com/veloworkai/velo/commit/455dd1d96c9c85a1f748977ce8b8802776b3de50
  - resource: https://github.com/veloworkai/velo/pull/252
    title: veloworkai/velo#252
---
`GET /v1/docs` (public) renders the Platform API's OpenAPI document with Scalar, so a key can be pasted and an operation tried ([platform-api](/engineering/api/platform-api.md)). It shipped with veloworkai/velo#252, merged into `main` on 2026-12-02. Scalar's bundle is loaded from jsDelivr pinned by version (`@scalar/api-reference@1.78.1`) and by SRI hash, because it runs on the API's own origin and a changed file must fail to load. The page's CSP admits that script, its one inline boot script (by hash) and same-origin requests only.

A pasted key must stay on the page. Scalar's defaults send it elsewhere, so they are overridden: `proxyUrl: ''` (by default "try it" goes through proxy.scalar.com), `hideClientButton: true` (its "Open API Client" opens client.scalar.com), and telemetry, the AI agent, MCP generation, the developer toolbar and Scalar's web fonts are off. `api-reference.test.ts` pins the hash, the CSP and the proxy setting.

Upgrading Scalar means a new version, a new `integrity` hash, and checking its options for new outbound defaults.

## Timeline
- 2026-12-01: Reference page added in a follow-up push to the PR (Shahaf Shaked, [commit 455dd1d](https://github.com/veloworkai/velo/commit/455dd1d96c9c85a1f748977ce8b8802776b3de50), [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252), PR still open).
- 2026-12-02: PR #252 was merged into `main`; its description says the author checked in a browser that the page contacts only the API and jsDelivr and that a "Try it" request went straight to `/v1/runs`, with no CSP errors (shahafa, [veloworkai/velo#252](https://github.com/veloworkai/velo/pull/252)).
