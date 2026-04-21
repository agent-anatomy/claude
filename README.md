# Claude Code — Starter Boilerplate

> A ready-to-use `.claude/` folder + `CLAUDE.md` for your project. Clone, copy, edit.

Part of [agent-anatomy](https://github.com/agent-anatomy) — boilerplates for every AI coding agent.

---

## Usage

```bash
# Clone into a temp folder
git clone https://github.com/agent-anatomy/claude.git .claude-boilerplate

# Copy into your project
cp .claude-boilerplate/CLAUDE.md ./CLAUDE.md
cp .claude-boilerplate/CLAUDE.local.md.example ./CLAUDE.local.md
cp -r .claude-boilerplate/.claude ./.claude

# Clean up
rm -rf .claude-boilerplate
```

Then edit `CLAUDE.md` and `.claude/` to match your project.

---

## What's included

```
.claude/
├── settings.json              ← default permissions (edit as needed)
├── settings.local.json.example → copy → settings.local.json (gitignored)
├── commands/
│   ├── review.md              → /project:review
│   ├── fix-issue.md           → /project:fix-issue
│   └── deploy.md              → /project:deploy
├── rules/
│   ├── code-style.md          ← coding conventions
│   ├── testing.md             ← test rules
│   └── api-conventions.md     ← API patterns
└── agents/
    ├── code-reviewer.md       ← strict review persona
    └── security-auditor.md    ← security audit persona
CLAUDE.md                      ← main instruction file (edit this first)
CLAUDE.local.md.example        → copy → CLAUDE.local.md (gitignored)
```

---

## What to commit vs gitignore

| File | Commit? |
|------|---------|
| `CLAUDE.md` | ✅ Yes |
| `CLAUDE.local.md` | ❌ No — personal |
| `.claude/settings.json` | ✅ Yes |
| `.claude/settings.local.json` | ❌ No — personal |
| `.claude/commands/` | ✅ Yes |
| `.claude/rules/` | ✅ Yes |
| `.claude/agents/` | ✅ Yes |

Add to your `.gitignore`:
```
CLAUDE.local.md
.claude/settings.local.json
```

---

## Other agents

| Agent | Boilerplate |
|-------|-------------|
| Cursor | [agent-anatomy/cursor](https://github.com/agent-anatomy/cursor) |
| OpenAI Codex | [agent-anatomy/codex](https://github.com/agent-anatomy/codex) |
| Windsurf | [agent-anatomy/windsurf](https://github.com/agent-anatomy/windsurf) |
| More... | [agent-anatomy](https://github.com/agent-anatomy) |
