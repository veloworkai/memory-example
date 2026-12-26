---
type: System
title: Dev Worktree Gotchas
description: "Gotchas for the worktree stacks merged into main on 2026-12-02 as veloworkai/velo PR #248."
tags:
  - infra
  - dev-environment
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-06
sources:
  - resource: https://github.com/veloworkai/velo/commit/aaa0031a9f039d996f96770524c24d22bbed0e03
  - resource: https://github.com/veloworkai/velo/commit/0381afb3205cbaf714387fe25d0cd80e45d6a6ed
  - resource: https://github.com/veloworkai/velo/pull/248#issuecomment-7345783317
    title: veloworkai/velo#248
  - resource: https://github.com/veloworkai/velo/pull/248#issuecomment-7305399774
    title: veloworkai/velo#248
  - resource: https://github.com/veloworkai/velo/pull/248
    title: veloworkai/velo#248
---
Gotchas for the worktree stacks merged into `main` on 2026-12-02 as veloworkai/velo PR #248. Mechanics are in [dev-worktree-stacks](/engineering/infra/dev-worktree-stacks.md).

- **`stack up --copy` shares real vendor accounts with the main checkout.** The copy is not changed, but its Temporal starts empty, so no agent Schedule fires until someone saves or runs that agent there. The mail poll runs in every stack, so a copied agent that mail triggers acts in both checkouts. Copy only when the main checkout is idle: with a run in flight, the worktree may later settle that copied run and remove the main checkout's exited container.
- **Edit `.env.local`, not `.env`, for per-checkout values.** `.env.local` wins over `.env`, and `pnpm env:pull` rewrites `.env` but never `.env.local`. `pnpm infisical:bootstrap` now writes the Infisical credentials to `.env.local`; credentials an earlier run left in `.env` keep working.
- **A worktree removed outside `pnpm wt rm`** (`git worktree remove`, `rm -rf`, Claude Code's own cleanup) leaves its compose project and agent image behind. Nothing lists them yet.
- **`pnpm stack rm` does not remove agent containers** that a killed dev left behind: a copied database names the main checkout's containers, so removing by handle would be unsafe.
- **`pnpm wt` and `pnpm stack` need Node 22 or later** (`node:util` `parseEnv`), but the root `package.json` does not enforce it: the `engines.node >=22` pin added during review was removed in the last push before the merge (0381afb), and the merged PR description still says it is pinned. On an older Node the tools fail on `parseEnv`, and nothing warns you earlier.
- **WorkOS sign-in from a worktree** needs `http://localhost:*/callback` (or the worktree's own port) in the WorkOS environment's redirect URIs. The PR said it was not added yet. Without it, sign-in bounces to `error.workos.com/redirect-uri-invalid`. A coding agent should tell the person and not change WorkOS itself. The per-checkout `WORKOS_REDIRECT_URI` written to the env files is read by `@workos-inc/authkit-react-router` from `process.env`, which the react-router Vite plugin fills from the `.env*` files, including `.env.development.local` (the PR author's statement; an automated review could not find a reader in the repo). The author's later comment on the `WORKOS_REDIRECT_URI` point reads "tested - works" with no detail, so whether the redirect-URI allowlist above was resolved is not confirmed (the comment was edited after first posting; the first version said sign-in on a worktree port was still untested).
- **Only one checkout at a time can run the opt-in GreenMail server** (SMTPS must be on 465).
- **A bootstrapped Infisical is empty.** `pnpm stack up` and `dev` bootstrap the main checkout's Infisical when it rejects the credentials, from any checkout, and start the main checkout's containers from a worktree when any is missing or stopped. After a bootstrap, model credentials and connector apps must be added again, because the secrets it held are gone.

## Timeline
- 2026-12-01: Gotchas listed in the PR's "Notes for reviewers" and in the dev-worktree skill (Nikita Turov, [veloworkai/velo#248](https://github.com/veloworkai/velo/pull/248)).
- 2026-12-01: Author replied to a review finding that `WORKOS_REDIRECT_URI` looked unread: the auth library reads it from `process.env`, filled from the `.env*` files; sign-in on a worktree port is still untested (Nikita Turov, [veloworkai/velo#248 comment](https://github.com/veloworkai/velo/pull/248#issuecomment-7305399774)).
- 2026-12-02: In the reply to the next review round the author wrote of the `WORKOS_REDIRECT_URI` finding "tested - works"; the comment was first posted saying it was still untested and was edited shortly after (Nikita Turov, [veloworkai/velo#248 comment](https://github.com/veloworkai/velo/pull/248#issuecomment-7345783317)).
- 2026-12-02: The last push before the merge removed the `engines.node >=22` pin from the root `package.json` (Shahaf Shaked, [commit 0381afb](https://github.com/veloworkai/velo/commit/0381afb3205cbaf714387fe25d0cd80e45d6a6ed), veloworkai/velo#248). PR #248 was merged into `main` the same day, so these gotchas now describe shipped behaviour (shahafa, [veloworkai/velo#248](https://github.com/veloworkai/velo/pull/248)).
- 2026-12-06: Bootstrap-on-rejected-credentials and the auto-start of the main checkout's containers landed on main; the empty-Infisical gotcha recorded (Shahaf Shaked, [commit aaa0031](https://github.com/veloworkai/velo/commit/aaa0031a9f039d996f96770524c24d22bbed0e03)).
