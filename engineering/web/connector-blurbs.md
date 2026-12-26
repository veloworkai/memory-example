---
type: System
title: Connector blurbs (BLURB_BY_SLUG)
description: BLURB_BY_SLUG in packages/frontend/app/connectors/utils/connectorDescription.ts holds one line per connector slug saying what agents do on that platform.
tags:
  - connectors
  - frontend
  - copy
generated:
  by: process:velo-librarian
  at: 2026-12-05
sources:
  - resource: https://github.com/veloworkai/velo/pull/254
    title: veloworkai/velo#254
---
`BLURB_BY_SLUG` in `packages/frontend/app/connectors/utils/connectorDescription.ts` holds one line per connector slug saying what agents do on that platform. It is the same for every workspace, because it describes the platform and not a connection. It shows as the catalog card's tooltip and as the line under the name in the drawer header, not as a line under the name on the card.

Rules for a line: one sentence of about 60 characters so the drawer header keeps to one line, verb first, at most two actions over at most three things, in the vendor's own words (opportunities, monitors). Name a limit only when it bears on trust, such as read-only, or only the items the person picks or shares. The drawer lists every tool, so the blurb is the gist.

Open question (raised in veloworkai/velo#254, which has since merged): the blurbs for coming-soon connectors (for example NetSuite's "Read and update orders, invoices and customers") describe tools that do not exist yet. The author kept one voice across the A–Z catalog and asked the reviewer to say if they should read as intent instead. No reply was recorded and the PR merged with the blurbs as written. A slug with no entry falls back to a generic line, which is what Arena did until #254 added its blurb. See [connector-catalog](/engineering/web/connector-catalog.md).

## Timeline
- 2026-12-03: Header comment corrected: the blurb is the card tooltip and the drawer-header line, and the length rule is about the drawer header. Added a blurb for `arena` and for the six coming-soon slugs (tomer-codo, [veloworkai/velo#254](https://github.com/veloworkai/velo/pull/254)).
- 2026-12-05: PR #254 was merged into `main` with the coming-soon blurbs as written; the open question about promise versus intent had no recorded reply (shahafa merged, [veloworkai/velo#254](https://github.com/veloworkai/velo/pull/254)).
