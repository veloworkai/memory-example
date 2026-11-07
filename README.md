# memory-example

A mock [Velo](https://www.velowork.io) Company Brain for the fictional company **Acme**, used as the
Memory vault of the local development and demo environment (`pnpm db:seed` in the Velo monorepo).

The vault is under [`company-brain/`](./company-brain): 52 linked notes in the format the
Librarian writes (frontmatter, a truth header, an append-only `## Timeline`), sorted by
[`brain.yml`](./company-brain/brain.yml)'s folder taxonomy. Everything here is invented.

It is public so a local stack can read it without a GitHub App (`GITHUB_PUBLIC_READS=true`).
