# Self-Evolution Papers — Individual Deep Analysis

> **Date:** 2026-06-01 | **Scope:** 6 papers spanning weight-level, system-level, and meta-level self-evolution
> **Purpose:** Deep analysis for Lyra Deep Research Agent adoption roadmap

---

## Table of Contents

1. [SEAL — Weight-Level Self-Adaptation via Self-Generated Finetuning Data + RL](#1-seal)
2. [EvoTest — Gradient-Free Evolutionary Test-Time Learning](#2-evotest)
3. [ReflecTool — Reflection-Aware Tool-Augmented Agent with Experience Accumulation](#3-reflectool)
4. [SERM — Self-Evolving Relevance Model at Billion-Request Scale](#4-serm)
5. [DarwinTOD — Dual-Loop Lifelong Self-Evolving Dialog](#5-darwintod)
6. [SOLAR — Self-Optimizing Autonomous Reasoner via Parameter-Level Meta-Learning](#6-solar)
7. [Cross-Paper Synthesis and Lyra Integration Roadmap](#7-cross-paper-synthesis)

---

## 1. SEAL

**arXiv:** 2506.10943 | **Institution:** MIT | **Venue:** Preprint (June 2025)
**Authors:** Adam Zweiger, Jyothish Pari, Han Guo, Ekin Akyurek, Yoon Kim, Pulkit Agrawal
**Links:** [arXiv](https://arxiv.org/abs/2506.10943) | [Project Page](https://jyopari.github.io/posts/seal) | [GitHub](https://github.com/Continual-Intelligence/SEAL)

### 1.1 Core Innovation

SEAL enables an LLM to **generate its own fine-tuning data and update directives** (called "self-edits"), then trains via RL to optimize the quality of those self-edits. The model produces natural-language generations that specify data augmentation strategies, hyperparameters (learning rate, epochs), token-level loss masks, and training procedures. These self-edits are then executed — new synthetic training data is generated, and LoRA adapters are applied to the base model. An outer RL loop (ReST^EM: rejection sampling with behavior cloning) rewards self-edits that produce the best downstream task performance.

Key insight: the model learns *how to teach itself* rather than just learning the task directly.

### 1.2 Architecture Diagram (ASCII)

```
┌─────────────────────────────────────────────────────────┐
│                     SEAL Framework                        │
│                                                          │
│  ┌──────────┐    ┌──────────────┐    ┌───────────────┐  │
│  │  Input   │───▶│ Self-Edit    │───▶│ Data          │  │
│  │  (Task)  │    │ Generation   │    │ Augmentation  │  │
│  │          │    │ (LLM Policy) │    │ + LoRA Apply  │  │
│  └──────────┘    └──────────────┘    └───────┬───────┘  │
│                                              │           │
│                   ┌──────────────────────────┘           │
│                   ▼                                      │
│  ┌─────────────────────────────────────┐                 │
│  │        Updated Model                 │                │
│  │   (Base + LoRA from self-edit)       │                │
│  └────────────────┬────────────────────┘                 │
│                   ▼                                      │
│  ┌─────────────────────────────────────┐                 │
│  │     Task Evaluation (Reward)        │                 │
│  │   (SQuAD accuracy / ARC-AGI %)      │                │
│  └────────────────┬────────────────────┘                 │
│                   ▼                                      │
│  ┌─────────────────────────────────────┐                 │
│  │   ReST^EM RL Update                 │                 │
│  │   (Filter good self-edits,          │                 │
│  │    SFT policy to generate better)   │                 │
│  └──────────────┬──────────────────────┘                 │
│                 │                                        │
│                 └───────────────▶ (loop back)            │
└─────────────────────────────────────────────────────────┘
```

### 1.3 Key Results (Numbers)

| Experiment | Model | Baseline | SEAL Result | Delta |
|---|---|---|---|---|
| SQuAD (no-context QA) | Qwen2.5-7B | 32.7% (frozen) | **47.0%** | +14.3 pp |
| SQuAD vs. GPT-4.1 synth data | Qwen2.5-7B | 46.3% (GPT-4.1) | **47.0%** | +0.7 pp |
| SQuAD multi-passage (n=200) | Qwen2.5-7B | 32.7% | **58.2%** | +25.5 pp |
| ARC-AGI few-shot | Llama-3.2-1B | 0% (ICL) / 20% (no RL) | **72.5%** | +72.5 pp |
| RL convergence speed | — | — | **2 iterations** to beat GPT-4.1 | — |
| Per-edit latency | — | — | **30-45 sec** | — |

Catastrophic forgetting: performance on earlier tasks declines across 8 sequential updates (SEM 0.021-0.041).

### 1.4 Lyra-Specific Adoption Plan

| Phase | Action | Priority | Effort |
|---|---|---|---|
| **P1: Self-Edit Templates** | Design self-edit schema for Lyra: what data to collect, what LoRA rank to use, what learning rate to try | **HIGH** | 1 week |
| **P2: Reward Signal Design** | Define Lyra's downstream reward: research-task completion rate, citation accuracy, source diversity | **HIGH** | 1 week |
| **P3: ReST^EM RL Loop** | Implement rejection-sampling loop: sample N self-edits, evaluate on held-out research queries, keep top-K, SFT-retrain | **MEDIUM** | 3 weeks |
| **P4: LoRA Infrastructure** | Build hot-swap LoRA adapter serving: load/unload adapters without full model reload; track adapter lineage | **MEDIUM** | 2 weeks |
| **P5: Forgetting Mitigation** | Implement elastic weight consolidation (EWC) or experience replay to prevent Lyra from degrading on core research skills while self-adapting to new domains | **LOW** | 3 weeks |

### 1.5 Caveats and Limitations

1. **Catastrophic forgetting is real and unaddressed.** 8 sequential edits show monotonic decline on earlier tasks. In a research agent like Lyra, forgetting how to do literature search while learning medical QA would be catastrophic.
2. **Reward is output-plausibility, not factuality.** SEAL rewards correctness on SQuAD — but for open-ended research, there is no ground-truth answer. Lyra would need a proxy reward (e.g., citation verification, cross-source consistency) that could be gamed.
3. **30-45 seconds per self-edit** is acceptable for async self-improvement but not for real-time adaptation during a user session.
4. **LoRA-only updates limit capacity.** Full-weight updates may be needed for large knowledge shifts; LoRA rank is a bottleneck.
5. **Only tested on 1B-7B models.** Scaling to 70B+ (Lyra's target tier) is unverified — RL instability grows with model size.

---

## 2. EvoTest

**arXiv:** 2510.13220 | **Venue:** ICLR 2026 | **Authors:** Yufei He et al.
**Links:** [arXiv](https://arxiv.org/abs/2510.13220) | [OpenReview](https://openreview.net/forum?id=JFnnajbkvP)

### 2.1 Core Innovation

EvoTest introduces **gradient-free evolutionary test-time learning** for agentic systems. Unlike SEAL (which changes weights), EvoTest evolves the *entire agent configuration* — prompts, memory, hyperparameters, and tool-use routines — after each episode, using only LLM API calls. A two-agent architecture separates the Actor (executes the task) from the Evolver (analyzes the full episode transcript and proposes configuration mutations). Selection uses Upper Confidence Bound (UCB) to balance exploration and exploitation across mutated configurations.

This is a **system-level, not weight-level** self-evolution approach — no GPU, no fine-tuning, no gradients.

### 2.2 Architecture Diagram (ASCII)

```
┌──────────────────────────────────────────────────────────────┐
│                    EvoTest Framework                           │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              EPISODE LOOP (per game run)              │    │
│  │                                                       │    │
│  │  ┌──────────┐      ┌──────────────┐                  │    │
│  │  │ Actor    │─────▶│ Environment  │                  │    │
│  │  │ Agent    │◀─────│ (Jericho)    │                  │    │
│  │  │(Gemini/  │      └──────┬───────┘                  │    │
│  │  │ Claude)  │             │                           │    │
│  │  └────┬─────┘             ▼                           │    │
│  │       │           ┌──────────────┐                   │    │
│  │       │           │ Episode      │                   │    │
│  │       └──────────▶│ Transcript   │                   │    │
│  │                   └──────┬───────┘                   │    │
│  └──────────────────────────┼──────────────────────────┘    │
│                              │                                │
│                              ▼                                │
│  ┌──────────────────────────────────────────────────────┐    │
│  │              EVOLVER (OpenAI o3)                      │    │
│  │                                                       │    │
│  │  Analyzes transcript → Mutates configuration:         │    │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐ │    │
│  │  │ Policy   │ │ Memory   │ │ Hyper-   │ │ Tool-Use│ │    │
│  │  │ Prompt   │ │ (state-  │ │ params   │ │ Routines│ │    │
│  │  │ Rewrite  │ │ action)  │ │ (T, ε)   │ │         │ │    │
│  │  └──────────┘ └──────────┘ └──────────┘ └─────────┘ │    │
│  │                                                       │    │
│  │  UCB Selection: argmax(μ_c + λ·√(ln N / n_c))        │    │
│  └──────────────────────┬───────────────────────────────┘    │
│                         │                                     │
│                         ▼                                     │
│              Next episode config                              │
│              (loop back to Actor)                             │
└──────────────────────────────────────────────────────────────┘
```

### 2.3 Key Results (Numbers)

| Metric | Value |
|---|---|
| Games evaluated (Jericho) | 6: Detective, Library, Zork1, Zork3, Balances, Temple |
| **Games won (exclusive)** | **2** (Detective, Library) — all baselines scored **0** |
| Improvement vs. prompt-evolution baselines | **+38%** average |
| Improvement vs. online RL (GRPO) | **+57%** average |
| Per-update time | **20-30 seconds** (single LLM API call) |
| Online RL per-update time | **5-10 minutes** (4x H100 GPUs) |
| Backbones tested | Gemini 2.5 Flash, Claude 4 Sonnet (Actor); OpenAI o3 (Evolver) |
| Ablation: prompt evolution removed | "significant performance drops" |
| Ablation: UCB removed | instability, "catastrophic failures" |

### 2.4 Lyra-Specific Adoption Plan

| Phase | Action | Priority | Effort |
|---|---|---|---|
| **P1: Evolver Agent** | Build Lyra-Evolver: a meta-agent that reads full research-task transcripts (search queries, fetched sources, synthesis output) and proposes configuration mutations | **HIGH** | 2 weeks |
| **P2: Configurable Components** | Refactor Lyra into 4 evolvable modules: (a) Research Policy Prompt, (b) Working Memory (source graph), (c) Search hyperparameters (breadth, depth, temperature), (d) Tool-use routines (source verification, contradiction detection) | **HIGH** | 3 weeks |
| **P3: UCB Selection** | Implement UCB-based configuration selection to balance proven research strategies vs. novel ones | **MEDIUM** | 1 week |
| **P4: J-TTL-Style Benchmark** | Build a Lyra self-improvement benchmark: same research question, multiple attempts, measure episode-over-episode improvement in answer quality | **MEDIUM** | 2 weeks |
| **P5: Cross-Episode Memory** | Persist successful state-action pairs (good search queries, effective source rankings) across episodes | **LOW** | 2 weeks |

### 2.5 Caveats and Limitations

1. **Jericho text games are a toy domain.** Transfer to open-ended research tasks (where "winning" is ill-defined) is unproven. The reward signal is game score — Lyra would need a much fuzzier quality metric.
2. **Evolver quality bottleneck.** The Evolver (o3) must understand the domain well enough to propose useful mutations. For Lyra's specialized research domains, the Evolver may lack the expertise to write effective policy prompts.
3. **No weight-level learning at all.** EvoTest cannot internalize new factual knowledge — it can only rearrange prompts and hyperparameters. For Lyra, domain expertise accumulation requires some form of knowledge storage.
4. **UCB assumes stationary reward distributions.** In dynamic research domains, the "best" strategy may shift over time, violating UCB assumptions.
5. **20-30s per update is per-episode.** With long research tasks (minutes to hours), the overhead is negligible. But for rapid iteration, the transcript length bottleneck (feeding entire episode to Evolver) may dominate.

---

## 3. ReflecTool

**arXiv:** 2410.17657 | **Venue:** ACL 2025 Main | **Institution:** Shanghai Jiao Tong University / Shanghai AI Lab
**Authors:** Yusheng Liao, Shuyang Jiang, Yanfeng Wang, Yu Wang
**Links:** [arXiv](https://arxiv.org/abs/2410.17657)

### 3.1 Core Innovation

ReflecTool introduces a **reflection-aware, tool-augmented agent** with an **experience accumulation loop** for clinical tasks. It operates in two stages: (1) an **optimization stage** where the agent accumulates successful task-solving trajectories and tool-wise experience into long-term memory from a small training set, and (2) an **inference stage** where a verifier retrieves similar successful demonstrations to guide tool selection, using either iterative refinement or candidate selection. The companion benchmark, ClinicalAgent Bench (CAB), spans 18 tasks across 5 clinical dimensions.

Key insight: agents should learn *which tools to use when* by reflecting on past successes, not just by following static instructions.

### 3.2 Architecture Diagram (ASCII)

```
┌──────────────────────────────────────────────────────────────┐
│                  ReflecTool Framework                          │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │         OPTIMIZATION STAGE (offline)                  │    │
│  │                                                       │    │
│  │  ┌──────────┐    ┌──────────────┐    ┌────────────┐  │    │
│  │  │ Training │───▶│ Agent Task   │───▶│ Success?   │  │    │
│  │  │ Set (CAB)│    │ Execution    │    │ Y/N        │  │    │
│  │  └──────────┘    └──────────────┘    └──┬──┬──────┘  │    │
│  │                                         │  │         │    │
│  │                                    Y ◀──┘  └──▶ N    │    │
│  │                                    │           │     │    │
│  │                                    ▼           ▼     │    │
│  │                           ┌────────────┐ ┌────────┐ │    │
│  │                           │ Store in   │ │Discard │ │    │
│  │                           │ Long-Term  │ │        │ │    │
│  │                           │ Memory     │ │        │ │    │
│  │                           └────────────┘ └────────┘ │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │         INFERENCE STAGE (online)                      │    │
│  │                                                       │    │
│  │  ┌──────────┐    ┌──────────────┐                     │    │
│  │  │ New Test │───▶│ Retrieve     │                     │    │
│  │  │ Query    │    │ Similar Demos│                     │    │
│  │  └──────────┘    │ from Memory  │                     │    │
│  │                  └──────┬───────┘                     │    │
│  │                         ▼                             │    │
│  │                  ┌──────────────┐                     │    │
│  │                  │ Tool Select  │                     │    │
│  │                  │ + Execution  │                     │    │
│  │                  └──────┬───────┘                     │    │
│  │                         ▼                             │    │
│  │                  ┌──────────────┐                     │    │
│  │                  │  Verifier    │                     │    │
│  │                  │  ┌─────────┐ │                     │    │
│  │                  │  │Iterative│ │                     │    │
│  │                  │  │Refine   │ │                     │    │
│  │                  │  ├─────────┤ │                     │    │
│  │                  │  │Candidate│ │                     │    │
│  │                  │  │Selection│ │                     │    │
│  │                  │  └─────────┘ │                     │    │
│  │                  └──────┬───────┘                     │    │
│  │                         ▼                             │    │
│  │                  ┌──────────────┐                     │    │
│  │                  │ Final Output │                     │    │
│  │                  └──────────────┘                     │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

### 3.3 Key Results (Numbers)

| Metric | Value |
|---|---|
| ClinicalAgent Bench (CAB) | 18 tasks, 5 clinical dimensions |
| Dimensions | Knowledge and Reasoning, Cross-Modal Understanding, Numerical Analysis, Data Understanding, Trustworthiness/Hallucination |
| vs. Pure LLM | **>10 percentage points** improvement |
| vs. Existing agent methods | **+3 percentage points** |
| Venue | ACL 2025 Main |

### 3.4 Lyra-Specific Adoption Plan

| Phase | Action | Priority | Effort |
|---|---|---|---|
| **P1: Tool-Wise Experience Memory** | Build a memory store that logs, for each Lyra tool (web search, paper fetch, citation extract, contradiction detector): which queries succeeded, which failed, and what parameters were used | **HIGH** | 2 weeks |
| **P2: Retrieval-Guided Tool Selection** | For each new research sub-task, retrieve the top-K similar past successes from memory to guide which tools to invoke and in what order | **HIGH** | 2 weeks |
| **P3: Two-Mode Verifier** | Implement (a) iterative refinement: re-execute tool calls with different params when output quality is low, and (b) candidate selection: try multiple tool pipelines in parallel, pick the best output | **MEDIUM** | 3 weeks |
| **P4: Lyra-CAB Benchmark** | Build a Lyra-specific benchmark analogous to CAB: 15-20 research task types (literature review, claim verification, gap analysis, etc.) with quality rubrics | **MEDIUM** | 3 weeks |
| **P5: Continuous Memory Pruning** | Periodically evaluate stored experiences — remove those whose strategies no longer work (tool deprecation, API changes) | **LOW** | 1 week |

### 3.5 Caveats and Limitations

1. **Domain specificity.** ReflecTool was built for clinical tasks with well-defined tools (imaging analysis, EHR lookup, lab interpretation). Lyra's research tools (web search, PDF parsing, contradiction detection) are less structured and have fuzzier success criteria.
2. **Small training set assumption.** The optimization stage uses a "tiny pre-defined training set." For Lyra to work across many research domains, this set would need to be diverse — or the system must generalize from few examples.
3. **Memory staleness.** Tool-wise experience may become stale as external APIs change, search engine ranking algorithms shift, or new tools become available. No mechanism for detecting staleness is described.
4. **Verifier quality.** The two-mode verifier (iterative refinement + candidate selection) worked well in clinical settings but relies on having clear correctness criteria. For open-ended research, "correctness" is ambiguous.

---

## 4. SERM

**arXiv:** 2601.09515 | **Venue:** Findings of ACL 2026 | **Institution:** ByteDance + Northeastern University + Peking University
**Authors:** Chenglong Wang, Canjia Li, Xingzhao Zhu, Yifu Huo, Huiyu Wang, Weixiong Lin, Yun Yang, Qiaozhi He, Tianhua Zhou, Xiaojia Chang, Jingbo Zhu, Tong Xiao
**Links:** [arXiv](https://arxiv.org/abs/2601.09515)

### 4.1 Core Innovation

SERM is a **production-scale self-evolving relevance model** deployed at ByteDance serving billions of requests per day. It addresses two critical challenges at scale: (1) informative training samples are sparse in massive query streams, and (2) pseudo-labels from the current model are unreliable and cause error propagation. The solution uses two multi-agent modules: a **Sample Miner** that detects distributional shifts and identifies informative training samples, and a **Relevance Annotator** that assigns labels through a two-level agreement framework. This is the only paper in the set operating at true internet scale with online A/B validation.

Key insight: self-evolution at scale requires intelligent *filtering* of the data stream, not just ingestion of everything.

### 4.2 Architecture Diagram (ASCII)

```
┌──────────────────────────────────────────────────────────────────┐
│                     SERM Architecture (ByteDance)                  │
│                                                                   │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │            BILLION-SCALE QUERY STREAM                       │   │
│  │   (Douyin / TikTok search: queries + clicks + dwell time)  │   │
│  └──────────────────────────┬────────────────────────────────┘   │
│                             │                                     │
│                             ▼                                     │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │         MULTI-AGENT SAMPLE MINER                            │   │
│  │                                                             │   │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────────┐          │   │
│  │  │ Drift     │  │ Difficulty│  │ Diversity     │          │   │
│  │  │ Detection │  │ Estimation│  │ Sampling      │          │   │
│  │  │ Agent     │  │ Agent     │  │ Agent         │          │   │
│  │  └─────┬─────┘  └─────┬─────┘  └───────┬───────┘          │   │
│  │        └──────────────┼───────────────┘                   │   │
│  │                       ▼                                    │   │
│  │            ┌──────────────────┐                            │   │
│  │            │ Informative      │                            │   │
│  │            │ Sample Pool      │  (~top 5% of stream)      │   │
│  │            └────────┬─────────┘                            │   │
│  └─────────────────────┼──────────────────────────────────────┘   │
│                        │                                          │
│                        ▼                                          │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │         MULTI-AGENT RELEVANCE ANNOTATOR                    │   │
│  │                                                             │   │
│  │  ┌───────────┐  ┌───────────┐  ┌───────────────┐          │   │
│  │  │ Relevance │  │ Agreement │  │ Confidence    │          │   │
│  │  │ Scoring   │  │ Check     │  │ Calibration   │          │   │
│  │  │ Agent 1   │──│ (Level 1)  │──│ Agent         │          │   │
│  │  └───────────┘  └─────┬─────┘  └───────────────┘          │   │
│  │  ┌───────────┐        │                                    │   │
│  │  │ Relevance │        │                                    │   │
│  │  │ Scoring   │────────┘  (Level 2: cross-agent agreement) │   │
│  │  │ Agent 2   │                                             │   │
│  │  └───────────┘                                             │   │
│  │        │                                                    │   │
│  │        ▼                                                    │   │
│  │  ┌──────────────────┐                                      │   │
│  │  │ High-Confidence  │                                      │   │
│  │  │ Pseudo-Labels    │  (τ_c = 0.4)                         │   │
│  │  └────────┬─────────┘                                      │   │
│  └───────────┼────────────────────────────────────────────────┘   │
│              │                                                    │
│              ▼                                                    │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │     RELEVANCE MODEL TRAINING (Qwen2.5-7B/1.5B/0.5B)       │   │
│  │     → Iterative self-evolution loops (3+ iterations)      │   │
│  └───────────────────────────────────────────────────────────┘   │
│                                                                   │
│  ┌───────────────────────────────────────────────────────────┐   │
│  │              ONLINE A/B VALIDATION                          │   │
│  │   Metrics: NDCG, Retention Rate, Negative Feedback Rate    │   │
│  └───────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

### 4.3 Key Results (Numbers)

| Metric | Value | Statistical Significance |
|---|---|---|
| Offline NDCG@1 improvement (3 iterations) | **+2.99 points** vs. CT+SFT baseline | — |
| Self-training NDCG@1 decline (iter 2 to 3) | 84.95 to 84.78 | — (without SERM's filtering) |
| SERM NDCG@1 across iterations | Consistent improvement all 3 iters | — |
| Online: 14-day retention rate | **+0.0359%** | p = 0.0278 |
| Online: user negative feedback | **-1.2081%** | p = 0.0001 |
| Additional user engagement days | **25,000+** | — |
| Scale | **Billions of requests/day** | Production |
| Models deployed | Qwen2.5-7B, Qwen2.5-1.5B, Qwen2.5-0.5B (distilled) | — |
| Optimal confidence threshold | tau_c = 0.4 | — |
| Optimal click model threshold | tau_cm = 0.1 | — |

### 4.4 Lyra-Specific Adoption Plan

| Phase | Action | Priority | Effort |
|---|---|---|---|
| **P1: Research Quality Stream** | Build a "research query stream" analogous to SERM's query stream: log every Lyra research task, its sub-queries, sources retrieved, and user feedback (thumbs up/down, correction rate) | **HIGH** | 2 weeks |
| **P2: Sample Miner for Research** | Implement drift detection: detect when Lyra's research domain shifts (e.g., from ML papers to medical papers) and prioritize informative samples from the new domain | **MEDIUM** | 3 weeks |
| **P3: Two-Level Agreement for Source Quality** | Use multiple LLM judges to agree on source quality labels; only use consensus labels for training Lyra's source-ranking model | **MEDIUM** | 3 weeks |
| **P4: Online A/B Framework** | Build Lyra A/B testing infrastructure: serve two model variants to different research tasks, measure completion rate, user correction rate, and source diversity | **LOW** | 4 weeks |
| **P5: Confidence Threshold Tuning** | Tune tau_c thresholds for Lyra's own quality assessments to decide when to auto-accept a research output vs. flag for human review | **LOW** | 2 weeks |

### 4.5 Caveats and Limitations

1. **Requires massive query volume.** SERM's sample miner relies on statistical patterns in billions of queries — Lyra operates at vastly smaller scale (thousands of research tasks). Many drift detection signals vanish at low volume.
2. **Closed-system relevance.** ByteDance's relevance is well-defined (does this document answer this query?). Lyra's "relevance" is multi-dimensional: factual accuracy, source credibility, novelty, comprehensiveness — much harder to pseudo-label.
3. **Two-level agreement may not generalize.** The agreement framework was tuned for relevance labeling; for research quality assessment, inter-judge agreement may be low even among experts.
4. **Retention as a proxy metric.** The 0.0359% retention gain, while statistically significant, is a very small absolute effect. For Lyra, equivalent "retention" metrics (user return rate) would require very large sample sizes.
5. **Latency-constrained deployment.** SERM distills to 0.5B for latency — Lyra's quality requirements may preclude such aggressive distillation.

---

## 5. DarwinTOD

**arXiv:** 2601.07248 | **Venue:** ACL 2026 Main | **Authors:** Shuyu Zhang, Yujie Liu, Xinru Wang, Cheng Zhang, Yanmin Zhu, Bin Li
**Links:** [arXiv](https://arxiv.org/abs/2601.07248) | [OpenReview](https://openreview.net/forum?id=tBP6mWA0Vm)

### 5.1 Core Innovation

DarwinTOD is a **dual-loop lifelong self-evolving framework** for task-oriented dialog (TOD) systems. It integrates evolutionary computation with LLM-driven self-improvement and operates from a zero-shot base without task-specific fine-tuning. The **online loop** executes dialogs with multiple LLM agents (DST, Dialog Policy, NLG) + user simulator, with peer critique and Boltzmann strategy selection from an Evolvable Strategy Bank (ESB). The **offline loop** runs four evolutionary operations on the ESB: Genesis (create strategies for new domains), Mutation (improve underperforming strategies from failure trajectories), Consolidation (merge similar strategies to maintain diversity), and Pruning (remove low-fitness strategies). All trajectories are stored in a Shared Structured Memory (SSM).

Key insight: evolution happens at the *strategy level* (how to handle dialog states), not at the weight level — strategies are explicit, inspectable, and composable.

### 5.2 Architecture Diagram (ASCII)

```
┌──────────────────────────────────────────────────────────────────┐
│                    DarwinTOD Dual-Loop Architecture                │
│                                                                   │
│  ┌─────────────────── ONLINE LOOP ───────────────────────────┐   │
│  │                                                            │   │
│  │  ┌──────────┐   ┌──────────┐   ┌──────────┐              │   │
│  │  │ User     │──▶│ DST      │──▶│ Dialog   │              │   │
│  │  │ Simulator│   │ Agent    │   │ Policy   │              │   │
│  │  │          │◀──│ (State   │◀──│ Agent    │              │   │
│  │  │          │   │ Tracker) │   │          │              │   │
│  │  └──────────┘   └──────────┘   └────┬─────┘              │   │
│  │                                     │                     │   │
│  │                    ┌────────────────┘                     │   │
│  │                    ▼                                      │   │
│  │             ┌──────────┐                                  │   │
│  │             │ NLG      │                                  │   │
│  │             │ Agent    │                                  │   │
│  │             └──────────┘                                  │   │
│  │                    │                                      │   │
│  │    ┌───────────────┼───────────────┐                      │   │
│  │    ▼               ▼               ▼                      │   │
│  │  ┌──────────────────────────────────┐                     │   │
│  │  │   Peer Critique (each agent      │                     │   │
│  │  │   critiques previous output)     │                     │   │
│  │  └───────────────┬──────────────────┘                     │   │
│  │                  │                                        │   │
│  │     ┌────────────┼────────────┐                           │   │
│  │     ▼            ▼            ▼                           │   │
│  │  ┌──────────────────────────────────┐                     │   │
│  │  │  Shared Structured Memory (SSM)  │                     │   │
│  │  │  (all trajectories + critiques)  │                     │   │
│  │  └──────────────────────────────────┘                     │   │
│  │                                 │                          │   │
│  │    Boltzmann Selection: P(s) ∝ exp(fitness(s)/T)         │   │
│  │    from Evolvable Strategy Bank                           │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              │                                    │
│  ┌─────────────────── OFFLINE LOOP ──────────────────────────┐   │
│  │                                                            │   │
│  │  ┌──────────────────────────────────────────────────────┐ │   │
│  │  │         Evolvable Strategy Bank (ESB)                  │ │   │
│  │  │                                                       │ │   │
│  │  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌─────────┐ │ │   │
│  │  │  │ GENESIS  │ │ MUTATION │ │CONSOLID- │ │ PRUNING │ │ │   │
│  │  │  │ (new     │ │ (improve │ │ ATION    │ │(remove  │ │ │   │
│  │  │  │ domains) │ │ failing) │ │ (merge   │ │ low-fit)│ │ │   │
│  │  │  └──────────┘ └──────────┘ └──────────┘ └─────────┘ │ │   │
│  │  │                                                       │ │   │
│  │  │  Triggers: period-based + quality-threshold-based     │ │   │
│  │  └──────────────────────────────────────────────────────┘ │   │
│  └──────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────┘
```

### 5.3 Key Results (Numbers)

| Metric | Value |
|---|---|
| Benchmarks | MultiWOZ 2.0, 2.1, 2.2; SGD (Schema-Guided Dialog) |
| vs. SOTA | **Surpasses** previous state-of-the-art methods |
| Evolution trend | **Continuous performance gains** throughout evolution |
| Zero-shot start | No task-specific fine-tuning required |
| Robustness | Robust to noisy LLM critiques, formal convergence analysis provided |
| Adaptation | Strong zero-shot and few-shot adaptation capabilities |
| Venue | ACL 2026 Main |

*(Specific numerical scores for MultiWOZ/SGD were not retrievable from abstract pages; full PDF needed for exact inform/success/combined scores.)*

### 5.4 Lyra-Specific Adoption Plan

| Phase | Action | Priority | Effort |
|---|---|---|---|
| **P1: Research Strategy Bank (RSB)** | Model Lyra's research strategies as explicit, evolvable artifacts: literature-review strategy, claim-verification strategy, gap-analysis strategy, etc. Each has a fitness score based on past outcomes | **HIGH** | 2 weeks |
| **P2: Online Loop — Multi-Agent Research** | Decompose Lyra research into agent pipeline: Query Formulator to Source Retriever to Contradiction Detector to Synthesis Writer. Each agent critiques the prior agent's output | **MEDIUM** | 3 weeks |
| **P3: Offline Loop — Four Evolutionary Ops** | Implement Genesis (new research domain strategies), Mutation (improve strategies with high failure rates), Consolidation (merge overlapping strategies), Pruning (remove consistently low-performing strategies) | **MEDIUM** | 4 weeks |
| **P4: Shared Structured Memory** | Build Lyra's SSM: structured storage of all research trajectories (query to sources to contradictions to synthesis) with peer critique annotations | **MEDIUM** | 3 weeks |
| **P5: Boltzmann Strategy Selection** | Implement temperature-controlled strategy selection: higher T = more exploration across research strategies; lower T = exploit best-known strategies | **LOW** | 1 week |

### 5.5 Caveats and Limitations

1. **Dialog domain is narrow compared to open research.** MultiWOZ tasks have well-defined slots and intents. Lyra's research tasks have unbounded output spaces and no clear "correct" dialog state.
2. **User simulator fidelity.** DarwinTOD's online loop relies on a user simulator for training. Building a realistic "research user simulator" for Lyra (that generates plausible research questions, provides nuanced feedback) is a major unsolved problem.
3. **Strategy representation.** DarwinTOD strategies are dialog policies — relatively compact. Lyra research strategies (how to do a literature review) are far more complex and harder to encode as evolvable artifacts.
4. **Four evolutionary operations may not be sufficient.** For research, additional operations may be needed: Specialization (fork a general strategy into domain-specific variants), Generalization (abstract common patterns), or Composition (chain strategies).
5. **Convergence analysis assumes stationary environments.** Research domains evolve (new papers, new methods) — the convergence guarantees may not hold in non-stationary settings.

---

## 6. SOLAR

**arXiv:** 2605.20189 | **Venue:** AAAI 2026 (Streaming Continual Learning Bridge, CEUR Vol. 4183) | **Authors:** Nitin Vetcha, Dianbo Liu
**Links:** [arXiv](https://arxiv.org/abs/2605.20189)

### 6.1 Core Innovation

SOLAR is a **parameter-level meta-learning** agent that treats model weights as an environment for exploration. Using a multi-level RL approach, SOLAR autonomously discovers adaptation strategies — effectively learning *how to modify its own weights* in response to concept drift, without gradient-based fine-tuning at test time. It maintains an evolving knowledge base of valid modification strategies as an episodic memory buffer, explicitly designed to balance **plasticity** (adapting to new tasks) and **stability** (retaining meta-knowledge). SOLAR first consolidates a strong prior over commonsense knowledge, then uses this as a foundation for transfer learning to specialized domains.

Key insight: meta-learning the *adaptation process itself* allows the agent to self-modify without external supervision or task-specific fine-tuning.

### 6.2 Architecture Diagram (ASCII)

```
┌──────────────────────────────────────────────────────────────────┐
│                     SOLAR Architecture                             │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │              META-LEARNING PHASE (offline)                   │  │
│  │                                                             │  │
│  │  ┌──────────────────────────────────────────────────┐      │  │
│  │  │  Commonsense Prior Consolidation                  │      │  │
│  │  │  (MMLU, CommonsenseQA, etc.)                      │      │  │
│  │  └──────────────────────┬───────────────────────────┘      │  │
│  │                         │                                   │  │
│  │                         ▼                                   │  │
│  │  ┌──────────────────────────────────────────────────┐      │  │
│  │  │  Multi-Level RL: Discover Adaptation Strategies   │      │  │
│  │  │                                                    │      │  │
│  │  │  Level 1: Which weights to modify?                │      │  │
│  │  │  Level 2: How much to modify? (Δ magnitude)       │      │  │
│  │  │  Level 3: When to trigger modification?           │      │  │
│  │  │                                                    │      │  │
│  │  │  Reward: Task performance + stability penalty      │      │  │
│  │  └──────────────────────┬───────────────────────────┘      │  │
│  │                         │                                   │  │
│  │                         ▼                                   │  │
│  │  ┌──────────────────────────────────────────────────┐      │  │
│  │  │  Episodic Memory Buffer                           │      │  │
│  │  │  (Evolving knowledge base of valid strategies)    │      │  │
│  │  │  [Strategy A: works for medical -> 87% acc]      │      │  │
│  │  │  [Strategy B: works for coding -> 82% acc]        │      │  │
│  │  │  [Strategy C: failed -> discarded]                │      │  │
│  │  └──────────────────────────────────────────────────┘      │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │              TEST-TIME ADAPTATION (online)                  │  │
│  │                                                             │  │
│  │  ┌───────────┐    ┌──────────────┐    ┌───────────────┐   │  │
│  │  │ Concept   │───▶│ Strategy     │───▶│ Weight        │   │  │
│  │  │ Drift     │    │ Lookup from  │    │ Modification  │   │  │
│  │  │ Detected  │    │ Memory       │    │ (no gradients)│   │  │
│  │  └───────────┘    └──────────────┘    └───────┬───────┘   │  │
│  │                                               │            │  │
│  │                                               ▼            │  │
│  │  ┌────────────────────────────────────────────────────┐   │  │
│  │  │          Adapted Model                              │   │  │
│  │  │  (Common-sense, Math, Medical, Code, Social, Logic) │   │  │
│  │  └────────────────────────────────────────────────────┘   │  │
│  └────────────────────────────────────────────────────────────┘  │
│                                                                   │
│  Plasticity-Stability Tradeoff:                                   │
│  ┌──────────────────────────────────────────────────────────────┐ │
│  │  Too plastic --> catastrophic forgetting                     │ │
│  │  Too stable  --> cannot adapt to new domains                 │ │
│  │  SOLAR balance --> episodic buffer + strategy reuse + penalty │ │
│  └──────────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────────┘
```

### 6.3 Key Results (Numbers)

| Metric | Value |
|---|---|
| Reasoning domains | Common-sense, Mathematical, Medical, Coding, Social, Logical |
| vs. Baselines | **Outperforms strong baselines** across all domains |
| Key differentiator | Gradient-free weight modification at test time |
| Memory mechanism | Episodic buffer balancing plasticity and stability |
| Venue | AAAI 2026 (Streaming Continual Learning Bridge) |

*(Specific benchmark scores, datasets, and baseline names were not retrievable from abstract pages; CEUR proceedings PDF needed for exact numbers.)*

### 6.4 Lyra-Specific Adoption Plan

| Phase | Action | Priority | Effort |
|---|---|---|---|
| **P1: Plasticity-Stability Audit** | Profile Lyra's current behavior: does fine-tuning on domain X hurt performance on domain Y? Quantify the forgetting curve | **HIGH** | 1 week |
| **P2: Strategy Memory Buffer** | Build an episodic memory that stores past weight-modification strategies: which LoRA adapters worked for which research domains, with performance scores | **HIGH** | 2 weeks |
| **P3: Multi-Level RL for Strategy Discovery** | Implement meta-RL loop: Level 1 decides which Lyra modules to adapt (search ranker, source evaluator, synthesis writer); Level 2 decides adaptation magnitude; Level 3 decides trigger conditions | **MEDIUM** | 4 weeks |
| **P4: Gradient-Free Test-Time Adaptation** | Enable Lyra to switch between stored adaptation strategies at inference time based on detected domain shifts, without running gradient descent | **LOW** | 3 weeks |
| **P5: Commonsense Prior Consolidation** | Before deploying Lyra to specialized research domains, consolidate a strong prior on general research methodology (literature search, citation analysis, argument structure) as foundation for transfer | **LOW** | 3 weeks |

### 6.5 Caveats and Limitations

1. **Workshop venue (not main conference).** AAAI 2026 Streaming Continual Learning Bridge is a workshop — the work may be earlier-stage than the other papers here. Peer review bar is lower.
2. **No quantitative results retrievable.** The abstract and metadata pages contain no benchmark scores, dataset names, or baseline comparisons. This makes independent evaluation impossible without the full PDF.
3. **Meta-RL instability.** Multi-level RL is notoriously hard to train — the paper may face the same credit assignment and sparse reward challenges that plague hierarchical RL.
4. **Episodic buffer capacity.** The memory of valid strategies must be bounded — at scale, retrieval from a large strategy buffer becomes a bottleneck, and strategy staleness detection is needed.
5. **Weight modification without gradients is speculative.** The mechanism for "gradient-free" weight modification is not clearly described in available materials — this may be evolutionary weight perturbation (high variance) rather than learned modification rules.

---

## 7. Cross-Paper Synthesis

### 7.1 Comparative Landscape

| Dimension | SEAL | EvoTest | ReflecTool | SERM | DarwinTOD | SOLAR |
|---|---|---|---|---|---|---|
| **Evolution Level** | Weight (LoRA) | System config | Experience memory | Model + Filter | Strategy bank | Parameter meta |
| **Gradient Required?** | Yes (SFT) | No | No | Yes (SFT) | No | No (at test) |
| **Scale Target** | 1B-7B lab | API calls | Lab benchmark | Billion req/day | Lab benchmark | Lab benchmark |
| **Forgetting Addressed?** | Acknowledged, not solved | N/A (no weights) | Via memory pruning | Via sample filtering | Via pruning op | Plasticity-stability balance |
| **RL Component** | ReST^EM | None (UCB) | None | None | None | Multi-level RL |
| **Deployability** | Async fine-tune | Real-time config | Real-time retrieval | Continuous pipeline | Periodic offline | Test-time switch |
| **Venue Tier** | Preprint (MIT) | ICLR 2026 | ACL 2025 Main | Findings ACL 2026 | ACL 2026 Main | AAAI 2026 Workshop |

### 7.2 Lyra Integration Roadmap (Priority-Ordered)

```
Phase 1: FOUNDATIONS (Weeks 1-4) — Implement NOW
─────────────────────────────────────────────────
P1.1 [ReflecTool] Build tool-wise experience memory
     -> Log every Lyra tool invocation: query, params, outcome, quality score
P1.2 [EvoTest] Refactor Lyra into 4 evolvable modules
     -> Policy Prompt, Working Memory, Hyperparameters, Tool-Use Routines
P1.3 [DarwinTOD] Define Research Strategy Bank with fitness scores
     -> At least 5 strategies: lit-review, claim-verify, gap-analysis, fact-check, summarize

Phase 2: SELF-IMPROVEMENT LOOPS (Weeks 5-10)
─────────────────────────────────────────────────
P2.1 [SEAL] Implement self-edit generation + ReST^EM loop
     -> Lyra generates its own fine-tuning data; reward = research quality metric
P2.2 [EvoTest] Build Lyra-Evolver agent + UCB selection
     -> After each research task, Evolver analyzes transcript, proposes mutations
P2.3 [SERM] Build research quality stream + sample miner
     -> Log all research tasks; detect domain shifts; prioritize informative samples

Phase 3: ADVANCED ADAPTATION (Weeks 11-16)
─────────────────────────────────────────────────
P3.1 [DarwinTOD] Implement four evolutionary operations on RSB
     -> Genesis, Mutation, Consolidation, Pruning
P3.2 [SOLAR] Build episodic memory buffer for adaptation strategies
     -> Store which LoRA/strategy combos worked for which domains
P3.3 [ReflecTool] Implement two-mode verifier
     -> Iterative refinement + candidate selection for research outputs

Phase 4: PRODUCTION HARDENING (Weeks 17-24)
─────────────────────────────────────────────────
P4.1 [SERM] Online A/B testing framework for Lyra
     -> Measure completion rate, correction rate, source diversity
P4.2 [SEAL] Catastrophic forgetting mitigation
     -> EWC or experience replay to preserve core research skills
P4.3 [SOLAR] Gradient-free test-time strategy switching
     -> Detect domain shift -> select stored strategy -> adapt without fine-tuning
```

### 7.3 Key Design Decisions for Lyra

1. **Hybrid evolution model.** Lyra should combine weight-level evolution (SEAL, for knowledge incorporation) with system-level evolution (EvoTest, for strategy optimization). Neither alone is sufficient for a research agent that must both *know* things and *do* things.

2. **Scale gap.** SERM is the only paper operating at production scale. All others are lab-scale. Lyra's self-evolution infrastructure must be designed for modest scale (thousands of tasks, not billions) but with SERM-like filtering to maximize signal from limited data.

3. **Forgetting is the number-one unsolved risk.** SEAL explicitly shows catastrophic forgetting. SOLAR names it as a design target. EvoTest and DarwinTOD avoid it by not modifying weights. For Lyra, a defense-in-depth approach is warranted: EWC + experience replay + periodic full retraining + strategy-level fallbacks.

4. **Reward design is everything.** Every paper's self-evolution loop depends on a reward signal. For Lyra, the research quality reward must be multi-dimensional (factual accuracy, source diversity, reasoning depth, user satisfaction) and resistant to gaming.

5. **Start with non-weight methods first.** EvoTest and ReflecTool approaches (config evolution, experience retrieval) are safer to deploy initially — they cannot permanently damage the model. Graduate to weight-level methods (SEAL, SOLAR) only after the evaluation and rollback infrastructure is proven.

### 7.4 Self-Evolution Spectrum

```
Prompt-Level    Memory-Level     Strategy-Level    Weight-Level
─────────────────────────────────────────────────────────────────>
EvoTest         ReflecTool       DarwinTOD         SEAL
(cheapest)      (tool memory)    (strategy bank)   (LoRA + RL)
All providers   All providers    All providers     Open-weight only
Safe, fast      Safe, fast       Moderate risk     High risk
```

---

## References

1. Zweiger et al., "Self-Adapting Language Models," arXiv:2506.10943, MIT, June 2025.
2. He et al., "EvoTest: Evolutionary Test-Time Learning for Self-Improving Agentic Systems," arXiv:2510.13220, ICLR 2026.
3. Liao et al., "ReflecTool: Towards Reflection-Aware Tool-Augmented Clinical Agents," arXiv:2410.17657, ACL 2025 Main.
4. Wang et al., "SERM: Self-Evolving Relevance Model with Agent-Driven Learning from Massive Query Streams," arXiv:2601.09515, Findings of ACL 2026, ByteDance.
5. Zhang et al., "DarwinTOD: LLM-driven Lifelong Self-evolution for Task-oriented Dialog Systems," arXiv:2601.07248, ACL 2026 Main.
6. Vetcha and Liu, "SOLAR: A Self-Optimizing Open-Ended Autonomous Agent for Lifelong Learning and Continual Adaptation," arXiv:2605.20189, AAAI 2026 Workshop (CEUR Vol. 4183).
