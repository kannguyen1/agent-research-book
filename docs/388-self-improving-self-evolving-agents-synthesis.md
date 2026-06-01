# §3.18 Synthesis: Self-Improving & Self-Evolving Agents — Deep Research

> **Master Prompt Section:** §3.18 | **Lyra Workstreams:** §4.4 Skills Self-Evolution + §4.14 Autonomy + §4.27 RL Optimizer  
> **Papers Covered:** Darwin Gödel Machine (2505.22954), SEAL (2506.10943), ADAS (2408.08435), AlphaEvolve, ReflecTool (2410.17657), EvoTest (2510.13220), TF-TTCL (2604.13552), SERM (2601.09515), Hyperagents/DGM-H (2603.19461), Dr. Zero (2601.07055), MetaAgent-X (2605.14212), MetaClaw (2603.17187), SOLAR (2605.20189), DarwinTOD (2601.07248), GEPA (ICLR 2026 Oral)

---

## 1. Darwin Gödel Machine (DGM) — The Precursor
**Paper:** [arxiv.org/abs/2505.22954](https://arxiv.org/abs/2505.22954) | **Code:** [github.com/jennyzzt/dgm](https://github.com/jennyzzt/dgm) | UBC/Sakana

### Core Idea
A self-rewriting coding agent that modifies its own source code to improve. SWE-bench: 20% → 50%. The Gödel Machine concept (prove a self-rewrite is beneficial before executing) made practical via empirical evaluation instead of formal proofs.

### Architecture
```
Agent = Editable Codebase
   │
   ├─ Task-solving code (the "body")
   └─ Self-improvement code (the "meta")
        │
        └─ Reads task performance → proposes code edits → evaluates → commits if better
```

### Limitation (Fixed by DGM-H/Hyperagents)
Only works in CODING domains where "getting better at coding = getting better at rewriting code." Hyperagents (2603.19461) removes this constraint — see `379-hyperagents-dgm-self-improving-agents.md`.

---

## 2. SEAL — Self-Adapting Language Models (Weight-Level Evolution)
**Paper:** [arxiv.org/abs/2506.10943](https://arxiv.org/abs/2506.10943) | MIT, 2025

### Core Idea
Model generates its own finetuning data + update directives ("self-edits") that produce **persistent weight updates**, trained via RL loop rewarded by downstream performance.

### Key Distinction
This is the **weight-level end** of the self-evolution spectrum:
- **Prompt-level:** GEPA, TF-TTCL (change the prompt, model weights frozen)
- **Memory-level:** ReflecTool, MSI-Agent (save experiences, retrieve at test time)
- **Code-level:** DGM, Hyperagents (rewrite harness code)
- **Weight-level:** SEAL (actually update model weights via self-generated data)

### Lyra Adoption
- **Spectrum approach:** Use the right level for the job
  - Quick adaptation → prompt-level (GEPA, TF-TTCL)
  - Pattern learning → memory-level (ReflecTool)
  - Harness improvement → code-level (DGM-H)
  - Deep capability gain → weight-level (SEAL, only for open-weight backends)
- **Safety:** Weight-level self-modification is the riskiest — requires sandbox + human review

---

## 3. ADAS — Automated Design of Agentic Systems
**Paper:** [arxiv.org/abs/2408.08435](https://arxiv.org/abs/2408.08435) | **Code:** [github.com/ShengranHu/ADAS](https://github.com/ShengranHu/ADAS) | UBC, ICLR 2025

### Core Idea
A **meta agent** searches the space of agent designs: what prompts, tools, workflows, and coordination patterns work best? The meta agent generates candidate agent systems, evaluates them on benchmarks, and iterates.

### Key Insight
Agent design is itself an optimization problem. Instead of humans hand-crafting agent architectures, let a meta-agent search the design space.

### Lyra Adoption
- **Meta-agent for Lyra configuration:** Auto-search optimal prompt templates, tool combinations, and workflow patterns per task type
- **Design space:** prompts × tools × routing × memory × verification strategy
- **Evaluation gate:** Each candidate design evaluated on held-out benchmark before deployment

---

## 4. ReflecTool — Experience-Accumulating Loop
**Paper:** [arxiv.org/abs/2410.17657](https://arxiv.org/abs/2410.17657) | Liao et al., 2024

### Core Idea
Reflection-aware tool-augmented agent that grows a long-term memory by saving:
- Successful solving processes (what worked)
- Tool-wise experience (which tool was useful when)
- Accumulated across runs → retrieved when similar tasks appear

### Lyra Adoption
- **Per-tool experience tracking:** For each Lyra tool, track success rate per context
- **Tool recommendation:** When agent encounters a task, recommend tools based on past success
- **Experience retrieval:** "Last time I used `grep` for this kind of search, it was faster than `find`"

---

## 5. EvoTest — Evolutionary Test-Time Learning
**Paper:** [arxiv.org/abs/2510.13220](https://arxiv.org/abs/2510.13220) | He et al., 2025

### Core Idea
Gradient-free evolutionary **test-time** learning: evolves the whole agentic system after each episode, NO fine-tuning. Ships Jericho J-TTL benchmark for on-the-fly skill learning.

### Key Distinction
- **Train-time evolution:** ADAS, MetaAgent-X (optimize before deployment)
- **Test-time evolution:** EvoTest (optimize DURING deployment, per-episode)

### Lyra Adoption
- **Per-task adaptation:** Before starting a task, evolve prompt/strategy variants → pick best
- **No model access needed:** Gradient-free → works on closed providers (Claude, GPT)
- **J-TTL benchmark:** Add to Lyra's eval suite for measuring online adaptation

---

## 6. TF-TTCL — Training-Free Test-Time Contrastive Learning (⭐ Key for Multi-Provider)
**Paper:** [arxiv.org/abs/2604.13552](https://arxiv.org/abs/2604.13552) | SCUT/Pazhou, Apr 2026

### Core Idea
Frozen LLM, NO white-box/gradient access. "Explore-Reflect-Steer" loop:
1. **Explore:** Multi-agent role-play diversifies trajectories
2. **Reflect:** Contrastive distillation of superior-vs-inferior into explicit textual rules
3. **Steer:** Contextual rule retrieval at test time

### Why This Matters for Lyra
Works on ANY provider including closed ones (Claude, GPT, DeepSeek). This is the self-improvement strategy for providers where you can't fine-tune.

### Lyra Adoption
- **Default self-improvement for closed models:** Use TF-TTCL when you can't fine-tune
- **Rule library:** Accumulate textual rules from exploration → apply at test time
- **Provider-agnostic:** Same pipeline works across all backends

---

## 7. SERM — Self-Evolving at Billion-Request Scale
**Paper:** [arxiv.org/abs/2601.09515](https://arxiv.org/abs/2601.09515) | NEU/ByteDance, Jan 2026

### Core Idea
Self-evolving relevance model at production scale. Two multi-agent modules:
1. **Sample Miner:** Detects distribution shift + finds informative samples
2. **Annotator:** Labels via two-level agreement framework
Billion-request scale. Domain-specific (search relevance) but the architecture pattern transfers.

### Lyra Adoption
- **Distribution shift detection:** Monitor when task patterns change → trigger re-adaptation
- **Two-level agreement:** Use for auto-labeling training data quality
- **Scale pattern:** Pipeline design for billion-request throughput

---

## 8. GEPA — Reflective Prompt Evolution (ICLR 2026 Oral)
**Code:** [github.com/gepa-ai/gepa](https://github.com/gepa-ai/gepa)

### Core Idea
Gradient-free prompt optimization outperforming RL (GRPO):
```
Generate prompt variants → Evaluate on tasks → Keep top-K → Mutate → Repeat
```

### Why It Beats GRPO
- No GPU needed — works on closed models
- No reward hacking — direct evaluation, not learned reward model
- Interpretable — you can READ the evolved prompts
- Fast iteration — generate 100 variants, evaluate, keep 10 best

### Lyra Adoption
- **Skill prompt optimization:** Use GEPA to evolve SKILL.md prompts over time
- **Weekly evolution cycle:** Generate variants → evaluate on held-out tasks → deploy winners
- **A/B test in production:** Old prompt vs new prompt on real tasks

---

## 9-14. Self-Evolution Spectrum (Covered in Dedicated Docs)

| Paper | Dedicated Doc | Key Insight |
|-------|--------------|-------------|
| Hyperagents/DGM-H (2603.19461) | `379-hyperagents-dgm-self-improving-agents.md` | Meta-agent + task agent unified; cross-domain meta-skill transfer |
| Dr. Zero (2601.07055) | `380-meta-agent-x-dr-zero-trainable-multi-agent.md` | Proposer-Solver co-evolution, zero human labels, HRPO |
| MetaAgent-X (2605.14212) | `380-meta-agent-x-dr-zero-trainable-multi-agent.md` | Designer+Executor joint RL training, stagewise co-evolution |
| MetaClaw (2603.17187) | — (referenced in `379`) | Production continual meta-learning, zero downtime, dual mechanisms |
| SOLAR (2605.20189) | — | Parameter-level meta-learning, plasticity-stability balance |
| DarwinTOD (2601.07248) | — | Dual-loop lifelong dialog evolution, evolvable strategy bank |

---

## Synthesis: Lyra Self-Evolution Pipeline (§4.27)

```
┌──────────────────────────────────────────────────────────────┐
│           Lyra Self-Evolution Architecture                    │
│                                                               │
│  LEVEL 0: Prompt Evolution (works on ALL providers)          │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ GEPA: generate variants → evaluate → keep → mutate   │    │
│  │ TF-TTCL: Explore → Reflect → Steer (textual rules)   │    │
│  │ EvoTest: per-episode evolutionary adaptation         │    │
│  └──────────────────────────────────────────────────────┘    │
│                         │                                     │
│                         ▼                                     │
│  LEVEL 1: Memory Evolution (works on ALL providers)          │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ ReflecTool: save successful processes + tool exp     │    │
│  │ MAGEO: experience → skill distillation               │    │
│  │ DITS: influence-weighted experience replay           │    │
│  └──────────────────────────────────────────────────────┘    │
│                         │                                     │
│                         ▼                                     │
│  LEVEL 2: Code/Harness Evolution (needs code access)         │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ DGM/DGM-H: agent rewrites own harness code           │    │
│  │ ADAS: meta-agent searches agent design space         │    │
│  │ MetaAgent-X Designer: writes agent config scripts    │    │
│  └──────────────────────────────────────────────────────┘    │
│                         │                                     │
│                         ▼                                     │
│  LEVEL 3: Weight Evolution (needs open-weight model)         │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ SEAL: self-generated finetuning data → weight update  │    │
│  │ MetaClaw: opportunistic LoRA during idle             │    │
│  │ SOLAR: parameter-level meta-learning                 │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  SAFETY GATES (ALL levels):                                  │
│  • Sandboxed evaluation before deployment                    │
│  • Human review for levels 2-3                               │
│  • Rollback snapshots before every self-modification         │
│  • "Misevolve" monitoring: track safety-alignment drift      │
│  • Capability jump detection: alert on unexpected gains      │
│                                                               │
│  PROVIDER STRATEGY:                                          │
│  • Closed models (Claude, GPT, DeepSeek): Levels 0-1 only   │
│  • Open-weight models (Qwen, Llama): Levels 0-3              │
│  • All providers: TF-TTCL Explore-Reflect-Steer loop         │
└──────────────────────────────────────────────────────────────┘
```

## Implementation Priority

| Priority | Technique | Provider | Effort | Impact |
|----------|-----------|----------|--------|--------|
| **P0** | GEPA prompt evolution | All | Low | High |
| **P0** | TF-TTCL rule learning | All | Low | High |
| **P0** | Misevolve safety monitoring | All | Medium | Critical |
| **P1** | ReflecTool experience tracking | All | Medium | High |
| **P1** | MAGEO experience→skill | All | Medium | High |
| **P2** | EvoTest per-episode adaptation | All | Medium | Medium |
| **P2** | ADAS design space search | All | High | High |
| **P2** | DGM-H harness rewriting | Open-weight | High | Breakthrough |
| **P3** | MetaAgent-X Designer+Executor RL | Open-weight | Very High | Breakthrough |
| **P3** | SEAL weight-level evolution | Open-weight | Very High | High |
| **P4** | SERM billion-request scale | All | Very High | Medium |
