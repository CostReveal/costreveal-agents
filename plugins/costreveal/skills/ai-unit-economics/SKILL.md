---
name: ai-unit-economics
description: State what AI and cloud spend costs per customer, feature and user, cost per business unit such as per order or per seat, and margin by customer from Stripe revenue, in CostReveal. Use when asked what serving a customer costs, which customers are profitable, cost per unit, or AI cost by model.
---

# Unit economics and margin

## Steps

1. Call `get_business_costs` for the month: cost by feature, customer and user, beside the calls usage data counted for each.
2. Call `get_unit_costs` for each unit cost the project defines, such as cost per order: its month, the month before, its trend and each owner's figure. Call `list_metrics` to see which business metrics exist and the days they hold.
3. Where Stripe is connected, call `get_margin`: each customer's revenue beside what serving them cost.
4. For AI spend by model, call `explore_costs` grouped by `model`, then by `customer` or `feature`.
5. **Report.** The customers or features that cost most, each unit cost and its trend, and margin by customer, lowest first, with how much of the cost is measured from usage data and how much is not yet explained.

## Rules

- Cost by customer is as good as the usage data the application sends: say how much is unknown.
- Amounts are exact decimal strings: quote them as given.
- Read only.
