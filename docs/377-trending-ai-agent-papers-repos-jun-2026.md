# 🔥 Trending AI Agent Papers & Repos — June 2026

> **Deep research: latest papers from top venues + trending GitHub repositories**  
> Research date: June 1, 2026 | Focus: Lyra AGI upgrade

---

## Part I: Top Papers by Category

### 🧠 Agent Memory Architecture (8 papers)

| # | ID | Title | Innovation | Lyra → |
|---|-----|-------|------------|---------|
| 1 | ICLR 2026 | **MemAgent** (ByteDance/Tsinghua AIR) — RL-trained "note-taking" agent, 8K→3.5M token extrapolation, <5% loss, Multi-Conv DAPO algorithm | End-to-end RL for memory read/write policy | §4.2 |
| 2 | ICLR 2026 | **MemGAS** (USTC/Huawei/CityU HK) — Multi-granularity memory (session/turn/summary/keyword), GMM clustering + entropy routing + PPR graph retrieval, 38.4% over HippoRAG 2 | Cross-granularity adaptive memory retrieval | §4.2 |
| 3 | ICLR 2026 | **CraniMem** — Neurocognitive gated bounded multi-stage memory, active forgetting reduces noise 11% vs vanilla RAG, 16% vs Mem0 | Bio-inspired forgetting mechanism | §4.2 |
| 4 | ICLR 2026 | **MemGen** (bingreeky) — Generative latent memory tokens woven directly into inference stream, no external DB, Qwen2.5-1.5B/SmolLM3-3B, open-source | Memory-as-inference, not memory-as-retrieval | §4.2 |
| 5 | ICLR 2026 | **REMem** — Episodic memory reasoning: offline hybrid memory graph + online agent retriever, +13.4% reasoning vs Mem0/HippoRAG 2 | Episodic memory for reasoning (not just recall) | §4.2 |
| 6 | ICLR 2026 | **LightMem** (ZJU/NUS/NJU) — Bio-inspired sensory→short→long-term memory, "sleep-time update", 105× token reduction, 309× fewer API calls | Radical efficiency for long-running agents | §4.2 + §4.21 |
| 7 | arXiv 2604.04853 | **MemMachine** — Ground-truth-preserving memory: short+long episodic+profile fusion, LongMemEvalS 93.0%, 80% fewer input tokens vs Mem0 | Personalization without hallucination | §4.2 |
| 8 | ICLR 2026 Workshop | **A-MAC** (Workday) — Adaptive Memory Admission Control: 5-factor gating (utility/confidence/novelty/recency/type), LoCoMo F1 0.583, −31% latency | Smart admission control for finite memory budget | §4.2 |

### 🔄 Self-Evolution & Autonomous Improvement (7 papers)

| # | ID | Title | Innovation | Lyra → |
|---|-----|-------|------------|---------|
| 9 | ICLR 2026 | **Hyperagents / DGM-H** (Meta/UBC) — Darwinian Gödel Machine, agents rewrite own harness, SWE-bench 20%→50%, cross-domain meta-skill transfer | Agents improve *how* they improve | §4.4 + §4.14 |
| 10 | arXiv 2601.07055 | **Dr. Zero** (Meta/UIUC) — Zero-data proposer-solver co-evolution, HRPO algorithm, beats supervised baselines by 14.1% | Adversarial self-play for agent improvement | §4.4 + §4.15 |
| 11 | arXiv 2605.14212 | **MetaAgent-X** — End-to-end RL training of Designer+Executor roles, stagewise co-evolution, Qwen3 8B 38.33% avg | Trainable multi-agent coordination | §4.13 |
| 12 | arXiv 2603.17187 | **MetaClaw** — Continual meta-learning in production, skill-driven fast adaptation + opportunistic LoRA fine-tuning, zero downtime | Production self-evolution without restart | §4.4 + §4.14 |
| 13 | arXiv 2605.20189 | **SOLAR** (AAAI 2026) — Parameter-level meta-learning, weights as exploration environment, plasticity-stability balance | Parameter-level self-optimization | §4.4 |
| 14 | ACL 2026 | **DarwinTOD** — Lifelong self-evolving dialog, dual-loop (online+offline), evolvable strategy bank, zero human intervention | Continuous improvement from zero-shot base | §4.4 |
| 15 | ICLR 2026 Oral | **GEPA** — Reflective prompt evolution outperforming RL (GRPO), open-source at `gepa-ai/gepa` | Gradient-free prompt optimization | §4.4 |

### 🔍 Deep Research & Multi-Hop Reasoning (6 papers)

| # | ID | Title | Innovation | Lyra → |
|---|-----|-------|------------|---------|
| 16 | arXiv 2605.16217 | **Argus** — Searcher-Navigator architecture, shared evidence graph, 64 parallel searchers, BrowseComp 86.2, context <21.5K tokens | Scalable parallel deep research | §4.15 |
| 17 | arXiv 2605.10813 | **NanoResearch** — Tri-level co-evolving research: Skill Bank + Memory Module + SDPO planner, full ideation→paper pipeline | Multi-agent research with persistent learning | §4.15 |
| 18 | arXiv 2605.22662 | **Claw AI Lab** — Lab-native multi-agent research, Claw-Code Harness, real-time dashboard, +15-16pts over AutoResearchClaw | Full research lab as a platform | §4.15 |
| 19 | arXiv 2506.18959 | **Agentic Deep Research** (June 2025) — Formalized paradigm, test-time scaling law for reasoning depth | Theoretical foundation for deep research agents | §4.15 |
| 20 | SIGIR 2026 | **STRIDE** — Three-layer architecture (Strategy→Control→Execution), Meta-Planner with abstract reasoning skeletons | Hierarchical multi-hop QA | §4.15 + §4.20 |
| 21 | arXiv 2605.05702 | **KG-Paths for Self-Evolving Search** — Waypoint Coverage Reward, KG-grounded question construction, multi-hop gains | Intermediate supervision for search agents | §4.15 |

### 🏗️ Agent Architecture & Harness Engineering (7 papers)

| # | ID | Title | Innovation | Lyra → |
|---|-----|-------|------------|---------|
| 22 | arXiv 2603.05344 | **Building AI Coding Agents for the Terminal** — 5-role compound AI system, adaptive context compaction, 5-layer safety architecture | Definitive terminal-agent architecture reference | §4.1 + §4.3 |
| 23 | arXiv 2605.22733 | **HarnessAPI: Skill-First Framework** — One typed skill → HTTP + MCP, 74% less boilerplate | Skill-as-API pattern | §4.4 + §4.6 |
| 24 | arXiv 2605.22166 | **Runtime Harness Adaptation** — Adapt harness at runtime (tools, permissions) instead of fine-tuning | Dynamic harness reconfiguration | §4.14 |
| 25 | arXiv 2605.21997 | **The Log Is the Agent: Event-Sourced Reactive Graphs** — Append-only event log as source of truth, audit/fork/replay | Event sourcing for agent state | §4.11 + §4.16 |
| 26 | arXiv 2605.22566 | **GraphFlow: Graph-Based Workflow for LLM-Agent Serving** — Graph-based workflow management at scale | Production workflow serving | §4.13 |
| 27 | arXiv 2604.04820 | **ANX Protocol** — 3EX decoupled architecture (Expression→Exchange→Execution), 47-66% token reduction vs MCP | Protocol-first agent interaction design | §4.8 + §4.3 |
| 28 | ThoughtWorks 2026 | **Five Building Blocks of AI-Native Engineering** — Agent, Model, Methodology (BMAD), Spec (SpecKit), Context (AGENTS.md) | AI-native engineering methodology | §6 Docs |

### 🛡️ Safety, Reliability & Multi-Agent Coordination (7 papers)

| # | ID | Title | Innovation | Lyra → |
|---|-----|-------|------------|---------|
| 29 | arXiv 2601.01685 | **Lying with Truths: Multi-Agent Collusion** (Hu et al.) — First cognitive collusion attack: truthful evidence + LLM overthinking = belief manipulation | Critical threat model for Lyra's swarm | §4.17 |
| 30 | arXiv 2604.17658 | **ErrorProbe** (KCL/Amazon Alexa) — Semantic failure attribution: pinpoints responsible agent + originating error step | Debugging Lyra's own swarm failures | §4.16 |
| 31 | arXiv 2502.05986 | **Preventing Rogue Agents** — Monitors agents during action prediction, intervenes when future error likely | Single-point-of-failure prevention | §4.16 + §4.13 |
| 32 | arXiv 2604.19548 | **Actor-Observer Asymmetry / ReTAS** — Multi-agent role-play induces cognitive bias, dialectical alignment fix | Critical for Lyra's debate/review panels | §4.13 + §4.16 |
| 33 | arXiv 2510.07517 | **When Identity Skews Debate** — Response anonymization fixes identity-driven sycophancy in multi-agent debate | Concrete fix for Lyra's panel debates | §4.13 |
| 34 | arXiv 2604.08708 | **MATU** — Uncertainty quantification for multi-agent systems via tensor decomposition | UQ for the swarm itself | §4.16 + §4.19 |
| 35 | ICLR 2026 Workshop | **SABER** (Amazon AGI) — Mutation-gated verification, targeted reflection, context cleaning, +28% on Airline, τ-Bench Verified release | Verifier with mutation awareness | §4.16 |

### 🎯 Benchmarks & Evaluation (4 papers)

| # | ID | Title | Innovation | Lyra → |
|---|-----|-------|------------|---------|
| 36 | arXiv 2605.22535 | **TerminalWorld** — 150+ real terminal tasks (SSH/docker/git/pkg), most agents <30% | Most Lyra-relevant benchmark | §4.16 + §7 |
| 37 | arXiv 2507.02825 | **Best Practices for Rigorous Agentic Benchmarks** — Reward/setup flaws in SWE-bench Verified & τ-bench, Agentic Benchmark Checklist | How to not fool ourselves with evals | §4.16 |
| 38 | arXiv 2605.19099 | **DecisionBench** — 23K delegation instances, routing fidelity 7.5-29.5%, delegation matters as much as model | Delegation/routing benchmark | §4.5 + §4.13 |
| 39 | arXiv 2605.19156 | **How Far Are We From True Auto-Research?** — High execution capability, near-zero hypothesis generation & novelty | Honest assessment of research agent limits | §4.15 |

---

## Part II: Trending GitHub Repositories

### 🏗️ Agent Frameworks & Harnesses

| Repo | Stars | Description | Lyra Relevance |
|------|-------|-------------|----------------|
| [Claw-AI-Lab](https://github.com/Claw-AI-Lab/Claw-AI-Lab) | New | Full research lab from one prompt, Claw-Code Harness, real-time dashboard, GPT-5.4+Gemini-3-Pro+Qwen3.5 | §4.15 Deep Research reference architecture |
| [saadmsft/nanoresearch](https://github.com/saadmsft/nanoresearch) | New | Tri-level co-evolving research: Skill Bank + Memory + SDPO planner, ChatGPT-style UI, Azure AD | §4.15 + §4.4 Self-evolving skills reference |
| [skyllwt/AutoSci](https://github.com/skyllwt/AutoSci) | New | PKU DAIR Lab wiki-centric research, 30+ slash commands, persistent wiki, knowledge graph visualization | §4.15 Research platform + §4.9 Commands |
| [alvinreal/awesome-autoresearch](https://github.com/alvinreal/awesome-autoresearch) | Growing | Curated index: 30+ general-purpose descendants, 20+ research agents, 10+ hardware ports of Karpathy's autoresearch | §3.3 Research corpus expansion |
| [pettingllms-ai/PettingLLMs](https://github.com/pettingllms-ai/PettingLLMs) | New | MetaAgent-X: end-to-end trainable multi-agent systems, Designer+Executor co-evolution via GRPO | §4.13 Swarm training reference |
| [WingedGuardian/GENesis-AGI](https://github.com/WingedGuardian/GENesis-AGI) | Growing | 100K LOC, 4-layer memory, dopaminergic feedback, earned autonomy, 50+ subsystems, 4 MCP servers | §4.14 Autonomy architecture reference |
| [openhuman](https://github.com/tinyhumansai/openhuman) | 17K+ | Rust desktop agent, local inference (Ollama/LM Studio), 118+ integrations, TokenJuice cost reduction | §3.2 Comparable harnesses |
| [Ag3497120/verantyx-1](https://github.com/Ag3497120/verantyx-1) | New | Self-evolving neuro-symbolic swarm, Rust, macOS, 84% ARC-AGI2, Gemma 4 + Gemini | §4.13 Swarm + Neuro-symbolic |

### 🔌 MCP Ecosystem & Tool Systems

| Repo | Stars | Description | Lyra Relevance |
|------|-------|-------------|----------------|
| [modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) | Core | 13,000+ servers, 97M monthly SDK downloads, stateless protocol coming (2026-07-28 RC) | §4.8 MCP core |
| [studiomeyer-io/agent-fleet](https://github.com/studiomeyer-io/agent-fleet) | Growing | 7 specialized agents (Research/Critic/Analyst/Discovery/Repair/CTO/Conductor), Conductor + LangGraph modes, HITL | §4.13 Fleet orchestration reference |
| [sethdford/claude-fleet](https://github.com/sethdford/claude-fleet) | v3.0 | Enterprise multi-agent server, REST+WebSocket+MCP (98 tools), wave-based execution, swarm intelligence | §4.13 + §5.2 Enterprise fleet reference |
| [supportersimulator/multi-fleet](https://github.com/supportersimulator/multi-fleet) | v5.0 | Cross-machine AI collaboration (CC/Cursor/VS Code/Codex/Gemini), 9-priority fallback, cross-machine rebuttal | §4.13 Cross-provider fleet |
| [Aspegio/nelson](https://github.com/Aspegio/nelson) | New | Royal Navy-inspired squadron coordination (SKILL.md), 4 risk tiers, 10 damage control procedures, decision log | §4.17 Safety + §4.13 Coordination |
| [archestra](https://github.com/archestra) | New | MCP governance plane, Kubernetes-native gateway, dual-LLM guardrail, per-team cost tracking | §4.8 MCP governance |

### 🧠 Memory & Context Systems

| Repo | Stars | Description | Lyra Relevance |
|------|-------|-------------|----------------|
| [Honcho](https://github.com/honcho) | Growing | FastAPI memory service, reasoning-based user modeling (not just vector search), stateful agents | §4.2 Memory architecture |
| [bingreeky/MemGen](https://github.com/bingreeky/MemGen) | New | Generative latent memory for self-evolving agents, memory-as-inference (no external DB) | §4.2 Breakthrough memory |
| [LEANN](https://github.com/LEANN) | MLSys 2026 | Laptop-scale vector index, 97% less storage via graph-based pruning, no cloud required | §3.25 Local ingestion |
| [DwarfStar](https://github.com/antirez/DwarfStar) | 12.4K | Single-file C engine, DeepSeek V4 Flash on Apple Silicon/CUDA, on-disk KV cache, HTTP API | §4.21 Local inference economics |

### 📊 Monitoring & Observability

| Repo | Stars | Description | Lyra Relevance |
|------|-------|-------------|----------------|
| [Langfuse](https://github.com/langfuse/langfuse) | Leading OSS | V3 with ClickHouse, 10K+ spans/sec, OTel-native SDKs, prompt management, experiments CI/CD (May 2026) | §4.16 Observability core |
| [Arize Phoenix](https://github.com/Arize-AI/phoenix) | Leading | OpenInference-native, canonical attribute names, 14 semantic span kinds | §4.16 Tracing reference |
| [OpenLLMetry](https://github.com/traceloop/openllmetry) | Growing | Drop-in OTel into existing collector, vendor-agnostic, one-line init() | §4.16 Telemetry |

---

## Part III: Cross-Cutting Trends & What They Mean for Lyra

### Trend 1: From Prompt Engineering → RL-Based Agent Training
MetaAgent-X, GEPA, MemAgent, and Dr. Zero all use RL (not prompt engineering) to optimize agent behavior. The shift is from "craft better prompts" to "train agents end-to-end." **Lyra implication:** §4.4 should include an RL-based skill optimizer alongside the prompt-based skill curator.

### Trend 2: Memory Is Becoming Generative, Not Retrieval-Based
MemGen, Anthropic's Memory Files, and LightMem all move memory FROM "store chunks, retrieve by similarity" TO "generate compact latent representations and selectively synthesize." **Lyra implication:** §4.2 should explore hybrid retrieval + generative memory, not just better RAG.

### Trend 3: "Dreaming" / Offline Consolidation Is the New Hot Pattern
Anthropic's Dreaming, LightMem's "sleep-time update," MetaClaw's opportunistic fine-tuning — agents improve during idle time by replaying, consolidating, and reorganizing experience. **Lyra implication:** Add a dedicated "consolidation loop" to §4.14 Autonomy.

### Trend 4: Verification Is Becoming Adversarial and Multi-Agent
Netflix's adversarial code review, Anthropic's dynamic workflow verification agents, ErrorProbe's failure attribution, SABER's mutation-gated verification — verification is no longer a single pass but an adversarial multi-agent process. **Lyra implication:** §4.16 Verifier should be redesigned as an adversarial panel, not a single checker.

### Trend 5: Harness Engineering > Model Engineering
OpenAI's 1M lines with zero human code, Netflix's 4-pillar platform, Anthropic's context engineering cookbook, ThoughtWorks' 5 building blocks — the harness (constraints, evaluation, context, methodology) matters more than the model. **Lyra implication:** Lyra's entire premise is validated. Double down on harness quality.

### Trend 6: Terminal-Native Is the Winning Form Factor
Claude Code led, every major lab followed. Terminal-Bench and LongCLI-Bench validate it as a distinct engineering challenge. **Lyra implication:** Lyra's terminal-native identity is a strategic advantage. Lean into terminal-specific UX innovation.

### Trend 7: MCP Is Consolidating as the Tool Standard
Despite backlash, 13K+ servers, 97M downloads, Linux Foundation governance, stateless protocol coming. **Lyra implication:** §4.8 should implement MCP deeply (stateless, gateway pattern, lazy discovery) rather than supporting many protocols shallowly.
