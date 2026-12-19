# Competitive Analysis

Checked on 20 December 2026. Sources are in [RELATED_WORK.md](RELATED_WORK.md). Cells marked "pending" have not been verified hands-on and must not be quoted as fact. The matrix is split into two tables for readability; both share the first column.

## Matrix Part A: What Each Solution Does

| Existing solution | Problem addressed | Supported capabilities | Technical architecture | Evaluation methodology |
|---|---|---|---|---|
| vLLM | High-throughput, memory-efficient serving | Serving engine, paged KV-cache, runtime metrics | GPU-centred engine with PagedAttention | Throughput at matched latency in the paper |
| llama.cpp | Local LLM inference in C and C++ | CPU and GPU inference, quantised formats | Native library and tools | Project benchmarks (details pending) |
| SGLang | Efficient execution of multi-call LM programs | Frontend language and runtime, RadixAttention KV reuse | Serving runtime | Throughput on agent and reasoning tasks in the paper |
| TensorRT-LLM | Optimised inference on NVIDIA GPUs | Engine building, optimised kernels | GPU-specific stack | Vendor benchmarks (pending) |
| Vidur | Expensive deployment configuration search | Simulated latency and throughput, configuration search | Operator profiling plus predictive models | Simulated against real runs; paper reports fidelity |
| LLM-Viewer | Understanding inference cost | Roofline analysis of compute, memory and transmission | Analytical tool | Analytical (pending) |
| Accelerate `estimate-memory` | Will a model fit in memory | Memory estimate from model metadata | Command-line utility | Not a benchmark |
| AIPerf | Serving performance measurement | Load generation, latency and throughput metrics | Client-side benchmark tool | Measured against a running endpoint |
| GenAI-Perf | Serving performance measurement | As above | Client tool in perf_analyzer | Being deprecated in favour of AIPerf |
| LLMPerf | Serving performance measurement | Load tests against APIs | Python library | Archived |

## Matrix Part B: Fit With Inference Lab

| Existing solution | Known limitations (for our purpose) | Evidence | Overlap with Inference Lab | Differentiation opportunity | Reusable components | Licensing |
|---|---|---|---|---|---|---|
| vLLM | Measures what it runs; does not predict untried configurations | Repository description and paper scope | Runtime metrics | Prediction and error loop around it | Runtime adapter target (deferred) | Apache-2.0 |
| llama.cpp | Same as above | Repository description | CPU runtime | Prediction layer on top | Second runtime adapter | MIT |
| SGLang | GPU serving focus | Paper and description | Prefix reuse as variable | Model-level CPU profiling | Deferred adapter | Apache-2.0 |
| TensorRT-LLM | NVIDIA GPUs only | Description | Little | None in CPU-first phases | None early | Mixed; pending |
| Vidur | Serving deployment focus; CPU coverage unknown | Paper abstract; CPU coverage pending | High: prediction and configuration search | CPU-first, small hardware, published prediction error per configuration; must be verified | Methodology ideas; possibly operator profiles | MIT |
| LLM-Viewer | Analytical only, no measurement loop (pending) | Description | Analytical estimation | Calibrating analytical estimates against measurement | Formulas and hardware parameters | MIT |
| Accelerate `estimate-memory` | Scope of estimate pending (weights versus KV-cache) | Docs page | Weight memory estimate | KV-cache, overhead and forecast with measured error | Baseline to compare our estimator against | Apache-2.0 |
| AIPerf | Serving-level; not model-level prediction | Description | Metrics vocabulary | Not a competitor in scope; Loomrun overlap | Metric definitions | Apache-2.0 |
| GenAI-Perf | Being deprecated | perf_analyzer README | As AIPerf | None | None | BSD-3-Clause |
| LLMPerf | Archived | GitHub archived flag | As AIPerf | None | None | Apache-2.0 |

## Conclusion So Far

- **Vidur is the closest prior work.** The differentiation (CPU-first, small hardware, measured prediction error published for each configuration, memory-pressure forecasting) is a working assumption until Vidur's CPU coverage and outputs are checked.
- Engines and benchmark tools are components or targets, not competitors.
- Analytical tools (LLM-Viewer, Accelerate) are baselines that our estimator must match or beat on measured error.

## Pending Hands-On Checks

1. Review Vidur's documentation for CPU support and supported models.
2. Run `accelerate estimate-memory` on the baseline model and compare with our estimator and with measurement.
3. Read LLM-Viewer's hardware parameter files to see whether CPU entries exist.
