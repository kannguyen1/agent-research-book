# §3.17 Synthesis: Memory & Context Systems — Deep Research

> **Master Prompt Section:** §3.17 | **Lyra Workstreams:** §4.2 Memory Architecture + §4.3 Context Optimization  
> **Papers/Repos Covered:** Mem0 (2504.19413), Letta/MemGPT, Zep/Graphiti, ACON (2510.00615), AnnaAgent (2506.00551), MemAgent (ICLR 2026 Oral), DAVIS (2410.09252), MSI-Agent (2409.16686), Field-Theoretic Memory (2602.21220), COMPASS (2510.08790), ExtAgents (2505.21471), CFGM (2508.15305), Memory Survey (2603.07670)

---

## 1. Mem0 — Scalable Cross-Session Memory Layer
**Paper:** [arxiv.org/abs/2504.19413](https://arxiv.org/abs/2504.19413) | **Code:** [github.com/mem0ai/mem0](https://github.com/mem0ai/mem0)

### Core Idea
A production-grade, API-first memory layer for AI agents. Provides:
- **Cross-session persistence:** Memory survives session resets
- **Automatic memory extraction:** LLM extracts structured memories from conversations
- **Vector search retrieval:** Semantic similarity over stored memories
- **Conflict resolution:** Dedup and update when new info contradicts old

### Architecture
```
User Message → Memory Extraction (LLM) → Vector Embedding → Store (Vector DB)
                                                              │
User Query → Vector Search → Memory Retrieval → Inject into Context
```

### Limitations (Why Lyra Needs More)
- **Flat structure:** No hierarchy, no multi-granularity, no categorization
- **No active forgetting:** Everything is kept; noise accumulates
- **No consolidation:** Memories never get reorganized across sessions
- **Single retrieval strategy:** Vector similarity only; no graph, no keyword, no hybrid

### Lyra Adoption
- **Use Mem0 as the base layer** (proven, scalable, API-first)
- **Add Lyra-specific layers on top:** Multi-granularity (MemGAS), active forgetting (CraniMem), consolidation (Dreaming), graph retrieval (PPR)
- **Don't reinvent the storage layer** — Mem0 handles the DB; Lyra adds the intelligence

---

## 2. Letta / MemGPT — LLM-as-OS Self-Editing Memory
**Paper/Code:** [github.com/letta-ai/letta](https://github.com/letta-ai/letta) | Berkeley

### Core Idea
Treat the LLM's context window as an **operating system's virtual memory**:
- **Paging:** Move memories between context window (RAM) and external storage (disk)
- **Self-editing:** The LLM decides what to keep, what to evict, what to retrieve
- **Interrupt handlers:** System events (context full, memory not found) trigger LLM re-evaluation

### Architecture
```
┌─────────────────────────────────────────────┐
│         Letta / MemGPT Architecture          │
│                                               │
│  Context Window (Virtual RAM)                 │
│  ┌─────────────────────────────────────┐     │
│  │ System Prompt + Active Memory +     │     │
│  │ Conversation History + Working      │     │
│  └─────────────────────────────────────┘     │
│         │ Page Fault (memory miss)            │
│         ▼                                     │
│  External Storage (Virtual Disk)              │
│  ┌─────────────────────────────────────┐     │
│  │ Archived Conversations              │     │
│  │ Long-term Memory Store              │     │
│  │ Recall Storage (searchable)         │     │
│  └─────────────────────────────────────┘     │
│                                               │
│  Memory Manager (LLM function calls):         │
│  • core_memory_append / replace              │
│  • archival_memory_insert / search           │
│  • recall_memory_search                      │
└─────────────────────────────────────────────┘
```

### Key Design Pattern
The LLM manages its own memory via function calls — it's not a separate system. Memory management is part of the agent's reasoning loop.

### Lyra Adoption
- **LLM-driven memory management:** Lyra's agent should call `memory.write()`, `memory.search()`, `memory.forget()` as tools, not rely on an external system
- **Paging pattern:** When context fills, the agent decides what to page out to external storage
- **Recall storage:** Separate store for "things I might need to look up" vs "things I need in context"

---

## 3. Zep / Graphiti — Temporal Knowledge Graph Memory
**Code:** [github.com/getzep/graphiti](https://github.com/getzep/graphiti)

### Core Idea
Memory as a **temporal knowledge graph**:
- **Entities + Relationships** extracted from conversations
- **Temporal edges:** When was this fact learned? When did it change?
- **Graph query:** "What did the user say about X in the last 2 weeks?"
- **Episode synthesis:** Group related facts into coherent episodes

### Architecture
```
Conversation → Entity/Relation Extraction (LLM) → Knowledge Graph
                                                        │
                                                        ├─ Entities (User, Project, Tool, Bug)
                                                        ├─ Relations (works_on, prefers, fixed, broke)
                                                        ├─ Temporal edges (learned_at: timestamp)
                                                        └─ Episodes (grouped by topic/time)
```

### Lyra Adoption
- **Graph memory for structured knowledge:** Projects, preferences, tools, patterns → all as entities with relationships
- **Temporal queries:** "What was my workflow for X 2 weeks ago?" → graph traversal with time filter
- **Complementary to vector memory:** Vector for semantic similarity; graph for structured relationships
- **Episode synthesis:** Group conversation turns into named episodes for easier recall

---

## 4. ACON — Adaptive Agent Context Compression
**Paper:** [arxiv.org/abs/2510.00615](https://arxiv.org/abs/2510.00615)

### Core Idea
Adaptive context compression that cuts memory usage by **26-54%** by learning WHAT to compress and WHEN.

### Key Insight
Not all context is equally compressible. Some turns must be verbatim (code edits, error messages); others can be heavily summarized (exploratory conversation, debugging dead ends).

### Compression Strategy
```
For each message in history:
  if is_critical(message):       # code edits, decisions, errors
    keep verbatim
  elif is_structural(message):   # planning, architecture discussion
    summarize (keep key points)
  else:                           # exploration, dead ends
    heavily compress or drop
```

### Lyra Adoption
- **Criticality classifier:** Train a small model to classify which messages must be kept verbatim
- **Tiered compression:** Verbatim → Summary → Drop based on criticality score
- **Integration with ACC:** Add criticality awareness to Lyra's adaptive context compaction

---

## 5. AnnaAgent — Multi-Session Tertiary Memory
**Paper:** [arxiv.org/abs/2506.00551](https://arxiv.org/abs/2506.00551) | Wang et al., 2025

### Core Idea
Three-tier memory integrating short-term + long-term across MULTIPLE sessions:
1. **Short-term:** Current session, recent turns, working state
2. **Long-term:** Cross-session knowledge, user preferences, learned patterns
3. **Tertiary:** Meta-knowledge about the memory system itself (what's stored, what's stale, retrieval strategies)

### Key Innovation: Tertiary Memory
The agent knows what it knows. It can answer: "Have I encountered this before? Where is it stored? Is it still fresh?"

### Lyra Adoption
- **Memory self-awareness:** Lyra should know what's in its memory without searching
- **Tertiary index:** Lightweight index of all memory stores — fast lookup before expensive retrieval
- **Staleness tracking:** "This memory is 3 months old and hasn't been used — it may be stale"

---

## 6. DAVIS — Knowledge-Graph-Powered Inner Monologue
**Paper:** [arxiv.org/abs/2410.09252](https://arxiv.org/abs/2410.09252) | Pham Dinh et al., 2024

### Core Idea
Scientific/lab planning agent with a **KG-powered inner monologue** for structured reasoning:
- Knowledge graph tracks entities, procedures, and constraints
- Inner monologue reasons over the KG before each action
- KG is updated after each observation

### Lyra Adoption
- **KG as reasoning substrate, not just retrieval:** Use the knowledge graph during planning (what are the constraints? what tools are available? what's the current state?)
- **Inner monologue pattern:** Before each agent action, reason over the KG + current observation → decide next step

---

## 7. MSI-Agent — Multi-Scale Insight Memory
**Paper:** [arxiv.org/abs/2409.16686](https://arxiv.org/abs/2409.16686) | Fu et al., 2024

### Core Idea
Three-stage long-term memory pipeline:
1. **Experience Selector:** Which past experiences are relevant?
2. **Insight Generator:** Extract reusable insights from selected experiences
3. **Insight Selector:** Which insights apply to the current task?

### Key Innovation
Not just "what happened" — "what did I LEARN from what happened?" Insights are higher-level than raw experiences.

### Lyra Adoption
- **Insight extraction:** After every session, extract insights (not just summaries)
- **Insight retrieval:** When starting a new task, retrieve relevant insights from past sessions
- **Insight decay:** Insights that are never reused eventually decay (CraniMem pattern)

---

## 8. Field-Theoretic Memory for AI Agents (⭐ Novel Paradigm)
**Paper:** [arxiv.org/abs/2602.21220](https://arxiv.org/abs/2602.21220) | Mitra, Jan 2026

### Core Idea
Memory as **continuous FIELDS governed by PDEs**, not discrete database entries:
- Memories **diffuse** through semantic space (related concepts become connected)
- Memories **decay thermodynamically** by importance (important = slow decay, trivial = fast decay)
- Memories **couple across agents** in multi-agent settings (shared field)

### Results
- +116% F1 on multi-session reasoning (LongMemEval)
- Open code available

### Why This Is Different
Every other memory system is discrete: store chunk → embed → retrieve by similarity. Field-theoretic memory is continuous: memories are a FIELD over semantic space. Query is evaluating the field at a point. Related memories naturally cluster. Forgetting is natural field decay.

### Lyra Adoption
- **Monitor maturity:** Too novel/experimental for immediate adoption
- **Potential breakthrough:** If field-theoretic memory matures, it could replace vector DBs entirely
- **Concept borrow now:** The ideas of diffusion (related memories connect) and thermodynamic decay (importance-weighted forgetting) can be approximated in a discrete system

---

## 9. COMPASS — Hierarchical Context Management
**Paper:** [arxiv.org/abs/2510.08790](https://arxiv.org/abs/2510.08790) | Wan et al., Oct 2025

### Core Idea
Three-role framework separating concerns:
1. **Main Agent:** Tactical execution — what to do right now
2. **Meta-Thinker:** Strategic oversight — issues interventions when Main Agent drifts
3. **Context Manager:** Keeps concise progress briefs — prevents context bloat

### Results
Names context management as the **long-horizon bottleneck** for agent systems.

### Lyra Adoption
- **Separation of concerns:** Don't make the executing agent also manage context — separate Context Manager role
- **Meta-Thinker for long tasks:** Periodic check "are we still on track? should we adjust strategy?"
- **Progress briefs:** Compressed summaries injected at decision points, not full history

---

## 10. ExtAgents — Beyond Context Window via Multi-Agent Distribution
**Paper:** [arxiv.org/abs/2505.21471](https://arxiv.org/abs/2505.21471) | Liu et al., Mid-2025

### Core Idea
Scale external knowledge integration BEYOND the context window by distributing massive input across multiple agents. Each agent processes a portion; results are synthesized. No long-context training needed.

### Results
Ships ∞Bench+ multi-hop QA + long survey generation benchmarks.

### Lyra Adoption
- **Document fan-out:** When researching a large corpus, distribute documents across agents instead of trying to fit everything in one context
- **Synthesizer agent:** Collects + synthesizes findings from distributed readers
- **Alternative to long-context:** Cheaper than paying for 1M+ token context windows

---

## 11. CFGM — Coarse-to-Fine Grounded Memory
**Paper:** [arxiv.org/abs/2508.15305](https://arxiv.org/abs/2508.15305) | Yang et al., 2025

### Core Idea
Multi-granularity memory retrieval: coarse (session-level themes) → fine (specific turn details). Grounded with the LLM for flexible planning.

### Lyra Adoption
- **Query-dependent granularity:** "What did I work on last week?" → coarse; "What was the exact error in file X?" → fine
- **Hierarchical retrieval:** Coarse filter first (fast, cheap) → fine filter second (expensive, precise)

---

## 12. Memory for Autonomous LLM Agents — Survey (Anchor Paper)
**Paper:** [arxiv.org/abs/2603.07670](https://arxiv.org/abs/2603.07670) | 2026

### Key Contributions
- **Decomposition of agent memory:** Mechanisms, trade-offs, evaluation
- **Taxonomy:** Short-term, long-term, episodic, semantic, procedural, working
- **Evaluation framework:** How to measure memory quality (not just retrieval accuracy)
- **Emerging frontiers:** Field-theoretic, generative, RL-trained, consolidation-based

### Lyra Adoption
- **Use as the framework document** for Lyra's memory architecture
- **Evaluate Lyra's memory against the survey's framework** — what mechanisms do we have? What's missing?
- **Track emerging frontiers** — survey identifies what's next

---

## Synthesis: Lyra Memory Architecture (Extended)

```
┌──────────────────────────────────────────────────────────────┐
│        Lyra Memory Architecture (§4.2 + §4.3 + §4.24)        │
│        (Synthesized from §3.17 + §3.4 + §3.9)                │
│                                                               │
│  STORAGE BACKENDS:                                            │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ Mem0 (vector DB) ← base layer, proven, scalable      │    │
│  │ Zep/Graphiti (knowledge graph) ← structured relations │    │
│  │ Letta/MemGPT (paging) ← context-as-virtual-memory     │    │
│  │ Memory Files (filesystem) ← user-facing, wiki-like    │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  MEMORY LAYERS:                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ Layer 0: Sensory Buffer (raw tool outputs, transient) │    │
│  │ Layer 1: Working Memory (recent N turns verbatim)     │    │
│  │ Layer 2: Episodic Memory (session summaries, ~5 msg)  │    │
│  │ Layer 3: Short-Term Memory (multi-granularity index)  │    │
│  │ Layer 4: Long-Term Memory (consolidated, cross-sess)  │    │
│  │ Layer 5: Profile Memory (user-specific, persistent)   │    │
│  │ Layer 6: Generative Memory (experimental, MemGen)     │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  INTELLIGENCE LAYER:                                          │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ Tertiary Index (AnnaAgent): "what do I know?"         │    │
│  │ Insight Extraction (MSI-Agent): "what did I learn?"   │    │
│  │ Criticality Classifier (ACON): keep/drop/compress?    │    │
│  │ Admission Control (A-MAC): should this be stored?     │    │
│  │ Active Forgetting (CraniMem): decay unused entries    │    │
│  │ Consolidation (Dreaming): reorganize during idle      │    │
│  │ KG Inner Monologue (DAVIS): reason over KG before act │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  CONTEXT MANAGEMENT:                                          │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ Adaptive Compaction (ACC): 5-level threshold          │    │
│  │ COMPASS: Meta-Thinker + Context Manager               │    │
│  │ ExtAgents: distribute beyond context window           │    │
│  │ ACON: criticality-aware compression                   │    │
│  │ CFGM: coarse-to-fine retrieval                        │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  FRONTIER (monitor maturity):                                 │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ Field-Theoretic Memory (2602.21220): PDE-governed     │    │
│  │ MemGen: generative latent memory tokens               │    │
│  │ MemAgent RL: train memory policy end-to-end           │    │
│  └──────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

## Implementation Priority

| Priority | Component | Source | Effort | Impact |
|----------|-----------|--------|--------|--------|
| **P0** | Mem0 base layer | Mem0 | Low | Foundation |
| **P0** | Tertiary index (self-awareness) | AnnaAgent | Low | High |
| **P0** | Criticality-aware compression | ACON | Medium | High |
| **P1** | Knowledge graph memory | Zep/Graphiti | Medium | High |
| **P1** | Insight extraction pipeline | MSI-Agent | Medium | High |
| **P1** | COMPASS Meta-Thinker + Context Manager | COMPASS | Medium | High |
| **P1** | LLM-driven memory management (Letta pattern) | Letta/MemGPT | Medium | High |
| **P2** | Coarse-to-fine retrieval | CFGM | Low | Medium |
| **P2** | ExtAgents document fan-out | ExtAgents | Medium | Medium |
| **P2** | KG inner monologue (DAVIS) | DAVIS | Medium | Medium |
| **P3** | Field-theoretic memory | 2602.21220 | Very High | Monitor |
