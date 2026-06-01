# ADAS: Automated Design of Agentic Systems — Deep Analysis

> **Paper:** [arxiv.org/abs/2408.08435](https://arxiv.org/abs/2408.08435) | **Code:** [github.com/ShengranHu/ADAS](https://github.com/ShengranHu/ADAS) | UBC, ICLR 2025  
> **Lyra Workstreams:** §4.4 Skills Self-Evolution + §4.27 RL Optimizer + §4.13 Swarm

---

## Executive Summary

ADAS frames agent design as a **meta-optimization problem**: instead of humans hand-crafting agent architectures, a meta-agent searches the space of possible agent designs. It generates candidate agent systems (prompts + tools + workflows), evaluates them on benchmarks, and iterates — discovering agent designs that outperform human-crafted ones. This is the theoretical foundation for Lyra's self-evolving agent architecture (§4.27).

---

## 1. The Core Problem: Agent Design Is Manual

Currently, creating an effective AI agent requires human experts to:
1. Choose the right system prompt
2. Select appropriate tools
3. Design the workflow (ReAct? Plan-and-Execute? Tree search?)
4. Configure model parameters (temperature, thinking budget)
5. Iterate manually based on performance

This is slow, expensive, and produces locally-optimal designs (the first thing that works, not the best possible).

### ADAS's Question
What if we treat agent design as a **search problem** over the space of (prompt × tools × workflow × params)?

---

## 2. How ADAS Works

### The Meta-Agent
A "meta-agent" (powered by a strong LLM) searches the agent design space:

```
┌──────────────────────────────────────────────────────────┐
│                 ADAS Meta-Agent Loop                       │
│                                                           │
│  1. GENERATE: Meta-agent proposes candidate agent design  │
│     {                                                      │
│       system_prompt: "...",                                │
│       tools: [tool_a, tool_b],                             │
│       workflow: "plan_then_execute",                       │
│       model: "claude-sonnet-4-6",                          │
│       temperature: 0.3                                     │
│     }                                                      │
│                                                           │
│  2. INSTANTIATE: Create agent with this design             │
│                                                           │
│  3. EVALUATE: Run on held-out benchmark tasks              │
│     → score = average task success rate                   │
│                                                           │
│  4. LEARN: Meta-agent analyzes what worked/didn't         │
│     → updates its design generation strategy              │
│                                                           │
│  5. REPEAT: Generate improved design → evaluate → learn   │
└──────────────────────────────────────────────────────────┘
```

### Design Space Dimensions
- **System prompt:** Instructions, constraints, personality, output format
- **Tool set:** Which tools are available? In what order?
- **Workflow:** ReAct, Plan-Execute, Tree Search, custom
- **Model:** Which model? What temperature? Thinking budget?
- **Memory:** What memory architecture? What retrieval strategy?
- **Verification:** Self-critique? External verifier? Voting?

---

## 3. Key Findings

### Finding 1: Meta-Agent Discovers Non-Obvious Designs
The meta-agent often discovers agent designs that human experts wouldn't think of:
- Unusual tool combinations (e.g., pairing `grep` with `python` for code analysis)
- Non-standard workflows (e.g., "plan → execute → reflect → replan → execute")
- Surprising prompt patterns (e.g., instructing the agent to "be paranoid about edge cases")

### Finding 2: Design Quality Is Task-Dependent
The optimal agent design for coding tasks is DIFFERENT from the optimal design for research tasks. No single "best agent" — the meta-agent learns per-task-type designs.

### Finding 3: Iteration Count Matters
Design quality improves steadily over ~50-100 meta-iterations, then plateaus. The meta-agent needs enough exploration budget to escape local optima.

### Finding 4: Human-Designed Baselines Are Beat
ADAS-discovered agent designs consistently outperform human-crafted designs by 5-15% on held-out benchmarks.

---

## 4. What Lyra Should Adopt

### Meta-Agent for Lyra Configuration

Lyra should have a **meta-agent that continuously optimizes Lyra's own configuration**:

```
┌──────────────────────────────────────────────────────────┐
│           Lyra Meta-Agent (§4.27 ADAS Pattern)            │
│                                                           │
│  Design Space for Lyra:                                   │
│  • System prompt template per task type                   │
│  • Tool selection per task type                           │
│  • Workflow pattern per task type                         │
│  • Model routing strategy per task type (§4.5)            │
│  • Memory retrieval strategy per task type                │
│  • Verification strategy per task type (§4.25)            │
│                                                           │
│  Evaluation:                                              │
│  • Held-out benchmark suite (Terminal-Bench, SWE-bench)   │
│  • Production A/B testing (old config vs new config)     │
│  • User satisfaction signals (acceptance rate, re-prompts)│
│                                                           │
│  Iteration:                                               │
│  • Daily: evaluate on benchmarks                          │
│  • Weekly: generate design variants, evaluate, deploy best│
│  • Monthly: deeper search (more iterations, larger space) │
└──────────────────────────────────────────────────────────┘
```

### Per-Task-Type Design Profiles

The meta-agent should maintain separate design profiles for:
- **Coding tasks:** SWE-bench evaluated; optimize for correctness + efficiency
- **Research tasks:** BrowseComp/GAIA evaluated; optimize for depth + citation quality
- **Planning tasks:** PlanBench evaluated; optimize for feasibility + completeness
- **Review tasks:** Code review benchmark; optimize for bug detection + false positive rate
- **Conversational tasks:** User satisfaction; optimize for helpfulness + conciseness

### Safety Constraint

The meta-agent's design space must be **constrained by safety rules**:
- Cannot remove safety tools from tool set
- Cannot disable verification for high-risk task types
- Cannot route safety-critical tasks to weaker models
- Cannot modify safety-related system prompt sections

---

## 5. Integration with GEPA, DGM-H, and MetaAgent-X

ADAS is the **meta-layer** that coordinates other self-evolution techniques:

```
┌──────────────────────────────────────────────────────────┐
│              Lyra Self-Evolution Stack                     │
│                                                           │
│  ADAS (Meta-Agent): Searches agent DESIGN space           │
│  "What should Lyra look like for this task type?"         │
│       │                                                    │
│       ├──► GEPA: Optimizes SKILL PROMPTS within design    │
│       │    "What's the best wording for this skill?"       │
│       │                                                    │
│       ├──► DGM-H: Optimizes HARNESS CODE                  │
│       │    "What code changes would improve performance?"  │
│       │                                                    │
│       └──► MetaAgent-X: Trains AGENT BEHAVIOR via RL      │
│            "What weights produce the best behavior?"       │
│                                                           │
│  All coordinated by ADAS meta-agent                       │
│  All constrained by Misevolution safety guardrails (§397) │
└──────────────────────────────────────────────────────────┘
```

---

## 6. Implementation Plan

### Phase 1: Design Space Definition
- Define Lyra's design space dimensions (prompt, tools, workflow, model, memory, verification)
- Define per-task-type evaluation benchmarks
- Define safety constraints (immutable design dimensions)

### Phase 2: Meta-Agent Prototype
- Implement ADAS-style meta-agent loop
- Start with prompt-only optimization (GEPA pattern) — lowest risk
- Evaluate on held-out benchmark subset
- Human reviews all design changes before deployment

### Phase 3: Full Design Search
- Expand to tool selection, workflow pattern, model routing
- A/B test in production (old config vs new config on real tasks)
- Automatic deployment if improvement >5% with no safety regression

### Phase 4: Coordinated Evolution
- ADAS coordinates GEPA (prompt), DGM-H (code), MetaAgent-X (weights)
- Per-task-type design profiles maintained and continuously improved
- Full misevolution safety monitoring (see §397)

---

## 7. Key Risks

1. **Evaluation overfitting:** Meta-agent may overfit to benchmarks (designs that score well on benchmarks but fail in production). Mitigation: A/B test in production before full deployment.

2. **Design space explosion:** Too many dimensions → meta-agent can't explore effectively. Mitigation: Start with prompt-only; expand dimensions incrementally.

3. **Safety regression:** New design may have worse safety metrics. Mitigation: Safety constraints are immutable; safety regression blocks deployment.

4. **Cost:** Each meta-iteration requires running full evaluation suite. Mitigation: Use cheap models for early filtering; only evaluate top candidates fully.

---

## 8. Verdict

**Adopt now as Lyra's meta-optimization layer (§4.27).** ADAS is the theoretical foundation for automated agent design. Start with prompt-only optimization (lowest risk, highest immediate ROI), expand to full design search as the meta-agent proves reliable. This is a critical differentiator — most agent systems are hand-crafted; Lyra should be self-designed.
