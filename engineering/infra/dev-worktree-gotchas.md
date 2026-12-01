---
id: dev-worktree-gotchas
title: "Dev Worktree Gotchas"
tags: [infra, dev-environment, gotcha]
updated: 2026-12-01
sources:
  - https://github.com/veloworkai/velo/pull/248
---
Gotchas for the worktree stacks proposed in veloworkai/velo PR #248 (open when written; update once merged). Mechanics are in [[dev-worktree-stacks]].

- **`stack up --copy` shares real vendor accounts with the main checkout.** The copy is not changed, but its Temporal starts empty, so no agent Schedule fires until someone saves or runs that agent there. The mail poll runs in every stack, so a copied agent that mail triggers acts in both checkouts. Copy only when the main checkout is idle: with a run in flight, the worktree may later settle that copied run and remove the main checkout's exited container.
- **Edit `.env.local`, not `.env`, for per-checkout values.** `.env.local` wins over `.env`, and `pnpm env:pull` rewrites `.env` but never `.env.local`. `pnpm infisical:bootstrap` now writes the Infisical credentials to `.env.local`; credentials an earlier run left in `.env` keep working.
- **A worktree removed outside `pnpm wt rm`** (`git worktree remove`, `rm -rf`, Claude Code's own cleanup) leaves its compose project and agent image behind. Nothing lists them yet.
- **`pnpm stack rm` does not remove agent containers** that a killed dev left behind: a copied database names the main checkout's containers, so removing by handle would be unsafe.
- **WorkOS sign-in from a worktree** needs `http://localhost:*/callback` (or the worktree's own port) in the WorkOS environment's redirect URIs. The PR said it was not added yet. Without it, sign-in bounces to `error.workos.com/redirect-uri-invalid`. A coding agent should tell the person and not change WorkOS itself.
- **Only one checkout at a time can run the opt-in GreenMail server** (SMTPS must be on 465).

## Timeline
- 2026-12-01: Gotchas listed in the PR's "Notes for reviewers" and in the dev-worktree skill (Nikita Turov, [veloworkai/velo#248](https://github.com/veloworkai/velo/pull/248)).
