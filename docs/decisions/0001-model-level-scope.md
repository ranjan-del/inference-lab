# 0001 Model-Level Scope

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 20 December 2026 |
| Decided by | Project owner |
| Supersedes | The serving workload-replay design written on 6 November 2026 |

## Context

The first documents in this repository (6 November 2026) described Inference Lab as a serving workload-replay and measurement toolkit: replay request traces against vLLM and SGLang on GPU, measure service-level latency, attribute bottlenecks and recommend serving configurations.

The project direction defines Inference Lab differently: a model-level profiling, memory and KV-cache estimation, performance prediction and configuration recommendation framework, CPU-compatible first. Serving-level workload replay, routing and orchestration are the scope of a separate project, Loomrun.

The two scopes conflict on target layer (serving system versus model and runtime), on hardware (GPU first versus CPU first) and on the core artefact (trace replay versus estimate, predict and validate).

## Decision

Inference Lab adopts the model-level scope. Serving-level trace replay, open-loop and closed-loop load generation, goodput against serving SLOs, routing and orchestration move to Loomrun.

## Reasons

- Avoids two projects building the same serving benchmark.
- CPU-first, model-level work can start on affordable hardware; the serving design needed GPUs and serving backends from Phase 1.
- Model-level estimates (weights, KV-cache, prefill and decode cost) are inputs that a serving-level project can consume, so the split gives each project independent value.
- Mature serving benchmark tools already exist (AIPerf, the successor to GenAI-Perf), which reduces the value of another one here.

## What Was Kept

Material from the earlier design that still fits model-level work was carried into the current documents:

| Kept item | Now in |
|---|---|
| Measurement boundaries (submit, first token, each token, completion, cancellation; first byte is not first token) | [ARCHITECTURE.md](../ARCHITECTURE.md), [METRICS.md](../METRICS.md) |
| Fair comparison rules | [RESEARCH.md](../RESEARCH.md) |
| Experiment manifest fields | [EXPERIMENTAL_PROTOCOL.md](../EXPERIMENTAL_PROTOCOL.md) |
| Acceptance checks | [EXPERIMENTAL_PROTOCOL.md](../EXPERIMENTAL_PROTOCOL.md) |
| Single-request, concurrency, mixed-length, KV-pressure and backend comparison experiments | [EXPERIMENTAL_PROTOCOL.md](../EXPERIMENTAL_PROTOCOL.md) |
| Privacy rules for prompts | [DATASETS.md](../DATASETS.md) |
| Bottleneck heuristics as hypotheses | [ARCHITECTURE.md](../ARCHITECTURE.md) |
| Non-goals: no engine, no universal ranking, no production auto-tuning | [AGENTS.md](../../AGENTS.md) |

## Preserved Earlier Design (Serving Workload Replay)

Kept here as research record. None of it was implemented.

### Positioning

A workload-replay and measurement toolkit for LLM serving performance, focused on the gap between theoretical model capability and the service users experience: queueing, TTFT, inter-token latency, throughput, memory pressure, KV-cache behaviour and tail latency under realistic traffic. A measurement and decision-support layer, not an engine.

Candidate contribution: a trace-driven evaluation format that lets teams describe realistic request arrivals and token-length distributions, replay the trace against multiple backends, collect standardised latency, throughput and resource metrics, identify whether the bottleneck is queueing, prefill, decode, memory or backend errors, evaluate configuration changes against explicit SLOs, and produce a reproducible report with a bounded recommendation.

### Research Questions

- Which workload characteristics explain TTFT, inter-token latency, throughput and tail latency?
- How do prompt and output length, concurrency, burstiness and request mix affect KV-cache pressure?
- When do batching and continuous batching help or hurt individual requests?
- Can measured workload profiles recommend safer serving configurations?
- How do results differ across vLLM, SGLang and compatible serving backends?

### Hypotheses

- H1: Workload shape (prompt and output distributions and arrival process) explains performance differences that a single fixed benchmark misses.
- H2: Open-loop tests reveal queueing and overload behaviour that closed-loop tests can hide.
- H3: Tail latency and goodput are more useful for capacity decisions than peak throughput alone.
- H4: KV-cache pressure and prefill and decode mix explain some nonlinear degradation as concurrency rises.
- H5: Configuration recommendations can be learned from controlled sweeps, but must be bounded to the tested hardware, model and backend region.

### Metrics

| Metric | Earlier definition |
|---|---|
| TTFT | Request submission to first generated token; includes queueing and prefill depending on boundary |
| Inter-token latency (ITL) | Interval between successive generated tokens; report the distribution |
| End-to-end latency | Submission to completed response |
| Queue wait | Time before execution or admission, if exposed |
| Throughput | Requests per second and input and output tokens per second; state which tokens are counted |
| Tail latency | P50, P90, P95, P99 with stated sample size |
| KV-cache pressure | Occupancy, blocks or pages, evictions or preemption |
| Goodput | Requests meeting a defined latency or quality SLO, not raw throughput |
| Error and timeout rates | Per run |

Open-loop load sends requests on an arrival schedule independent of completions, exposing queue growth and overload; closed-loop load sends a new request only when one completes, which caps concurrency and can hide overload. The earlier design required every result to state which was used.

### Pipeline and Components

```text
Workload manifest or trace
   -> validator and privacy filter
   -> load generator (open-loop or closed-loop)
   -> backend adapter (vLLM or SGLang)
   -> request event collector
   -> host and accelerator telemetry
   -> metric normalisation
   -> analysis and bottleneck attribution
   -> report and configuration comparison
```

Trace schema: request ID, arrival timestamp or relative offset, prompt source or reference, expected output token budget, sampling settings, optional workload or tenant class. Trace principles: prompts by reference or synthetic fixture, length distributions without user text, arrival process recorded, cancellation and timeout behaviour included, manifests hashed.

Bottleneck heuristics: rising TTFT with stable ITL may indicate queueing or prefill pressure; rising ITL under decode load may indicate contention or memory-bandwidth pressure; high KV-cache occupancy with preemption or eviction may indicate memory capacity pressure; high GPU utilisation alone does not prove a compute bottleneck.

### Experiment Matrix

1. Single-request latency across prompt and output lengths.
2. Concurrency sweep with fixed workload distribution.
3. Open-loop arrival-rate sweep to identify saturation and queue growth.
4. Burst test to inspect recovery and tail latency.
5. Mixed short and long prompt workload.
6. KV-cache pressure sweep across context lengths and concurrency.
7. Backend comparison on identical hardware and trace, where feasible.

Manifest additions specific to serving: arrival model, tensor and pipeline parallelism, container details, SLO thresholds.

### Roadmap

- Phase 0: review load generators and benchmarks; freeze metric definitions and request lifecycle; define a privacy-safe trace schema.
- Phase 1: trace validation, synthetic workload generation, one backend adapter, TTFT, ITL, end-to-end latency, throughput, errors, JSON and Markdown reports.
- Phase 2: open-loop and closed-loop load, concurrency and arrival sweeps, tail metrics, GPU, CPU and memory telemetry, KV-cache metrics.
- Phase 3: second backend, same-trace comparison, SLO-aware configuration sweep and recommendations with confidence and out-of-scope warnings.
- Phase 4: reproducibility bundles, sample reports, limitations and benchmark ethics, maintainer review of adapters.

### Safety Rules

Isolated test environments only; no automatic production changes; recommendations carry tested scope, confidence and rollback guidance; no raw prompts, credentials or tenant identifiers in logs.

## Consequences

- Experiments 3 and 4 of the earlier matrix, goodput and open-loop testing are out of scope here.
- Bounded concurrency and short bursts against one runtime instance stay in scope, because they measure model-level contention and KV-cache pressure.
- vLLM and SGLang become deferred runtime adapters rather than the first targets.
- The earlier design above is available to Loomrun as input.
