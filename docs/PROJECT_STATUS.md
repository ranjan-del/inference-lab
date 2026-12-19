# Project Status

Last updated: 20 December 2026.

## Summary

The repository holds documentation only. No code, tests, experiments or results exist. The project scope was set on 20 December 2026 to model-level profiling, estimation, prediction and configuration recommendation, CPU-compatible first ([decision 0001](decisions/0001-model-level-scope.md)).

## Current Phase

| Item | Value |
|---|---|
| Phase | Phase 0: research, runtime audit and metric definitions |
| Milestone | Milestone 0: research and repository audit (`In progress`) |
| Repository created | 6 November 2026 |
| Branches and tags | `main` only; no tags |
| Licence | None chosen ([decision 0002](decisions/0002-licence.md)) |

## Capability Status

Status words: `Proposed`, `Researched`, `Designed`, `Implemented`, `Tested`, `Experimentally validated`, `Rejected`, `Deferred`.

| Capability | Status | Notes |
|---|---|---|
| Metric definitions and boundaries | `Designed` | [METRICS.md](METRICS.md); not yet frozen |
| Experiment manifest | `Designed` | Fields listed; JSON Schema not written |
| Model architecture inspector | `Designed` | |
| Hardware profiler | `Designed` | |
| Workload generator (model-level) | `Designed` | |
| Runtime adapter: Transformers on CPU | `Designed` | [decision 0003](decisions/0003-cpu-first-baseline-runtimes.md) |
| Runtime adapter: llama.cpp | `Designed` | Second runtime |
| Runtime adapters: vLLM, SGLang, ONNX Runtime, ExecuTorch | `Deferred` | After the CPU benchmark is reliable |
| Weight memory estimator | `Designed` | |
| KV-cache estimator | `Designed` | Theoretical formula in [METRICS.md](METRICS.md) |
| Telemetry collector | `Designed` | |
| Benchmark executor | `Designed` | |
| Performance prediction engine | `Designed` | Analytical first ([decision 0004](decisions/0004-analytical-baselines-first.md)) |
| Memory-pressure forecaster | `Designed` | |
| Configuration recommendation engine | `Designed` | |
| Bottleneck analyser | `Designed` | Initial signatures in [ARCHITECTURE.md](ARCHITECTURE.md) |
| Experiment registry and reporting | `Designed` | |
| Energy measurement | `Deferred` | Only where reliable instrumentation exists |
| Serving-level workload replay (open-loop, closed-loop, goodput) | `Rejected` | Moved to Loomrun ([decision 0001](decisions/0001-model-level-scope.md)) |

## Minimum Viable Research Implementation

The smallest implementation that can test H2 and start on H1:

1. Architecture inspector that reads a `config.json` safely.
2. Analytical weight and KV-cache estimator with unit tests.
3. CPU benchmark harness for one small model under Transformers: warm-up, repetitions, TTFT, TPOT, inter-token latency, peak resident memory.
4. Versioned experiment manifest and JSON Lines raw output.
5. A report comparing estimated and measured memory across a sequence-length sweep.

## Next Engineering Task

Write manifest schema v0 and scaffold `src/inference_lab/` with the architecture inspector and the analytical weight and KV-cache estimator, with unit tests against hand-calculated values for MHA, GQA and MQA configurations.

## Blockers

| Blocker | Effect | Owner action |
|---|---|---|
| No licence chosen | Outside contributions cannot be accepted | Decide on [decision 0002](decisions/0002-licence.md) |
| Baseline model not chosen | Milestone 1 cannot start | Pick a small open-weight model with a compatible licence |

## Dependencies (Planned, Not Installed)

| Dependency | Purpose | Phase |
|---|---|---|
| Python 3.11 or later | Language | 1 |
| PyTorch (CPU build) | Model execution under Transformers | 1 |
| Hugging Face Transformers | First runtime adapter and config parsing | 1 |
| psutil | Resident memory and CPU utilisation | 1 |
| jsonschema | Manifest validation | 0 to 1 |
| pytest | Tests | 1 |
| llama.cpp | Second runtime, quantised CPU inference | 3 |
| GPU tooling (for example NVIDIA management library bindings) | GPU telemetry | 3 or later, optional |

Versions will be pinned in a lock file when code is added.

## Hardware Requirements

| Phase | Hardware | Notes |
|---|---|---|
| 0 to 2 | Commodity x86-64 or ARM64 CPU, 16 GB RAM suggested | By arithmetic, a 1 billion parameter model in FP32 needs about 4 GB for weights alone; the real figure is to be measured in Milestone 2 |
| 3 to 4 | Same, plus optional single GPU | GPU runs are optional and must be justified |
| 5 to 7 | At least one additional hardware type | Paid cloud only with explicit approval and a cost estimate |

## Validation Performed

Documentation review only. No code to test.
