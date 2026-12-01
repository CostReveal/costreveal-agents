---
name: kubernetes-efficiency
description: Show what each Kubernetes cluster costs, how its bill divides among namespaces and workloads by what they requested and used, how much is idle, and which containers request more than they use. Use when asked about Kubernetes costs, cluster efficiency, idle capacity or rightsizing pods.
---

# Kubernetes efficiency

## Steps

1. Call `get_kubernetes_costs` for the project and month. Each cluster has its bill, what its nodes cost, shared cost, `idle` capacity no workload used, and `unmeasured` days without metrics, then its namespaces and workloads.
2. Call `get_savings` and keep the `idle_capacity` and `container_rightsizing` recommendations: containers requesting well beyond what they use, each with what it would save a month.
3. **Report.** Each cluster's bill and idle share, its costliest namespaces and workloads, then the rightsizing to do, largest saving first. Say where days were unmeasured, as those figures rest on the bill alone.

## Rules

- Idle is its own figure, never divided among workloads.
- Amounts are exact decimal strings: quote them as given.
- Read only.
