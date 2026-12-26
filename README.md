> A mock Memory for the fictional company **Acme**: the Memory vault of [Velo](https://www.velowork.io)'s local and demo environment (`pnpm db:seed`). Everything in it is invented.

# Memory

This repository is your memory: a growing set of markdown notes about how your
organization actually works — decisions and the reasoning behind them, who owns
what, how the systems fit together, the runbooks and the rules.

Velo's agents maintain it. They read your team's Slack conversations, pull requests
and tickets, and record the durable facts here — each one with its provenance, so
every claim can be traced back to who said it, where, and when. A second agent wakes
on a schedule and tends what is already here: it fills the notes you asked for, fixes
links that point nowhere, and writes what it did and what it left for you into
`ops/memory-health.md` — an ordinary note you can read like any other. Nothing lands
without a commit, and the commit message names the source.

**Your notes live here and nowhere else.** Velo stores nothing about them — not
their text, not their titles, not even their paths. It reads this repository when
an agent asks a question and keeps the answer in memory for the length of a run.
Velo writes two kinds of file of its own, all rebuilt from the notes: an `index.md` in
each folder, which lists its notes, and `.velo/links.json`, an index of titles and links.
Delete the notes and Velo has nothing left to show.

**Edit anything.** These are normal files in a normal repository: correct a note,
rewrite one, add your own. The agents update notes in place and append to their
timelines; they do not revert your changes. They may relocate a note when it is
filed in the wrong folder — same note, same history, better address — but removing
knowledge from the memory is a human's call. When the dreamer is sure two notes are one
topic it folds them together, both histories kept, in one commit you can revert; when it
is not sure it lists them in `ops/memory-health.md` for you to decide. Every earlier
version of a note is in this repository's history. If something here is wrong, fixing
it is the right move.

## How it is organized

| Folder | What belongs in it |
| --- | --- |
| `decisions/` | A choice the organization made, and why |
| `people/` | Who owns what: DRIs, roles, hires and departures, rotations, rosters |
| `ops/` | How work gets done: runbooks, procedures, incident records, postmortems |
| `policies/` | Rules and constraints only — what is required, forbidden, or needs approval |
| `engineering/` | How the systems work, one subfolder per area |

Folders appear as knowledge arrives, so early on you will see only a few of these —
an empty folder means nothing has been recorded on that topic yet, not that the
topic is unwelcome. Notes are kebab-case `.md` files, one topic each. Every note
opens with a short frontmatter block — its type, title, description, and when it was
last written — then states what is true now, and keeps its dated history under a
`## Timeline` heading, each entry linking the conversation or pull request it came
from. An entry ending in `(recovered)` was found later in your history rather than
recorded as it happened — its date is the day the thing was said, not the day an
agent found it.

## The format

This repository is an [Open Knowledge Format](https://okf.md) bundle: plain markdown with
a little YAML, which any OKF tool can read. Start from `index.md`: it
links the index of every folder, and each of those lists its notes.

A note looks like this:

```markdown
---
type: Policy
title: Deploy freeze policy
description: No deploys after 16:00 Friday or during an announced freeze window.
tags: [releases]
generated:
  by: process:velo-librarian
  at: '2026-08-18'
sources:
  - resource: https://github.com/acme/api/pull/412
    title: acme/api#412
---

No deploys after 16:00 Friday, or during a freeze window announced in #eng.
Hotfixes are exempt with an approval from [on-call](/people/on-call.md).

## Timeline
- 2026-08-18: Extended the freeze to Fridays (Dana Kim, #eng).
- 2026-06-02: Policy first stated in the release review (Omer Levi, [acme/api#412](https://github.com/acme/api/pull/412)).
```

- `type` is the one required key. `generated` says who last changed the note and when, not
  when the facts happened. `sources` lists what the text rests on, newest first, at most 10.
  Any other key you add is kept.
- The text under the frontmatter says what is true now and is edited in place. Entries under
  `## Timeline` are added, never rewritten.
- To ask for a note, commit a title and a line with `status: draft`. An agent fills it in
  when it finds the material, and removes the key.
- Link a note by its path from the root of this repository, starting with `/`. When you move
  a note, change the links to it too.
- Update the note a topic already has rather than add a second one. A step-by-step procedure
  or an incident belongs in `ops/`, not `policies/`.

## Reading it in Obsidian

This repository is a valid [Obsidian](https://obsidian.md) folder of notes. Open it as a vault to get
the graph view, backlinks for any note, and fast local search across everything here
— the notes link each other with ordinary markdown links, which Obsidian and GitHub
both follow. Nothing extra is committed for it: there is no `.obsidian/` folder in this
repository, because Obsidian writes its own on first open and it is per-person
workspace state rather than anything about your knowledge. Add it to your
`.gitignore` if you would rather it stayed out of your commits.
