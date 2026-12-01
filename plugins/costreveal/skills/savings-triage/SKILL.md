---
name: savings-triage
description: Triage the savings CostReveal lists - each cloud's own recommendations, Savings Plans and reservations, rightsizing, Azure Advisor and Google Recommender, idle Kubernetes capacity and containers requesting more than they use - largest first, with who owns each. Use when asked how to cut costs, what to optimize, or which savings to act on.
---

# Savings triage

## Steps

1. Call `get_savings` for the project. Each recommendation has its `kind`, what it would save a month as its source estimates, and its `triage`: status and who it is given to. `sources` says when each source was last read, or why it was not.
2. Order by monthly savings. Group by kind, as each asks different work: commitments to buy, resources to resize or stop, capacity a cluster does not use, containers to request less.
3. For the largest, call `explore_costs` filtered to its service or workload for the month, to set the saving against what it costs today.
4. **Report.** The total on offer, then each recommendation worth acting on: what to do, what it saves a month, whose estimate that is, what the resource costs now, and its owner and status. Say which sources could not be read, as their savings are missing.

## Rules

- Savings are their sources' estimates, never CostReveal's own measurements: say whose each is.
- Amounts are exact decimal strings: quote them as given.
- Read only: acting on a recommendation is done in the cloud, and its status in CostReveal.
