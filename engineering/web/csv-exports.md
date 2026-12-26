---
type: System
title: CSV exports
description: Table exports are generated server-side and streamed; the web app never builds a CSV in the browser.
tags:
  - frontend
  - api
generated:
  by: process:velo-librarian
  at: 2026-10-14
---
Table exports are generated server-side and streamed; the web app never builds a CSV in the browser. Exports over 50,000 rows are emailed as a link instead. First used for invoices (WEB-418).

## Timeline
- 2026-10-14: Invoices CSV export shipped (Velo, PR #1847).
