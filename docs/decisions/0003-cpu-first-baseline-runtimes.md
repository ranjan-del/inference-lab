# 0003 CPU-First Baseline Runtimes

| Field | Value |
|---|---|
| Status | Proposed |
| Date | 20 December 2026 |

## Context

The project must start on affordable hardware with a CPU-compatible baseline and add one more runtime only where hardware permits. Integrating every runtime before the first benchmark is reliable would spread effort and delay validation.

## Proposal

1. First runtime: Hugging Face Transformers with PyTorch on CPU. Reason: it reads standard `config.json` files that the architecture inspector also needs, gives direct control of prefill and decode steps for timing, and runs on any commodity machine.
2. Second runtime: llama.cpp. Reason: it is widely used for quantised CPU inference, so it adds the quantisation dimension on the same hardware.
3. Deferred: vLLM, SGLang, ONNX Runtime, ExecuTorch, TensorRT-LLM. Revisit after Milestone 3.

## Open Points

- The baseline model is not chosen. Criteria: small enough for a 16 GB RAM CPU machine, open weights with a licence that permits benchmarking and publication of results, standard decoder architecture, GQA variant available for estimator tests.
- How llama.cpp timing and memory figures map to the metric boundaries in [METRICS.md](../METRICS.md) is pending verification.

## Consequences

- Phases 0 to 2 need no GPU.
- Findings from early phases apply to CPU execution only until Phase 3 or later adds a GPU.
