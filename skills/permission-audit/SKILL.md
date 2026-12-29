---
name: permission-audit
description: Audit what an agent setup can currently access — files, shell, network, MCP servers, accounts — and what to lock down. Use when the user asks what their agent can touch or wants a security review of their setup.
---

# Permission Audit

List what the agent setup can reach today, then shrink it to what the user actually needs.

## Rules

- Read configs only; change nothing without the user's explicit approval for each change.
- Report what is actually configured, not what the docs say is possible. If a config cannot be read, say so.

## Inventory

1. **File access** — which folders, read or write? Whole home directory is a red flag; project-scoped is better.
2. **Shell** — can the agent run commands freely, or is approval required? Any auto-approve settings?
3. **MCP servers** — list each one with its access level (read/write), keys it holds, and whether it is local or remote.
4. **Accounts** — email, GitHub, cloud, browser sessions the agent can act through. Sending/posting/paying actions deserve approval gates.
5. **Hooks and background tasks** — anything that runs automatically on file save, commit, or schedule.
6. **Stored secrets** — keys in plain-text configs vs environment variables.

## Report format

A table: component, access level, risk (low/medium/high), suggested tightening. End with the top 3 changes that reduce risk most, in order. Never call a setup "secure" — say what is locked down and what remains open.
