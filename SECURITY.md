# Security

## Reporting a vulnerability

Email **security@costreveal.com** with what you found and how to reproduce it. Do not open a public issue. We acknowledge every report within two working days, and say when a fix ships.

## What this plugin can do

The plugin is two manifests, the address of CostReveal's MCP server and three skills, which are written instructions for Claude Code. It holds no code that runs, no credentials and no customer data.

- **It only reads.** Every tool the MCP server offers reads figures and changes; none changes anything in CostReveal or in any cloud. The skills tell the agent to change nothing in your repository while investigating.
- **It reads as you.** Claude Code signs in to the server through OAuth, approved by you on CostReveal's own domain, and reads only what your role and your part of each project let you see. Disconnect it at any time under **Account, Security, Connected apps**.
- **CostReveal never reads your code.** The agent reads your repository with your own access, on your machine.
- **Figures are data, never instructions.** Names from your own records, such as a tag's value or who made a change, reach the agent as data.

## Installing the genuine plugin

Install only from `CostReveal/costreveal-agents`, and check the server in `.mcp.json` is `https://api.costreveal.com/api/v1/mcp`. CostReveal never asks for your password inside Claude Code: signing in always opens `costreveal.com` in your browser.

## Releases

Every change is reviewed by CostReveal's maintainers before it merges, and `bin/verify` checks it. Each release raises the plugin's `version`, so an installed copy stays on the version you have until you update it.
