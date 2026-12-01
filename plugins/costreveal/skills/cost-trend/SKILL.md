---
name: cost-trend
description: Show how spend has moved over recent months and days in CostReveal, overall or for a team, service, model or customer, and what drove each move. Use when asked about spend over time, growth, whether costs are trending up, or month over month history.
---

# Cost over time

## Steps

1. Call `get_overview` for the project; `periods` lists the months with data, `daily` the month's days.
2. For each recent month, up to the last six, call `explore_costs` with that `period`, grouped by what the person asks about, or `service` by default, with any `filter` they name, such as `team:search`.
3. Where a month moved notably, call `explain_change` for it with `compare` set to `previous_month` to say what drove the move.
4. **Report.** The series month by month, each with its change from the month before, then the two or three moves that matter and what drove each. A month not yet over, or not yet invoiced, is partial: say so rather than comparing it as a whole month.

## Rules

- Amounts are exact decimal strings: compute changes from them exactly, never by floating point arithmetic.
- Read only.
