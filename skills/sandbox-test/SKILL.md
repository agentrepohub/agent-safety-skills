---
name: sandbox-test
description: Test a new skill, plugin or MCP server on a copy of the project before trusting it with real work. Use when installing something new or trying an untrusted tool.
---

# Sandbox Test

New tools earn trust on a copy, not on the real project.

## Rules

- Never first-run an untrusted tool against production data, a live site, or the only copy of a project.
- Use fake or sample data and, where possible, a throwaway API key with a spend cap.

## Steps

1. **Copy the project** — a duplicate folder or a fresh git branch/worktree. Confirm version control is on so every change is visible and reversible.
2. **Isolate access** — point the tool at the copy only. Narrow folder scope, read-only first if the tool supports it.
3. **Run one small real task** — the smallest job that shows whether it works, not the full workflow.
4. **Watch what it does** — files changed, commands run, network calls, data sent. Compare against what it claimed it would do.
5. **Check the diff** — review every change before keeping any of it. Unexpected files or config edits are findings, not noise.
6. **Decide** — promote to the real project with the same narrow permissions, keep testing, or remove it with safe-uninstall.

## Report format

What was tested, what the tool actually did (including surprises), and the verdict: safe to promote, promote with tighter limits, or do not use.
