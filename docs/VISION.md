# Vision

## What Inference Lab Should Become

A reproducible engineering decision-support and experimentation layer around existing LLM inference runtimes. Before an engineer runs a model, Inference Lab should answer four questions with stated uncertainty:

1. Will this model and configuration fit in the available memory, and how close will it be to the limit?
2. How long will prefill and decode take for this workload on this hardware?
3. Which configuration in a defined search space is the best fit for a stated objective?
4. After running it, how wrong was the prediction, and why?

## Guiding Principles

| Principle | Meaning in practice |
|---|---|
| Measure before claiming | No performance statement without a reproducible run and its manifest. |
| Estimates are labelled | Analytical values are always marked `estimated`; runtime values are marked `measured`. |
| Simple first | Analytical models before regression; regression before any learned model. |
| CPU first | Every early phase runs on a commodity CPU; GPU is optional and later. |
| Bounded recommendations | A recommendation holds only inside the measured hardware, model, runtime and workload envelope. |
| Reuse runtimes | Wrap existing runtimes through adapters; never build an engine. |
| Keep failures | Failed and inconclusive experiments are kept and reported. |

## Success Looks Like

- A practitioner can estimate memory for a model from its configuration file without loading weights.
- A practitioner can run one command to profile a small model on a laptop-class CPU and get a report with raw observations and uncertainty.
- The project publishes how far its predictions are from measurements, including where they fail.
- Recommendations are compared against static defaults and simple heuristics, not presented in isolation.

## What It Is Not

- Not an inference engine or serving system.
- Not a serving-level load-testing or trace-replay tool (that is Loomrun).
- Not an on-device adaptive execution system (that is VISION).
- Not a model training framework (Model Forge produces checkpoints that may be profiled here).

## Relationship to Other Projects

These are possible integrations, not runtime dependencies. Inference Lab must work on its own.

| Project | Possible exchange |
|---|---|
| Model Forge | Supplies small checkpoints with known architectures for profiling. |
| Loomrun | May use Inference Lab's model-level estimates as inputs to serving-level capacity work. |
| VISION | May use measured CPU and memory profiles when deciding on-device execution. |
