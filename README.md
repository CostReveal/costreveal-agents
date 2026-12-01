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

| Skill                           | What it does                                                                                                                                                                                                 |
| :------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/costreveal:investigate-spike` | Takes an anomaly from what drove it, what moved below the service and what changed around it, to the commit in your repository that explains it, with the evidence for each step and how strong the link is. |
| `/costreveal:explain-change`    | Explains why a month's spend differs from the month before or a year before, divided exactly by every dimension, with what is unknown or not yet invoiced kept visible.                                      |
| `/costreveal:cost-of-a-service` | States what a team, feature, customer, service or Kubernetes workload costs, its trend, and the savings each cloud recommends for it.                                                                        |

Claude also uses them on its own when you ask, for example, "why did EC2 spend jump on Tuesday, and which commit did it?"

Each skill uses only the MCP server's read only tools, listed in [the MCP server docs](https://docs.costreveal.com/mcp-server). Amounts are exact decimal strings and every figure carries its basis: direct from the bill, inferred from a tag or rule, allocated by measured use, or unknown. What changed around a spike is evidence matched by rules, never a stated cause, and so is the commit the agent proposes.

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
