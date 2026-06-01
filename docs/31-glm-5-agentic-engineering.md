# 31 -- GLM-5: Training Models for Agentic Engineering

**Definition.** GLM-5 (Zhipu AI / Tsinghua University, arXiv:2602.15763, February 2026) is a 744B-parameter Mixture-of-Experts foundation model (40B active parameters, 256 experts) explicitly trained to transition from "vibe coding" -- casual, single-shot code generation -- to agentic engineering: disciplined, long-horizon, tool-integrated software development. Trained on 28.5T tokens with context up to 200K, GLM-5 achieves 77.8% on SWE-bench Verified (within 3 points of Claude Opus 4.5) and 61.1% on Terminal-Bench 2.0. It is the first open model to surpass 50 on the Artificial Analysis Intelligence Index.

## Core Innovation: Four Technical Pillars

**Pillar 1: DSA (DeepSeek Sparse Attention).** Dynamic attention pruning that allocates computation only to important tokens. A 1000-step warmup followed by 20B tokens of sparse adaptation reduces attention compute by ~1.5-2x while maintaining long-context fidelity (up to 200K). Uses deterministic `torch.topk` for index stability during RL training -- critical because non-deterministic sparse patterns break RL gradient correctness.

**Pillar 2: Asynchronous RL Infrastructure (Slime Framework).** The paper's most significant engineering contribution. Rollout workers generate trajectories independently of trainer workers consuming them. Neither waits on the other. Key mechanisms:

- **TITO (Token-in-Token-out):** preserves exact token-level correspondence between rollout and training, avoiding re-tokenization errors that bias off-policy corrections.
- **PD Decoupling:** separates Prefill and Decode across different GPU pools, stabilizing progress on long-period trajectory samples.
- **DP-aware routing:** same agent request always routed to the same data-parallel rank, maximizing KV cache reuse across trajectory steps.
- **Heartbeat fault tolerance:** failed rollout workers are actively excluded; training never blocks.

GPU utilization approaches saturation; end-to-end post-training efficiency improves ~3x over synchronous RL.

**Pillar 3: Async Agent RL Algorithms.**
- **Group-wise Policy Optimization:** sample K trajectories per problem, optimize against the group average reward (reduces variance from long-horizon rollouts).
- **Bilateral importance sampling clipping:** `[1-epsilon_l, 1+epsilon_h]` token-level clipping that controls off-policy bias from stale trajectories.
- **Multi-task rollout orchestrator:** supports 1000+ concurrent trajectory streams; tasks register as microservices.
- **Sample filtering:** discard trajectories from stale model versions or noise-corrupted environments.

**Pillar 4: Domestic GPU Full-Stack Adaptation.** Adapted to 7 Chinese GPU architectures (Huawei Ascend, Moore Threads, Hygon, Cambricon, Kunlunxin, MetaX, Enflame). W4A8 mixed-precision quantization (MoE experts in INT4, attention/MLP in INT8). Custom fused kernels (Lightning Indexer, Sparse Flash Attention, MLAPO). Single domestic node performance matches dual-GPU international clusters; deployment cost reduced ~50%.

## Architecture

```
        +==============================================+
        |          GLM-5 (744B MoE, 256 experts)       |
        |          Active: 40B, Context: up to 200K    |
        +=====================+========================+
                              |
        +---------------------+------------------------+
        |           Post-training Pipeline             |
        |  SFT -> Reasoning RL -> Agentic RL ->        |
        |  General RL -> On-Policy Cross-Stage Distill |
        +---------------------+------------------------+
                              |
    +--------+--------+-------+--------+----------+
    |        |        |       |        |          |
+---v--+ +--v---+ +--v--+ +--v---+ +--v-----+ +--v------+
| DSA  | |Slime | |Agent| |Multi | |Chinese | |IcePop   |
|Sparse| |Async | | RL  | |GPU   | |GPU     | |Train/   |
|Attn  | |Infra | |Algs | |Adap. | |Adapt.  | |Infer    |
|      | |      | |     | |      | |(7 chips| |Align    |
+------+ +------+ +-----+ +------+ +--------+ +---------+
                              |
        +---------------------+------------------------+
        |              Three Thinking Modes            |
        | - Interleaved: think between tool calls      |
        | - Preserved: carry forward prior reasoning   |
        | - Turn-level: think once per conversation    |
        |               turn                           |
        +---------------------+------------------------+
                              |
        +---------------------+------------------------+
        |           Mixed Reward System                |
        |  Rule-based + ORM (Outcome Reward) + GRM     |
        |  (Generative Reward Model) + Human anchors   |
        +----------------------------------------------+
```

## Key Benchmark Results

| Benchmark | GLM-5 | GLM-4.7 | Claude Opus 4.5 | GPT-5.2 xhigh |
|---|---|---|---|---|
| **SWE-bench Verified** | **77.8%** | 73.8% | 80.9% | 80.0% |
| **SWE-bench Multilingual** | **73.3%** | 66.7% | 77.5% | 72.0% |
| **Terminal-Bench 2.0** (Claude Code) | **61.1%** | 32.8% | 57.9% | -- |
| **HLE** (w/ Tools) | 50.4% | 42.8% | 43.4% | 45.5% |
| **BrowseComp** (w/ Computer Mgmt) | **75.9%** | 67.5% | 67.8% | 65.8% |
| **tau-squared-Bench** | 89.7% | 87.4% | 91.6% | 85.5% |
| **CC-Bench-V2** (large codebase Pass@1) | **65.6%** | -- | 64.5% | -- |
| **Vending Bench 2** (profit, USD) | **$4,432** | $2,376 | $4,967 | $3,591 |

**Significance:** GLM-5 is competitive with or exceeds Claude Opus 4.5 and GPT-5.2 on SWE-bench, Terminal-Bench, BrowseComp, and CC-Bench-V2. The largest relative improvement over GLM-4.7 is on Terminal-Bench 2.0 (nearly 2x), which measures command-line agent capability -- directly testing the "agentic engineering" thesis.

**Note:** The HLE gap (50.4% vs Claude 43.4% open-model vs proprietary) indicates GLM-5's reasoning ceiling is comparable to proprietary models. Open models have reached frontier parity on agentic coding benchmarks.

## Methodology Critique

**Strengths:**
- Async RL infrastructure (Slime) with 3x post-training efficiency and near-saturated GPU utilization is a genuine engineering contribution that any team training agent models should study.
- Group-wise Policy Optimization with bilateral importance sampling is a thoughtful treatment of off-policy bias -- a correctness trap naive async setups fall into.
- 7-GPU-architecture adaptation with custom fused kernels is a significant systems contribution, especially for deployment in hardware-diverse environments.
- Open-weight release enables independent verification of all benchmark claims, unlike proprietary models.
- Three thinking modes (interleaved, preserved, turn-level) provide a richer agent reasoning surface than binary "think/don't think."

**Weaknesses:**
- 744B total / 40B active parameters is enormous for "open" -- most teams cannot deploy, let alone fine-tune, a model at this scale.
- The 28.5T token pre-training budget is not independently auditable; data contamination with benchmarks is a legitimate concern for open-weight models.
- Terminal-Bench 2.0 at 61.1% means GLM-5 fails on nearly 40% of terminal tasks -- agentic engineering is still far from solved.
- DSA sparse attention with deterministic `torch.topk` is clever but ties the architecture to a specific hardware assumption; portability to non-NVIDIA/Chinese GPUs with different topk implementations is uncertain.
- IcePop (train/inference alignment) is described qualitatively but ablation numbers are not reported -- hard to assess its contribution.
- On-policy cross-stage distillation's contribution versus incremental RL is not cleanly ablated.

## Lyra Adoption Plan

**Phase 1 -- Async RL for Lyra's post-training (future).**
If Lyra ever post-trains or fine-tunes its own model, adopt Slime-style async infrastructure with TITO, PD decoupling, and heartbeat fault tolerance. The 3x efficiency gain over synchronous RL is essential for long-horizon agent trajectories.

**Phase 2 -- Group-wise evaluation.**
Apply GLM-5's K-trajectory group-wise evaluation to Lyra's agent benchmarks. Run each test K=3 times with different random seeds and report both Pass@K (capability ceiling) and Pass^K (consistency floor). This directly complements Claw-Eval's Pass^k methodology ([38-claw-eval.md](38-claw-eval.md)).

**Phase 3 -- Multi-GPU deployment strategy.**
If Lyra's model-serving infrastructure scales to multiple GPU types, study GLM-5's 7-architecture adaptation patterns (mixed-precision quantization, custom fused kernels per architecture).

**Phase 4 -- Thinking-mode routing.**
Implement interleaved thinking (think between tool calls) in Lyra's agent loop. This is already partially present (the model can reason before choosing a tool) but should be made explicit and budget-controllable.

**Phase 5 -- Training-vs-harness investment balance.**
GLM-5 shows that both matter: a strong model on a weak harness underperforms, and a weak model on a strong harness underperforms. Lyra currently invests entirely in harness quality (chapters 01-25). Monitor the frontier to know when model-side investment becomes necessary.

## Trade-offs

| Trade-off | GLM-5's resolution | Lyra implication |
|---|---|---|
| **Model training vs. harness quality** | Both are necessary; GLM-5 invests in both | Continue harness investment; add model training only if generalist frontier stagnates |
| **Async RL throughput vs. off-policy bias** | Bilateral importance sampling with token-level clipping | Study before implementing async RL |
| **Model scale vs. deployability** | 744B total, 40B active -- deployable on 8xH100 | Not relevant for Lyra today (uses API models) |
| **Sparse attention speed vs. attention quality** | DSA: ~1.5-2x speedup, maintains 200K context | If Lyra uses sparse attention models, verify topk determinism |
| **Multi-GPU adaptation vs. portability** | 7 architectures supported, custom kernels per chip | Accept when deploying to heterogeneous hardware |

## Nested References to Foundational Work

- **Agent loop architecture** ([01-agent-loop-architecture.md](01-agent-loop-architecture.md)): the harness side GLM-5's model training complements.
- **Voyager** ([19-voyager-skill-libraries.md](19-voyager-skill-libraries.md)): accumulates capability across episodes via skills; GLM-5 accumulates via weights. Both goals, different mechanisms.
- **Reflexion** ([14-reflexion.md](14-reflexion.md)): zero-gradient self-improvement that complements full RL.
- **Hyperagents / DGM-H** ([45-hyperagents-self-modification.md](45-hyperagents-self-modification.md)): Meta's self-modifying systems push beyond gradient-based post-training.
- **Context compaction** ([08-context-compaction.md](08-context-compaction.md)): complements GLM-5's 200K context; compaction keeps context manageable when the model can handle it.
- **Adaptation of Agentic AI survey** ([47-adaptation-of-agentic-ai-survey.md](47-adaptation-of-agentic-ai-survey.md)): positions GLM-5-style post-training in the broader landscape.
- **Claw-Eval** ([38-claw-eval.md](38-claw-eval.md)): evaluation framework providing the Pass@k / Pass^k methodology.
- **LinuxArena** ([26-linuxarena-production-agent-safety.md](26-linuxarena-production-agent-safety.md)): safety evaluation for agentic coding models.

## When to Use (and When Not To)

**Apply** GLM-5's approach when:
- You own or can fine-tune a model and have the infrastructure budget for RL post-training.
- Your users' tasks are agentic (tool use, long horizons, multi-step reasoning), not snippet completion.
- You can curate strong trajectory datasets and define objective, gamed-resistant rewards.
- You operate in a hardware environment where 744B MoE models are deployable.

**Do NOT** when:
- You do not own the model -- invest in a strong generalist + strong harness + skills + MCP tools.
- Your task distribution is dominated by short, single-shot code generation -- SFT on snippets is cheaper and nearly as effective.
- You cannot define robust rewards; RL's primary failure mode is reward hacking, and long-horizon reward design is especially hard.
- You cannot afford the GPU budget -- async RL with 1000+ concurrent trajectories is infrastructure-intensive.

## Deeper Analysis: From "Vibe Coding" to "Agentic Engineering" -- What Changes?

The paper's title frames a paradigm shift, but what concretely changes between vibe coding and agentic engineering? The distinction matters for harness design:

**Vibe Coding (current paradigm for most code models):**
- User provides a prompt; model generates code in a single response.
- The model's job is to produce syntactically correct, task-relevant code.
- Success metric: HumanEval pass rate, snippet correctness.
- Training signal: does the code compile and pass basic tests?

**Agentic Engineering (GLM-5's target paradigm):**
- User provides a goal; model plans, implements, tests, and iterates across multiple tool calls.
- The model's job is to complete an engineering task end-to-end.
- Success metric: SWE-bench Verified, Terminal-Bench, real codebase tasks.
- Training signal: did the agent produce a correct, tested, integrated solution?

The training challenge: you cannot train for agentic engineering using static code corpora. You need trajectories -- sequences of model decisions, tool calls, test results, and environment feedback. This is why GLM-5 invests so heavily in async RL infrastructure: generating realistic training trajectories at scale requires running thousands of concurrent agent sessions, each potentially dozens of steps long.

### The Async RL Infrastructure in Detail

The Slime framework's key architectural decisions deserve attention from anyone building agent-training infrastructure:

**Why async matters for agent training specifically:**
- A single agent trajectory can take minutes (tool calls, test execution, environment interaction).
- Synchronous RL -- generate a batch of trajectories, train, repeat -- leaves GPUs idle during trajectory generation.
- Async RL decouples: rollout workers continuously generate trajectories; trainer workers continuously consume them. Neither waits.

**TITO (Token-in-Token-out) correctness:**
Naive async RL can re-tokenize rollouts during training, introducing subtle bias because the training tokenizer may segment differently than the rollout tokenizer. TITO preserves exact token-level correspondence, eliminating this bias source. This is a detail most async RL implementations get wrong.

**DP-aware routing for KV cache reuse:**
When the same agent request is routed to the same data-parallel rank, the KV cache from the previous step can be reused, dramatically reducing the cost of long trajectories. Without this, each step effectively re-encodes the entire conversation. This optimization is specific to agent training (where the same "conversation" spans many forward passes) and would not benefit standard single-turn training.

### The Three Thinking Modes

GLM-5 introduces three thinking modes that provide a richer reasoning surface than binary "think/don't think":

| Mode | Behavior | Best for |
|---|---|---|
| **Interleaved** | Model thinks between tool calls, adjusting its plan based on observations | Long-horizon tasks where environment feedback changes the plan |
| **Preserved** | Prior reasoning is carried forward explicitly in context | Tasks with dependencies between steps |
| **Turn-level** | Model thinks once per conversation turn | Short tasks with clear structure |

This taxonomy is useful for harness design independent of GLM-5. Lyra should support all three modes and route per-task based on horizon and dependency structure.

### Open-Weight Release Implications

GLM-5 as an open-weight model competitive with Claude Opus 4.5 and GPT-5.2 on agentic benchmarks is significant for the ecosystem:
- **Independent evaluation:** All benchmark claims can be verified. No "trust us" required.
- **Fine-tuning:** Teams can post-train GLM-5 on their own agent trajectories, domain codebases, and tool suites.
- **Deployment flexibility:** No API dependency. Can run on-premise, air-gapped, or on custom hardware.
- **Cost:** Inference cost is self-managed; no per-token pricing to a provider.

The counterpoint: 744B total parameters with 40B active is enormous. Most teams cannot deploy this model, let alone fine-tune it. The "open" label is technically accurate but practically limited to well-resourced organizations.

## References

- arXiv:2602.15763 -- "GLM-5: from Vibe Coding to Agentic Engineering". https://arxiv.org/abs/2602.15763
- GitHub: zai-org/GLM-5. https://github.com/zai-org/GLM-5
- Z.ai blog: "GLM-5". https://z.ai/blog/glm-5
- SWE-bench Verified. https://www.swebench.com/
- Terminal-Bench 2.0 benchmark.
- Artificial Analysis Intelligence Index.
- "Adaptation of Agentic AI: A Survey of Post-Training, Memory, and Skills" (arXiv:2512.16301). https://arxiv.org/abs/2512.16301
- ClawBench (arXiv:2604.08523). https://arxiv.org/abs/2604.08523
- LinuxArena (arXiv:2604.15384). https://arxiv.org/abs/2604.15384
