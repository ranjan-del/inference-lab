# Roadmap

Each milestone must meet its acceptance criteria before the next starts. A small validated implementation is preferred to a large unvalidated one. Numeric targets that are marked "fixed in advance" are written into a decision record before the evaluation runs, so they cannot be tuned to the result.

## Milestone to Phase Mapping

| Milestone | Project phase | Status |
|---|---|---|
| 0: Research and repository audit | Phase 0: research, runtime audit, metric definitions | `In progress` |
| 1: Correct minimal baseline | Phase 1: CPU-compatible reproducible benchmark harness | `Not started` |
| 2: Reproducible benchmark | Phase 1 completion and Phase 2: memory and KV-cache analytical estimation | `Not started` |
| 3: Diagnostic capability | Phase 3: runtime and quantisation comparison; Phase 4: workload-aware profiling | `Not started` |
| 4: Differentiated feature | Phase 5: performance prediction and memory-pressure forecasting | `Not started` |
| 5: Controlled validation against baselines | Phase 6: configuration recommendation | `Not started` |
| 6: Documentation, reliability and release | Phase 7: validation across additional hardware and models | `Not started` |

## Milestone 0: Research and Repository Audit

- Repository audit and documentation baseline (done).
- Scope decision recorded (done, [0001](decisions/0001-model-level-scope.md)).
- Metric definitions and measurement boundaries frozen.
- Experiment manifest schema v0 written.
- Baseline model and first runtime chosen.

Acceptance criteria:

| # | Criterion | How it is checked |
|---|---|---|
| 1 | Every metric in [METRICS.md](METRICS.md) has a definition, unit and start and end boundary | Review checklist |
| 2 | Manifest schema v0 exists as a JSON Schema file with every field in [EXPERIMENTAL_PROTOCOL.md](EXPERIMENTAL_PROTOCOL.md) | Schema validates a sample manifest |
| 3 | Baseline model and runtime recorded in a decision record with licence checked | Decision record exists |
| 4 | Every reference in [RELATED_WORK.md](RELATED_WORK.md) is verified or listed as pending | Review |

## Milestone 1: Correct Minimal Baseline

Scope: one small open-weight decoder model, Hugging Face Transformers on CPU, synthetic prompts.

| # | Criterion | How it is checked |
|---|---|---|
| 1 | Harness reports TTFT, TPOT, inter-token latency, end-to-end latency, peak resident memory for one prompt | Integration test on a CPU |
| 2 | Metric boundary logic is unit-tested, including outputs of zero and one token | `pytest` passes |
| 3 | Warm-up runs are excluded from results and recorded as such | Test asserts warm-up flag |
| 4 | Every result file carries a complete manifest; a missing field fails the run | Test |
| 5 | Architecture inspector reads a `config.json` without loading weights or running remote code | Unit test with fixture configs |

## Milestone 2: Reproducible Benchmark

| # | Criterion | How it is checked |
|---|---|---|
| 1 | Each configuration is run at least five times; median, spread and raw observations are stored | Result files |
| 2 | Re-running a manifest on the same machine gives medians within the run-to-run spread recorded in the first run | Repeat run compared |
| 3 | Analytical weight and KV-cache estimator matches hand-calculated values exactly for at least three architectures (MHA, GQA, MQA) | Unit tests |
| 4 | Estimated memory is compared with measured peak resident memory across a sweep of sequence lengths, and the gap is reported, not hidden | Report |
| 5 | Cold-start, warm-start, prefill and decode figures are reported separately | Report |

## Milestone 3: Diagnostic Capability

| # | Criterion | How it is checked |
|---|---|---|
| 1 | Second runtime (llama.cpp) adapter passes the same adapter test suite | `pytest` |
| 2 | At least two quantisation formats compared on identical prompts, model family and hardware | Experiment record |
| 3 | Workload classes from [DATASETS.md](DATASETS.md) that are feasible on a CPU are profiled | Experiment records |
| 4 | Bottleneck analyser labels each run with a signature and the evidence used | Report |

## Milestone 4: Differentiated Feature

| # | Criterion | How it is checked |
|---|---|---|
| 1 | Analytical predictor evaluated first on held-out configurations; error reported per metric | Experiment record |
| 2 | Any regression or learned predictor is compared against the analytical baseline on the same held-out set | Experiment record |
| 3 | Every prediction carries an interval; interval coverage on held-out runs is reported | Report |
| 4 | Memory-pressure forecaster flags out-of-memory risk; false positives and false negatives are counted against real runs | Experiment record |
| 5 | Acceptable error band is fixed in advance in a decision record | Decision record |

## Milestone 5: Controlled Validation Against Baselines

| # | Criterion | How it is checked |
|---|---|---|
| 1 | Search space and objective are declared for every recommendation | Report |
| 2 | Recommendations are compared with static runtime defaults and a simple heuristic on the same workloads | Experiment record |
| 3 | Number of profiling runs needed to reach a suitable configuration is compared with exhaustive search (tests H5) | Experiment record |
| 4 | Cases where the recommendation is worse than the baseline are reported | Report |

## Milestone 6: Documentation, Reliability and Release

| # | Criterion | How it is checked |
|---|---|---|
| 1 | Predictions and recommendations re-validated on at least one additional hardware type and one additional model family | Experiment records |
| 2 | Continuous integration runs unit and CPU integration tests | Workflow passes |
| 3 | Installation and usage examples in the README run as written | Fresh environment check |
| 4 | Licence chosen and added | `LICENSE` file |
| 5 | Limitations and prediction error published alongside any results | Docs review |
