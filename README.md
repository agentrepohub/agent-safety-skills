# Agent Safety Skills

Free safety-check skills for **Claude Code**, **Codex** and **Antigravity** — check a skill, MCP server or config **before** you install it, not after something breaks.

Most skill packs teach your agent new tricks. This pack teaches it to stop and check first: what access does this thing want, what will it cost, is it leaking secrets, and how do you remove it cleanly?

🌐 Verified guides: [agentrepohub.com](https://agentrepohub.com) · 🛠️ Free tools: [agentrepohub.com/tools](https://agentrepohub.com/tools/) · 🐦 X: [@agentrepohub](https://x.com/agentrepohub)

## The skills

| Skill | What it does |
|---|---|
| [skill-safety-check](skills/skill-safety-check/SKILL.md) | Read a SKILL.md and its scripts before installing — flags shell commands, downloads, and instructions that don't match the description |
| [mcp-config-check](skills/mcp-config-check/SKILL.md) | Review an MCP server config — what it can access, which keys it needs, and whether the install command is trustworthy |
| [secret-leak-check](skills/secret-leak-check/SKILL.md) | Scan a project for API keys and tokens that are about to be shared, committed or pasted somewhere public |
| [cost-estimate](skills/cost-estimate/SKILL.md) | Estimate what a tool or workflow will really cost — subscriptions plus API/model usage, before you commit |
| [permission-audit](skills/permission-audit/SKILL.md) | List what your agent setup can currently touch — files, shell, network, accounts — and what to lock down |
| [safe-uninstall](skills/safe-uninstall/SKILL.md) | Remove a skill, plugin or MCP server completely — config entries, files, and leftover permissions |

## Install

Copy the skill folder you want into your agent's skills directory:

- **Claude Code:** `~/.claude/skills/` (or `.claude/skills/` in a project)
- **Codex:** `~/.codex/skills/`
- **Antigravity:** your workspace skills folder

Or install with the skills CLI:

```bash
npx skills add agentrepohub/agent-safety-skills
```

Then just ask, for example: *"Check this skill before I install it"* and paste the SKILL.md or repo link.

## How these checks work

Every skill follows the same rule: **read first, run never.** The checks read files and configs and report what they find — they do not execute install scripts, download code, or change your settings. If something is not documented, the report says so plainly instead of guessing.

## Honest limits

These skills reduce risk; they do not make anything "100% safe". A skill file can be changed after you check it, and no text review catches everything. Always install from the official source, keep version control on, and test new tools on a copy of your project first.

## License

MIT — use them, fork them, improve them.
