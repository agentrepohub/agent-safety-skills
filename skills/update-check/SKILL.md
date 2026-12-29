---
name: update-check
description: Review what changed in a skill, plugin or MCP server update before applying it. Use when an update is available or the user asks whether to update an installed add-on.
---

# Update Check

A tool that was safe when you installed it can change in an update — new permissions, new network calls, new maintainer. Check the change, not just the version number.

## Rules

- Read the changelog/release notes and, when available, the diff of SKILL.md, scripts and config. Never apply the update during the check.
- If no changelog or diff is available, say so plainly — an undocumented update is itself a reason to wait.

## Check these

1. **Permission changes** — new file access, shell commands, hooks, or account access that was not there before.
2. **Network changes** — new URLs, uploads, telemetry, or a move from local to remote.
3. **Ownership changes** — new maintainer, transferred repo, changed package name. Supply-chain attacks often start here.
4. **New dependencies** — packages added in the update; are they known and from official sources?
5. **Breaking changes** — config format, removed features, anything that could break the current setup mid-work.
6. **Urgency claims** — "update immediately" pressure without a stated security reason is a red flag, not a reason.

## Report format

What changed, in plain words, grouped as: safe improvements / new access or data flow / breaking changes. End with: update now, update after backup, or skip this version — and why.
