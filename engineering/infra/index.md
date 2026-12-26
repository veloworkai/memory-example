# Notes

* [Dependency pins: TypeScript 6 in the API, Drizzle on rc.6](/engineering/infra/dependency-pins.md) - When the velo repo is upgraded "to latest", two dependencies are deliberately held back.
* [Deploy pipeline](/engineering/infra/deploy-pipeline.md) - GitHub Actions builds images on merge to main, pushes them to ECR, and the release workflow in repo-infra rolls ECS services one at a time.
* [Dev Public Tunnel](/engineering/infra/dev-public-tunnel.md) - The dev tunnel that receives vendor webhooks and OAuth callbacks is the developer machine's Tailscale Funnel.
* [Dev Worktree Gotchas](/engineering/infra/dev-worktree-gotchas.md) - Gotchas for the worktree stacks merged into main on 2026-12-02 as veloworkai/velo PR #248.
* [Dev Worktree Stacks](/engineering/infra/dev-worktree-stacks.md) - Merged into main on 2026-12-02 as veloworkai/velo PR #248 (authored by Nikita Turov, merged by shahafa): a git worktree can run the whole Velo app beside the main checkout, each on its own ports with its own Postgres and Temporal.
* [Environments](/engineering/infra/environments.md) - Three environments: dev (per-developer, local Docker), staging (auto-deploys main), production (Tuesday train, weekly-release-train).
* [Postgres connection limits](/engineering/infra/postgres-connection-limits.md) - Production Postgres allows 400 connections.
* [acme/infra](/engineering/infra/repo-infra.md) - Terraform for AWS and the release workflow.
* [Temporal UI blank in Chrome 158+ (fixed by 2.58.1)](/engineering/infra/temporal-ui-chrome-csp.md) - The Temporal operator UI (http://temporal.velo.internal:8080) rendered a blank page in Chrome 158+ on temporalio/ui 2.55.0.
