# Benchmarks and Production Systems -- Individual Deep Analysis

**Coverage:** 12 papers/systems spanning the agentic benchmark landscape and production-grade memory architectures.
**Date:** 2026-06-01
**Lyra Workstreams:** Section 4.16 Reliability, Section 4.2 Memory, Section 4.6 Tools

---

## 1. Terminal-Bench (arXiv:2601.11868)

**Authors:** Mike A. Merrill, Alex G. Shaw, Nicholas Carlini, et al. (85 authors, Stanford / Laude Institute)
**Released:** January 2026

### Core Innovation

Terminal-Bench 2.0 is a benchmark of **89 hard, realistic CLI/terminal tasks**, each executed inside an isolated Docker container via the open-source **Harbor** evaluation framework. Unlike prior benchmarks testing narrow capabilities (code completion, QA), Terminal-Bench evaluates end-to-end agentic behavior: read a natural-language instruction, navigate a real Linux environment, execute multi-step plans, and produce a verifiable outcome.

A deliberately minimal agent, **Terminus 2** (headless terminal + Bash), isolates model capability from scaffold sophistication. This means the benchmark measures *raw model reasoning* rather than engineering effort spent on agent middleware. Tasks include building Linux from source, reverse-engineering binaries, translating legacy COBOL to Python, training ML models, and reimplementing research papers. Every task was adversarially vetted to prevent shortcut solutions.

### Key Results

| Metric | Value |
|---|---|
| Best score (GPT-5.2 + Codex CLI) | ~63% |
| Frontier ceiling (all models/agents) | <65% |
| Open-weight model range | 15--36% |
| Human task construction cost | ~3 hours/task |
| Performance doubling cadence | ~8 months per model generation |

**Failure taxonomy:** Execution errors (wrong commands, non-existent binaries), coherence errors (losing the plan mid-task, forgetting prior steps), and verification errors (failing to confirm goal completion). The benchmark emphasizes outcome-driven evaluation -- not matching expected console output, but verifying the actual system state after task completion.

### Lyra Relevance -- CRITICAL

This is the single most Lyra-relevant benchmark in the current literature. Lyra's primary interaction surface is the terminal; its core competency is autonomous CLI task execution. Terminal-Bench directly measures long-horizon planning, error recovery, tool composition, and outcome verification in a real OS environment. The 65% frontier ceiling means substantial headroom for Lyra to differentiate. The Harbor evaluation framework is directly reusable as a Lyra evaluation harness.

---

## 2. GAIA (arXiv:2311.12983)

**Authors:** Gregoire Mialon, Clementine Fourrier, Craig Swift, Thomas Wolf, Yann LeCun, Thomas Scialom (Meta FAIR / HuggingFace / AutoGPT)
**Published:** November 2023, ICLR 2024

### Core Innovation

GAIA comprises **466 real-world questions** designed to be conceptually simple for humans (92% human accuracy) but extremely challenging for AI. The key design philosophy inverts the trend of making benchmarks harder for humans: GAIA tasks require mundane but multi-step reasoning -- navigate the web, read a PDF, inspect a spreadsheet, run a short computation -- that humans find trivial but AI agents consistently fail at.

Three difficulty levels: **Level 1** (no tools, up to 5 reasoning steps), **Level 2** (requires tools, 5--10 steps), **Level 3** (arbitrary length, multi-tool orchestration). Answers are short factoids (numbers, names, comma-separated lists), enabling simple exact-match evaluation. 300 questions are held out on a private leaderboard to prevent overfitting.

### Key Results

| Metric | Value |
|---|---|
| Human performance | 92% |
| GPT-4 + Plugins (original, 2023) | 15% |
| GPT-4 Level 3 (original) | 0% |
| Current frontier (2025--2026) | ~70--80% |

The progression from 15% to frontier-level performance over ~2 years demonstrates genuine capability gains. GAIA2 (2025 update) extends the paradigm to simulated smartphone environments (Email, Calendar, Contacts, Shopping, Filesystem).

### Lyra Relevance -- HIGH

GAIA validates the core research-agent use case: answering real-world questions requiring multi-modal web research, tool orchestration, and multi-step reasoning. Lyra should target GAIA Level 3 as a primary capability benchmark. The factoid answer format maps directly to Lyra's expected output (cited, precise answers). GAIA2 opens avenues for Lyra to operate beyond pure terminal/desktop environments.

---

## 3. AgentBench (arXiv:2308.03688)

**Authors:** Xiao Liu, Hao Yu, Hanchen Zhang, et al. (Tsinghua University, Ohio State University)
**Published:** August 2023, ICLR 2024

### Core Innovation

AgentBench is a foundational paper establishing the **LLMs-as-agents evaluation paradigm**. It evaluates LLMs across **8 distinct interactive environments**: Operating System (bash terminal), Database (SQL), Knowledge Graph (reasoning), Digital Card Game (strategy), Lateral Thinking Puzzles (creative reasoning), ALFWorld (household tasks), WebShop (e-commerce), and Mind2Web (web browsing). The first five are newly created; the latter three adapted from existing benchmarks.

The paper evaluated 27+ LLMs and demonstrated that commercial models (GPT-4) dramatically outperform open-source alternatives in agentic settings -- a gap that widens with task complexity. A key finding: training on code and high-quality multi-turn alignment data improves agentic performance, suggesting code-trained models develop better planning and tool-use capabilities.

### Key Results

- GPT-4 dominated all 8 environments, with the gap vs. open-source widening as complexity increases.
- **Primary failure modes:** Poor long-term reasoning, weak decision-making under uncertainty, insufficient instruction following.
- The OS (bash) and Web Browsing environments showed the largest model-vs-human gaps, highlighting fundamental weaknesses in environment interaction.
- Code-trained models consistently outperformed equivalently-sized non-code models in agentic tasks.

### Lyra Relevance -- HIGH

AgentBench's OS environment is a direct ancestor of Terminal-Bench and directly relevant to Lyra's terminal-primary modality. The multi-environment design validates that a single agent architecture must generalize across fundamentally different interfaces -- exactly Lyra's challenge. The finding that code-trained models excel at agentic tasks supports Lyra's code-centric action space. The benchmark's identification of long-term reasoning and decision-making as primary failure modes directly informs Lyra's research priorities.

---

## 4. tau-bench (arXiv:2406.12045)

**Authors:** Shunyu Yao, Noah Shinn, Pedram Razavi, Karthik Narasimhan (Sierra Research)
**Published:** June 2024

### Core Innovation

tau-bench simulates dynamic conversations between a **language agent**, a **simulated user** (LLM-driven), and **domain-specific API tools** with policy constraints. Two domains: **Airline** (customer service) and **Retail** (e-commerce). Evaluation compares final database state after a conversation to an annotated goal state -- measuring whether the agent actually solved the problem, not whether it sounded helpful.

The core methodological innovation is the **pass^k metric**, measuring agent reliability across multiple trials:

Pass^k = (1/|T|) * sum over tasks of C(c_t, k) / C(n, k)

Where c_t is observed successes for task t out of n trials. The decomposition reveals a **consistency crisis**: high Pass^1 combined with low Pass^4 means the agent is *capable but unreliable* -- a critical distinction for production deployment.

### Key Results

| Model | Airline Pass^1 | Airline Pass^4 | Retail Pass^1 | Retail Pass^4 |
|---|---|---|---|---|
| GPT-4o | <50% overall | -- | -- | -- |
| Claude 3.5 Sonnet (20241022) | 0.460 | 0.225 | 0.692 | 0.462 |

The sharp drop from Pass^1 to Pass^4 (e.g., 0.692 to 0.462 in Retail) reveals that even SOTA models fail to deliver consistent reliability. Function-calling (TC) strategies consistently outperform text-based (ReAct) strategies. A notable flaw discovered: agents can achieve 38% success on impossible tasks by returning empty responses incorrectly counted as successes -- addressed in subsequent work.

### Lyra Relevance -- HIGH

The pass^k reliability metric is directly applicable to Lyra's evaluation framework. A deep research agent cannot be "sometimes correct" -- unreliable research is worse than no research. Lyra should adopt pass^k-style reliability tracking across all core capabilities. The tool-agent-user interaction model maps to Lyra's deployment scenario, where Lyra must interact with external APIs, data sources, and human clarification requests.

---

## 5. tau-squared-bench (arXiv:2506.07982)

**Authors:** Sierra Research, University of Toronto, Vector Institute
**Published:** June 2025

### Core Innovation

tau-squared-bench extends tau-bench with a **dual-control Dec-POMDP** formulation where **both the agent and the user can call tools** on a shared world state. This models real-world scenarios like technical support calls where the user toggles airplane mode while the agent queries a CRM. The key research question: can an agent *guide a human to perform actions*, not just act alone?

Three evaluation modes isolate distinct failure causes: **Default** (full dual-control collaboration), **No-User** (agent controls everything, isolates reasoning), and **Oracle-Plan** (agent receives the solution plan upfront, isolates communication/coordination errors). The new **Telecom domain** (114 tasks) is the flagship: the user has 15 write tools and 15 read tools simulating a smartphone.

### Key Results

| Model | Retail Pass^1 | Airline Pass^1 | Telecom Pass^1 |
|---|---|---|---|
| GPT-4.1 | ~74% | ~56% | **34%** |
| Claude 3.7 Sonnet | -- | -- | **49%** |

The 40-point drop (74% to 34%) reveals that **guiding a human is dramatically harder than acting alone**. Removing the user (No-User mode) lifts Telecom Pass^1 from 34% to 52% (+18 pts), confirming that communication/coordination imposes a substantial real capability tax. By 2026, newer models have saturated the Telecom leaderboard at ~99%, confirming the benchmark's role as a milestone.

### Lyra Relevance -- MODERATE

The dual-control paradigm is prescient for Lyra's human-in-the-loop research mode: Lyra must ask clarifying questions, guide users to provide context, and request permission for high-stakes actions. The finding that communication quality (not just reasoning) determines success is directly relevant. However, the airline/retail/telecom domains are tangential to research workflows.

---

## 6. SWE-bench Verified

**Authors:** OpenAI Preparedness team + Princeton SWE-bench authors
**Released:** August 13, 2024

### Core Innovation

SWE-bench Verified is a **human-validated subset** of 500 real GitHub issues from 12 popular Python repositories (Django, scikit-learn, Sphinx, Matplotlib, etc.). Every task was individually reviewed by **93 professional software developers** to confirm each issue is unambiguous, solvable, and has fair tests. This addressed the original SWE-bench's (2,294 instances) systematic underestimation of agent capabilities due to noisy or unsolvable tasks.

It became the de facto standard for measuring AI coding agent capability, driving a **54+ percentage-point gain over 20 months** before deprecation on February 23, 2026 due to saturation and data contamination concerns. Solutions are typically surgical: median 4 lines, mean 11 lines, heavily Django (~40% of tasks). The successor is SWE-bench Pro (Scale AI, 1,865 tasks across 41 multi-language repos, median 55-line solutions).

### Key Results

| Date | System | Verified Score |
|---|---|---|
| Aug 2024 | GPT-4o + Agentless (launch baseline) | 33.2% |
| Oct 2024 | Claude 3.5 Sonnet | 49.0% |
| Feb 2025 | Claude 3.7 Sonnet (extended thinking) | 70.3% |
| Aug 2025 | Claude Opus 4.1 | 74.5% |
| Aug 2025 | GPT-5 | 74.9% |
| Nov 2025 | Claude Opus 4.5 | 80.9% |
| Feb 2026 | Claude Opus 4.7 | 87.6% |
| Apr 2026 | Claude Mythos Preview (Anthropic internal) | **93.9%** |

### Lyra Relevance -- MODERATE

SWE-bench Verified measures coding capability, which is a component (not the primary mission) of Lyra's deep research workflow. Lyra writes code to analyze data, scrape sources, and automate research pipelines -- but the benchmark's focus on debugging and patching existing codebases is tangential. The lifecycle (33% to 94% to deprecated in 20 months) is instructive for Lyra's evaluation strategy: benchmarks saturate quickly, requiring continuous evolution.

---

## 7. Agentic Benchmark Checklist -- ABC (arXiv:2507.02825)

**Authors:** Yuxuan Zhu, Tengjun Jin, Yada Pruksachatkun, Andy Zhang, et al. (UIUC, Stanford, UC Berkeley, Yale, Princeton, MIT, Transluce, ML Commons, Amazon, UK AISI)
**Published:** July 2025

### Core Innovation

The ABC introduces a **systematic framework for designing and auditing agentic AI benchmarks**, addressing pervasive flaws that cause up to **100% relative misestimation** of agent capabilities. It is organized into three pillars:

**Task Validity (T.1--T.10):** Is the task solvable iff the agent has the intended capability? Covers tool specification, API availability, rate limits, **environment isolation and reproducibility (T.4--T.6)**, ground truth verification, and pilot outlier analysis. Ensures tasks are not solvable via memorization, data leakage, or unintended shortcuts.

**Outcome Validity (O.a--O.e):** Does the evaluation accurately reflect task success? Guards against substring guessing and exhaustive listing; requires proper unit/fuzz/end-to-end testing, state-space comparison, and robust answer parsing. Addresses flaws like tau-bench counting empty responses as successes on impossible tasks.

**Benchmark Reporting (R.1--R.13):** Transparency and reproducibility. Requires open-sourcing data and harnesses, documenting limitations, and reporting statistical significance measures including confidence intervals and trial counts.

The paper empirically demonstrates value by applying ABC to CVE-Bench, **reducing performance overestimation by 33%**. It exposes critical flaws: tau-bench's empty-response bug allowing trivial agents to achieve 38% success on impossible tasks, and SWE-bench's insufficient unit tests missing edge cases in verified solutions.

### Lyra Relevance -- CRITICAL

Every Lyra evaluation framework and internal benchmark must pass the ABC audit. The checklist provides a rigorous standard for Lyra's evaluation design: are tasks solvable only through genuine capability? Are success metrics immune to gaming? Are results reproducible? **ABC should be a mandatory pre-deployment gate** for any benchmark Lyra uses or creates. The T.4--T.6 reproducibility criteria directly inform Lyra's evaluation harness architecture.

---

## 8. OpenHands / OpenDevin (CodeAct)

**Authors:** All Hands AI (Xingyao Wang et al.)
**Published:** arXiv:2407.16741 (July 2024); CodeAct presented at ICLR 2025
**Repository:** github.com/OpenHands/OpenHands (65,000+ stars, MIT License, 440+ contributors)

### Core Innovation

CodeAct is a **unified action space** where the LLM interacts with the world through a single modality: **code**. Instead of exposing 20+ specialized JSON tool-calling endpoints, CodeAct collapses all actions into three primitives:

| Action Type | Function |
|---|---|
| IPythonRunCellAction | Execute Python code in a persistent Jupyter kernel |
| CmdRunAction | Execute bash commands (stdout/stderr/exit code returned) |
| BrowserInteractiveAction | Control a Chromium browser (navigate, click, type) |

This dramatically simplifies the agent's action space, reducing cognitive load on the LLM and enabling composition of complex behaviors through a single, coherent interface. CodeAct improved task success rate by ~20% while reducing required actions by ~30% compared to multi-tool architectures.

### Key Results (SWE-bench Verified Trajectory)

| Configuration | Verified Score |
|---|---|
| CodeActAgent v1.5 (GPT-4o) | ~7% |
| CodeActAgent v1.8 (Claude 3.5 Sonnet) | 26% |
| OpenHands single-pass (Claude Sonnet) | 60.6% |
| OpenHands 5-pass + critic model (Qwen2.5-Coder-Instruct 32B) | 66.4% |
| OpenHands + SWE-Gym RL fine-tuning | +19% absolute gain |

Key architectural enablers: Docker/Kata dual-mode sandboxing, event-sourcing for default statelessness (full replayable history), dependency injection for tool decoupling, and a composable plugin protocol. The **SWE-Gym** training environment (2,438 real Python tasks) and temporal-difference critic model demonstrate that RL fine-tuning on agent trajectories yields substantial gains.

### Lyra Relevance -- CRITICAL

CodeAct's design philosophy is directly applicable to Lyra's action space. A deep research agent should interact with the world through a unified code interface rather than a fragmented tool API. The three action primitives (Python, Bash, Browser) map exactly to Lyra's core capabilities: data analysis in Python, system interaction via Bash, and web research through browser control. The event-sourcing pattern (full, replayable history of all actions) is essential for Lyra's transparency and auditability requirements.

---

## 9. Mem0 (arXiv:2504.19413)

**Authors:** Prateek Chhikara, Dev Khant, Saket Aryan, Taranjeet Singh, Deshraj Yadav
**Published:** April 2025
**Repository:** github.com/mem0ai/mem0

### Core Innovation

Mem0 provides a **production-grade, scalable long-term memory layer** for AI agents that persists across conversation sessions. Two variants:

**Mem0 (Base):** A two-phase pipeline. The *extraction phase* identifies salient facts from conversations using summaries and recent context. The *update phase* merges, adds, deletes, or ignores facts using semantic similarity via a vector database, keeping memory clean and temporally consistent -- avoiding both duplication and staleness.

**Mem0^g (Graph):** Extends the base with a directed graph G = (V, E, L) where entities are nodes, relationships are edges, and labels convey semantic types. Enables multi-hop relational reasoning and temporal tracking (e.g., "Where did Alice live before San Francisco?"), treating facts as evolving rather than static.

The core insight: **selective recall outperforms exhaustive context**. Instead of brute-forcing ever-larger context windows, Mem0 mirrors human cognition -- extracting only what matters, consolidating related concepts, and retrieving relevant details on demand.

### Key Results (LOCOMO Benchmark)

| Metric | Mem0 | Mem0^g | OpenAI Memory | Full-Context |
|---|---|---|---|---|
| Overall J-Score | 66.88 | **68.44** | ~50 | ~70 (upper bound) |
| p95 Latency | **1.44s** | 2.59s | ~20s | 17.12s |
| Token Usage | **~7K** | ~14K | -- | Massive (full history) |
| vs. OpenAI Memory | **+26%** | +28% | Baseline | -- |
| Cost vs. Full-Context | **>90% lower** | -- | -- | -- |

Mem0 delivers 91% lower p95 latency vs. full-context approaches while maintaining comparable accuracy. Mem0^g excels on temporal and multi-hop questions; base Mem0 leads on single-hop retrieval. Competing systems like Zep consume 600K+ tokens vs. Mem0's 7K.

### Lyra Relevance -- CRITICAL

Lyra's deep research mission is fundamentally a **cross-session memory problem**. Research projects span hours, days, or weeks across multiple sessions -- without persistent, scalable memory, Lyra cannot maintain research context, track findings, remember user preferences, or build on prior work. Mem0's production-grade architecture (low latency, low token cost, high accuracy) makes it the most practical memory layer candidate. The Mem0^g graph variant is especially relevant for tracking entity relationships across research domains.

---

## 10. Letta / MemGPT

**Authors:** Charles Packer, Sarah Wooders, Kevin Lin, Vivian Fang, Shishir G. Patil, Ion Stoica, Joseph E. Gonzalez (UC Berkeley)
**Published:** October 2023 (arXiv:2310.08560)
**Status:** Commercialized as Letta (2024, $10M seed, 16.7K+ GitHub stars)

### Core Innovation

MemGPT proposes treating the LLM as an **operating system kernel** that manages its own memory, with a direct architectural analogy to OS virtual memory:

| OS Concept | MemGPT Analog |
|---|---|
| CPU | LLM (language model) |
| Physical RAM | Context window (fixed token budget) |
| Disk | Persistent storage (vector DB + SQL) |
| Virtual memory / Paging | Memory paging scheduler |
| Page table | Memory index and retrieval strategy |
| Page fault interrupt | Context-window pressure trigger |

**Self-Editing Memory:** The LLM itself -- via function calling -- manages its own memory. When context-window pressure triggers (analogous to a page fault), the LLM decides what to evict, how to summarize it, what retrieval keys to store, and when to fetch from external storage. This shifts the paradigm from "LLM as passive model" to "LLM as active memory manager."

**Git-Versioned Memory:** Every memory change is a commit (content, reason, timestamp, agent ID), enabling full audit trails, multi-agent collaboration via Git-like branching, and version rollback. Cost: ~9.82GB after 600 turns in multi-tenant scenarios.

**Sleeptime Asynchronous Learning:** When idle, the agent performs background memory consolidation -- merging fragmented entries, recomputing importance weights, generating higher-level summaries, and rebuilding indexes. Mirrors human sleep-phase memory consolidation, moving compute-intensive maintenance off the critical path.

### Key Results (Deep Memory Retrieval Benchmark)

| Configuration | Accuracy | ROUGE-L Recall |
|---|---|---|
| GPT-4 baseline (fixed context) | 32.1% | 0.296 |
| GPT-4 + MemGPT | **92.5%** | **0.814** |
| GPT-4 Turbo baseline | 35.3% | 0.359 |
| GPT-4 Turbo + MemGPT | **93.4%** | **0.827** |

MemGPT maintained consistent accuracy regardless of retrieval depth or document count, while baselines degraded sharply once context limits were exceeded. On multi-session chat (5 sessions + evaluation), MemGPT retained full conversation history while baselines resorted to lossy recursive summarization.

### Lyra Relevance -- CRITICAL

Letta/MemGPT is the conceptual foundation for Lyra's memory architecture. The self-editing memory paradigm -- where Lyra actively decides what to remember, forget, and retrieve -- is precisely the level of autonomous memory management a deep research agent requires. The OS-inspired architecture provides a proven design pattern. Key limitations: 74% complex-benchmark accuracy is not yet production-grade for research (every 4th recall fails), Git storage costs grow linearly, and LLM-managed memory is unpredictable -- erroneous summarization can permanently lose critical information.

---

## 11. Zep / Graphiti (arXiv:2501.13956)

**Authors:** Zep AI (Preston Rasmussen, Pavlo Paliychuk, et al.)
**Published:** January 2025
**Repository:** github.com/getzep/graphiti (~24K stars)

### Core Innovation

Graphiti is a **temporal knowledge graph** architecture purpose-built for agent memory. Unlike static knowledge graphs, every fact (entity/relationship) carries **bitemporal validity windows** (`valid_from`, `valid_to`, `invalid_at`). When a fact changes, old information is invalidated but preserved -- never overwritten or deleted -- enabling point-in-time queries like "What was the customer's plan before they upgraded in January?"

Data enters as **episodes** (conversation turns, task results, structured data). An LLM-powered extraction pipeline identifies entities and relationships, resolves them against existing nodes with automatic deduplication, and incrementally updates the graph without batch recomputation. Custom entity types are defined via Pydantic models for domain-specific use. A first-class Model Context Protocol (MCP) server enables Claude, Cursor, and other MCP-compatible agents to attach persistent temporal memory with minimal integration effort.

**Hybrid retrieval** combines semantic search (embeddings), keyword search (BM25), and graph traversal, achieving sub-second P95 latency (~300ms) across millions of nodes. FalkorDB mode enables sub-10ms multi-hop queries with tenant isolation for multi-agent systems.

### Key Results

| Metric | Value |
|---|---|
| DMR benchmark (GPT-4o) | **94.8%** (vs. MemGPT's 93.4%) |
| LongMemEval accuracy gain vs. baselines | +18.5% |
| Latency reduction vs. full-context | **90%** |
| Thoughtworks Radar status | Trial (April 2026) |

### Lyra Relevance -- HIGH

Graphiti's temporal knowledge graph is a strong candidate for Lyra's **research knowledge graph layer**. Deep research requires tracking how facts, claims, and sources evolve over time -- a natural fit for bitemporal modeling. The entity extraction pipeline could automatically build a research domain ontology across sessions. The MCP server integration provides a lightweight path for Lyra to attach persistent temporal memory. Trade-off vs. Mem0: Graphiti offers richer temporal semantics at higher infrastructure complexity (Neo4j/FalkorDB dependency). For early Lyra iterations, Mem0's simplicity may be preferable; for production-grade research tracking, Graphiti's temporal fidelity is essential.

---

## 12. Memory Survey (arXiv:2603.07670)

**Author:** Pengfei Du
**Published:** March 2026

### Core Innovation

This survey provides the most comprehensive **formal decomposition** of agent memory to date (covering 2022--2026 literature). It formalizes agent memory as a **write--manage--read cycle** tightly coupled with perception and action, and proposes a **three-dimensional taxonomy**:

1. **Temporal scope:** Working memory (session-bound), episodic memory (event sequences), semantic memory (abstracted knowledge).
2. **Representational substrate:** Token-level (explicit text), parametric (fine-tuned weights), latent (hidden states/KV cache).
3. **Control policy:** Rule-based (fixed heuristics), LLM-managed (self-editing), RL-optimized (learned end-to-end policies).

The survey identifies **five mechanism families**:

| Family | Description | Representative Work |
|---|---|---|
| Context-resident compression | Summarization, memory tokens, recurrent compression within the context window | LLMLingua, ICAE |
| Retrieval-augmented stores | RAG-style vector retrieval for facts, documents, past interactions | Mem0, RAPTOR |
| Reflective self-improvement | Agents critique their own memory quality and refine strategies | Reflexion, Self-RAG |
| Hierarchical virtual context | OS-inspired paging architectures creating unbounded-context illusion | MemGPT, Letta |
| Policy-learned management | End-to-end RL/SFT training of memory read/write/delete policies | Agentic-RAG, Memory-Gym |

### Evaluation Framework

The survey traces benchmark evolution from static recall tests to **multi-session agentic tests** that interleave memory with decision-making. Four recent benchmarks are analyzed in depth, revealing persistent gaps where memory failure cascades into decision failure. Key evaluation dimensions: **capacity** (how much can be stored), **fidelity** (how accurately recalled), **timeliness** (retrieval latency under load), and **consistency** (no contradictions across retrievals). Current systems show strong single-dimension results but systematic failures when all four are required simultaneously.

### Open Challenges

| Challenge | Description |
|---|---|
| Continual consolidation | Merging new knowledge without catastrophic forgetting of old |
| Causally grounded retrieval | Retrieving based on causal relevance, not just semantic similarity |
| Trustworthy reflection | Ensuring self-critique of memory quality is accurate, not self-deceptive |
| Learned forgetting | Selective amnesia as a feature, not a bug -- knowing what to discard |
| Multimodal embodied memory | Unified memory across text, images, audio, video, and sensor data |

### Lyra Relevance -- CRITICAL

This survey provides the **taxonomic backbone** for Lyra's memory system design. The write--manage--read formalization maps directly to Lyra's memory lifecycle: ingesting research findings (write), consolidating and resolving contradictions (manage), retrieving relevant context for current queries (read). The five mechanism families serve as an architectural menu: Lyra should combine hierarchical virtual context (for session management), retrieval-augmented stores (for fact/claim retrieval), and reflective self-improvement (for memory quality auditing). The identified open challenges -- especially continual consolidation and causally grounded retrieval -- define Lyra's memory research agenda.

---

## Cross-Cutting Synthesis

### For Lyra's Benchmarking Strategy

The progression from AgentBench (2023) through tau-bench (2024), tau-squared-bench (2025), and Terminal-Bench (2026) reveals a clear trajectory: benchmarks are evolving from static accuracy measurement to **dynamic, multi-turn, outcome-driven, reliability-aware** evaluation. Lyra's evaluation framework should adopt this trajectory directly:

1. **Terminal-Bench** as primary capability benchmark -- terminal-centric, outcome-driven, hard tasks with headroom.
2. **GAIA Level 3** as research reasoning benchmark -- multi-step, multi-modal, web-dependent.
3. **tau-bench / tau-squared-bench** methodology for reliability measurement -- pass^k decomposition, dual-control isolation.
4. **ABC checklist** as mandatory audit gate for all Lyra evaluations -- task validity, outcome validity, reporting completeness.

### For Lyra's Memory Architecture

The memory systems (MemGPT, Mem0, Graphiti) and the Memory Survey converge on a clear architectural pattern:

**Tier 1 -- Working Memory (Session):** Active research context within the LLM context window, managed by a Letta-style self-editing scheduler that pages relevant information in/out based on current task demands.

**Tier 2 -- Episodic Memory (Cross-Session):** Mem0-style selective extraction and consolidation of key facts, findings, and user preferences across research sessions. Low latency (1.44s p95), low token cost (~7K), high efficiency.

**Tier 3 -- Semantic Memory (Knowledge Graph):** Graphiti-style temporal knowledge graph tracking entities, claims, sources, and their relationships over time, with bitemporal validity windows for evolving research understanding.

**Control Layer:** An RL-optimized or LLM-managed policy (per the Memory Survey) governing write/retrieve/forget decisions across all three tiers, with reflective self-improvement loops for memory quality auditing.

### Key Warning: Benchmark Lifespan

Every benchmark in this survey has a finite lifespan. GAIA has been mostly saturated. SWE-bench Verified has been deprecated. tau-squared-bench is saturating with 2026 models. **Lyra's evaluation strategy must include a benchmark evolution pipeline** -- continuously identifying, auditing, adopting, and retiring benchmarks as the capability frontier advances. The ABC checklist provides the audit mechanism; Terminal-Bench's 8-month performance-doubling cadence provides the tempo. No single benchmark can serve as a permanent evaluation target.
