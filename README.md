# CostReveal for Claude Code

**Ask CostReveal what your AI, cloud and API spend is for, and trace a cost spike to the commit, without leaving Claude Code.**

This repository is a Claude Code plugin marketplace with one plugin, `costreveal`. It connects Claude Code to CostReveal's MCP server and adds three skills that walk the agent through CostReveal's evidence. CostReveal answers only about figures and changes, and never reads your code: the agent reads your repository, with your own access.

## Install

In Claude Code:

```
/plugin marketplace add CostReveal/costreveal-claude
/plugin install costreveal@costreveal
```

Then run `/mcp`, choose **costreveal**, and sign in. CostReveal opens in your browser and asks you to approve Claude Code; it then reads as you, with your role and only the projects, or the part of a project, you may see, and changes nothing. Disconnect it at any time under **Account, Security, Connected apps** in CostReveal.

From a shell:

```sh
claude plugin marketplace add CostReveal/costreveal-claude
claude plugin install costreveal@costreveal
claude mcp login costreveal
```

## Skills

| Skill                               | What it answers                                                                                                                                     |
| :---------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/costreveal:understand-spend`      | The organization's projects, the month's total, how much is explained, unknown or not yet invoiced, whether it reconciles, and the next best action |
| `/costreveal:find-anomalies`        | Each anomaly by service, usage type, owner or saved view, largest first, with its owner and status                                                  |
| `/costreveal:investigate-spike`     | An anomaly from what drove it, what moved and what changed to the commit in your repository that explains it, with how strong the link is           |
| `/costreveal:explain-change`        | Why a month differs from the month before or a year before, divided exactly by every dimension                                                      |
| `/costreveal:cost-trend`            | Spend over recent months and days, and what drove each move                                                                                         |
| `/costreveal:forecast-and-budgets`  | This month's and next month's forecasts with their range and confidence, and each budget's state                                                    |
| `/costreveal:top-cost-drivers`      | What spend goes to by any dimension, then a second, each with its basis                                                                             |
| `/costreveal:attribution-coverage`  | How much each dimension explains, where the unknown spend is, and what would explain the most                                                       |
| `/costreveal:cost-of-a-service`     | What a team, feature, customer, service or workload costs, its trend, and its savings                                                               |
| `/costreveal:savings-triage`        | Every cloud's recommendations, idle capacity and container rightsizing, largest first, with owners                                                  |
| `/costreveal:ai-unit-economics`     | Cost per customer, feature and user, unit costs such as per order, and margin by customer                                                           |
| `/costreveal:kubernetes-efficiency` | Each cluster's bill by namespace and workload, its idle capacity, and rightsizing                                                                   |
| `/costreveal:change-cost-context`   | What a pull request's cost drivers cost today, their trend and recent anomalies, as measured context for its review                                 |

Claude also uses them on its own when you ask, for example, "why did EC2 spend jump on Tuesday, and which commit did it?"

Each skill uses only the MCP server's read only tools, listed in [the MCP server docs](https://docs.costreveal.com/mcp-server). Amounts are exact decimal strings and every figure carries its basis: direct from the bill, inferred from a tag or rule, allocated by measured use, or unknown. What changed around a spike is evidence matched by rules, never a stated cause, and so is the commit the agent proposes. No skill presents an estimate as a figure CostReveal gave.

## Requirements

- A CostReveal account in an organization with connected spend.
- Claude Code with plugin support.

## Developing

`bin/verify` checks the manifests and skills: valid JSON, every skill named and described, the MCP server's address, Markdown formatted with the platform's Prettier, and no en or em dash. Run it before every commit. `claude plugin validate .` and `claude plugin validate plugins/costreveal` check them as Claude Code reads them.

Change a skill's tool names only together with the MCP server's tools in `costreveal-platform`, and raise `version` in `plugins/costreveal/.claude-plugin/plugin.json` with every release, as installed copies stay on the version they have until it changes.

## Security and contributing

See [SECURITY.md](SECURITY.md) for what the plugin can do and how to report a vulnerability, and [CONTRIBUTING.md](CONTRIBUTING.md) for changes.

## License

Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
