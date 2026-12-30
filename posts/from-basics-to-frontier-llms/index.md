---
title: "From Zero to Frontier: A Comprehensive Guide to LLMs"
description: "A structured 10-phase, 114-paper reading roadmap through LLMs—from Word2Vec and Transformers to RLVR, latent reasoning, and 2026 open frontier models."
pubDate: 2026-12-30
author: kingshuk-patra
tags:
  - llms
  - reading-list
  - deep-learning
  - transformers
  - reinforcement-learning
cover: cover.webp
coverAlt: Architectural blueprint illustrating the progression of LLMs from word vectors and attention grids to sparse Mixture-of-Experts and luminous frontier reasoning prisms
draft: false
---

Let's finish 2026 with the full story of large language models, from "what is a word vector?" to the open frontier models of this December. 114 reads, 10 phases, and only a moderate amount of crying over KV caches.

**The order is the point:** each paper comes after the main ideas it needs. Start at the top, keep going down, and little should ambush you.

*An opinionated selection, not a complete one. Last updated: 30 December 2026. Corrections welcome.*

---

## How to Use This

- **Short on time?** Read only the **[Core]** papers. There are 25, and they carry the main plot.
- **Going deep?** Read phases 1 to 10 in order. Phases 1-3 are the trunk that most of the rest grows from.
- **Jumping ahead?** Check the "Needs" line of a phase first.

## The Map

| Phase | Topic | Needs phases |
|---|---|---|
| 1 | Core Trunk: How an LLM Works | Nothing. Just curiosity. |
| 2 | Attention Efficiency & GPU Kernels | 1 |
| 3 | Post-Training, PEFT & RL Foundations | 1 |
| 4 | Inference, Quantization & Speculative Decoding | 1, 2 |
| 5 | Discrete Reasoning, Tools & RLVR | 1, 3 |
| 6 | Latent & Looped Reasoning | 2, 5 |
| 7 | Agentic Systems | 5 |
| 8 | Vision-Language & Multimodal | 1, 5 |
| 9 | Interpretability & Weight-Space Surgery | 1, 3 |
| 10 | Frontier Finale: 2024-2026 Open Models | 1, 2, 4, 5, 6, 8 |

---

## Reading Order

### Phase 1 - Core Trunk: How an LLM Works

*Text becomes vectors, vectors become attention, attention becomes a power bill.*

**Needs:** nothing

**Text to Transformer**

1. **Word2Vec** ([arXiv:1301.3781](https://arxiv.org/pdf/1301.3781.pdf), 2013) - Dense word vector spaces.
2. **BPE Subword Units** ([arXiv:1508.07909](https://arxiv.org/pdf/1508.07909.pdf), 2015) - Byte-Pair Encoding tokenization behind modern LLMs.
3. **Understanding LSTM Networks** ([Christopher Olah's blog](https://colah.github.io/posts/2015-08-Understanding-LSTMs/), 2015) - RNNs, LSTMs and GRUs in pictures. Meet gates that forget and overwrite here; they come back in DeltaNet.
4. **[Core]** **Attention Is All You Need** ([arXiv:1706.03762](https://arxiv.org/pdf/1706.03762.pdf), 2017) - The Transformer architecture.
5. **[Core]** **RoFormer / RoPE** ([arXiv:2104.09864](https://arxiv.org/pdf/2104.09864.pdf), 2021) - Rotary Positional Embeddings used in Qwen, Llama, Mistral.

**Scaling**

6. **Scaling Laws for Neural Language Models** ([arXiv:2001.08361](https://arxiv.org/pdf/2001.08361.pdf), 2020) - Power-law scaling with params, data, and compute.
7. **[Core]** **Chinchilla: Training Compute-Optimal LLMs** ([arXiv:2203.15556](https://arxiv.org/pdf/2203.15556.pdf), 2022) - Data-to-parameter ratio (~20 tokens/param).

**Sparse experts**

8. **Switch Transformers** ([arXiv:2101.03961](https://arxiv.org/pdf/2101.03961.pdf), 2021) - Top-1 expert routing and load balancing; where modern MoE gets simple.
9. **[Core]** **Mixtral of Experts** ([arXiv:2401.04088](https://arxiv.org/pdf/2401.04088.pdf), 2024) - Sparse Mixture-of-Experts (MoE) LLMs.
10. **[Core]** **DeepSeekMoE** ([arXiv:2401.06066](https://arxiv.org/pdf/2401.06066.pdf), 2024) - Fine-grained experts plus shared experts; the MoE recipe behind DeepSeek-V2/V3.

**Beyond attention**

11. **Mamba** ([arXiv:2312.00752](https://arxiv.org/pdf/2312.00752.pdf), 2023) - Selective State Space Models: linear-time recurrence, and the line of work Gated DeltaNet improves on.

### Phase 2 - Attention Efficiency & GPU Kernels

*The KV cache is the villain of this story. Meet the people fighting it.*

**Needs:** Phase 1

**Shrinking the KV cache**

12. **MQA: Fast Transformer Decoding** ([arXiv:1911.02150](https://arxiv.org/pdf/1911.02150.pdf), 2019) - Multi-Query Attention sharing K/V across heads (ancestor of GQA).
13. **[Core]** **GQA: Grouped-Query Attention** ([arXiv:2305.13245](https://arxiv.org/pdf/2305.13245.pdf), 2023) - Shrinks the KV cache by sharing K/V within groups of query heads, close to full multi-head quality.
14. **[Core]** **DeepSeek-V2 (MLA)** ([arXiv:2405.04434](https://arxiv.org/pdf/2405.04434.pdf), 2024) - Introduces Multi-head Latent Attention (low-rank KV cache compression).

**Kernels**

15. **[Core]** **FlashAttention (v1)** ([arXiv:2205.14135](https://arxiv.org/pdf/2205.14135.pdf), 2022) - IO-aware tiled exact attention in GPU SRAM (O(N) memory).
16. **FlashAttention-2** ([arXiv:2307.08691](https://arxiv.org/pdf/2307.08691.pdf), 2023) - Better thread-block/warp partitioning and higher FLOP utilization.
17. **FlashAttention-3** ([arXiv:2407.08608](https://arxiv.org/pdf/2407.08608.pdf), 2024) - Hopper warp specialization, async TMA, and FP8 exact attention.
18. **FlashAttention-4** ([arXiv:2603.05451](https://arxiv.org/pdf/2603.05451.pdf), Mar 2026) - Blackwell (B200/GB200) TMEM, asymmetric hardware scaling, and CuTe DSL.

**Multi-GPU context**

19. **Ring Attention** ([arXiv:2310.01889](https://arxiv.org/pdf/2310.01889.pdf), 2023) - Blockwise distributed attention overlapping communication and compute for million-token contexts.

**Linear-time recurrence**

20. **Gated DeltaNet** ([arXiv:2412.06464](https://arxiv.org/pdf/2412.06464.pdf), Dec 2024) - Linear-time gated delta rule recurrence (used in Qwen3.5 and Qwen4).
21. **DeltaProduct** ([arXiv:2502.10297](https://arxiv.org/pdf/2502.10297.pdf), Feb 2025) - Householder-product state tracking in linear RNNs (the GDP building block in Dory 2.0).

### Phase 3 - Post-Training, PEFT & RL Foundations

*Teaching the autocomplete some manners.*

**Needs:** Phase 1

**Parameter-efficient tuning**

22. **[Core]** **LoRA** ([arXiv:2106.09685](https://arxiv.org/pdf/2106.09685.pdf), 2021) - Low-Rank Adaptation of frozen pretrained weights.
23. **QLoRA** ([arXiv:2305.14314](https://arxiv.org/pdf/2305.14314.pdf), 2023) - NF4 4-bit quantization + LoRA fine-tuning on consumer GPUs.
24. **DoRA** ([arXiv:2402.09353](https://arxiv.org/pdf/2402.09353.pdf), 2024) - Weight-Decomposed LoRA (splits magnitude and direction).

**RL and alignment**

25. **GAE: Generalized Advantage Estimation** ([arXiv:1506.02438](https://arxiv.org/pdf/1506.02438.pdf), 2015) - The bias-variance dial for advantages; read before PPO.
26. **[Core]** **PPO** ([arXiv:1707.06347](https://arxiv.org/pdf/1707.06347.pdf), 2017) - Proximal Policy Optimization: the RL algorithm behind InstructGPT-style RLHF, and the parent of GRPO.
27. **[Core]** **InstructGPT (RLHF)** ([arXiv:2203.02155](https://arxiv.org/pdf/2203.02155.pdf), 2022) - SFT + Reward Model + PPO alignment pipeline.
28. **[Core]** **DPO: Direct Preference Optimization** ([arXiv:2305.18290](https://arxiv.org/pdf/2305.18290.pdf), 2023) - Preference alignment without a separate reward model.

**Optional retrieval track**

29. **Sentence-BERT** ([arXiv:1908.10084](https://arxiv.org/pdf/1908.10084.pdf), 2019) - Siamese dense sentence embeddings.
30. **RAG: Retrieval-Augmented Generation** ([arXiv:2005.11401](https://arxiv.org/pdf/2005.11401.pdf), 2020) - Grounding LLMs with external dense retrieval.
31. **Matryoshka Representation Learning** ([arXiv:2205.13147](https://arxiv.org/pdf/2205.13147.pdf), 2022) - Truncatable multi-resolution embeddings.
32. **E5 Text Embeddings** ([arXiv:2212.03533](https://arxiv.org/pdf/2212.03533.pdf), 2022) - Weakly-supervised contrastive text embeddings.

### Phase 4 - Inference, Quantization & Speculative Decoding

*Same model, fewer bits, more guessing.*

**Needs:** Phase 1, Phase 2

**Serving**

33. **[Core]** **vLLM / PagedAttention** ([arXiv:2309.06180](https://arxiv.org/pdf/2309.06180.pdf), 2023) - Virtual-memory paging for KV cache.

**Quantization**

34. **GPTQ** ([arXiv:2210.17323](https://arxiv.org/pdf/2210.17323.pdf), 2022) - Post-training 4-bit weight quantization via approximate Hessian.
35. **AWQ** ([arXiv:2306.00978](https://arxiv.org/pdf/2306.00978.pdf), 2023) - Activation-aware 4-bit weight quantization (protects salient channels).

**Speculative decoding**

36. **[Core]** **Speculative Decoding** ([arXiv:2211.17192](https://arxiv.org/pdf/2211.17192.pdf), 2022) - Draft-model acceleration with exact target distribution.
37. **SpecInfer** ([arXiv:2305.09781](https://arxiv.org/pdf/2305.09781.pdf), 2023) - Tree-based speculative inference and parallel tree verification.
38. **Medusa** ([arXiv:2401.10774](https://arxiv.org/pdf/2401.10774.pdf), 2024) - Multiple parallel decoding heads on a frozen backbone (no separate draft model).
39. **EAGLE** ([arXiv:2401.15077](https://arxiv.org/pdf/2401.15077.pdf), 2024) - Feature-level autoregressive speculative drafting.
40. **EAGLE-2** ([arXiv:2406.16858](https://arxiv.org/pdf/2406.16858.pdf), 2024) - Context-aware dynamic draft trees (+20-40% over EAGLE-1).
41. **EAGLE-3** ([arXiv:2503.01840](https://arxiv.org/pdf/2503.01840.pdf), 2025) - Direct token prediction with multi-layer feature fusion (up to 6.5x speedup).
42. **DFlash** ([arXiv:2602.06036](https://arxiv.org/pdf/2602.06036.pdf), ICML 2026) - Block-diffusion drafting: propose a whole block of tokens in one parallel pass.

### Phase 5 - Discrete Reasoning, Tools & RLVR

*"Let's think step by step", now with gradients.*

**Needs:** Phase 1, Phase 3

**Prompting to self-training**

43. **[Core]** **Chain-of-Thought Prompting** ([arXiv:2201.11903](https://arxiv.org/pdf/2201.11903.pdf), 2022) - Few-shot intermediate text reasoning.
44. **STaR** ([arXiv:2203.14465](https://arxiv.org/pdf/2203.14465.pdf), 2022) - Self-taught reasoning via rejection-sampling SFT + rationalization.

**Let Python do the math**

45. **Program of Thoughts (PoT)** ([arXiv:2211.12588](https://arxiv.org/pdf/2211.12588.pdf), 2022) - Disentangling reasoning from arithmetic via Python.
46. **ToRA** ([arXiv:2309.17452](https://arxiv.org/pdf/2309.17452.pdf), 2023) - Tool-Integrated Reasoning (interleaved CoT + Python/SymPy).

**Process supervision and preferences**

47. **Let's Verify Step by Step (PRM800K)** ([arXiv:2305.20050](https://arxiv.org/pdf/2305.20050.pdf), 2023) - Process supervision vs. outcome supervision for math reasoning.
48. **Iterative Reasoning Preference Optimization** ([arXiv:2404.19733](https://arxiv.org/pdf/2404.19733.pdf), 2024) - Iterative DPO + NLL over competing CoT paths.
49. **Step-DPO** ([arXiv:2406.18629](https://arxiv.org/pdf/2406.18629.pdf), 2024) - Step-wise preference optimization for long-chain math reasoning.

**Policy optimization**

50. **[Core]** **DeepSeekMath / GRPO** ([arXiv:2402.03300](https://arxiv.org/pdf/2402.03300.pdf), 2024) - Introduces critic-free Group Relative Policy Optimization.
51. **RLOO: Back to Basics (REINFORCE)** ([arXiv:2402.14740](https://arxiv.org/pdf/2402.14740.pdf), 2024) - Leave-One-Out REINFORCE: a simpler, critic-free method that beats PPO and DPO in its own experiments.
52. **VinePPO** ([arXiv:2410.01679](https://arxiv.org/pdf/2410.01679.pdf), 2024, ICML 2025) - Unbiased Monte Carlo credit assignment replacing noisy PPO value critics.
53. **REINFORCE++** ([arXiv:2501.03262](https://arxiv.org/pdf/2501.03262.pdf), 2025) - Critic-free policy optimization with Global Advantage Normalization.

**The R1 era**

54. **[Core]** **DeepSeek-R1** ([arXiv:2501.12948](https://arxiv.org/pdf/2501.12948.pdf), 2025) - Reasoning from RL with verifiable rewards (RLVR), then distilled into smaller models.
55. **Dr. GRPO (Understanding R1-Zero-Like Training)** ([arXiv:2503.20783](https://arxiv.org/pdf/2503.20783.pdf), 2025) - Fixes GRPO's length bias for unbiased R1-Zero training.
56. **DAPO** ([arXiv:2503.14476](https://arxiv.org/pdf/2503.14476.pdf), 2025) - Open-source RL at scale (Clip-Higher, Dynamic Sampling, Token-Level Loss).
57. **GRESO** ([arXiv:2506.02177](https://arxiv.org/pdf/2506.02177.pdf), 2025) - Skips uninformative prompts before rollout, for up to ~2x faster GRPO training.
58. **Qwen3 Technical Report** ([arXiv:2505.09388](https://arxiv.org/pdf/2505.09388.pdf), 2025) - 4-stage post-training, thinking fusion, strong-to-weak distillation.

**Does RL really add reasoning? (the debate)**

59. **[Core]** **Does RL Really Incentivize Reasoning Beyond the Base Model?** ([arXiv:2504.13837](https://arxiv.org/pdf/2504.13837.pdf), 2025) - Shows RLVR boosts pass@1 while base models match/beat it at large pass@k (e.g. pass@256).
60. **ProRL: Prolonged RL Expands Reasoning Boundaries** ([arXiv:2505.24864](https://arxiv.org/pdf/2505.24864.pdf), 2025) - Counterpoint showing long-horizon RL with KL control & ref resets expands beyond the base model.
61. **The Invisible Leash: Why RLVR May or May Not Escape Its Origin** ([arXiv:2507.14843](https://arxiv.org/pdf/2507.14843.pdf), 2025) - Analyzes support shrinkage and the token-vs-answer entropy paradox in RLVR.
62. **Pass@k Training for Balancing Exploration and Exploitation** ([arXiv:2508.10751](https://arxiv.org/pdf/2508.10751.pdf), 2025) - Optimizes pass@k directly via analytical advantages to preserve diversity.

**Small model, big reasoning**

63. **VibeThinker-3B** ([arXiv:2606.16140](https://arxiv.org/pdf/2606.16140.pdf), Jun 2026) - How far a 3B model can go on verifiable math and code: diverse SFT, GRPO-style RL on borderline-difficulty prompts, then self-distillation. Weaker on knowledge-heavy tasks, which is half the point.

### Phase 6 - Latent & Looped Reasoning

*Thinking without saying it out loud.*

**Needs:** Phase 2, Phase 5

**Hidden computation**

64. **Let's Think Dot by Dot** ([arXiv:2404.15758](https://arxiv.org/pdf/2404.15758.pdf), 2024) - Filler tokens (`"..."`) as parallel hidden compute.
65. **Hopping Too Late (Back-Patching)** ([arXiv:2406.12775](https://arxiv.org/pdf/2406.12775.pdf), 2024) - Diagnosing & patching hidden multi-hop reasoning across layers.

**Continuous CoT**

66. **Coconut** ([arXiv:2412.06769](https://arxiv.org/pdf/2412.06769.pdf), 2024) - Continuous latent-space Chain-of-Thought (`<bot>` / `<eot>`).
67. **CODI** ([arXiv:2502.21074](https://arxiv.org/pdf/2502.21074.pdf), 2025) - Compressing CoT into continuous space via self-distillation.
68. **Soft Thinking** ([arXiv:2505.15778](https://arxiv.org/pdf/2505.15778.pdf), 2025) - Training-free continuous concept tokens (probability-weighted embeddings).

**Looped models**

69. **Huginn / Recurrent Depth** ([arXiv:2502.05171](https://arxiv.org/pdf/2502.05171.pdf), 2025) - A recurrent-depth transformer: more compute per token without writing more tokens.
70. **Ouro: Scaling Latent Reasoning via Looped LMs** ([arXiv:2510.25741](https://arxiv.org/pdf/2510.25741.pdf), Oct 2025) - Pre-trained looped language models with weight-shared latent recurrence.
71. **One Model to Loop Them All (Elastic Latent Recurrence)** ([arXiv:2610.12582](https://arxiv.org/pdf/2610.12582.pdf), Oct 2026) - Elastic-depth training: one checkpoint, any loop count. The recipe behind both Dory models.
72. **Dory1.0-4B: A Looped Normalized-GPT** ([arXiv:2611.03998](https://arxiv.org/pdf/2611.03998.pdf), Nov 2026) - NVIDIA's first open looped model: nGPT backbone, sliding-window + full attention, elastic loop count, last-loop KV cache. (Gated DeltaProduct arrives in Dory 2.0.)

**Survey: tie it all together**

73. **Reasoning Beyond Language** ([arXiv:2505.16782](https://arxiv.org/pdf/2505.16782.pdf), 2025) - Comprehensive survey on latent CoT reasoning.

### Phase 7 - Agentic Systems

*Give it tools, memory and a GitHub issue. Stand back.*

**Needs:** Phase 5

**Acting and reflecting**

74. **[Core]** **ReAct** ([arXiv:2210.03629](https://arxiv.org/pdf/2210.03629.pdf), 2022) - Synergizing reasoning traces and environment actions.
75. **Toolformer** ([arXiv:2302.04761](https://arxiv.org/pdf/2302.04761.pdf), 2023) - Self-supervised tool-calling APIs.
76. **Reflexion** ([arXiv:2303.11366](https://arxiv.org/pdf/2303.11366.pdf), 2023) - Verbal reinforcement learning via self-reflection memory.
77. **Tree of Thoughts (ToT)** ([arXiv:2305.10601](https://arxiv.org/pdf/2305.10601.pdf), 2023) - Deliberate BFS/DFS search with backtracking over thoughts.

**Memory and skills**

78. **Generative Agents** ([arXiv:2304.03442](https://arxiv.org/pdf/2304.03442.pdf), 2023) - Memory stream + reflection + planning architecture.
79. **Voyager** ([arXiv:2305.16291](https://arxiv.org/pdf/2305.16291.pdf), 2023) - Lifelong embodied agent with an executable skill library.
80. **MemGPT** ([arXiv:2310.08560](https://arxiv.org/pdf/2310.08560.pdf), 2023) - OS-style tiered memory management for long-horizon agents.

**Teams and code**

81. **AutoGen** ([arXiv:2308.08155](https://arxiv.org/pdf/2308.08155.pdf), 2023) - Multi-agent conversation & orchestration framework.
82. **[Core]** **SWE-bench** ([arXiv:2310.06770](https://arxiv.org/pdf/2310.06770.pdf), 2023) - Real-world GitHub issue resolution benchmark for coding agents.
83. **SWE-agent** ([arXiv:2405.15793](https://arxiv.org/pdf/2405.15793.pdf), 2024) - Agent-Computer Interface (ACI) design for software engineering agents.

### Phase 8 - Vision-Language & Multimodal

*The model gets eyes.*

**Needs:** Phase 1, Phase 5

**Encoders**

84. **CLIP** ([arXiv:2103.00020](https://arxiv.org/pdf/2103.00020.pdf), 2021) - Contrastive image-text pretraining.
85. **SigLIP** ([arXiv:2303.15343](https://arxiv.org/pdf/2303.15343.pdf), 2023) - Pairwise sigmoid loss for better vision-language scaling.

**VLMs**

86. **[Core]** **LLaVA** ([arXiv:2304.08485](https://arxiv.org/pdf/2304.08485.pdf), 2023) - Visual instruction tuning connecting vision encoders to LLMs.
87. **InternVL** ([arXiv:2312.14238](https://arxiv.org/pdf/2312.14238.pdf), 2023) - Scaling vision foundation models to match LLM scale.
88. **Qwen2.5-VL** ([arXiv:2502.13923](https://arxiv.org/pdf/2502.13923.pdf), 2025) - Native dynamic resolution, video time encoding, localization & OCR.
89. **InternVL 3.5** ([arXiv:2508.18265](https://arxiv.org/pdf/2508.18265.pdf), 2025) - Native multimodal pretraining & Cascade RL.

### Phase 9 - Interpretability & Weight-Space Surgery

*Open the black box, then poke it.*

**Needs:** Phase 1, Phase 3

**Looking inside**

90. **[Core]** **In-Context Learning & Induction Heads** ([arXiv:2209.11895](https://arxiv.org/pdf/2209.11895.pdf), 2022) - Evidence that induction heads drive much of in-context learning.
91. **Sparse Autoencoders (SAEs)** ([arXiv:2309.08600](https://arxiv.org/pdf/2309.08600.pdf), 2023) - Decomposing polysemantic neurons into interpretable features.

**Editing facts**

92. **ROME: Rank-One Model Editing** ([arXiv:2202.05262](https://arxiv.org/pdf/2202.05262.pdf), 2022) - Locate and edit factual associations directly inside MLP weights.
93. **MEMIT: Mass-Editing Memory** ([arXiv:2210.07229](https://arxiv.org/pdf/2210.07229.pdf), 2022) - Scale weight-space editing to thousands of facts simultaneously.

**Merging models**

94. **Editing Models with Task Arithmetic** ([arXiv:2212.04089](https://arxiv.org/pdf/2212.04089.pdf), 2022) - Task vectors (ft - base) for weight addition, negation, and analogies.
95. **TIES-Merging** ([arXiv:2306.01708](https://arxiv.org/pdf/2306.01708.pdf), 2023) - Trim, Elect sign, and Disjoint Merge to resolve multi-model parameter interference.
96. **DARE (Language Models are Super Mario)** ([arXiv:2311.03099](https://arxiv.org/pdf/2311.03099.pdf), 2023) - Randomly drop 90-99% of delta weights and rescale for clean merging.
97. **Evolutionary Model Merging (Sakana AI)** ([arXiv:2403.13187](https://arxiv.org/pdf/2403.13187.pdf), 2024) - Automatically evolve parameter-space and data-flow-space merging recipes.

**Steering**

98. **Activation Addition (ActAdd)** ([arXiv:2308.10248](https://arxiv.org/pdf/2308.10248.pdf), 2023) - Inference-time residual-stream steering vectors without retraining.
99. **Representation Engineering (RepE)** ([arXiv:2310.01405](https://arxiv.org/pdf/2310.01405.pdf), 2023) - Top-down monitoring and control of concept subspaces (honesty, harmlessness).
100. **Refusal in LMs Is Mediated by a Single Direction** ([arXiv:2406.11717](https://arxiv.org/pdf/2406.11717.pdf), 2024) - Finds that one direction largely controls refusal in the chat models tested, which shows how brittle safety fine-tuning can be.

### Phase 10 - Frontier Finale: 2024-2026 Open Models

*Everything above, one tech report at a time.*

**Needs:** Phase 1, Phase 2, Phase 4, Phase 5, Phase 6, Phase 8

**Rethinking the residual stream**

101. **Hyper-Connections** ([arXiv:2409.19606](https://arxiv.org/pdf/2409.19606.pdf), 2024, ICLR 2025) - The original: replaces the single residual stream with several, mixed by learned weights.
102. **mHC: Manifold-Constrained Hyper-Connections** ([arXiv:2512.24880](https://arxiv.org/pdf/2512.24880.pdf), Dec 2025) - Multi-stream residual mixing on doubly-stochastic manifolds.
103. **Deep Delta Learning** ([arXiv:2601.00417](https://arxiv.org/pdf/2601.00417.pdf), Jan 2026) - The delta rule turned vertical: each layer can erase and rewrite part of the residual stream, not only add to it.
104. **Gated Delta Hyper-Connections** ([arXiv:2612.29156](https://arxiv.org/pdf/2612.29156.pdf), Dec 2026) - Combines the two ideas above: multi-stream residuals with decay and targeted erasure across depth.

**DeepSeek line**

105. **[Core]** **DeepSeek-V3 Technical Report** ([arXiv:2412.19437](https://arxiv.org/pdf/2412.19437.pdf), Dec 2024) - 671B/37B MoE, Multi-head Latent Attention (MLA), aux-loss-free load balancing, MTP.
106. **Native Sparse Attention (NSA)** ([arXiv:2502.11089](https://arxiv.org/pdf/2502.11089.pdf), Feb 2025) - Hardware-aligned natively trainable sparse attention.
107. **DeepSeek-V3.2** ([arXiv:2512.02556](https://arxiv.org/pdf/2512.02556.pdf), Dec 2025) - DeepSeek Sparse Attention (DSA) + large-scale agentic synthesis.
108. **Engram: Conditional Memory via Scalable Lookup** ([arXiv:2601.07372](https://arxiv.org/pdf/2601.07372.pdf), Jan 2026) - O(1) static memory lookup axis alongside MoE compute.
109. **[Core]** **DeepSeek-V4** ([arXiv:2606.19348](https://arxiv.org/pdf/2606.19348.pdf), Jun 2026) - Highly efficient million-token context intelligence.
110. **DeepSeek-V4.1-Flash** ([arXiv:2609.19969](https://arxiv.org/pdf/2609.19969.pdf), Sep 2026) - Pushing the limits of KV cache compression & SWA Bounded Replay.

**NVIDIA and Qwen**

111. **Nemotron 3.5 Super & Lightning** ([arXiv:2610.38095](https://arxiv.org/pdf/2610.38095.pdf), Oct 2026) - NVIDIA's open hybrid Mamba-Transformer MoEs for agentic AI.
112. **Dory 2.0 4B: A Looped Language Model That Teaches Itself** ([NVIDIA blog](https://research.nvidia.com/labs/nemotron/dory2.0/), Dec 2026) - Hybrid Gated DeltaProduct + attention, 1-4 loops chosen per request, with deeper loops distilling into shallower ones.
113. **[Core]** **Qwen4 Technical Report** ([QwenLM/Qwen4 PDF](https://github.com/QwenLM/Qwen4/raw/main/tech_report.pdf), Dec 2026) - Hybrid Gated DeltaNet + Qwen Sparse Attention (QSA) MoE + Per-Layer N-gram Embeddings (PLE), 1M context.
114. **Qwen4-35B-A3B on One H100** ([arXiv:2612.17856](https://arxiv.org/pdf/2612.17856.pdf), Dec 2026) - Deployment-centric architectural & serving analysis.

---

If you made it to the end: congratulations, three new papers came out while you were reading this line.
