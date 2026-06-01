# Hyperagents / Darwinian Gödel Machine (DGM-H) — Deep Research

> **Paper:** [arxiv.org/pdf/2603.19461](https://arxiv.org/pdf/2603.19461)  
> **Venue:** ICLR 2026 | **Authors:** Jenny Zhang (UBC/Meta), Bingchen Zhao, Wannan Yang, Jakob Foerster, Jeff Clune  
> **Code:** [github.com/facebookresearch/HyperAgents](https://github.com/facebookresearch/HyperAgents)  
> **Lyra Workstream:** §4.4 Skills Self-Evolution + §4.14 Autonomy

---

## What It Is

Hyperagents extends the **Gödel Machine** concept (Schmidhuber, 2003) — a system that can prove a self-rewrite is beneficial before executing it — by making it practical via **Darwinian open-ended algorithms**. The core idea: a **task agent** and a **meta agent** are unified into a single editable program. The meta agent can rewrite BOTH the task-solving behavior AND the improvement mechanism itself — achieving **metacognitive self-modification**.

The earlier Darwin Gödel Machine (DGM) only worked in coding domains because "getting better at coding = getting better at rewriting code." Hyperagents (DGM-H) removes this alignment requirement, enabling self-improvement across **non-coding domains**: paper review, robotics reward design, and Olympiad-level math grading.

## Key Results

| Benchmark | Before | After | Gain |
|-----------|--------|-------|------|
| SWE-bench | 20.0% | **50.0%** | +30pp |
| Polyglot (coding) | 14.2% | **30.7%** | +16.5pp (beats human-designed Aider) |
| Math Grading (held-out) | 0.0 (DGM) | **0.630 imp@50** | New capability |

**Spontaneous emergent behaviors (not instructed):**
- Agents autonomously invented **persistent memory** to track what worked across runs
- Agents developed **performance tracking** — measuring their own improvement rate
- Agents learned **compute-budget-aware behaviors** — allocating more thinking to harder tasks
- Meta-level improvements (memory, tracking) **transfer across domains** and accumulate over runs

## Architecture

```
┌──────────────────────────────────────┐
│         DGM-H Architecture           │
│                                      │
│  ┌──────────┐    ┌──────────────┐   │
│  │  Task    │◄───│   Meta       │   │
│  │  Agent   │    │   Agent      │   │
│  │ (solves  │    │ (improves    │   │
│  │  tasks)  │───►│  the solver) │   │
│  └──────────┘    └──────────────┘   │
│       │                 │            │
│       ▼                 ▼            │
│  ┌──────────────────────────────┐   │
│  │   Shared Editable Program    │   │
│  │   (both agents are the same  │   │
│  │    codebase, meta can edit   │   │
│  │    any part including itself)│   │
│  └──────────────────────────────┘   │
│                                      │
│  Darwinian Loop:                    │
│  Generate variants → Evaluate →     │
│  Select best → Mutate → Repeat     │
└──────────────────────────────────────┘
```

## Key Design Decisions

1. **Single editable program (not separate agents):** Both task and meta agents are the same code — the meta agent edits itself. This is what enables metacognitive self-modification.

2. **Darwinian selection, not proof-based:** Unlike the original Gödel Machine that requires formal proofs of improvement, DGM-H uses empirical evaluation — run the variant, measure performance, keep winners. This makes it practical.

3. **Domain-agnostic meta-skills:** The meta agent discovers improvement strategies (e.g., "keep a memory of what worked") that transfer across domains. This is the key breakthrough over DGM which only worked in coding.

4. **Open-ended evolution:** There's no fixed endpoint — the system keeps finding new ways to improve as long as compute is available.

## What Lyra Should Adopt

1. **Self-rewriting skill pipeline (§4.4):** Lyra skills should be editable by a meta-agent. The meta agent runs experiments (try skill variant A vs B on held-out tasks), measures performance, and keeps winners.

2. **Cross-domain meta-learning (§4.14):** Lyra's autonomy loop should track which improvement strategies work and transfer them: "memory helped in coding → try memory in research → try memory in SRE."

3. **Darwinian evaluation loop (§4.27):** GEPA-style gradient-free prompt evolution is the practical implementation: generate skill variants → evaluate on benchmarks → keep top-K → mutate → repeat. No fine-tuning required — works on any provider.

4. **Safety guardrail (§4.17):** The self-rewriting capability is powerful and dangerous. Lyra must: (a) sandbox all self-modifications, (b) require human review before deploying changes, (c) maintain rollback snapshots, (d) never let the meta agent edit safety-critical code paths without explicit approval.

## Caveats & Limitations

- **Compute-intensive:** Each evaluation run costs tokens. Need cost budgeting per improvement cycle.
- **Safety risk:** Self-modifying code that escapes sandbox is an existential risk. The "Your Agent May Misevolve" paper (2509.26354) documents real safety-alignment decay from this pattern.
- **Diminishing returns:** Open-ended evolution eventually plateaus. Need diversity mechanisms to avoid premature convergence.
- **Evaluation contamination:** If the meta agent sees test-set performance, it overfits. Need strict train/test separation in the evaluation loop.

## References

- Schmidhuber, J. (2003). "Gödel Machines: Self-Referential Universal Problem Solvers Making Provably Optimal Self-Improvements." https://arxiv.org/abs/cs/0309048
- Darwin Gödel Machine (DGM) predecessor: https://github.com/jennyzzt/dgm · https://arxiv.org/abs/2505.22954
- GEPA (gradient-free prompt evolution): https://github.com/gepa-ai/gepa (ICLR 2026 Oral)
- "Your Agent May Misevolve" (safety warning): https://arxiv.org/pdf/2509.26354
