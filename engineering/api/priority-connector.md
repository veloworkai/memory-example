---
type: System
title: "Priority connector: what it covers, and why the manufacturing demo's Priority is staged"
description: Per docs/manufacturing-demo/README.md in veloworkai/velo#300 (open, unmerged when recorded).
tags:
  - connectors
  - priority
  - demo
  - integration
generated:
  by: process:velo-librarian
  at: 2026-12-20
sources:
  - resource: https://github.com/veloworkai/velo/pull/300
    title: veloworkai/velo#300
---
Per `docs/manufacturing-demo/README.md` in veloworkai/velo#300 (open, unmerged when recorded). Velo's Priority connector exposes only CUSTOMERS, ORDERS, PART, AINVOICES, ACCOUNTS_RECEIVABLE and PORDERS. From a part it reads only PARTNAME, PARTDES, UNITNAME and PRICE, and it writes only `priority_create_order` and `priority_update_order_status`. There is no quotation, BOM, cost, lead-time or stock access, although Priority's own RFQ answer is Sales › Price Quotations › Price Quotations for Customers. Covering it would mean new tools shaped like `priority_create_order` (a metered header-plus-lines write) against the quotation entity and its items subform, plus more part fields and BOM access.

**The manufacturing demo's Priority is real on screen but staged to Velo.** The demo company (Demo Company, `https://p.priority-connect.online/webui/ZZ78C/`, signed in as `master`) is a live Priority UI holding the demo dataset: 195 parts with sell prices rolled up through the BOM, 75 BOM lines, 8 vendors, and quotation PQ26000002 for Galil Dairy Works. But that Priority version serves **no REST/OData API**: the server answers 401 with a Basic challenge before any company check, which is not proof of a licence, and the API Forms module refuses to open ("attached to the wrong module"). So Velo's Priority connection in the demo is staged, and the agents read seeded Velo data, not the live ERP. The demo should say so early. For a real client it is a licence question, not a product limit.

**Open question:** whether a client's own Priority has the OData API enabled. It decides whether building the quotation tools is worth it; it cannot be tested on the demo tenant.

The driving-the-UI gotchas are in [priority-demo-tenant-gotchas](/ops/priority-demo-tenant-gotchas.md). Demo tenants are seeded as in [demo-seed-stories](/engineering/api/demo-seed-stories.md).

## Timeline
- 2026-12-20: Connector coverage and the "no REST API on the demo tenant" finding recorded from the manufacturing-demo docs added by the TSVI demo tenant PR, which was still open (tomer-codo, [veloworkai/velo#300](https://github.com/veloworkai/velo/pull/300)).
