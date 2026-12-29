# Example reports

What a check actually looks like. These are illustrative examples with made-up tool names.

## skill-safety-check — "Install with caution"

> **Identity:** Published by the same account as the official site; updated 3 days ago.
> **Shell commands:** Runs `npm install` inside your project only. No deletes, no global installs.
> **Downloads:** None.
> **Network:** Sends your prompt text to `api.example-tool.com` for processing — this is not mentioned in the description.
> **Secrets:** Asks for an API key, stored in plain text in the config.
> **Verdict: Install with caution.** It works as described, but your prompts leave your machine and the key is stored unencrypted. Use a scoped key and do not use it on private code.

## mcp-config-check — "Do not add"

> **Source:** The `npx` package name is one letter different from the official server (typosquat risk).
> **Access:** Requests your whole home directory, read and write.
> **Keys:** Wants a GitHub token with full repo access for a read-only job.
> **Verdict: Do not add.** Install the official package instead, scope it to the project folder, and use a read-only token.

## secret-leak-check — "Fix these first"

> Found 2 items:
> 1. `.env` — API key `sk-p...`, and `.env` is **not** in `.gitignore`. It would be committed.
> 2. `notes.md` — GitHub token `ghp_...` pasted in a setup note.
> **Fix:** Add `.env` to `.gitignore`, move the token out of notes, and rotate both keys if this folder was ever shared.
> **Verdict: Not safe to share yet.**

## cost-estimate — summary

> | Item | Type | Monthly | Assumption |
> |---|---|---|---|
> | Tool subscription | Fixed | $20 | Pro plan, monthly billing |
> | Model/API usage | Usage | $12–$40 | 10–30 runs/day at your current pace |
> | **Total** | | **$32–$60** | Light month / heavy month |
>
> Not worth it if your runs drop below ~5/day — the fixed plan alone would cost more than pay-as-you-go.
