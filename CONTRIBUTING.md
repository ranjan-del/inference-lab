# Contributing to Inference Lab

The project is in its research and design phase and holds no code yet. Contributions to research, metric definitions, the experiment protocol and the first baseline harness are the most useful at this stage.

## Before You Start

- Read [AGENTS.md](AGENTS.md) and [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md).
- Check [docs/ROADMAP.md](docs/ROADMAP.md) to see which milestone the work belongs to. Do not start a later milestone before the earlier acceptance criteria are met.
- For a design change, add a numbered record in [docs/decisions/](docs/decisions/).

## Bug Reports and Measurement Issues

Include:

- Model identifier and immutable revision.
- Runtime and exact version or commit.
- Hardware (CPU model, core count, memory, GPU if any, driver).
- Operating system and Python version.
- Workload specification and the experiment manifest.
- Which metric boundary was used (for example, whether first token means first generated token or first byte).

## Code Contributions

- Python, typed interfaces, tests for every new function.
- Estimator formulas need unit tests against hand-calculated values.
- Metric boundaries need unit tests.
- Use synthetic prompts or properly licensed data only; never commit private prompts or credentials.
- Do not commit model weights or large artefacts; reference them by identifier and checksum.
- Do not add automatic production tuning.

## Measurement and Reporting Rules

- Label every value as `measured` or `estimated`.
- Keep runtime-specific metrics labelled with the runtime name.
- Do not compare unlike hardware or configurations as a universal ranking.
- Report repetitions, variability and failed runs.
- Do not claim a configuration is optimal without a stated search space and objective.

## Research Contributions

- Cite primary sources with title, authors or organisation, date, URL and access date in [docs/RELATED_WORK.md](docs/RELATED_WORK.md).
- Put anything you could not verify under "Pending verification".
- Never invent citations or benchmark numbers.

## Writing Style

UK English, no contractions, no em or en dashes, dates written as 20 December 2026, Title Case headings.

## Licence

No licence has been chosen yet (see [decision 0002](docs/decisions/0002-licence.md)). Contributions cannot be accepted under a licence until one is in place.
