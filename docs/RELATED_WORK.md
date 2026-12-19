# Related Work

All entries below were checked on 20 December 2026 against the arXiv API, the DOI registry, the GitHub API or the official documentation page. "Relevant findings" summarise the source's own abstract or description; they are not our results.

## Research Papers

| Title | Authors | Date | URL or DOI | Relevant findings | Limitations for our purpose | Relationship to Inference Lab | Accessed |
|---|---|---|---|---|---|---|---|
| Efficient Memory Management for Large Language Model Serving with PagedAttention | Kwon, Li, Zhuang, Sheng, Zheng, Yu, Gonzalez, Zhang, Stoica | 12 September 2023 | https://arxiv.org/abs/2309.06180 | KV-cache memory is large and dynamic; paging reduces fragmentation and allows sharing | GPU serving focus | Explains why measured KV memory can differ from the simple formula | 20 December 2026 |
| Vidur: A Large-Scale Simulation Framework For LLM Inference | Agrawal, Kedia, Mohan, Panwar, Kwatra, Gulavani, Ramjee, Tumanov | 8 May 2024 | https://arxiv.org/abs/2405.05465 | Combines operator profiling with predictive modelling to estimate latency and throughput; includes configuration search | Serving deployment focus; CPU coverage not verified | Closest prior work on prediction and configuration search | 20 December 2026 |
| LLM Inference Unveiled: Survey and Roofline Model Insights | Yuan, Shang, Zhou, Dong, Zhou, Xue, Wu, Li, Gu, Lee, Yan, Chen, Sun, Keutzer | 26 February 2024 | https://arxiv.org/abs/2402.16363 | Roofline framework for why inference is memory-bound and how much memory and compute it needs | Analytical; not a measurement loop | Basis for the analytical estimator | 20 December 2026 |
| FlexGen: High-Throughput Generative Inference of Large Language Models with a Single GPU | Sheng, Zheng, Yuan, Li, Ryabinin, Fu, Xie, Chen, Barrett, Gonzalez, Liang, Ré, Stoica, Zhang | 13 March 2023 | https://arxiv.org/abs/2303.06865 | Aggregates GPU, CPU and disk memory; searches tensor placement by linear programming | Throughput-oriented, single-GPU setting | Reference for offloading experiments and cost models | 20 December 2026 |
| DistServe: Disaggregating Prefill and Decoding for Goodput-optimized Large Language Model Serving | Zhong, Liu, Chen, Hu, Zhu, Liu, Jin, Zhang | 18 January 2024 | https://arxiv.org/abs/2401.09670 | Prefill and decode have distinct latency goals (TTFT, TPOT) and interfere | Serving-level system | Supports separate prefill and decode metrics; goodput belongs to Loomrun scope | 20 December 2026 |
| SGLang: Efficient Execution of Structured Language Model Programs | Zheng, Yin, Xie, Sun, Huang, Yu, Cao, Kozyrakis, Stoica, Gonzalez, Barrett, Sheng | 12 December 2023 | https://arxiv.org/abs/2312.07104 | RadixAttention reuses KV-cache across calls | GPU serving runtime | Candidate deferred runtime; prefix reuse is a workload variable | 20 December 2026 |
| GQA: Training Generalized Multi-Query Transformer Models from Multi-Head Checkpoints | Ainslie, Lee-Thorp, de Jong, Zemlyanskiy, Lebrón, Sanghai | 22 May 2023 | https://arxiv.org/abs/2305.13245 | Grouped-query attention uses an intermediate number of KV heads | Model-quality paper | Why the KV-cache formula uses KV heads, not query heads | 20 December 2026 |
| Fast Inference from Transformers via Speculative Decoding | Leviathan, Kalman, Matias | 30 November 2022 | https://arxiv.org/abs/2211.17192 | Draft-and-verify decoding without changing the output distribution | Gains depend on draft acceptance | Candidate experimental variable in later phases | 20 December 2026 |
| Roofline: An Insightful Visual Performance Model for Multicore Architectures | Williams, Waterman, Patterson | April 2009, Communications of the ACM 52(4), 65 to 76 | https://doi.org/10.1145/1498765.1498785 | Performance bounded by compute peak and bandwidth times operational intensity | General model, not LLM-specific | Frame for bottleneck analysis | 20 December 2026 |

## Software

| Project | Organisation | Repository created | URL | Licence (as reported by GitHub) | Relevance | Accessed |
|---|---|---|---|---|---|---|
| vLLM | vllm-project | 9 February 2023 | https://github.com/vllm-project/vllm | Apache-2.0 | GPU serving engine; deferred runtime | 20 December 2026 |
| llama.cpp | ggml-org | 10 March 2023 | https://github.com/ggml-org/llama.cpp | MIT | Second runtime; quantised CPU inference | 20 December 2026 |
| SGLang | sgl-project | 8 January 2024 | https://github.com/sgl-project/sglang | Apache-2.0 | Deferred runtime | 20 December 2026 |
| TensorRT-LLM | NVIDIA | 16 August 2023 | https://github.com/NVIDIA/TensorRT-LLM | Not detected; LICENSE file has mixed terms | Out of scope for CPU-first phases | 20 December 2026 |
| LMCache | LMCache | 28 May 2024 | https://github.com/LMCache/LMCache | Apache-2.0 | KV-cache layer; reference only | 20 December 2026 |
| Hugging Face Transformers | Hugging Face | 29 October 2018 | https://github.com/huggingface/transformers | Apache-2.0 | First runtime and config format | 20 December 2026 |
| Hugging Face Accelerate (`accelerate estimate-memory`) | Hugging Face | 30 October 2020 | https://huggingface.co/docs/accelerate/main/en/usage_guides/model_size_estimator | Apache-2.0 | Existing model memory estimator to compare against | 20 December 2026 |
| ONNX Runtime | Microsoft | 10 November 2018 | https://github.com/microsoft/onnxruntime | MIT | Deferred runtime | 20 December 2026 |
| ExecuTorch | PyTorch | 25 February 2022 | https://github.com/pytorch/executorch | Not detected; BSD-style LICENSE file | Deferred; on-device overlap with VISION | 20 December 2026 |
| LLM-Viewer | Individual GitHub account | 7 January 2024 | https://github.com/hahnyuan/LLM-Viewer | MIT | Roofline-based analysis tool | 20 December 2026 |
| Vidur | Microsoft | 2 November 2023 | https://github.com/microsoft/vidur | MIT | Simulator implementation | 20 December 2026 |
| perf_analyzer (GenAI-Perf) | Triton Inference Server | 21 September 2022 | https://github.com/triton-inference-server/perf_analyzer | BSD-3-Clause | README states GenAI-Perf is being deprecated in favour of AIPerf | 20 December 2026 |
| AIPerf | ai-dynamo | 16 April 2025 | https://github.com/ai-dynamo/aiperf | Apache-2.0 | Serving benchmark tool | 20 December 2026 |
| LLMPerf | ray-project | 10 October 2023 | https://github.com/ray-project/llmperf | Apache-2.0 | Archived repository | 20 December 2026 |

## Pending Verification

- Whether Vidur supports CPU-only execution or CPU operator profiling.
- Exactly what `accelerate estimate-memory` includes (weights only, or also activations and KV-cache).
- Which timing and memory figures llama.cpp exposes, and their boundaries.
- Whether LLM-Viewer models CPU hardware, and whether it is the tool described by Yuan et al., 2024.
- The exact licence terms of TensorRT-LLM and ExecuTorch.
- Literature on learned performance predictors for LLM inference beyond Vidur.
- Licensed public prompt sets suitable for workload length distributions ([DATASETS.md](DATASETS.md)).
