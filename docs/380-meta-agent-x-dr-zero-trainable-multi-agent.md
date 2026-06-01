# MetaAgent-X & Dr. Zero — Trainable Multi-Agent Self-Evolution

> **Papers:** MetaAgent-X [arxiv.org/abs/2605.14212](https://arxiv.org/abs/2605.14212) + Dr. Zero [arxiv.org/abs/2601.07055](https://arxiv.org/abs/2601.07055)  
> **Code:** [github.com/pettingllms-ai/PettingLLMs](https://github.com/pettingllms-ai/PettingLLMs)  
> **Lyra Workstream:** §4.13 Swarm + §4.4 Skills + §4.15 Deep Research

---

## MetaAgent-X: End-to-End Trainable Multi-Agent Systems

### The Problem

Prior automatic multi-agent systems (AFlow, ADAS, MaAS, ScoreFlow) have a **frozen-executor ceiling**:
- Either they search workflows at test time with frozen models
- Or they optimize a "designer" agent while keeping executor agents frozen
- The executors can never get better at their jobs

### The Solution

MetaAgent-X **jointly trains both Designer and Executor** via reinforcement learning:

```
┌─────────────────────────────────────────────────────┐
│              MetaAgent-X Training Loop               │
│                                                      │
│  ┌──────────────┐         ┌──────────────────┐      │
│  │  Designer    │────────►│   Executor       │      │
│  │  (generates   │         │   (runs the      │      │
│  │   Python      │         │    generated     │      │
│  │   scripts     │         │    system,       │      │
│  │   describing  │         │    collects      │      │
│  │   agent       │         │    feedback)     │      │
│  │   roles,      │         │                  │      │
│  │   tools,      │◄────────│                  │      │
│  │   memory)     │ reward  │                  │      │
│  └──────────────┘         └──────────────────┘      │
│                                                      │
│  Key mechanisms:                                     │
│  • Executor-Designer Hierarchical Rollout:           │
│    M=4 designs × N=4 executions per task            │
│    → stable credit assignment                       │
│  • Stagewise Co-evolution:                          │
│    Alternating 30-step training phases              │
│    (designer → executor → designer → ...)           │
│    → prevents training collapse                     │
│  • Same base model for both roles                   │
│    (Qwen3 8B) → learns both skills                  │
└─────────────────────────────────────────────────────┘
```

### Results (Qwen3 8B)

| Benchmark | Single-Agent | Best Auto-MAS (MaAS) | **MetaAgent-X** | Gain |
|-----------|-------------|---------------------|-----------------|------|
| 6-task avg | 27.16% | 32.22% | **38.33%** | +11.17pp |
| Max single-task | — | — | — | **+21.7%** |

### What Lyra Should Adopt

The **Designer as Python script generator** pattern: instead of YAML configs or markdown-only skill definitions, Lyra's skill/agent definitions should be **executable Python scripts** that the Designer agent writes, the Executor runs, and the reward signal trains both. This is the bridge from §4.4 (static skills) to §4.27 (RL-optimized skills).

---

## Dr. Zero: Zero-Data Self-Evolving Search Agents

### The Problem

Training search agents requires expensive human-annotated data (question-answer pairs with search trajectories). Can agents evolve search capability from **zero human labels**?

### The Solution

A **Proposer-Solver co-evolution** framework:

```
┌──────────────────────────────────────────────────────┐
│              Dr. Zero Self-Evolution Loop             │
│                                                       │
│  ┌──────────────┐         ┌──────────────────┐       │
│  │  Proposer    │────────►│   Solver         │       │
│  │  (generates   │         │   (answers       │       │
│  │   increasingly│         │    questions     │       │
│  │   harder      │         │    using search  │       │
│  │   multi-hop   │         │    tools, learns │       │
│  │   questions)  │◄────────│    from success/ │       │
│  │               │ reward  │    failure)      │       │
│  └──────────────┘         └──────────────────┘       │
│                                                       │
│  Key innovation: HRPO                                 │
│  (Hop-group Relative Policy Optimization)             │
│  • Clusters problems by reasoning "hop count"        │
│  • Avoids expensive nested sampling of GRPO          │
│  • Groups structurally similar problems together     │
│  • Relative advantage within hop-group               │
└──────────────────────────────────────────────────────┘
```

### Results

| Baseline | Dr. Zero | Gain |
|----------|----------|------|
| Fully supervised | — | **+14.1%** (zero labels beats supervised!) |
| SQLM (prior zero-data) | — | **+39.9%** |
| R-Zero (prior zero-data) | — | **+27.3%** |

### What Lyra Should Adopt

The **Proposer-Solver adversarial loop** for Lyra's deep research agent (§4.15):
1. Proposer generates increasingly complex multi-hop research questions
2. Solver attempts to answer using search + code execution + reasoning
3. Solver improves from success/failure (HRPO-style hop-grouped RL)
4. Proposer gets harder as Solver improves (automated curriculum)
5. Zero human labels needed — the loop is self-sustaining

This directly addresses the "How Far Are We From True Auto-Research?" finding (2605.19156) that current agents have near-zero hypothesis generation. The Proposer IS the hypothesis generator.

---

## Combined Lyra Architecture Proposal

```
Lyra Self-Evolution Pipeline (§4.27)

┌─────────────────────────────────────────────────────────┐
│  MetaAgent-X Designer (writes agent config Python)       │
│  ↓                                                        │
│  MetaAgent-X Executor (runs config, collects reward)      │
│  ↓                                                        │
│  GRPO Update (improves both Designer + Executor)          │
│  ↓                                                        │
│  Dr. Zero Proposer (generates harder eval tasks)          │
│  ↓                                                        │
│  Dr. Zero Solver (attempts tasks, HRPO-style improvement) │
│  ↓                                                        │
│  GEPA Reflective Evolution (gradient-free prompt tuning)  │
│  ↓ (loop back to Designer with improved prompts/skills)   │
└─────────────────────────────────────────────────────────┘
```

**Provider strategy:**
- **Open-weight models (Qwen, DeepSeek):** Full GRPO + LoRA fine-tuning (MetaAgent-X style)
- **Closed models (Claude, GPT):** GEPA-style gradient-free evolution + TF-TTCL Explore-Reflect-Steer
- **All providers:** Dr. Zero-style proposer-solver curriculum generation (no model access needed for question generation)

## Caveats

- **Training cost:** GRPO on 8B model requires significant GPU budget. Start with gradient-free methods (GEPA) for closed models, add RL only for open-weight backends.
- **Evaluation contamination:** Proposer may generate questions that leak from training data. Need novelty filters.
- **Safety:** Self-evolving agents need alignment guardrails — monitor for capability jumps and unexpected behaviors.
