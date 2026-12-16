# Changelog

Each release raises `version` in `plugins/costreveal/.claude-plugin/plugin.json`.

## Unreleased

- `investigate-spike` never calls a change or a commit the cause, likely or otherwise: it names each a lead, with what would confirm it, as a run on a real AWS bill had called a deploy the likely cause.

## 1.0.0

- The `costreveal` plugin, for Claude Code and Codex: CostReveal's MCP server, signed in through OAuth, and thirteen skills: `understand-spend`, `find-anomalies`, `investigate-spike`, `explain-change`, `cost-trend`, `forecast-and-budgets`, `top-cost-drivers`, `attribution-coverage`, `cost-of-a-service`, `savings-triage`, `ai-unit-economics`, `kubernetes-efficiency` and `change-cost-context`.
