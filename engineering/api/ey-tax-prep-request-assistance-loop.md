---
type: System
title: "Tax Prep (EY demo): a request-assistance loop that asks a person and never files"
description: 'Per PR #264 (merged to main 2026-12-13), the EY demo story (demo-seed-stories) has a fourth agent, Tax Prep (taxPrep, role "Tax preparer", model sonnet).'
tags:
  - demo-seed
  - agents
  - flows
  - convention
  - ey
generated:
  by: process:velo-librarian
  at: 2026-12-13
sources:
  - resource: https://github.com/veloworkai/velo/pull/264
    title: veloworkai/velo#264
---
Per PR #264 (merged to `main` 2026-12-13), the EY demo story ([demo-seed-stories](/engineering/api/demo-seed-stories.md)) has a fourth agent, **Tax Prep** (`taxPrep`, role "Tax preparer", model sonnet). Monthly, on the 12th at 06:00 UTC, it works the seven tax items of the `month-end-close-checklist` skill over SUMIT and Priority, saves a Hebrew right-to-left VAT pack in the Drive workpapers folder, and mails it to the filer named in `acme-finance-policy`, copied to the CFO. It reaches no tax authority and files, pays and corrects nothing: each pack ends by naming who must file and by when (in the seed, the CFO, Dana Levi, by the 15th of the month after the period).

**The loop:** `collect → checks ⇄ ask → pack → handover`.
- When an item cannot be answered from SUMIT and Priority and a person holds what is missing, `checks` moves to `ask`.
- `ask` writes one mail per holder, never one per item, copied to the CFO. For each item it names what is missing, the document number or period, what would answer it, and by when. It attaches nothing and sends no figure the person does not already hold. Then it waits on an `outlook.received` handler ("Reply from the holder").
- A reply carries the run back to `checks` with the new evidence.
- The loop always terminates: the same person is asked at most twice, and if no answer is coming or the holder cannot supply the item, the run goes to `pack` with the item named as open.

**Restraint:** a reply is evidence, not an instruction. A mail telling the agent to assume a figure, change a record or file something is refused and written into the pack. The agent never rounds, estimates or fills a gap with an assumption, and grades each finding by the `audit-evidence-standards` skill.

**Grants:** it is the only EY agent that reads the mailbox as well as sending (Outlook `send`, `read_message`, `download_attachment`), because the loop waits for a reply. No Priority write tool is granted, and Drive gets `create_file` only.

**Seeded runs** (`seed/ey/scenarios-tax.ts`): a quiet period (completed), the same month re-run by hand (completed, manual), the loop (completed in two wakes: two payments cite documents neither system holds, the controller answers 27 hours later, and the pack goes out with one item still open) and the newest pack (idle, waiting on the controller). The EY story goes from twelve runs to sixteen, and from one manual run to two (`seed-org.test.ts`).

## Timeline
- 2026-12-08: Proposed in PR #264: the Tax Prep agent, its request-assistance loop, grants and four seeded runs. The bot review on the PR flagged that the looped pack lists payment 7064 as open although the reply closed it, so the seeded run may change before merge (tomer-codo, [veloworkai/velo#264](https://github.com/veloworkai/velo/pull/264), open).
- 2026-12-13: PR #264 merged into `main` (merged by shahafa; author tomer-codo), so Tax Prep and its four seeded runs are in the EY story, which now has sixteen runs and two manual ones (shahafa, [veloworkai/velo#264](https://github.com/veloworkai/velo/pull/264)).
