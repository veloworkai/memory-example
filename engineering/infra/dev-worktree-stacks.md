---
id: dev-worktree-stacks
title: "Dev Worktree Stacks"
tags: [infra, dev-environment, tooling]
updated: 2026-12-01
sources:
  - https://github.com/veloworkai/velo/pull/236
  - https://github.com/veloworkai/velo/pull/234
  - https://github.com/veloworkai/velo/pull/248#discussion_r4751220325
  - https://github.com/veloworkai/velo/pull/248#issuecomment-7305399774
  - https://github.com/veloworkai/velo/pull/248
---
Proposed in veloworkai/velo PR #248 (open when written; update once merged): a git worktree can run the whole Velo app beside the main checkout, each on its own ports with its own Postgres and Temporal. It supersedes the earlier PRs #234 (`pnpm dev:env`, a whole compose stack per checkout, by shahafa) and #236 (`pnpm wt`, worktrees sharing the main checkout's compose stack, by Nikita Turov), both of which were closed without merging on 2026-12-01 after #236 noted they overlapped and only one should merge. `pnpm dev` still runs the app as before.

**Two commands, split on purpose.**
- `pnpm wt new | ls | rm` manages worktrees: the checkout and its env files. It never touches containers. A new branch starts from `--base` (default `origin/main`) at `<main>.worktrees/<branch>`.
- `pnpm stack up | down | rm | info | tunnel` manages the containers, data and tunnel of the checkout it runs in. It also works in a worktree made by `git worktree add` or by Claude Code. See [[dev-public-tunnel]] for `tunnel`.

**Slots and ports.** Each checkout has a slot, and every port is its default + 10·slot. The main checkout is slot 0 and keeps today's ports (frontend 4200, api 4201, Postgres 5432, database studio 4983, Temporal 7233, Temporal UI 8088). A worktree takes the lowest free slot (1 to 50): slot 1 serves the frontend on 4210, the api on 4211 and Postgres on 5442. The slot is `VELO_ENV_SLOT` in the root `.env`.

**Containers and secrets.** The main checkout runs the whole compose file. A worktree runs its own Postgres, Temporal and Temporal UI under its own compose project (`velo-<name>`) and uses the main checkout's Infisical, which must be running, so connector secrets and model credentials are the same everywhere. Each worktree builds its own agent image `velo-agent:<name>`. `docker-compose.yml` takes `COMPOSE_PROJECT_NAME` and `VELO_*_PORT`, defaulting to the old values, and Postgres has a healthcheck.

**Data.** `stack up` runs `db:generate` and the migrations. A database that was never migrated gets the demo seed (only the Smoke Test agent can run), or with `--copy` a dump of the main checkout's database, rows unchanged. See [[dev-worktree-gotchas]] before using `--copy`.

**Env files.** Every api entry point (Nest app, worker, migrations, seed, drizzle-kit) and the cli load `.env.local` ahead of `.env` (`ENV_FILES`). The slot goes in the root `.env`; ports go in gitignored `.env.local` files. `pnpm env:pull` never touches them. A worktree copies each pulled env file it lacks from the main checkout.

**Lifecycle.** A stack stays until `pnpm stack rm`, which refuses while that checkout's dev is running and deletes the worktree's database for good. `pnpm stack rm` also refuses to run in the main checkout, because the main checkout's containers hold every worktree's Infisical; the message points to `pnpm stack down` (stops the containers, keeps the data), or `docker compose down --volumes` for someone who means it. `pnpm wt rm` refuses a worktree whose compose project still has containers or volumes, and refuses one with uncommitted changes unless `--force`. That dirty check runs before any `beforeRm` hook, so a refused removal never reaches a hook such as `pnpm stack rm` that would drop the database; `--force` still runs the hooks and removes the worktree. `wt rm` no longer runs `stack rm` itself. Do not pass `--force` (discards uncommitted work) or `--delete-branch` without the person's say-so.

**Hooks.** A gitignored `.wt.local.json` gives any command of either tool `before<Command>` and `after<Command>` shell commands, for example `{"wt": {"afterNew": ["pnpm stack up", "code ."], "beforeRm": ["pnpm stack rm"]}, "stack": {"afterUp": ["open http://localhost:$VELO_FRONTEND_PORT"]}}`. The file is read from the checkout the command runs in, else the main checkout, and passed to nested calls as `VELO_HOOKS_FILE`. Each command runs in the checkout the tool acts on, with `VELO_CHECKOUT`, `VELO_BRANCH`, `VELO_FRONTEND_PORT` and `VELO_API_PORT` set. A failing `before` hook stops the command; a failing `after` hook stops the hooks after it and exits non-zero; an unknown hook name is refused with the list of valid ones. Code: `packages/scripts/src/hooks.mjs`.

## Timeline
- 2026-12-01: Design described in PR #248 (open): `pnpm wt` for worktrees, `pnpm stack` for containers, data and tunnel, port slots, `.env.local` over `.env`, hooks. Not tested in the PR: `pnpm stack up` / `pnpm dev` in the main checkout from the branch (Nikita Turov, [veloworkai/velo#248](https://github.com/veloworkai/velo/pull/248)).
- 2026-12-01: Later pushes moved the tunnel from `pnpm wt tunnel` to `pnpm stack tunnel`, added `before`/`after` hooks for both tools, made `wt rm` refuse a worktree that still has a stack instead of running `stack rm` itself, and made hooks read from the current checkout then the main one (Nikita Turov, [compare b0ca0b3...d42fed9](https://github.com/veloworkai/velo/compare/b0ca0b35c727cb103a3a81651cc0c7ced883a978...d42fed9ffb4136412190f7185ca646d0fc86f6f1)).
- 2026-12-01: Push 9243154 made `wt rm` check for uncommitted changes before any `beforeRm` hook runs, after review found that the old order dropped the worktree's database before git refused a dirty removal; checked on a throwaway worktree: the dirty removal was refused and the hook never ran (Nikita Turov, [veloworkai/velo#248 inline thread](https://github.com/veloworkai/velo/pull/248#discussion_r4751220325)).
- 2026-12-01: Same push made `pnpm stack rm` refuse the main checkout, since its containers hold every worktree's Infisical (Nikita Turov, [veloworkai/velo#248 comment](https://github.com/veloworkai/velo/pull/248#issuecomment-7305399774)).
- 2026-12-01: PRs #234 and #236 were closed without merging; #248 replaces both ("Built from #234 and #236; replaces both"). #236 had noted that the two overlapped (same package scripts `studio`/`tunnel`/`docker:build`, `vite.config.ts`, docs, separate slot records) so only one should merge (Nikita Turov, shahafa; [veloworkai/velo#234](https://github.com/veloworkai/velo/pull/234), [veloworkai/velo#236](https://github.com/veloworkai/velo/pull/236)).
