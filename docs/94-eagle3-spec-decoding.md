# 94 — EAGLE-3: Speculative Decoding via Training-Time Test

**Paper.** Yuhui Li, Fangyun Wei, Chao Zhang, Hongyang Zhang — *EAGLE-3: Scaling up Inference Acceleration of Large Language Models via Training-Time Test* — Peking University, Microsoft Research, University of Waterloo, Vector Institute — arXiv:2503.01840 — 2025 (accepted NeurIPS 2025).

**One-line definition.** EAGLE-3 is **lossless speculative decoding** in which a small single-layer draft transformer consumes fused low-/mid-/high-layer hidden states from the frozen target model and is trained with **Training-Time Test (TTT)**: the feature-prediction loss is removed so the draft head learns direct next-token objectives while simulated multi-step rollouts (with draft attention masks matching inference) keep training aligned with the acceptance dynamics at decode time — achieving up to 6.47× speedup on code tasks and 4.12× mean over five benchmarks on LLaMA 3.3 70B.

## Why This Paper Matters

Autoregressive LLM inference is a sequential bottleneck: one full forward pass per token generated. For a 70B model generating 1,000 tokens, that is 1,000 sequential forward passes — each touching all 70 billion parameters. Speculative decoding is the primary technique for breaking this bottleneck without changing the model's output distribution: use a small, fast "draft" model to propose multiple tokens, then verify all of them in a single parallel forward pass of the large target model. Accept the longest prefix that matches the target's distribution; reject and resample from the point of divergence.

EAGLE-3 represents the state of the art in draft model design for speculative decoding. The EAGLE lineage (EAGLE → EAGLE-2 → EAGLE-3) has progressively addressed the core challenge: how to train a draft model that produces token sequences the target model is likely to accept. The key insight of EAGLE-3 is that the training objective must match the inference dynamics — the draft model must learn to condition on its own (potentially imperfect) previous outputs, exactly as it will at inference time. Prior versions used a feature-prediction loss that over-constrained the draft and caused a scaling failure: more training data did not improve acceptance rates. EAGLE-3 fixes this by removing the feature-prediction loss and introducing TTT, enabling the draft to benefit from larger training corpora (~8× more data than EAGLE-1/2).

For self-hosted and open-weight deployments (vLLM, SGLang, llama.cpp), EAGLE-3 is a deployable acceleration module — not a research prototype. The paper reports both single-stream speedup (up to 6.47×) and batched throughput (1.38× at batch 64 on SGLang), establishing that speculative decoding remains beneficial under production loads where earlier methods degraded.

## Problem It Solves

**The autoregressive bottleneck.** Decode is sequential — each token depends on all previous tokens — so the target model must run once per token. For long generations (code, reasoning, creative writing), this dominates latency. Speculative decoding parallelizes verification: the target model processes all draft tokens in one batched forward pass.

**Prior EAGLE limitations: feature prediction loss.** EAGLE-1/2 used a dual loss: L_token (standard next-token cross-entropy) + L_fea (MSE between predicted and actual top-layer hidden states). The feature loss over-constrained the draft — forcing it to match hidden states that encode primarily the immediate next token, making multi-step drafting ill-posed. The authors show that with more training data, EAGLE-2's speedup curve is **flat** — a scaling failure. More data does not help because the feature prediction objective is a bottleneck.

**Prior EAGLE limitations: top-layer-only features.** EAGLE-1/2 used only the target model's final-layer hidden states as draft input. But the final layer primarily encodes the immediate next token — useful for step 1 of drafting, nearly useless for step 5. EAGLE-3 fuses low, middle, and high layer features, giving the draft richer representations for multi-step prediction.

**Training-inference mismatch.** At training time, the draft always conditions on ground-truth hidden states from the target model. At inference time, after step 1 of drafting, the draft must condition on its own prior outputs — potentially erroneous tokens with no corresponding target hidden states. This mismatch causes error accumulation: a small error at step 1 compounds across steps 2, 3, ..., causing the entire draft chain to be rejected. TTT fixes this by simulating the inference-time self-conditioning during training.

## Core Idea

EAGLE-3 trains a **single-layer Transformer decoder** as the draft model. It receives:
1. **Fused multi-layer features g_t** — low, middle, and high target model hidden states concatenated and projected to the draft dimension.
2. **Previous draft outputs** — for steps beyond the first, the draft's own token embeddings and hidden states from prior steps (simulating self-conditioning).

The draft model outputs token logits through the **target model's frozen LM head** — the same output projection used by the target. This ensures the draft's token distribution space is aligned with the target's.

**TTT (Training-Time Test):** During training, after a "normal" forward pass with ground-truth context, the draft simulates a multi-step decode: it generates a token, feeds that token's embedding (plus its own prior hidden state) as input for the next step, and is trained to predict the actual next token in the sequence. Custom causal attention masks (Figure 6 of the paper) ensure the draft at step k can attend to ground-truth tokens and its own prior draft steps, but not to future ground-truth tokens. This exactly matches the inference-time attention pattern.

**Tree decoding:** EAGLE-3 inherits EAGLE-2's tree-structured draft: instead of a single chain of draft tokens, the draft proposes multiple candidates at each position (branching based on top-k probabilities), forming a tree. The target model verifies the entire tree in one parallel pass, and the longest accepted path is kept. Tree depth increases from 6 (EAGLE-2) to 8 (EAGLE-3) at the same node budget because acceptance rates are higher — more draft tokens are accepted, so deeper trees are worth exploring.

## Mechanism (Step by Step)

### (a) Draft Head Architecture

**Input: Multi-layer feature fusion.**

For each position t in the verified prefix, extract hidden states from three target model layer groups:
- **Low layers** (e.g., layers 1–8): Encode syntactic and shallow semantic features.
- **Middle layers** (e.g., layers 9–16): Encode intermediate semantic and factual features.
- **High layers** (e.g., layers 17–32): Encode task-specific and next-token features.

Concatenate → FC projection → k-dimensional fused feature vector g_t. This is richer than EAGLE-2's top-layer-only input because low and middle layers capture features useful for long-range drafting (syntactic constraints, topic consistency) that the final layer's next-token focus loses.

**Draft Transformer:** One decoder layer (self-attention + feed-forward). Small — for a 70B target, the draft might be ~100M parameters, adding negligible memory overhead.

**Output:** The draft's hidden state is projected through the **target model's frozen LM head** (the final linear layer + softmax that maps hidden states to token probabilities). This ensures the draft's output logits are in the same space as the target's, making acceptance probability computation direct.

### (b) Training-Time Test (TTT)

TTT is EAGLE-3's core innovation — a training procedure that matches inference dynamics.

**Standard training (what EAGLE-1/2 did):** For each position t in a training sequence, the draft receives g_t (fused target features at position t), produces logits, and is trained to predict the **actual next token** at position t+1. This only trains single-step drafting — the draft never sees its own outputs as input.

**TTT training (what EAGLE-3 does):** After the standard forward pass, the draft enters a simulated decode loop:
1. The draft produces a token distribution at position t; sample a token t̂₁.
2. For position t+1, construct the draft input: embed(t̂₁) + the draft's own prior hidden state a₁ (no target features g_{t+1} available — we haven't run the target on position t+1 yet).
3. Train the draft to predict the actual token at position t+2.
4. Repeat for up to M draft steps.

**Custom attention masks (Figure 6):** At draft step k, the draft can attend to:
- All ground-truth positions (the verified prefix): full bidirectional or causal attention as appropriate.
- Its own prior draft steps (1 through k−1): causal attention — draft step k can see steps 1..k−1 but not k+1..M.
- NOT future ground-truth tokens beyond the verified prefix.

This means the draft learns: "when I've generated tokens A, B, C, what should come next?" — exactly the inference-time situation.

### (c) Loss Function

EAGLE-3 uses **only token-level cross-entropy loss** — no feature prediction loss:

- **L_token:** Standard next-token CE on both the standard (single-step) and TTT (multi-step) forward passes.
- **No L_fea:** The feature prediction loss is removed entirely. This is the key change from EAGLE-2.

**Why removing L_fea helps:** The feature loss forced the draft to predict hidden states — a harder and less well-defined problem than predicting tokens. Hidden states are high-dimensional, continuous, and encode information irrelevant to token prediction. By removing L_fea, EAGLE-3 lets the draft focus entirely on the token prediction task, and the TTT procedure ensures the draft can handle multi-step self-conditioning.

**Why L_fea alone was insufficient (scaling failure, Figure 1):** With L_fea, more training data → flat speedup curve. Without L_fea + TTT, more training data → increasing speedup. The paper calls this an "inference acceleration scaling law" — the draft benefits from data scaling when the training objective matches the inference task.

### (d) Tree Decoding with Verification

At inference time:

1. **Target forward on the current prefix:** Generate fused features g for all prefix positions.
2. **Draft phase:** Starting from g, generate a tree of candidate tokens using top-k sampling at each position. Tree depth 8 (vs. EAGLE-2's 6), same expansion budget.
3. **Target verification:** Run the target model in one parallel forward pass over all tree nodes. Get target probabilities p for all draft tokens.
4. **Sequential acceptance:** For each position i in the draft (following the tree path from root): accept draft token t̂_i with probability min(1, p(t̂_i) / p̂(t̂_i)). On rejection, sample from norm(max(0, p − p̂)), discard the rest of the path, and the target forward for the next iteration starts from the newly extended prefix.
5. **Loop:** Continue drafting from the new prefix.

**Acceptance rule** is the standard speculative sampling contract (Leviathan et al., ICML 2023; Chen et al., 2023): the accepted distribution is **provably identical** to the target model's autoregressive distribution. EAGLE-3 is lossless — it accelerates without changing what tokens would have been generated.

### (e) Acceptance Rate Scaling Laws

**n-α = P(n-th draft token accepted | prior tokens accepted).**

- **Figure 4 (ablation):** Removing L_fea helps 0-α (first-token acceptance) as data grows, but without TTT, 1-α (second-token acceptance) collapses — the draft's self-conditioning input â at step 1 is bad.
- **Figure 3 (TTT effect):** TTT restores 1-α, 2-α, and deeper acceptance so the chain benefits from data scaling.
- **Figure 7 (MT-bench, 8B):** EAGLE-2's n-α falls steeply with n; EAGLE-3's stays **flat** — evidence TTT fixes self-conditioning error accumulation.

**Concrete acceptance rates (Qwen3-14B + EAGLE-3 on GSM8K):** Position 1: 71.7%, Position 2: 47.8%, Position 3: 29.1%. Conditional rates: P1: 71.7%, P2: 66.6%, P3: 60.9%. The conditional rates being higher than the absolute rates is the TTT benefit — once the draft correctly conditions on its own output, the next step is nearly as reliable as the first.

## Empirical Results

### Single-Stream Speedup (Table 1, T=0 greedy)

| Target Model | EAGLE-2 Mean τ | EAGLE-3 Mean τ | Best Task |
|-------------|----------------|----------------|-----------|
| Vicuna 13B | 4.22× (4.83) | **5.51× (6.62)** | HumanEval **6.47×** |
| LLaMA-Instruct 3.1 8B | 3.23× (4.11) | **4.44× (6.23)** | MT-Bench 5.58× |
| LLaMA-Instruct 3.3 70B | 2.85× (3.78) | **4.12× (5.88)** | Range 3.27–4.79× |
| DeepSeek-R1-Distill-LLaMA 8B | 3.26× (3.92) | **4.16× (5.84)** | GSM8K 5.01× |
| LLaMA 3.3 70B (T=1) | 2.65× (3.54) | **3.45× (4.92)** | Sampling narrows gap |

**Mean improvement over EAGLE-2:** ~20–40% across configurations (paper's aggregate claim). The largest gains are on code and structured tasks; open-ended chat shows smaller but still meaningful improvements.

**τ (mean accepted tokens per forward):** EAGLE-3 achieves τ ≈ 5.0–6.6 vs. EAGLE-2's 3.5–4.8. This is the mechanism driving the speedup — more tokens accepted per target forward pass.

### Batched Throughput (SGLang + H100, vLLM + A100)

| Setting | No Spec | EAGLE-2 | EAGLE-3 |
|---------|---------|---------|---------|
| SGLang, L31 8B, MT-bench, bs=64 | 1.00× | — | **1.38×** |
| SGLang, bs=1, tok/s | 158.34 | 244.10 | **373.25** |
| vLLM, A100, bs=48, chain=2 | 1.00× | 0.82× | **1.21×** |
| vLLM, A100, bs=56, chain=2 | 1.00× | 0.71× | **1.01×** |

**Critical finding:** EAGLE-2 **degrades below 1×** at moderate batch sizes (0.82× at bs=48, 0.71× at bs=56) — the draft computation overhead exceeds the savings from accepted tokens. EAGLE-3 stays **above 1×** even at bs=56, making speculative decoding viable under production loads where earlier methods failed.

## Variants and Ablations

**Ablation path (Table 2, L31 8B on MT-Bench):**
- EAGLE-2: 3.16×, τ 4.05
- + Remove feature constraint (no L_fea, no TTT): 3.82×, τ 5.37 — removing L_fea alone helps significantly
- + Fused features (multi-layer g): 4.40×, τ 6.13 — richer input representation adds ~0.6×
- Full EAGLE-3 (+ TTT): **4.44×, τ 6.23** — TTT adds further acceptance rate gains

**Training data:** ShareGPT ~200K / 464K entries, responses from the target model. ~8× more data than EAGLE-1/2. AdamW β=(0.9, 0.95), lr 5e-5, grad clip 0.5.

**Tree configuration:** Depth 8 vs. EAGLE-2's depth 6, same expansion node budget. Deeper tree is beneficial because acceptance rates are higher — more draft tokens survive, so exploring deeper paths is more likely to pay off.

## Failure Modes and Limitations

**No 405B/671B experiments.** The authors did not test on GPT-4–class or DeepSeek-V3–class models due to GPU constraints. The scaling trend (larger models → larger relative speedup) is consistent across tested sizes (7B → 70B), but extrapolation to 405B+ is uncertain.

**Task-dependent speedup.** Code tasks (HumanEval: 6.47×) benefit more than chat/summarization (CNN/DM: ~3×). Structured, repetitive outputs (code, math, templates) have higher token predictability → higher acceptance rates → larger speedups.

**High-batch throughput gains are modest.** At batch 64+, EAGLE-3's throughput gain drops to 1.01–1.38× — far below the 4–6× single-stream speedup. At high batch sizes, the GPU is already compute-saturated; speculative decoding helps primarily with the sequential dependency, not with total FLOPs.

**Per-checkpoint draft training.** Each target model checkpoint needs its own draft model. Updating the target (fine-tuning, continued pretraining) requires retraining the draft. This is a deployment friction — not a one-time cost.

**Overhead: feature capture, tree management, kernel integration.** EAGLE-3 requires hooks into the target model's forward pass (to capture intermediate hidden states), tree-structured attention kernels, and integration with the serving framework (SGLang, vLLM). These are engineering challenges, not fundamental limitations, but they add deployment complexity.

**R1-style long reasoning.** Reasoning models (o1, DeepSeek-R1) generate very long chains of thought. EAGLE-3 cuts per-step cost but does not reduce the number of reasoning steps — if the model needs 10,000 tokens to reason, EAGLE-3 makes each token cheaper but doesn't shorten the reasoning trace.

## When to Use, When Not

**Use EAGLE-3 when:**
- You control the serving stack and model weights (white-box access to hidden states is required).
- You can train a draft model on in-domain data (~200K+ examples of target model outputs).
- Decode latency or per-token cost dominates your serving economics.
- You need distribution-matched lossless decoding — the output distribution is provably identical to the target.

**Avoid when:**
- API-only black-box LMs with no hidden state access — EAGLE-3 requires intermediate layer outputs.
- No speculative decoding support in your serving engine — requires SGLang, vLLM, or custom integration.
- You expect this to substitute for routing or prompt quality — it is purely an inference acceleration technique.
- Reusing a draft across incompatible target checkpoints — drafts are tied to specific model versions.
- Your workload is high-batch, compute-saturated inference where throughput gains are minimal.

## Implications for Harness Engineering

EAGLE-3 is an **inference-side cost lever** — orthogonal to routing, caching, and prompt optimization:

- **[86-frugalgpt](86-frugalgpt.md), [87-routellm](87-routellm.md), [88-confidence-driven-router](88-confidence-driven-router.md):** Routing saves money by sending queries to cheaper models. EAGLE-3 saves money by reducing per-token cost of whichever model is selected. The two are **composable and multiplicative** — route to the right model, then accelerate its inference.
- **[44-four-pillars-harness-engineering](44-four-pillars-harness-engineering.md):** State, context, and reliability layers are harness concerns. EAGLE-3 is a model-serving concern — it cheapens the LM node without changing harness logic.
- **[77-meta-tts-agentic-coding](77-meta-tts-agentic-coding.md):** Meta TTS spends inference compute for quality (summaries, tournaments). EAGLE-3 spends draft compute for latency (speculative tokens). Different objective, same principle: test-time compute allocation is a design dimension.

**Production composition:** Router selects model → EAGLE-3 accelerates that model's inference → output feeds into harness (tools, verification, memory). The cost savings compound: routing reduces the number of expensive-model calls; EAGLE-3 reduces the cost per expensive-model call.

## Connections to Other Work

- **Leviathan et al. (ICML 2023):** Original speculative sampling — the acceptance/rejection protocol EAGLE-3 inherits.
- **Chen et al. (2023):** Tree-based speculative decoding — the tree draft structure EAGLE-2/3 build on.
- **Medusa (Cai et al., 2024):** Alternative draft approach using multiple prediction heads. EAGLE-3 outperforms on greedy but Medusa may be simpler to deploy.
- **SGLang (Zheng et al., NeurIPS 2024), vLLM (Kwon et al., SOSP 2023):** Serving frameworks with speculative decoding integration.
- **SpecForge / SpecBundle (LMSYS, 2025):** Production-grade EAGLE-3 training and deployment tooling.

## Key Takeaways

1. **Drop L_fea** — the feature prediction loss over-constrains the draft and causes a data-scaling failure.
2. **TTT masks** make training match inference self-conditioning → data scaling for draft quality (Figure 1 — the "inference acceleration scaling law").
3. **Multi-layer fusion g** provides richer draft input than top-layer-only features, especially for deep draft steps.
4. **~4.1–5.5× mean speedup** vs. vanilla on reported open models; **~6.5× task peaks** (HumanEval); **~20–40% over EAGLE-2**.
5. **SGLang: 1.38× throughput at bs=64** — EAGLE-3 stays above 1× where EAGLE-2 degrades at batch.
6. Needs **white-box target hidden states** and **per-checkpoint draft training** — not for API-only deployments.

## References

- Yuhui Li, Fangyun Wei, Chao Zhang, Hongyang Zhang. *EAGLE-3: Scaling up Inference Acceleration of Large Language Models via Training-Time Test.* arXiv:2503.01840, 2025. NeurIPS 2025.
- Code: <https://github.com/SafeAILab/EAGLE>; SpecForge: <https://github.com/SafeAILab/SpecForge>
- Leviathan, Kalman, Matias. *Speculative Sampling.* ICML 2023.
- Chen et al. *Accelerating Large Language Model Decoding with Speculative Sampling.* arXiv:2302.01318, 2023.
- Yuhui Li et al. *EAGLE* (ICML 2024), *EAGLE-2* (EMNLP 2024).
- Zheng et al. *SGLang.* NeurIPS 2024. Kwon et al. *vLLM.* SOSP 2023.
- Benchmarks: MT-bench, HumanEval, GSM8K, Alpaca, CNN/DM.
