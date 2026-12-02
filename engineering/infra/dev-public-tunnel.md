---
id: dev-public-tunnel
title: "Dev Public Tunnel"
tags: [infra, dev-environment, webhooks]
updated: 2026-12-02
sources:
  - https://github.com/veloworkai/velo/pull/234
  - https://github.com/veloworkai/velo/pull/236
  - https://github.com/veloworkai/velo/pull/248#issuecomment-7305399774
  - https://github.com/veloworkai/velo/pull/248
---
ngrok gives an account only one endpoint, so there is one public dev tunnel and only one checkout can run it at a time (stated in veloworkai/velo PRs #234 and #236, both closed unmerged and replaced by #248). Merged into `main` on 2026-12-02 in veloworkai/velo PR #248: every checkout keeps the same `OAUTH_REDIRECT_BASE`, so inbound webhooks and vendor OAuth callbacks reach one checkout at a time. The main checkout holds the tunnel unless a worktree claimed it with `pnpm stack tunnel` and that worktree's api is up; `pnpm stack tunnel --release` gives it back to the main checkout. The claim is one file in the shared git directory, so it changes hands with no dev restart. `pnpm wt ls` shows who holds it. The `tunnel` dev task is `velo-stack tunnel-run` (`packages/scripts/src/tunnel.mjs`); it runs ngrok only in the checkout that holds the tunnel. Each tick of that supervisor wraps its steps in try/catch: a failed step is logged and the next tick runs, so the supervisor does not crash. While a worktree holds the tunnel the main checkout receives no webhooks, so tell the person first. Related: [[dev-worktree-stacks]].

The merged PR description lists claim and release, `wt ls` output (including a claim waiting for its dev) and the supervisor idling while another checkout held the tunnel as checked by hand; the ngrok handover itself was not described as tested.

## Timeline
- 2026-12-01: Tunnel claim and release described in PR #248; the latest push moved the command from `pnpm wt tunnel` to `pnpm stack tunnel` (Nikita Turov, [veloworkai/velo#248](https://github.com/veloworkai/velo/pull/248)).
- 2026-12-01: Push 9243154 fixed the supervisor's `tick()` so a failed step is logged and the next tick runs (Nikita Turov, [veloworkai/velo#248 comment](https://github.com/veloworkai/velo/pull/248#issuecomment-7305399774)).
- 2026-12-01: The one-endpoint-per-account ngrok constraint was stated in the earlier worktree PRs, both closed unmerged: #234 ("only slot 0 runs `tunnel`, since ngrok gives an account one endpoint") and #236 (main holds the tunnel; a worktree claims it, and while it does the main checkout gets no webhooks or vendor OAuth callbacks) (shahafa, Nikita Turov; [veloworkai/velo#234](https://github.com/veloworkai/velo/pull/234), [veloworkai/velo#236](https://github.com/veloworkai/velo/pull/236)).
- 2026-12-02: PR #248 was merged into `main`, so the tunnel claim design shipped (shahafa, [veloworkai/velo#248](https://github.com/veloworkai/velo/pull/248)).
