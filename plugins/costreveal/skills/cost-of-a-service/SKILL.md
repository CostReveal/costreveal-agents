---
name: cost-of-a-service
description: State what a team, feature, customer, service or Kubernetes workload costs in CostReveal, how sure each figure is, and where it could cost less. Use when asked what something costs, what serving a customer costs, or where to save.
---

# What something costs, and where to save

## Steps

1. **The cost.** Call `explore_costs` for the month, filtered to what the person names, such as `team:search`, `customer:acme` or `service:AmazonEC2`, and grouped by `service`, or by `workload` for Kubernetes. Call `get_kubernetes_costs` for a cluster's workloads, idle capacity and unmeasured days.
2. **Per unit.** Where the person asks per customer, feature or order, call `get_business_costs` or `get_unit_costs`; for a customer's margin, `get_margin`, once Stripe is connected.
3. **The trend.** Call `explore_costs` again with `compare` set to `previous_month`.
4. **Where to save.** Call `get_savings` and keep the recommendations for what the person named, each with what it would save a month as its source estimates. Call `list_budgets` for any budget it runs against.
5. **Report.** The cost and its trend, each figure with its basis, then the savings largest first, each attributed to the source that recommends it.

## Rules

- Amounts are exact decimal strings: quote them as given.
- Savings are the clouds' own estimates; say whose estimate each is.
- Read only.
