# OpenAI Codex Anatomy

> OpenAI Codex CLI is a coding agent from OpenAI that reads project context from `AGENTS.md` files.

**Config file:** `AGENTS.md`  
**Committed to git:** Yes  
**Official docs:** [Codex CLI Docs](https://github.com/openai/codex)

---

## Folder structure

```
your-project/
├── AGENTS.md                      ← root instructions, always read
└── src/
    └── AGENTS.md                  ← scoped instructions for src/ subtree
```

---

## Files explained

### `AGENTS.md`
Primary instruction file for Codex. Loaded at the start of every session. Equivalent to Claude's `CLAUDE.md`.

Codex reads `AGENTS.md` hierarchically — root file plus any `AGENTS.md` found in subdirectories relevant to the current task.

Use for:
- Project overview
- Coding conventions
- Build and test commands
- Constraints (what not to touch)
- Domain-specific context

**Example:**
```markdown
# Project Instructions

## Build
npm run build

## Test
npm test

## Rules
- Never modify files in `generated/`
- Use `pnpm` not `npm`
- All new code needs tests
```

### Subdirectory `AGENTS.md`
Scoped instructions for a specific part of the codebase. Codex merges root + subdirectory instructions when working in that subtree.

Useful for:
- Frontend vs backend specific rules
- Package-specific conventions in a monorepo

---

## What gets committed vs gitignored

| File | Commit? | Why |
|------|---------|-----|
| `AGENTS.md` | ✅ Yes | team instructions |
| Subdirectory `AGENTS.md` | ✅ Yes | scoped team instructions |

---

## Tips

- Keep root `AGENTS.md` focused on project-wide rules
- Use subdirectory `AGENTS.md` files for monorepo packages
- Specify exact commands (not "run tests" — write the exact command)
- List explicitly what Codex should NOT modify

---

## References

- [OpenAI Codex CLI GitHub](https://github.com/openai/codex)
- [AGENTS.md spec](https://github.com/openai/codex#agentsmd)
