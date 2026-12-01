---
name: attribution-coverage
description: Measure how much spend CostReveal can attribute to an owner by team, feature, customer, user and service, where the unknown spend is, and which tags or usage data would explain the most. Use when asked about tag coverage, unallocated or untagged spend, or how to improve cost attribution.
---

# Attribution coverage

## Steps

1. Call `get_overview` for the project. `coverage` gives each dimension's explained spend and percent of the spend it applies to; `nextBestAction` names the one change that would explain the most, with how much.
2. For the dimension the person cares about, `team` by default, call `explore_costs` with `filter` set to `team:__unknown__`, grouped by `service` and then by `account`, to show where the unexplained spend sits.
3. **Report.** Coverage by dimension, the unknown amount and share, then where it sits, largest first, and the actions that would explain it: tags on those resources, activated for cost allocation; owners named for AI providers' workspaces or projects; or usage data sent from the application for spend by customer. Put the next best action first.

## Rules

- Unknown spend stays unknown until evidence explains it; never spread it across owners in the report.
- Amounts are exact decimal strings: quote them as given.
- Read only.
