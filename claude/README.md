# Claude Code Anatomy

> Claude Code is Anthropic's official CLI for Claude. It reads project context from a `.claude/` folder and `CLAUDE.md` files.

**Config folder:** `.claude/`  
**Committed to git:** Partially (see table below)  
**Official docs:** [Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code)

---

## Folder structure

```
your-project/
├── CLAUDE.md                      ← team instructions, committed
├── CLAUDE.local.md                ← personal overrides, gitignored
└── .claude/                       ← the control center
    ├── settings.json              ← permissions + config, committed
    ├── settings.local.json        ← personal permissions, gitignored
    ├── commands/                  ← custom slash commands
    │   ├── review.md              → /project:review
    │   ├── fix-issue.md           → /project:fix-issue
    │   └── deploy.md              → /project:deploy
    ├── rules/                     ← modular instruction files
    │   ├── code-style.md
    │   ├── testing.md
    │   └── api-conventions.md
    ├── skills/                    ← auto-invoked workflows
    │   ├── security-review/
    │   │   └── SKILL.md
    │   └── deploy/
    │       └── SKILL.md
    └── agents/                    ← subagent personas
        ├── code-reviewer.md
        └── security-auditor.md
```

---

## Files explained

### `CLAUDE.md`
Primary instruction file. Claude reads this at the start of every session. Use for:
- Project overview and architecture
- Coding conventions and style rules
- Commands to run (build, test, lint)
- What NOT to do
- Domain knowledge Claude needs

Supports hierarchical loading: root `CLAUDE.md` + any `CLAUDE.md` in subdirectories.

### `CLAUDE.local.md`
Personal overrides — gitignored. Use for your own preferences that shouldn't apply to the whole team (e.g., preferred verbosity, personal shortcuts).

### `.claude/settings.json`
Permissions and tool configuration for the project. Controls which tools Claude can run without asking. Committed so the whole team gets the same defaults.

```json
{
  "permissions": {
    "allow": ["Bash(npm:*)", "Bash(git:*)"],
    "deny": ["Bash(rm -rf:*)"]
  }
}
```

### `.claude/settings.local.json`
Your personal permission overrides — gitignored. Merged on top of `settings.json`.

### `.claude/commands/`
Custom slash commands scoped to this project. Each `.md` file becomes a `/project:<name>` command. The file content is the prompt sent to Claude when you invoke the command.

**Example** — `.claude/commands/review.md`:
```markdown
Review the staged changes. Check for bugs, security issues, and style violations.
```
Invoke with: `/project:review`

### `.claude/rules/`
Modular instruction files loaded alongside `CLAUDE.md`. Break large instruction sets into topic files here (testing rules, API conventions, etc.).

### `.claude/skills/`
Auto-invoked workflow definitions. Each subfolder is a skill with a `SKILL.md` describing when and how Claude should invoke it automatically.

### `.claude/agents/`
Subagent persona definitions. Define specialized agents Claude can spawn for isolated tasks (e.g., a strict security-auditor persona).

---

## What gets committed vs gitignored

| File | Commit? | Why |
|------|---------|-----|
| `CLAUDE.md` | ✅ Yes | team instructions |
| `CLAUDE.local.md` | ❌ No | personal overrides |
| `.claude/settings.json` | ✅ Yes | shared permissions |
| `.claude/settings.local.json` | ❌ No | personal permissions |
| `.claude/commands/` | ✅ Yes | shared slash commands |
| `.claude/rules/` | ✅ Yes | shared rules |
| `.claude/skills/` | ✅ Yes | shared workflows |
| `.claude/agents/` | ✅ Yes | shared agent personas |

---

## Tips

- Keep `CLAUDE.md` under ~1000 tokens — Claude reads it every session
- Split large instruction sets across `rules/` files instead of one giant `CLAUDE.md`
- Personal editor preferences go in `CLAUDE.local.md`, never `CLAUDE.md`
- Run `/init` to auto-generate a starter `CLAUDE.md` from your codebase

---

## References

- [Official Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code)
- [CLAUDE.md reference](https://docs.anthropic.com/en/docs/claude-code/memory)
- [Settings reference](https://docs.anthropic.com/en/docs/claude-code/settings)
