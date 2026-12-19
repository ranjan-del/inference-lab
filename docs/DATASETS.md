# Datasets, Workloads and Traces

No dataset or trace has been collected. This document sets the policy and the planned workload classes.

## Policy

- Prompts are synthetic by default, or taken from a properly licensed public source and stored by reference with a checksum.
- No private, customer or personal prompts are stored or logged.
- Model weights and large files are never committed; they are referenced by identifier, revision and checksum, and fetched by script.
- Every workload file carries a version and a hash recorded in the experiment manifest.

## Workload Specification (Model-Level)

| Field | Meaning |
|---|---|
| `workload_id` and version | Unique name |
| `class` | One of the classes below |
| `prompt_tokens` | Fixed value or distribution with seed |
| `max_new_tokens` | Fixed value or distribution with seed |
| `batch_size` | Requests processed together |
| `concurrency` | Bounded parallel requests against one runtime instance |
| `shared_prefix_tokens` | Length of repeated prefix, if any |
| `sampling` | Temperature, top-p, seed |
| `prompt_source` | `synthetic` or a reference with checksum |

Arrival timestamps, open-loop arrival processes and multi-tenant traces are not part of this specification; they belong to Loomrun ([decision 0001](decisions/0001-model-level-scope.md)).

## Workload Classes

| Class | Description | CPU phase feasible |
|---|---|---|
| Short conversational | Short prompts, short outputs | Yes |
| Long-context | Long prompts near the context limit | Yes, small models |
| Long output | Short prompt, long generation | Yes |
| Mixed lengths | Mix of the above | Yes |
| Concurrent users | Bounded concurrency on one instance | Yes, small counts |
| Bursty | Short bursts of concurrent requests on one instance | Yes, small counts |
| Repeated prefixes | Shared prefix across requests | Yes, runtime permitting |
| Memory-constrained | Configurations near the memory limit | Yes |
| CPU-only | All of the above on CPU | Yes |
| GPU | GPU execution | Phase 3 or later, optional |
| Hybrid CPU and GPU | Offloading | Phase 3 or later, optional |

## Candidate Sources (Pending Verification)

| Source type | Status |
|---|---|
| Synthetic token sequences of controlled length | Planned default |
| Public instruction or conversation datasets for realistic length distributions | Pending: licence, redistribution rights and content review needed before use |
| Checkpoints from Model Forge | Possible future input; no checkpoints exist yet |
