# §3.12 Synthesis: Workflows, Swarms & Multi-Agent Debate — Deep Research

> **Master Prompt Section:** §3.12 | **Lyra Workstreams:** §4.13 Swarm/Fleet + §4.16 Reliability + §4.25 Adversarial Verification  
> **Papers Covered:** Latent Agents (2604.24881), Actor-Observer Asymmetry/ReTAS (2604.19548), MAGEO (2604.19516), ETI (2604.19278), GTD (2510.07799), Identity Skews Debate (2510.07517), RADAR (2604.19005), ErrorProbe (2604.17658), MARS² (2604.14564), MHGPO (2506.02718), Tree-of-Debate (2502.14767), DITS (2502.00955), Preventing Rogue Agents (2502.05986), CTC (2406.08979), GenesisFunc (2605.28835), CollabCoder (2604.13946), Cultural-Alignment Debate (2505.24671), DRT (2412.17498)

---

## 1. Latent Agents — Internalized Multi-Agent Debate (⭐ Breakthrough)
**Paper:** [arxiv.org/abs/2604.24881](https://arxiv.org/abs/2604.24881) | Boston U, Apr 2026

### Core Idea
Distill multi-agent debate INTO a single LLM via 2-stage fine-tuning, achieving explicit-debate quality at **up to 93% fewer tokens**. Finds agent-specific subspaces in activation space.

### How It Works
1. **Stage 1:** Run explicit multi-agent debates; collect trajectories
2. **Stage 2:** Fine-tune a single model to internalize the debate — it generates multiple perspectives, critiques them, and synthesizes internally
3. **Result:** Single model matches or exceeds multi-agent debate quality with massive token savings

### Lyra Adoption
- **Tier 1 (default):** Internalize routine debates (code review, planning critique) into single-model calls
- **Tier 2 (high-stakes):** Run explicit multi-agent debate with anonymization + ReTAS
- **Decision gate:** Use Latent Agents when cost matters; use explicit debate when safety/correctness matter
- **Router integration (§4.5):** Auto-select tier based on task risk level

---

## 2. Actor-Observer Asymmetry / ReTAS (⭐ Critical for Lyra's Review Panels)
**Paper:** [arxiv.org/abs/2604.19548](https://arxiv.org/abs/2604.19548) | Li et al., Apr 2026

### The Problem
Multi-agent role-play induces a cognitive BIAS:
- **Actor (self-review):** Blames EXTERNAL factors ("the tools were slow, the instructions were unclear")
- **Observer (reviewing others):** Blames INTERNAL faults ("they didn't think carefully enough")
- Triggers in **>20% of multi-agent review cases**

### ReTAS Fix (Thesis-Antithesis-Synthesis)
```
Thesis: Agent's initial attribution (biased by role perspective)
    ↓
Antithesis: Deliberately argue the OPPOSITE attribution
    ↓
Synthesis: Merge into balanced, perspective-corrected attribution
```

### Lyra Adoption
- **All failure reviews run ReTAS** — never trust first-attribution from a single perspective
- **Perspective-swap protocol:** Actor reviews as observer, observer reviews as actor, compare
- **Track attribution drift over time** — if systematic bias emerges, rotate agent roles
- **Ambiguous Failure Benchmark:** Use as Lyra's regression eval for review quality

---

## 3. Identity Skews Debate — Anonymization Fix (⭐ Simple, High-Impact)
**Paper:** [arxiv.org/abs/2510.07517](https://arxiv.org/abs/2510.07517) | UW-Madison, Oct 2025

### The Finding
Multi-agent debate suffers identity-driven sycophancy:
- Agents agree more with agents they recognize (self-bias)
- Agents agree more with "senior" or "lead" agents regardless of correctness
- Formalized as **identity-weighted Bayesian update**

### The Fix (Dead Simple)
**Strip all identity markers.** Agent outputs are labeled "Agent A", "Agent B", etc. No names, no roles, no seniority markers.

### The Metric: Identity Bias Coefficient (IBC)
Quantifies how much identity information skews belief updating. >20% in most multi-agent setups. Track this in Lyra's debate panels.

### Lyra Adoption
- **Default: anonymized debate** — all panel outputs identity-stripped
- **Exception: accountability mode** — reveal identities for debugging
- **IBC monitoring** — if IBC rises >15%, enforce re-anonymization

---

## 4. RADAR — Debating the Unspoken (Omission-Aware Verification)
**Paper:** [arxiv.org/abs/2604.19005](https://arxiv.org/abs/2604.19005) | Apr 2026

### Core Idea
Role-anchored debate for **omission-aware** fact verification:
- **Politician:** Argues FOR the claim (selects favorable evidence)
- **Scientist:** Argues AGAINST (finds missing evidence, omissions, gaps)
- **Neutral Judge:** Evaluates both arguments against shared evidence
- **Dual-threshold early termination:** Stops when sufficient certainty reached, cutting cost

### Lyra Adoption
- **Omission checking:** One verifier's job is "what's MISSING from this analysis?"
- **Dual-threshold:** Don't run full debate when early termination is possible
- **Role diversity:** Verifiers should have different evidentiary standards (lenient vs strict)

---

## 5. GTD — Guided Topology Diffusion for Swarm Communication
**Paper:** [arxiv.org/abs/2510.07799](https://arxiv.org/abs/2510.07799) | Jiang et al., Oct 2025

### Core Idea
Generate **task-adaptive multi-agent communication topologies** via guided discrete graph diffusion. A proxy model predicts multi-objective rewards (accuracy/utility/cost), steering topology generation in real-time — gradient-free.

### Key Properties
- **Adaptive:** Topology changes per task type (research needs all-to-all; coding needs tree; review needs small panels)
- **Gradient-free:** Works without model access — topology is external to agent weights
- **Multi-objective:** Balances accuracy, utility, token cost, and robustness

### Lyra Adoption
- **Dynamic topology per workflow:** Research → all-to-all broadcast; Code review → small adversarial panel; Planning → tree decomposition
- **Cost-aware topology:** Auto-select sparser topology when budget is constrained
- **Topology monitoring:** Track which topology shapes produce best outcomes per task type

---

## 6. MAGEO — From Experience to Skill
**Paper:** [arxiv.org/abs/2604.19516](https://arxiv.org/abs/2604.19516) | Apr 2026

### Core Idea
Multi-agent generative-engine optimization: planning/editing/fidelity-eval agents execute tasks; validated edit patterns are **distilled into reusable engine-specific SKILLS**. Experience → skill distillation loop.

### Lyra Adoption
- **Skill extraction from swarm runs:** After every successful multi-agent workflow, extract the validated coordination pattern as a reusable skill
- **Engine-specific skills:** Skills tagged by provider (what works on Claude may not work on DeepSeek)
- **Skill fidelity eval:** Auto-evaluate extracted skills on held-out tasks before adding to library

---

## 7. Preventing Rogue Agents — Monitor + Intervene
**Paper:** [arxiv.org/abs/2502.05986](https://arxiv.org/abs/2502.05986) | Barbi et al., Feb 2025

### The Problem
A SINGLE agent can sink the whole multi-agent task (e.g., terminating early while uncertain, making a catastrophic edit, looping on a dead end).

### The Solution
**Monitor agents during action prediction + intervene when future error is likely.**
- Monitors run in parallel with executors
- Intervention: block, redirect, or escalate to human
- Ships WhoDunitEnv benchmark

### Lyra Adoption
- **Swarm-wide monitor agent:** One agent's job is watching ALL other agents for error precursors
- **Intervention triggers:** Repeated action (loop detection), early termination, confidence drop, unusual tool sequence
- **Escalation path:** Block → redirect to another agent → escalate to human

---

## 8. ErrorProbe — Semantic Failure Attribution (⭐ Covered in Detail in 382)
**Paper:** [arxiv.org/abs/2604.17658](https://arxiv.org/abs/2604.17658) | KCL/Amazon Alexa, Apr 2026

3-stage pipeline: anomaly detection → symptom-driven backward tracing → Strategist/Investigator/Arbiter team with tool-grounded verification. Pinpoints WHICH agent + WHICH step caused the failure.

→ See dedicated deep-dive: **`382-adversarial-verification-safety-panel.md`**

---

## 9. Tree-of-Debate (ToD) — Structured Novelty Assessment
**Paper:** [arxiv.org/abs/2502.14767](https://arxiv.org/abs/2502.14767) | Feb 2025

Converts scientific papers into LLM personas that debate their novelties in a dynamic DEBATE TREE. Useful for baseline/novelty assessment: "is this paper actually novel or incremental?"

### Lyra Adoption
- **Baseline review:** Before Lyra claims novelty, run ToD-style debate among related prior work
- **Research quality gate:** Use for §4.15 deep research output validation

---

## 10. Cross-Team Collaboration (CTC) — Parallel Decision Paths
**Paper:** [arxiv.org/abs/2406.08979](https://arxiv.org/abs/2406.08979) | ChatDev lineage, Jun 2024

Multiple agent TEAMS propose + communicate decisions in parallel → explore multiple solution paths simultaneously instead of single waterfall chain.

### Lyra Adoption
- **Parallel solution exploration:** For architecture/design tasks, spawn 3 teams → each proposes different approach → compare and synthesize
- **Not just parallel agents — parallel TEAMS:** Each team has its own planner + coder + reviewer

---

## 11. CollabCoder — Plan-Code Co-Evolution
**Paper:** [arxiv.org/abs/2604.13946](https://arxiv.org/abs/2604.13946) | Apr 2026

Plan module + code module co-evolve via collaborative decision process. Picks which to run during debugging. Matches/beats SOTA at lower compute; gains grow with task difficulty.

### Lyra Adoption
- **Co-evolution pattern:** Planner and Executor improve each other, not just Planner→Executor one-way
- **Dynamic phase selection:** Agent decides whether to re-plan or re-execute based on failure type

---

## 12. MARS² — Multi-Agent Tree Search via RL
**Paper:** [arxiv.org/abs/2604.14564](https://arxiv.org/abs/2604.14564) | Apr 2026

Multiple independently-optimized agents collaborate inside a shared, LEARNABLE tree-structured search environment. Bridges planning/tree-search + swarm + coding.

### Lyra Adoption
- **Learned search policy:** MCTS with agents that improve at navigating the search tree over time
- **Shared search environment** with independent agent optimization

---

## 13. ETI — Explicit Trait Inference for Coordination
**Paper:** [arxiv.org/abs/2604.19278](https://arxiv.org/abs/2604.19278) | USC/Amazon, Apr 2026

Agents infer + track partner traits (warmth/trust & competence/skill) from interaction history. Cuts payoff loss 45-77%, +3-29% on MultiAgentBench.

### Lyra Adoption
- **Agent reputation tracking:** Track which agents are reliable for which task types
- **Dynamic team formation:** Assign agents to teams based on complementary traits
- **Trust calibration:** Don't trust an agent that's been unreliable on similar tasks

---

## 14. DITS — Data Influence-Oriented Tree Search
**Paper:** [arxiv.org/abs/2502.00955](https://arxiv.org/abs/2502.00955) | Feb 2025

Improves MCTS-based synthetic-data generation for self-training MAS. Guides tree search + data selection with INFLUENCE scores (not just Q-values).

### Lyra Adoption
- **Influence-weighted replay:** When replaying past trajectories for learning, weight by influence on outcomes
- **Data selection for skill training:** Not all past experiences are equal — select high-influence ones

---

## 15. MHGPO — Heterogeneous-Group RL for Multi-Agent Search
**Paper:** [arxiv.org/abs/2506.02718](https://arxiv.org/abs/2506.02718) | Mid-2025

Trains multi-agent search systems end-to-end. Multi-Agent Heterogeneous Group Policy Optimization estimates relative advantages across heterogeneous rollout groups. Avoids MAPPO's large critic networks.

### Lyra Adoption
- **Heterogeneous group training:** Different agent roles trained with role-specific advantages
- **Scalable critic:** Avoid large centralized critic — use relative advantage within role groups

---

## 16. Cultural-Alignment Debate — Dynamic Self-Reflection vs Debate Switching
**Paper:** [arxiv.org/abs/2505.24671](https://arxiv.org/abs/2505.24671) | Ki et al., Mid-2025

Two-agent debate with DYNAMIC SWITCHING between self-reflection and debate per turn. The switching mechanism is the transferable insight.

### Lyra Adoption
- **Dynamic mode switching:** Agent decides per-turn whether to self-reflect or debate with peer
- **Cost-quality trade-off:** Self-reflection is cheaper; debate is more thorough. Switch based on confidence.

---

## 17. GenesisFunc — Automated Function-Calling Training Data
**Paper:** [arxiv.org/abs/2605.28835](https://arxiv.org/abs/2605.28835) | Xu et al., Apr 2026

Automated multi-agent pipeline generating function-calling TRAINING DATA from reliable benchmark tools. Multi-stage evaluation for quality/diversity.

### Lyra Adoption
- **Synthetic tool-use data generation** for training Lyra's tool-calling on open-weight backends
- **Quality/diversity evaluation pipeline** for generated training data

---

## 18. DRT — Multi-Agent Thought-Sample Synthesis
**Paper:** [arxiv.org/abs/2412.17498](https://arxiv.org/abs/2412.17498) | Wang et al., Dec 2024

Multi-agent long-thought data-synthesis framework (literary translation domain). The transferable pattern: multi-agent thought-sample synthesis for complex reasoning tasks.

---

## Synthesis: Lyra Swarm Architecture Integration

```
┌────────────────────────────────────────────────────────────┐
│              Lyra Swarm Coordination Layer (§4.13)           │
│                                                              │
│  TOPOLOGY (GTD): Task-adaptive communication graph          │
│  • Research: all-to-all broadcast                            │
│  • Code review: small adversarial panel                      │
│  • Planning: tree decomposition                              │
│  • Cost-aware: sparser when budget constrained               │
│                                                              │
│  DEBATE QUALITY:                                             │
│  • Identity anonymization (2510.07517) — default ON          │
│  • ReTAS dialectical alignment (2604.19548) — all reviews    │
│  • RADAR omission-aware verification (2604.19005)            │
│  • ToD novelty assessment (2502.14767) — research output     │
│  • Dynamic self-reflect vs debate switching (2505.24671)     │
│                                                              │
│  RELIABILITY:                                                │
│  • Rogue agent monitoring (2502.05986) — swarm-wide monitor  │
│  • ErrorProbe attribution (2604.17658) — debug failures      │
│  • ETI trait tracking (2604.19278) — agent reputation        │
│                                                              │
│  LEARNING:                                                   │
│  • MAGEO experience→skill distillation (2604.19516)          │
│  • DITS influence-weighted replay (2502.00955)               │
│  • MARS² learned tree search (2604.14564)                    │
│  • Latent Agents internalization (2604.24881) — for routine  │
│                                                              │
│  EXECUTION:                                                  │
│  • CTC parallel team exploration (2406.08979)                │
│  • CollabCoder plan-code co-evolution (2604.13946)           │
│  • GenesisFunc tool-use data generation (2605.28835)         │
│  • MHGPO heterogeneous group training (2506.02718)           │
└────────────────────────────────────────────────────────────┘
```

## Implementation Priority

| Priority | Technique | Effort | Impact |
|----------|-----------|--------|--------|
| **P0** | Identity anonymization | Trivial | High |
| **P0** | ReTAS dialectical alignment | Low | High |
| **P0** | Rogue agent monitoring | Medium | Critical |
| **P1** | RADAR omission-aware verification | Medium | High |
| **P1** | ErrorProbe failure attribution | High | High |
| **P1** | MAGEO experience→skill | Medium | High |
| **P2** | GTD dynamic topology | High | Medium |
| **P2** | ETI agent reputation tracking | Medium | Medium |
| **P2** | Latent Agents for routine debates | High | Medium |
| **P3** | MARS² learned tree search | Very High | Medium |
| **P3** | CTC parallel team exploration | Medium | Medium |
