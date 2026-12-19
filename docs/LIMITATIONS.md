# Limitations

## Current State

| Limitation | Effect |
|---|---|
| No code, tests or experiments exist | No capability can be used or relied upon |
| All hypotheses (H1 to H5) are untested | The value of prediction and recommendation is unknown |
| Differentiation against Vidur and similar tools is unverified | Novelty may be smaller than assumed |
| No licence chosen | Reuse and outside contributions are not permitted yet |

## Methodological Limitations

| Limitation | Effect |
|---|---|
| The KV-cache formula is a theoretical estimate | Real memory includes allocator overhead, block allocation, pre-allocation and runtime behaviour |
| Predictions hold only inside the measured envelope | Results may not transfer to other hardware, models, runtimes or versions |
| CPU timing is noisy on shared or thermally limited machines | Variance may hide small effects |
| Small models only in early phases | Findings may not scale to large models |
| Runtime metrics differ in definition | Cross-runtime comparisons need careful boundary alignment |
| Memory bandwidth may not be measurable reliably on commodity hardware | Roofline estimates may be imprecise |
| Energy measurement depends on instrumentation | Energy is omitted where not reliable |

## Scope Limitations

| Not covered | Where it belongs |
|---|---|
| Serving-level trace replay, open-loop load, goodput, routing, orchestration | Loomrun |
| Adaptive and on-device execution | VISION |
| Model training | Model Forge |
| Production auto-tuning | Not planned |

## Compute Limitations

- Phases 0 to 2 assume a commodity CPU machine; GPU experiments are optional and later.
- No paid cloud resources are planned; any such use needs explicit approval and a cost estimate.
