# Experiments

No experiments have been run yet. Each experiment gets its own file, `IL-NNNN-short-name.md`, plus a machine-readable manifest that follows [EXPERIMENTAL_PROTOCOL.md](../EXPERIMENTAL_PROTOCOL.md). Failed and inconclusive experiments are kept.

## Index

| ID | Title | Hypothesis | Outcome | Date |
|---|---|---|---|---|
| None yet | | | | |

## Template

```markdown
# IL-NNNN Title

| Field | Value |
|---|---|
| Status | Planned, Running, Completed, Failed or Inconclusive |
| Date | 20 December 2026 |
| Manifest | experiments/IL-NNNN/manifest.yaml |
| Git commit | |

## Research Question
## Hypothesis
Which of H1 to H5, and the specific prediction.

## Baseline
What the result is compared against (static default, heuristic, analytical estimate).

## Independent Variables
## Controlled Variables
## Dataset or Workload
Workload ID, version and hash.

## Hardware
CPU, cores, memory, GPU and driver if any.

## Configuration
Model and revision, runtime and version, quantisation, threads.

## Metrics
Each with its provenance label: measured or estimated.

## Success Criteria
Fixed before running.

## Failure Criteria
Fixed before running.

## Execution Instructions
Exact commands.

## Raw Results
Path to JSON Lines observations.

## Statistical Analysis
Repetitions, medians, percentiles, intervals, effect size.

## Conclusion
## Limitations
## Follow-Up Experiments
```
