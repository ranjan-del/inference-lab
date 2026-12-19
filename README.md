# Inference Lab

An experimental framework for model-level LLM inference profiling, memory and KV-cache estimation, performance prediction and configuration recommendation, built to run on a CPU first and to compare every prediction with a measurement.

## Current Status

| Item | State |
|---|---|
| Phase | Phase 0: research, runtime audit and metric definitions |
| Milestone | Milestone 0: research and repository audit |
| Code | None. The repository holds documentation only. |
| Highest capability status | `Designed` (see [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md)) |
| Experiments run | None |
| Results published | None |

Nothing in this repository is implemented, tested or experimentally validated yet. Every capability described below is a design or a research question.

## Problem Statement

LLM inference performance depends on many interacting variables: model architecture, parameter count, quantisation, prompt length, generated length, batch size, concurrency, KV-cache capacity, CPU and GPU memory, memory bandwidth and runtime configuration. Engineers usually find a workable configuration by trial and error, which is slow and expensive, and the reasons a configuration performs poorly are often not visible. See [docs/PROBLEM_STATEMENT.md](docs/PROBLEM_STATEMENT.md).

## Project Vision

A small, reproducible decision-support and experimentation layer that sits beside existing inference runtimes. Given a model, a hardware description and a workload, it should estimate memory, forecast memory pressure, predict latency and throughput with stated uncertainty, recommend a configuration within a defined search space, then run the configuration and report the prediction error. See [docs/VISION.md](docs/VISION.md).

## Intended Users

| User | Need |
|---|---|
| ML engineers choosing a model and runtime for limited hardware | Know whether a model fits and how fast it will be before running it |
| Researchers comparing quantisation or runtime choices | A controlled, repeatable measurement protocol |
| Engineers running local or CPU inference | Estimates that cover CPU-only and memory-constrained execution |
| Projects producing checkpoints, such as Model Forge | A way to profile their checkpoints at inference time |

## Research Questions

| ID | Hypothesis (unverified) |
|---|---|
| H1 | Workload characteristics can explain a substantial portion of inference performance variation. |
| H2 | KV-cache and memory-pressure forecasting can identify some out-of-memory risks before execution. |
| H3 | Workload-aware configuration selection can outperform static default configurations for specific workload classes. |
| H4 | The best configuration varies with hardware, model architecture and request distribution. |
| H5 | A calibrated prediction model can reduce the number of expensive profiling runs needed to find a suitable configuration. |

These are hypotheses, not findings. See [docs/RESEARCH.md](docs/RESEARCH.md).

## Technical Differentiator

Inference Lab is not another inference engine and does not reimplement vLLM, llama.cpp or TensorRT-LLM. The intended contribution is a closed loop: **analytical estimate, then measured profile, then prediction with uncertainty, then recommendation, then execution and prediction error analysis**, starting on commodity CPUs. Close prior work exists (for example the Vidur simulator and roofline-based analysis tools), so novelty is not assumed; [docs/COMPETITIVE_ANALYSIS.md](docs/COMPETITIVE_ANALYSIS.md) records the overlap and what still has to be shown.

## Capabilities

| Capability | Status |
|---|---|
| Metric definitions and measurement boundaries | `Designed` |
| Experiment manifest | `Designed` |
| Model architecture inspector | `Designed` |
| Analytical weight and KV-cache memory estimator | `Designed` |
| CPU-compatible benchmark harness | `Designed` |
| Workload generator (model-level) | `Designed` |
| Runtime adapters (Transformers on CPU, then llama.cpp) | `Designed` |
| Telemetry collector | `Designed` |
| Performance prediction engine | `Designed` |
| Memory-pressure forecaster | `Designed` |
| Configuration recommendation engine | `Designed` |
| Bottleneck analyser | `Designed` |
| Serving-level workload replay | `Rejected` for this repository; belongs to Loomrun (see [decision 0001](docs/decisions/0001-model-level-scope.md)) |

## Architecture

```mermaid
flowchart LR
    M[Model config] --> I[Architecture inspector]
    H[Hardware description] --> HP[Hardware profiler]
    W[Workload spec] --> WG[Workload generator]
    I --> E[Analytical estimator: weights, KV-cache, overhead]
    HP --> E
    WG --> E
    E --> P[Prediction engine with uncertainty]
    P --> R[Configuration recommender]
    R --> X[Benchmark executor via runtime adapter]
    X --> T[Telemetry collector]
    T --> REG[(Experiment registry)]
    REG --> A[Prediction error and bottleneck analysis]
    A --> P
    A --> REP[Comparative report]
```

Full design: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Installation

**There is no installable code yet.** No package, command-line tool or script exists in this repository, so there are no installation commands. The planned stack (Python, PyTorch CPU build, Hugging Face Transformers, then llama.cpp) is listed in [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md).

## Usage

No working usage examples exist yet. Examples will be added only when the code they call exists and has been run.

## Benchmark Methodology

Every measurement will follow [docs/EXPERIMENTAL_PROTOCOL.md](docs/EXPERIMENTAL_PROTOCOL.md): a versioned experiment manifest, pinned model revision and runtime version, recorded hardware and software, warm-up excluded from measurement, separate cold-start, warm-start, prefill and decode figures, repeated runs, raw observations kept, and uncertainty reported. Estimates and measurements are always labelled separately. Metric definitions are in [docs/METRICS.md](docs/METRICS.md).

## Verified Results

None. No experiment has been run.

## Roadmap

| Milestone | Project phase | Status |
|---|---|---|
| 0: Research and repository audit | Phase 0 | `In progress` |
| 1: Correct minimal baseline | Phase 1 | `Not started` |
| 2: Reproducible benchmark | Phases 1 and 2 | `Not started` |
| 3: Diagnostic capability | Phases 3 and 4 | `Not started` |
| 4: Differentiated feature | Phase 5 | `Not started` |
| 5: Controlled validation against baselines | Phase 6 | `Not started` |
| 6: Documentation, reliability and release | Phase 7 | `Not started` |

Acceptance criteria: [docs/ROADMAP.md](docs/ROADMAP.md).

## Known Limitations

No code exists; all hypotheses are untested; the analytical KV-cache formula is a theoretical estimate, not a measurement; early work targets CPUs and small models only; findings will not generalise beyond the measured hardware, model and runtime envelope. See [docs/LIMITATIONS.md](docs/LIMITATIONS.md).

## Project Boundaries

| Project | Relationship |
|---|---|
| Loomrun | Separate project for serving-level workload replay, routing and orchestration. |
| VISION | Separate project for adaptive and on-device model execution. |
| Model Forge | Separate project that produces checkpoints Inference Lab may profile. |

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md), then [AGENTS.md](AGENTS.md) and [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) before starting work.

## Research References

Verified references, with access dates, are listed in [docs/RELATED_WORK.md](docs/RELATED_WORK.md). Key starting points: PagedAttention and vLLM (Kwon et al., 2023), Vidur (Agrawal et al., 2024), LLM Inference Unveiled: Survey and Roofline Model Insights (Yuan et al., 2024), FlexGen (Sheng et al., 2023) and the Roofline model (Williams, Waterman and Patterson, 2009).

## Licence

**No licence has been chosen yet.** Until one is added, default copyright applies and the repository is not open-source licensed. Apache 2.0 is recommended and awaits an owner decision: see [decision 0002](docs/decisions/0002-licence.md). To cite the project, use [CITATION.cff](CITATION.cff).
