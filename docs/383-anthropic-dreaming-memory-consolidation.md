# Anthropic "Dreaming" & Memory Consolidation — Deep Research

> **Source:** Anthropic "Dreaming" (Code w/ Claude, May 2026) + Memory Files (May 2026) + Conway platform  
> **Related:** LightMem "sleep-time update" (ICLR 2026) | MetaClaw opportunistic fine-tuning (2603.17187)  
> **Lyra Workstream:** §4.24 Memory Consolidation + §4.2 Memory Architecture

---

## Anthropic "Dreaming" (May 2026)

### What It Is

Anthropic introduced "Dreaming" for Claude Managed Agents — an idle-time memory consolidation process explicitly modeled on **human REM sleep**:

> During idle time between work sessions, agents asynchronously review up to 100 past conversations and their memory stores, then generate a fresh, reorganized memory bank.

### How It Works

```
┌─────────────────────────────────────────────────────────┐
│                 Dreaming Consolidation Loop              │
│                                                          │
│  Agent completes work session                           │
│       │                                                  │
│       ▼                                                  │
│  ┌─────────────────────────────────────────┐            │
│  │  Idle-time background process starts     │            │
│  │  (triggered by inactivity or schedule)   │            │
│  └─────────────────────────────────────────┘            │
│       │                                                  │
│       ▼                                                  │
│  ┌─────────────────────────────────────────┐            │
│  │  Review: Read past N conversations       │            │
│  │  + current memory stores                 │            │
│  └─────────────────────────────────────────┘            │
│       │                                                  │
│       ▼                                                  │
│  ┌─────────────────────────────────────────┐            │
│  │  Reorganize:                             │            │
│  │  • Merge duplicate memories              │            │
│  │  • Replace outdated entries              │            │
│  │  • Resolve contradictions                │            │
│  │  • Surface cross-session patterns        │            │
│  │  • Strengthen frequently-used memories   │            │
│  │  • Decay/archive never-used memories     │            │
│  └─────────────────────────────────────────┘            │
│       │                                                  │
│       ▼                                                  │
│  ┌─────────────────────────────────────────┐            │
│  │  Output: NEW memory bank                 │            │
│  │  (NEVER modifies original — reviewable)  │            │
│  └─────────────────────────────────────────┘            │
│       │                                                  │
│       ▼                                                  │
│  User reviews → accepts or edits → new bank active      │
└─────────────────────────────────────────────────────────┘
```

### Key Design Decisions

1. **Never modifies original:** The dream output is a NEW memory bank. User reviews before accepting. This is the trust boundary — the agent proposes, the human disposes.

2. **Surfaces the invisible:** Cross-session patterns no single agent could see because each only saw its own conversation. Dreaming aggregates across sessions.

3. **Configurable:** User controls frequency (after every session, nightly, weekly) and can watch the process stream live.

4. **Real results:** Legal AI company **Harvey** saw ~6× task completion improvement. Lunar landing drone demo: safety score 67%→100% after Dreaming distilled a "Commander's Playbook" from millions of conversation tokens.

---

## Anthropic Memory Files (May 2026)

### The Problem

Classic Memory mode uses a single rolling summary that compresses all learned user info into one blob. It **overflows** — old/important details get pushed out by new trivia.

### The Solution

**Memory Files:** File-system-based memory organized by topic/project/context.

| Aspect | Classic Memory | Memory Files |
|--------|---------------|--------------|
| Structure | Single rolling summary | Multiple organized files by topic |
| Retrieval | Dump everything into context | Selective read of relevant files only |
| User control | Opaque blob | Wiki-like — browse, edit, delete individual files |
| Overflow risk | High (old pushed out by new) | Low (each file is scoped) |
| Cross-session | One merged blob | Context-aware selective loading |

### What Lyra Should Adopt

Lyra's memory architecture (§4.2) should use Memory Files as the **user-facing memory layer**:
- `~/.lyra/memory/projects/<project>/` — project-specific knowledge
- `~/.lyra/memory/user/` — user preferences, patterns, goals
- `~/.lyra/memory/skills/` — learned skill improvements
- `~/.lyra/memory/research/` — research findings across sessions
- Each file is markdown with frontmatter (tags, last_updated, confidence, source)
- Selective loading: only files matching current context are injected

---

## Conway — The Always-On Agent Platform

Anthropic's **Conway** platform (leaked March 2026, 512K lines of Claude Code source) ties it together:

```
┌─────────────────────────────────────────────────────────┐
│              Conway: Memory → Reflection → Action        │
│                                                          │
│  Memory Files (storage)                                 │
│  • Organized knowledge by topic/project                 │
│  • Selectively loaded per context                       │
│  • User-editable                                       │
│       │                                                  │
│       ▼                                                  │
│  Dreams (maintenance)                                   │
│  • Idle-time consolidation                              │
│  • Dedup, reorganize, strengthen                        │
│  • Surface cross-session patterns                       │
│       │                                                  │
│       ▼                                                  │
│  Runtime (action)                                       │
│  • 24/7 background operation                            │
│  • Listens for external events (webhooks)               │
│  • Triggers tasks proactively                           │
│  • Controls browsers, runs Claude Code                  │
│  • Survives terminal close, sleep, restart              │
└─────────────────────────────────────────────────────────┘
```

---

## Related: LightMem Bio-Inspired Consolidation (ICLR 2026)

### Architecture
```
Sensory Memory → Short-Term Memory → Long-Term Memory
     (raw)         (recent, detailed)   (consolidated, compressed)
                        │
                        ▼
               "Sleep-Time Update"
               • Consolidate STM → LTM
               • Discard noise
               • Strengthen patterns
               • 105× token reduction
               • 309× fewer API calls
```

### What Lyra Should Adopt
- **3-tier memory:** Raw observations (sensory) → Recent turns (STM, detailed) → Consolidated knowledge (LTM, compressed)
- **Automatic STM→LTM promotion:** After each session, consolidate short-term into long-term
- **Forgetting policy:** CraniMem-style gated forgetting for LTM entries unused after N days

---

## Combined Lyra Memory Consolidation Architecture (§4.24)

```
┌─────────────────────────────────────────────────────────┐
│           Lyra Memory Lifecycle                           │
│                                                           │
│  1. During Session:                                      │
│     • Sensory Memory: raw tool outputs, file contents    │
│     • Working Memory: last N turns verbatim              │
│     • Episodic Memory: LLM-generated summaries every ~5  │
│       messages (decisions, goals, key findings)          │
│                                                           │
│  2. Session End:                                         │
│     • Auto-save session summary to Memory Files          │
│     • Tagged by project, topic, date, importance         │
│                                                           │
│  3. Idle Time ("Dreaming"):                              │
│     • Review past N session summaries                    │
│     • Merge duplicates across sessions                   │
│     • Resolve contradictions                             │
│     • Surface cross-session patterns                     │
│     • Decay unused memories (CraniMem gating)            │
│     • Produce reorganized Memory Files proposal          │
│     • User reviews → accepts or edits                    │
│                                                           │
│  4. New Session:                                         │
│     • Selective load: only Memory Files matching context │
│     • Inject as system reminders (not full dump)         │
│     • Track which memories were useful (reinforcement)   │
└─────────────────────────────────────────────────────────┘
```

## Implementation Priority

1. **Phase 1:** Memory Files (file-system-based, topic-organized, wiki-like)
2. **Phase 2:** Session auto-save → Memory Files on session end
3. **Phase 3:** "Dreaming" consolidation during idle (dedup, reorganize, pattern-surface)
4. **Phase 4:** 3-tier memory (sensory→STM→LTM) with LightMem-style bio-inspired consolidation
5. **Phase 5:** Conway-like always-on runtime (webhooks, proactive triggers, 24/7 operation)
