---
name: secret-leak-check
description: Scan a project, config or pasted text for API keys, tokens and passwords before sharing, committing or publishing. Use before a git commit, a public post, or when the user asks if anything secret is exposed.
---

# Secret Leak Check

Find secrets before they end up somewhere public. Once a key is pushed to a public repo or pasted in a forum, assume it is compromised — deleting it later does not undo the exposure.

## Rules

- Never print a full secret back to the user. Show only the first 4 characters and where it was found.
- Never test a key by calling the API with it.
- If a real secret was already shared publicly, tell the user to revoke and rotate it first; cleanup second.

## Look for

1. **Key patterns** — `sk-`, `ghp_`, `github_pat_`, `AKIA`, `xoxb-`, `AIza`, bearer tokens, private keys (`-----BEGIN ... PRIVATE KEY-----`), database URLs with passwords.
2. **Config files** — `.env`, MCP configs with plain-text keys, settings files, shell profiles.
3. **Git history risk** — files about to be committed that contain keys; `.env` not covered by `.gitignore`.
4. **Screenshots and logs** — pasted terminal output, error messages, or config dumps that include tokens.
5. **Placeholders vs real keys** — `YOUR_API_KEY` is fine; a long random string is not. When unsure, treat it as real.

## Report format

List each finding: file/place, type of secret, first 4 characters only, and the fix (move to environment variable, add to `.gitignore`, rotate the key). End with a clear line: safe to share, or fix these first.
