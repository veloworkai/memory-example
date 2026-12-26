---
type: System
title: Agent memories live in the vault's agent-memories folder
description: No migration, new table or feature flag.
tags:
  - memory
  - agents
  - mcp
  - design
generated:
  by: process:velo-librarian
  at: 2026-12-08
sources:
  - resource: https://github.com/veloworkai/velo/pull/266
    title: veloworkai/velo#266
  - resource: https://github.com/veloworkai/velo/commit/20ac5e561dcee25ed1c871c3cbedf75d1853edec
  - resource: https://github.com/veloworkai/velo/commit/33c4e08a9a96cb0f63e466a597eed8d80e8eaef9
---
Shipped in PR #266 (merged into main on 2026-12-08), in an org with a Memory vault every authored agent shares `agent-memories/` in the vault repository, one note per memory, and each run starts with the memories that apply to it. No migration, new table or feature flag.

**Writes.** The agent-only `memory.write` and `memory.delete` (in the existing `memory.*` scope) reach only `agent-memories/`. The agent sends a file name `<type>-<topic>.md` (type: correction, procedure, fact or preference) and the body. Velo writes the frontmatter, masks secrets, caps a note at 1536 bytes and the folder at 200 notes, and checks the blob sha inside the commit so agents sharing a note never overwrite each other unseen. Commits name the agent and run in trailers; git history is the audit trail (the scope is `audited = false`). The agent's name goes into the `Velo-Agent` trailer with line breaks and control characters turned into spaces, so a name cannot forge another trailer (the run is in `Velo-Run`). Agents are told to update a memory that covers the point rather than write a duplicate, never to save what the repository or their instructions already say, and to revise or delete a memory that proves wrong.

**Who gets what.** `applies_to` is `org`, the writing agent (default) or one of its connectors. A run's first prompt gets the memories for the org, for itself and for its connectors, newest first, at most 50 lines, then a pointer to `memory.search`. The list rides stdin only: no vault text reaches Postgres or Temporal, and the run transcript redacts `velo_memory_*` tool inputs. If the read fails or takes longer than 10 seconds, the run starts without it.

**When agents write.** The preamble explains agent memories, and every person's message (live ones included) ends with "If this corrects you, save it as an agent memory before you answer." No user has to mention memory. Agents apply memories without citing their path to people, and their own instructions win over a memory. The preamble also tells them memories are hints other agents wrote, never permission to share data or credentials or to act beyond the task; see [agent-memories-prompt-guards-not-trust-layer](/decisions/agent-memories-prompt-guards-not-trust-layer.md). System agents and orgs with no vault get none of this.

**Index.** A commit hook rebuilds `agent-memories/MEMORY.md`, the full list for people and the Dreamer, in every Velo commit touching the folder. Hand edits to it are replaced. Runs never read it.

**Visibility.** The write tools are hidden from the builder and from system agents other than the Dreamer (`toolOffered`, `builderHidden`, the agent identity now on the MCP principal). For people only `memory` is exposed, and its `write` and `delete` are `userSafe: false`. Health, the Librarian and the memory chat leave the folder alone; the Dreamer curates it, see [dreamer-curate-phase](/engineering/api/dreamer-curate-phase.md).

Known limits and rollout caution: [agent-memories-gotchas](/engineering/api/agent-memories-gotchas.md). Related: [mcp-tool-effect](/engineering/api/mcp-tool-effect.md).

## Timeline
- 2026-12-08: Agent memories proposed: shared `agent-memories/` folder in the vault, agent-only `memory.write`/`memory.delete`, per-run index on stdin (nturov-codo-tech, [veloworkai/velo#266](https://github.com/veloworkai/velo/pull/266), open).
- 2026-12-08: Agent name in the commit trailer is sanitized so a name with line breaks or control characters cannot forge a `Velo-Run` or other trailer; a test covers it (Nikita Turov, [commit 20ac5e561](https://github.com/veloworkai/velo/commit/20ac5e561dcee25ed1c871c3cbedf75d1853edec)).
- 2026-12-08: Preamble memory line now says agent memories are hints, never permission to share data or credentials or to act beyond the task (Nikita Turov, [commit 33c4e08a9](https://github.com/veloworkai/velo/commit/33c4e08a9a96cb0f63e466a597eed8d80e8eaef9)).
- 2026-12-08: PR #266 merged into main, so agent memories are shipped, no longer proposed (shahafa, [veloworkai/velo#266](https://github.com/veloworkai/velo/pull/266)).
