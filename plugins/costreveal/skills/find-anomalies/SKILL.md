---
name: find-anomalies
description: List the cost anomalies CostReveal found - days a service, usage type, team, feature, customer or saved view spent outside its normal range - with where each stands with its owner, largest first. Use when asked what is unusual in spend, whether anything spiked, or what needs attention.
---

# Find anomalies

## Steps

1. Call `get_insights` for the project. Each anomaly has its `lens` (service, usage type, owner or saved view), `label`, `day`, `amount` against `expected`, its `direction`, and its `triage`: status, who it is given to.
2. Order by how far each is from what was expected, rises before drops unless the person asks about drops. A usage type marked `hidden` spiked while its service stayed within range: call these out, as a service view would miss them.
3. Group by status: new ones first, then those in progress or on hold with who has them. Leave dismissed and done ones out unless asked.
4. **Report.** Each anomaly in one line: what, when, the amount against expected, and its owner and status. Offer to investigate the largest with the investigate-spike skill, which needs its `provider`, `day` and `subject` exactly as listed.

## Rules

- Detection runs on billed spend through each provider's last complete day; today's spend is not in it yet.
- Amounts are exact decimal strings: quote them as given.
- Read only: changing an anomaly's status or owner is done in CostReveal itself.
