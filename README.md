# Manrique

AI engineer. I make large models run fast on small hardware, train small models that companies pay for, and open models
up to see how they work. My lab is two NVIDIA DGX Sparks (GB10) linked at 200 Gb/s. By day I do data science on
financial and on-chain data. I built [Hashdive](https://www.hashdive.com), a Polymarket analytics platform, as a solo
founder and sold it to Unusual Whales.

When I call a speedup exact, the repo has the check: the same perplexity, or output identical bit for bit. When I get
something wrong, the correction goes at the top of the README.

[X / Twitter: @hashd1ve](https://x.com/hashd1ve)

## Large models on DGX Spark

| | Result |
| --- | --- |
| **[Qwen4-35B-A3B](https://github.com/hashd1ve/qwen4-35b-a3b-dgx-spark)** · 2 Sparks | **82 → 112 tok/s** on code against stock vLLM with the FP8 checkpoint; 303–314 with 8 requests, 1M context. Measured GEMM plans, an RDMA all-reduce and NVFP4 experts |
| **[Inkling 2 Mini](https://github.com/hashd1ve/inkling-2-mini-2x-dgx-spark)** · 2 Sparks | **84.7 → 101.1 tok/s** on agent steps (54.1 on one Spark) from three exact patches. Perplexity unchanged |
| **[DeepSeek-V4.1-Flash](https://github.com/hashd1ve/deepseek-v4.1-flash-2x-dgx-spark)** · 2 Sparks | 1M context and 4 streams, with the engine fixes that long agent sessions needed |
| **[Qwen3.8-Flash-Next](https://github.com/hashd1ve/qwen38-flash-next-one-dgx-spark)** · 1 Spark | A **126.0 GiB checkpoint on a 121.63 GiB machine**, across its full 262k context |
| **[Apodex-1.1-mini](https://github.com/hashd1ve/apodex-1.1-mini-one-dgx-spark)** · 1 Spark | **+33% on code, +43% on prose** from one quantised tensor and one flag, found by counting the bytes a decode step reads |

## Merged upstream

- **SGLang** · [#37068](https://github.com/sgl-project/sglang/pull/37068), a file-backed embedding table for
  unified-memory devices (what makes Qwen3.8-Flash-Next fit above), and
  [#56043](https://github.com/sgl-project/sglang/pull/56043), dummy FP8 loading without the 3× memory peak.
- **Hugging Face Transformers** · [#52109](https://github.com/huggingface/transformers/pull/52109), a crash fix for
  bf16 MoE generation on GPUs without a native `grouped_mm` kernel.
- **TensorFold** ·
  [5 PRs](https://github.com/bertholomus/TensorFold/pulls?q=is%3Apr+author%3Ahashd1ve+is%3Amerged) to its DeepSeek-V4.1
  engine (shared prefixes keep their state, prompts with images resume from cache, long prompts no longer stall other
  sessions) and an Inkling 2 fix that landed in main through [#6296](https://github.com/ashhart/TensorFold/pull/6296).
- **edgartools** (SEC EDGAR) ·
  [4 PRs](https://github.com/dgunning/edgartools/pulls?q=is%3Apr+author%3Ahashd1ve+is%3Amerged): 13F holdings, fund
  series and BDC names.
- **Google DeepMind's formal-conjectures** ·
  [#8344](https://github.com/google-deepmind/formal-conjectures/pull/8344), a Lean disproof of a graph theory conjecture
  whose counterexample was already known.

## Research

- **[rosetta-rotation](https://hashd1ve.github.io/rosetta-rotation/)** · one rotation lets three small language models
  read each other's internal keys. An interactive follow-up to Hazy Research's Plato's Key.
- **[latent-relay](https://github.com/hashd1ve/latent-relay)** · an 8B model answers two-hop questions from the internal
  states of a 1.7B that gets them wrong. Includes three ideas that did not work.
- **[nanogpt-experiments](https://github.com/hashd1ve/nanogpt-experiments)** · grokking with Muon, and how world models
  form during training, with controls.
- **[wowii-palomar](https://github.com/hashd1ve/wowii-palomar)** · results on four conjectures of the program
  Graffiti.pc, found and written with Claude and checked by Lean.

## Products and tools

- **Document anonymiser** (closed source, sold to companies) · small multilingual encoders fine-tuned on synthetic data,
  running in the browser on a WebGPU runtime I wrote, so documents never leave the machine.
- **[agent-charts](https://github.com/hashd1ve/agent-charts)** · inline charts for coding agents in the terminal.
- **[spark-control](https://github.com/hashd1ve/spark-control)** · a one-file monitor for the DGX Spark.
- **[openrouter-pulse](https://github.com/hashd1ve/openrouter-pulse)** · what the LLM market is doing, from OpenRouter's
  public data.
