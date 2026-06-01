# Deep Research Papers — Individual Deep Analysis

> Analysis of 11 deep-research papers covering agent architectures, reasoning frameworks, benchmarks, and multi-agent systems.
> For each paper: architecture breakdown, key results, and adoption roadmap for Lyra §4.15 (Deep Research Agent subsystem).

---

## Table of Contents

1. [IterResearch (2511.07327)](#1-iterresearch-251107327)
2. [Agentic Reasoning Mind-Map (2502.04644)](#2-agentic-reasoning-mind-map-250204644)
3. [Ask-before-Plan (2406.12639)](#3-ask-before-plan-240612639)
4. [BLADE (2408.09667)](#4-blade-240809667)
5. [STReasoner (2601.03248)](#5-streasoner-260103248)
6. [CodeWiki (2510.24428)](#6-codewiki-251024428)
7. [InsightAgent (2504.14822)](#7-insightagent-250414822)
8. [SciencePedia (2510.26854)](#8-sciencepedia-251026854)
9. [RoadMapper (2604.27616)](#9-roadmapper-260427616)
10. [SpreadsheetAgent (2604.12282)](#10-spreadsheetagent-260412282)
11. [MASS-RAG (2604.18509)](#11-mass-rag-260418509)
12. [Cross-Cutting Themes and Adoption Priority Matrix](#cross-cutting-themes)

---

## 1. IterResearch (2511.07327)

**Venue:** ICLR 2026 | **Affiliation:** Renmin University of China + Alibaba Tongyi Lab
**Model:** Qwen3-30B-A3B | **Lead Author:** Guoxin Chen (advisor: Xin Zhao, Ruihua Song)

### Architecture

IterResearch reformulates long-horizon agent research as a **Markov Decision Process (MDP)** with constant-complexity workspace reconstruction. The core insight: *do not accumulate context — reconstruct state.*

**Workspace Structure (O(1) complexity per step):**

| Component | Role |
|-----------|------|
| Question (q) | Core research objective, immutable throughout the session |
| Evolving Report (M_t) | Compressed memory — the agent actively decides what information to retain or discard |
| Immediate Context ({a_{t-1}, TR_{t-1}}) | Only the previous round's action and its tool-return result |

**Decision-State Transfer Loop:**
1. Agent produces a three-part output each round: **Think** (internal reasoning trace) + **Report** (update the evolving document M_t) + **Action** (tool invocation).
2. On state transition, the full interaction history is intentionally discarded. Only the updated Report and the most recent action/result carry forward.
3. The Report functions as an explicit, human-readable hidden state — analogous to an RNN/LSTM hidden vector, but interpretable and auditable.
4. Information must pass through the Report "gate" to enter persistent memory. Early-route errors or dead ends are automatically discarded if they were never written into the Report — achieving **strategic forgetting**.

**EAPO Training (Efficiency-Aware Policy Optimization):**
- **Geometric discount reward:** r_t = gamma^{T-t} * R_T. The earlier an agent completes the task, the higher its cumulative reward, explicitly incentivizing efficient exploration.
- **Adaptive downsampling:** Handles variable sample counts per iteration in distributed RL training; data loss is kept under 1%.

**Periodic Insight Synthesis:**
- Every N rounds, the agent pauses to consolidate intermediate findings into a refined, compact Report that becomes the sole persistent state for subsequent rounds.
- This periodic compression prevents the Report itself from growing unboundedly.

### Key Results

| Benchmark | Best Open-Source | IterResearch | Improvement |
|-----------|-----------------|--------------|-------------|
| HLE | 20.0 | **28.8** | +8.8 pp |
| BrowseComp | 17.2 | **37.3** | +20.1 pp |
| BrowseComp-zh | 29.4 | **45.2** | +15.8 pp |
| GAIA | 64.1 | **72.8** | +8.7 pp |
| Xbench-DeepSearch | 56.0 | **71.0** | +15.0 pp |
| SEAL-0 | 20.7 | **39.6** | +18.9 pp |

- Average **+14.5 pp** over open-source SOTA. On HLE, surpasses OpenAI DeepResearch (26.6%).
- **Interaction scaling breakthrough:** Using only 40K context, scales from 2 to **2,048 rounds**. BrowseComp accuracy rises from 3.5% to 42.5% at 2,048 rounds, with the curve still trending upward.
- In practice, the agent learns to terminate early — averaging ~80 rounds rather than exhausting the budget.
- **Plug-and-play prompt strategy:** As a training-free prompt overlay, boosts o3 by +12.7 pp and DeepSeek-V3.1 by +19.2 pp on BrowseComp.

### Lyra §4.15 Adoption

- **P0 — Report-as-Memory workspace:** Replace Lyra's naive append-all context accumulation with an evolving ResearchReport that gates what enters persistent memory. This is the single highest-impact architectural change from this paper set.
- **P0 — Strategic forgetting:** Implement a "soft discard" buffer — information not promoted to the Report within K rounds is archived with a TTL rather than permanently deleted.
- **P1 — Geometric discount reward:** Adopt the EAPO reward shape in Lyra's RL fine-tuning to incentivize concise research trajectories.
- **P1 — Periodic insight synthesis:** Schedule a dedicated consolidation phase every N search rounds where Lyra synthesizes findings into an updated Report before continuing exploration.
- **Risk:** Aggressive forgetting may discard critical information. Mitigate with a recoverable-discard buffer (soft delete + TTL) and periodic "did I forget anything important?" self-audits.

---

## 2. Agentic Reasoning Mind-Map (2502.04644)

**Venue:** ACL 2025 | **Affiliation:** Oxford University + Multiple Institutions
**Model:** DeepSeek-R1 | **Authors:** Junde Wu, Jiayuan Zhu, Yuyuan Liu et al.

### Architecture

Agentic Reasoning introduces a three-agent tool-use framework where a structured Knowledge Graph serves as both memory and reasoning substrate during deep research.

**Three Specialized Tool Agents:**

| Agent | Function |
|-------|----------|
| **Mind-Map Agent** | Constructs a structured Knowledge Graph from reasoning chains; applies community clustering to group related concepts; serves as queryable external memory for all other agents |
| **Web-Search Agent** | Performs dynamic iterative web retrieval; decomposes complex queries into sub-queries; refines subsequent searches based on relevance feedback from the Mind-Map |
| **Coding Agent** | Handles code generation and execution; returns computational verification results into the reasoning pipeline; updates Mind-Map node confidence scores |

**Mind-Map KG Construction Pipeline:**
1. Raw reasoning chains are parsed into entity nodes and semantic relation edges.
2. Community clustering (modularity-based) groups related concepts into topical clusters.
3. An LLM generates concise natural-language summaries for each cluster.
4. The KG is queryable at inference time — the reasoning model can look up concepts when uncertain or when it loses a reasoning thread.
5. KG context is shared bidirectionally with the Web-Search and Coding agents, enabling context-aware tool invocation.

**Key Design Principle:** The Mind-Map is not a passive log — it actively drives exploration. Missing edges between clusters become explicit search targets. Contradictory edges trigger resolution queries.

### Key Results

| GPQA Benchmark | Score |
|----------------|-------|
| Physics | **88.1%** |
| Chemistry | **58.3%** |
| Biology | **79.6%** |

- Achieves SOTA among public models on GPQA (PhD-level science reasoning).
- Performance matches OpenAI's proprietary Deep Research model.
- Outperforms leading RAG systems and closed-source LLMs on deep research tasks.
- The Mind-Map KG component is the primary differentiator — ablation removing it causes the largest performance drop.

### Lyra §4.15 Adoption

- **P1 — KG-backed research memory:** Replace Lyra's flat note-taking memory with a structured KG built incrementally during research. Entities = claims/sources/findings; edges = supports/contradicts/extends/cites.
- **P1 — Community clustering for topic synthesis:** When Lyra explores a broad domain, cluster related findings using modularity-based community detection and generate per-cluster summaries as sections of the final report.
- **P2 — KG-as-context for tool routing:** Use the KG to decide which search queries to issue next, prioritizing under-explored branches and contradictory claims that need resolution.
- **P2 — Missing-edge detection:** Explicitly scan the KG for clusters with no connecting edges and target those gaps with search queries.
- **Risk:** KG construction adds per-step latency. Mitigate with incremental updates (only add/modify nodes touched by the current round) rather than full rebuilds.

---

## 3. Ask-before-Plan (2406.12639)

**Venue:** EMNLP 2024 Findings | **Affiliation:** National University of Singapore + Singapore Management University
**Authors:** Xuan Zhang, Yang Deng, Zifeng Ren, See-Kiong Ng, Tat-Seng Chua

### Architecture

Ask-before-Plan addresses a critical failure mode in LLM agents: when user instructions are ambiguous, agents make incorrect assumptions and produce suboptimal plans. The **CEP framework** introduces proactive clarification as a first-class phase before planning.

**Three-Agent CEP Architecture:**

| Agent | Role |
|-------|------|
| **Clarification Agent (C)** | Scans the user instruction for semantic ambiguity; identifies dimensions where the instruction could be interpreted multiple ways; generates targeted, specific clarification questions |
| **Execution Agent (E)** | Interacts with the environment via tools to gather the information needed to resolve clarification questions; can trigger re-clarification if new ambiguities emerge during execution |
| **Planning Agent (P)** | Aggregates the clarified instruction + execution results; produces the final, fully specified plan |

**Key Mechanisms:**
- **Trajectory Tuning:** Fine-tuning scheme that trains the Clarification and Execution agents on expert-annotated clarification trajectories. Improves clarification precision over zero-shot by a substantial margin.
- **Memory Recollection:** An optimized memory mechanism for the dynamic Execution agent in long-context scenarios. Avoids the exponential growth of naive self-reflection by compressing past observations into structured summaries.
- **Bidirectional Feedback Loop:** Clarification is not a one-time pre-processing step. The Execution agent can trigger re-clarification if it encounters contradictions or discovers that the initial clarification was insufficient.

**Dataset:** Built by augmenting the TravelPlanner benchmark with ambiguous and underspecified user instructions requiring proactive clarification.

### Key Results

- CEP framework significantly outperforms baseline LLM planners on plan quality metrics: exact match, constraint satisfaction rate, and logical coherence score.
- Trajectory tuning provides a large improvement in clarification precision over zero-shot prompting.
- Memory Recollection reduces token consumption in long-context scenarios while maintaining or improving plan quality.
- The Clarification Agent alone (without Execution feedback) is insufficient — the bidirectional loop is essential for handling complex ambiguities.

### Lyra §4.15 Adoption

- **P1 — Research-question clarification gate:** Before launching a deep research task, Lyra must explicitly identify underspecified aspects of the user's question and ask 2-3 targeted clarification questions. This is partially implemented in the deep-research skill but needs formalization.
- **P1 — Ambiguity detection module:** Add a lightweight Clarification Agent that scans the research brief for missing constraints: time horizon, geographic scope, methodology preference, expected depth, output format.
- **P2 — Re-clarification triggers:** During research execution, if Lyra encounters contradictory sources or discovers the initial question was underspecified, trigger a re-clarification round with the user rather than silently forging ahead.
- **Risk:** Over-clarification annoys users. Enforce a hard cap of 2 clarification rounds per task with a "just proceed with best interpretation" escape hatch.

---

## 4. BLADE (2408.09667)

**Venue:** arXiv 2024 | **Affiliation:** University of Washington, UC Berkeley, NYU, Stanford, and others
**Authors:** Ken Gu, Ruoxi Shang, Ruien Jiang et al.

### Architecture

BLADE is a benchmark specifically designed to evaluate LM agents on **open-ended, data-driven scientific research** — focusing on the multi-step analytical decisions that constitute real scientific inquiry rather than just final-answer accuracy.

**Benchmark Composition:**
- **12 real-world datasets** drawn from published scientific literature, crowd-sourced analysis studies, and statistics textbooks. Domains include: soccer (red cards and skin tone), mortgage lending, fertility, hurricane impact, teaching evaluations, conversational dynamics, reading comprehension, primate behavior (crofoot), panda foraging, extramarital affairs, and more.
- **Expert-annotated ground truth:** Professional data scientists independently conducted full analyses on each dataset. Results were peer-validated through consensus and disagreement resolution.
- **188 multiple-choice questions** for discriminating justifiable vs. unjustifiable analytical decisions.
- **536 ground truth analysis decisions** spanning multiple valid approaches per problem — acknowledging that real science has no single "correct" analysis path.

**Evaluation Dimensions:**
- Variable selection (which features to include, how to handle confounds)
- Data transformation choices (normalization strategy, encoding method, aggregation level)
- Statistical model selection (regression family, control variable inclusion, interaction terms)
- Interpretation validity (whether causal claims are justified by the chosen model)

**Agent Types Evaluated:**
- Zero-shot LM agents (single-prompt analysis request)
- ReAct agents (interleaved reasoning + tool use to interact with data programmatically)
- Multi-step chain-of-thought agents

### Key Results

- LMs exhibited **severely limited diversity** in their analytical approaches:
  - Coverage of ground truth for statistical models with conceptual variables: **<13%**
  - Coverage for operationalizing variables: **<27%**
- **ReAct agents** that interact with the underlying data (reading columns, computing summaries, testing assumptions) demonstrated consistent improvement over static LM agents.
- Even the best models converged on a narrow set of "default" analyses (linear regression with standard predictors) rather than exploring the full space of justifiable methodological choices.
- The benchmark reveals a structural bias: LMs gravitate toward the most common analysis pattern seen in training data, even when domain-specific considerations warrant different approaches.

### Lyra §4.15 Adoption

- **P3 — Self-evaluation benchmark:** When Lyra performs data-driven analysis, evaluate its analytical diversity against BLADE-style rubrics — especially variable selection breadth and model choice justification.
- **P3 — Diversity-aware prompting:** Explicitly instruct Lyra to generate and compare at least 3 justifiable analytical approaches before selecting one, countering the "default analysis" bias.
- **P3 — Analysis-trajectory logging:** Log Lyra's analytical decisions (variable choices, transformations, model selections) for post-hoc audit against BLADE's ground truth.
- **Risk:** BLADE is a static benchmark with fixed datasets. Lyra's real-world analyses may involve data outside BLADE's scope. Use as a periodic development-time evaluation, not a runtime quality gate.

---

## 5. STReasoner (2601.03248)

**Venue:** arXiv 2026 | **Affiliation:** Emory University, Microsoft, Griffith University
**Authors:** Juntong Ni, Shiyu Wang, Qi He, Ming Jin, Wei Jin

### Architecture

STReasoner is the first LLM framework purpose-built for **spatio-temporal reasoning on time series data** — it explains what happened, where, when, and why, rather than merely predicting numerical values.

**Three-Layer Architecture:**

**Layer 1 — Multi-Agent Data Synthesis Pipeline (6 Agents + 2 Judges):**
Uses **Network Stochastic Differential Equations (Network SDE)** to generate semantically aligned synthetic training data:

| Component | Role |
|-----------|------|
| Scenario Generation Agent | Creates high-level spatio-temporal scenarios (traffic congestion, disease propagation, climate dynamics) |
| Scenario Parsing Agent | Decomposes scenarios into structured specifications: nodes, edges, temporal patterns, spatial dependencies |
| Scenario Judge | Validates logical consistency and physical plausibility of generated scenarios |
| SDE Parameters Agent | Instantiates node-level drift/diffusion functions f_i, g_i and coupling strengths lambda_i |
| Time-Varying Adjacency Agent | Sets dynamic adjacency weights A_{ji}(t) and propagation delays tau_{ji} |
| Parameter Judge | Verifies that simulated data aligns with the natural-language scenario description |

The Network SDE formalism precisely controls temporal dynamics (trend, noise, periodicity) and spatial dependencies (coupling strength, propagation delay), ensuring the generated data is semantically grounded.

**Layer 2 — ST-Bench Evaluation Benchmark:**

| Task | Capability Tested |
|------|-------------------|
| T1: Etiological Reasoning | Infer system-level semantics from observed dynamics (e.g., "who caused the congestion?") |
| T2: Entity Identification | Identify semantic roles of nodes purely from time-series patterns |
| T3: Correlation Reasoning | Causal attribution — distinguish direct influence from multi-hop propagation chains |
| T4: In-Context Forecasting | Predict future dynamics given explicit spatial dependency structure |

**Layer 3 — STReasoner Model + S-GRPO Reinforcement Learning:**
- **Model:** Time-Series Encoder + Graph Prompting (textualized graph structure) + LLM backbone, handling three modalities in a unified architecture.
- **Stage 1 — Modality Alignment:** Auto-generated ST-Align QA data aligns time-series, graph, and text representations.
- **Stage 2 — SFT + CoT:** Chain-of-thought data generated by Claude-4.5-Sonnet for supervised fine-tuning.
- **Stage 3 — S-GRPO (Spatial-Aware Group Relative Policy Optimization):** The core training innovation. For each question, two inputs are constructed — one with the spatial graph structure and one without. The model receives an additional reward **only** when it performs better with spatial information than without. This forces the model to genuinely learn to exploit spatial dependencies, not just surface-level temporal patterns.

### Key Results

- Accuracy improvement over baselines: **+17% to +135%** across the four task types, with the largest gains on etiological reasoning (T1) and correlation reasoning (T3).
- Inference cost: **0.004x** that of closed-source models (GPT-4), achieved through the small fine-tuned backbone.
- Zero-shot transfer to real-world METR-LA traffic dataset: causal attribution accuracy of **92.7%** vs. ~61% for traditional non-LLM methods.
- S-GRPO ablation: removing the spatial contrastive reward drops performance to near SFT-only levels, confirming the reward design is essential.

### Lyra §4.15 Adoption

- **P2 — Contrastive reward design pattern:** The S-GRPO contrastive reward is generalizable beyond spatio-temporal domains. Apply the same principle to Lyra's RL training: reward responses only when retrieval-augmented answers outperform retrieval-free answers, forcing genuine evidence use rather than memorization.
- **P3 — Multi-agent data synthesis for cold-start domains:** When Lyra lacks training data for a niche research domain, use a Network-SDE-style synthesis pipeline to generate semantically grounded training examples with verifiable properties.
- **P3 — Causal reasoning module:** Integrate STReasoner-style etiological reasoning prompts when Lyra analyzes time-series, geospatial, or dynamical systems data.
- **Risk:** Network SDE synthesis requires domain-specific parameterization (drift/diffusion functions). Start with well-understood domains (traffic, weather) before attempting open-ended generalization.

---

## 6. CodeWiki (2510.24428)

**Venue:** arXiv 2025 | **Affiliation:** FPT Software AI Center (Vietnam) + University of Melbourne (Australia)

### Architecture

CodeWiki is a framework for **automated repository-level documentation generation** spanning 7 programming languages: Python, Java, JavaScript, TypeScript, C, C++, and C#.

**Three-Phase Architecture:**

**Phase 1 — Repository Analysis:**
- AST + LLM hybrid parsing constructs a dependency graph across the entire codebase.
- Identifies high-level architectural components: modules, packages, entry points, API surfaces.
- Performs hierarchical decomposition of the repository into a tree of modules at multiple granularity levels (file, module, package, repository).

**Phase 2 — Recursive Documentation Generation:**
- Specialized documentation agents process leaf modules with dynamic task delegation.
- Module complexity (measured via cyclomatic complexity, dependency count, and line count) determines the depth of recursive decomposition.
- Each module generates standalone markdown documentation including: purpose, API signatures, usage examples, dependencies, and cross-module references.
- **Multi-modal synthesis** generates visual artifacts alongside text: architecture diagrams (Mermaid), data-flow diagrams, and sequence diagrams.

**Phase 3 — Hierarchical Assembly:**
- Parent module documentation is synthesized from child module docs via LLM-based aggregation.
- Cross-references between modules are validated and linked.
- A comprehensive repository-level README/overview is generated as the root of the documentation tree.

**Key Innovation — Hierarchical Decomposition (Dynamic Programming-inspired):**
- Breaks complex repositories into independently documentable sub-units while preserving architectural context across the decomposition boundary.
- Recursive multi-agent processing with adaptive depth based on module complexity.

**Benchmark — CodeWikiBench:**
- Multi-dimensional rubrics: completeness, accuracy, readability, cross-referencing quality.
- LLM-based assessment protocol validated against human judgments.
- Covers repositories in all 7 supported languages.

### Key Results

| System | Quality Score |
|--------|--------------|
| **CodeWiki (Claude Sonnet 4)** | **68.79%** |
| CodeWiki (Kimi K2 Instruct) | 64.80% |
| DeepWiki (closed-source commercial baseline) | 64.06% |

- Outperforms DeepWiki by **+4.73%** on average across all languages.
- Strongest advantage on high-level scripting languages: **+10.47%** over DeepWiki.
- Best single-repository improvement: **+18.54%** on the TypeScript Puppeteer repository.
- The hierarchical decomposition strategy is the primary driver of improvement — ablation removing it causes the largest quality drop.

### Lyra §4.15 Adoption

- **P2 — Self-documentation pipeline:** Apply CodeWiki-style hierarchical decomposition to auto-generate and maintain documentation for Lyra's own codebase (the harness-engineering monorepo).
- **P2 — Research-report hierarchical assembly:** The leaf-to-root synthesis pattern maps directly to Lyra's deep research report generation: atomic findings -> section synthesis -> executive summary.
- **P3 — Cross-reference resolution:** Adopt CodeWiki's cross-module reference system for linking claims to source URLs and internal citations in Lyra's research reports.
- **Risk:** Visual artifact generation (architecture diagrams) is computationally expensive. Reserve for final report generation only, not intermediate steps.

---

## 7. InsightAgent (2504.14822)

**Venue:** ACL 2025 Main Conference | **Affiliation:** Multiple Institutions (Han-Wei Shen visualization group)
**Authors:** Rui Qiu, Shijie Chen, Yu Su, Po-Yin Yen, Han-Wei Shen

### Architecture

InsightAgent is a **human-centered interactive AI agent system** designed to accelerate systematic reviews (SRs) from months of expert labor to approximately 1.5 hours. It combines multi-agent parallel processing with real-time trajectory visualization and human steering.

**Core Components:**

**Component 1 — Multi-Agent Design with Semantic Partitioning:**
- The large literature corpus is partitioned into sub-corpora based on semantic similarity (embedding clustering).
- Multiple specialized agents process different partitions in parallel, each handling: paper screening (inclusion/exclusion decisions), data extraction (PICO elements, effect sizes, study quality), quality assessment (risk-of-bias scoring), and within-partition synthesis.
- Partition boundaries are soft — agents can request papers from adjacent partitions if cross-topic connections are detected.

**Component 2 — Agent Trajectory Visualization:**
- An interactive dashboard displays agent decision paths in real time.
- Visualization layers: corpus topic map (t-SNE/UMAP projection), agent action timeline (Gantt-chart style), per-decision rationale and confidence scores, and extraction completeness heatmap.
- Users can click on any node in the visualization to inspect the agent's reasoning, evidence, and alternatives considered.

**Component 3 — Interactive Human Steering:**
- Users provide real-time feedback at any point in the process.
- Steering modes: approve/reject individual paper inclusion decisions, adjust data extraction criteria across the entire corpus, re-prioritize topics for deeper investigation, override synthesis conclusions with domain expertise.
- The system supports iterative refinement — users can steer, re-run agents on adjusted parameters, and compare outputs across steering iterations.

### Key Results

| Metric | Improvement |
|--------|-------------|
| Quality of synthesized systematic reviews | **+27.2%** (reaching 79.7% of human-written quality) |
| User satisfaction (SUS score) | **+34.4%** |
| Time to completion | From months to ~1.5 hours |

- User study conducted with 9 medical professionals performing real systematic review tasks.
- Both visualization and interaction mechanisms were identified as **critical independent drivers** of quality and satisfaction gains — removing either caused significant degradation.
- The system maintains quality even as corpus size scales, due to the semantic partitioning strategy.

### Lyra §4.15 Adoption

- **P2 — Research trajectory visualization:** Build an InsightAgent-style dashboard showing Lyra's search queries, source evaluations, claim extractions, and synthesis steps in a visual timeline. This is a significant UI investment but transforms user trust and steering capability.
- **P2 — Human steering checkpoints:** Insert explicit "review and steer" checkpoints at major phase transitions: after literature collection, after claim extraction, before final synthesis. The user can redirect, approve, or request deeper investigation at each gate.
- **P2 — Semantic partitioning for parallel research:** When a research task spans multiple sub-topics, partition the literature semantically and run parallel Lyra sub-agents on each partition, then merge findings through a synthesis agent.
- **Risk:** Full trajectory visualization is a substantial UI engineering effort — likely a multi-sprint project. Start with a text-based steering protocol (Lyra proposes findings at checkpoints, user approves/rejects/redirects via chat) before building the visual dashboard.

---

## 8. SciencePedia (2510.26854)

**Venue:** arXiv 2025 | **Affiliation:** Lanzhou Center for Theoretical Physics, Chinese Academy of Sciences, DP Technology, ENS Paris, USTC, Shanghai Jiao Tong University, Beihang University
**Authors:** Yu Li, Yuan Huang, Tao Wang, Caiyu Fan, and 19 others (23 authors total)

### Architecture

SciencePedia addresses what the authors call the **"dark matter of scientific knowledge"** — the step-by-step reasoning chains that are compressed out of traditional scientific resources (textbooks, Wikipedia). It synthesizes a scientific encyclopedia from **verified long chains-of-thought** rather than from summarized facts.

**Four-Component Pipeline:**

**Component 1 — Socratic Agent (Question Generation):**
- Guided by a comprehensive ~200-course curriculum spanning 6 disciplines: Mathematics, Physics, Chemistry, Biology, Engineering, and Computation.
- Generates ~3 million first-principles questions from ~200,000 fine-grained knowledge points.
- Three-stage sub-architecture: **Planner** (selects the knowledge point to target) -> **Generator** (creates a well-posed question testing that knowledge point) -> **Solver** (verifies the question is answerable and has a verifiable endpoint).

**Component 2 — Long Chain-of-Thought (LCoT) Knowledge Base:**
- Multiple **independent solver models** (distinct LLMs, each post-trained via RLVR — Reinforcement Learning from Verifiable Rewards) generate full step-by-step derivations for each question.
- **Prompt sanitization filter:** ~5% of generated questions are flagged as malformed or ambiguous and filtered before reasoning begins.
- **Cross-model answer consensus:** Only reasoning chains where different, independently run models agree on a **verifiable endpoint** (numerical answer, derived formula, code execution output, mathematical identity) are retained. The key statistical insight: the probability of multiple independent models coincidentally hallucinating the same verifiable answer is extremely low, making consensus a reliable proxy for correctness.

**Component 3 — Brainstorm Search Engine (Inverse Knowledge Search):**
- Unlike traditional "forward" search (retrieve a fact given a query), Brainstorm retrieves **all verified step-by-step derivations that culminate in a target concept**.
- Enables cross-disciplinary discovery: the same mathematical structure may appear in physics, biology, and engineering derivations — Brainstorm surfaces these connections.
- Analogy: starting with a finished cake and finding all reliable recipes that could have produced it.

**Component 4 — Plato Synthesizer (Article Generation):**
- Takes the verified LCoT chains retrieved by Brainstorm and narrates them into coherent, pedagogically structured encyclopedia articles.
- Optionally guided by a style template for consistency across the encyclopedia.
- Articles include: motivation, step-by-step derivation, key insights, cross-references to related concepts, and verifiability metadata.

### Key Results

| Metric | Value |
|--------|-------|
| SciencePedia entries | ~200,000 fine-grained articles |
| Disciplines covered | 6 (Math, Physics, Chemistry, Biology, Engineering, Computation) |
| Verified LCoT QA pairs | Millions |
| Hallucination/factual error rate reduction | **~50%** vs. equally prompted baseline generation without retrieval |
| Knowledge-point density | Substantially higher than baseline LLM generation |

- Cross-model consensus provides a scalable, automated, and statistically grounded form of factual verification that does not require human annotators.
- Inverse search transforms encyclopedia interaction from a lookup operation into a discovery process that reveals interdisciplinary connections invisible in forward-search paradigms.

### Lyra §4.15 Adoption

- **P1 — Cross-model verification for high-stakes claims:** Adopt the multi-model consensus pattern for Lyra's claim verification. For critical factual claims, run 2-3 different LLMs independently on the same verification question and accept only claims where verifiable endpoints agree. This is the single most impactful verification improvement from this paper set.
- **P2 — Inverse knowledge search over Lyra's research history:** Build a Brainstorm-style index of all of Lyra's past research findings. When researching a new topic, retrieve prior reasoning chains that converge on related conclusions — enabling cumulative knowledge building across sessions.
- **P2 — RLVR fine-tuning:** Use verifiable rewards (code execution results, numerical consistency, formula derivation correctness) as a training signal for fine-tuning Lyra's reasoning backbone.
- **Risk:** Multi-model consensus is expensive (2-3x inference cost per claim). Apply selectively to high-stakes claims flagged by a lightweight confidence estimator, not to every factual assertion.

---

## 9. RoadMapper (2604.27616)

**Venue:** ACL 2026 Findings | **Affiliation:** Beijing University of Posts and Telecommunications (BUPT), HKUST (Guangzhou), IDEA Research, Hithink RoyalFlush
**Authors:** Jiacheng Liu et al. (11 authors)

### Architecture

RoadMapper is an LLM-based multi-agent system for automatically generating structured **research roadmaps** — hierarchical, step-by-step plans for solving complex research problems. It addresses three failure modes of standalone LLM planning: lack of domain knowledge, unreasonable task granularity, and disordered logical relationships.

**Three-Stage, Six-Agent Architecture:**

**Stage 1 — Initial Generation:**
- **Init Agent (I):** Takes the research problem description and produces a first-draft roadmap with sequential steps and dependencies.

**Stage 2 — Knowledge Augmentation:**
- **Knowledge Agent (K):** Queries a curated **Skill-Repo** (8,436 expert-curated skill points across 10 research fields) via vector similarity search. Retrieved domain expertise is injected into the roadmap at relevant steps, grounding the plan in established methodology.

**Stage 3 — Iterative Critique-Revise-Evaluate (C-R-E) Loop:**

| Agent | Role |
|-------|------|
| **Granularity Critique (G)** | Checks if task decomposition is at the optimal granularity — flags steps that are too coarse (missing sub-steps) or too fine (unnecessary decomposition) |
| **Logic Critique (L)** | Verifies logical ordering and dependency relationships — flags steps with missing prerequisites, circular dependencies, or incorrect sequencing |
| **Revise Agent (R)** | Implements targeted fixes based on the critique output, modifying only the flagged roadmap segments |
| **Evaluate Agent (E)** | Scores the revised roadmap on StepScore, LogicScore, DegreeScore, and DepthScore; decides whether to stop (quality threshold met) or loop for another iteration |

The loop converges remarkably fast: **~1.5-1.6 iterations** on average, terminating when the Evaluate Agent's score exceeds a calibrated threshold or a maximum iteration cap is reached.

**Benchmark — RoadMap:**
- 10 research fields: AI/ML, Computer Vision, NLP, Robotics, Biology, Chemistry, Physics, Medicine, Economics, Education.
- **Skill-Repo:** 8,436 expert-curated skill points with descriptions and prerequisites.
- **GoldenRoadmap:** 1,705 expert-designed reference roadmaps for evaluation.
- Supports both English and Chinese research problem descriptions.
- GPT-4o mini as an automatic evaluator achieves **93% agreement** with human expert judgments.

### Key Results

- **~8%+ average improvement** over direct prompting and Best-of-N sampling baselines.
- **84% time savings** compared to human expert roadmap creation.
- **36.5% more efficient** (time + token cost) than comparable multi-agent systems like ReConcile.
- **45.8% lower token consumption** than ReConcile due to the targeted C-R-E loop vs. full regeneration.
- Ablation study: removing any single agent (Knowledge, Granularity Critique, or Logic Critique) causes statistically significant performance degradation, confirming each component is necessary.

### Lyra §4.15 Adoption

- **P1 — Research planning module:** Before executing a deep research task, run RoadMapper-style planning to generate a structured research roadmap with explicit dependencies, milestones, and skill requirements. This provides the user with a preview of the research trajectory before execution begins.
- **P2 — C-R-E loop for report quality:** Apply the Critique-Revise-Evaluate pattern to Lyra's research report drafts. A Critique agent checks granularity and logical coherence, a Revise agent implements fixes, and an Evaluate agent gates the final output.
- **P2 — Skill-Repo for Lyra:** Build and maintain a repository of Lyra's proven research methodologies and learned skills, retrievable via vector similarity for reuse across tasks.
- **Risk:** The planning overhead (C-R-E iterations) must not dominate the total task time. Cap at 2 critique-revise iterations for most tasks; use the full loop only for high-complexity research.

---

## 10. SpreadsheetAgent (2604.12282)

**Venue:** arXiv 2026 | **Affiliation:** CUHK MMLab (Multimedia Laboratory) + SenseTime Research
**Authors:** Houxing Ren, Mingjie Zhan, Zimu Lu, Ke Wang, Yunqiao Yang, Haotian Hou, Hongsheng Li (corresponding)

### Architecture

SpreadsheetAgent is a two-stage multi-agent framework for robust real-world spreadsheet understanding. It handles complex layouts, multi-modal content (visual formatting + structural relationships + computational formulas), and large scale through incremental, multi-format processing.

**Stage 1 — Structure Extraction (Incremental Multi-Format Reading):**

| Agent | Input Modality | Role |
|-------|---------------|------|
| **Extraction Agent (Coordinator)** | All modalities | Orchestrates the extraction process; decides which regions to read next |
| **Vision Range Agent** | Screenshot images | Captures visual layout cues: font color, cell shading, borders, merged cell regions, data bars |
| **LaTeX Range Agent** | LaTeX table representation | Captures structural/relational information: row-column relationships, data types, formula references |

- Agents read the spreadsheet **incrementally** — not all at once — to avoid context-window limits on large sheets.
- Output is a **YAML-based intermediate representation (IR)** that encodes: row/column summaries, merged cell regions, data type annotations, visual formatting metadata, and formula dependency graphs.
- A **Verification Module** iteratively checks the extracted structure against the source spreadsheet and triggers re-extraction of regions with insufficient fidelity.

**Stage 2 — Solving (Task-Driven Reasoning on IR):**
- All downstream reasoning operates on the YAML IR, not the raw spreadsheet.
- Supports Python code execution for computational queries (aggregation, formula evaluation, what-if analysis).
- Handles both **soft constraints** (user preferences, stylistic guidelines) and **hard constraints** (mathematical requirements, data integrity rules).

**Verification Loop:** Extract -> Verify -> Identify low-fidelity regions -> Re-extract targeted regions -> Verify again -> Repeat until structural fidelity passes threshold.

### Key Results

| Method | SpreadsheetBench Accuracy |
|--------|--------------------------|
| ChatGPT Agent (baseline) | 35.27% |
| **SpreadsheetAgent (GPT-OSS-120B)** | **38.16%** |
| SpreadsheetAgent (GPT-OSS-20B) | 32.16% |

- +2.89 pp over ChatGPT Agent baseline when using GPT-OSS-120B as the backbone.
- Significant improvements on both Cell-Level and Sheet-Level tasks, across both soft-constraint and hard-constraint problems.
- The YAML IR + multi-format reasoning combination proves more robust than raw spreadsheet prompting — the structured intermediate representation reduces ambiguity and stabilizes downstream reasoning.
- Ablation: removing the verification loop causes the largest performance drop, confirming iterative verification is essential.

### Lyra §4.15 Adoption

- **P3 — Multi-format evidence processing:** When Lyra encounters tabular data during research (CSV files, HTML tables, spreadsheet screenshots in PDFs), apply multi-format extraction (code execution for computation + structural parsing for relationships + visual analysis for formatting cues) before reasoning.
- **P3 — YAML intermediate representation standard:** Standardize Lyra's internal data representations as YAML rather than free text — structured, parseable, ambiguity-free intermediate states improve downstream reasoning reliability.
- **P3 — Extraction verification loop:** Add an extract-verify-correct cycle when Lyra parses structured data from research sources. Never trust first-pass extraction; always verify against the source.
- **Risk:** The Vision Range Agent component requires image/screenshot capabilities. For text-only deployments, fall back to LaTeX and code-execution formats only.

---

## 11. MASS-RAG (2604.18509)

**Venue:** ACL 2026 Findings | **Affiliation:** Beijing Institute of Technology (BIT)
**Authors:** Xingchen Xiao et al.

### Architecture

MASS-RAG addresses the fundamental weakness of traditional single-pass RAG: when retrieved evidence is noisy, incomplete, or heterogeneous, directly generating an answer from retrieved documents produces hallucinations and inconsistent conclusions. It introduces a **four-stage multi-agent synthesis pipeline** that exposes multiple intermediate evidence views before generating the final answer.

**Four-Stage Pipeline (Sequential, Gated):**

**Stage 1 — Evidence Summarization Agent:**
- Compresses each retrieved document into a structured summary.
- Removes redundancy, boilerplate, and irrelevant passages.
- Preserves key claims, named entities, quantitative values, and inter-entity relationships.
- Output: a set of concise, information-dense document summaries.

**Stage 2 — Evidence Extraction Agent:**
- Extracts discrete factual assertions from each summary.
- Builds an **evidence-to-question mapping** — which pieces of evidence are relevant to which sub-questions of the user's query.
- Flags **contradictions** between evidence sources at the assertion level (Source A claims X, Source B claims not-X).

**Stage 3 — Reasoning Agent:**
- Performs logical inference over the extracted evidence set.
- Evaluates two dimensions: **consistency** (do different sources independently agree?) and **compatibility** (can seemingly contradictory claims be reconciled through context, timeframe, or methodology differences?).
- Assigns **confidence scores** to each synthesized claim based on: number of corroborating sources, source authority/relevance, and internal logical coherence.

**Stage 4 — Synthesis Stage:**
- Integrates the structured outputs from Stages 1-3.
- Compares complementary information across sources and identifies the strongest-supported narrative.
- Generates the final answer with: explicit evidence citations, confidence annotations per claim, and explicit flagging of unresolved contradictions with "the evidence is mixed" qualifiers.

**Key Design Philosophy:** Rather than jumping from retrieval directly to answer generation, MASS-RAG exposes intermediate evidence views (summaries, extracted facts, reasoning traces with confidence scores). This forces the model to **compare and reconcile** information across sources before committing to a conclusion.

### Key Results

- Outperforms strong RAG baselines (including ReAct-style retrieval agents and chain-of-thought RAG) across **4 benchmark datasets**.
- The performance advantage is **most pronounced in evidence-scattered scenarios** where relevant information is distributed across many documents rather than concentrated in one.
- Multi-agent synthesis **substantially reduces hallucination rate** compared to single-agent RAG, particularly for claims requiring multi-source corroboration.
- **More robust under noisy retrieval** — performance of MASS-RAG degrades significantly less gracefully than single-agent RAG as retrieval precision decreases.
- The advantage over single-agent RAG **increases monotonically with retrieval count** — the more documents retrieved, the greater the benefit of the multi-agent synthesis pipeline.

### Lyra §4.15 Adoption

- **P0 — Multi-stage evidence processing:** Replace Lyra's current single-pass "retrieve-then-answer" pipeline with MASS-RAG's four-stage architecture: summarize each source, extract discrete claims, reason across sources (consistency + compatibility), and synthesize with confidence annotations. This is the highest-impact retrieval architecture upgrade in this paper set.
- **P1 — Evidence contradiction flagging:** Add explicit inter-source contradiction detection (Stage 3) to Lyra's research reports. When credible sources disagree on a factual claim, flag the disagreement with "Source A claims X (confidence: high), Source B claims Y (confidence: medium) — the evidence is mixed" rather than silently arbitrating.
- **P1 — Confidence-calibrated claims:** Annotate every claim in Lyra's research reports with a confidence score (High/Medium/Low) derived from: number of corroborating sources, source authority tier, and logical coherence of the supporting reasoning.
- **Risk:** Four-stage processing adds per-query latency. For simple factual lookups (single-source, high-confidence), bypass Stages 2-3 and use direct RAG. Engage the full pipeline only for complex, multi-source research questions detected by a lightweight query-complexity classifier.

---

## Cross-Cutting Themes

### Pattern 1: Workspace Management — Don't Accumulate, Reconstruct

IterResearch (Paper 1) and Mind-Map (Paper 2) both tackle the core problem that naive context accumulation fails catastrophically at scale. IterResearch uses an evolving report as a Markovian state with strategic forgetting; Mind-Map uses a structured KG with community clustering. These are complementary: the Report handles sequential within-session reasoning, while the KG handles cross-session knowledge persistence and structural reasoning. Lyra should implement both in tandem.

### Pattern 2: Multi-Agent Decomposition with Defined Handoffs

Ask-before-Plan (Paper 3), RoadMapper (Paper 9), SpreadsheetAgent (Paper 10), and MASS-RAG (Paper 11) all decompose complex tasks across specialized agents with well-defined roles, message formats, and quality gates between stages. Lyra's agent harness should adopt this architectural pattern: define clear agent interfaces (input/output schemas), handoff protocols (when does Agent A pass to Agent B?), and quality gates (what threshold must Stage N output meet before Stage N+1 begins?).

### Pattern 3: Verification by Consensus or Contrast

STReasoner (Paper 5) and SciencePedia (Paper 8) both employ contrastive or consensus-based verification. STReasoner's S-GRPO rewards a model only when it genuinely exploits provided context (the "with vs. without spatial info" contrast). SciencePedia accepts factual claims only when multiple independent models agree on a verifiable endpoint. Lyra should adopt both mechanisms: contrastive rewards for RL training (reward retrieval use, not memorization), and cross-model consensus for high-stakes factual claims at inference time.

### Pattern 4: Human-in-the-Loop at Critical Junctures

InsightAgent (Paper 7) and Ask-before-Plan (Paper 3) both integrate human judgment at decision boundaries. InsightAgent provides real-time trajectory visualization with steering capability; Ask-before-Plan inserts clarification questions before planning begins. Lyra should expose research progress at phase boundaries (after search, after extraction, before synthesis) and accept steering input at each gate. Start with text-based checkpoints before investing in full trajectory visualization.

### Pattern 5: Hierarchical Synthesis — Leaf to Root

CodeWiki (Paper 6) and RoadMapper (Paper 9) both use hierarchical assembly: leaf findings are synthesized into parent summaries, which are further aggregated into a comprehensive root-level overview. Lyra's report generation should follow this pattern explicitly: atomic claims (leaf) -> thematic sections (branch) -> executive summary (root). This is more reliable than generating a flat report top-to-bottom.

### Pattern 6: Structured Intermediate Representations

SpreadsheetAgent (Paper 10) uses YAML IR between extraction and reasoning. MASS-RAG (Paper 11) uses structured summaries and extracted fact sets between retrieval and generation. The common insight: structured, typed intermediate states reduce ambiguity and stabilize downstream reasoning. Lyra should standardize all internal state passing as structured data (YAML or typed JSON), never as unstructured natural language.

---

## Adoption Priority Matrix for Lyra §4.15

| Priority | Paper | Component | Effort | Impact |
|----------|-------|-----------|--------|--------|
| **P0** | IterResearch | Report-as-Memory workspace with strategic forgetting | Medium | Transformational — eliminates context-suffocation ceiling |
| **P0** | MASS-RAG | Four-stage evidence processing (summarize -> extract -> reason -> synthesize) | Medium | High — directly upgrades retrieval-to-answer quality |
| **P1** | Mind-Map | KG-backed research memory with community clustering | High | High — enables cross-session knowledge persistence |
| **P1** | SciencePedia | Cross-model consensus verification for factual claims | Low | High — automated, scalable verification |
| **P1** | Ask-before-Plan | Research-question clarification gate before execution | Low | Medium — prevents wasted work on ambiguous queries |
| **P1** | RoadMapper | Research planning module with C-R-E quality loop | Medium | Medium — structured preview before execution |
| **P2** | InsightAgent | Human steering checkpoints at phase boundaries | High | Medium — transforms user trust and control |
| **P2** | CodeWiki | Hierarchical report assembly (leaf -> section -> summary) | Low | Medium — more reliable than flat report generation |
| **P2** | STReasoner | Contrastive reward design (reward context use, not memorization) | Medium | Medium — generalizable RL training improvement |
| **P3** | SpreadsheetAgent | Multi-format data extraction (code + structural + visual) | Medium | Low — narrow applicability to tabular data |
| **P3** | BLADE | Analysis diversity benchmark for self-evaluation | Low | Low — periodic development-time evaluation only |
| **P3** | SciencePedia | Inverse knowledge search over research history | Medium | Medium — cumulative knowledge building |

---

*Analysis compiled 2026-06-01. All paper details sourced from arXiv preprints, associated publications (ICLR 2026, ACL 2025/2026, EMNLP 2024 Findings), and official project repositories.*
