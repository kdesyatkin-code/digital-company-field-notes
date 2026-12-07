*Series: “What My Digital Company Experiments Have Taught Me” — Issue 1*  
*Русская редакция: [Как исследования изменили мой подход к выбору языковой модели](01-model-choice-ru.md)*

# How Research Changed My Approach to Choosing a Language Model

### How I chose a model before the experiments

When I purchased my DGX Spark, I was new to running local language models. I selected models according to three criteria that seemed perfectly reasonable to me:

1. The more parameters a model has, the smarter it is.
2. The higher the bit precision of the quantization, the better the quality of the result.
3. The model should be as large as possible while still fitting into the 128 GB of memory available on my DGX Spark.

And, of course, I wanted to use the latest model available.

Guided by these criteria, I tried to get the most intellectual capability out of the hardware I had purchased.

**As the experiments showed, I had my priorities wrong.**

### What the research showed

Across 16 main experimental runs (15 completed and one interrupted) on the same hardware, I obtained the following results:

- The number of correctly completed tasks increased from 64.9 to 241.3 per hour — a 3.72-fold increase.
- A more compact model build offered a 3.43–4.05× speedup across three tightly matched pairs of configurations with the same computational setup. The observed proportions of fully correct results were 93.7% (NVFP4) and 93.3% (Q2); I draw no statistical conclusions from these proportions.
- Keeping all of the model's experts resident in memory had a substantial impact on performance. In the baseline configuration, nearly one tenth of the expert slots did not fit in memory, and the median amount of data read from storage during response generation was hundreds of megabytes per request. After switching to a more compact build, all 24,576 expert slots fit into 42.87 GiB of memory, and the engine effectively stopped accessing storage for expert weights during generation (median reads of 0.2–0.3 MB per request, with zero swapping). Together with the choice of a more compact model build, this step yielded an approximately 1.8-fold increase in technical throughput (70.1 → 129.0 completed tasks per hour).
- Moving from one to eight compute channels increased aggregate throughput by 64.8%.
- The median speedup when repeating tasks after warm-up was 17.6%.

These results come from different experimental comparisons and therefore cannot simply be combined or multiplied. Taken together, however, they suggest a fundamentally different approach to model selection.

### How I choose a model after the experiments

My criteria are now ordered as follows:

| Priority | Criterion | What I look at |
|---:|---|---|
| 1 | Inference engine | Can the model run efficiently on a high-performance inference engine? For example, in a published comparison using the same hardware and model, Strata completed the benchmark 1.46 times as fast as Ollama (260.5 s versus 381.1 s in total across 15 tasks). |
| 2 | Parallel operation | How many parallel compute channels can the model-and-engine combination support efficiently? In my case, eight. It is important not to confuse the number of channels with workforce size: channels are a technical resource, and a workforce of any size can share the same channels. |
| 3 | Baseline memory footprint | How much memory does the model occupy after loading? |
| 4 | Expert residency | How much additional memory is needed to keep 100% of the model's experts resident? |
| 5 | Knowledge reuse | How much memory remains for storing and reusing contexts when operating with eight channels? |
| 6 | Memory headroom | Will enough free memory remain for stable operation as the workload changes? |
| 7 | Additional optimizations | What other acceleration mechanisms does this configuration support? At this point, it's seasoning to taste. |
| 8 | Model specifications and novelty | Only now do I consider parameter count, quantization precision, architecture, and release date. |

### Memory as a scarce economic resource

Whereas I previously viewed memory primarily as space for storing a model, I now regard it as a scarce economic resource that must be allocated rationally among several consumers.

**Model memory + additional expert memory + contexts for eight channels + reuse cache + working buffers + headroom ≤ available device memory.**

Shared memory regions must not be counted twice.

I no longer regard filling all available memory with model weights as an advantage. On the contrary, doing so can deprive a digital company of substantial opportunities for improving performance.

### A practical example: the configuration that delivered high output

One of the most successful combinations in my experiments was configuration No. 15 — the leader among the tested configurations in both technical throughput (264.1 completed tasks per hour) and outcome productivity (241.3 correctly completed tasks per hour).

| Component | Selected configuration |
|---|---|
| Hardware | NVIDIA DGX Spark, 128 GB of unified memory |
| Inference engine | Strata |
| Language model | Qwen3.8-Flash-Next |
| Quantization | Unsloth UD-Q2_K_XL |
| Parallel operation | 8 channels |
| Expert residency | 100% in memory (all 24,576 expert slots, 42.87 GiB) |
| Maximum context | 262,144 tokens |
| Context reuse cache | 26 GiB |
| Attention cache (KV cache) quantization | INT8 |
| Multi-token prediction (MTP) | Enabled |

Notably, under my original criteria, a model with 2-bit quantization would hardly have been a leading candidate.

Yet it was precisely the combination of a compact model, a high-performance inference engine, rational memory allocation, and parallel operation that delivered the substantial productivity gain.

The experimental configuration had limited memory headroom, and some of the mechanisms behind its advantage are still under investigation. I therefore regard it as an example of high performance rather than a fully optimized configuration for every operating condition.

### How I now evaluate performance

My approach has changed not only in how I select models, but also in how I evaluate their performance.

In my research, I consider three levels of intellectual output:

| Level | Productivity | Token intensity |
|---|---|---|
| Technical | Completed tasks per hour | Tokens per completed task |
| Substantive | Substantively correct answers per hour | Tokens per substantively correct answer |
| Outcome | Correctly completed tasks per hour | Tokens per correct result |

For the owner of a digital company, the third level is of greatest interest because it characterizes the production of useful intellectual output.

For example, when comparing two quantization variants, the token cost of obtaining one correct result fell from 42,418 to 39,315 tokens — a reduction of 7.3%.

### What was achieved

Without replacing the hardware, increasing memory capacity, or purchasing an additional compute node:

| Metric | Result |
|---|---:|
| Correctly completed tasks per hour | 64.9 → 241.3 |
| Increase in outcome productivity | 3.72× |
| Technical throughput of configuration No. 15 | 264.1 tasks per hour |
| Reduction in token intensity when comparing quantization variants | 7.3% |
| Aggregate throughput gain from one to eight channels | 64.8% |
| Additional median warm-up effect | 17.6% |

In essence, by choosing the model, the inference engine, and the way computation is organized, I was able to increase the outcome productivity of my digital company's experimental computing environment by a factor of 3.72 without additional hardware investment.

### An invitation to compare approaches in practice

I do not claim that this approach is universally applicable. All the figures were obtained on a single NVIDIA DGX Spark node, using one deterministic benchmark suite of 29 tasks and one version of the inference engine. The research is ongoing, and the results are subject to specific conditions of applicability.

However, if you want to select a genuinely productive language model for your own hardware, I suggest comparing the two approaches: the one I followed before the experiments and the one I arrived at afterward.

Compare not only token generation speed, but also the quality of the intellectual output, the number of correctly completed tasks per unit of time, and the token intensity of a correct result.

Perhaps your choice of model will change as substantially as mine did.

**We buy computing hardware not to host the largest possible language model or to generate the largest possible number of tokens, but to produce the greatest possible volume of high-quality intellectual output.**

---

### Data and research

Published experimental series (comparisons of the Strata and Ollama inference engines on NVIDIA DGX Spark, 30 trials of Qwen3.8-Flash-Next UD-Q2_K_XL; data, protocols, and hashes):

- Repository: [kdesyatkin-code/dgx-spark-inference-benchmarks](https://github.com/kdesyatkin-code/dgx-spark-inference-benchmarks)
- Flash-Next series report: [reports/flash-next](https://github.com/kdesyatkin-code/dgx-spark-inference-benchmarks/blob/main/reports/flash-next/README_RU.md)
- Data archive with DOI: [10.5281/zenodo.24739671](https://doi.org/10.5281/zenodo.24739671) (CC BY 4.0)
- Author: ORCID [0009-0003-0223-5671](https://orcid.org/0009-0003-0223-5671)

- Scientific article (preprint), English and Russian editions, one DOI: [10.5281/zenodo.24912498](https://doi.org/10.5281/zenodo.24912498) ([article description](../research/tokenomics-digital-companies.md))
- Configuration study dataset PDK-001, version 1.1 (CC BY 4.0): DOI [10.5281/zenodo.24907705](https://doi.org/10.5281/zenodo.24907705) · [GitHub directory](https://github.com/kdesyatkin-code/dgx-spark-inference-benchmarks/tree/main/datasets/pdk-001) · release [`pdk-001-v1.1`](https://github.com/kdesyatkin-code/dgx-spark-inference-benchmarks/releases/tag/pdk-001-v1.1)

The figures from the PDK configuration research program (a matrix of 16 main experimental runs, three-level productivity metrics, and a benchmark suite of 29 tasks) are the result of internal research conducted by the research department. Its findings and data will be released in separate public packages as publication decisions are made.
