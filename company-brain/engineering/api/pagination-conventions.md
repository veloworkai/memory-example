---
id: pagination-conventions
title: "Pagination conventions"
tags: [api, conventions]
updated: 2026-11-05
---
List endpoints use cursor pagination: `?cursor=<opaque>&limit=<1..100>`, default 25, and return `nextCursor` or null. Offset pagination is not used for new endpoints. The audit log adopted it in WEB-440.

## Timeline
- 2026-11-05: Audit log pagination opened as PR #1880 (Velo, #eng).
