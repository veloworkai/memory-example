> A mock Company Brain for the fictional company **Acme**: the Memory vault of [Velo](https://www.velowork.io)'s local and demo environment (`pnpm db:seed`). Everything in it is invented.

# Company Brain

This repository is your company brain: a growing set of markdown notes about how your
organization actually works — decisions and the reasoning behind them, who owns
what, how the systems fit together, the runbooks and the rules.

Velo's agents maintain it. They read your team's Slack conversations, pull requests
and tickets, and record the durable facts here — each one with its provenance, so
every claim can be traced back to who said it, where, and when. A second agent wakes
on a schedule and tends what is already here: it fills the notes you asked for, fixes
links that point nowhere, and writes what it did and what it left for you into
`ops/brain-health.md` — an ordinary note you can read like any other. Nothing lands
without a commit, and the commit message names the source.

**Your notes live here and nowhere else.** Velo stores nothing about them — not
their text, not their titles, not even their paths. It reads this repository when
an agent asks a question and keeps the answer in memory for the length of a run.
`.velo/links.json` is the one file Velo writes for itself: an index of the notes'
titles and links, kept here beside them and rebuilt from them if it goes missing.
Delete the notes and Velo has nothing left to show.

**Edit anything.** These are normal files in a normal repository: correct a note,
rewrite one, add your own. The agents update notes in place and append to their
timelines; they do not revert your changes. They may relocate a note when it is
filed in the wrong folder — same note, same history, better address — but removing
knowledge from the brain is a human's call: when two notes look like one topic, you
get a pull request to accept or close, never a deletion. If something here is wrong,
fixing it is the right move.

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
opens with a short frontmatter block — its title, tags, and the date it was last
written — then states what is true now, and keeps its dated history under a
`## Timeline` heading, each entry linking the conversation or pull request it came
from. An entry ending in `(recovered)` was found later in your history rather than
recorded as it happened — its date is the day the thing was said, not the day an
agent found it.

## Reading it in Obsidian

This repository is a valid [Obsidian](https://obsidian.md) vault. Open it as one to get
the graph view, backlinks for any note, and fast local search across everything here
— the notes link each other with `[[wikilinks]]`, which is exactly what Obsidian
reads. Nothing extra is committed for it: there is no `.obsidian/` folder in this
repository, because Obsidian writes its own on first open and it is per-person
workspace state rather than anything about your knowledge. Add it to your
`.gitignore` if you would rather it stayed out of your commits.

`brain.yml` beside this file is the full convention document: note anatomy, the
frontmatter fields, and the rules the agents write by. Edit it to change how the
vault is organized.
