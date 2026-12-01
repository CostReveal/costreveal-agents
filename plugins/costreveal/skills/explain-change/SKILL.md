---
name: explain-change
description: Explain why a month's spend in CostReveal differs from the month before or the same month last year, exactly, by every dimension. Use when asked why the bill went up or down, what changed this month, or to compare two months.
---

# Explain a change in spend

## Steps

1. **The month.** Call `get_overview` for the project and month, from `list_projects` when the person names none, to state the month's spend, how much an owner explains and how much is unknown or not yet invoiced. A month not yet invoiced may still change: say so.
2. **What drove it.** Call `explain_change` with `compare` set to `previous_month`, `previous_year` or the month the person names. It divides the change exactly by every dimension; take the few values that moved most.
3. **Where.** Call `explore_costs` grouped by the dimension that moved most, then by `service`, with the same comparison, to show the change line by line.
4. **Below a spike.** Where a day inside the month was an anomaly, call `get_insights` and hand over to the investigate-spike skill for it.
5. **Report.** The total change first, then each driver with its amount and share of the change, then anything unknown or not yet invoiced that could still move the figure.

## Rules

- Amounts are exact decimal strings: quote them as given, never as floating point sums.
- Each figure has a basis: direct from the bill, inferred from a tag or rule, allocated by measured use, or unknown. Keep the unknown visible rather than spreading it.
- Read only.
