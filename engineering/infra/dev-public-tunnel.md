---
id: dev-public-tunnel
title: "Dev Public Tunnel"
tags: [infra, dev-environment, webhooks]
updated: 2026-12-01
sources:
  - https://github.com/veloworkai/velo/pull/248#issuecomment-7305399774
  - https://github.com/veloworkai/velo/pull/248
---
Proposed in veloworkai/velo PR #248 (open when written; update once merged): there is one public dev tunnel (ngrok), and every checkout keeps the same `OAUTH_REDIRECT_BASE`, so inbound webhooks and vendor OAuth callbacks reach one checkout at a time. The main checkout holds the tunnel unless a worktree claimed it with `pnpm stack tunnel` and that worktree's api is up; `pnpm stack tunnel --release` gives it back to the main checkout. The claim is one file in the shared git directory, so it changes hands with no dev restart. `pnpm wt ls` shows who holds it. The `tunnel` dev task is `velo-stack tunnel-run` (`packages/scripts/src/tunnel.mjs`); it runs ngrok only in the checkout that holds the tunnel. Each tick of that supervisor wraps its steps in try/catch: a failed step is logged and the next tick runs, so the supervisor does not crash. While a worktree holds the tunnel the main checkout receives no webhooks, so tell the person first. Related: [[dev-worktree-stacks]].

The ngrok handover itself was not tested in the PR.

## Timeline
- 2026-12-01: Tunnel claim and release described in PR #248; the latest push moved the command from `pnpm wt tunnel` to `pnpm stack tunnel` (Nikita Turov, [veloworkai/velo#248](https://github.com/veloworkai/velo/pull/248)).
- 2026-12-01: Push 9243154 fixed the supervisor's `tick()` so a failed step is logged and the next tick runs (Nikita Turov, [veloworkai/velo#248 comment](https://github.com/veloworkai/velo/pull/248#issuecomment-7305399774)).
