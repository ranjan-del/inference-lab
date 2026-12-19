# Agent Instructions for Inference Lab

Read this file and [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) before starting any task. Do not redesign the project from scratch; build on the recorded decisions in [docs/decisions/](docs/decisions/).

## Project Identity

Inference Lab is an experimental framework for model-level LLM inference profiling, memory and KV-cache estimation, performance prediction and configuration recommendation. It runs on a CPU first and compares every prediction with a measurement.

## Core Technical Problem

Inference performance depends on interacting variables (architecture, parameter count, quantisation, prompt and output length, batch size, concurrency, KV-cache capacity, memory, bandwidth, runtime settings). Finding a suitable configuration usually needs expensive trial and error, and the cause of poor performance is often unclear.

## Research Objectives

| ID | Hypothesis |
|---|---|
| H1 | Workload characteristics explain a substantial portion of performance variation. |
| H2 | KV-cache and memory-pressure forecasting can flag some out-of-memory risks before execution. |
| H3 | Workload-aware configuration selection can beat static defaults for specific workload classes. |
| H4 | The best configuration varies with hardware, architecture and request distribution. |
| H5 | A calibrated predictor can reduce the number of profiling runs needed. |

All five are unverified.

## Architecture

Pipeline: Model + Hardware + Workload, then Analytical Estimation, Runtime Profiling, Performance Prediction, Configuration Recommendation, Execution, Prediction Error Analysis. Modules and interfaces are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Non-Goals

- Building an inference engine, kernels or a scheduler (do not clone vLLM, llama.cpp or TensorRT-LLM).
- Serving-level workload replay, open-loop arrival testing, routing or orchestration: these belong to Loomrun ([decision 0001](docs/decisions/0001-model-level-scope.md)).
- On-device adaptive execution: this belongs to VISION.
- Training models: Model Forge produces checkpoints; Inference Lab only profiles them.
- Changing production systems automatically.

## Implementation Status

No code exists. Every capability is at most `Designed`. Status words, used exactly: `Proposed`, `Researched`, `Designed`, `Implemented`, `Tested`, `Experimentally validated`, `Rejected`, `Deferred`. Never describe a documented idea as implemented.

## Current Development Phase

Phase 0 (research, runtime audit, metric definitions), Milestone 0. The next engineering task is recorded in [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md).

## Coding Conventions

- Python first (3.11 or later). Other languages only when a measured requirement justifies them.
- Planned layout: `src/inference_lab/`, `tests/`, `benchmarks/`, `experiments/`, `configs/`, `scripts/`, `examples/`, `results/`.
- Typed interfaces, modular runtime adapters, configuration-driven experiments, structured logging, explicit errors, versioned schemas.
- Reproducible dependency management with a lock file.
- No microservices or distributed infrastructure during research phases.

## Testing Requirements

- Unit tests for every estimator formula against hand-calculated values.
- Unit tests for metric boundaries (TTFT, TPOT, inter-token latency, end-to-end latency).
- Integration tests that run a tiny model end to end on a CPU.
- Edge cases: zero or one output token, sequence length at the context limit, missing config fields.
- Input validation for every manifest and model config.

## Research Integrity

- Never invent citations, papers, benchmark numbers or results.
- Label every value as `measured` or `estimated`; never present an estimate as a measurement.
- Keep failed and inconclusive experiments.
- Do not claim a configuration is optimal without a defined search space and objective.
- Do not introduce machine-learning predictors until analytical baselines have been evaluated.
- Record unverified claims in a "Pending verification" list.

## Benchmark Methodology

Follow [docs/EXPERIMENTAL_PROTOCOL.md](docs/EXPERIMENTAL_PROTOCOL.md): separate setup from execution, warm up, synchronise GPU timing correctly, record hardware and software versions, repeat runs, keep raw observations, report uncertainty, do not cherry-pick.

## Compute Constraints

- Phases 0 to 2 must run on a commodity CPU machine with small models.
- GPU work is optional and starts no earlier than Phase 3.
- Never start paid cloud resources or paid API workloads without explicit approval; document hardware, memory, runtime, cost, justification and cheaper alternatives first.
- Do not commit model weights, large datasets or generated artefacts; use checksums and retrieval scripts.

## Security

- Never commit credentials; use environment variables.
- Never execute untrusted model code automatically (no `trust_remote_code` by default).
- Never store private prompts; use synthetic or properly licensed prompts by reference.

## Documentation Requirements

- UK English, no contractions, no em or en dashes, dates as 20 December 2026, Title Case headings.
- Do not name any owning organisation or any person in repository files.
- Keep one source of truth per topic; link rather than copy.

## After Every Meaningful Task

1. Update [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md).
2. Record architectural decisions in [docs/decisions/](docs/decisions/).
3. Record completed experiments in [docs/experiments/](docs/experiments/).
4. Update pending work and blockers.
5. State what validation was performed.
6. Name the next logical engineering task.
7. Add a line to [CHANGELOG.md](CHANGELOG.md) under Unreleased.
