# Experimental Protocol

This protocol applies to every measurement in the project. No experiment has been run yet.

## Experiment Manifest

Every experiment has a unique ID and a machine-readable manifest (YAML or JSON, validated against a versioned schema). Minimum fields:

| Field | Example of content |
|---|---|
| Experiment ID and schema version | `IL-0001`, `manifest/v0` |
| Git commit | Commit of this repository |
| Research question and hypothesis | Link to H1 to H5 |
| Model identifier and immutable revision | Hub ID and commit hash |
| Tokenizer revision | Commit hash |
| Runtime and version or commit | Name, version, build flags |
| Hardware | CPU model, cores, memory, GPU and driver if any |
| Software | Operating system, Python, library versions, container if any |
| Quantisation and parallelism configuration | Format, threads, offloading |
| Workload | Workload class, prompt and output length distribution, batch size, concurrency, seed, workload file hash |
| Timing | Warm-up count, measured repetitions, duration |
| Metric definitions | Version of [METRICS.md](METRICS.md) used |
| Baseline | What the result is compared against |
| Success and failure criteria | Fixed before running |

The manifest and configuration are hashed and stored with the results.

## Baseline Experiment Matrix (Model-Level)

| # | Experiment | Purpose |
|---|---|---|
| 1 | Single-request latency across prompt and output lengths | Prefill and decode scaling |
| 2 | Estimated versus measured memory across sequence lengths | Test the KV-cache estimate (H2) |
| 3 | Batch size sweep on one runtime | Batch effects on prefill, decode and memory |
| 4 | Bounded concurrency sweep on one runtime instance | Contention effects at model level |
| 5 | Mixed short and long prompts | Workload mix effect (H1) |
| 6 | KV-cache pressure sweep across context length and batch | Find the memory limit and its warning signs |
| 7 | Quantisation format comparison on identical hardware and prompts | Memory and speed trade-off |
| 8 | Runtime comparison on identical hardware and prompts, where feasible | Runtime effect (H4) |

Serving-level arrival-rate and burst replay experiments are out of scope ([decision 0001](decisions/0001-model-level-scope.md)).

## Measurement Rules

- Separate setup time (model load) from execution time.
- Run warm-up iterations and exclude them consistently.
- Synchronise GPU work before reading timers when a GPU is used.
- Report cold-start, warm-start, prefill and decode separately.
- Repeat each configuration at least five times; report median, spread and sample count.
- Keep raw observations (one JSON Lines record per request).
- Pin thread counts and record CPU frequency settings where possible.
- Check that the harness itself is not the bottleneck.
- Label every value `measured` or `estimated`.

## Reporting

Report P50, P95 and P99 TTFT, TPOT, inter-token latency, end-to-end latency, prompt and generation throughput, peak resident memory, GPU memory where present, out-of-memory events, errors and timeouts. Include sample counts, run-to-run variability, and prediction error where a prediction existed.

## Acceptance Checks

- Every request has a traceable lifecycle or an explicit failure.
- Metric boundaries are unit-tested.
- Warm-up is excluded consistently.
- The harness is not saturated.
- No result is presented without environment metadata.
- A recommendation is valid only within the measured configuration envelope.

## Statistical Analysis

- Use medians and percentiles, not means alone.
- Use bootstrap confidence intervals for comparisons where sample counts allow.
- State effect size and whether the difference exceeds run-to-run variability.
- Do not call a difference significant without a stated test.

## Preserving Results

Failed and inconclusive experiments are recorded in [experiments/](experiments/) with the same template as successful ones.
