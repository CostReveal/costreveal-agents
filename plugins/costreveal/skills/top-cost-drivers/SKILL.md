---
name: top-cost-drivers
description: Rank what spend goes to in CostReveal by any dimension - service, team, feature, customer, user, account, region, model, Kubernetes workload or a custom tag - and then by a second, with how sure each figure is. Use when asked where the money goes, what the biggest costs are, or to break spend down.
---

# What spend goes to

## Steps

1. Call `explore_costs` for the month, grouped by the dimension the person asks about, `service` by default, and then by a second where it helps, such as `team` then `service`. A custom dimension is named `tag:<key>`. Add any `filter` they name, each a dimension, a colon and one value.
2. Take the largest rows until they cover most of the spend; sum the rest as Other.
3. Where the person asks why a figure is high, call `explain_change` with `compare` set to `previous_month` for the same view.
4. **Report.** A ranked list, each row with its amount, its share and its basis, the rest as Other, and spend not yet explained on that dimension as its own row, never dropped.

## Rules

- Groups by team, feature, customer, user, cluster, namespace, workload or a custom dimension are each explained on their own: a view names only one of them, grouped by or filtered.
- Amounts are exact decimal strings: quote them as given.
- Read only.
