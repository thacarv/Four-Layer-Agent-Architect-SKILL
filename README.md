# `agent-skills`

Production-tested **Four-Layer-Agent-Architect-SKILL** (`SKILL.md` open standard) built from real-world AI Engineering work designing, tuning, and maintaining LLM + RAG conversational systems.

Compatible with **Antigravity**, **Claude Code**, **Cursor**, **Codex**, and web-based workspaces (Claude Projects, Custom GPTs, Gemini Gems).

---

## Available Skills

| Skill | Focus | Key Engineering Principles |
|---|---|---|
| [`four-layer-agent-architect`](./four-layer-agent-architect/SKILL.md) | Designing, migrating, and maintaining customer-service AI agents (WhatsApp, chat, and voice/TTS) | 4-Layer separation, **KV-Cache** prefix preservation, **U-curve** attention mitigation, **Contextual Header Chunking** for RAG, **Minimal-Diff** prompt maintenance, and small-model (`mini`) safety guardrails |

---

## Why `four-layer-agent-architect` Exists

Most production failures in conversational AI agents do not come from weak base models — they come from **unstructured prompt sprawl**:

- Stuffing entire catalogs and FAQs into the System Message inflates token cost, degrades recall in the middle of the prompt (**U-curve**), and invalidates **KV-Cache** when dynamic data is mixed into the prefix.
- Updating one business policy without auditing old restrictions or few-shot examples creates silent contradictions.
- Small, low-latency models (`mini` / 7B–14B) easily leak inline parenthetical meta-instructions (e.g., `(ONLY MENTION IF ASKED)`) or suffer from **lexical priming** when prompts repeat example filler words.

This skill encodes a strict **4-Layer Architecture** and an **incremental Minimal-Diff workflow** so teams can onboard new operators and evolve production agents safely without regressions.

---

## Repository Structure

```text
agent-skills/
├── README.md
└── four-layer-agent-architect/
    └── SKILL.md
```

---

## Installation & Usage

### Antigravity
Copy the skill folder into your global or workspace skills directory:
```bash
# Global (all workspaces)
cp -r four-layer-agent-architect ~/.gemini/config/skills/

# Project-scoped
cp -r four-layer-agent-architect .agents/skills/
```

### Claude Code / Cursor / Codex
Copy `four-layer-agent-architect/` into your agent's skills directory (e.g., `.claude/skills/` or `.agents/skills/`).

### Web Chats (Claude Projects / Custom GPTs / Gemini Gems)
Attach `four-layer-agent-architect/SKILL.md` as project instructions and invoke it with:
- `"Structure an agent from scratch using the 4-layer architecture"`
- `"Update the agent with this new info: ..."`

---

## License

MIT
