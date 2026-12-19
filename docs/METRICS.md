# Metrics

Every reported value carries a label: `measured` (observed from a run) or `estimated` (computed from a formula or model). Metric definitions are versioned; the manifest records which version was used.

## Latency Metrics (Measured)

| Metric | Definition | Start boundary | End boundary |
|---|---|---|---|
| Time to First Token (TTFT) | Time until the first generated token is available | Request submitted to the runtime | First generated token emitted |
| Time Per Output Token (TPOT) | (End-to-end latency minus TTFT) divided by (output tokens minus 1); undefined for one output token | First token | Last token |
| Inter-token latency | Interval between successive generated tokens; reported as a distribution | Token n | Token n + 1 |
| End-to-end latency | Total request time | Request submitted | Last token or completion |
| Queue time | Time waiting before execution, when the runtime exposes it | Submitted | Execution start |
| Model load time | Cold-start setup time, reported separately | Load call | Model ready |

TTFT includes queueing and prefill. First byte is not counted as first token unless the runtime guarantees it represents a generated token.

## Throughput Metrics (Measured)

| Metric | Definition |
|---|---|
| Prompt throughput | Prompt tokens processed per second during prefill |
| Generation throughput | Generated tokens per second during decode |
| Request throughput | Completed requests per second |

State whether counts include failed requests.

## Distribution Reporting

P50, P95 and P99 for every latency metric, with sample count. Percentiles from fewer than 20 samples are flagged as unreliable at P95 and P99.

## Resource Metrics (Measured)

| Metric | Notes |
|---|---|
| Peak resident memory | Process resident set size, sampled; sampling interval recorded |
| GPU memory utilisation | Where a GPU is present |
| KV-cache occupancy | Only where the runtime exposes it; runtime-specific label |
| CPU utilisation | Per process and per core where possible |
| GPU utilisation | Where present; high utilisation alone does not prove a compute bottleneck |
| Memory bandwidth | Only where measurable with a stated method |
| Out-of-memory events | Count and configuration |
| Energy | Only where reliable instrumentation exists; otherwise not reported |

## Derived Metrics

| Metric | Label | Notes |
|---|---|---|
| Prediction error | `measured` against `estimated` | Absolute and relative error per metric, with interval coverage |
| Cost per million tokens | `estimated` | Only with a stated hardware or price assumption |

## Separation Rule

Cold-start, warm-start, prefill and decode are always reported separately.

## Theoretical Estimates (Estimated, Not Measured)

### Weight Memory

```text
weight bytes = parameter count × bytes per parameter
```

Bytes per parameter depends on the format (for example 4 for FP32, 2 for FP16 or BF16). Quantised formats add scale and metadata overhead that must be counted per format.

### KV-Cache Memory

For conventional attention architectures, a starting estimate per sequence is:

```text
KV bytes = 2 × layers × KV heads × head dimension × sequence length × bytes per element
```

The factor 2 covers keys and values. Use KV heads, not query heads: grouped-query and multi-query attention have fewer KV heads (Ainslie et al., 2023).

**This is a theoretical estimate, not an empirical measurement.** Account separately for:

- Batch size (multiply by the number of sequences held at once).
- KV-cache quantisation (changes bytes per element and adds metadata).
- Allocator overhead and fragmentation.
- Cache architecture (paged or block caches allocate in blocks; see Kwon et al., 2023).
- Runtime-specific behaviour (pre-allocation to maximum context, offloading, prefix sharing).
- Architectures that differ from conventional attention (sliding windows, compressed latent caches, state-space layers).

### Worked Arithmetic (Hypothetical Configuration)

For an illustrative configuration of 32 layers, 8 KV heads, head dimension 128, sequence length 4,096 and FP16 elements (2 bytes):

```text
2 × 32 × 8 × 128 × 4,096 × 2 = 536,870,912 bytes = 512 MiB per sequence
```

This is arithmetic on a hypothetical configuration, not a measurement of any model.

### Total Memory Estimate

```text
estimated total = weight bytes + batch × KV bytes + runtime overhead
```

The runtime overhead term is unknown until calibrated against measurement in Milestone 2.

## Metrics Out of Scope

Goodput against serving SLOs, open-loop versus closed-loop comparisons and arrival-rate saturation are serving-level metrics and belong to Loomrun ([decision 0001](decisions/0001-model-level-scope.md)).
