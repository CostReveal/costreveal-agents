---
name: change-cost-context
description: Before a pull request or infrastructure change merges, set beside it what the services, resources and workloads it touches cost today in CostReveal, their trend, and any recent anomalies, so the reviewer sees what is at stake. Use when reviewing a diff, a pull request or a deploy plan that changes instance types, replica counts, autoscaling, schedules, models or other things that drive cost.
---

# Cost context for a change

## Steps

1. Read the diff, and list what in it drives cost: instance or node types, replica counts and autoscaler bounds, schedules and batch sizes, storage classes and retention, regions, and AI models or token limits. Map each to the service, resource, workload or model CostReveal names it by.
2. For each, call `explore_costs` for the current month filtered to it, such as `service:AmazonEC2`, `workload:<name>` or `model:<name>`, with `compare` set to `previous_month`.
3. Call `get_insights` and keep any recent anomaly on the same service, usage type or owner.
4. **Report.** For each cost driver the change touches: what it costs this month and last, its trend, any recent anomaly, and which way the change pushes it and why. State plainly that this is today's measured cost, not a projection of the change's cost: CostReveal holds no price list to project from, so say what to watch after the change ships instead.

## Rules

- Never present an estimate as a figure CostReveal gave. Quote measured amounts exactly as given.
- Read only.
