# Cursor Anatomy

> Cursor is an AI-first code editor (fork of VS Code). It reads project rules from `.cursor/rules/` and a legacy `.cursorrules` file.

**Config folder:** `.cursor/`  
**Committed to git:** Yes (rules), No (local state)  
**Official docs:** [Cursor Docs](https://docs.cursor.com)

---

## Folder structure

```
your-project/
├── .cursorrules                   ← legacy global rules (deprecated, still works)
└── .cursor/
    ├── rules/                     ← project rules (current standard)
    │   ├── code-style.mdc         ← always-on rule
    │   ├── testing.mdc            ← always-on rule
    │   └── api-conventions.mdc    ← always-on rule
    └── mcp.json                   ← MCP server config (gitignored if has secrets)
```

---

## Files explained

### `.cursorrules` (legacy)
Single file containing all project rules. Still supported but deprecated in favor of `.cursor/rules/`. If you have this, migrate to modular rules files.

### `.cursor/rules/`
Modular rules files in `.mdc` format (Markdown with frontmatter). Each file is a rule that Cursor can apply.

**Rule types (set via frontmatter):**

| Type | `alwaysApply` | When active |
|------|--------------|-------------|
| Always | `true` | Every request |
| Auto | `false` + `globs` | When matching files are in context |
| Agent-requested | `false` | Agent decides based on description |
| Manual | (none) | Only when `@rule-name` referenced |

**Example rule** — `.cursor/rules/code-style.mdc`:
```markdown
---
description: Code style and formatting rules
alwaysApply: true
---

- Use 2-space indentation
- Prefer `const` over `let`
- No trailing whitespace
```

**Example auto rule** — `.cursor/rules/testing.mdc`:
```markdown
---
description: Testing conventions for test files
alwaysApply: false
globs: ["**/*.test.ts", "**/*.spec.ts"]
---

- Use describe/it blocks
- Mock external services
- Test edge cases explicitly
```

### `.cursor/mcp.json`
MCP (Model Context Protocol) server configuration for this project. Defines tools Cursor can call.

```json
{
  "mcpServers": {
    "my-tool": {
      "command": "npx",
      "args": ["-y", "@my-org/mcp-server"]
    }
  }
}
```

Gitignore if it contains API keys or secrets.

---

## What gets committed vs gitignored

| File | Commit? | Why |
|------|---------|-----|
| `.cursorrules` | ✅ Yes | team rules (legacy) |
| `.cursor/rules/` | ✅ Yes | team rules (current) |
| `.cursor/mcp.json` | ⚠️ Depends | gitignore if has secrets |

---

## Tips

- Migrate from `.cursorrules` to `.cursor/rules/` — more granular control
- Use `globs` to scope rules to specific file types (e.g., only apply React rules to `*.tsx`)
- Keep always-on rules short — they consume context on every request
- Use `@rule-name` in chat to reference a manual rule inline

---

## References

- [Cursor Rules Docs](https://docs.cursor.com/context/rules)
- [MCP in Cursor](https://docs.cursor.com/context/mcp)
