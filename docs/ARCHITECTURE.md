# Architecture

Status: every module below is `Designed`. No module is implemented.

## Pipeline

```text
Model config + Hardware description + Workload spec
   -> Analytical estimation   (weights, KV-cache, overhead: estimated)
   -> Runtime profiling        (small calibration runs: measured)
   -> Performance prediction   (point estimate + interval)
   -> Configuration recommendation (within a defined search space)
   -> Execution                (benchmark executor via runtime adapter)
   -> Prediction error analysis (predicted versus measured, bottleneck notes)
```

## Modules

| Module | Responsibility | First phase |
|---|---|---|
| Model architecture inspector | Read a model configuration (for example a Hugging Face `config.json`) without loading weights or running remote code; extract layers, hidden size, attention heads, KV heads, head dimension, vocabulary, parameter count | 1 |
| Hardware profiler | Record CPU model, cores, memory, operating system, GPU and driver if present; optional bandwidth micro-benchmark | 1 |
| Workload generator | Produce synthetic prompts with controlled token lengths and output budgets for the workload classes in [DATASETS.md](DATASETS.md) | 1 |
| Runtime adapters | Uniform interface to load a model, run prefill and decode, stream tokens and report errors; Transformers on CPU first, llama.cpp second | 1 and 3 |
| Memory estimator | Weight memory from parameter count and bytes per parameter; runtime overhead term | 2 |
| KV-cache estimator | Theoretical KV-cache bytes from architecture, sequence length, batch and element size ([METRICS.md](METRICS.md)) | 2 |
| Telemetry collector | Timestamps for each token, peak resident memory, CPU utilisation; GPU memory and utilisation where present | 1 |
| Benchmark executor | Warm-up, repetitions, cold and warm start separation, raw observation capture | 1 |
| Performance prediction engine | Analytical model first, then empirical cost tables and regression, with prediction intervals | 5 |
| Memory-pressure forecaster | Estimate headroom and flag likely out-of-memory configurations before execution | 5 |
| Configuration recommendation engine | Search a declared space (quantisation, maximum sequence length, batch size, threads, offloading) for a stated objective | 6 |
| Bottleneck analyser | Relate measured prefill and decode behaviour to compute, bandwidth and memory signatures | 4 |
| Experiment registry | Store manifests, raw observations and results under unique IDs | 1 |
| Comparative reporting | JSON results plus Markdown report, predicted versus measured | 1 |

## Runtime Adapter Interface (Draft)

```text
load(model_ref, revision, config) -> handle
generate(handle, prompt_tokens, max_new_tokens, sampling) -> stream of (token_id, timestamp)
memory_snapshot() -> {resident_bytes, device_bytes?}
describe() -> {runtime, version, build flags}
close(handle)
```

Adapters must not execute untrusted model code by default.

## Measurement Boundaries

Record separately: model load start and end, request submit, prefill start where observable, first generated token, each subsequent token, completion, cancellation and error. Do not label first byte as first token unless the runtime guarantees it represents the first generated token. Cold-start (first run after load), warm-start, prefill and decode figures are always reported separately.

## Data Flow and Storage

- Each experiment has a manifest ([EXPERIMENTAL_PROTOCOL.md](EXPERIMENTAL_PROTOCOL.md)) hashed with the configuration.
- Raw observations are stored as JSON Lines; summaries as JSON and Markdown.
- Prompts are synthetic or stored by reference; no private text is logged.
- Model weights are never committed; referenced by identifier, revision and checksum.

## Bottleneck Signatures (Initial Hypotheses)

| Observation | Possible explanation to investigate |
|---|---|
| Prefill time grows roughly with prompt length while decode is stable | Compute-bound prefill |
| Decode time per token barely changes with batch size up to a point | Memory-bandwidth-bound decode |
| Resident memory far above weights plus estimated KV-cache | Allocator or runtime overhead not in the formula |
| Sharp slowdown as memory approaches the limit | Swapping or offloading |

These are hypotheses for investigation, not diagnoses. The roofline model (Williams, Waterman and Patterson, 2009) is the starting frame.

## Out of Scope for This Architecture

Serving-level trace replay, open-loop arrival processes, request routing and multi-node orchestration (Loomrun); on-device adaptive execution (VISION). See [decision 0001](decisions/0001-model-level-scope.md).
