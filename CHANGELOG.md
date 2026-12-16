# Changelog

Each release raises `version` in `plugins/costreveal/.claude-plugin/plugin.json`.

## Unreleased

- The README names Cursor Grok Build (formerly Cursor), as it was renamed on 2026-11-30.
- The README says Codex's extension for Visual Studio Code shares the CLI's sign in, so where its MCP servers settings offer no Authenticate, `codex mcp login costreveal` in a terminal signs it in.
- `investigate-spike` never calls a change or a commit the cause, likely or otherwise: it names each a lead, with what would confirm it, as a run on a real AWS bill had called a deploy the likely cause.

## 1.0.0

- The `costreveal` plugin, for Claude Code and Codex: CostReveal's MCP server, signed in through OAuth, and thirteen skills: `understand-spend`, `find-anomalies`, `investigate-spike`, `explain-change`, `cost-trend`, `forecast-and-budgets`, `top-cost-drivers`, `attribution-coverage`, `cost-of-a-service`, `savings-triage`, `ai-unit-economics`, `kubernetes-efficiency` and `change-cost-context`.
