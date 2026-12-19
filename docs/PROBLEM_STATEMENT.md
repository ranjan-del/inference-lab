# Problem Statement

## The Problem

LLM inference performance depends on many interacting variables:

| Group | Variables |
|---|---|
| Model | Architecture, parameter count, attention type (MHA, GQA, MQA), number of layers, KV heads, head dimension |
| Numerics | Quantisation format, bytes per weight and per KV element |
| Workload | Prompt length, generated length, batch size, concurrency, repeated prefixes |
| Hardware | CPU cores, CPU memory, GPU memory, memory bandwidth |
| Runtime | Runtime choice, cache configuration, thread count, offloading settings |

Changing one variable often changes the effect of another. A configuration that suits short prompts may fail on long contexts; a quantisation format that saves memory may cost speed on a given CPU. Engineers therefore run many expensive trial experiments, and when a run is slow or fails with out-of-memory, the reason is often not visible.

## Who Experiences It

- Engineers deploying models on limited or CPU-only hardware.
- Researchers comparing runtimes or quantisation formats who need a fair protocol.
- Teams producing small checkpoints who need to know their inference cost.

## How Existing Solutions Address It

| Approach | Examples | What it gives |
|---|---|---|
| Inference engines | vLLM, llama.cpp, SGLang, TensorRT-LLM, ONNX Runtime | Fast execution and runtime-specific metrics |
| Load and benchmark tools | AIPerf (successor to GenAI-Perf), LLMPerf (archived) | Serving-level latency and throughput measurement |
| Simulators | Vidur | Predicted serving performance from profiled operators |
| Analytical tools | LLM-Viewer, Accelerate `estimate-memory` | Roofline analysis or weight-memory estimates |

Details and evidence: [COMPETITIVE_ANALYSIS.md](COMPETITIVE_ANALYSIS.md).

## Remaining Limitations (to be verified)

- Engines measure but do not predict untried configurations.
- Simulators and roofline tools predict, but their published focus is GPU serving or analytical bounds; coverage of CPU-only and memory-constrained execution needs verification.
- Few tools close the loop by publishing prediction error against measurement for each configuration.

These limitations are working assumptions until [COMPETITIVE_ANALYSIS.md](COMPETITIVE_ANALYSIS.md) is completed with hands-on checks.

## What We Investigate

Whether a simple, calibrated combination of analytical estimates and a small number of profiling runs can predict memory and latency on commodity hardware well enough to reduce trial and error, and whether recommendations built on it beat static defaults for specific workload classes.

## Baseline It Must Beat or Complement

- Static runtime defaults.
- Simple heuristics (for example, largest batch that the analytical estimate says fits).
- Analytical estimates alone, without calibration.

## When It Fails

- Hardware, models or runtimes outside the measured envelope.
- Runtimes whose memory behaviour is not captured by the formula (allocator pooling, fragmentation, paged caches, offloading).
- Noisy shared machines where variance swamps the effect being predicted.
