# 99 — Lyra Paper-Set Synthesis: What 22 Frontier Papers Tell Us About Agent Engineering in 2026

**Context.** This synthesis ties together the 22 paper-grounded deep-dives in files [77](77-meta-tts-agentic-coding.md) through [98](98-diversity-collapse-mas.md). The papers were selected by the Lyra project team as the primary literature backing the project's design choices. Considered together, they capture the **technical state of agent and harness engineering as of Q1–Q2 2026** — what works, what does not, where the open frontiers are, and how the pieces fit into an integrated stack.

## The 22 Papers at a Glance

| # | Paper | Org | Year | One-line claim |
|---|---|---|---|---|
| [77](77-meta-tts-agentic-coding.md) | Meta TTS for Agentic Coding | Meta SI Labs et al. | 2026 | Rollout summaries + RTV + PDR = +7 to +12 pp on SWE/Terminal-Bench |
| [78](78-ngc-neural-garbage-collection.md) | Neural Garbage Collection | Stanford | 2026 | RL-train the LM to forget while reasoning; 2–4× KV cache compression |
| [79](79-skill-rag.md) | Skill-RAG | UMich/UBC/Rutgers | 2026 | Hidden-state prober + 4-skill router (rewrite/decompose/focus/exit) for adaptive RAG |
| [80](80-knowrl.md) | KnowRL | Zhejiang Univ. | 2025 | Knowledge-aware RL reward; cuts hallucination at training time |
| [81](81-reasoningbank.md) | ReasoningBank + MaTTS | Google Research | 2025 | Memory of reasoning patterns + memory-aware test-time scaling |
| [82](82-poisonedrag.md) | PoisonedRAG | USENIX Security | 2024/25 | 5 crafted docs in a million-doc corpus flip RAG answers with ~97% success |
| [83](83-semaclaw-deep.md) | SemaClaw | Midea AIRC | 2026 | Generic personal-AI agent built around an event-facade harness |
| [84](84-swe-search-mcts.md) | SWE-Search MCTS | Antoniades et al. (ICLR 2025) | 2024/25 | Intra-attempt MCTS over agent action trees; +23% mean relative on SWE-Bench Lite |
| [85](85-alphaevolve.md) | AlphaEvolve | Google DeepMind | 2025 | Evolutionary coding agent; 4×4 matmul in 48 mults (vs 49); real datacenter wins |
| [86](86-frugalgpt.md) | FrugalGPT | Stanford | 2023 | Cascade routing + completion cache cuts cost up to 98% at quality parity |
| [87](87-routellm.md) | RouteLLM | UC Berkeley / LMSYS | 2024 | Preference-data router from Chatbot Arena; CPT(50%) 13.4% strong calls on MT-Bench |
| [88](88-confidence-driven-router.md) | Confidence-Driven Router | USC / Amazon AI | 2025 | Semantic-entropy routing; lowest API cost at CPT(80%), highest judge quality |
| [89](89-voyager-deep.md) | Voyager | NVIDIA / Caltech / UT-Austin (TMLR 2024) | 2023/24 | Auto-curriculum + iterative code prompting + skill library; 3.3× tech-tree milestones |
| [90](90-reflexion-deep.md) | Reflexion | Northeastern / MIT (NeurIPS 2023) | 2023 | Verbal RL via episodic reflections; HumanEval 91% pass@1 with GPT-4 |
| [91](91-metagpt-deep.md) | MetaGPT | Hong et al. (ICLR 2024 Oral) | 2023/24 | SDLC SOPs as multi-agent message routing + structured artifacts; 3.75 executability |
| [92](92-chatdev.md) | ChatDev | Tsinghua / OpenBMB (ACL 2024) | 2023/24 | Chat-chain SDLC + communicative dehallucination; 0.88 executability with ChatGPT-3.5 |
| [93](93-dspy.md) | DSPy | Stanford (ICLR 2024) | 2023/24 | Declarative LM pipelines: signatures + modules + teleprompters that compile prompts |
| [94](94-eagle3-spec-decoding.md) | EAGLE-3 | Li et al. (NeurIPS 2025) | 2025 | TTT speculative decoding; ~6.5× single-stream speedup; lossless distribution |
| [95](95-osworld.md) | OSWorld | Xie et al. (NeurIPS 2024) | 2024 | 369 real-OS tasks; best agent 12.2% vs human 72.4%; canonical computer-use benchmark |
| [96](96-gdpval.md) | GDPval | OpenAI | 2025 | 1,320 tasks across 44 occupations × 9 GDP sectors; ~40% win-rate vs. human experts |
| [97](97-qwen-prm.md) | Qwen2.5-Math PRM Lessons | Qwen Team / Alibaba | 2025 | MC labels produce value models, not verifiers; consensus filter is the practical recipe |
| [98](98-diversity-collapse-mas.md) | Diversity Collapse in MAS | NUS / CUHK-SZ (ACL 2026 Findings) | 2026 | MAS interaction topologies collapse diversity; NGT + subgroups + vertical mix mitigate |

**Temporal spread:** 2023–2026, with the heaviest concentration in 2024–2025. **Scale of contribution:** breakthrough algorithms (Meta TTS, NGC, AlphaEvolve, Diversity Collapse), canonical architectural references (Reflexion, Voyager, MetaGPT, ChatDev, DSPy, FrugalGPT), infrastructure and benchmarks (OSWorld, GDPval, Qwen PRM), and deployment accelerators (RouteLLM, Confidence-Driven Router, EAGLE-3).

## Ten Cross-Cutting Themes

### Theme 1 — Test-Time Scaling Is the New Training-Time Scaling

Five papers attack test-time scaling (TTS) from complementary angles, and together they define a new paradigm: **spend inference compute, not training compute, to lift quality.**

- **Meta TTS ([77](77-meta-tts-agentic-coding.md)):** The cleanest TTS formulation. Represent prior rollouts as compact summaries. Select the best via RTV (Reference-Transcript-Verifier). Refine via PDR (Parallel-Distill-Refine) by conditioning the next iteration on compressed prior outcomes. +7 to +12 pp on SWE/Terminal-Bench. The key insight: TTS is a **representation problem** — you need a compact, comparable summary of what was tried and what worked.
- **SWE-Search ([84](84-swe-search-mcts.md)):** MCTS over action trees within a single attempt. +23% mean relative on SWE-Bench Lite. TTS at the action level rather than the rollout level — search within a trajectory, not across trajectories.
- **AlphaEvolve ([85](85-alphaevolve.md)):** Population-based evolutionary search over programs. Cracks a 56-year-old algorithmic frontier (4×4 matrix multiplication in 48 multiplications vs. the previous record of 49). TTS at the algorithm-discovery level — maintain a population of candidate programs, mutate, select, and iterate.
- **Reflexion ([90](90-reflexion-deep.md)) and ReasoningBank ([81](81-reasoningbank.md)):** Sequential refinement via verbal reflection. Reflexion is single-agent, trial-local; ReasoningBank is memory-extended, with persistent storage and retrieval of reasoning patterns.

**The pattern across all five:** (a) a **representation** of prior compute (summary, tree node, program, reflection, reasoning pattern), (b) a **selection mechanism** over those representations (RTV, UCT, evolutionary fitness, evaluator, embedding similarity), and (c) a **reuse mechanism** that injects selected items into the next round (PDR refinement context, MCTS expansion, mutation prompt, episodic memory, retrieved pattern). The representation-selection-reuse triad is the architectural invariant of test-time scaling.

**For harness engineering:** TTS is now a harness-level lever, not a model-level lever. A harness that exposes a "think harder" knob — trading 2–10× inference compute for 5–30 pp of quality lift — delivers impact comparable to a base-model generation jump, without retraining. This is the single most important architectural trend in the 22-paper set.

### Theme 2 — Memory Is Now a Trainable, Multi-Layer Substrate

Three radically different memory architectures appear in the corpus, and they are not competitors — they are layers of a memory stack:

| Paper | Memory Location | Unit of Memory | Update Mechanism |
|-------|----------------|----------------|-----------------|
| **NGC ([78](78-ngc-neural-garbage-collection.md))** | Inside the model's KV cache | Token activations (evicted or kept) | RL during training — the LM learns its own eviction policy |
| **Reflexion ([90](90-reflexion-deep.md))** | In-context (episodic buffer) | Verbal reflections | Append after each trial, prune to last k |
| **ReasoningBank ([81](81-reasoningbank.md))** | External database | Reasoning patterns / lessons | Append on episode end, retrieve by embedding similarity |

**NGC** is the most radical: the model learns to evict its own KV cache as a discrete action, jointly with reasoning, from outcome-only RL reward. This collapses the separation between "what to remember" (an engineer-written heuristic) and "what to compute" (a learned function). The implication for 2027–2028: future LMs may not need external context-compaction harnesses — they will compress natively.

**ReasoningBank and Reflexion** remain external because (a) most teams cannot retrain frontier models, (b) external memory is inspectable, shareable across users and sessions, and persistable across model versions, and (c) external memory enables cross-episode learning that in-context memory cannot achieve due to context window limits.

**The three-layer memory stack (emerging from the corpus):**
1. **In-cache (NGC):** Transient, high-bandwidth, learned — for within-episode working memory.
2. **In-context (Reflexion):** Episodic, verbal, FIFO — for within-campaign learning across a few trials.
3. **External (ReasoningBank, claude-mem):** Persistent, indexed, cross-session — for lifelong agent learning.

### Theme 3 — Routing Is the Three-Generation Cost Lever

Four papers define the routing arc, and a fifth provides the inference-side complement:

1. **Heuristic cascades** (FrugalGPT [86], 2023): Cheap → expensive sequential routing with hand-tuned scoring thresholds. ~98% cost reduction at quality parity in batch QA. The first demonstration that routing is economically viable.

2. **Learned routers** (RouteLLM [87], 2024): Binary classifier trained on Chatbot Arena human preferences. CPT(50%) 13.4% strong calls on MT-Bench — ~86.6% of traffic to the weak model while recovering half the quality gap. The first demonstration that routing can be learned from data rather than hand-tuned.

3. **Calibration-based routers** (Confidence-Driven Router [88], 2025): Semantic entropy as the routing signal — no human labels needed. Lowest API cost at CPT(80%) on MT-Bench ($3.74) and highest judge-assessed quality at matched CPT tiers. The arc completes: heuristic → learned from humans → learned from model self-uncertainty.

4. **Inference acceleration** (EAGLE-3 [94], 2025): Speculative decoding as an orthogonal cost lever. ~6.5× single-stream speedup, lossless distribution. Composable with routing — route to the right model, then accelerate its inference.

**These compose multiplicatively.** A harness using routing + spec decoding + caching can ship the same quality at ~10× lower cost than naive single-model serving. For self-hosted deployments, this is the difference between viable and infeasible at production scale. For harness engineering, routing is no longer optional — every harness in 2026 is implicitly or explicitly an LLM router.

### Theme 4 — Skills Are the Unit of Capability Composition

Four papers center on skills as the abstraction, with different definitions but a shared architectural commitment: **a skill is a named, scoped, composable, callable capability with a contract.**

- **Voyager ([89](89-voyager-deep.md)):** Skills are verified Mineflayer JavaScript programs. The curriculum proposes tasks; the skill library retrieves and composes past solutions. Code-as-action enables composition, parameterization, and abstraction. The diamond tools milestone required the full system.
- **Skill-RAG ([79](79-skill-rag.md)):** Skills are retrieval actions (rewrite query, decompose question, focus on passage, exit with "I don't know"). A hidden-state prober selects which skill to invoke. The skill is the routing decision for RAG.
- **DSPy ([93](93-dspy.md)):** Skills are declarative modules with typed signatures. A teleprompter compiles the module's prompts and demonstrations from data. The skill is a compilable LM call.
- **Atomic Skills ([68](68-atomic-skills-scaling-coding-agents.md)):** Skills are RL-trained atomic coding policies. The skill is a trained behavior, not a prompt or a code snippet.

**The architectural convergence:** skills + memory + routing + verification = the four substrates of every modern agent harness. None of these existed as named first-class concepts in 2022. All four are mature design vocabulary by 2026. The Voyager template — retrieve skills, compose them, execute, verify, store the result — is the standard architecture for self-improving agent systems.

### Theme 5 — RAG Is an Active Attack Surface

Three papers triangulate the RAG-security frontier, and their combined finding is that **the harness layer is the only place to defend against retrieval-time attacks:**

- **PoisonedRAG ([82](82-poisonedrag.md)):** 5 crafted documents in a million-doc corpus flip 97% of NQ answers with PaLM2. The attack is invisible to retrievers (documents are designed to score high on embedding similarity) and to models (documents look semantically perfect). Models cannot detect poisoned context; retrievers cannot detect poisoned documents. Defense lives in the harness — corpus integrity verification, provenance tracking, perplexity filtering, ensemble retrievers, and verifier loops that disagree with retrieved content.
- **Skill-RAG ([79](79-skill-rag.md)):** Partial defense via failure-aware routing — the "exit" skill avoids confidently wrong answers. Does not detect poisoning; reduces the blast radius when retrieval is unreliable.
- **KnowRL ([80](80-knowrl.md)):** Orthogonal defense — train the model to know its knowledge boundary, reducing reliance on retrieved (potentially poisoned) content. Does not prevent poisoning; makes the model less vulnerable to it.

**The architectural lesson:** PoisonedRAG-class attacks are a harness-layer problem. The model and retriever are both vulnerable; the harness must provide defense-in-depth through integrity checks, provenance verification, and disagreement detection.

### Theme 6 — Multi-Agent Systems Collapse Diversity by Default

Three papers expose the dark side of multi-agent systems, and together they define a spectrum from convergence (good for structured tasks) to collapse (bad for creative tasks):

- **MetaGPT ([91](91-metagpt-deep.md)):** SOPs as agent communication — succeeds by **constraining** the solution space. For well-specified software tasks, constraint is beneficial. The role DAG, artifact schemas, and pub/sub routing enforce coherence at the cost of exploration.
- **ChatDev ([92](92-chatdev.md)):** Chat-chain SDLC with dyadic dialogues — same compositional pattern, different protocol. For ambiguous requirements, CDH (interrogate before generate) adds structure that prevents hallucination. The dialogue format enables clarification that artifact-only approaches miss.
- **Diversity Collapse ([98](98-diversity-collapse-mas.md)):** The empirical counter to "more agents = more diversity." Across 10K+ proposals, interaction topologies suppress diversity: Vendi/N drops from 1.03 to 0.47 as group size grows. Authority structures suppress diverse output (Leader-Led Vendi 6.93 vs. Horizontal 8.08). Dense connectivity accelerates premature consensus.

**The synthesis: task divergence determines architecture.** For **convergent** tasks (build this app, write this test, solve this equation), MetaGPT/ChatDev-style structure helps — coordination and role specialization improve output quality. For **divergent** tasks (generate ideas, propose hypotheses, brainstorm), the same structure causes premature consensus — adopt NGT private-writing phases, subgroup decomposition, vertical persona mixes, and explicit explorer/judge role separation.

### Theme 7 — Evaluation Has Caught Up to the Frontier

Two benchmarks and one infrastructure paper define the 2025–2026 evaluation landscape:

- **OSWorld ([95](95-osworld.md)):** 369 real Ubuntu desktop tasks, 134 evaluators, execution-based scoring. Best agent 12.2% vs. human 72.4%. The ~6× gap is a calibrated measure of how far computer-use agents are from human-level control. OSWorld has become the default referent for end-to-end OS GUI/CLI evaluation.

- **GDPval ([96](96-gdpval.md)):** 1,320 tasks across 44 occupations × 9 GDP sectors. Pairwise human-vs-AI expert judgments. Frontier models win-or-tie ~40–48% against professionals with ~14 years experience. The "naive speedup is 90× but realized speedup is 1.1–1.4×" finding is the most important economic insight in the corpus.

- **Qwen PRM Lessons ([97](97-qwen-prm.md)):** When training process reward models, LLM-as-judge step labels actively harm BoN performance. MC labels produce value models, not verifiers. The consensus filter (keep only where MC and judge agree on first-error location) is the practical recipe. **The bitter lesson:** naive evaluator pipelines are silently worse than no pipeline — a PRM optimized on the wrong metric will silently regress on the metric you actually care about.

**For harness design:** Every production harness needs (a) trajectory-level evaluation (LLM-as-judge with consensus filtering), (b) sector-grounded value targets (GDPval-style), (c) execution-based scoring (OSWorld-style), and (d) careful PRM/evaluator design that reports both response-level and step-level metrics.

### Theme 8 — Self-Improving Agents Move from Research to Deployment

Three papers stake out the self-improvement frontier, and together they define the necessary and sufficient conditions:

- **AlphaEvolve ([85](85-alphaevolve.md)):** Gemini-based evolutionary coding agent. Cracks open algorithmic problems, real datacenter wins. The architecture: population of programs, mutation operators, evaluator ensemble, selection. All four legs present.
- **ReasoningBank ([81](81-reasoningbank.md)):** Agents grow a memory of reasoning patterns across episodes. Retrieves relevant patterns at test time. The architecture: curriculum (implicit in task sequence), memory (reasoning pattern store), verification (task outcome), composition (retrieved patterns guide future reasoning). Three of four legs explicitly present; plugs into existing curriculum + verification.
- **Voyager ([89](89-voyager-deep.md)):** The original self-improvement template. Curriculum proposes, skills are retrieved, code is generated and verified, verified code is stored. All four legs present.

**The invariant across all three:** **self-improvement = curriculum + memory + verification + composition.** Remove any one leg and the agent stops improving. AlphaEvolve has all four (evolutionary curriculum, program archive, evaluator ensemble, mutation composition). Voyager has all four. ReasoningBank focuses on memory but plugs into existing curriculum + verification. This is the most important architectural invariant for self-improving agent design.

### Theme 9 — Inference Economics Are Now a First-Class Harness Concern

Combine the routing papers (FrugalGPT, RouteLLM, Confidence-Driven Router, EAGLE-3) with the TTS papers (Meta TTS, SWE-Search, AlphaEvolve), and a clear economic picture emerges:

- **TTS adds 2–10× inference compute per task** to lift quality 5–30 pp.
- **Routing + spec decoding cuts inference compute 5–10×** at quality parity.

**The net:** In 2026, a well-built harness can deliver approximately one generation of base-model quality lift at roughly the cost of naive single-model deployment, by combining cost-cutters (routing + spec decoding) and quality-lifters (TTS). This is roughly the magnitude of a frontier-model release — achieved through software architecture, not model training.

**For harness design:** The harness is now the cost-quality optimization surface. For deployments with a fixed quality target, the designer's job is to find the routing + TTS combination that minimizes cost. For deployments with a fixed cost budget, the job is to find the combination that maximizes quality. This was not true in 2024; it is true in 2026.

### Theme 10 — Declarative Pipelines and Free-Form Agents Are Not Opposites

DSPy ([93](93-dspy.md)) represents the declarative camp: explicit signatures, composable modules, compiled prompts from data. Free-form agents (Claude Code, Cursor, CrewAI) work in the opposite direction: a single agent loop with tools, prompted in natural language, no compilation step. Both work; both are deployed in production.

**The synthesis:** Declarative pipelines win when the task is **stable, repeated, and evaluable** (extraction pipelines, classification, multi-hop QA). Free-form agents win when the task is **novel, exploratory, and hard to spec** (debugging, research, creative work). The two are increasingly **stacked** — DSPy compiles the inner predicates that a free-form agent calls as tools. A LangChain agent might use a DSPy-compiled RAG module for retrieval and a free-form ReAct loop for planning. The stack is: compiled LM calls inside orchestrated agent loops inside a harness that manages state, memory, and verification.

## Five Emergent Stack Patterns

### Pattern 1 — The TTS Stack (Meta TTS–descendant)

```
Frontier model (multiple parallel rollouts, fresh environments)
  ↓
Compact rollout summaries (representation step)
  ↓
RTV selection (top-k summaries by quality score)
  ↓
PDR refinement context (selected summaries injected into next prompt)
  ↓
Iteration-2 rollouts (conditioned on prior learning)
  ↓
Final RTV → single best output
```
**Adopters:** Lyra, gstack-style 7-phase sprints, frontier coding agents with iterative refinement.

### Pattern 2 — The Economy-Aware Stack (FrugalGPT → RouteLLM → EAGLE-3)

```
Query
  ↓
Router (RouteLLM / Confidence-Driven) → [route to weak OR strong]
  ↓
Spec-decoded model inference (EAGLE-3 accelerated)
  ↓
[If completed cache hit] → cached response (FrugalGPT cache layer)
  ↓
Response
```
**Adopters:** Any production deployment serving >10K requests/day.

### Pattern 3 — The Skill-Library Stack (Voyager-descendant)

```
Task
  ↓
Curriculum proposes (what to do next)
  ↓
Skill retrieval (top-k similar past skills by embedding)
  ↓
Code generation (conditioned on retrieved skills)
  ↓
Execute + verify (run code, check outcome)
  ↓
[Success] → save to library; [Failure] → reflect, retry (≤4 rounds)
```
**Adopters:** gstack (23 specialist skills), Atomic Skills, Voyager itself, Multica skill workspaces, modern codebase agents.

### Pattern 4 — The MAS-with-Diversity-Protection Stack (post–Diversity Collapse)

```
Open-ended task
  ↓
NGT private writing phase (independent ideation, no cross-talk)
  ↓
Subgroup decomposition (partition agents, rotating membership)
  ↓
Subgroup deliberation (vertical persona mix: mixed seniority)
  ↓
Cross-subgroup synthesis (Leader channels, Explorer injects, Judge evaluates)
  ↓
Final proposal
```
**Adopters:** Diversity-collapse-aware MAS (still rare in 2026, but the prescriptions are now documented and validated).

### Pattern 5 — The Evaluation Harness (Qwen PRM + Reflexion + OSWorld/GDPval)

```
Agent trajectory / output
  ↓
Step-level scoring (PRM with consensus-filtered labels)
  ↓
Response-level aggregation (appropriate scoring rule for training semantics)
  ↓
[Score above threshold] → ship
[Below threshold] → reflect (Reflexion-style verbal diagnosis) → retry
  ↓
Periodic recalibration against human judgments (GDPval expert pairs, OSWorld human baseline)
```
**Adopters:** Any production harness with verifier loops; Lyra's evaluator pipeline; frontier-lab internal evaluation.

## Three Open Questions Left by These Papers

**1. How do TTS, MAS, and skill libraries compose?** Each paper takes one axis as primary. No paper answers what happens when you stack RTV (across-rollout TTS) on top of MCTS (within-rollout TTS) on top of MetaGPT-style MAS on top of a Voyager-style skill library. The combinatorics of harness components is the open frontier — each layer adds quality but also adds cost, latency, and complexity. The optimal composition for a given task, budget, and latency constraint is unknown.

**2. Where are the diversity-collapse mitigations validated end-to-end?** Diversity Collapse ([98](98-diversity-collapse-mas.md)) prescribes NGT + Subgroups + Vertical persona mixes. The paper validates these at the proposal-generation level. Nobody has yet shown an end-to-end MAS coding agent that uses these mitigations and beats a single-agent baseline on a real software engineering task. The prescriptions are theoretically sound and empirically supported at the ideation level but operationally unproven in production MAS deployments.

**3. Can self-improvement compound across N rounds?** AlphaEvolve, ReasoningBank, and Voyager all show one round of self-improvement. None show that N sequential rounds continue to compound. Curriculum saturation (the agent runs out of novel, feasible tasks), memory bloat (the skill library or reasoning bank accumulates redundant, obsolete, or low-quality entries), and skill-library decay (stored skills rot when the environment changes) are real effects. The paradigm of "set it running and come back in 6 months" remains aspirational.

## Recommended Reading Order

**If you have 2 hours:**
1. [77-meta-tts-agentic-coding](77-meta-tts-agentic-coding.md) — the cleanest TTS paper, sets the frame
2. [98-diversity-collapse-mas](98-diversity-collapse-mas.md) — the most consequential MAS finding
3. [81-reasoningbank](81-reasoningbank.md) — the principled memory architecture
4. [82-poisonedrag](82-poisonedrag.md) — the canonical RAG threat model

**If you have a weekend:** The four above, plus the canonical references — [89-voyager-deep](89-voyager-deep.md), [90-reflexion-deep](90-reflexion-deep.md), [91-metagpt-deep](91-metagpt-deep.md), [92-chatdev](92-chatdev.md), [93-dspy](93-dspy.md).

**If you have a week:** All 22, in this order:
1. **Capabilities** (77, 78, 79, 80, 81, 82, 83) — what agents can now do
2. **Edges** (84, 85, 86, 87, 88, 94) — search, evolution, routing, inference acceleration
3. **Benchmarks** (95, 96, 97) — how we measure progress
4. **Foundations** (89, 90, 91, 92, 93) — the architectural canon
5. **Hardening** (98) — what breaks and how to fix it
6. End with this synthesis (99) to consolidate.

## How This Paper-Set Relates to Other Corpus Material

- **Files 01–25:** Foundational harness/agentic AI techniques. Most paper-deep-dives in this set extend or update those techniques with 2024–2026 evidence. Read 01–25 first if new to the space.
- **Files 26–50:** Extended research set covering 2025–2026 papers, industry essays, benchmarks. Heavy overlap in topics with this paper set; the paper-set files are more rigorous and paper-grounded.
- **Files 53–67:** 2025-2026 ecosystem and regional coverage. SemaClaw ([54](54-semaclaw-general-purpose-agent.md)) is the same paper as [83](83-semaclaw-deep.md) but seen from the Lyra-architecture angle.
- **Files 68–76:** April 2026 landscape ten-link set. [76-ten-links-synthesis](76-ten-links-synthesis.md) is the analog of this file for community projects rather than papers. Read both syntheses for the full landscape.
- **Files 150–199:** Memory, skills, and multi-hop reasoning deep-dives extending themes 2, 4, and 5 of this synthesis.
- **Files 300–355:** Production patterns, operations, and principal-engineer-level synthesis extending themes 7 and 9.

## Bottom-Line Takeaways

1. **Harness engineering is now the dominant cost-quality lever.** A well-built harness in 2026 delivers ~1 generation of base-model lift at ~1× cost via TTS + routing + spec decoding + memory + skills.
2. **Test-time scaling for long-horizon agents is fundamentally a representation problem** (Meta TTS thesis). Compact summaries are the substrate. The representation-selection-reuse triad is the architectural invariant.
3. **Memory is the substrate that turns one-shot agents into durable agents.** Three layers: in-cache (NGC, learned, transient), in-context (Reflexion, verbal, episodic), external (ReasoningBank, indexed, persistent).
4. **Multi-agent systems collapse diversity by default.** Adopt NGT + Subgroups + Vertical persona mixes for divergent tasks, or stay single-agent. The topology is as important as the model choice.
5. **RAG is an active attack surface.** The harness layer is the only place to defend. Models and retrievers cannot detect poisoned content.
6. **Skills are the unit of capability composition** — code (Voyager), retrieval action (Skill-RAG), declarative module (DSPy), trained policy (Atomic Skills). The contract (named, scoped, composable, callable) is the architectural commitment.
7. **Routing is the three-generation cost lever** (heuristic → learned from preferences → learned from self-uncertainty), and spec decoding (EAGLE-3) is its inference-side complement. The two effects compound multiplicatively.
8. **Evaluation has caught up:** OSWorld (computer-use, 12% vs 72%), GDPval (professional work, ~40% win-rate), Qwen PRM lessons (report both BoN and ProcessBench). Naive evaluator pipelines are worse than no pipeline.
9. **Self-improvement = curriculum + memory + verification + composition.** Remove one leg, the agent stops improving. The invariant holds across evolutionary search (AlphaEvolve), skill accumulation (Voyager), and memory-based learning (ReasoningBank).
10. **The frontier is composition, not single-paper innovation.** The most interesting 2027 work will stack TTS over MAS over skills over evaluation — not invent a new fifth axis.

## References

All 22 paper-grounded deep-dives in this corpus, files [77](77-meta-tts-agentic-coding.md) through [98](98-diversity-collapse-mas.md), plus the original arXiv PDFs. Adjacent corpus syntheses: [76-ten-links-synthesis](76-ten-links-synthesis.md), [66-meta-harness-landscape](66-meta-harness-landscape.md), [319-ai-agents-capstone-2026-deep-synthesis](319-ai-agents-capstone-2026-deep-synthesis.md).
