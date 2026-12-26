---
type: System
title: Dev Worktree Stacks
description: "Merged into main on 2026-12-02 as veloworkai/velo PR #248 (authored by Nikita Turov, merged by shahafa): a git worktree can run the whole Velo app beside the main checkout, each on its own ports with its own Postgres and Temporal."
tags:
  - infra
  - dev-environment
  - tooling
generated:
  by: process:velo-librarian
  at: 2026-12-07
sources:
  - resource: https://github.com/veloworkai/velo/pull/259
    title: veloworkai/velo#259
  - resource: https://github.com/veloworkai/velo/commit/aaa0031a9f039d996f96770524c24d22bbed0e03
  - resource: https://github.com/veloworkai/velo/commit/0381afb3205cbaf714387fe25d0cd80e45d6a6ed
  - resource: https://github.com/veloworkai/velo/commit/00700fa9a3205e5b496c6ce57f624ce2583b93ba
  - resource: https://github.com/veloworkai/velo/pull/248#issuecomment-7345783317
    title: veloworkai/velo#248
  - resource: https://github.com/veloworkai/velo/pull/236
    title: veloworkai/velo#236
  - resource: https://github.com/veloworkai/velo/pull/234
    title: veloworkai/velo#234
  - resource: https://github.com/veloworkai/velo/pull/248#discussion_r4751220325
    title: veloworkai/velo#248
  - resource: https://github.com/veloworkai/velo/pull/248#issuecomment-7305399774
    title: veloworkai/velo#248
---
Merged into `main` on 2026-12-02 as veloworkai/velo PR #248 (authored by Nikita Turov, merged by shahafa): a git worktree can run the whole Velo app beside the main checkout, each on its own ports with its own Postgres and Temporal. It supersedes the earlier PRs #234 (`pnpm dev:env`, a whole compose stack per checkout, by shahafa) and #236 (`pnpm wt`, worktrees sharing the main checkout's compose stack, by Nikita Turov), both of which were closed without merging on 2026-12-01 after #236 noted they overlapped and only one should merge. `pnpm dev` still runs the app as before.

**Two commands, split on purpose.**
- `pnpm wt new | ls | rm` manages worktrees: the checkout and its env files. It never touches containers and does not run `pnpm install`. A new branch starts from `--base` (default `origin/main`) at `<main>.worktrees/<branch>`.
- `pnpm stack up | dev | down | rm | info` manages the containers and data of the checkout it runs in. `up` also runs `pnpm install`; `dev` is `up` then `pnpm dev`. It also works in a worktree made by `git worktree add` or by Claude Code. The public tunnel is no longer a stack command (`pnpm stack tunnel` was removed in PR #259); see [dev-public-tunnel](/engineering/infra/dev-public-tunnel.md).
- Both tools use Node built-ins only (`node:util` `parseEnv`), so they run in a new worktree before its install. They need Node 22 or later (CI runs Node 24), but the root `package.json` no longer pins it: `engines.node >=22` was added in push d5cbf1d and removed again in the last push before the merge (0381afb, "Update package.json"). The merged PR description still says it is pinned in `engines`; the removal is the later state.

**Slots and ports.** Each checkout has a slot, and every port is its default + 10·slot. The main checkout is slot 0 and keeps today's ports (frontend 4200, api 4201, Postgres 5432, database studio 4983, Temporal 7233, Temporal UI 8088). A worktree takes the lowest free slot (1 to 50): slot 1 serves the frontend on 4210, the api on 4211 and Postgres on 5442. The slot is `VELO_ENV_SLOT` in the root `.env`.

**Containers and secrets.** The main checkout runs the whole compose file. A worktree runs its own Postgres, Temporal and Temporal UI under its own compose project (`velo-<name>`) and uses the main checkout's Infisical, so connector secrets and model credentials are the same everywhere. A worktree's `pnpm stack up` (and `dev`) starts the main checkout's containers when any is missing or stopped, and in any checkout `stack up` bootstraps that Infisical when it rejects the main checkout's credentials. A bootstrapped Infisical is empty: model credentials and connector apps must be added again. Each worktree builds its own agent image `velo-agent:<name>`. `docker-compose.yml` takes `COMPOSE_PROJECT_NAME`, and the Postgres, Temporal and Temporal UI ports take `VELO_*_PORT`, defaulting to the old values. Redis (6379) and Infisical (8080) keep fixed ports on purpose: only the main checkout runs them, and nothing set a per-stack port for them, so keeping them parametrised would have suggested each stack has its own. Postgres has a healthcheck.

**Data.** `stack up` runs `db:generate` and the migrations. A database that was never migrated gets the demo seed (only the Smoke Test agent can run), or with `--copy` a dump of the main checkout's database, rows unchanged. See [dev-worktree-gotchas](/engineering/infra/dev-worktree-gotchas.md) before using `--copy`.

**Env files.** Every api entry point (Nest app, worker, migrations, seed, drizzle-kit) and the cli load `.env.local` ahead of `.env` (`ENV_FILES`). The slot goes in the root `.env`; ports go in gitignored `.env.local` files. `pnpm env:pull` never touches them. A worktree copies each pulled env file it lacks from the main checkout.

**Lifecycle.** A stack stays until `pnpm stack rm`, which refuses while that checkout's dev is running and deletes the worktree's database for good. `pnpm stack rm` also refuses to run in the main checkout, because the main checkout's containers hold every worktree's Infisical; the message points to `pnpm stack down` (stops the containers, keeps the data), or `docker compose down --volumes` for someone who means it. `pnpm wt rm` refuses a worktree whose compose project still has containers or volumes, and refuses one with uncommitted changes unless `--force`. That dirty check runs before any `beforeRm` hook, so a refused removal never reaches a hook such as `pnpm stack rm` that would drop the database; `--force` still runs the hooks and removes the worktree. `wt rm` no longer runs `stack rm` itself. Do not pass `--force` (discards uncommitted work) or `--delete-branch` without the person's say-so.

**Hooks.** Personal hooks are limited to three: `wt.afterNew`, `wt.beforeRm` and `stack.afterUp`. They live in a gitignored `.wt.local.json` in the main checkout only, for example `{"wt": {"afterNew": ["pnpm stack up", "code ."], "beforeRm": ["pnpm stack rm"]}, "stack": {"afterUp": ["open http://localhost:$VELO_FRONTEND_PORT"]}}`. Each command runs in the checkout the tool acts on, with `VELO_CHECKOUT`, `VELO_BRANCH`, `VELO_FRONTEND_PORT` and `VELO_API_PORT` set. A failing `before` hook stops the command; a failing `after` hook stops the hooks after it and exits non-zero; an unknown hook name is refused with the list of valid ones. Code: `packages/scripts/src/hooks.mjs`. An earlier design allowed `before<Command>`/`after<Command>` hooks on every command, read from the current checkout then the main one and passed on as `VELO_HOOKS_FILE`; it was trimmed to these three in commit 00700fa. The merged PR description still describes the broader design, so trust this paragraph and the code over that description.

## Timeline
- 2026-12-01: Design described in PR #248 (open): `pnpm wt` for worktrees, `pnpm stack` for containers, data and tunnel, port slots, `.env.local` over `.env`, hooks. Not tested in the PR: `pnpm stack up` / `pnpm dev` in the main checkout from the branch (Nikita Turov, [veloworkai/velo#248](https://github.com/veloworkai/velo/pull/248)).
- 2026-12-01: Later pushes moved the tunnel from `pnpm wt tunnel` to `pnpm stack tunnel`, added `before`/`after` hooks for both tools, made `wt rm` refuse a worktree that still has a stack instead of running `stack rm` itself, and made hooks read from the current checkout then the main one (Nikita Turov, [compare b0ca0b3...d42fed9](https://github.com/veloworkai/velo/compare/b0ca0b35c727cb103a3a81651cc0c7ced883a978...d42fed9ffb4136412190f7185ca646d0fc86f6f1)).
- 2026-12-01: Push 9243154 made `wt rm` check for uncommitted changes before any `beforeRm` hook runs, after review found that the old order dropped the worktree's database before git refused a dirty removal; checked on a throwaway worktree: the dirty removal was refused and the hook never ran (Nikita Turov, [veloworkai/velo#248 inline thread](https://github.com/veloworkai/velo/pull/248#discussion_r4751220325)).
- 2026-12-01: Same push made `pnpm stack rm` refuse the main checkout, since its containers hold every worktree's Infisical (Nikita Turov, [veloworkai/velo#248 comment](https://github.com/veloworkai/velo/pull/248#issuecomment-7305399774)).
- 2026-12-01: PRs #234 and #236 were closed without merging; #248 replaces both ("Built from #234 and #236; replaces both"). #236 had noted that the two overlapped (same package scripts `studio`/`tunnel`/`docker:build`, `vite.config.ts`, docs, separate slot records) so only one should merge (Nikita Turov, shahafa; [veloworkai/velo#234](https://github.com/veloworkai/velo/pull/234), [veloworkai/velo#236](https://github.com/veloworkai/velo/pull/236)).
- 2026-12-02: Push d5cbf1d: the Redis and Infisical compose ports were made fixed and documented as such in the PR body, answering a Medium review finding ("intended. Only the main checkout runs Redis and Infisical"); root `package.json` gained `engines.node >=22`; `pnpm install` is on the `pnpm stack up` line (Nikita Turov, [veloworkai/velo#248 comment](https://github.com/veloworkai/velo/pull/248#issuecomment-7345783317)).
- 2026-12-02: Push 00700fa trimmed hooks to `wt.afterNew`, `wt.beforeRm` and `stack.afterUp`, read only from the main checkout's `.wt.local.json` (dropping `VELO_HOOKS_FILE` and the per-checkout lookup), and made `--copy` dump through `docker compose exec` in each checkout instead of spelling container names (Shahaf Shaked, [commit 00700fa](https://github.com/veloworkai/velo/commit/00700fa9a3205e5b496c6ce57f624ce2583b93ba), veloworkai/velo#248).
- 2026-12-02: Last push before the merge, "Update package.json", removed `engines.node >=22` from the root `package.json`; no reason was given (Shahaf Shaked, [commit 0381afb](https://github.com/veloworkai/velo/commit/0381afb3205cbaf714387fe25d0cd80e45d6a6ed), veloworkai/velo#248).
- 2026-12-02: PR #248 was merged into `main` (shahafa, [veloworkai/velo#248](https://github.com/veloworkai/velo/pull/248)).
- 2026-12-06: A worktree's `pnpm stack up` and `dev` now start the main checkout's containers when any is missing or stopped, and bootstrap the main checkout's Infisical when it rejects the credentials, which leaves it empty; previously the main checkout's containers had to be running already (Shahaf Shaked, [commit aaa0031](https://github.com/veloworkai/velo/commit/aaa0031a9f039d996f96770524c24d22bbed0e03), merged to main; the same change updated CLAUDE.md, README.md and the dev-worktree skill).
- 2026-12-07: `pnpm stack tunnel` / `--release` removed; the public tunnel became the machine's Tailscale Funnel, run by `pnpm dev` and set up once with `pnpm tunnel:setup` (Nikita Turov, [veloworkai/velo#259](https://github.com/veloworkai/velo/pull/259), merged).
