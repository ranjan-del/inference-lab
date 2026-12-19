# Research Brief

This brief separates established research, existing implementations, our hypotheses and unverified assumptions. No experimental findings exist yet.

## 1. Research Problem

Model-level inference performance (memory, prefill time, decode time per token) is governed by a small number of architectural and hardware quantities, but real runtimes add allocator overhead, threading effects, caching schemes and quantisation kernels that formulas miss. The research question is how far a calibrated analytical model can go in predicting memory and latency, and where it breaks.

## 2. Established Background

| Topic | Established point | Source |
|---|---|---|
| KV-cache memory | KV-cache grows with each request and, when managed inefficiently, is wasted by fragmentation and duplication | Kwon et al., 2023 (PagedAttention) |
| Attention variants | Grouped-query attention uses fewer KV heads than query heads, between MHA and MQA | Ainslie et al., 2023 (GQA) |
| Memory-bound inference | A roofline framework can explain why LLM inference is often memory-bound and how much memory and compute it needs | Yuan et al., 2024 |
| Roofline model | Attainable performance is bounded by peak compute and by memory bandwidth times operational intensity | Williams, Waterman and Patterson, 2009 |
| Offloading | Aggregating GPU, CPU and disk memory and searching storage patterns can make inference feasible on a single commodity GPU | Sheng et al., 2023 (FlexGen) |
| Prefill and decode | Prefill and decode have different latency goals (TTFT and TPOT) and interfere when colocated | Zhong et al., 2024 (DistServe) |
| Simulation | Operator-level profiling combined with predictive modelling can estimate end-to-end serving latency | Agrawal et al., 2024 (Vidur) |
| Speculative decoding | A smaller model can draft tokens that a larger model verifies in parallel without changing the output distribution | Leviathan et al., 2022 |

Full citations: [RELATED_WORK.md](RELATED_WORK.md).

## 3. Research Subjects (Not Our Inventions)

KV-cache management, paged attention, continuous batching, speculative decoding, quantisation, CPU and GPU offloading, memory-mapped weights, weight streaming, expert caching, Mixture-of-Experts inference, memory bandwidth, prefill versus decode. These are experimental variables for this project, not new algorithms.

## 4. Hypotheses

| ID | Hypothesis | First test |
|---|---|---|
| H1 | Workload characteristics explain a substantial portion of performance variation | Milestone 3 workload profiling |
| H2 | KV-cache and memory-pressure forecasting can identify some out-of-memory risks before execution | Milestone 2 estimate versus measurement; Milestone 4 forecaster |
| H3 | Workload-aware configuration selection can outperform static defaults for specific workload classes | Milestone 5 |
| H4 | The best configuration varies with hardware, architecture and request distribution | Milestones 3 and 6 |
| H5 | A calibrated predictor can reduce the number of profiling runs needed | Milestone 5 |

## 5. Experimental Variables

| Group | Variables |
|---|---|
| Model | Architecture, weights revision, parameter count, attention type, context length |
| Numerics | Quantisation format, KV-cache element type |
| Hardware | CPU model, cores, memory, GPU model and memory if any, driver and runtime versions |
| Runtime | Runtime and exact version, thread count, cache settings, offloading |
| Workload | Prompt and output token lengths, batch size, bounded concurrency, repeated prefixes, sampling settings |
| State | Cold or warm start, cache state, warm-up length |

## 6. Fair Comparison Rules

- Use the same model weights, tokenizer, quantisation, hardware and workload where possible.
- Separate cold-start from steady state.
- Report warm-up and run duration.
- Repeat runs and report variability.
- Never compare throughput measured with different output lengths without normalisation and explanation.
- Publish failed runs, errors and resource limits.
- State which variable is held constant in every comparison.

## 7. Prediction Approach

1. Analytical: weight memory, KV-cache memory, runtime overhead term, sequence-length and batch effects, compute and bandwidth bounds.
2. Empirical cost tables from calibration runs.
3. Regression on workload and configuration features.
4. Workload classification, prediction intervals, online calibration and configuration search.

Step 3 and later start only after step 1 has been evaluated ([decision 0004](decisions/0004-analytical-baselines-first.md)).

## 8. Research Gaps to Investigate

- How large the gap between theoretical KV-cache bytes and measured resident memory is on CPU runtimes, and whether it is stable enough to calibrate.
- Whether existing simulators (for example Vidur) cover CPU-only execution; if they do, the differentiation in [COMPETITIVE_ANALYSIS.md](COMPETITIVE_ANALYSIS.md) must be revised.
- How llama.cpp reports memory and timing, and which of its figures are comparable to Transformers figures.
- Whether memory bandwidth can be measured reliably enough on commodity machines to drive a roofline estimate.

## 9. Unverified Assumptions

- That CPU runtimes expose enough timing detail to separate prefill and decode.
- That run-to-run variance on a commodity laptop is small enough for useful prediction.
- That a small number of calibration runs generalises across sequence lengths.
