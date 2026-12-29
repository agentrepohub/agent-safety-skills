---
name: mcp-config-check
description: Review an MCP server config before adding it to Claude Code, Codex, Cursor or Antigravity. Use when the user pastes an MCP config, an install command, or asks whether an MCP server is safe.
---

# MCP Config Check

An MCP server gives your agent new tools — and new access. Review the config before it goes into the user's setup.

## Rules

- Read only. Never run the install command or start the server during the check.
- If the server's source or docs are not available, say so; do not invent what it does.

## Check these, in order

1. **Source** — Is this the official package/repo for that server? Watch for look-alike package names (typosquatting) in `npx`/`uvx` commands.
2. **Access level** — What can it touch? Read-only or write? Which folders (a scoped project folder vs the whole home directory)? Browser, email, database, cloud account?
3. **Keys and tokens** — Which API keys does it need? Are they pasted in plain text in the config? Suggest environment variables and the narrowest key scope available.
4. **Network** — Local stdio server or remote URL? For remote servers: who runs it, and what data leaves the machine?
5. **Destructive tools** — Does it expose delete, send, pay, or deploy actions? Those should need human approval before running.
6. **Cost** — Free, subscription, or usage-billed? A "free" server can still burn API credits through the model calls it triggers.

## Report format

Summarize in plain words: what it can access, what it costs, where data goes. End with:

- **Looks reasonable** / **Add with caution** (list why) / **Do not add** (name the exact problem).

Suggest the safest version of the config when one exists: narrower folder scope, read-only mode, key via environment variable.
