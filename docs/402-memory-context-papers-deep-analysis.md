# Memory & Context Papers — Individual Deep Analysis

> **Generated:** 2026-06-01
> **Scope:** 12 papers spanning hierarchical context management, multi-agent memory distribution, adaptive compression, multi-session tertiary memory, multi-scale insight, KG-powered inner monologue, coarse-to-fine grounded memory, compact search memory, procedural memory, personalized episodic memory, contextual experience replay, and agentic RAG for recommendation.
> **Structure per paper:** Core Innovation | Architecture | Key Results | Lyra Adoption Plan | Caveats

---

## Table of Contents

1. [COMPASS (2510.08790) — Hierarchical Context Management](#1-compass-251008790)
2. [ExtAgents (2505.21471) — Multi-Agent Knowledge Distribution](#2-extagents-250521471)
3. [ACON (2510.00615) — Adaptive Agent Context Compression](#3-acon-251000615)
4. [AnnaAgent (2506.00551) — Multi-Session Tertiary Memory](#4-annaagent-250600551)
5. [MSI-Agent (2409.16686) — Multi-Scale Insight](#5-msi-agent-240916686)
6. [DAVIS (2410.09252) — KG-Powered Inner Monologue](#6-davis-241009252)
7. [CFGM (2508.15305) — Coarse-to-Fine Grounded Memory](#7-cfgm-250815305)
8. [MemSearcher (2511.02805) — Compact Search Memory via Multi-Context GRPO](#8-memsearcher-251102805)
9. [Memp (2508.06433) — Agent Procedural Memory](#9-memp-250806433)
10. [PersonaAgent (2506.06254) — Test-Time Personalization](#10-personaagent-250606254)
11. [Contextual Experience Replay (2506.06698) — Training-Free Self-Improvement](#11-contextual-experience-replay-250606698)
12. [ARAG (2506.21931) — Agentic RAG for Personalization](#12-arag-250621931)
13. [Cross-Paper Synthesis & Lyra Integration Roadmap](#13-cross-paper-synthesis--lyra-integration-roadmap)

---

## 1. COMPASS (2510.08790)

### Core Innovation

COMPASS identifies **context management as the central bottleneck** in long-horizon agent reasoning. Long interaction histories cause models to overlook critical evidence or become distracted by irrelevant information, producing compounding errors and preventing self-correction. The key insight is that context curation deserves its own dedicated subsystem rather than being a side concern of the main reasoning agent.

### Architecture

A tripartite hierarchical design with three specialized components:

- **Main Agent** — Performs reasoning and tool use at the tactical level. Executes the current task step.
- **Meta-Thinker** — Monitors overall progress and issues strategic interventions. Detects when the Main Agent is drifting, stuck, or acting on stale information, and triggers replanning or context refresh.
- **Context Manager** — Maintains concise, relevant progress briefs tailored to different reasoning stages. Prevents context bloat by compressing and filtering the interaction history into stage-appropriate summaries.

The separation of concerns is critical: the Meta-Thinker does not execute, the Main Agent does not curate its own context, and the Context Manager does not reason about strategy.

### Key Results

- **Up to 20% relative accuracy improvement** over both single-agent and multi-agent baselines on GAIA, BrowseComp, and Humanity's Last Exam.
- Test-time scaling variant matched established DeepResearch agent performance.
- Post-training pipeline demonstrated that context management duties can be offloaded to smaller models without loss of effectiveness.
- Accepted at ACL (under review).

### Lyra Adoption Plan

- **Phase 1:** Implement a COMPASS-style Context Manager as a subsystem of Lyra's agent harness, producing stage-specific progress briefs from accumulated interaction history.
- **Phase 2:** Add a Meta-Thinker module that monitors Lyra's long-running deep-research sessions for drift, repetition, or missed evidence — triggering mid-session replanning.
- **Phase 3:** Distill the Context Manager into a small, fast model (e.g., Haiku-class) to minimize the overhead of the additional component.
- **Impact:** High | **Effort:** Medium | **Priority:** P1

### Caveats

- The three-component architecture adds latency: each turn requires coordination between Main Agent, Meta-Thinker, and Context Manager.
- The Meta-Thinker's intervention quality depends on the quality of the Context Manager's briefs — a failure in the Context Manager cascades.
- Evaluated on QA-style benchmarks (GAIA, BrowseComp, HLE); effectiveness on open-ended creative or coding tasks is unproven.
- Post-training pipeline for smaller models requires training data from the full system's trajectories, creating a cold-start dependency.

---

## 2. ExtAgents (2505.21471)

### Core Innovation

ExtAgents addresses the fundamental problem that **LLM context windows impose a hard ceiling on the volume of external knowledge an agent can integrate**. Rather than training models to handle longer contexts (which introduces information loss), ExtAgents distributes knowledge across multiple agents that process information in parallel, effectively scaling knowledge integration at inference time without any long-context training.

### Architecture

A multi-agent collaboration framework that distributes external knowledge across LLM agents operating in parallel. The framework specifically addresses two identified orchestration bottlenecks in prior multi-agent designs (how work is partitioned and how agent outputs are aggregated). Key design principles:

- Knowledge is divided across agents rather than stuffed into a single context window.
- Agents process information concurrently for efficiency.
- Operates purely at inference time — no training on longer contexts required.
- Scales to knowledge volumes both within and beyond any single model's context capacity.
- Ships with Infinity-Bench+, an enhanced multi-hop QA benchmark for stress-testing external knowledge scaling.

### Key Results

- Significant performance gains over existing non-training methods at matched knowledge volumes.
- Improvements hold regardless of whether knowledge fits within or exceeds the context window.
- Efficiency maintained through high parallel execution.
- Validated on Infinity-Bench+ and public test sets including long survey generation.
- Accepted to **ACL 2026**.

### Lyra Adoption Plan

- **Phase 1:** Use ExtAgents-style parallel knowledge distribution in Lyra's deep-research fan-out phase — distribute retrieved documents across parallel sub-agents for concurrent processing.
- **Phase 2:** Implement the aggregation mechanism to synthesize parallel agent outputs into a coherent research synthesis.
- **Phase 3:** Extend to handle knowledge volumes exceeding Lyra's base model context window for large-scale literature reviews.
- **Impact:** High | **Effort:** Low | **Priority:** P1

### Caveats

- Parallel agent execution increases API costs linearly with the number of agents.
- The aggregation/synthesis step is a single point of failure — if the aggregator hallucinates or drops information, the parallel gains are lost.
- Partitioning strategy (how to split knowledge across agents) is critical and domain-dependent; no universal solution.
- The paper's orchestration bottleneck analysis may not generalize beyond the specific multi-agent patterns studied.

---

## 3. ACON (2510.00615)

### Core Innovation

ACON introduces **optimized, adaptive context compression for long-horizon agents** through a failure-driven natural-language guideline optimization loop. The key insight is that compression rules should be learned from cases where aggressive compression causes failure — the system iteratively refines its compression guidelines by analyzing paired trajectories (full-context success vs. compressed-context failure). Published by Microsoft Research.

### Architecture

Three-phase system:

- **Compression Guideline Optimization Loop** — Paired trajectories are collected (agent succeeds with full context, fails under naive compression). A capable LLM analyzes failure causes and revises the natural-language compression guideline. This cycle repeats, progressively sharpening the instruction.
- **Distillation Phase** — The optimized large-LLM compressor is distilled into a smaller model, preserving compression quality while reducing latency and compute overhead.
- **Agent Integration** — The compressor sits between the environment/agent memory and the policy LLM, condensing observations and interaction history before they enter the context window.

The system learns criticality implicitly through failure analysis rather than requiring explicit criticality labels.

### Key Results

| Metric | Result |
|---|---|
| Memory reduction | 26–54% peak tokens saved |
| Task performance | Largely maintained despite compression |
| Distillation fidelity | Preserves >95% accuracy when distilled into smaller compressors |
| Boosting smaller agents | Up to 46% performance improvement when enhancing smaller LMs |

Evaluated across AppWorld, OfficeBench, and Multi-objective QA.

### Lyra Adoption Plan

- **Phase 1:** Implement ACON-style compression as a middleware layer between Lyra's tool outputs and the reasoning LLM, using a static initial guideline.
- **Phase 2:** Build the failure-driven optimization loop — collect Lyra trajectories where context truncation caused errors, analyze failures, and auto-improve the compression guideline.
- **Phase 3:** Distill the optimized compressor into a Haiku-class model for low-latency operation during deep-research sessions.
- **Impact:** High | **Effort:** Medium | **Priority:** P1

### Caveats

- The optimization loop requires a capable LLM to analyze failures — this is a meta-cost on top of the agent's normal operation.
- Compression is inherently lossy; for tasks requiring exact recall of specific details, any compression risks degrading performance.
- The distillation step requires substantial training compute, though it is a one-time cost.
- Domain-specificity: guidelines optimized on AppWorld may not transfer to Lyra's research tasks without re-optimization.

---

## 4. AnnaAgent (2506.00551)

### Core Innovation

AnnaAgent introduces **tertiary memory** — a three-tiered memory architecture spanning working memory (immediate turns), short-term memory (within-session), and long-term memory (cross-session). The key insight is that agents operating across multiple sessions need to maintain continuity not just of facts but of evolving state trajectories. The "agent knows what it knows" across session boundaries — meta-knowledge about what is stored, where, and whether it is still fresh.

### Architecture

Three-tier memory system plus two learned modulators:

- **Working Memory** — Immediate conversational context, current turn.
- **Short-Term Memory** — Within-session history, capturing the arc of a single interaction.
- **Long-Term / Tertiary Memory** — Cross-session continuity: preserves key events, emotional trajectories, and progress across sessions. Includes meta-index for fast lookup.
- **Emotion Modulator** — Regulates the agent's affective state dynamically across turns (trained on real counseling dialogues).
- **Complaint Elicitor** — Adjusts expressed concerns and symptom presentation based on conversational context.

While designed for mental-health counseling simulation, the memory architecture is domain-agnostic.

### Key Results

- Superior scores vs. baselines on automated evaluation metrics for counseling realism.
- Human judges rated AnnaAgent simulations as more realistic than comparison systems.
- Demonstrated effectiveness in multi-session scenarios where both dynamic state evolution and cross-session memory are critical.
- Accepted at **Findings of ACL 2025**.

### Lyra Adoption Plan

- **Phase 1:** Adopt the three-tier memory model for Lyra's multi-session research projects. Working memory = current turn. Short-term = current research session. Tertiary = cross-session research continuity with meta-index.
- **Phase 2:** Implement cross-session state tracking — when a user returns to a research topic days later, Lyra recalls not just facts but the state of investigation (open questions, dead ends, promising leads).
- **Phase 3:** Add staleness tracking — "This memory is 3 months old, may be stale" — and confidence tracking per factual claim across sessions.
- **Impact:** High | **Effort:** Low | **Priority:** P1

### Caveats

- AnnaAgent's modulators are trained on counseling data; direct transfer to research domains requires domain-specific training data.
- Cross-session memory privacy: storing detailed interaction trajectories across sessions raises privacy concerns for user-facing deployments.
- The tertiary memory concept is not novel in cognitive science but its LLM-agent implementation is — storage/retrieval mechanics details require full-text reading.
- Scalability of tertiary memory with many sessions is unaddressed; retrieval quality may degrade as the memory store grows.

---

## 5. MSI-Agent (2409.16686)

### Core Innovation

MSI-Agent addresses two failure modes in agent insight systems: **irrelevant insights** (noise that distracts the agent) and **lack of general insight** (insights too narrow to transfer across tasks). The solution is a multi-scale insight pipeline that generates both task-specific (fine-grained) and high-level (general) insights, then selectively retrieves the most relevant ones at decision time. The core move: store not "what happened" but "what did I LEARN?"

### Architecture

Three-component pipeline with an insight database:

- **Experience Selector** — Filters past experiences to identify relevant, high-quality episodes for insight generation. Includes analysis of optimal seed selection strategies.
- **Insight Generator** — Summarizes selected experiences at multiple scales: fine-grained (task-specific patterns) and coarse-grained (high-level principles transferable across domains).
- **Insight Selector** — At decision time, retrieves the most pertinent insights from the database and injects them into the LLM's planning context, suppressing irrelevant noise.

The insight database acts as persistent long-term memory, growing over time.

### Key Results

- Outperforms competing insight strategies when GPT-3.5 is the planner.
- Seed experience/insight selection has meaningful impact on downstream decision quality.
- Demonstrates better robustness under domain-shifting conditions — the multi-scale approach generalizes better than single-scale alternatives.
- Accepted at **EMNLP 2024 Main**.

### Lyra Adoption Plan

- **Phase 1:** Build an insight database for Lyra's research sessions — after each deep-research task, extract both task-specific findings and general research methodology insights.
- **Phase 2:** Implement the Experience Selector to filter which past research sessions are most relevant to a new query.
- **Phase 3:** Use the Insight Selector to inject only the most relevant past insights into Lyra's context during new research, avoiding context pollution from irrelevant experiences.
- **Impact:** Medium | **Effort:** Medium | **Priority:** P2

### Caveats

- The quality of generated insights depends entirely on the Insight Generator's summarization capability — poor summaries produce poor guidance.
- The two-stage retrieval (experience selection then insight selection) adds latency to each decision step.
- Domain-shift robustness was demonstrated only on the specific benchmarks used; true cross-domain generalization may be weaker.
- Insight database growth is unbounded — eventually needs pruning/deprecation mechanisms (cf. Memp, Paper #9).

---

## 6. DAVIS (2410.09252)

### Core Innovation

DAVIS combines a **knowledge graph with agentic inner monologue** for structured temporal reasoning. Unlike standard RAG (single-pass retrieval), DAVIS performs multi-turn interactive retrieval — the agent queries its knowledge graph iteratively, refining its understanding through a process analogous to human inner monologue. The structured, temporal nature of the knowledge graph enables model-based planning rather than purely retrieval-based generation. Claims to be the first RAG agent to employ interactive retrieval in a RAG pipeline.

### Architecture

- **Knowledge Graph Backbone** — Provides structured, queryable memory with temporal awareness. Entities and relationships are indexed with temporal metadata.
- **Model-Based Planning** — Structured memory enables planning grounded in an internal world model (a learned environment model) rather than pure retrieval.
- **Multi-Turn Interactive Retrieval (Inner Monologue)** — Instead of single-pass RAG, DAVIS iteratively queries and refines knowledge across multiple reasoning turns, building deeper understanding.
- **World Model Component** — A trained model of the environment that supports both scientific planning tasks and multi-hop QA. KG is updated after every observation to stay current.

### Key Results

- Substantially improved performance on ScienceWorld — 8 out of 9 elementary science subjects.
- World Model achieves competitive performance on HotpotQA and MuSiQue (multi-hop QA).
- Accepted at **Findings of EMNLP 2025**.

### Lyra Adoption Plan

- **Phase 1:** Replace Lyra's single-pass document retrieval with a DAVIS-style multi-turn interactive retrieval loop — the agent iteratively queries and refines its knowledge before synthesizing findings.
- **Phase 2:** Build a research knowledge graph from Lyra's accumulated sessions, with temporal edges tracking when claims were verified, challenged, or superseded.
- **Phase 3:** Implement the inner monologue mechanism as Lyra's internal verification loop — before publishing a finding, the agent engages in multi-turn self-questioning against its knowledge graph.
- **Impact:** Medium | **Effort:** High | **Priority:** P2

### Caveats

- Knowledge graph construction and maintenance is expensive — extracting entities and relationships from unstructured research documents requires additional NLP pipeline.
- The inner monologue adds multiple LLM calls per reasoning step, increasing both latency and cost.
- Temporal reasoning in knowledge graphs is an active research area with no settled best practices.
- ScienceWorld is a narrow domain — generalizing to open-ended research tasks is unproven.

---

## 7. CFGM (2508.15305)

### Core Innovation

CFGM introduces **multi-granularity memory grounding** that spans from coarse themes to fine details. The key innovation is bidirectional: during training, coarse-grained focus points guide which experiences to collect; during inference, fine-grained grounding enables self-QA reflection when the agent encounters environmental anomalies. This replaces single-granularity memory (which is bounded by experience quality) with a structured, layered approach. Query-dependent retrieval granularity: "What did I work on last week?" retrieves coarse session-level themes; "What was the exact error in file X?" retrieves fine turn-level details.

### Architecture

Two-phase operation:

- **Training Phase** — Environmental information is distilled into coarse-grained focus points that steer experience collection. Each collected experience is processed into hybrid-grained actionable tips.
- **Inference Phase** — Task-relevant experiences and tips are retrieved to inform planning. When environmental anomalies occur (unexpected states, plan failures), the LLM performs fine-grained situational grounding, then engages in self-QA reflection to revise its plan.

Pipeline: Coarse guidance → Experience collection → Tip extraction → Retrieval → Reflection-based correction. Hierarchical retrieval: coarse filter first (fast, cheap) → fine filter second (expensive, precise).

### Key Results

- Accepted at **EMNLP 2025 Main Conference**.
- 27-page paper with 15 figures, indicating substantial empirical validation (specific quantitative metrics not available from abstract alone).
- Training-free adaptation: enhances LLM agents without costly fine-tuning.

### Lyra Adoption Plan

- **Phase 1:** Implement coarse-grained focus point extraction from Lyra's research task descriptions to guide which sources to prioritize during deep research.
- **Phase 2:** Add anomaly detection — when Lyra encounters contradictory sources or unexpected findings, trigger fine-grained situational grounding and self-QA reflection.
- **Phase 3:** Build the hybrid-grained tip extraction pipeline from completed research sessions to create a growing library of research heuristics.
- **Impact:** Medium | **Effort:** Low | **Priority:** P2

### Caveats

- Quantitative results were not available from the abstract page; the paper's empirical strength is inferred from acceptance at a top venue.
- "Anomaly" definition is domain-dependent — what constitutes an anomaly in open-ended research is fuzzier than in embodied environments.
- The self-QA reflection mechanism adds LLM calls when anomalies are detected, potentially compounding errors if the reflection itself hallucinates.
- Coarse focus points may bias the agent toward certain research directions and cause premature narrowing.

---

## 8. MemSearcher (2511.02805)

### Core Innovation

MemSearcher maintains **compact, question-relevant memory across multi-turn interactions**, replacing the standard practice of concatenating full interaction history into the context window. The key training innovation is **multi-context GRPO** (Group Relative Policy Optimization), which propagates trajectory-level advantage signals to all turns, enabling end-to-end RL optimization of multi-turn agent behavior despite each turn operating under a different LLM context.

### Architecture

- **Compact Memory Store** — Instead of dumping full history into context, the agent maintains a dynamically managed memory that retains only question-relevant information. Context length stays nearly constant across turns.
- **Multi-Context GRPO** — Standard RL for multi-turn agents fragments optimization because each turn has a distinct context. Multi-context GRPO computes advantages at the trajectory level and backpropagates them to every turn, unifying the learning signal.
- **Reason-Search-Update Loop** — Each turn: reason about the current state, search for information, update the compact memory store.

### Key Results

- Outperforms strong ReAct-style (history-concatenation) baselines on multiple public benchmark datasets.
- Achieves nearly constant token counts per turn, dramatically reducing GPU memory and compute overhead vs. baselines whose context grows linearly with turn count.
- Accepted to **ACL 2026**. Code at github.com/icip-cas/MemSearcher.

### Lyra Adoption Plan

- **Phase 1:** Replace Lyra's full-history context accumulation with MemSearcher-style compact memory management for multi-turn research interactions.
- **Phase 2:** Implement multi-context GRPO training for Lyra's agent policy — this requires a Lyra-specific RL training pipeline with trajectory-level reward signals.
- **Phase 3:** Apply the compact memory approach to Lyra's tool-calling history, keeping only tool outputs relevant to the current research question.
- **Impact:** Medium | **Effort:** High (for GRPO training) | **Priority:** P2

### Caveats

- Multi-context GRPO requires training the agent with RL, which is infrastructure-heavy and requires careful reward design.
- The approach assumes a clear notion of "question-relevance" — for open-ended research, defining relevance dynamically is harder than for factoid QA.
- Compact memory may drop information that later becomes relevant as the research direction evolves.
- GRPO is relatively new and less battle-tested than PPO/DPO.

---

## 9. Memp (2508.06433)

### Core Innovation

Memp introduces **learnable, lifelong procedural memory** that evolves through Build-Retrieval-Update cycles. The key insight is that agent procedures should not be static, hand-engineered prompts but should continuously improve from experience — new procedures are added, incorrect ones are corrected, and obsolete ones are deprecated. Procedural memory is represented at two levels: detailed step-by-step instructions and high-level script abstractions.

### Architecture

Three interconnected lifecycle components:

- **Build** — Past agent trajectories are processed into structured procedural memory, capturing both granular action sequences and abstracted script-level patterns.
- **Retrieval** — At inference time, relevant procedures are fetched from the repository to guide the agent on analogous tasks.
- **Update** — A continuous refinement loop: add new procedures, correct existing ones based on new outcomes, deprecate obsolete entries. This keeps memory evolving alongside expanding experience.

The architecture treats procedural memory as a dynamic, growing resource, not a static prompt template.

### Key Results

- Steady improvement on TravelPlanner and ALFWorld as the memory repository was progressively refined through iterative Build-Retrieval-Update cycles.
- Cross-model transferability: procedural memory built by a stronger model retains value when migrated to a weaker model — a form of knowledge distillation without training.
- Accepted at **Findings of ACL 2026**. Code at github.com/zjunlp/MemP.

### Lyra Adoption Plan

- **Phase 1:** Implement Build — after each Lyra research session, extract successful procedural patterns (search strategies, verification workflows, synthesis approaches) into a procedural memory store.
- **Phase 2:** Implement Retrieval — before starting a new research task, retrieve relevant procedures from the store to guide Lyra's approach.
- **Phase 3:** Implement Update — track which procedures lead to successful vs. failed research outcomes, correct failing procedures, and deprecate those made obsolete by tool or methodology changes.
- **Impact:** Medium | **Effort:** Medium | **Priority:** P2

### Caveats

- The Build phase requires robust trajectory-to-procedure extraction, which is itself a hard NLG problem.
- Update/deprecation decisions are binary but procedural effectiveness is continuous — a procedure may be "sometimes useful" rather than clearly correct or obsolete.
- Cross-model transfer demonstrated on narrow domains (TravelPlanner, ALFWorld); transfer to complex research workflows is unproven.
- Procedural memory growth is unbounded — without careful management, retrieval quality degrades as the store grows (cf. MSI-Agent's insight selection).

---

## 10. PersonaAgent (2506.06254)

### Core Innovation

PersonaAgent enables **test-time personalization** by combining episodic memory (specific past interactions) with semantic memory (generalized user preferences) into per-user persona prompts. The key innovation is the bidirectional feedback loop: memory informs the persona, the persona governs actions, and action outcomes refine the memory. Additionally, a test-time alignment strategy optimizes persona prompts on the fly by simulating recent interactions and minimizing loss against ground-truth responses — no retraining required.

### Architecture

- **Personalized Memory Module** — Episodic memory records specific past interactions; semantic memory captures generalized user preferences and knowledge.
- **Personalized Action Module** — Equips the agent to perform tool-use actions customized to each user's needs.
- **Persona (System Prompt)** — A unique prompt per user that functions as the central bridge: memory informs the persona, persona governs actions, action outcomes feed back into memory for continuous refinement.
- **Test-Time Alignment** — During inference, the system simulates the most recent _n_ interactions and optimizes the persona prompt by minimizing textual loss between simulated outputs and actual ground-truth responses.

### Key Results

- Substantially outperforms baseline methods on personalization of the action space.
- Demonstrates robust scalability during test-time real-world deployment.
- Accepted at **ACL 2026**.

### Lyra Adoption Plan

- **Phase 1:** Implement per-user episodic memory for Lyra — track each user's research history, preferred depth, favored sources, and typical interaction patterns.
- **Phase 2:** Build semantic memory that generalizes across a user's sessions to infer their research preferences (e.g., "this user prefers primary sources over summaries").
- **Phase 3:** Deploy test-time alignment — after each research interaction, use the user's feedback (explicit or implicit) to refine their persona prompt.
- **Impact:** Medium | **Effort:** Medium | **Priority:** P3

### Caveats

- Per-user persona prompts add storage overhead proportional to the user base.
- Test-time alignment requires ground-truth responses for loss computation — defining "ground truth" for open-ended research is substantially harder than for task-completion scenarios.
- Privacy: detailed per-user memory stores are sensitive and require careful handling.
- The bidirectional feedback loop can amplify biases — if initial persona inferences are wrong, action outcomes based on them may reinforce the error.

---

## 11. Contextual Experience Replay (2506.06698)

### Core Innovation

CER enables **training-free self-improvement through in-context experience replay**. Unlike methods requiring gradient updates or fine-tuning, CER accumulates past agent trajectories (successes and failures) into a dynamic memory buffer, synthesizes them into reusable knowledge snippets, and retrieves relevant experiences to augment the agent's context window for new tasks. All learning happens entirely within the context window at inference time — no weight modification.

### Architecture

- **Experience Accumulation** — Agent interactions are recorded, capturing both environment dynamics and decision patterns.
- **Experience Synthesis** — Raw trajectories are distilled into compact, reusable knowledge snippets.
- **Contextual Retrieval** — For each new task, relevant past experiences are fetched and inserted into the agent's context window, effectively augmenting the prompt with learned environmental knowledge.
- **Model-Agnostic** — No modification to the underlying LLM weights; works with any base model.

### Key Results

| Benchmark | Metric | Result |
|---|---|---|
| WebArena (GPT-4o baseline improvement) | Relative gain | **+51.0%** |
| WebArena | Average success rate | 36.7% |
| VisualWebArena | Success rate | 31.9% |

Accepted at **ACL 2025**.

### Lyra Adoption Plan

- **Phase 1:** Implement experience accumulation — record every Lyra deep-research trajectory (search queries, source evaluations, synthesis decisions, final report quality).
- **Phase 2:** Build the experience synthesis pipeline — distill raw trajectories into compact "research lesson" snippets.
- **Phase 3:** At the start of each new research task, retrieve the top-k most relevant past experiences and inject them into Lyra's context as few-shot guidance.
- **Impact:** Medium | **Effort:** Medium | **Priority:** P2

### Caveats

- Experience retrieval consumes context window space — direct tradeoff between how many past experiences to include and space remaining for the current task.
- The synthesis step is critical and unverified if done by the agent itself — bad syntheses produce misleading guidance.
- WebArena improvement (51%) is relative to a low GPT-4o baseline (24.3% to 36.7%); absolute improvement is 12.4 percentage points.
- Assumes task similarity — for novel research questions very different from past experience, retrieved experiences may be irrelevant or misleading.

---

## 12. ARAG (2506.21931)

### Core Innovation

ARAG injects **agentic reasoning into the RAG pipeline for personalized recommendations** using four specialized LLM agents. The key insight is that standard RAG relies on static retrieval heuristics that fail to capture nuanced user preferences in dynamic scenarios. By decomposing the pipeline into specialized agents (User Understanding, NLI, Context Summary, Item Ranking), each stage benefits from LLM reasoning rather than heuristic rules.

### Architecture

Four-agent collaborative pipeline on top of a RAG backbone:

- **User Understanding Agent** — Condenses user preferences by analyzing both long-term behavioral history and current session context.
- **NLI (Natural Language Inference) Agent** — Evaluates semantic compatibility between RAG-retrieved candidate items and inferred user intent, performing entailment/contradiction-style reasoning.
- **Context Summary Agent** — Aggregates and distills the NLI agent's outputs into a coherent summary.
- **Item Ranker Agent** — Produces a final ranked ordering based on contextual fit.

### Key Results

- Up to **42.1% improvement in NDCG@5** over baselines.
- Up to **35.5% improvement in Hit@5** over baselines.
- Consistent outperformance against both standard RAG and recency-based methods across three datasets.
- Ablation study confirmed each agentic component contributes meaningfully.

### Lyra Adoption Plan

- **Phase 1:** Apply the ARAG pipeline to Lyra's source selection — treat candidate sources as "items" to be ranked by relevance to the research question.
- **Phase 2:** Implement the NLI agent for source verification — evaluate whether a source's claims semantically entail, contradict, or are neutral toward the research hypothesis.
- **Phase 3:** Extend the multi-agent ranking pipeline to Lyra's final report generation — rank candidate claims, evidence strength, and synthesis approaches before producing the final output.
- **Impact:** Low | **Effort:** High | **Priority:** P3

### Caveats

- Designed for recommendation, not research — the NLI agent's entailment reasoning may not transfer cleanly to scientific claim verification.
- Four-agent pipeline adds significant latency and cost to each ranking operation.
- The User Understanding Agent assumes structured user history; adapting to unstructured research contexts requires additional engineering.
- Recommendation metrics (NDCG, Hit@5) may not capture what matters for research quality.

---

## 13. Cross-Paper Synthesis & Lyra Integration Roadmap

### Thematic Clusters

| Cluster | Papers | Core Mechanism |
|---|---|---|
| **Context Compression** | COMPASS, ACON, MemSearcher | Reduce context bloat via curation, optimization, or selective retention |
| **Multi-Agent Distribution** | ExtAgents, ARAG | Distribute knowledge/processing across agents to exceed single-context limits |
| **Structured Long-Term Memory** | DAVIS, CFGM, MSI-Agent | Knowledge graphs, multi-granularity memory, insight databases |
| **Procedural & Experiential Memory** | Memp, CER | Learn procedures and replay experiences across tasks |
| **Cross-Session Continuity** | AnnaAgent, PersonaAgent | Multi-session memory, per-user persona evolution |

### Recommended Lyra Integration Priority

```
Priority 1 (Immediate — Quick Wins, Low Effort):
  ├── COMPASS-style Context Manager → curate long-horizon research sessions
  ├── ExtAgents-style parallel distribution → massive-scale research fan-out
  ├── AnnaAgent-style tertiary memory → cross-session continuity with meta-index
  └── ACON-style compression middleware → reduce token costs immediately

Priority 2 (Medium-Term — Requires Infrastructure Build):
  ├── MemSearcher-style compact memory → stable context for search agents
  ├── Memp-style procedural memory → capture reusable research workflows
  ├── MSI-Agent-style insight database → multi-scale learning from sessions
  ├── CER-style experience replay → leverage past sessions for new tasks
  ├── CFGM-style coarse-to-fine memory grounding → anomaly-aware research
  └── DAVIS-style knowledge graph + inner monologue → structured reasoning

Priority 3 (Long-Term — Advanced, High Effort):
  ├── PersonaAgent-style per-user personalization → adaptive user experience
  └── ARAG-style agentic ranking pipelines → quality-optimized source selection
```

### Key Architectural Insights

1. **Context is the bottleneck** — COMPASS names it explicitly, ACON measures it (26–54% waste), MemSearcher shows it can be made nearly constant. Any Lyra architecture must treat context as a first-class, managed resource rather than a passive accumulation buffer.

2. **Memory is inherently multi-scale** — CFGM, MSI-Agent, and AnnaAgent all converge on the finding that effective memory must operate at multiple granularities simultaneously: coarse themes for navigation, fine details for execution, and cross-session persistence for continuity. A single retrieval granularity is insufficient.

3. **Learning without training is viable** — CER (+51% on WebArena), PersonaAgent's test-time alignment, and CFGM's training-free adaptation all demonstrate that significant agent improvement is achievable through in-context mechanisms without weight updates. This is the cheapest and fastest path to improvement.

4. **Procedural knowledge transfers across model sizes** — Memp shows that procedures learned by strong models transfer to weak models. Strategy: use Opus-class models to build Lyra's procedural memory, then deploy with Haiku/Sonnet-class execution for cost efficiency.

5. **The retrieval-generation gap requires agentic bridging** — DAVIS and ARAG both show that single-pass retrieval is insufficient; multi-turn, agentic retrieval with inner monologue or multi-agent reasoning consistently outperforms static RAG. Retrieval should be an active, iterative process, not a one-shot lookup.

6. **Separation of concerns scales better than monolithic agents** — COMPASS's tripartite design and ARAG's four-agent pipeline both demonstrate that decomposing agent responsibilities produces better outcomes than asking one model to simultaneously execute, monitor, and manage context.

### Risks and Open Questions

- **Compounding errors in multi-agent systems**: When COMPASS's Context Manager produces a bad brief, the Meta-Thinker makes bad interventions, and the Main Agent executes bad plans. Error propagation in hierarchical/multi-agent systems lacks formal analysis.
- **Memory staleness and contradiction**: All retrieval-based memory papers assume memory improves with accumulation, but stale or contradicted memories (a source retracted, a procedure made obsolete) can actively harm performance. Only Memp explicitly addresses deprecation.
- **Privacy and security of persistent memory**: AnnaAgent and PersonaAgent store detailed user interaction histories. For a research agent like Lyra, storing user research queries and findings across sessions creates a sensitive data store requiring careful access control and retention policies.
- **Evaluation gap between benchmarks and reality**: Most papers evaluate on narrow benchmarks (QA, planning games, recommendation). Real open-ended research quality is substantially harder to measure automatically, and paper results may not transfer to Lyra's use case without significant adaptation engineering.
- **Cost accumulation in multi-component architectures**: Each additional component (Meta-Thinker, Context Manager, NLI Agent, etc.) adds per-turn LLM calls. The cumulative API cost of a fully integrated system spanning all 12 papers' techniques would be substantial and must be weighed against the marginal improvement each component provides.

---

*Analysis compiled from arxiv abstracts and metadata. Full-text reading of each paper is recommended before implementation, particularly for architectural details, ablation studies, and quantitative results that abstracts cannot fully capture. Papers in Priority 1 should be read in full first.*
