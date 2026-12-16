---
name: investigate-spike
description: Trace a cost spike from CostReveal's evidence to the change and the commit that explain it. Use when asked why spend rose or fell, what caused an anomaly or a cost alert, or which deploy, pull request or commit made something cost more.
---

# Investigate a cost spike

CostReveal finds each anomaly, and states what drove it, what moved below the service and what changed around it, from the bill and each cloud's own records. You take that evidence to the repository you have open and look for the commit. CostReveal never reads code; you do, with the person's own access.

## Steps

1. **Find the anomaly.** Call `get_insights` for the project, from `list_projects` when the person names none. Take the anomaly the person means, or the largest recent rise, and keep its `provider`, `day` and `subject` exactly as listed.
2. **What drove it.** Call `get_anomaly_drivers` with that provider, day and subject. Note the team, account, region, model or customer whose spend moved most.
3. **What moved.** Call `get_anomaly_movements`. Note the usage types and resources that moved most, how much was more use and how much a higher price, and any resource new on the day or gone from it. A move explained by a business metric is growth, not waste: say so and stop there unless asked to go on.
4. **What changed.** Call `get_anomaly_changes`. Changes to a resource that moved come first, each with what was done, by whom and when; the one marked as a change to what moved most is the strongest lead. Read its `coverage`: where an account's changes could not be read, say which and what access it names, rather than concluding nothing changed there.
5. **Find the commit.** In the repository, read the history around the changes' times and the day before the anomaly: `git log --since` and `--until` around them, merged pull requests, and changes to the infrastructure, deployment and scaling configuration of the resource, workload or service that moved, such as instance types, replica counts, autoscaler bounds, schedules, batch sizes, model names and retry loops. Prefer a commit whose change matches what moved: an instance type to one usage type, a replica count to more hours, a model name to a higher price per token.
6. **Report.** Lead with the anomaly in one line: what, where, when, by how much. Then the evidence chain, each step citing the figure it rests on: what drove it, what moved, what changed, and the commit you propose, with its hash, author, time and the lines that matter. Say how strong the link is, and what would confirm it.

## Rules

- Amounts are exact decimal strings. Quote them as given, and never add or round them as floating point numbers.
- What changed is evidence matched by rules, never a cause CostReveal states, and the commit you propose is a lead for the person to confirm. Say so plainly, and never call a change or a commit the cause, likely or otherwise: name it a lead, with what would confirm it.
- Read only. Change nothing in the repository or in any cloud while investigating.
- When a tool answers with an error, read what it says to correct and call again; do not guess figures.
