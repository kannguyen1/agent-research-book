# 358 — Agent Memory Architecture at Scale: The 8-Level Cognitive Stack

**One-line definition.** Agent memory architecture at scale is the discipline of designing multi-tier memory systems that mirror human cognition — short-term, working, long-term, procedural, meta, collective, and eternal — consolidated through a Dream-like process of nightly reflection, because an agent that forgets everything between sessions is an agent that never grows up.

**Why this chapter exists.** Lyra's memory subsystem is the most architecturally sophisticated component of the platform: 8 levels from transient STM to permanent Eternal Memory, a Dream 4-phase consolidation cycle (Orient→Gather→Consolidate→Prune) modeled on human sleep, Ebbinghaus forgetting curves that govern retention, ADD-only extraction that prevents knowledge overwrite, and a hybrid BM25+Vector+RRF retrieval pipeline. This chapter deconstructs that architecture for the Principal who needs to build memory that scales.

---

## 1. Why Flat Memory Fails

### 1.1 The Amnesia Problem

```
THREE KINDS OF AGENT AMNESIA:

1. SESSION AMNESIA
   ├── Agent starts fresh every conversation.
   ├── "What's the project's build system?" → Asked 47 times across 12 users.
   ├── Each session: re-discover, re-explain, re-learn.
   └── Cost: Wasted tokens, frustrated users, slow ramp-up.

2. CONTEXT AMNESIA
   ├── Agent's context window fills up. Old turns are compacted (summarized).
   ├── Compaction loses detail. "The bug is in auth.py" → "There was a bug."
   ├── 50 turns later: agent can't remember WHICH file had the bug.
   └── Cost: Repeated debugging, wrong fixes, circular investigations.

3. GROWTH AMNESIA
   ├── Agent ships a successful task. Learns a new pattern.
   ├── Next session: pattern is gone. Didn't persist.
   ├── Each session: re-learn the same patterns from scratch.
   └── Cost: No compounding improvement. The agent is as good in month 12 as month 1.

THE MEMORY THESIS:
  Context is not memory. Context is what the agent can see right now.
  Memory is what persists across sessions, across tasks, across agents.
  You need both — and they must be architected differently.
```

### 1.2 The 8-Level Memory Hierarchy

```
┌──────────────────────────────────────────────────────────────────────┐
│              LYRA 8-LEVEL COGNITIVE MEMORY STACK                       │
│                                                                       │
│  LEVEL 0: SHORT-TERM MEMORY (STM)                                    │
│  ├── Storage: deque, last 10 turns                                    │
│  ├── Lifetime: Current conversation only                              │
│  ├── Access: Immediate, no retrieval needed                           │
│  └── Purpose: "What just happened?" Conversation coherence.           │
│                                                                       │
│  LEVEL 1: WORKING MEMORY (WM)                                        │
│  ├── Storage: Episodic buffer, ~2K tokens                             │
│  ├── Lifetime: Current task                                           │
│  ├── Access: Sequential scan                                          │
│  └── Purpose: "What am I doing right now?" Task state.                │
│                                                                       │
│  LEVEL 2: LONG-TERM MEMORY (LTM)                                     │
│  ├── Storage: Semantic, JSON indexed, hybrid BM25+Vector retrieval    │
│  ├── Lifetime: Across sessions (days to months)                       │
│  ├── Access: Hybrid search (keyword + semantic + RRF fusion)          │
│  └── Purpose: "What have I learned?" Facts, preferences, patterns.    │
│                                                                       │
│  LEVEL 3: PROCEDURAL MEMORY                                           │
│  ├── Storage: Skills library (SKILL.md files, tool configurations)     │
│  ├── Lifetime: Permanent (until explicitly retired)                    │
│  ├── Access: Trigger-based (150+ keyword/regex triggers)               │
│  └── Purpose: "How do I do X?" Reusable capabilities.                 │
│                                                                       │
│  LEVEL 4: META MEMORY                                                │
│  ├── Storage: Learning traces (what worked, what didn't, why)          │
│  ├── Lifetime: Permanent (compounds over time)                         │
│  ├── Access: Linked to source tasks and decisions                      │
│  └── Purpose: "How did I learn this?" Self-improvement fuel.           │
│                                                                       │
│  LEVEL 5: COLLECTIVE MEMORY                                           │
│  ├── Storage: Fleet knowledge (shared across all agents)               │
│  ├── Lifetime: Permanent (organizational knowledge)                    │
│  ├── Access: Gossip protocol, shared indices, federated queries        │
│  └── Purpose: "What does the team know?" Cross-agent intelligence.     │
│                                                                       │
│  LEVEL 6: ETERNAL MEMORY                                             │
│  ├── Storage: Cross-session, cross-project, cross-lifetime             │
│  ├── Lifetime: Indefinite (Ebbinghaus-governed retention)              │
│  ├── Access: Decay-aware retrieval (less-used knowledge fades)         │
│  └── Purpose: "What should never be forgotten?" Core identity.         │
│                                                                       │
│  LEVEL 7: MEMORY CONSOLIDATOR (Dream)                                 │
│  ├── NOT a storage tier. The process that moves knowledge between tiers.│
│  ├── Runtime: Nightly (or on session-end trigger)                      │
│  ├── Process: Orient → Gather → Consolidate → Prune                    │
│  └── Purpose: "What's worth keeping?" Knowledge lifecycle management.  │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. The Dream Consolidation Cycle

### 2.1 Why "Dream"?

```
WHY MODEL MEMORY ON HUMAN SLEEP:

  Humans don't store every experience. During sleep, the brain:
  ├── Replays important experiences (hippocampal replay)
  ├── Consolidates them into long-term memory (neocortical transfer)
  ├── Prunes irrelevant details (synaptic downscaling)
  └── Extracts patterns across experiences (generalization)

  An agent's "day" is a session. Its "sleep" is the consolidation
  cycle that runs between sessions. The same principles apply:
  ├── Replay: Review the session's key moments
  ├── Consolidate: Extract durable knowledge from transient experience
  ├── Prune: Discard noise. "The user's npm version" is worth keeping.
  │   "The user asked about the weather once" is not.
  └── Generalize: "This is the 3rd time a bug was in middleware/auth.
      Pattern: auth middleware has high defect density."
```

### 2.2 The 4-Phase Dream Cycle

```python
class DreamConsolidator:
    """4-phase memory consolidation modeled on human sleep architecture.
    
    Lyra implementation: lyra_memory/dream_consolidator.py
    """
    
    def consolidate(self, session_id: str) -> dict:
        """Run the full Dream cycle on a completed session."""
        
        # PHASE 1: ORIENT
        session = self._orient(session_id)
        # Load the full session transcript. Classify every interaction:
        # - DECISION: "We chose PostgreSQL over MongoDB" → Long-term
        # - CORRECTION: "Actually, use pnpm, not npm" → Long-term (high value)
        # - FACT: "The prod DB is in us-east-1" → Long-term
        # - EPHEMERAL: "What's the weather?" → Prune
        # - ERROR_PATTERN: "3rd auth middleware bug this month" → Meta
        
        # PHASE 2: GATHER
        candidates = self._gather(session)
        # Collect all existing memories that relate to this session.
        # "We already know the user prefers TypeScript. Is there new
        #  information that updates or contradicts existing knowledge?"
        # This is where ADD-only extraction prevents overwrite:
        # new facts append to, rather than replace, existing knowledge.
        
        # PHASE 3: CONSOLIDATE
        consolidated = self._consolidate(candidates)
        # Merge new knowledge with existing:
        # - UPDATE: Existing fact with new evidence → strengthen confidence
        # - APPEND: New fact in known category → add to LTM
        # - CONTRADICT: New fact contradicts old → flag for resolution
        # - ELEVATE: Pattern seen 3+ times → promote from episodic to semantic
        # - GENERALIZE: "Auth bugs cluster in middleware" → Meta memory
        
        # PHASE 4: PRUNE
        pruned = self._prune(consolidated)
        # Apply Ebbinghaus forgetting curve:
        # - Memories not accessed in 7 days: confidence decays 20%
        # - Memories not accessed in 30 days: confidence decays 50%
        # - Memories not accessed in 90 days: archive (keep but don't retrieve)
        # - Memories explicitly marked as "never forget": exempt from pruning
        # - Corrections and contradictions: never prune (high signal)
        
        return {
            "session": session_id,
            "extracted": len(candidates),
            "consolidated": len(consolidated),
            "pruned": len(pruned),
            "new_patterns": self._count_patterns(consolidated),
        }
```

### 2.3 The Ebbinghaus Retention Model

```python
class EbbinghausRetention:
    """Forgetting curve governing memory retention.
    
    Based on Ebbinghaus's experimental finding:
    R = e^(-t/S) where:
    - R = retention (0-1)
    - t = time since last access
    - S = memory strength (higher = slower forgetting)
    
    Lyra implementation: lyra_memory/forgetting.py
    """
    
    def __init__(self):
        # Strength tiers affect decay rate
        self.strength_tiers = {
            "correction": 365,      # User corrections: very slow decay
            "preference": 180,      # User preferences: slow decay
            "decision": 90,         # Architectural decisions: moderate decay
            "pattern": 60,          # Discovered patterns: moderate decay
            "tool_config": 45,      # Tool configurations: can become stale
            "fact": 30,             # General facts: moderate-fast decay
            "ephemeral": 7,         # Transient info: fast decay
        }
    
    def retention(self, memory: dict, days_since_access: int) -> float:
        """Calculate current retention score. Below threshold → prune."""
        strength = self.strength_tiers.get(memory["type"], 30)
        
        # Ebbinghaus formula: R = e^(-t/S)
        import math
        retention = math.exp(-days_since_access / strength)
        
        # Boost for frequently accessed memories
        access_boost = min(0.3, memory.get("access_count", 0) * 0.05)
        
        return min(1.0, retention + access_boost)
    
    def should_retain(self, memory: dict) -> bool:
        """Decide whether to keep or prune this memory."""
        days = self._days_since_last_access(memory)
        R = self.retention(memory, days)
        
        # Never prune these
        if memory.get("pinned"):
            return True
        
        # Corrections and safety-related: high retention bar
        if memory["type"] in ("correction", "safety_rule"):
            return R > 0.1  # Keep almost everything
        
        # Regular memories: standard threshold
        return R > 0.3
```

---

## 3. Retrieval Architecture

### 3.1 Hybrid BM25 + Vector + RRF Fusion

```python
class HybridRetriever:
    """Multi-strategy retrieval with reciprocal rank fusion.
    
    Lyra implementation: lyra_memory/hybrid_retriever.py
    
    THE PROBLEM:
      - Keyword search (BM25): Great for exact matches ("pnpm-lock.yaml"),
        terrible for semantic matches ("the lock file for the JS package manager").
      - Vector search: Great for semantic matches, terrible for exact
        identifiers, version numbers, file paths.
      - Neither alone is sufficient for agent memory retrieval.
    
    THE SOLUTION:
      Run both. Fuse the results with Reciprocal Rank Fusion (RRF).
      The fusion naturally boosts items that rank high in BOTH systems.
    """
    
    def retrieve(self, query: str, top_k: int = 10) -> list[Memory]:
        # Parallel retrieval (both run simultaneously)
        bm25_results = self.bm25.search(query, k=top_k * 2)
        vector_results = self.vector.search(query, k=top_k * 2)
        
        # Reciprocal Rank Fusion
        # score(doc) = Σ 1/(k + rank_i(doc)) for each ranker i
        fused = self._rrf_fuse(
            [bm25_results, vector_results],
            k=60,  # RRF constant (standard value)
        )
        
        # Re-rank with cross-encoder for final precision
        reranked = self._cross_encoder_rerank(query, fused[:top_k * 2])
        
        return reranked[:top_k]
    
    def _rrf_fuse(self, result_lists: list[list], k: int = 60) -> list:
        """Reciprocal Rank Fusion across multiple ranked lists."""
        scores = {}
        
        for results in result_lists:
            for rank, (doc_id, _) in enumerate(results):
                rrf_score = 1.0 / (k + rank + 1)
                scores[doc_id] = scores.get(doc_id, 0) + rrf_score
        
        return sorted(scores.items(), key=lambda x: x[1], reverse=True)
```

### 3.2 Progressive Disclosure in Retrieval

```
PROGRESSIVE DISCLOSURE (L0 → L1 → L2 → L3):

  Don't load all memories at session start. Load them on demand,
  in increasing detail, as the agent needs them.

  L0: MEMORY INDEX (always loaded, ~200 tokens)
  ├── "You have 847 memories across 12 categories."
  ├── Top 10 most accessed this week.
  ├── Recent corrections: 3 (read them first)
  └── Purpose: Give the agent a table of contents.

  L1: MEMORY SUMMARIES (loaded on category match, ~500 tokens each)
  ├── "Project setup: pnpm, TypeScript strict, Jest for tests."
  ├── "Database: PostgreSQL 16 in us-east-1, connection string in .env."
  └── Purpose: Quick context without full detail.

  L2: FULL MEMORY (loaded on relevant task, ~2K tokens each)
  ├── Complete memory entry with source, confidence, access history.
  ├── Linked memories: "See also: migration-guide.md, schema.sql."
  └── Purpose: Deep context when the agent is actively working in a domain.

  L3: MEMORY GRAPH (loaded on complex reasoning, variable tokens)
  ├── Full knowledge graph traversal: related facts, patterns, decisions.
  ├── Temporal view: "How has this knowledge evolved over time?"
  └── Purpose: Strategic reasoning across multiple knowledge domains.

  RESULT:
  ├── Session start cost: ~200 tokens (index only)
  ├── Domain switch cost: ~500 tokens (category summary)
  ├── Deep work cost: ~2K tokens (full memory for active domain)
  └── vs. loading everything: 50K+ tokens per session (wasteful)
```

---

## 4. ADD-Only Extraction: Preventing Knowledge Overwrite

```
THE OVERWRITE PROBLEM:

  Traditional memory update: "Replace old fact with new fact."
  
  Session 1: "The user prefers TypeScript." → Store: {lang: "typescript"}
  Session 5: User tries Rust for one project. → Store: {lang: "rust"}
  Session 6: "Why does it think I prefer Rust? I used it once."
  
  Problem: Old knowledge was overwritten by a single observation.

ADD-ONLY EXTRACTION (Lyra: lyra_memory/extractor.py):

  Instead of replacing, ALWAYS append with evidence:
  
  Memory ID: mem-0042
  Category: user_preference.language
  Observations:
    - {value: "typescript", confidence: 0.95, source: "sessions 1,2,3,4,6,7,8", first_seen: "2026-01-15"}
    - {value: "rust", confidence: 0.30, source: "session 5", first_seen: "2026-02-03"}
  Resolved: typescript (confidence-weighted majority)
  
  Now when the agent checks language preference:
  ├── "The user prefers TypeScript (observed in 7 sessions, last: yesterday)."
  ├── "They experimented with Rust in February (1 session)."
  └── This is a much richer, more accurate picture.
  
  ADD-ONLY RULES:
  ├── New observations ALWAYS append. Never replace.
  ├── Contradictions are stored, not resolved automatically.
  │   "User said pnpm in session 3, npm in session 7. Flagged for clarification."
  ├── Confidence decays with time (unconfirmed preferences get stale).
  ├── Confidence strengthens with repetition (same observation → higher weight).
  └── Explicit corrections ("Actually, I use yarn now") → set confidence=1.0 for
      the correction, but KEEP the history for context.
```

---

## 5. Systems to Build

1. **Dream Consolidation Pipeline** — A nightly job (or session-end trigger) that runs the 4-phase Dream cycle: Orient (classify every interaction), Gather (collect related memories), Consolidate (merge, elevate, generalize), Prune (apply Ebbinghaus forgetting curves). Outputs a consolidation report: what was learned, what was strengthened, what was forgotten.

2. **Hybrid Memory Retrieval Service** — BM25 + Vector + RRF fusion retrieval with progressive disclosure (L0 index → L1 summaries → L2 full → L3 graph). Cross-encoder re-ranking for precision. Integrated with the skill registry for unified tool+memory retrieval.

3. **Memory Health Dashboard** — Visualizes the memory stack: total memories per level, retention curves, consolidation activity, retrieval hit rates. Identifies stale or contradictory memories. Shows the "memory ROI": how often are stored memories actually retrieved and used?

4. **Memory Graph Explorer** — A knowledge graph visualization of the entire memory system. Shows connections between facts, decisions, patterns, and skills. Temporal view: how has knowledge evolved? What's trending? What's decaying?

---

## References

- Lyra SOUL.md — Operating Principle 10 (Memory as First-Class Citizen), Dream 4-phase consolidation
- Lyra ARCHITECTURE.md — Memory System: 8-Level + Dream, hybrid BM25+vector retrieval
- [Mem0](https://github.com/mem0ai/mem0) — 91.6 LoCoMo, 93.4 LongMemEval
- [A-Mem (ICLR 2026)](https://openreview.net/forum?id=FiM0M8gcct) — Agentic Zettelkasten, 93.6% token reduction
- [Ebbinghaus Forgetting Curve](https://en.wikipedia.org/wiki/Forgetting_curve) — The cognitive science foundation
- Chapter 009: Memory Files — durable cross-session knowledge
- Chapter 181: Mem0 Deep Dive — production memory implementation
- Chapter 313: Memory Research 2026: Master Synthesis
