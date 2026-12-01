---
name: understand-spend
description: Orient in a CostReveal organization before any cost question - its projects, which providers are connected and how fresh their data is, the month's total, how much is explained, unknown or not yet invoiced, and whether it reconciles with each provider's bill. Use first in a session, or when asked what CostReveal shows or how trustworthy a figure is.
---

# Understand the spend first

## Steps

1. **Projects.** Call `list_projects`. When there is more than one and the person names none, say which you read and ask only if the choice changes the answer.
2. **The month.** Call `get_overview` for the project. Note:
   - `state`: anything but `ready` means figures are incomplete; say why, such as data still arriving.
   - `total`, and `summary`: how much is explained by an owner, how much is unknown, how much is not yet invoiced, each with its percent.
   - `byProvider` and `freshness`: what each provider billed and how recent its data is.
   - `reconciliation`: whether the month ties out to each provider's own total, differs, or waits on it.
   - `coverage`: how much each dimension, team, feature, customer, user, service or model, explains.
   - `nextBestAction`: the one change that would explain the most unknown spend.
3. **Report.** A short orientation: the month's total and trend against `previousTotal`, the explained and unknown shares, what is not yet invoiced, whether it reconciles, and the next best action. Keep it to what the person needs for their question.

## Rules

- Amounts are exact decimal strings: quote them as given, never as floating point sums.
- Every figure has a basis: direct from the bill, inferred from a tag or rule, allocated by measured use, or unknown. Keep unknown spend visible rather than spreading it.
- Read only.
