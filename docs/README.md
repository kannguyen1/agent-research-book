# Harness Engineering & Agentic AI — Complete Book Outline

> **📖 New here?** → **[START_HERE.md](START_HERE.md)** — 5-minute onboarding with reading paths by role, difficulty ratings, and time estimates.  
> **409 chapters** across **5 parts** | **182 papers** analyzed | **Latest:** June 1, 2026  
> **Difficulty:** 🟢 Beginner | 🟡 Intermediate | 🔴 Advanced | ⚫ Expert

---

## Part I — The Harness: Agent Infrastructure (Chapters 01–29) 🟢→🟡

The foundational layer: the loop, tools, memory, permissions, and safety that wrap an LLM into an agent.

| Ch | Level | Title | Core Idea |
|----|-------|-------|-----------|
| 01 | 🟢 | Agent Loop Architecture | The think→act→observe control loop that turns an LLM into an agent |
| 02 | 🟢 | Subagent Delegation | Spawning isolated workers with their own context windows |
| 03 | 🟢 | Plan Mode | Read-only planning before write execution |
| 04 | 🟢 | Skills (SKILL.md) | Progressive-disclosure capability packages |
| 05 | 🟡 | Hooks | Deterministic pre/post tool event handlers |
| 06 | 🟢 | Permission Modes | Named autonomy postures (allow/ask/deny) |
| 07 | 🟡 | Model Context Protocol (MCP) | JSON-RPC standard for tool/data/prompt servers |
| 08 | 🟡 | Context Compaction | Summarizing long transcripts to stay under window limits |
| 09 | 🟡 | Memory Files | Durable human-readable files for cross-session knowledge |
| 10 | 🟡 | Multi-Session Continuity | Techniques for tasks spanning multiple sessions/days |
| 11 | 🟡 | Verifier/Evaluator Loops | Generator + Evaluator + Planner adversarial architecture |
| 12 | 🟢 | Todo / Scratchpad State | Structured task tracking within the agent's context |
| 13 | 🟢 | ReAct (Reason + Act) | Interleaved reasoning traces with tool calls |
| 14 | 🟢 | Reflexion | Self-critique → retry on failure |
| 15 | 🟡 | Tool Calling & Structured Outputs | JSON mode, constrained decoding, tool schemas |
| 16 | 🟡 | Tree-of-Thoughts (ToT) | Parallel reasoning branches with evaluation |
| 17 | 🟡 | ReWoo | Decompose-plan-execute with explicit dependencies |
| 18 | 🟡 | Chain-of-Verification / Self-Refine | Iterative fact-checking and response improvement |
| 19 | 🟡 | Voyager: Skill Libraries | Automatic skill discovery in open-ended environments |
| 20 | 🟡 | MetaGPT: Role-Based Workflows | Software company simulated by role-specialized agents |
| 21 | 🟡 | SWE-Agent: Agent-Computer Interface | File+shell+execution architecture for software engineering |
| 22 | 🟡 | Agentic Security | Prompt injection, jailbreaking, supply-chain attacks |
| 23 | 🟡 | Agent Evaluation | Benchmarks, rubrics, judge LLMs, pass@k |
| 24 | 🟡 | Agent Observability | Tracing, span logging, metrics, replay |
| 25 | 🟡 | Agentic RAG | Retrieval as a tool with self-critique and re-query |
| 26 | 🔴 | Multi-Head Agent Loop | Parallel tool execution, branching, merging |
| 27 | 🔴 | Cost & Latency Budgeting | Token budgets, model routing, early exit |
| 28 | 🔴 | Error Recovery & Retry | Circuit breakers, fallbacks, graceful degradation |
| 29 | 🔴 | Agent Durability & Idempotency | Checkpointing, exactly-once, replay safety |

---

## Part II — Agentic Techniques & Research Papers (Chapters 30–99)

Deep dives on seminal papers and production techniques from the 2025–2026 literature.

| Ch | Paper/Technique | Source |
|----|----------------|--------|
| 30 | GPT-Rosalind | OpenAI — domain-specialized biology agent |
| 31 | GLM-5: Agentic Engineering | Zhipu — training models for tool use |
| 32 | Recurrent-Depth Transformers | Implicit reasoning by looped computation |
| 33 | dnaHNet | Genomic foundation model as agent tool |
| 34 | ClawBench | Benchmarking agents on live web tasks |
| 35 | Malicious Intermediary Attacks | LLM supply-chain security |
| 36 | Autogenesis: Self-Evolving Protocol | NTU — agents that rewrite themselves |
| 37 | Neuro-Symbolic AI | Marcus & Belle, AAAI 2026 |
| 38 | Claw-Eval | Peking — trustworthy agent evaluation |
| 39 | Hyperagents | Meta FAIR — multi-agent systems |
| 40 | AI Agent Reliability | Princeton — reliability dimensions |
| 41 | SafeHarness | Execution harness as security layer |
| 42 | ReliabilityBench | Repeated-run consistency testing |
| 43 | AgentBenchOps | Benchmark + observability + ops |
| 44 | RE-Bench | Reproducible agent evaluation |
| 45 | FAACT | Factuality, attribution, and citation |
| 46 | MemGPT / Letta | Virtual context management |
| 47 | A-Mem | Agent memory from interaction |
| 48 | MEMTIER (I–III) | 3-tier memory architecture |
| 49 | Memento | CBR memory + Soft-Q for GAIA |
| 50–55 | Context Engineering (6 chapters) | Prompt chains, template systems, few-shot selection |
| 56–60 | Memory Systems (5 chapters) | Episodic, semantic, procedural, consolidation |
| 61–65 | Agent Reliability (5 chapters) | Stress testing, perturbation, fault injection |
| 66–70 | Ecosystem & Frameworks (5 chapters) | LangGraph, CrewAI, AutoGen, DSPy, OpenAI SDK |
| 71–79 | Applied Techniques (9 chapters) | Karpathy guardrails, Claude Mem, Skill RAG, KnowRL, ReasoningBank |
| 80–89 | Advanced Research (10 chapters) | PoisonedRAG, SemaClaw, SWE-search MCTS, AlphaEvolve, FrugalGPT, RouteLLM, Confidence Router |
| 90–99 | Deep Synthesis (10 chapters) | Reflexion deep, MetaGPT deep, Voyager deep, ChatDev, DSPy, Eagle3, OSWorld, GDPVal, Qwen PRM, Diversity Collapse |

---

## Part III — Architecture & Production Patterns (Chapters 100–199)

The engineering patterns that make agent systems production-ready: memory, skills, multi-agent, safety, deployment.

### Memory & Context (100–110)
| Ch | Topic |
|----|-------|
| 100 | Contextual Memory Is a Memo, Not True Memory |
| 101 | AutoResearchBench |
| 102 | ClawGym: Scalable Claw Agent Framework |
| 103 | Eywa: Heterogeneous FM Collaboration |
| 104 | GLM-5V-Turbo: Native Multimodal Agents |
| 105 | Agentic World Modeling & Visual Generation |
| 106–109 | Memento Series: Paper Theory → CBR → Codebase → Results |
| 110 | Transformer & LLM Architecture for Agent Builders |

### Foundations for Agent Builders (111–145)
| Ch | Topic |
|----|-------|
| 111 | Prompt Engineering as a Discipline |
| 112 | Constrained Decoding & Structured Outputs |
| 113 | From Tokens to Agents (On-Ramp) |
| 114 | Workflows vs Agents |
| 115 | Evaluating LLM-Powered Systems |
| 116 | Adapter Tuning, LoRA, PEFT for Agents |
| 117 | Small Language Models in the Agent Stack |
| 118 | GenAI Maturity Models |
| 119 | Agent-Ready LLM Selection & Deployment |
| 120 | RAG → Fine-Tuning Spectrum |
| 121 | Multi-Agent Coordination Patterns |
| 122 | Explainability & Compliance |
| 123 | Robustness & Fault-Tolerance |
| 124 | Agent-Level Production Patterns |
| 125 | System-Level Production Patterns |
| 126 | Frameworks Comparison (2026) |
| 127 | Loan-Processing Case Study |
| 128–134 | Knowledge Graphs, RAG, Vector Stores Series |
| 135 | Trustworthy Generation: Citation & Grounding |
| 136 | Multimodal RAG |
| 137 | Voice Agents |
| 138 | Text-to-SQL Agents |
| 139 | OCR & Document Agents |
| 140 | ML + GenAI Hybrid Pipelines |
| 141 | E-Commerce & Marketing Agents |
| 142 | Trajectory-Simulation Agents |
| 143 | UX Design for Agentic Systems |
| 144 | Building Your Own Harness (Decision Framework) |
| 145 | Agent Contracts & Resource Bounds |

### Skills Ecosystem (146–180)
| Ch | Topic |
|----|-------|
| 146 | Skill Discovery: Ladder of Abstraction |
| 147–150 | Strongest 2026 Skill Techniques (4 chapters) |
| 151–153 | MEMTIER: Why Flat Memory Breaks, 3-Tier Architecture, LLM Distillation |
| 154–155 | Context Engineering State of the Art |
| 156–158 | Skills Discovery, Curation, Online Learning |
| 159–161 | Self-Evolution, Adaptive Learning |
| 162–164 | LLM Router, Mixture of Agents |
| 165–167 | Skill Verification & Safety |
| 168–170 | EvoSkill, CoEvoSkills, SkillRL |
| 171 | Skill Self-Evolution 2026 Synthesis |
| 172–180 | Polaris Roadmap, Offline/Online Discovery, Ecosystem, Retrieval, Argus Router |

### Memory Frontiers (181–199)
| Ch | Topic |
|----|-------|
| 181 | Mem0 Deep Dive |
| 182 | Memory Frontiers 2026 |
| 183 | OSS Memory Landscape |
| 184 | Strongest Memory Techniques Synthesis |
| 185 | Memory Integration Playbook |
| 186 | Mnema: Witness Lattice |
| 187 | Multi-Agent Shared Memory |
| 188 | Witness Provenance Techniques |
| 189 | Recursive Multi-Agent Systems |
| 190 | Agentic World Modeling Taxonomy |
| 191 | One-Man Company: Skills to Talent |
| 192 | World-R1: 3D Constraints in T2V |
| 193 | Recursive World Organizations |
| 194–197 | Argus Omega Series (Enhanced Design, Trajectory, Skill Loading, Recursive Curator) |
| 198–199 | Multi-Hop Reasoning Datasets & Techniques |

---

## Part IV — Case Studies, Verticals & Consolidation (Chapters 200–327)

Real production deployments, domain-specific agents, cross-project integration, and the 2026 deep-synthesis capstones.

### Case Studies & Verticals (200–280)
| Range | Theme |
|-------|-------|
| 200–219 | Production agent deployments at Klarna, Replit, Elastic, NVIDIA, Stripe, Snowflake |
| 220–239 | Agent security: prompt injection, penetration testing, safety discipline |
| 240–259 | Ecosystem: A2A Protocol, MCP Evolution, Ink/Textual TUI, Claude Code patterns |
| 260–278 | Operations: observability, evaluation, durability, cost, unit economics |
| 279–289 | Per-project seven-layer stack: Polaris, Lyra, Argus, Aegis-Ops, Vertex-Eval |
| 290–299 | Advanced patterns: Agent Contracts, Stop-Hook Auto-Continue, Ralph Loop Variations, Autonomy-Loop Synthesis |
| 300–308 | Production Deep Dives: Eternal Mode, RLVR, Multimodal Agents, Sector Verticals |
| 309 | Production Case Studies 2026 (capstone) |

### Domain Verticals (310–312)
| Ch | Vertical |
|----|----------|
| 310 | Healthcare Agents: HIPAA, FDA QSR, clinical workflows |
| 311 | Finance Agents: SOX, PCI-DSS, FINRA, KYC/AML |
| 312 | Corpus Finis: End-of-run consolidation |
| TRENDING | **🔥 Trending AI Agent Papers — May 22, 2026 (240+ papers, 35+ categories, 100+ GitHub repos)**
- **Updated: Part XXIII, XXIV & XXV — Three Deep Research Addendums** — memory, context, skills, plugins, tools, autonomous, multi-hop, self-evolving, monitoring, tracing, reliability, SDLC, reasoning
- **3 repo deep-dives**:
  - **CLI-Anything (⭐39K)** — auto-generate CLIs from any software for agent-native tooling (74 generators, 2,269 tests)
  - **Academic Research Skills (⭐18K)** — full research pipeline with Socratic dialogue + style calibration + integrity gates at stages 2.5/4.5
  - **ECC (⭐188K)** — the harness-native operator system: skills, instincts, memory, security, research-first dev, 12+ harness support
- **60+ new trending repos** across 8 new channels: SDLC agents, LTM systems, tracing/observability, prompt engineering, research pipelines, plugin marketplaces, context engines, reasoning skills
- **27 actionable Lyra improvements** with component mapping and effort estimates
- **New topic analyses:** SDLC agent frameworks (ADD, AD-SDLC, MCP-native SDLC), rollbackable LTM memory (nocturne), OpenTelemetry-native agent tracing (openlit), evolutionary agent personalities (Phylogenic-AI), multi-harness support (ECC), integrity-gated research pipelines (Academic Research Skills) (see `trending-ai-papers-may-2026.md`) |
| BREAKTHROUGH | **🧬 Lyra Breakthrough Plans 6–10** — 5 breakthrough plans covering uncharted territory (see `lyra-breakthrough-plans-6-10.md`) |
| | **Plan 6 — Beliefs→Instincts→Skills**: ECC's 773 SKILL.md inspired cognitive hierarchy — 12 wk |
| | **Plan 7 — Token-Native Memory**: ContextFit's embedding-free memory + VeriCache lossless KV — 14 wk |
| | **Plan 8 — Trifecta: Identity, Router, Resilience**: 4 completely open gaps, zero GitHub repos — pioneering — 14 wk |
| | **Plan 9 — A/B Testing + Experimentation**: Greenfield — agent experimentation doesn't exist yet — 8 wk |
| | **Plan 10 — Agent Ecology & Emergence**: Emergent AGI through competition & evolutionary selection — 10 wk |
| | **Compound roadmap**: All 10 plans sequenced over 24 months → AGI emergence |
| BREAKTHROUGH | **🧬 Lyra Breakthrough Plans 11–15** — 5 new ultra plans covering the unmapped AGI frontier (see `lyra-breakthrough-plans-11-15.md`) |
| | **Plan 11 — Multi-Modal Agent Foundation**: Vision, speech, audio grounding for true multi-modal AGI — 16 wk |
| | **Plan 12 — Continual Learning & Forgetting Defense**: Learn forever without catastrophic forgetting — 14 wk |
| | **Plan 13 — AGI Privacy & Confidential Inference**: TEE-based inference, differential privacy, federated knowledge — 14 wk |
| | **Plan 14 — AGI Evaluation Foundation & Leaderboards**: Standardized benchmarks, open-ended eval, public leaderboards — 12 wk |
| | **Plan 15 — Human-AGI Collaboration & Alignment**: Explanation, negotiation, value alignment, trust calibration — 16 wk |
| | **Compound roadmap**: All 15 plans sequenced over 24 months → full-spectrum AGI |
| BREAKTHROUGH | **🧬 Lyra Breakthrough Plans 16–20** — 5 new ultra plans for the AGI ascent (see `lyra-breakthrough-plans-16-20.md`) |
| | **Plan 16 — Auto Mode + Constitutional Alignment**: 2-layer classifier (0.4% FPR), 96%→0% misalignment — 12 wk |
| | **Plan 17 — NLA Interpretability + Auto Alignment**: Read agent activations, auto-discover alignment improvements — 14 wk |
| | **Plan 18 — Thinking/MoE Mode Switch**: Qwen3-style compute allocation, expert routing — 12 wk |
| | **Plan 19 — Long-Horizon Planner + World Model**: 100+ step coherence, mental simulation — 14 wk |
| | **Plan 20 — Challenge Platform + Open-Ended Learning**: Competitive ML research, self-directed AGI — 12 wk |
| | **Compound roadmap**: All 20 plans sequenced over 24 months → full-spectrum AGI |

### 2026 Deep Syntheses (313–327) — *The Capstone*
| Ch | Title |
|----|-------|
| 313 | Memory Research 2026: Master Synthesis |
| 314 | OpenReview Memory Paper Atlas (2025–2026) |
| 315 | Memory Canon + OSS Landscape 2026 |
| 316 | LLM Agent Memory Systems: Dense Synthesis |
| 317 | AI Research Agents 2026: Deep Synthesis |
| 318 | Context Engineering for AI Agents 2026 |
| 319 | AI Agents 2026 Capstone |
| 320 | Skills for AI Agents 2026 |
| 321 | Spec-Driven Development & BMAD for AI Coding |
| 322 | Agent Split View Monitoring 2026 |
| 323 | Agent Model Routing 2026 |
| 324 | Multi-hop Reasoning Agents 2026 |
| 325 | Agent View for AI Agents 2026 |
| 326 | Closed-loop Agent Control 2026 |
| 327 | **Agent Reliability Harness 2026: Exhaustive Synthesis ← Crown Jewel** |

---

## Part V — Roadmap to Principal Agentic AI Engineer

> **[328 — Roadmap to Principal Agentic AI Engineer](328-roadmap-to-principal-agentic-ai-engineer.md)** — The complete 6-level career blueprint from Junior to Principal Agentic AI Engineer. Synthesizes all 327 research chapters + 15 live 2026 Principal AI Engineer job descriptions (SAP, NVIDIA, Wells Fargo, Autodesk, Oracle, Humana, Mastercard, F5, ING, Emergence, Turing). Each level maps out exactly what to learn, what systems to build, what papers to read, and what salary to expect — from your first LLM API call ($90K) to architecting enterprise agent platforms adopted by thousands of engineers ($500K+).

| Ch | Title | Core Idea |
|----|-------|-----------|
| 328 | Roadmap to Principal Agentic AI Engineer | 6-level career blueprint grounded in 15 real 2026 JDs |
| 329 | Agent Economics & Cost Engineering | Token economics, model routing savings (40-65%), budget enforcement |
| 330 | Agent Platform Engineering | 5-layer platform model, SDK design, multi-tenancy, adoption playbook |
| 331 | Agent Governance, Compliance & Audit | Policy-as-code, HITL matrix, EU AI Act, HIPAA, SOX compliance |
| 332 | Advanced Agent Evaluation & Testing | 8-dim eval matrix, LLM-as-judge, hallucination detection, EDD workflow |
| 333 | Agent-Human Collaboration & UX Design | 6 interaction modes, trust calibration, collaboration health metrics |
| 334 | Distributed & Multi-Cloud Agent Architectures | Multi-provider circuit breakers, session checkpointing, global observability |
| 335 | The Principal's System Design Interview | 45-min interview framework, universal architecture, deep-dive answers |
| 336 | Agent Observability & Production Debugging | 4-layer stack, OpenTelemetry, on-call runbooks |
| 337 | Multi-Agent Coordination Patterns | 5 patterns, orchestrator agents, shared memory bus |
| 338 | Agent Skills Engineering & Tool Design | 6 golden rules, SKILL.md spec, LLM comprehension tests |
| 339 | Agent Security & Red-Teaming | 2026 attack taxonomy, 5-layer defense, prompt injection detection |
| 340 | Agent CI/CD & Deployment Pipelines | GitOps for agents, A/B testing, canary rollouts, eval gates |
| 341 | Agent Reliability Engineering (ARE) | Error budgets for correctness/safety/cost, chaos experiments |
| 342 | Agent API Design & A2A Protocol | A2A deep-dive, Agent Card registry, cross-agent observability |
| 343 | The Business of Agents: ROI & Stakeholders | ROI model, business case template, adoption strategy |
| 344 | Agent Data Engineering & Knowledge Pipelines | 5-layer data stack, intelligent chunking, knowledge graphs |
| 345 | Principal Agentic AI Engineer: Capstone | Competency model, decision framework, 10 principles |
| 346 | Backend Engineer → Principal Agentic AI Engineer | Skill transfer map, 12-month plan, common pitfalls |
| 347 | Agent Prompt Engineering at Scale | Prompt-as-code, versioning, safety scanning, A/B testing |
| 348 | Agent Team Topologies & Organizational Design | Conway's Law, 4 team types, platform-as-product model |
| 349 | Agent Testing Strategy: The Full Pyramid | 6-layer pyramid, E2E harness, CI/CD integration |
| 350 | The Principal's Technical Writing | ADR, RFC, strategy memo, postmortem templates and rules |
| 351 | Agent Build-vs-Buy & Vendor Strategy | LLM provider comparison, framework selection, TCO models |
| 352 | Agent Mentoring & Developing Engineering Talent | Mentoring at 4 career stages, growth plans, promotion cases |
| 353 | Agent Product Management for Platform Engineers | Platform-as-product, user research, prioritization, adoption funnel |
| 354 | Agent Metrics, KPIs & Success Measurement | 4-layer metrics architecture, ROI tracking, SLO dashboards |
| 355 | Agent Research-to-Production Pipeline | Paper triage, internal benchmarks, A/B experimentation, feature flags |
| 356 | Agent Incident Communication & Crisis Leadership | Kill switches, incident command, blameless postmortems, drills |
| 357 | Self-Evolving Agent Platforms | GEPA v2, ARIS 3-stage verification, PRISM drift detection, Trace2Skill |
| 358 | Agent Memory Architecture at Scale | 8-level cognitive stack, Dream consolidation, Ebbinghaus retention |
| 359 | The Parallax Safety Pattern | Cognitive-executive separation, cross-model verification, 98.9% block rate |
| 360 | Multi-Model Agent Architecture | 16+ providers, kernel isolation, 5-layer router, circuit breakers |
| 361 | Agent Extension Ecosystem Design | 96 packages, 3-tier architecture, skill marketplace, deferred schema |
| 362 | Agent Fleet & Swarm Architecture at Scale | DAG orchestration, RecursiveLink latent comms, colony & federation |
| 363 | Autonomous Agent Systems Engineering | Triple-budget governor, stall detection, checkpoint system, HookEngine |
| 364 | Agent Execution Discipline: TDD State Machine | Gated 6-state automaton, Pivot/Refine recovery, LifecycleBus fan-out |
| 365 | Agent Reasoning Architecture: System I/II/III | SR2AM tiers, Tournament TTS, Reasoning Graphs, ReasoningBank |
| 366 | The Harness Intermediate Representation (HIR) | Universal JSONL event stream, replay, audit, compliance, continuity |
| 367 | Agent Cognitive Architecture: Beliefs & Consistency | Bayesian updating, AGM revision, contradiction resolution, knowledge provenance |
| 368 | Agent Continual Learning & Forgetting Defense | MoLEM, EWC, Experience Replay, InstinctEngine (ECC v2), MetaClaw |
| 369 | Agent Causal Reasoning: Correlation to Intervention | PC/FCI algorithms, SCM, do-calculus, counterfactuals, root cause analysis |
| 370 | Agent Knowledge Graph Engineering | Entity extraction, AST pre-indexing, Dream Cycle, RRF fusion, inverse search |
| 371 | Agent Context Optimization: NGC, DACS & Compaction | Grow-then-evict, attentional scoping, Slipstream async, 5 compression strategies |
| 372 | Agent Privacy Architecture | TEE attestation, differential privacy, federated knowledge, cryptographic audit |
| 373 | Agent Interpretability & Decision Transparency | Decision traces, feature attribution, counterfactuals, 4-layer verification, Pramana claims |
| 374 | Agent Open-Ended Learning & Emergence | Self-directed goals, auto-curriculum, emergence detection, ecology, self-rewriting |

---

## Part V — June 2026 Deep Research Sprint (Chapters 375–399) ⭐

The latest research: MANGO company blogs, trending papers, breakthrough deep-dives, and comprehensive section syntheses covering every paper referenced in the Lyra Upgrade Master Prompt.

### MANGO Company AI Blogs & Trending Papers (375–378)
| Ch | Topic | Coverage |
|----|-------|----------|
| **375** | **Trending AI Papers May 2026** | 79 papers across 12 categories from 10 arXiv sections |
| **376** | **MANGO AI Blogs June 2026** | Meta Hyperagents, Google Co-Scientist/Aletheia, OpenAI Automated Researcher, Apple On-Device Agents, Netflix Multi-Agent Platform |
| **377** | **Trending Papers & Repos June 2026** | 39 papers + 18 GitHub repos catalog with cross-cutting trends |
| **378** | **Lyra Research Gaps June 2026** | 4 new workstreams (§4.24–4.27), all existing workstreams deepened |

### Breakthrough Paper Deep Dives (379–386)
| Ch | Paper | Key Insight |
|----|-------|------------|
| **379** | **Hyperagents/DGM-H** (Meta, ICLR 2026) | Agents that improve *how* they improve; cross-domain meta-skill transfer; SWE-bench 20%→50% |
| **380** | **MetaAgent-X & Dr. Zero** | End-to-end RL-trained Designer+Executor co-evolution; zero-data self-evolving search |
| **381** | **Argus Deep Research** | Searcher-Navigator + evidence graph; BrowseComp 86.2; 64 parallel searchers |
| **382** | **Adversarial Verification Panel** | ErrorProbe + SABER + Lying with Truths + Identity Anonymization + ReTAS — 5-paper synthesis |
| **383** | **Anthropic Dreaming & Memory** | REM-sleep memory consolidation; Memory Files; Conway platform; LightMem bio-inspired |
| **384** | **Harness Engineering Discipline** | OpenAI 1M lines + Netflix 4-pillar + Anthropic cookbook + ThoughtWorks 5 building blocks = 5-pillar framework |
| **385** | **ICLR 2026 MemAgent Workshop** | MemAgent/MemGAS/MemGen/CraniMem/REMem/LightMem/A-MAC → 6-layer Lyra memory architecture |
| **386** | **Lyra Reference Implementation** | Architecture blueprint synthesizing all research into Lyra's design |

### Master Prompt §3 Section Syntheses (387–394)
Each doc covers ALL papers in a master prompt section with Lyra-specific architecture integration:

| Ch | Master Prompt § | Papers | Key Topics |
|----|----------------|--------|------------|
| **387** | §3.12 Workflows/Swarms | 18 | Latent Agents, ReTAS, GTD, RADAR, MAGEO, ErrorProbe, MARS², MHGPO, Tree-of-Debate, Rogue Agent Prevention, CTC |
| **388** | §3.18 Self-Improving Agents | 15 | DGM, SEAL, ADAS, ReflecTool, EvoTest, TF-TTCL, SERM, MetaClaw, SOLAR, DarwinTOD, GEPA |
| **389** | §3.17 Memory & Context | 12 | Mem0, Letta/MemGPT, Zep/Graphiti, ACON, AnnaAgent, DAVIS, MSI-Agent, Field-Theoretic Memory, COMPASS, ExtAgents |
| **390** | §3.19 Deep Research & MCP | 16 | Open Deep Research, Tongyi, IterResearch, GPT Researcher, Mind-Map, MCP Spec, OpenHands, GAIA, AgentBench, Terminal-Bench |
| **391** | §3.15–3.16 Reliability & Safety | 15 | Langfuse, OpenLLMetry, Arize Phoenix, τ-bench, LlamaFirewall, NeMo Guardrails, AgentDojo, CaMeL, Progent |
| **392** | §3.13 Voice & Audio | 14 | Pipecat, LiveKit, Moshi, CSM, Kokoro, Orpheus, Whisper, Smart Turn, Full-Duplex-Bench, τ-Voice |
| **393** | §3.14+3.22 Routing & Economics | 9 | RouteLLM, Hybrid LLM, FrugalGPT, Knowledge Access, Diffusion LM Warning, Cost-Augmented MCTS, Speculative Decoding |
| **394** | §3.20–3.23 Planning & Steering | 15 | RAP, SWE-Search, AFlow, MC-DML, AutoScientists, VirSci, SkillNet + Self-Knowledge, Human Steering |

### Individual Paper Deep Analysis (395–399)
| Ch | Paper | Depth |
|----|-------|-------|
| **395** | **OpenDev Terminal Agent Architecture** (2603.05344) | 5-role compound AI, 5-level ACC, dual memory, 24 reminders, 5-layer safety — THE definitive terminal-agent reference |
| **396** | **Latent Agents: Internalized Debate** (2604.24881) | Distill multi-agent debate into single model → 93% token savings; agent-specific activation subspaces |
| **397** | **Agent Misevolution Safety** (2509.26354) | 3-pathway safety degradation (model/memory/tool); 5-layer guard; CRITICAL for any self-evolution |
| **398** | **Field-Theoretic Memory** (2602.21220) | PDE-governed continuous memory; diffusion, thermodynamic decay, coupling; +116% F1; monitor for maturity |
| **399** | **ADAS: Automated Agent Design** (2408.08435) | Meta-agent searches agent design space; discovers non-obvious designs beating human-crafted by 5-15% |

### 🆕 New Reading Paths

**June 2026 Sprint:**
`376 (MANGO overview) → 379→380→381 (breakthrough papers) → 382→383→384→385 (architecture) → 387–394 (section syntheses) → 395→397 (critical deep dives) → lyra-upgrade-master-prompt.md (updated master plan)`

**Self-Evolution Track:**
`379→380→388→397→399 — Hyperagents → MetaAgent-X → Self-Evolution Synthesis → Safety → Automated Design`

**Memory Track:**
`383→385→389→398 — Dreaming → MemAgent Workshop → Memory Systems → Field-Theoretic`

**Deep Research Track:**
`381→390→394 — Argus → Deep Research/MCP → Planning & Steering`

### 🎯 Career Path Reading
`328 → 113 → 01 → 144 → 327` — Start with the roadmap, then dive into the technical chapters.

---

## Appendix — Lyra: The Reference Implementation

> **[LYRA.md](LYRA.md)** — dedicated file introducing Lyra as the best AI agent ever built.  
> Lyra is the living embodiment of everything in this corpus: 25 packages, 946 tests, 99.9% coverage, self-evolving, multi-agent orchestration, deep research, streaming CLI, and a complete production harness.
>
> **[lyra-upgrade-master-prompt.md](lyra-upgrade-master-prompt.md)** — the master research & planning prompt (1,381 lines): 28 research corpus sections (§3.1–3.28), 27 upgrade workstreams (§4.1–4.27), 5 specific investigations (§5.1–5.3), documentation & testing deliverables. Updated June 1, 2026 with MANGO blogs, "Dreaming" consolidation, Harness Engineering discipline, and 40+ new paper URLs.

---

## Reading Paths

📖 **Full onboarding with difficulty ratings, time estimates, and role-based paths → [START_HERE.md](START_HERE.md)**

### Quick Reference
| Path | For | Start |
|------|-----|-------|
| 🟢 **Builder** | Engineers building agents | `01 → 02 → 03 → 04 → 43 → 144 → 384` |
| 🟡 **Researcher** | Theory + papers | `13 → 14 → 15 → 385 → 379 → 381 → 389` |
| 🔴 **SRE** | Production deployment | `24 → 264 → 265 → 273 → 391 → 403` |
| ⚫ **Leader** | Architecture + strategy | `328 → 330 → 362 → 384 → 397` |
| ⭐ **Latest** | June 2026 sprint | `376 → 379 → 380 → 381 → 382 → 383 → 384 → 385`

---

## Interactive Book

```bash
cd docs && python3 -m http.server    # View index.html
cd docs && python3 build_book.py     # Rebuild HTML book
```

---

*Built from 374 research chapters, 25 Lyra packages, and 3+ years of agent engineering practice. Updated May 2026.*
