---
type: System
title: "Connector catalog: categories, coming-soon rows and the /connectors fallback"
description: The connector catalog is the connectors table, seeded by migrations (see api-database-drizzle).
tags:
  - connectors
  - frontend
  - api
  - catalog
generated:
  by: process:velo-librarian
  at: 2026-12-05
sources:
  - resource: https://github.com/veloworkai/velo/pull/254
    title: veloworkai/velo#254
---
The connector catalog is the `connectors` table, seeded by migrations (see [api-database-drizzle](/engineering/api/api-database-drizzle.md)). `GET /connectors` builds its rows from that catalogue. A slug that no registry knows is listed with `authMethod: 'oauth'` and empty tools and events.

A coming-soon connector is only a seeded row (`marketplace_status` `COMING_SOON`) plus a blurb and a logo mark, with no connector, installer or event-handler code. The A–Z catalog shows "Coming soon" where Connect would be. Arena is the existing example (see [custom-connector-add](/engineering/web/custom-connector-add.md)). Blurb rules: [connector-blurbs](/engineering/web/connector-blurbs.md).

Shelves are the `ConnectorCategory` union in `packages/shared/src/types/connectors.ts`, with labels in `packages/frontend/app/connectors/utils/categoryLabel.ts`.

Merged in veloworkai/velo#254 (2026-12-05):
- Six coming-soon rows: Onshape (CAD), NetSuite (ERP), SAP (ERP), Dropbox (Docs), Morning (Finance), HubSpot (CRM).
- `pdm` is no longer a category and SolidWorks PDM is on the PLM shelf, because a PDM is a PLM to the person picking a connector.
- SUMIT moved from ERP to a new Finance shelf, beside Morning, because it is an invoicing and payments platform.
- The union dropped `pdm` and gained `cad` and `finance`.

Gotcha: no test links the DB's `category` values to the `ConnectorCategory` union. A typo in a future migration would render as "Other" in the filter bar with nothing failing. A real test needs the union derived from a runtime array in `@velo/shared`, which is a type refactor.

## Timeline
- 2026-12-03: Recorded the catalogue mechanics, the `GET /connectors` fallback for unknown slugs, and the no-test gotcha. Also recorded the proposed six coming-soon rows and the PDM to PLM and SUMIT to Finance re-shelving, still pending merge (tomer-codo, [veloworkai/velo#254](https://github.com/veloworkai/velo/pull/254)).
- 2026-12-05: PR #254 was merged into `main`, so the six coming-soon rows and the re-shelving are in place, no longer pending. The PR author was tomer-codo and it was merged by shahafa; the reviewer's no-test gotcha was left unresolved (shahafa, [veloworkai/velo#254](https://github.com/veloworkai/velo/pull/254)).
