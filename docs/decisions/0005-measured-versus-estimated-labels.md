# 0005 Measured Versus Estimated Labels

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 20 December 2026 |

## Context

The framework produces both computed estimates (for example the theoretical KV-cache size) and runtime measurements (for example peak resident memory). Mixing them without labels would let an estimate be read as evidence.

## Decision

- Every value in results, reports and documentation carries a provenance label: `measured` or `estimated`.
- Result schemas include a mandatory provenance field; a value without one fails validation.
- Reports show predicted and measured values side by side with the error, never one in place of the other.
- Runtime-reported figures (for example a runtime's own KV-cache occupancy) are `measured` and also carry the runtime name.

## Consequences

- Schema and tests must enforce the field from Milestone 1.
- Documentation examples using formulas must say they are theoretical.
