# Agent Anatomy

> A community-maintained reference for the configuration folder structure of every major AI coding agent.

The `.claude/` folder has a clear anatomy. So does `.cursor/`. So does Codex. But no single place maps them all.

This repo is that place.

---

## Agents

| Agent | Folder | Status |
|-------|--------|--------|
| [Claude Code](./claude/) | `.claude/` | ✅ |
| [Cursor](./cursor/) | `.cursor/` | ✅ |
| [OpenAI Codex](./codex/) | `AGENTS.md` | ✅ |
| [Windsurf](./windsurf/) | `.windsurfrules` | 🙏 Needs contributor |
| [Aider](./aider/) | `.aider*/` | 🙏 Needs contributor |
| [GitHub Copilot](./copilot/) | `.github/copilot-instructions.md` | 🙏 Needs contributor |
| [Gemini CLI](./gemini/) | `GEMINI.md` | 🙏 Needs contributor |

---

## How to contribute

1. **Fork** this repo
2. **Create** a folder for your agent: `your-agent/README.md`
3. **Follow** the [template](./TEMPLATE.md)
4. **Open a PR** — we'll review and merge

Missing an agent? Open an issue. Wrong info? Open a PR.

---

## Structure of this repo

```
agent-anatomy/
├── claude/       ← Claude Code (.claude/)
├── cursor/       ← Cursor (.cursor/)
├── codex/        ← OpenAI Codex (AGENTS.md)
├── windsurf/     ← Windsurf (community)
├── ...           ← more agents via PRs
├── TEMPLATE.md   ← guide for new agents
└── CONTRIBUTING.md
```

---

## Star + share

If this helped you, star the repo. If you know an agent not listed — open a PR.
