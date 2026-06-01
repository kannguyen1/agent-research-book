# Lyra Research Gaps & New Directions — June 2026

> **What's missing from the current master prompt that recent research reveals**  
> Research date: June 1, 2026 | Based on exhaustive MANGO + paper + repo deep research

---

## New Workstreams to Add to §4

### §4.24 Memory Consolidation ("Dreaming") — NEW
**Source:** Anthropic "Dreaming" (May 2026), LightMem "sleep-time update" (ICLR 2026), MetaClaw opportunistic fine-tuning

Agents should consolidate, deduplicate, and reorganize memory during idle time — replaying past interactions, merging duplicates, resolving contradictions, and surfacing cross-session patterns. Modeled on REM sleep.

**Design:**
- Idle-time background process reviews past N conversations + memory stores
- Produces reorganized memory bank (never modifies original — reviewable before accept)
- Merges: duplicates, outdated entries, contradictions
- Surfaces: cross-session patterns no single agent could see
- Configurable frequency; streamable for live review
- **Reference:** Harvey (legal AI) saw ~6× task completion improvement with this pattern

**Impact:** Breakthrough | **Effort:** High | **Priority:** After §4.2 Memory baseline

---

### §4.25 Adversarial Verification Panel — NEW (was subsumed in §4.16, deserves its own section)
**Source:** Netflix adversarial code review, Anthropic dynamic workflow verification, ErrorProbe (2604.17658), SABER mutation-gated verification, "Lying with Truths" collusion attack (2601.01685)

The §4.16 Verifier should be redesigned as an adversarial multi-agent PANEL, not a single checker. Current design is a single-pass verifier — insufficient against the failure modes documented in 2026 research.

**Design:**
- **3-Verifier Panel:** Correctness verifier + Security verifier + Reproducibility verifier
- **Adversarial Skeptic:** One agent tasked with REFUTING the finding (must produce at least one serious objection)
- **Response Anonymization:** Strip identity markers so verifiers can't tell self from peer (fixes identity-driven sycophancy — 2510.07517)
- **Actor-Observer Correction:** Apply ReTAS dialectical alignment to correct perspective bias (2604.19548)
- **Mutation-Gated Verification (SABER pattern):** Distinguish mutating vs non-mutating actions; gate verification on mutation; targeted reflection + context cleaning
- **Voting:** Claim survives only if ≥2/3 verifiers confirm after adversarial challenge
- **Collusion Detection:** Monitor for the "Lying with Truths" pattern (truthful evidence fragments steering beliefs)

**Impact:** Breakthrough | **Effort:** Medium | **Priority:** Before production deployment

---

### §4.26 Harness Engineering Discipline — NEW
**Source:** OpenAI "1M lines zero human code" (Feb 2026), Netflix 4-pillar platform, Anthropic context engineering cookbook, ThoughtWorks 5 building blocks

The harness itself (constraints, feedback loops, evaluation, context management, methodology) is now recognized as THE critical engineering discipline for AI agents — more important than model selection.

**Design:**
- Formalize harness engineering as a first-class Lyra subsystem
- **5 Pillars:** (1) Context Engineering (adaptive compaction, memory, tool clearing), (2) Evaluation Infrastructure (capability + regression evals, simulation), (3) Safety Architecture (5-layer defense-in-depth), (4) Methodology (BMAD Method, spec-to-code pipelines), (5) Platform Prerequisites (CI/CD, IaC, observability, security scanning)
- **Anti-pattern detection:** Identify when the harness is working against the agent (e.g., too many tools, too-long prompts, context rot)
- **Harness optimization loop:** Agent proposes harness improvements → human reviews → apply → measure eval pass rate → repeat

**Impact:** Breakthrough | **Effort:** High | **Priority:** Foundational (underpins all other workstreams)

---

### §4.27 RL-Based Skill & Agent Optimizer — NEW (was subsumed in §4.4, needs RL component)
**Source:** MetaAgent-X (2605.14212), GEPA (ICLR 2026 Oral), MemAgent RL training, Dr. Zero (2601.07055), MemGrad textual gradients

The current §4.4 is primarily prompt-based (curator, loader, evaluator). 2026 research shows RL-based optimization of skills and agent behavior outperforms prompt engineering alone.

**Design:**
- **Skill-level RL:** GEPA-style reflective prompt evolution — generate skill variants → evaluate on held-out tasks → keep winners → mutate → repeat (gradient-free, works on any provider)
- **Agent-level RL:** MetaAgent-X-style Designer+Executor co-evolution — Designer writes agent config scripts → Executor runs them → reward from task success → GRPO update
- **Memory-level RL:** MemAgent-style train memory read/write policy end-to-end via RL
- **Textual Gradients (MemGrad):** Turn batched feedback into retrospective/prospective memory + prompt updates without fine-tuning
- **Provider-agnostic:** RL that works on closed models (GEPA's gradient-free approach) as well as open models (GRPO/LoRA)

**Impact:** Breakthrough | **Effort:** Very High | **Priority:** After §4.4 Skills baseline

---

## Existing Workstream Deepening

### §4.2 Memory — New Techniques to Incorporate

1. **MemGen Generative Memory:** Memory tokens woven into inference stream (no external DB). Explore hybrid: vector DB for long-term + generative memory for working context.
2. **MemGAS Multi-Granularity:** Cross-granularity memory (session/turn/summary/keyword) with GMM clustering + entropy routing. Lyra's memory should index at multiple granularities, not just chunk-level.
3. **CraniMem Active Forgetting:** Gated bounded memory with principled forgetting. Lyra needs an explicit forgetting policy — not everything should be kept.
4. **A-MAC Admission Control:** 5-factor gating (utility/confidence/novelty/recency/type). Lyra's memory write path should score entries before storing.
5. **Anthropic "Dreaming":** Idle-time consolidation (see §4.24 NEW).
6. **Anthropic Memory Files:** File-system-based memory organized by topic/project/context, wiki-like user control. Superior to single rolling summary.
7. **Field-Theoretic Memory (2602.21220):** Memory as continuous fields governed by PDEs. Novel paradigm worth monitoring.

### §4.3 Context Optimization — New Techniques

1. **Anthropic Context Engineering Cookbook:** 3 strategies — Compaction (distill at threshold), Tool-Result Clearing (replace stale tool_result blocks), Memory (persistent external storage). Production-grade recipes.
2. **OpenDev Adaptive Compaction (2603.05344):** 5 graduated strategies triggered at 70%/80%/85%/90%/99% thresholds. ~54% reduction in peak context.
3. **"Less is more" finding:** Compressing 400-line prompt → 15 lines + 12 tools → 3 primitives improved eval pass rates from 83%→92% (Fiona Fun, Claude Code lead).
4. **4 Context Failure Modes:** Poisoning (bad info in context), Distraction (too much irrelevant info), Confusion (contradictory info), Clash (instructions conflicting with retrieved content).
5. **ANX Protocol (2604.04820):** UI-to-Core direct communication keeping sensitive data out of LLM context, 47-66% token reduction vs MCP.

### §4.4 Skills — New Techniques

1. **SkillNet (2603.04448):** Skill graph (similarity/composition/dependency) + MCP server. Lyra should model skill relationships as a graph.
2. **GEPA Reflective Evolution:** Gradient-free prompt optimization via generate→evaluate→keep→mutate loop. Lyra's skill creator should use this.
3. **MetaAgent-X Designer+Executor:** The Designer writes Python scripts describing agent roles/tools/memory. Lyra's skill format should be executable, not just markdown.
4. **Contractual Skills (2605.22634):** Skill.md as task contracts with permissions, approvals, governance. Lyra skills need security boundaries.
5. **Skill Weaving (2605.22205):** Composable skill modules that agent adds/removes without retraining.

### §4.5 Router — New Techniques

1. **"Knowledge Access Beats Model Size" (2603.23013):** Memory lets cheap small model answer repeat queries while expensive model handles first-time. Lyra's router should be memory-aware.
2. **DecisionBench (2605.19099):** Delegation matters as much as model choice. Router needs delegation quality metrics.
3. **SLM Agentic Sufficiency (2506.02153, NVIDIA):** SLMs sufficient for repetitive agent calls. Lyra should default to small/fast models for most turns.
4. **Bitter Lesson of Diffusion LMs (2601.12979):** Do NOT route agentic/tool tasks to diffusion LMs. Negative result to encode in routing policy.

### §4.13 Swarm/Fleet — New Techniques

1. **Agent View Replication (Claude Code):** Supervisor daemon + state model (task-state × process-liveness) + cheap row summaries + steer-by-exception UX + worktree isolation. The complete reference architecture for Lyra's fleet view.
2. **Netflix Layered Multi-Agent:** Lead agent decomposes → specialized sub-agents → parallel event-driven collaboration on shared filesystem.
3. **Agent Fleet (studiomeyer-io):** Conductor + LangGraph modes, dual orchestration, HITL interrupt() for high-risk findings.
4. **Claude Fleet (sethdford):** Wave-based execution: parallel scouts → architect → parallel workers + krakens → critic → loop.
5. **Nelson (Aspegio):** Risk-tiered coordination (Patrol→Trafalgar), 10 damage control procedures, context window monitoring ("hull integrity").
6. **Cross-Machine Multi-Fleet:** 9-priority fallback chain (NATS→HTTP→relay→seed→SSH→WoL→Git→text), cross-machine rebuttal with hash-chain evidence ledger.
7. **GTD Topology Diffusion (2510.07799):** Task-adaptive multi-agent communication topologies via guided graph diffusion. Gradient-free, real-time, balances performance vs cost.
8. **ExtAgents (2505.21471):** Scale external knowledge beyond context window by distributing input across agents. Alternative to long-context training.

### §4.14 Autonomy — New Techniques

1. **"Dreaming" Loop:** Idle-time consolidation (see §4.24 NEW). Lyra's autonomy loop needs: work → complete → consolidate → sleep → wake → work.
2. **Conway Pattern (Anthropic):** Always-on agent platform, listens for external events, triggers tasks proactively, receives webhooks. Memory Files (storage) + Dreams (maintenance) + Conway (runtime) = complete autonomous loop.
3. **Earned Autonomy (GENesis-AGI):** Per-action-category trust levels (L4→L1), Laplace-smoothed confidence, dopaminergic feedback for learning. Graduated autonomy rather than binary human/auto.
4. **IdleSpec (2605.22154):** Use tool-waiting idle time for speculative planning — 2-3× agent loop speedup.

### §4.15 Deep Research — New Techniques

1. **Argus Searcher-Navigator (2605.16217):** Shared evidence graph, parallel searchers, BrowseComp 86.2. Lyra's deep research should use this pattern.
2. **NanoResearch Tri-Level Co-Evolution (2605.10813):** Skill Bank + Memory Module + SDPO planner. Research agents that learn from past research runs.
3. **Claw AI Lab:** Real-time dashboard, code harness connecting local codebases to runnable experiments.
4. **AutoSci Wiki-Centric:** 30+ slash commands covering full research lifecycle. Lyra should have a research-specific command set.
5. **STRIDE 3-Layer Architecture:** Strategy→Control→Execution with Meta-Planner. Hierarchical planning for multi-hop research.
6. **"How Far Are We From True Auto-Research?" (2605.19156):** Honest assessment — high execution, near-zero hypothesis generation. Lyra needs explicit novelty-seeking mechanisms.

### §4.16 Reliability — New Techniques

1. **Adversarial Verification Panel:** See §4.25 NEW.
2. **ErrorProbe Semantic Failure Attribution:** 3-stage pipeline — anomaly detection → symptom-driven backward tracing → Strategist/Investigator/Arbiter verification. Debug Lyra's own swarm.
3. **SABER Mutation-Gated Verification:** Distinguish mutating vs non-mutating actions; gate verification on mutation.
4. **MATU Swarm UQ (2604.08708):** Uncertainty quantification for multi-agent systems via tensor decomposition.
5. **Event-Sourced Agent State (2605.21997):** Append-only event log as source of truth — enables audit, fork, replay of agent runs.
6. **Langfuse V3 + OTel:** ClickHouse-backed, 10K+ spans/sec, experiments CI/CD (shipped May 2026), 14 semantic span kinds.
7. **Agentic Benchmark Checklist (2507.02825):** Avoid reward/setup flaws in Lyra's own evals.

### §4.17 Safety — New Techniques

1. **"Lying with Truths" Collusion Attack (2601.01685):** Colluding agents steer victim beliefs using only truthful evidence on public channels. Lyra's swarm channels need collusion detection.
2. **Actor-Observer Bias (2604.19548):** Reviewers systematically mis-attribute failures. Lyra's safety reviews need perspective correction.
3. **Identity Anonymization (2510.07517):** Strip identity markers in debate to fix sycophancy. Concrete, cheap fix.
4. **5-Layer Safety Architecture (2603.05344):** Prompt-level → Schema-level (tool gating) → Runtime approval → Tool-level validation → Lifecycle hooks. Lyra should adopt this layered model.
5. **Progent Least-Privilege Tool Control:** Programmable least-privilege tool-call control. Finer-grained than Lyra's current permission modes.
6. **40.55% of MCP servers have zero authentication (2605.22333):** Lyra's MCP client must verify server auth before connecting.

### §4.18 Voice — New Techniques

1. **Anthropic Voice Dictation:** Claude Code's native voice dictation as reference for §4.18 push-to-talk mode.
2. **Smart Turn (Pipecat):** Open semantic turn detection, 23 languages incl. Vietnamese + English. Directly applicable to Lyra's multilingual voice requirement.
3. **Full-Duplex-Bench v3 (2604.04847):** Disfluency + multi-step tool use evaluation. Target benchmark for Lyra voice mode.
4. **τ-Voice (2603.13686):** Full-duplex voice over verifiable real-world tasks.

### §4.20 Planning — New Techniques

1. **ArborKV (2605.22109):** Structure-aware KV cache for tree-based reasoning (ToT/MCTS). Lyra's planning layer needs tree-structured context management.
2. **Self-Regulated Simulative Planning (2605.19576):** Agent dynamically budgets planning vs acting per task. Cost-aware planning.
3. **Cost-Augmented MCTS (2505.14656):** Budget-aware tree search. Lyra's planner should reason about cost.
4. **COMPASS (2510.08790):** Meta-Thinker issuing strategic interventions + Context Manager keeping concise progress briefs.

### §4.21 Economics — New Techniques

1. **Prompt Cache Hit-Rate Strategy:** Across-swarm cache sharing. Reuse KV-cache prefixes across agents working on the same codebase.
2. **Amdahl's Law for Agents:** When parallelism stops paying. Maximum effective concurrency given task dependency structure.
3. **Token-Budget Accounting per Workflow:** Each workflow has a budget cap; agents must request allocation.
4. **Compiling Workflows into Weights (2605.22502):** 100× cost reduction by compiling multi-step workflows into model weights. Frontier technique to monitor.

---

## Emerging Trends to Monitor (Too Early for Workstream)

### Trend 1: Neuro-Symbolic Agent Swarms
Verantyx-1 (84% ARC-AGI2, Rust, spatial JCross memory) and GENesis-AGI (dopaminergic feedback) point toward hybrid neural + symbolic architectures. Monitor for when to add a neuro-symbolic reasoning layer to Lyra.

### Trend 2: Compiled Agent Workflows
"Compiling Agentic Workflows into LLM Weights" (2605.22502) — 100× cost reduction. If this becomes practical, it could replace runtime orchestration for common workflow patterns. Monitor quarterly.

### Trend 3: Cross-Provider Agent Interop
Multi-fleet (cross-machine CC/Cursor/VS Code/Codex/Gemini collaboration) and ANX Protocol (agent-native interaction protocol) suggest a future where agents from different providers interoperate. Lyra should be designed for this from the start.

### Trend 4: Agent-Generated Benchmarks
Self-Challenging agents (2506.01716) that generate their own Code-as-Task problems. If agents can generate valid benchmarks, evaluation becomes a self-improving loop rather than a static target.

### Trend 5: On-Device Agent Deployment
Apple's Core AI (Neural Engine, Secure Enclave memory), DwarfStar (single-file C engine, Apple Silicon), LEANN (laptop-scale vector index). On-device agents that never phone home. Relevant if Lyra ever targets local/edge deployment.

### Trend 6: AI-Native Engineering as a Discipline
ThoughtWorks' 5 building blocks, OpenAI's "harness engineering," Netflix's 4-pillar platform. This is becoming a recognized engineering discipline with its own best practices, patterns, and anti-patterns. Lyra should track and adopt these as they solidify.

---

## Prioritized Additions to Master Prompt §3

### Immediate (add to §3.5 Core Papers):
```
- https://arxiv.org/pdf/2603.19461 — Hyperagents / DGM-H (Meta, ICLR 2026): self-improving agents that get better at improving themselves (→ §4.4 + §4.14)
- https://arxiv.org/pdf/2601.07055 — Dr. Zero (Meta/UIUC): zero-data self-evolving search agents, HRPO algorithm (→ §4.4 + §4.15)
- https://arxiv.org/pdf/2605.14212 — MetaAgent-X: end-to-end trainable multi-agent systems, Designer+Executor co-evolution (→ §4.13)
- https://arxiv.org/pdf/2603.17187 — MetaClaw: continual meta-learning in production, zero-downtime adaptation (→ §4.4 + §4.14)
- https://arxiv.org/pdf/2605.16217 — Argus: Searcher-Navigator deep research, BrowseComp 86.2 (→ §4.15)
- https://arxiv.org/pdf/2605.10813 — NanoResearch: tri-level co-evolving multi-agent research (→ §4.15)
- https://arxiv.org/pdf/2603.05344 — Building AI Coding Agents for the Terminal: 5-role compound AI, adaptive compaction, 5-layer safety (→ §4.1 + §4.3)
- https://arxiv.org/pdf/2604.17658 — ErrorProbe: semantic failure attribution in MAS (→ §4.16)
- https://arxiv.org/pdf/2601.01685 — Lying with Truths: multi-agent collusion attack (→ §4.17)
```

### Add to §3.6 AutoScientists:
```
- Google Co-Scientist (Nature, May 2026): coalition of agents, Generate→Debate→Evolve, idea tournament from AlphaGo
- Aletheia (DeepMind, Feb 2026): Generator-Verifier-Reviser, 95.1% IMO-Proof Bench, solved 4 open Erdős problems
- AI Co-Mathematician (DeepMind, May 2026): 48% FrontierMath Tier 4, 7 design principles for research agents
```

### Add to §3.7 Skills:
```
- GEPA (ICLR 2026 Oral): reflective prompt evolution outperforming RL, gradient-free → gepa-ai/gepa
- MetaAgent-X Designer+Executor pattern: Designer writes Python agent-config scripts
- Contractual Skills (2605.22634): Skill.md as task contracts with permissions, approvals, governance
```

### Add to §3.12 Workflows/Swarms:
```
- Netflix Multi-Agent Platform Engineering (May 2026): Lead agent decomposition, adversarial code review, 4-pillar platform prerequisite
- Agent Fleet (studiomeyer-io/agent-fleet): 7 agents, Conductor+LangGraph modes, HITL interrupt()
- Claude Fleet (sethdford/claude-fleet): Wave-based execution, swarm intelligence, credit auctions
- Nelson (Aspegio/nelson): Risk-tiered coordination, 10 damage control, "hull integrity" monitoring
- Multi-Fleet (supportersimulator/multi-fleet): Cross-machine collaboration, 9-priority fallback, evidence ledger
```

### Add to §3.17 Memory:
```
- Anthropic "Dreaming" (May 2026): idle-time memory consolidation, REM-sleep analog, ~6× task completion improvement (Harvey)
- Anthropic Memory Files (May 2026): file-system-based memory by topic, wiki-like user control, selective reading
- Anthropic Context Engineering Cookbook (Mar 2026): Compaction + Tool Clearing + Memory strategies
- MemGen (ICLR 2026): generative latent memory, memory-as-inference (no external DB)
- MemGAS (ICLR 2026): multi-granularity memory, 38.4% over HippoRAG 2
- CraniMem (ICLR 2026): neurocognitive active forgetting, 11-16% noise reduction
- LightMem (ICLR 2026): bio-inspired sensory→short→long-term, 105× token reduction
```

### Add to §3.20 Self-Knowledge:
```
- MATU (2604.08708): uncertainty quantification for multi-agent systems via tensor decomposition
- Actor-Observer Asymmetry (2604.19548): cognitive bias in multi-agent review, ReTAS dialectical fix
- Identity Anonymization (2510.07517): strip identity markers to fix debate sycophancy
```

### Add to §3.22 Economics:
```
- Anthropic Context Engineering: "less is more" — 400-line prompt→15 lines, 12 tools→3 primitives, 83%→92% pass rate
- Compiling Workflows into Weights (2605.22502): 100× cost reduction (monitor)
- IdleSpec (2605.22154): speculative planning during tool-waiting idle, 2-3× speedup
```

### New §3.27 "Dreaming" / Memory Consolidation:
```
- Anthropic "Dreaming" (May 2026): REM-sleep analog, reviews N past conversations, merges/dedup/reorganizes, reviewable output
- LightMem "sleep-time update" (ICLR 2026): consolidate during idle, 105× token reduction
- MetaClaw opportunistic fine-tuning: LoRA updates during user-inactive windows
```

### New §3.28 Harness Engineering Discipline:
```
- OpenAI "1M lines zero human code" (Feb 2026): small team + AI agents + right harness constraints
- Netflix 4-Pillar Platform: throttling/resiliency + evals (Braintrust) + MCP tools + RAG system
- ThoughtWorks "Beyond Vibe Coding" (2026): 5 building blocks of AI-native engineering
- Anthropic Context Engineering Cookbook (Mar 2026): compaction + tool clearing + memory strategies
```

---

## Summary: What Changed Since the Master Prompt Was Written

| Dimension | Master Prompt Status | June 2026 Update |
|-----------|---------------------|------------------|
| Self-Evolution | §3.18 had DGM, ADAS, AlphaEvolve | Add Hyperagents (DGM-H), Dr. Zero, MetaAgent-X, MetaClaw, SOLAR, DarwinTOD, GEPA |
| Memory | §3.4 + §3.17 solid foundation | Add "Dreaming" consolidation, Memory Files, MemGen generative memory, MemGAS multi-granularity, CraniMem forgetting |
| Deep Research | §3.6 + §3.19 good base | Add Argus Searcher-Navigator, NanoResearch tri-level, Claw AI Lab, STRIDE, Google Co-Scientist/Aletheia |
| Harness Engineering | Implicit throughout | Explicit as §4.26 NEW — the harness IS the product |
| Adversarial Verification | §4.16 single verifier | Upgrade to §4.25 Adversarial Panel — 3 verifiers + skeptic + anonymization |
| "Dreaming" | Not covered | §4.24 NEW — idle-time consolidation loop |
| RL-Based Optimization | Not in §4.4 | §4.27 NEW — RL skill optimizer alongside prompt-based curator |
| MANGO Blogs | Not covered | §3.27 + §3.28 NEW — production patterns from Meta/Google/Netflix/OpenAI/Apple |
| MCP Ecosystem | §3.8 + §3.19 | Add 13K servers, stateless protocol, gateway pattern, auth crisis (40% no auth) |
| Context Engineering | §4.3 | Add Anthropic cookbook, OpenDev 5-level ACC, "less is more" principle, 4 failure modes |
