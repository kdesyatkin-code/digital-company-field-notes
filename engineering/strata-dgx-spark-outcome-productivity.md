# How Strata Helped Increase My Digital Company's Outcome Productivity on NVIDIA DGX Spark

**Konstantin Desyatkin**

*Engineering experience with local AI inference. Research program: Tokenomics of Digital Companies.*

## 1. The problem I set out to solve

When I bought my NVIDIA DGX Spark, my goal was not simply to run a large language model locally. I was building a digital company: an organization consisting of an owner and a workforce of AI employees (agents) carrying out professional tasks.

My engineering and economic objective was quite specific: maximize the output of high-quality intellectual work with limited computing resources.

Initially, I experimented with different language models and used Ollama. As my digital company developed, I realized that substantial performance gains could come not only from the models themselves but also from the way computation was organized. That is what drew my attention to Strata.

## 2. What switching to Strata achieved

One of my first lines of research was to compare inference engines on identical hardware using the same language model.

In one previously published comparison, dated **24 November 2026** and carried out as a **separate study** ([Qwen3.8-Flash-Next UD-Q2_K_XL: Strata vs Ollama](https://github.com/kdesyatkin-code/dgx-spark-inference-benchmarks/blob/main/reports/flash-next/README.md)), I obtained the following wall times:

| Workload | Ollama | Strata |
|---|---:|---:|
| Direct API requests | 223.8 s | 93.9 s |
| Hermes agent tasks | 157.3 s | 166.6 s |
| Total | 381.1 s | 260.5 s |

| Metric | Ollama | Strata |
|---|---:|---:|
| Relative productivity on this workload | 1.00 | 1.46 |
| Reduction in total completion time | — | 31.6% |

To be explicit about what these numbers do and do not mean:

- the engine comparison was run on 24 November 2026 within a separate study, not as part of the PDK-001 experiment;
- the ×1.46 speedup applies to the **mixed workload** shown above, not to AI-employee work alone (on the Hermes agent-task subtotal Ollama was marginally ahead);
- **all PDK-001 experimental runs were conducted on Strata**;
- the ×3.72 gain in outcome productivity reported for PDK-001 comes from optimization of the compute configuration **inside Strata**, not from the Ollama-to-Strata switch.

What interested me most, however, was not the speedup itself but the ability to manage the allocation of computing resources. Strata allowed me to experiment with expert-weight residency, cache settings, prompt processing, and parallel inference.

This engine comparison was a separate experiment. The 3.72× increase in outcome productivity described below refers to optimization of the compute configuration, not simply to replacing Ollama with Strata. The two ratios must not be multiplied.

## 3. Experimental platform

| Component | Specification |
|---|---|
| Hardware | NVIDIA DGX Spark, GB10 |
| Unified memory | 128 GB |
| Inference engine | Strata |
| Language model | Qwen3.8-Flash-Next |
| Model builds evaluated | NVFP4 and Unsloth UD-Q2_K_XL |
| Primary operating mode | 8 parallel inference channels |
| Professional task suite | 29 tasks across five classes |
| Repetitions per task | 6 |
| Attempts per complete run | 174 |

Across **16 main experimental runs**, I evaluated different compute configurations on the same hardware. The primary configuration comparison comprised 14 complete runs (2,436 task attempts). One additional complete run measured single-channel productivity, and one run was stopped early. Supplementary technical runs are not included in the count of 16 main runs.

Quality was assessed by a deterministic automated scorer using predefined criteria. Productivity was calculated using the actual elapsed time of the entire run, not the sum of the durations of tasks executed in parallel.

## 4. The first source of performance gains: expert-weight residency

When running mixture-of-experts (MoE) models, I found that the crucial question was not just the size of the model, but whether its expert weights could be accessed efficiently.

In the baseline configuration, almost one tenth of the expert slots did not fit in memory. The engine had to access storage during generation. Switching to a more compact model build changed this situation.

| Metric | Observed result |
|---|---:|
| Resident expert slots | 24,576 |
| Expert-slot residency | 100% |
| Expert-cache footprint | 42.87 GiB |
| Median storage reads per request before optimization (for the measured I/O metric) | approximately 526 MB |
| After optimization | 0.2–0.3 MB |

Changing both the model build and the placement of model data increased technical throughput from 70.1 to 129.0 tasks per hour, a 1.84× gain. The contribution of full expert residency alone was not experimentally isolated.

Across three matched pairs of configurations using different model builds, the technical-throughput ratios ranged from 3.43× to 4.05×. The pooled shares of fully correct task completions were 93.7% for NVFP4 and 93.3% for Q2. These observed proportions are close, but they do not establish quality equivalence between the builds.

**When choosing a model, I now consider not only whether it can be loaded, but whether its expert weights can be placed efficiently during inference.**

## 5. Why not everything belongs in RAM

One of the most instructive experiments involved the model's auxiliary PLE table.

Initially, it seemed logical to make maximum use of RAM by locking additional model data in memory. The results were the opposite of what I expected.

The PLE table, in IQ4_NL format, occupied approximately 26.8 GiB. Locking it in RAM put additional pressure on the memory needed by other parts of the compute stack. The engine log for this configuration recorded a large number of major page faults requiring storage access.

| Run | PLE access mode | Technical throughput, tasks/h |
|---|---|---:|
| No. 3 | Table locked in RAM; run stopped after 24 attempts | 13.92 |
| No. 13 | Memory-mapped file access (mmap) | 227.10 |
| No. 8 | Direct I/O | 257.77 |
| No. 15 | Direct I/O with adjusted cache settings | 264.18 |

These values were recalculated from experimental dataset v1.1. Other settings also differed between configurations, and run No. 3 was incomplete, so the entire performance difference cannot be attributed solely to the PLE access mode.

Nevertheless, the observed degradation when the table was locked in memory was particularly instructive. Keeping all expert weights resident and keeping every auxiliary model structure resident are two very different objectives.

In some cases, it is more effective to access certain data through storage and a specialized cache, leaving RAM available for more critical consumers.

## 6. Memory as a scarce computing resource

On DGX Spark, multiple parts of the compute stack share unified memory: base and expert model weights, the state of parallel requests, the KV cache, the conversation cache, auxiliary model structures, and working buffers. Operational headroom must also be preserved.

Giving one component more memory can reduce the performance of another. Memory optimization is therefore not about maximizing individual cache sizes; it is about allocating a scarce resource effectively. Any memory budget must avoid counting shared regions twice.

For example, configuration No. 15 had a 42.87 GiB expert cache and a 26 GiB conversation-cache budget. The 26.8 GiB PLE table was accessed in direct-I/O mode rather than being locked in RAM in its entirety. The SSD spill tier had a configured limit of 32 GiB. That is storage capacity, not an additional 32 GiB of RAM.

These values describe different components and storage tiers, not a fully measured memory balance. Reconstructing that balance precisely would also require accounting for the base weights, working allocations, and actual residency of request states.

## 7. The highest-performing configuration

Configuration No. 15 delivered the highest throughput in the experimental matrix I evaluated.

| Parameter | Value |
|---|---|
| Model | Qwen3.8-Flash-Next |
| Model build | Unsloth UD-Q2_K_XL (GGUF) |
| Inference channels | 8 |
| Maximum context | 262,144 tokens |
| Expert-slot residency | 100% |
| Expert cache | 42.87 GiB |
| Conversation-cache budget | 26 GiB (26,624 MiB) |
| KV-cache quantization | INT8 |
| Resident KV setting | 32,768 tokens |
| PLE access mode | Direct |
| PLE row-cache setting | 33,554,432 |
| Multi-token prediction (MTP) | Enabled |

The actual Strata launch configuration included these arguments:

```text
--conversation-cache-mib 26624
--conversation-cache-min-tokens 0
--ple-io direct
--ple-row-cache 33554432
--prefill auto:32768
```

This is an excerpt from the experimental configuration, not a complete launch command. The `--ple-row-cache` argument sets a limit on cached rows, not a size in bytes; it must not be interpreted as a 32 MiB RAM allocation.

One particularly interesting detail is that the conversation-cache budget in the preceding configuration No. 12 was 30,976 MiB, whereas in configuration No. 15 it was reduced to 26,624 MiB. The corresponding technical throughputs, recalculated from dataset v1.1, were 245.53 and 264.18 tasks per hour. A larger cache was not, in itself, a guarantee of higher throughput. Isolating the causal effect of the cache-size change would require a separate controlled comparison.

Configuration No. 15 also had limited memory headroom. I therefore treat it as the highest-performing configuration among those I tested, rather than a universal solution for sustained operation under every workload.

## 8. What parallel inference showed

For a digital company, it is important not only to complete individual tasks quickly but also to support several AI employees working concurrently.

In a separate experiment, I compared single-channel and eight-channel operation on the same task suite. The runs took place on different days, so this is an observational comparison of two experimental modes.

| Metric | 1 channel | 8 channels |
|---|---:|---:|
| Technical throughput, tasks/h | 160.25 | 264.1 |
| Outcome throughput, tasks/h | 147.35 | 241.3 |
| Technical throughput per allocated channel, tasks/h | 160.25 | 33.01 |
| Relative aggregate technical throughput | 1.00 | 1.648 |

Moving from one channel to eight increased aggregate technical throughput by 64.8%. Scaling efficiency relative to an ideal linear increase was 20.6%.

The number of inference channels cannot be equated directly with either the size of the AI workforce or the productive capacity of the company. Eight-channel operation delivers greater aggregate output but lower average throughput per allocated channel. These two measurements do not establish the shape of the scaling curve or the optimal channel count for other workloads.

## 9. Context reuse

AI employees in my digital company repeatedly use role instructions, professional knowledge, corporate documents, and accumulated interaction context. The ability to reuse previously processed information is therefore particularly important to me.

My warm-up study produced the following aggregate measurements:

| Metric | Value |
|---|---:|
| Median share of reused input tokens in the first repetitions of runs | 82.79% |
| In subsequent repetitions | 99.82% |
| Difference using rounded values | +17.03 percentage points |

These are medians across the runs and repetitions studied, not guaranteed cache-reuse rates for every request. In one task class involving concurrent workloads, the reuse rate rose from 42.44% to 98.86–99.76%, with a duration ratio of approximately 2.21 in favor of the warm condition (168 matched pairs). This observation alone does not isolate the causal contribution of caching from other warm-up effects.

Reusing computational states does not mean that the model has acquired new knowledge or undergone training. Nevertheless, memory allocated to storing previously processed contexts can be an important source of performance gains.

## 10. What I achieved without upgrading the hardware

Successive changes to the compute configuration produced the following results (values reported in the original experimental reports):

| Metric | Baseline configuration | Best configuration | Change |
|---|---:|---:|---:|
| Technical throughput, tasks/h | 70.1 | 264.1 | 3.77× |
| Substantive throughput, tasks/h | 64.9 | 241.3 | 3.72× |
| Outcome throughput, tasks/h | 64.9 | 241.3 | 3.72× |
| Share of fully correct task completions | 92.53% | 91.38% | −1.15 percentage points |

Recalculation using the elapsed times in the prepared dataset v1.1 refines technical throughput to 70.13 and 264.18 tasks/h and outcome throughput to 64.89 and 241.40 tasks/h. The growth ratios remain unchanged.

Across the sequence of configuration changes, the model build, access to model data, cache settings, and other engine parameters changed together. The entire increase cannot be attributed solely to Strata or to any individual mechanism within it. However, Strata's capabilities enabled me to investigate and implement a substantial part of these optimizations.

## 11. Why I measure more than tokens per second

I use three levels of productivity to evaluate the activity of my digital company:

| Level | What is measured |
|---|---|
| Technical (S/T) | Technically successful task completions per hour |
| Substantive (C/T) | Substantively correct task results per hour |
| Outcome (P/T) | Task results that are correct in substance and meet all formal requirements, per hour |

I also measure token intensity per useful result (R/P): the total recorded input and output tokens across all attempts, including unsuccessful ones, divided by the number of fully correct results.

Comparing two groups of model builds produced the following values:

| Model build | Tokens per fully correct result |
|---|---:|
| NVFP4 | 42,418 |
| UD-Q2_K_XL | 39,315 |
| Reduction in token intensity | 7.3% |

This is a comparison of observed configuration groups, not an isolated effect of quantization. Token intensity is not monetary cost: this experiment did not measure equipment, electricity, or the labor required to accept results.

As the owner of a digital company, I am most interested in outcome productivity. If a model generates more tokens but produces fewer correct results, that speedup does not serve my primary objective.

## 12. Which Strata capabilities matter most to me as a user

Based on these experiments, I identified several areas of particular practical value:

1. Control over expert-weight residency.
2. Flexible allocation of unified memory.
3. Different access modes for auxiliary model structures.
4. Reuse of AI employees' contexts.
5. Configurable parallel inference, prompt-processing optimization, and generation acceleration.
6. Telemetry that reveals the consequences of configuration changes.

A particularly interesting direction for me is estimating an appropriate memory allocation before loading a model.

I would like to specify a target concurrency level and estimate in advance how much memory will be required for base weights and all experts, the state of parallel requests, caches, and operational headroom. The estimate should distinguish RAM from SSD-backed storage and avoid counting shared memory regions twice.

Such a preflight memory-budget tool could significantly reduce the number of experiments required to select new models and configurations. This is a proposed improvement to the user workflow, not a claim that particular supporting mechanisms are absent from the current version of Strata.

## 13. Conclusion

My experience with Strata changed how I understand efficient local language-model operation. Initially, I wanted to fit the largest and most capable model into memory. Today, I aim to organize the entire compute stack as efficiently as possible.

On a single NVIDIA DGX Spark, without adding memory or purchasing additional hardware, I achieved a 3.72× increase in the outcome productivity of my digital company's experimental compute environment.

I do not claim these results are universal: they apply to the specific model, hardware, and task suite tested. The suite approximates a professional workload, and automated verdicts do not replace actual customer acceptance. Independent reproduction of every measurement requires the original configurations and evaluation materials, not all of which are currently available.

Nevertheless, I believe that the approach to measuring productivity and identifying sources of performance gains may be useful to other Strata users. I would be interested in discussing these results with the engine developers and with users facing similar challenges.

**We buy computing hardware not to host the largest possible language model or to generate the largest possible number of tokens. We buy it to produce the greatest possible volume of high-quality intellectual output.**

---

### Experimental data and references

- [GitHub — DGX Spark Inference Benchmarks](https://github.com/kdesyatkin-code/dgx-spark-inference-benchmarks).
- [Previously published Flash-Next experimental report (Russian)](https://github.com/kdesyatkin-code/dgx-spark-inference-benchmarks/blob/main/reports/flash-next/README_RU.md).
- [Previously published experimental data archive — Zenodo, DOI 10.5281/zenodo.24739671](https://doi.org/10.5281/zenodo.24739671).
- [Strata project repository](https://github.com/Niko1221/Strata) and [technical documentation](https://github.com/Niko1221/Strata/blob/main/docs/DETAILS.md).
- [Author's ORCID — 0009-0003-0223-5671](https://orcid.org/0009-0003-0223-5671).

The extended dataset for the configuration study (PDK-001, version 1.1, CC BY 4.0) has now been published within the Tokenomics of Digital Companies research program: DOI [10.5281/zenodo.24907705](https://doi.org/10.5281/zenodo.24907705) · [GitHub directory](https://github.com/kdesyatkin-code/dgx-spark-inference-benchmarks/tree/main/datasets/pdk-001) · release [`pdk-001-v1.1`](https://github.com/kdesyatkin-code/dgx-spark-inference-benchmarks/releases/tag/pdk-001-v1.1) · [experimental configuration table, §3](https://github.com/kdesyatkin-code/dgx-spark-inference-benchmarks/tree/main/datasets/pdk-001#3-experimental-configurations). Companion scientific article (preprint): DOI [10.5281/zenodo.24912498](https://doi.org/10.5281/zenodo.24912498).
