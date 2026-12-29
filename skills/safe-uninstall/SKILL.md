---
name: safe-uninstall
description: Remove a skill, plugin or MCP server completely, including config entries and leftover permissions. Use when the user wants to uninstall or disable an agent add-on.
---

# Safe Uninstall

Removing the folder is not enough — config entries, hooks and stored keys often stay behind and keep working.

## Rules

- Show the removal plan first and get approval before deleting anything.
- Back up config files before editing them, and say where the backup is.
- Never delete user data (projects, notes, exports) as part of removing a tool.

## Steps

1. **Find every trace** — skill/plugin folder, MCP config entry, hooks, settings entries, shell profile lines, scheduled tasks, stored API keys for that tool.
2. **Disable before delete** — when possible, disable first and confirm the agent still starts cleanly.
3. **Remove config entries** — edit JSON/TOML carefully; keep the file valid. A broken config can stop the agent from starting.
4. **Revoke access** — remind the user to revoke API keys/tokens issued for that tool; deleting the local copy does not revoke the key.
5. **Verify** — restart/reload the agent, confirm the tool is gone from its list, and confirm nothing else broke.

## Report format

What was removed, what was left intentionally (backups, user data), and any manual step still needed (key revocation, account disconnect).
