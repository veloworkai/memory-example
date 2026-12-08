---
id: agent-memories
title: Agent memories live in the vault's agent-memories folder
tags: [memory, agents, mcp, design]
updated: 2026-12-08
sources:
  - https://github.com/veloworkai/velo/pull/266
---
Per PR #266 (open as of 2026-12-08, not yet merged), in an org with a Memory vault every authored agent shares `agent-memories/` in the vault repository, one note per memory, and each run starts with the memories that apply to it. No migration, new table or feature flag.

**Writes.** The agent-only `memory.write` and `memory.delete` (in the existing `memory.*` scope) reach only `agent-memories/`. The agent sends a file name `<type>-<topic>.md` (type: correction, procedure, fact or preference) and the body. Velo writes the frontmatter, masks secrets, caps a note at 1536 bytes and the folder at 200 notes, and checks the blob sha inside the commit so agents sharing a note never overwrite each other unseen. Commits name the agent and run in trailers; git history is the audit trail (the scope is `audited = false`).

**Who gets what.** `applies_to` is `org`, the writing agent (default) or one of its connectors. A run's first prompt gets the memories for the org, for itself and for its connectors, newest first, at most 50 lines, then a pointer to `memory.search`. The list rides stdin only: no vault text reaches Postgres or Temporal, and the run transcript redacts `velo_memory_*` tool inputs. If the read fails or times out, the run starts without it.

**When agents write.** The preamble explains agent memories, and every person's message (live ones included) ends with "If this corrects you, save it as an agent memory before you answer." No user has to mention memory. Agents apply memories without citing their path to people, and their own instructions win over a memory.

**Index.** A commit hook rebuilds `agent-memories/MEMORY.md`, the full list for people and the Dreamer, in every Velo commit touching the folder. Runs never read it.

**Visibility.** The write tools are hidden from the builder and from system agents other than the Dreamer (`toolOffered`, `builderHidden`, the agent identity now on the MCP principal). For people only `memory` is exposed, and its `write` and `delete` are `userSafe: false`. Health, the Librarian and the memory chat leave the folder alone; the Dreamer curates it, see [[dreamer-curate-phase]].

Known limits and rollout caution: [[agent-memories-gotchas]]. Related: [[mcp-tool-effect]].

## Timeline
- 2026-12-08: Agent memories proposed: shared `agent-memories/` folder in the vault, agent-only `memory.write`/`memory.delete`, per-run index on stdin (nturov-codo-tech, [veloworkai/velo#266](https://github.com/veloworkai/velo/pull/266), open).
