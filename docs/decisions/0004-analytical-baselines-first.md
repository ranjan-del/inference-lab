# 0004 Analytical Baselines Before Learned Predictors

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 20 December 2026 |

## Context

Performance prediction could be attempted with regression or other machine-learning models. Without a simple baseline, there is no way to know whether a learned model adds value or merely fits noise.

## Decision

The prediction engine is built in this order, and each step must be evaluated before the next starts:

1. Analytical estimates: weight memory, KV-cache memory, overhead term, sequence-length and batch effects, compute and bandwidth bounds (roofline).
2. Empirical cost tables from calibration runs.
3. Regression-based prediction.
4. Workload classification, online calibration and configuration search.

Every predictor reports an interval, and every evaluation compares against step 1 on the same held-out configurations.

## Consequences

- No machine-learning dependency is added before Milestone 4.
- If the analytical baseline is good enough for a use case, the project reports that rather than adding complexity.
