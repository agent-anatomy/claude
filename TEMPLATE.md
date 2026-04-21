# Agent Name Anatomy

> One-line description of what this agent is.

**Config folder:** `.your-folder/` or `YOUR_FILE.md`  
**Committed to git:** Yes / Partial (note which files)  
**Official docs:** [link]

---

## Folder structure

```
your-project/
├── YOUR_CONFIG_FILE        ← what it does
└── .your-folder/
    ├── file-a              ← what it does
    ├── file-b              ← what it does
    └── subfolder/
        └── file-c          ← what it does
```

---

## Files explained

### `FILE_NAME`
What it is, what it controls, when to use it.

### `.folder/subfolder/`
What lives here, how agent uses it, gotchas.

---

## What gets committed vs gitignored

| File | Commit? | Why |
|------|---------|-----|
| `config.json` | ✅ Yes | team settings |
| `config.local.json` | ❌ No | personal overrides |

---

## Tips

- Tip 1
- Tip 2

---

## References

- [Official docs](https://...)
- [Community resource](https://...)
