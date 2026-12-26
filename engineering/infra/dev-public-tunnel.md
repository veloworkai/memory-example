---
type: System
title: Dev Public Tunnel
description: The dev tunnel that receives vendor webhooks and OAuth callbacks is the developer machine's Tailscale Funnel.
tags:
  - infra
  - dev-environment
  - webhooks
generated:
  by: process:velo-librarian
  at: 2026-12-19
sources:
  - resource: https://github.com/veloworkai/velo/pull/297
    title: veloworkai/velo#297
  - resource: https://github.com/veloworkai/velo/pull/259
    title: veloworkai/velo#259
  - resource: https://github.com/veloworkai/velo/pull/259#issuecomment-7480928233
    title: veloworkai/velo#259
  - resource: https://github.com/veloworkai/velo/commit/343a65b57b2a35ac0516963849c2ed40291def70
  - resource: https://github.com/veloworkai/velo/pull/234
    title: veloworkai/velo#234
  - resource: https://github.com/veloworkai/velo/pull/236
    title: veloworkai/velo#236
  - resource: https://github.com/veloworkai/velo/pull/248#issuecomment-7305399774
    title: veloworkai/velo#248
  - resource: https://github.com/veloworkai/velo/pull/248
    title: veloworkai/velo#248
---
The dev tunnel that receives vendor webhooks and OAuth callbacks is the developer machine's Tailscale Funnel. It replaced ngrok when veloworkai/velo PR #259 was merged into `main` on 2026-12-07.

**How it runs.** `pnpm dev` runs the `tunnel` task (`velo-tunnel`, `packages/scripts/src/tunnel.mjs`). It runs `tailscale funnel <api port>` in the foreground, so the api is public only while dev runs and the Funnel ends when dev stops. It prints `[tunnel] Funnel address: https://<machine>.<tailnet>.ts.net`, which is the public domain `pnpm cli` asks for.

**Several checkouts.** Every checkout keeps the same `OAUTH_REDIRECT_BASE`, so inbound webhooks and vendor OAuth callbacks reach one checkout at a time. The first checkout whose dev starts holds the Funnel (on :443). Another checkout's dev waits and takes it once that dev stops. `pnpm wt ls` shows the holder, read from `tailscale funnel status --json`. While a worktree holds the Funnel the main checkout receives no webhooks, so tell the person first. The claim file and `pnpm stack tunnel` / `--release` from the ngrok design (PR #248) are removed. Related: [dev-worktree-stacks](/engineering/infra/dev-worktree-stacks.md).

**Setup, once per clone.**
1. Have the Tailscale app running and signed in, with its CLI on `PATH` (macOS: Tailscale › Settings › Install CLI).
2. Run `pnpm tunnel:setup`. If Funnel is not enabled for the machine it prints Tailscale's enable link and waits. It then writes the Funnel URL as `OAUTH_REDIRECT_BASE` into the main checkout's `packages/api/.env.local` (`pnpm env:pull` does not overwrite it) and refreshes every worktree's env files, which copy that value.
3. Point each vendor app's webhook and callback URLs at your `https://<machine>.<tailnet>.ts.net` address.

**The tailnet policy is Terraform-owned.** It lives in `infra/modules/tailnet/main.tf`, and a `tofu apply` rewrites it from there, discarding edits made in the Tailscale admin console. The tunnel task checks that the machine has the `funnel` node attribute, so that attribute must be in the module: a `nodeAttrs` Funnel entry added only in the console was removed by a `tofu apply`, which broke `pnpm dev`'s public tunnel on dev machines. The module now carries `nodeAttrs = [{ target = ["autogroup:member"], attr = ["funnel"] }]`. Change tailnet policy in Terraform, not the console.

**Gotchas.**
- Two foreground `tailscale funnel`/serve processes on the same port fail with `listener already exists` (checked on Tailscale 1.104 and 1.106).
- On macOS the `tailscale` command is a shell script that runs the real binary without `exec`, so a SIGTERM to the tunnel task used to leave the binary, and the Funnel, running. The last push before the merge (343a65b) fixed that: the tunnel task ends the Funnel, and the next dev of the same checkout clears a stale Funnel left on its own api port. When the stale Funnel's holder is another checkout that is down, the message names a `pkill` command.
- **Accepted risk:** a SIGKILL to the tunnel task alone can still leave the Funnel running, so the api stays public. The PR author accepted this and no watchdog is planned: it is rare, Ctrl+C and the task runner's stop end the whole process group including Tailscale, the next dev of that checkout ends the leftover Funnel, and `pnpm wt ls` and the `[tunnel]` lines name a leftover Funnel from any other checkout.

**History.** Before this, ngrok gave an account only one endpoint, so there was one public dev tunnel and only one checkout could run it at a time (stated in veloworkai/velo PRs #234 and #236, both closed unmerged and replaced by #248). Under #248 the main checkout held the ngrok tunnel unless a worktree claimed it with `pnpm stack tunnel`; the `tunnel` dev task was `velo-stack tunnel-run`.

## Timeline
- 2026-12-01: Tunnel claim and release described in PR #248; the latest push moved the command from `pnpm wt tunnel` to `pnpm stack tunnel` (Nikita Turov, [veloworkai/velo#248](https://github.com/veloworkai/velo/pull/248)).
- 2026-12-01: Push 9243154 fixed the supervisor's `tick()` so a failed step is logged and the next tick runs (Nikita Turov, [veloworkai/velo#248 comment](https://github.com/veloworkai/velo/pull/248#issuecomment-7305399774)).
- 2026-12-01: The one-endpoint-per-account ngrok constraint was stated in the earlier worktree PRs, both closed unmerged: #234 ("only slot 0 runs `tunnel`, since ngrok gives an account one endpoint") and #236 (main holds the tunnel; a worktree claims it, and while it does the main checkout gets no webhooks or vendor OAuth callbacks) (shahafa, Nikita Turov; [veloworkai/velo#234](https://github.com/veloworkai/velo/pull/234), [veloworkai/velo#236](https://github.com/veloworkai/velo/pull/236)).
- 2026-12-02: PR #248 was merged into `main`, so the tunnel claim design shipped (shahafa, [veloworkai/velo#248](https://github.com/veloworkai/velo/pull/248)).
- 2026-12-07: Superseded the ngrok design: the dev tunnel is now the machine's Tailscale Funnel, run in the foreground by `pnpm dev`; `pnpm tunnel:setup` added; `pnpm stack tunnel` / `--release` and the claim file removed (Nikita Turov, [veloworkai/velo#259](https://github.com/veloworkai/velo/pull/259), merged).
- 2026-12-07: Last push 343a65b made the tunnel task end the Funnel on SIGTERM (macOS `tailscale` shell wrapper runs the binary without `exec`) and made the next dev of a checkout clear a stale Funnel on its own port (Nikita Turov, [commit 343a65b](https://github.com/veloworkai/velo/commit/343a65b57b2a35ac0516963849c2ed40291def70), veloworkai/velo#259).
- 2026-12-07: The open medium review finding, that a SIGKILLed dev leaves the Funnel running, was accepted as a risk with no watchdog planned (nturov-codo-tech, [veloworkai/velo#259 comment](https://github.com/veloworkai/velo/pull/259#issuecomment-7480928233)).
- 2026-12-19: A `tofu apply` rewrote the Terraform-owned tailnet policy and removed a console-added Funnel `nodeAttrs` entry, breaking the dev tunnel; PR #297 added `nodeAttrs` with the `funnel` attribute for `autogroup:member` to `infra/modules/tailnet/main.tf`. The follow-up `tofu apply` in `infra/` (expected to show only `module.tailnet.tailscale_acl.this` updating in place) was not confirmed done when recorded (shahafa, [veloworkai/velo#297](https://github.com/veloworkai/velo/pull/297), merged 2026-12-19).
