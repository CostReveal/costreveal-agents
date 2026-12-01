---
name: forecast-and-budgets
description: Forecast this month's and next month's spend with CostReveal's range and confidence, and say which budgets are within their limits, warning or critical. Use when asked where spend will land, whether a budget will be exceeded, or what next month will cost.
---

# Forecast and budgets

## Steps

1. Call `get_insights` for the project. `month` and `nextMonth` are forecasts, each with an `amount`, a range from `low` to `high`, its `model` and its `confidence`. Either is absent when too little history supports one: say so, never estimate one yourself.
2. Call `list_budgets` for the project. Each budget has its scope and `amount`, its limit, and a `status`: spend so far, its percent of the limit, its `state`, `within`, `warning` or `critical` against the budget's thresholds, and the month's `forecast` with its method, absent where too little of the month supports one.
3. **Report.** The month's forecast with its range and confidence, against last month's total; next month's likewise; then each budget, `critical` first, then `warning`, with spend so far, its forecast against its limit, and what it covers.

## Rules

- A forecast is a range with a stated confidence, not a figure to quote alone.
- Amounts are exact decimal strings: quote them as given.
- Read only: budgets are changed in CostReveal itself.
