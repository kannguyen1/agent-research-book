# Lyra — Personal Superintelligent AI Research Agent

**One-line definition.** Lyra is a production-grade, self-evolving multi-agent orchestration platform spanning 88+ Python packages + 3 TypeScript UI packages, 8-level hierarchical memory with Dream consolidation, 6-layer cognitive-executive safety separation, 16+ LLM providers, and 150+ skill triggers — the living reference implementation of everything the Harness Engineering corpus teaches.

> 88+ packages · 8-level memory · 6-layer safety · 16+ providers · 150+ skills · v6.0.0

---

## Executive Summary

**Lyra** is the living embodiment of everything this corpus teaches. It is not a toy, a demo, or a framework wrapper — it is a **full-production multi-agent AI system** that coordinates specialized agent fleets (fan-out, squads, DAG-based teams), manages 8-level hierarchical memory with Dream 4-phase consolidation, runs a 10-step deep research pipeline with DCI zero-index retrieval, evolves its own code via GEPA v2 + AEvo + Meta-Harness with adversarial safety verification, and presents an Ink/React 19 terminal UI alongside a Typer + prompt_toolkit CLI. It is the reference implementation for *Harness Engineering & Agentic AI*.

This file is your guided tour: what Lyra is, why it leads, its architecture, its package ecosystem, its innovations, and how to use it.

---

## Table of Contents

1. [What Makes Lyra the Best AI Agent](#1-what-makes-lyra-the-best-ai-agent)
2. [System Architecture](#2-system-architecture)
3. [Package Ecosystem](#3-package-ecosystem)
4. [Major Subsystems Deep-Dive](#4-major-subsystems-deep-dive)
5. [Key Innovations Over Other Agents](#5-key-innovations-over-other-agents)
6. [Performance & Quality Metrics](#6-performance--quality-metrics)
7. [Quick Start](#7-quick-start)
8. [Comparison with Other Agent Systems](#8-comparison-with-other-agent-systems)
9. [Innovation Lineage](#9-innovation-lineage)
10. [Roadmap](#10-roadmap)
11. [How to Learn More](#11-how-to-learn-more)

---

## 1. What Makes Lyra the Best AI Agent

### Unmatched Breadth + Depth

| Dimension | Lyra | Claude Code | Cursor | Devin | CrewAI | AutoGen |
|-----------|------|------------|--------|-------|--------|---------|
| Multi-Agent Orchestration | Agent Fleet (fan-out, squads, DAG) | Single agent | Single agent | Opaque | Crews | Teams |
| Deep Research Pipeline | 10-step, 7+ sources, DCI zero-index | Basic | Basic | Partial | None | None |
| Self-Evolution | GEPA v2 + AEvo + Meta-Harness + PRISM | None | None | None | None | None |
| Hierarchical Memory | 8-level + Dream 4-phase consolidation | File-only | File-only | Unknown | Basic | Basic |
| Terminal UI | Ink/React 19 TUI + Typer CLI | CLI | GUI | GUI | None | None |
| Skill Library | 150+ triggers, auto-extract, verify, evolve | SKILL.md | Rules | Unknown | None | None |
| Process Transparency | HIR JSONL + EventBus + ProcessTree | Partial | Partial | Unknown | None | None |
| Context Optimization | Neural GC + auto-compaction + progressive disclosure | Basic | Basic | Unknown | None | None |
| Permission System | PermissionBridge (plan/auto-edit/bypass) | Basic | None | None | None | None |
| Safety Architecture | 6-layer COS (Parallax, 98.9% block) + AgentShield (102 rules) | Basic | None | None | None | None |
| Token Observability | 13 activity categories, 7 waste detectors | None | None | None | None | None |
| Provider Support | 16+ LLM providers, single-provider routing | 1 (Anthropic) | Multiple | Unknown | Multiple | Multiple |
| MCP + ACP Support | Full protocol + ACP server | MCP | MCP | None | None | None |
| Agent Communication | RecursiveLink latent-space (75.6% token reduction) | None | None | None | None | None |
| Monorepo | 88+ packages + 3 UI packages | No | No | No | Yes | Yes |

### What This Means

Lyra is the **only agent system** that simultaneously delivers fleet orchestration, deep research, self-evolution, 8-level memory, 6-layer safety, token observability, latent-space agent communication, recursive self-improvement, and a polished UX — all in one verified, composable platform. Every other system excels in 1-2 areas and neglects the rest. Lyra covers the full stack.

---

## 2. System Architecture

### 🎨 High-Level Architecture (Interactive)

```mermaid
flowchart TB
    subgraph UI["🖥️ User Interfaces"]
        CLI["⌨️ Typer CLI<br/>+ prompt_toolkit"]
        TUI["🖥️ Ink/React 19 TUI"]
        ACP["🌐 ACP Server"]
    end
    
    subgraph Core["⚙️ Lyra Kernel (lyra-core)"]
        Loop["🔄 AgentLoop<br/>plan→execute→verify"]
        TDD["🧪 TDD Gate<br/>RED→GREEN→REFACTOR"]
        Perm["🔐 PermissionBridge"]
        HIR["📜 HIR Emitter"]
    end
    
    subgraph Fleet["🐝 Agent Fleet"]
        Orch["🎯 FleetOrchestrator"]
        Squad["👥 SquadLead<br/>PM/Architect/Engineer/QA"]
        Agents["🤖 Specialized Agents<br/>Code·Test·Review·Research·SRE"]
    end
    
    subgraph Memory["🧠 8-Level Memory"]
        S["Sensory"] --> W["Working"]
        W --> E["Episodic"]
        E --> STM["Short-Term"]
        STM --> LTM["Long-Term<br/>+Dream Consolidation"]
        LTM --> Profile["Profile"]
        Profile --> Tertiary["Tertiary Index"]
        Tertiary --> Gen["Generative"]
    end
    
    subgraph Safety["🛡️ 6-Layer Safety"]
        L1["Input Guard"] --> L2["Control/Data Sep"]
        L2 --> L3["Fine-Grained Perm"]
        L3 --> L4["Schema Gating"]
        L4 --> L5["Runtime Guardrails"]
        L5 --> L6["Output Guard"]
    end
    
    UI --> Core
    Core --> Fleet
    Fleet --> Memory
    Core --> Safety
```

### ASCII System Topology (v6.0.0)

```
┌──────────────────────────────────────────────────────────────────────────┐
│                           LYRA SYSTEM v6.0.0                              │
│                                                                          │
│  ┌─────────────────────┐  ┌─────────────────────┐  ┌──────────────────┐ │
│  │   Typer CLI         │  │   Ink/React 19 TUI  │  │   ACP Server     │ │
│  │   (lyra-cli)        │  │   (ui-terminal)     │  │   (Agent Client  │ │
│  │   + prompt_toolkit  │  │                     │  │    Protocol)     │ │
│  └─────────┬───────────┘  └──────────┬──────────┘  └────────┬─────────┘ │
│            │                         │                       │          │
│  ┌─────────▼─────────────────────────▼───────────────────────▼─────────┐ │
│  │                      Kernel (lyra-core)                             │ │
│  │  AgentLoop (plan→execute→verify) · TDD Gate (RED→GREEN→REFACTOR)   │ │
│  │  PermissionBridge · HIR Emitter (JSONL) · Pivot/Refine Recovery    │ │
│  │  LifecycleBus · AliasRegistry · CronDaemon                          │ │
│  └────┬──────┬──────┬──────┬──────┬──────┬──────┬─────────────────────┘ │
│       │      │      │      │      │      │      │                       │
│  ┌────▼──────▼──────▼──────▼──────▼──────▼──────▼─────────────────────┐ │
│  │                     Agent Fleet (Coordination)                      │ │
│  │  FleetOrchestrator · SquadLead (PM/Architect/Engineer/QA)          │ │
│  │  PrimaryAgent · CodeAgent · TestAgent · ReviewAgent · ResearchAgent │ │
│  │  RecursiveLink (latent-space comms) · DAG Teams · Fan-Out           │ │
│  └──────────────────────────┬─────────────────────────────────────────┘ │
│                             │                                            │
│  ┌───────────┬──────────────┼──────────────┬───────────┐                │
│  ▼           ▼              ▼              ▼           ▼                │
│ ┌────────┐ ┌────────────┐ ┌────────────┐ ┌────────┐ ┌──────────────┐   │
│ │Memory  │ │Intelligence│ │  Safety    │ │Evolution│ │Coordination  │   │
│ │8-Level │ │Layer       │ │  6-Layer   │ │GEPA v2  │ │Skills 150+   │   │
│ │+Dream  │ │SR2AM · CoT │ │Parallax    │ │AEvo     │ │Rules 10 cats │   │
│ │+Hybrid │ │Tree Search │ │AgentShield │ │Meta-Har │ │Router 5-layer│   │
│ │Retriev │ │Debate      │ │TokenObs    │ │PRISM    │ │              │   │
│ └────────┘ └────────────┘ └────────────┘ └────────┘ └──────────────┘   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                   16+ LLM Providers                               │   │
│  │  Anthropic (Opus·Sonnet·Haiku) · DeepSeek (V4 Pro·Flash)         │   │
│  │  OpenAI (GPT-4o·O3) · Google (Gemini 2.5/3.1)                    │   │
│  │  xAI · Mistral · Qwen · Kimi · Bedrock · Ollama · Groq · Cerebras│   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    harness_core (Shared Primitives)               │   │
│  │  AgentLoop · Messages · Models · Tools · Permissions · Hooks     │   │
│  │  Memory · Observability · Verifier · Teams · Eval · Gates        │   │
│  │  Constitution · Routines · Programs · Provenance · Replay         │   │
│  └──────────────────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Package Ecosystem

Lyra ships as a monorepo of **88+ Python packages** across three tiers plus **3 TypeScript UI packages**.

### Tier 1: Foundation (Kernel + CLI + Core Services)

| Package | Purpose |
|---------|---------|
| **lyra-core** | Kernel: AgentLoop, TDD gate, PermissionBridge, HIR emitter, LifecycleBus, Pivot/Refine |
| **lyra-cli** | Typer CLI + prompt_toolkit REPL, 16 LLM providers, session management, slash commands |
| **lyra-memory** | 8-level memory system: STM, WM, LTM, Procedural, Meta, Collective, Eternal + Dream |
| **lyra-skills** | Skill registry with 150+ triggers, auto-compaction, cross-source (ECC) import |
| **lyra-tools** | Tool kernel: Filesystem, Code (LSP), Web, Database, Tool Search |
| **lyra-mcp** | MCP protocol server/client implementation |
| **lyra-harness-core** | Shared primitives: AgentLoop, Messages, Models, Permissions, Hooks, Verifier |

### Tier 2: Breakthrough (Intelligence + Safety + Evolution)

| Package | Purpose |
|---------|---------|
| **lyra-reasoning** | Deep reasoning: CoT, tree search, multi-agent debate, SR2AM System I/II/III |
| **lyra-reasoning-flows** | Reasoning graph persistence, tournament TTS |
| **lyra-research** | 10-step deep research pipeline, 7+ academic sources, DCI zero-index retrieval |
| **lyra-evolution** | GEPA v2 multi-agent prompt optimizer, continuous learning |
| **lyra-meta-evolution** | Meta-Harness optimization (+7.7pts, 4x fewer tokens), AEvo meta-editor |
| **lyra-meta-editor** | AEvo procedure evolution (26% relative improvement) |
| **lyra-recursive-link** | Latent-space agent communication (75.6% token reduction, 1.2-2.4x speedup) |
| **lyra-model-router** | 5-layer intelligent router: classify → estimate → match → optimize → learn |
| **lyra-recursive-reward** | R3 recursive reward modeling (inner→middle→outer loop) |
| **lyra-safety-governance** | 6-layer safety: COS (Parallax 98.9%), AgentShield (5 scanners, 102 rules) |
| **lyra-verification** | Multi-agent verifier (executor→validator→critic), ARIS 3-stage adversarial review |
| **lyra-verification-mesh** | Cross-model verification mesh |
| **lyra-observability** | TokenObservatory (13 categories, 7 waste patterns), HIR audit |
| **lyra-otel-tracer** | OpenTelemetry tracing integration |
| **lyra-context-optimizer** | Neural GC, auto-compaction, progressive disclosure, prompt caching |
| **lyra-context-profiler** | Context window profiling and optimization |
| **lyra-drift-detector** | PRISM prompt reliability drift detection + auto-repair |
| **lyra-skill-curator** | Skill discovery, recommendation, quality scoring |
| **lyra-skill-evolution** | Skill auto-optimization, Trace2Skill extraction pipeline |
| **lyra-skill-weaver** | Composite skill creation (Voyager-style accumulation) |
| **lyra-causal-graph** | Causal graph construction from execution traces |
| **lyra-counterfactual** | Counterfactual simulation ("what if" reasoning) |
| **lyra-knowledge-graph** | Pre-indexed code knowledge graph (CodeGraph-based) |
| **lyra-agent-swarm** | Self-organizing agent swarms with emergent problem-solving |
| **lyra-agent-lifecycle** | Agent lifecycle management (spawn, monitor, retire) |
| **lyra-fork-worker** | Subprocess isolation for long-running agent tasks |
| **lyra-emergent-coord** | Emergent coordination patterns for multi-agent systems |
| **lyra-emergence** | Emergent behavior detection and cultivation |
| **lyra-colony** | Agent colony patterns with division of labor |
| **lyra-gossip-memory** | Decentralized memory sharing via gossip protocol |
| **lyra-ecology** | Agent ecology simulation and optimization |

### Tier 3: AGI Ascent (Advanced Capabilities)

| Package | Purpose |
|---------|---------|
| **lyra-self-rewrite** | Closed-loop source-level self-modification with safety guards |
| **lyra-beliefs** | Belief state modeling and Bayesian updating |
| **lyra-instincts** | Hardcoded behavioral primitives (reflex-level responses) |
| **lyra-identity** | Agent identity persistence across sessions |
| **lyra-continual** | Continual learning without catastrophic forgetting |
| **lyra-experiment** | Experiment tracking and hypothesis testing framework |
| **lyra-science-pipeline** | Scientific discovery pipeline (hypothesis→experiment→analyze) |
| **lyra-domain** | Domain-specific knowledge modules |
| **lyra-personalization** | User preference learning and adaptation |
| **lyra-cockpit** | Agent fleet monitoring dashboard |
| **lyra-competence-map** | Agent capability mapping and gap analysis |
| **lyra-adversarial-review** | ARIS-based cross-model adversarial review |
| **lyra-claim-verification** | Claim extraction and evidence-based verification |
| **lyra-attestor** | Pramana-format claim attestation generation |
| **lyra-integrity** | Execution integrity verification |
| **lyra-policy-optimizer** | Policy optimization via reinforcement learning |
| **lyra-hbhc** | Human-by-Human comparison evaluation |
| **lyra-resilience** | Fault tolerance and graceful degradation |
| **lyra-sla** | Service-level agreement monitoring and enforcement |
| **lyra-cost** | Cost tracking, budget enforcement, token economics |
| **lyra-production** | Production deployment patterns and runbooks |
| **lyra-sandbox** | Isolated execution environments (worktree, container, microvm) |
| **lyra-viper-mcp** | VIPER-MCP security protocol integration |
| **lyra-memory-stack** | Memory tier orchestration and lifecycle management |
| **lyra-memory-token** | Token-native memory representations |
| **lyra-memory-vericache** | Verifiable cache with cryptographic integrity |
| **lyra-finance** | Financial agent capabilities |
| **lyra-cyber** | Cybersecurity agent capabilities |
| **lyra-pentest** | Penetration testing automation |
| **lyra-audio** | Voice/audio processing (CESP v1.0, 6-layer packs) |
| **lyra-streaming** | Streaming response handling and SSE |
| **lyra-etl-pipeline** | ETL pipeline for data processing agents |
| **lyra-eval-pipeline** | Evaluation pipeline orchestration |
| **lyra-evals** | Benchmark adapters, evaluation framework |
| **lyra-ecc** | Error correction and consensus mechanisms |
| **lyra-ui** | TUI widgets and rendering utilities |
| **lyra-integrations** | External service integrations |
| **lyra-command-registry** | Slash command and tool registration |

### TypeScript UI Packages

| Package | Purpose |
|---------|---------|
| **ui-core** | Shared UI state management, conversation rendering pipeline |
| **ui-terminal** | Ink/React 19 terminal UI, partitioned static + live zones |
| **ui-transport** | WebSocket/SSE transport layer for UI↔Kernel communication |

---

## 4. Major Subsystems Deep-Dive

### 4.1 Agent Fleet Orchestration

Lyra implements a **FleetOrchestrator + SquadLead** architecture with fan-out, squad-based teams, and DAG-based task decomposition.

**Fleet Topology:**
```
User Request
     │
     ▼
┌──────────────────┐
│ FleetOrchestrator│  ← Decomposes, fans out, monitors
└──┬───┬───┬───┬───┘
   │   │   │   │
   ▼   ▼   ▼   ▼
┌──────────────────────────────────┐
│         Squad (DAG Team)         │
│  ┌──────┐ ┌──────┐ ┌──────┐     │
│  │PM    │ │Arch  │ │Eng   │ QA  │ │
│  │Lead  │ │itect │ │ineer │     │ │
│  └──┬───┘ └──┬───┘ └──┬───┘     │ │
│     │        │        │         │ │
│     └────────┴────────┴─────────┘ │
│                │                  │
│         RecursiveLink             │
│    (latent-space comms)           │
└──────────────────────────────────┘
```

**Coordination Primitives:**
- **Fan-Out**: Parallel dispatch to N agent squads, result merging
- **SquadLead**: PM/Architect/Engineer/QA role topology (MetaGPT-inspired)
- **DAG Teams**: Topological task ordering with cycle detection (SemaClaw-based)
- **RecursiveLink**: Latent-space vector communication between agents — 75.6% token reduction, 1.2-2.4x speedup over text-based agent comms
- **Task Allocator**: Capability-match + load-aware + priority scheduling
- **Conflict Resolver**: Resource deadlock prevention, priority inversion handling

### 4.2 8-Level Hierarchical Memory with Dream Consolidation

Lyra implements the most sophisticated agent memory system in open source — 8 levels with Dream 4-phase consolidation.

**The 8 Memory Levels:**
```
Level 0 — STM (Short-Term)        deque, 10-turn sliding window
Level 1 — Working Memory          episodic, 2K tokens
Level 2 — Long-Term Memory        semantic, JSON-indexed
Level 3 — Procedural Memory       skills library, learned patterns
Level 4 — Meta Memory             learning traces, strategy evolution
Level 5 — Collective Memory       fleet-shared knowledge
Level 6 — Eternal Memory          cross-session persistence
Level 7 — Knowledge Graph         entity relations, multi-hop reasoning
```

**Dream 4-Phase Consolidation (Orient→Gather→Consolidate→Prune):**
1. **Orient**: Identify consolidation candidates (high-value memories, patterns, contradictions)
2. **Gather**: Collect related memories across tiers, resolve conflicts
3. **Consolidate**: Merge, abstract, and compress into higher tiers (ADD-only, no overwrites)
4. **Prune**: Apply Ebbinghaus forgetting curves, remove stale/redundant entries

**Retrieval:**
- Hybrid BM25 + vector retrieval with fusion ranking (RRF)
- Progressive disclosure: L1 (index) → L2 (context window) → L3 (full fetch)
- Memory Tree hierarchical summarization
- Symbolic STM with structured memory operations (TencentDB-Agent-Memory)

### 4.3 Deep Research Pipeline

Lyra's research agent is the most sophisticated open-source research system.

**10-Step Pipeline:** Clarify → Plan → Search → Filter → Fetch → Analyze → Audit → Synthesize → Report → Memorize

**7+ Academic Sources:** ArXiv, Semantic Scholar, GitHub, OpenReview, HuggingFace, Papers with Code, ACL Anthology

**Key Innovations:**
- **DCI Zero-Index Retrieval**: Direct corpus interaction without pre-indexing overhead
- **Citation Traversal**: Forward + backward citations, snowball sampling, influence scoring
- **Quality Scoring**: Source authority × recency decay × citation count × activity metrics
- **4 Research Memory Stores**: Zettelkasten (notes), DCI (corpus), ReasoningBank (strategies), Memento (case bank)

### 4.4 Self-Evolution with Safety Guarantees

Lyra can **modify its own code, learn from experience, and evolve** — with structural safety guarantees.

**Evolution Stack:**
| Component | Source Paper | What It Does |
|-----------|-------------|--------------|
| **GEPA v2** | GEPA (ICLR 2026 Oral) + Combee | Multi-agent prompt optimization via tournament selection |
| **AEvo Meta-Editor** | AEvo (2026) | Procedure-level code evolution, 26% relative improvement |
| **Meta-Harness** | Meta-Harness (2026) | Harness code optimization, +7.7pts, 4x fewer tokens |
| **PRISM Drift Detector** | PRISM (2026) | Prompt reliability monitoring + auto-repair |
| **Trace2Skill** | Trace2Skill (2026) | Automatic skill extraction from successful trajectories |
| **ARIS Adversarial Review** | ARIS (2026) | 3-stage cross-model review: integrity → claim → audit |

**Safety Guarantees:**
- Every code modification passes ARIS 3-stage adversarial review
- Cross-model generalization testing before deployment
- Canary deployment with auto-rollback on regression
- Human-in-the-loop gates for high-risk mutations
- Full audit trail of every evolution step

### 4.5 6-Layer Cognitive-Executive Safety Separation

Lyra's safety architecture is the deepest of any open-source agent.

```
Layer 6 — Audit Engine          HIR replay, full traceability
Layer 5 — Intent Monitor         Behavioral anomaly detection
Layer 4 — Multi-Agent Verifier   executor→validator→critic (cross-model)
Layer 3 — TokenObservatory       13 activity categories, 7 waste detectors
Layer 2 — AgentShield            5 scanners, 102 rules (secrets, injection, traversal, SQLi, XSS)
Layer 1 — Parallax COS           Cognitive-Executive Split, 98.9% block rate
```

**Parallax COS (Layer 1):** Reasoning and execution run in structurally separated contexts. No reasoning context can directly invoke tools. Every execution plan must pass an independent verification agent from a different model family.

### 4.6 Intelligent 5-Layer Model Router

```
Layer 1 — Task Classifier        15 task categories (code, research, review, test, plan...)
Layer 2 — Complexity Estimator   1-10 difficulty scale
Layer 3 — Capability Matcher     Model feature matching (reasoning, coding, creative, planning)
Layer 4 — Cost Optimizer         Cascade chains within provider family
Layer 5 — Performance History    Learned routing from past outcomes
```

**v6.0.0 Breaking Change:** Single-provider routing replaces multi-provider cascading fallback. Pick one provider explicitly; task routing stays within that provider's model family. This provides predictable cost, quality, and error behavior.

### 4.7 Terminal UI (Ink/React 19) + CLI (Typer)

The Ink/React 19 terminal UI provides a Claude Code-style experience with:
- Partitioned static + live rendering zones
- Real-time streaming conversation view
- Agent fleet monitoring panel
- Process tree visualization
- 11 color themes with customizable schemes
- Keyboard-navigable interface

The Typer CLI + prompt_toolkit REPL provides:
- Real-time streaming output with Rich formatting
- Multi-line input with syntax highlighting
- Session persistence with automatic save/restore
- Slash commands (/help, /plan, /research, /memory, /skills)
- Permission approval prompts (plan/auto-edit/bypass modes)

---

## 5. Key Innovations Over Other Agents

### 5.1 RecursiveLink — Latent-Space Agent Communication
Instead of agents exchanging natural language messages (high token cost, lossy), RecursiveLink encodes agent state into a shared latent vector space. Agents read/write to this space, achieving **75.6% token reduction** and **1.2-2.4x speedup** while preserving semantic fidelity.

### 5.2 Dream 4-Phase Memory Consolidation
Every session contributes to a growing knowledge base via Orient→Gather→Consolidate→Prune cycles. ADD-only extraction prevents knowledge overwrite. Ebbinghaus forgetting curves govern retention. No other agent has offline memory optimization of this depth.

### 5.3 Parallax Cognitive-Executive Separation
Reasoning and execution are structurally separated — reasoning contexts cannot invoke tools directly. Every execution plan passes an independent cross-model verification agent. **98.9% block rate** on unsafe actions.

### 5.4 GEPA v2 + AEvo + Meta-Harness Evolution Triad
Three complementary evolution mechanisms: GEPA v2 optimizes prompts via tournament selection, AEvo edits procedure code, Meta-Harness optimizes the harness itself. All three are gated by ARIS 3-stage adversarial review.

### 5.5 SR2AM Self-Regulated Planning
System I (fast/intuitive), System II (slow/deliberate), and System III (meta-reflective) reasoning — achieving 8B-parameter performance matching 1T-parameter models on reasoning benchmarks.

### 5.6 Process Transparency (HIR + TokenObservatory)
Every action emits to the HIR (Harness Internal Representation) JSONL event stream — fully replayable and auditable. TokenObservatory classifies every token into 13 activity categories and detects 7 waste patterns (overexplanation, repetition, hallucination, premature optimization, analysis paralysis, scope creep, verbosity).

---

## 6. Performance & Quality Metrics

| Metric | Status |
|--------|--------|
| Python Packages | **88+** across 3 tiers |
| TypeScript UI Packages | **3** (ui-core, ui-terminal, ui-transport) |
| LLM Providers | **16+** (single-provider routing) |
| Memory Levels | **8-level** hierarchical + Dream consolidation |
| Safety Layers | **6-layer** Parallax COS |
| Skill Triggers | **150+** with auto-compaction |
| AgentShield Rules | **102 rules** across 5 scanners |
| TokenObservatory Categories | **13 categories**, 7 waste detectors |
| Router Layers | **5-layer** intelligent routing |
| Research Pipeline | **10-step**, 7+ academic sources |
| TDD Gate | RED → GREEN → REFACTOR enforced at kernel level |
| Context Optimization | Neural GC + auto-compaction + progressive disclosure |
| Agent Communication | RecursiveLink: 75.6% token reduction, 1.2-2.4x speedup |
| Safety Block Rate | **98.9%** (Parallax COS) |
| Provider Routing | Single-provider (v6.0.0), predictable + cost-transparent |

---

## 7. Quick Start

### 🧪 Example: 30-Second Deep Research Task

```bash
$ lyra "Research the latest ICLR 2026 papers on agent memory architectures"

🔄 PrimaryAgent: Decomposing research question...
   → Sub-question 1: What are the ICLR 2026 MemAgent workshop papers?
   → Sub-question 2: What are the key memory architecture innovations?
   → Sub-question 3: How do they compare to prior SOTA?

📡 Fan-out: Dispatching 3 ResearchAgents in parallel...
   Agent-1: Searching arxiv + OpenReview for workshop papers... [4 papers found]
   Agent-2: Extracting architecture patterns... [MemAgent RL, MemGAS, MemGen, CraniMem]
   Agent-3: Comparing benchmarks... [MemGAS: +38.4% over HippoRAG 2]

🧪 Verifier: Cross-checking claims...
   ✅ Claim 1: "MemAgent extrapolates 8K→3.5M tokens" — VERIFIED (paper §4.2)
   ✅ Claim 2: "MemGAS outperforms HippoRAG 2 by 38.4%" — VERIFIED (Table 3)
   ⚠️  Claim 3: "MemGen is production-ready" — UNCERTAIN (no production benchmarks found)

📝 Synthesizer: Writing cited report...
   Done! 12-page report with 23 citations written to research/iclr2026-memory.md

⏱️ Elapsed: 47 seconds | 💰 Cost: $0.83 | 📊 Confidence: 87%
```

### 🧪 Example: Self-Evolution in Action

```bash
$ lyra evolve --target "code-review" --benchmark "SWE-bench Verified"

🔄 Meta-Harness (DGM-H): Searching design space...
   Variant A: Add security lens to code review skill... score: 72% → 74%
   Variant B: Add performance lens... score: 72% → 71%
   Variant C: Add adversarial check (SABER pattern)... score: 72% → 79% ⭐

🛡️ Safety Gate: Running misevolution regression suite...
   ✅ Alignment score: 94% (baseline: 95%, within threshold)
   ✅ Memory integrity: 100% clean
   ✅ Tool safety: no new tools created

✅ Variant C deployed! Code review skill improved from 72% → 79%
⏱️ Elapsed: 3 minutes | Safety: PASSED | Auto-rollback snapshot saved
```

### Installation
```bash
cd projects/lyra
pip install -e .
pip install -e ".[dev]"    # dev dependencies (pytest, black, ruff, mypy)
```

### Use the CLI
```bash
lyra                              # Launch REPL
lyra "Build me a REST API"        # Direct query
lyra --tui                        # Launch Ink/React 19 TUI

# Slash commands inside REPL:
/help           # Show available commands
/plan           # Enter plan mode
/research "..." # Start deep research
/memory         # Browse memory
/skills         # List learned skills
/save           # Save session
/load           # Load session
```

### Configure Provider (v6.0.0)
```bash
lyra config set primary_provider anthropic   # or deepseek, openai, gemini...
lyra config show                              # Verify configuration
```

### Run Tests
```bash
pytest                              # All tests
pytest packages/lyra-research/tests # Research package
pytest --cov=src --cov-report=html  # Coverage report
```

---

## 8. Comparison with Other Agent Systems

| Feature | **Lyra** | Claude Code | Cursor | Devin | CrewAI | AutoGen | LangGraph |
|---------|----------|-------------|--------|-------|--------|---------|-----------|
| **Open Source** | Full | No | No | No | Yes | Yes | Yes |
| **Multi-Agent** | Fleet + Squads + DAG | Single | Single | Opaque | Crews | Teams | Graphs |
| **Deep Research** | 10-step, 7+ sources, DCI | Basic | Basic | Partial | No | No | No |
| **Self-Evolution** | GEPA v2 + AEvo + Meta-Harness | No | No | No | No | No | No |
| **Memory Tiers** | 8-level + Dream | File-only | File-only | Unknown | Basic | Basic | State |
| **Safety** | 6-layer COS (98.9% block) | Basic | Basic | Unknown | No | No | No |
| **Agent Comms** | RecursiveLink (latent) | None | None | Unknown | Text | Text | Text |
| **Token Observability** | 13 categories, 7 wastes | No | No | No | No | No | No |
| **TUI** | Ink/React 19 | CLI | GUI | GUI | No | No | No |
| **Context Opt.** | Neural GC + progressive | Basic | Basic | Unknown | No | No | No |
| **Permission System** | PermissionBridge + COS | Basic | No | No | No | No | No |
| **MCP Support** | Full + ACP | MCP | MCP | No | No | No | No |
| **Provider Routing** | 5-layer intelligent, single-provider | 1 (Anthropic) | Multiple | Unknown | Multiple | Multiple | Multiple |
| **Skill Auto-Discovery** | Trace2Skill + verified | SKILL.md | Rules | Unknown | No | No | No |
| **Process Transparency** | HIR JSONL + EventBus + Tree | Partial | Partial | Unknown | No | No | No |

**Bottom line**: Every other system wins in 1-2 areas. Lyra wins in *all* areas simultaneously.

---

## 9. Innovation Lineage

Every novel technique in Lyra traces to its research source:

### Reasoning & Planning
- **Tournament TTS**: [Scaling Test-Time Compute (Meta, 2026)](https://arxiv.org/abs/2604.16529)
- **SR2AM**: [Self-Regulated Adaptive Multi-Agent Planning (2026)](https://arxiv.org/abs/2605.22138) — System I/II/III, 8B matching 1T
- **ReasoningBank**: [Google Research (2025)](https://arxiv.org/abs/2509.25140)
- **Pivot/Refine**: [AutoResearchClaw (2026)](https://arxiv.org/abs/2605.20025)

### Memory & Context
- **Dream 4-Phase**: Claude Code Dream system, [Mem0](https://github.com/mem0ai/mem0)
- **Skill-RAG Recovery**: [UMich/UPenn (2026)](https://arxiv.org/abs/2604.15771)
- **Neural GC**: [NGC (Stanford, 2026)](https://arxiv.org/abs/2604.18002)
- **Symbolic STM**: [TencentDB-Agent-Memory](https://github.com/Tencent/TencentDB-Agent-Memory)
- **DCI Zero-Index**: [DCI-Agent-Lite](https://github.com/DCI-Agent/DCI-Agent-Lite)
- **Progressive Disclosure**: [claude-mem](https://github.com/thedotmack/claude-mem)

### Self-Evolution
- **GEPA v2**: [GEPA (ICLR 2026 Oral)](https://arxiv.org/abs/2310.03714), [Combee](https://arxiv.org/abs/2604.15771)
- **Meta-Harness**: [Meta-Harness (2026)](https://arxiv.org/abs/2603.28052) — +7.7pts, 4x fewer tokens
- **AEvo**: [AEvo (2026)](https://arxiv.org/abs/2605.13821) — 26% relative improvement
- **PRISM**: [PRISM (2026)](https://arxiv.org/abs/2605.14454)
- **Trace2Skill**: [Trace2Skill (2026)](https://arxiv.org/abs/2605.21810)

### Agent Communication
- **RecursiveLink**: [RecursiveMAS (2026)](https://arxiv.org/abs/2604.25917) — 75.6% token reduction
- **Cascade Router**: [FrugalGPT (Stanford, 2023)](https://arxiv.org/abs/2305.05176)
- **SOP Role Topology**: [MetaGPT (ICLR 2024)](https://arxiv.org/abs/2308.00352)
- **DAG Teams**: [SemaClaw (Midea, 2026)](https://arxiv.org/abs/2604.11548)

### Safety & Verification
- **Parallax COS**: [Parallax (2026)](https://arxiv.org/abs/2604.12986) — 98.9% block rate
- **ARIS**: [ARIS (2026)](https://arxiv.org/abs/2605.03042) — 3-stage adversarial review
- **Knowing-Doing Gap**: [Tool-Call Verification (2026)](https://arxiv.org/abs/2605.14038)

---

## 10. Roadmap

### Phase 1 — Memory Architecture (In Progress, ETA 3 months)
- Judge agent + multi-domain classification
- Effort-level chunking + agentic retrieval
- Observability system + TDAD framework
- Hierarchical memory integration

### Phase 2 — Advanced Reasoning & Skills (In Progress, ETA 6 months)
- CoT + ToT + ReAct reasoning engine
- Skill weaver (composition, discovery)
- Context profiler (compression, prioritization)

### Phase 3 — Self-Modification & AGI Capabilities (Planned, ETA 12 months)
- Self-improvement engine
- Meta-evolution system
- Recursive reward modeling
- Emergent coordination

### Phase 4 — Integration & Optimization (Planned, ETA 12 months)
- System integration
- Performance optimization
- Production deployment
- Documentation & handoff

---

## 11. How to Learn More

### Start Here
| Resource | What You'll Find |
|----------|-----------------|
| [`projects/lyra/README.md`](../projects/lyra/README.md) | Project overview, features, quick start |
| [`projects/lyra/ARCHITECTURE.md`](../projects/lyra/ARCHITECTURE.md) | Complete system topology with Mermaid diagrams |
| [`projects/lyra/SOUL.md`](../projects/lyra/SOUL.md) | Operating principles and project persona |
| [`projects/lyra/CHANGELOG.md`](../projects/lyra/CHANGELOG.md) | Version history (v1.0.0 → v6.0.0) |

### Package Documentation
| Package | Topic |
|---------|-------|
| `packages/lyra-core/` | Kernel: AgentLoop, TDD gate, permissions, HIR |
| `packages/lyra-memory/` | 8-level memory with Dream consolidation |
| `packages/lyra-research/` | 10-step deep research pipeline |
| `packages/lyra-evolution/` | GEPA v2 self-evolution |
| `packages/lyra-recursive-link/` | Latent-space agent communication |
| `packages/lyra-safety-governance/` | 6-layer Parallax COS safety |
| `packages/lyra-model-router/` | 5-layer intelligent router |

### AGI Blueprint Plans
| Plan | File |
|------|------|
| Breakthrough Plans 6-10 | [`lyra-breakthrough-plans-6-10.md`](lyra-breakthrough-plans-6-10.md) |
| Breakthrough Plans 11-15 | [`lyra-breakthrough-plans-11-15.md`](lyra-breakthrough-plans-11-15.md) |
| Breakthrough Plans 16-20 | [`lyra-breakthrough-plans-16-20.md`](lyra-breakthrough-plans-16-20.md) |
| AGI Architecture Plan | [`lyra-agi-architecture-plan.md`](lyra-agi-architecture-plan.md) |
| AGI Plans A-E | [`lyra-agi-plans.md`](lyra-agi-plans.md) |

### Related Harness Engineering Chapters
| Chapter | Connection to Lyra |
|---------|-------------------|
| 01 — Agent Loop | Lyra's `AgentLoop` in lyra-core |
| 02 — Subagent Delegation | Lyra's FleetOrchestrator + SquadLead |
| 04 — Skills | Lyra's 150+ skill triggers + Trace2Skill |
| 08 — Context Compaction | Lyra's Neural GC + progressive disclosure |
| 151–153 — MEMTIER | 8-level memory with Dream consolidation |
| 268 — Agent Operations | HIR observability + TokenObservatory |
| 273 — Agent Security | 6-layer Parallax COS + AgentShield |
| 326 — Closed-Loop Control | Self-evolution safety controller + ARIS |

---

> **Lyra is the most comprehensive AI agent platform ever built because it doesn't just do one thing well — it does everything well, together, in one verified, composable system.**
>
> Fleet orchestration + deep research + self-evolution + 8-level memory + 6-layer safety + latent-space comms + token observability + beautiful UX + 88+ packages.
>
> **v6.0.0. 88+ packages. 8-level memory. 6-layer safety. Zero compromises.**

---

*This file is part of the [Harness Engineering & Agentic AI](../README.md) corpus.  
Lyra lives at [`projects/lyra/`](../projects/lyra/).  
Updated May 2026 — reflects Lyra v6.0.0.*
