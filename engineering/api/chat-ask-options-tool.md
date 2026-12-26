---
type: System
title: "Chat ask_options: assistants ask the person to choose (veloworkai/velo#301)"
description: ask_options is a local chat tool any chat agent may offer (askOptionsTool, exported from @/chat).
tags:
  - chat
  - composer
  - agents
  - skills
  - gotcha
generated:
  by: process:velo-librarian
  at: 2026-12-21
sources:
  - resource: https://github.com/veloworkai/velo/pull/301
    title: veloworkai/velo#301
---
`ask_options` is a local chat tool any chat agent may offer (`askOptionsTool`, exported from `@/chat`). The agent composer (the builder's assistant) and the skill composer (the Library assistant) both offer it. The model passes a question and 2 to 4 short answers. The tool emits `chat.options` (`CHAT_OPTIONS_EVENT`, a `ChatOptionsPrompt`) to the browser, and the model gets a receipt telling it to end its turn.

- **Non-blocking.** The options can be picked on the newest finished answer. A pick is sent as the person's next message.
- **One per turn.** A second question in the same turn is refused.
- **Never beside a draft.** `askOptionsTool({ notWith: [...] })` refuses to run in the same response as the tools it names. The composers name their draft tool (`emit_agent_draft` for the agent composer), so a turn either drafts or asks.
- **Composer guidance.** The composer's prompt says to ask only when the answer changes the draft materially and no sensible default exists, at most once per turn, and to end the turn right after. It still says to build the whole agent on the first ask rather than run a questionnaire. See [agent-composer-trigger-filters](/engineering/api/agent-composer-trigger-filters.md) for the draft tool.
- A local tool's context also names the tools called beside it in the same response (`alongside`) and those that succeeded earlier in the turn (`earlier`).

The run-side equivalent is `workflow.ask`: [run-ask-question](/engineering/api/run-ask-question.md).

Code: `packages/api/src/chat/agent/ask-options.tool.ts`, `packages/api/src/agents/composer/`; docs in `packages/api/src/chat/CLAUDE.md`.

## Timeline
- 2026-12-21: PR #301 merged into main, adding `ask_options` to the agent and skill composers (nturov-codo-tech, [veloworkai/velo#301](https://github.com/veloworkai/velo/pull/301)).
