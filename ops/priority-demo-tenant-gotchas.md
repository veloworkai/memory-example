---
type: Runbook
title: "Driving the Priority demo tenant: what bites"
description: From docs/manufacturing-demo/ in veloworkai/velo#300 (open, unmerged when recorded).
tags:
  - priority
  - demo
  - gotcha
  - runbook
generated:
  by: process:velo-librarian
  at: 2026-12-20
sources:
  - resource: https://github.com/veloworkai/velo/pull/300
    title: veloworkai/velo#300
---
From `docs/manufacturing-demo/` in veloworkai/velo#300 (open, unmerged when recorded). Things that bite when driving the live Priority UI for the manufacturing demo (see [priority-connector](/engineering/api/priority-connector.md) for why it is staged):

- **Hebrew cannot be typed into a Priority field through the browser extension.** Latin goes in; Hebrew loses leading characters or the whole string, and setting the value with JavaScript does not hold either (GWT reads its own model back on focus). So every Priority record stays Latin; the Hebrew lives in the correspondence the seed writes.
- **The part lookup takes Enter.** Type the full part number and press Enter, and the single match is chosen with no dropdown click.
- **The printout carries the signed-in person's name.** The quote is assigned to `master`, which resolves to a real person, and the exported PDF shows it to the client. Editing the Full Name in System Management › Users (user `master`) or Human Resources › Personnel File (employee 2, set First Name and Surname, since Full Name is recomposed) is accepted and reported saved but reads the old name again on the next query. Ask the Priority partner before a demo that needs a change; "Change User Name" renames the login, not the person. Until then end the demo on the quotation on screen, not the exported PDF.
- **Reports open in the machine's default browser**, so the PDF lands in another window (Edge), not the driven tab.
- **Loading data.** Priority's loader reads cp1255, so a UTF-8 Hebrew value stages as mojibake and fails. Load-file columns follow the definition's row order, not its First Char number. The load files' headers are the screen labels, so the first load needs someone to map them once.

## Timeline
- 2026-12-20: Gotchas recorded from the manufacturing-demo docs and load scripts in the TSVI demo tenant PR, which was still open (tomer-codo, [veloworkai/velo#300](https://github.com/veloworkai/velo/pull/300)).
