# 0002 Licence

| Field | Value |
|---|---|
| Status | Pending owner decision |
| Date | 20 December 2026 |
| Recommendation | Apache License 2.0 |

## Context

The repository has no `LICENSE` file. Without one, default copyright applies and others cannot legally reuse or contribute to the work. No code exists yet, so choosing now avoids relicensing later.

## Recommendation

Apache License 2.0.

## Reasons

| Reason | Detail |
|---|---|
| Permissive | Allows research and commercial reuse, which suits a measurement framework meant to be adopted |
| Explicit patent grant | Useful for performance and systems work |
| Ecosystem fit | vLLM, SGLang, Transformers, Accelerate and AIPerf report Apache-2.0 on GitHub; llama.cpp and ONNX Runtime report MIT, which is compatible for use as dependencies |
| Contribution clarity | Section 5 covers contributions submitted to the project |

## Alternatives Considered

| Licence | Why not recommended |
|---|---|
| MIT | No explicit patent grant |
| BSD-3-Clause | No explicit patent grant |
| GPL-3.0 | Copyleft may deter adoption alongside permissive runtimes |

## Consequences Once Decided

- Add `LICENSE` with the full text.
- Update the README licence section, CONTRIBUTING.md and CITATION.cff (`license` field).
- Until then, the README states that no licence has been chosen.
