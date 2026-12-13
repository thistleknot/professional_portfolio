---
title: "MiniMind-3 (16M): From-Scratch Reasoning LLM & DAPO RL"
date: 2026-12-13
external_link: "https://huggingface.co/LaferriereJC/minimind3-16m-v10-bal-rc-r10"
summary: "From-scratch 16.96M-parameter causal reasoning model scaled via Net2Net (4M -> 16M) over 419.9M tokens, trained with 50/50 class-balanced SFT + 10 rounds of DAPO RL (+5.5 pp on balanced ReadingComp, 0 false positives) and parity-verified Rust inference."
tags:
  - sota
  - nlp
  - reasoning-models
  - reinforcement-learning
  - pytorch
  - rust
---

## MiniMind-3 (`16M v10`): From-Scratch Reasoning LLM & DAPO RL

End-to-end from-scratch small reasoning language model (`16,963,200` parameters, `4L / d=400 / 4H / 2KV / n_loops=4`, custom `1,000`-token vocabulary) designed to isolate and measure genuine reasoning signal under strict class-balanced evaluation rather than surface formatting.

![16M v10 Loss & Eval Curves](featured.png)

### Key Results (`rp=1.0`, `seed=42`)

- **Net2Net `4M -> 16M` Scaling (`25 TPP` CPT, `419.92M` tokens):** Reduced validation next-token loss from `2.2341` (`4M`) to **`1.2526`** (`16M`, [`minimind3-16m-v10-cpt`](https://huggingface.co/LaferriereJC/minimind3-16m-v10-cpt)).
- **DAPO RL Lift on Reading Comprehension ([`minimind3-16m-v10-bal-rc-r10`](https://huggingface.co/LaferriereJC/minimind3-16m-v10-bal-rc-r10)):** `10` rounds of online DAPO RL (`K=8`, `50` prompts/round) lifted `50/50` class-balanced `ReadingComp` (`N=200`) from **`43/200 (21.5%)` SFT -> `54/200 (27.0%)` HF / `53/200 (26.5%)` Rust** (`+5.5 pp`, `0` deterministic false positives, unlocking extractive span answers `0/50 -> 2/50`).
- **Instruction Format Probing ([`minimind3-16m-v10-bal-inst-sft`](https://huggingface.co/LaferriereJC/minimind3-16m-v10-bal-inst-sft)):** Teacher-forced hidden-state probes hit **`1.0000 ± 0.0000`** 5-fold accuracy (`0.9415` median-centred balanced accuracy) on JSON-vs-bullet format discrimination (`0/200` generative IFEval at `16M`).
- **Rust / CUDA Inference Parity:** Custom `minimind_decode` Rust decoder matches Hugging Face `model.generate` token-for-token (`215–227 tok/s` at `0.266 GiB` VRAM on `16M`).

### Sampled Passing `16M` `R10` Generations (`--backend rust`, `rp=1.0`, `seed=42`)

**1. Extractive Span (`squad_tr_56f976e69e9bad19000a095e`)**

```text
Context: Most of the residents are Marshallese, who are of Micronesian origin and migrated from Asia several thousand years ago. A minority of Marshallese have some recent Asian ancestry, mainly Japanese...
Question: What recent Asian ancestry do some Marshall Island residents have?
```
```diff
+ -> Identify the recent Asian ancestry.
Marshall Island is a minority of Marshallese, whose population is 100 years ago; it is the capital, mainly Japanese.</think>
Japanese
```
`[Gold Answer]: Japanese`

**2. Negative Boolean (`boolq_tr_4992`)**

```text
Context: Parts of the film were shot in Brownsville, Oregon, which stood in for the fictional town of Castle Rock...
Question: was stand by me based on a true story? Answer Yes or No.
```
```diff
+ -> Determine whether stand by me based on a true story.
Parts of the film were shot in Brownsville, Oregon, which stood in for the fictional town of Castle Rock.</think>
No
```
`[Gold Answer]: No`

### Artifacts & Links

- **CPT Base:** [`LaferriereJC/minimind3-16m-v10-cpt`](https://huggingface.co/LaferriereJC/minimind3-16m-v10-cpt)
- **Best ReadingComp (`R10`):** [`LaferriereJC/minimind3-16m-v10-bal-rc-r10`](https://huggingface.co/LaferriereJC/minimind3-16m-v10-bal-rc-r10)
- **Balanced Instruction (`1`-ep SFT):** [`LaferriereJC/minimind3-16m-v10-bal-inst-sft`](https://huggingface.co/LaferriereJC/minimind3-16m-v10-bal-inst-sft)
- **4M Orthogonal `(RL - SFT)` Merge Lineage:** [`LaferriereJC/minimind3-4m-v10-merged`](https://huggingface.co/LaferriereJC/minimind3-4m-v10-merged)
