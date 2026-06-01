# ICLR 2026 MemAgent Workshop — Synthesis for Lyra Memory Architecture

> **Workshop:** [ICLR 2026 Workshop on Memory for LLM-Based Agentic Systems](https://openreview.net/group?id=ICLR.cc/2026/Workshop/MemAgent)  
> **Lyra Workstream:** §4.2 Memory Architecture (primary source)

---

## Workshop Overview

The ICLR 2026 MemAgent Workshop represents the current SOTA in agent memory research. This synthesis extracts the key architectural patterns and maps them to Lyra's memory design.

---

## Key Papers & Lyra Mappings

### Breakthrough Tier (Must-Adopt)

#### MemAgent — RL-Trained Memory Read/Write (ByteDance/Tsinghua AIR)
- **Paper:** [openreview.net/forum?id=k5nIOvYGCL](https://openreview.net/forum?id=k5nIOvYGCL) (ICLR 2026 Oral)
- **Key finding:** Train an agent's memory policy end-to-end via RL. Agent reads text in segments, selectively overwrites fixed-length memory, answers from memory alone. Trained on 8K context → extrapolates to **3.5M tokens** with <5% loss, >95% on 512K NIAH.
- **Lyra adoption:** Train Lyra's memory compaction policy via RL, not heuristics. The agent learns WHEN to write, WHAT to keep, and WHAT to discard.

#### MemGAS — Multi-Granularity Memory (USTC/Huawei/CityU HK)
- **Key finding:** Memory should index at multiple granularities: session-level, turn-level, summary-level, keyword-level. GMM clustering groups related memories; entropy routing selects optimal granularity; PPR graph retrieval finds relevant nodes.
- **Result:** F1 20.38 on LongMemEval-s, **38.4% over HippoRAG 2**.
- **Lyra adoption:** Lyra's memory index should store entries at multiple granularities, not just chunk-level. The retrieval router selects granularity based on query type.

#### MemGen — Generative Latent Memory
- **Code:** [github.com/bingreeky/MemGen](https://github.com/bingreeky/MemGen)
- **Key finding:** Memory tokens woven directly into the inference stream as latent vectors — no external database, no retrieval step. Memory Trigger decides when to recall; Memory Weaver synthesizes compact latent sequences from past experience.
- **Lyra adoption:** Explore hybrid: traditional vector DB for long-term storage + MemGen-style generative memory for working context. This could dramatically reduce retrieval overhead.

#### CraniMem — Neurocognitive Active Forgetting
- **Key finding:** Memory should actively FORGET, not just accumulate. Gated bounded multi-stage architecture: sensory buffer → short-term store → long-term store with consolidation and decay.
- **Result:** Noise drop 11% vs vanilla RAG, 16% vs Mem0.
- **Lyra adoption:** Every memory write should be gated (A-MAC 5-factor admission). Every memory entry should have a decay schedule. Active forgetting is a feature, not a bug.

---

### High-Impact Tier (Should-Adopt)

#### LightMem — Bio-Inspired Efficiency (ZJU/NUS/NJU)
- **Key finding:** Sensory memory → short-term memory → long-term memory with "sleep-time update." Consolidation during idle achieves **105× token reduction** and **309× fewer API calls**.
- **Lyra adoption:** 3-tier memory architecture. Automatic STM→LTM promotion during idle. Matches Anthropic's "Dreaming" pattern.

#### A-MAC — Adaptive Memory Admission Control (Workday)
- **Key finding:** Not all observations should become memories. 5-factor admission gate: future utility, confidence, novelty, recency, type. LoCoMo F1 0.583, −31% latency.
- **Lyra adoption:** Admission control on every memory write. Score each candidate observation; only admit if it passes threshold. This prevents memory bloat.

#### REMem — Episodic Memory Reasoning
- **Key finding:** Memory isn't just for recall — it's for REASONING. Hybrid memory graph (offline indexing) + agent retriever (online reasoning). +13.4% reasoning improvement vs Mem0/HippoRAG 2.
- **Lyra adoption:** Lyra's memory retrieval should return not just facts but reasoning-relevant episodic context. "When did I last encounter a similar problem and how did I solve it?"

#### MemMachine — Ground-Truth-Preserving Memory
- **Paper:** [arxiv.org/abs/2604.04853](https://arxiv.org/abs/2604.04853)
- **Key finding:** 3-layer fusion: short-term + long-term episodic + profile memory. LongMemEvalS 93.0% accuracy. ~80% fewer input tokens vs Mem0.
- **Lyra adoption:** Profile memory layer for user-specific personalization. Separate from project memory (codebase knowledge) and episodic memory (session history).

---

### Noteworthy Tier (Reference)

| Paper | Key Idea | Lyra Note |
|-------|---------|-----------|
| Memory Transplants (UCSD) | Memory architecture vs content transfer across domains | Architecture transfer is system-dependent; weaker models gain more |
| A-MEM Zettelkasten (Rutgers) | Dynamically linked evolving memory notes | Note-linking pattern for Lyra's Memory Files |
| Cost-Sensitive Store Routing (Gaikwad) | Route queries to cheapest sufficient memory store | Router-memory integration (§4.5 + §4.2) |
| LP-RAG Link Prediction | Graph RAG as inductive link prediction | Alternative retrieval for knowledge graph memory |
| MemGrad Textual Gradients (TCS) | Turn batched feedback into memory + prompt updates | Gradient-free memory optimization |
| Localized Compression (KAIST) | Compress within modular memory units | Reduce retrieval-update interference |
| Field-Theoretic Memory (Mitra) | Memory as continuous fields governed by PDEs | Novel paradigm; monitor for maturity |

---

## Proposed Lyra Memory Architecture (Synthesized)

```
┌─────────────────────────────────────────────────────────┐
│           Lyra Multi-Layer Memory Architecture            │
│           (Synthesized from ICLR 2026 Workshop)           │
│                                                           │
│  LAYER 0: Sensory Buffer (raw, transient)                │
│  • Raw tool outputs, file contents, API responses        │
│  • Cleared after each turn                               │
│  • Not persisted                                        │
│                                                           │
│  LAYER 1: Working Memory (verbatim, recent)              │
│  • Last N message pairs retained verbatim                │
│  • ~10-20 turns, model-dependent                         │
│  • Reference: OpenDev dual-memory pattern                │
│                                                           │
│  LAYER 2: Episodic Memory (summarized, session)          │
│  • LLM-generated summaries every ~5 messages             │
│  • Decisions, goals, key findings, errors                │
│  • Regenerated on compaction (Anthropic cookbook)        │
│  • Reference: REMem episodic reasoning pattern           │
│                                                           │
│  LAYER 3: Short-Term Memory (structured, recent sessions)│
│  • Multi-granularity indexing (MemGAS pattern):          │
│    - Session-level: "Built auth system in project X"     │
│    - Turn-level: "Fixed bug Y in file Z"                │
│    - Summary-level: "Key insight: use pattern P for Q"  │
│    - Keyword-level: ["auth", "JWT", "middleware"]       │
│  • GMM clustering + entropy routing                     │
│  • PPR graph retrieval                                  │
│  • Auto-promoted from Episodic on session end            │
│  • Stored in Memory Files (topic/project organized)     │
│                                                           │
│  LAYER 4: Long-Term Memory (consolidated, cross-session) │
│  • Consolidated during "Dreaming" idle time              │
│  • Merged duplicates, resolved contradictions            │
│  • Surfaced cross-session patterns                      │
│  • 5-factor admission control (A-MAC):                  │
│    future_utility × confidence × novelty ×              │
│    recency × type → admit/deny                          │
│  • Active forgetting (CraniMem): decay unused entries    │
│  • LightMem-style "sleep-time update"                   │
│  • Stored in Memory Files (reviewable, editable)        │
│                                                           │
│  LAYER 5: Profile Memory (user-specific, persistent)     │
│  • User preferences, patterns, goals (MemMachine)       │
│  • Long-term: evolves slowly, rarely decays             │
│  • Separate from project/episodic memory                │
│                                                           │
│  LAYER 6: Generative Memory (inference-integrated)       │
│  • MemGen-style latent memory tokens                    │
│  • Memory Trigger: when to recall                       │
│  • Memory Weaver: synthesize compact latent sequences   │
│  • Experimental: monitor MemGen maturity                │
│                                                           │
│  RETRIEVAL STRATEGY (per query):                         │
│  • Cost-Sensitive Store Routing: pick cheapest store     │
│    sufficient for query type                             │
│  • 1. Check Working Memory (free)                        │
│  • 2. Check Episodic Memory (cheap)                      │
│  • 3. Check Short-Term Memory (moderate)                 │
│  • 4. Check Long-Term Memory (expensive)                 │
│  • 5. Check Profile Memory (rarely needed)               │
│  • 6. Fall back to Generative Memory (experimental)      │
│                                                           │
│  WRITE STRATEGY (per observation):                       │
│  • A-MAC 5-factor gate → admit/deny                     │
│  • If admit: write to Episodic Memory                   │
│  • On session end: promote Episodic → Short-Term        │
│  • On "Dreaming": consolidate Short-Term → Long-Term    │
│  • Decay schedule: unused after N days → archive/delete │
│                                                           │
│  RL OPTIMIZATION:                                        │
│  • MemAgent-style: train read/write policy via RL        │
│  • MemGrad-style: textual gradients from batched feedback│
│  • Optimize: what to write, when to compact, what to     │
│    retrieve, when to forget                             │
└─────────────────────────────────────────────────────────┘
```

## Implementation Roadmap

### Phase 1: Foundation (aligned with current §4.2)
- [x] Episodic Memory (session summaries)
- [x] Working Memory (recent turns verbatim)
- [ ] Memory Files (file-system-based, topic-organized, wiki-like)
- [ ] Multi-granularity indexing (MemGAS: session/turn/summary/keyword)

### Phase 2: Consolidation (§4.24)
- [ ] Automatic Episodic → Short-Term promotion on session end
- [ ] "Dreaming" idle-time consolidation (dedup, reorganize, pattern-surface)
- [ ] A-MAC 5-factor admission control on writes

### Phase 3: Intelligence
- [ ] CraniMem active forgetting with decay schedules
- [ ] Cost-Sensitive Store Routing (cheapest sufficient store per query)
- [ ] Profile Memory layer (user preferences, patterns)

### Phase 4: Optimization
- [ ] MemAgent-style RL for memory read/write policy
- [ ] MemGrad-style textual gradients from feedback
- [ ] LightMem-style 3-tier consolidation (STM→LTM with sleep-time update)

### Phase 5: Frontier (monitor maturity)
- [ ] MemGen generative latent memory
- [ ] Field-Theoretic Memory (PDE-based)
