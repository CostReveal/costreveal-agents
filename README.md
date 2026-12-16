# CostReveal for AI agents

**Ask CostReveal what your AI, cloud and API spend is for, and trace a cost spike to the commit, from the coding agent you already use.**

This repository is a plugin marketplace with one plugin, `costreveal`, for Claude Code and for OpenAI's Codex. It connects the agent to CostReveal's MCP server and adds skills that walk it through CostReveal's evidence. CostReveal answers only about figures and changes, and never reads your code: the agent reads your repository, with your own access.

| AI tool                                                                            | Connects through                          | Skills |
| :--------------------------------------------------------------------------------- | :---------------------------------------- | :----- |
| Claude Code                                                                        | This plugin                               | Yes    |
| Codex                                                                              | This plugin                               | Yes    |
| Grok Build (formerly Cursor), Visual Studio Code, ChatGPT and any other MCP client | CostReveal's MCP server, signed in as you | No     |

The MCP server carries everything that matters: signing in as you, your role and your part of each project, and every tool, so every AI tool gets the same figures. This plugin adds skills, which take a question through those tools in the same order every time, ending at the commit; [the MCP server docs](https://docs.costreveal.com/mcp-server) set up every other tool.

## Install

### Claude Code

```
/plugin marketplace add CostReveal/costreveal-agents
/plugin install costreveal@costreveal
```

Then run `/mcp`, choose **plugin:costreveal:costreveal**, as Claude Code names a plugin's server, and sign in. From a shell:

```sh
claude plugin marketplace add CostReveal/costreveal-agents
claude plugin install costreveal@costreveal
claude mcp login plugin:costreveal:costreveal
```

### Codex

```sh
codex plugin marketplace add CostReveal/costreveal-agents
```

Then run `codex`, open `/plugins`, and install **costreveal** from the marketplace, and sign in with `codex mcp login costreveal`. Codex's extension for Visual Studio Code reads the same settings and the same sign in. Where its **MCP servers** settings offer no **Authenticate** for costreveal, sign in with that command in a terminal, then start a new conversation for the tools to load.

### Signing in

Signing in opens CostReveal in your browser and asks you to approve the agent; it then reads as you, with your role and only the projects, or the part of a project, you may see, and changes nothing. Disconnect it at any time under **Account, Security, Connected apps** in CostReveal.

## Skills

| Skill                              | What it answers                                                                                                                                     |
| :--------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
| `costreveal:understand-spend`      | The organization's projects, the month's total, how much is explained, unknown or not yet invoiced, whether it reconciles, and the next best action |
| `costreveal:find-anomalies`        | Each anomaly by service, usage type, owner or saved view, largest first, with its owner and status                                                  |
| `costreveal:investigate-spike`     | An anomaly from what drove it, what moved and what changed to the commit in your repository that explains it, with how strong the link is           |
| `costreveal:explain-change`        | Why a month differs from the month before or a year before, divided exactly by every dimension                                                      |
| `costreveal:cost-trend`            | Spend over recent months and days, and what drove each move                                                                                         |
| `costreveal:forecast-and-budgets`  | This month's and next month's forecasts with their range and confidence, and each budget's state                                                    |
| `costreveal:top-cost-drivers`      | What spend goes to by any dimension, then a second, each with its basis                                                                             |
| `costreveal:attribution-coverage`  | How much each dimension explains, where the unknown spend is, and what would explain the most                                                       |
| `costreveal:cost-of-a-service`     | What a team, feature, customer, service or workload costs, its trend, and its savings                                                               |
| `costreveal:savings-triage`        | Every cloud's recommendations, idle capacity and container rightsizing, largest first, with owners                                                  |
| `costreveal:ai-unit-economics`     | Cost per customer, feature and user, unit costs such as per order, and margin by customer                                                           |
| `costreveal:kubernetes-efficiency` | Each cluster's bill by namespace and workload, its idle capacity, and rightsizing                                                                   |
| `costreveal:change-cost-context`   | What a pull request's cost drivers cost today, their trend and recent anomalies, as measured context for its review                                 |

In Claude Code each also runs as `/costreveal:<skill>`. The agent also uses them on its own when you ask, for example, "why did EC2 spend jump on Tuesday, and which commit did it?"

Each skill uses only the MCP server's read only tools, listed in [the MCP server docs](https://docs.costreveal.com/mcp-server). Amounts are exact decimal strings and every figure carries its basis: direct from the bill, inferred from a tag or rule, allocated by measured use, or unknown. What changed around a spike is evidence matched by rules, never a stated cause, and so is the commit the agent proposes. No skill presents an estimate as a figure CostReveal gave.

## Requirements

- A CostReveal account in an organization with connected spend.
- Claude Code or Codex, each with plugin support.

## Developing

The plugin carries two manifests over one set of skills: `.claude-plugin/plugin.json` and `.mcp.json`, which Claude Code reads, and `plugin.json` and `mcp.json` in the Agent Plugins format, which Codex reads; Codex also reads the marketplace in `.claude-plugin/marketplace.json`. The Claude Code manifest alone carries the plugin's icon, `.claude-plugin/icon.png`, CostReveal's mark at 1024 pixels square on a transparent ground, and its privacy policy's address, as the Agent Plugins format has no field for either. `bin/verify` checks them: valid JSON, the two manifests naming the same plugin, version and license, both MCP files the same server, every skill named and described, every tool a skill names one the MCP server has, Markdown formatted with the platform's Prettier, and no en or em dash. Run it before every commit. `claude plugin validate .` and `claude plugin validate plugins/costreveal` check them as Claude Code reads them.

Change a skill's tool names only together with the MCP server's tools in `costreveal-platform`, and raise `version` in both of `plugins/costreveal`'s manifests with every release, as installed copies stay on the version they have until it changes.

## Security and contributing

See [SECURITY.md](SECURITY.md) for what the plugin can do and how to report a vulnerability, [CostReveal's privacy policy](https://costreveal.com/privacy/) for the data the MCP server handles, and [CONTRIBUTING.md](CONTRIBUTING.md) for changes.

## License

Apache License, Version 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
