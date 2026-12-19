# Claude Instructions for Inference Lab

Read [AGENTS.md](AGENTS.md) first, then [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md). AGENTS.md is the full and authoritative instruction set; this file repeats only the key rules.

## Key Rules

- Scope is model-level profiling, memory and KV-cache estimation, performance prediction and configuration recommendation, CPU-compatible first. Serving-level replay and routing belong to Loomrun.
- No code exists yet. Every capability is at most `Designed`; never describe a design as implemented.
- Label every value as `measured` or `estimated`. The KV-cache formula is a theoretical estimate.
- Never invent citations, numbers or results. Keep failed experiments.
- Analytical baselines come before any machine-learning predictor.
- No paid cloud or paid API use without explicit approval.
- No credentials, private prompts or model weights in Git. No automatic execution of untrusted model code.
- UK English, no contractions, no em or en dashes, no names of people or owning organisations.
- After each meaningful task, update PROJECT_STATUS.md, decisions, experiments and CHANGELOG.md.
