---
name: backup-before-change
description: Back up agent config and project files before any change, with a clear restore path. Use before editing settings, MCP configs, CLAUDE.md, or applying updates.
---

# Backup Before Change

Most agent breakage is a config edit with no way back. Thirty seconds of backup prevents an hour of repair.

## Rules

- Back up before editing, not after something breaks.
- Never overwrite the only backup. Keep dated copies and say where they are.
- A backup you cannot restore is not a backup — state the exact restore steps.

## Steps

1. **Identify what will change** — the exact files: settings, MCP config, CLAUDE.md/AGENTS.md, skill folders, theme or site files.
2. **Copy with a dated name** — e.g. `settings.backup-2026-12-29.json`, next to the original or in a `backups/` folder.
3. **Note the current state** — versions, what works now, so "back to normal" is checkable.
4. **Make the change in small steps** — one change, verify the agent/site still works, then the next. A combined deploy that breaks tells you nothing about which part failed.
5. **If it breaks, restore first, debug second** — put the backup back, confirm normal, then investigate on the copy.
6. **Clean up later** — keep the newest few backups; delete old ones only when the user agrees.

## Report format

What was backed up, where, the restore command/steps, and what change is about to happen.
