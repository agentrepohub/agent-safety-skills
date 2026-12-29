---
name: api-key-scope-check
description: Check whether an API key or token has more permission than the task needs, and how it is stored. Use when the user is about to give a key to a tool, skill or MCP server.
---

# API Key Scope Check

A key with full access turns a small tool bug into a big incident. Give every tool the narrowest key that still works.

## Rules

- Never print the full key. First 4 characters only.
- Never test the key by calling the API.
- If the provider's permission options are not documented in the shared material, say so instead of guessing.

## Check these

1. **What the tool actually needs** — read or write? One repo/project/account or everything? List the minimum.
2. **What the key allows** — compare against the minimum. Flag admin/full-access keys used for read-only jobs.
3. **Expiry** — does the key expire? A short-lived key limits damage if it leaks.
4. **Storage** — environment variable or secret store is good; plain text in a config, repo, or chat is not.
5. **Sharing** — one key per tool, so revoking one does not break everything else and leaks are traceable.
6. **Spend limits** — for billed APIs, is there a hard cap or alert? An uncapped key plus a looping agent is a bill.

## Report format

Minimum needed vs what the key allows, storage verdict, and the exact narrower key to create instead when one exists.
