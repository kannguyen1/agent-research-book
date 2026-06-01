# Building AI Coding Agents for the Terminal (OpenDev) — Deep Analysis

> **Paper:** [arxiv.org/abs/2603.05344](https://arxiv.org/abs/2603.05344) | **Date:** March 2026  
> **Authors:** OpenDev Team | **Lyra Workstreams:** §4.1 UI/UX + §4.3 Context + §4.6 Tools + §4.17 Safety

---

## Executive Summary

This is the **definitive terminal-agent architecture reference paper of 2026**. It describes the design and lessons from building OpenDev, a terminal-native AI coding agent. The paper captures the emerging consensus on how to build compound AI systems for the terminal — directly applicable to Lyra's architecture. Every design decision is explained with rationale, trade-offs, and failure modes.

---

## 1. 5-Role Compound AI System

The paper argues that **one monolithic LLM is insufficient** — a compound system of specialized models outperforms any single model:

| Role | Model Tier | Purpose | Key Constraint |
|------|-----------|---------|---------------|
| **Action Model** | Strongest available | Primary execution, full tool access | Needs largest context, most tools |
| **Thinking Model** | Strong (reasoning) | Extended deliberation without tool distraction | NO tool schemas in context |
| **Critique Model** | Medium-strong | Self-evaluation, Reflexion-style review | Independent of action model |
| **Vision Model** | Specialized | Screenshots, multimodal input | Only invoked when needed |
| **Compact Model** | Cheapest available | Summarization during context compaction | Speed > quality |

### Key Insight: Thinking and Action Are Separate API Calls

The **thinking phase is given NO tool schemas** — forcing deep deliberation without the pressure of available actions. The thinking trace is then injected into the action phase as a system reminder. At highest depth, a critique model evaluates the thinking output before action proceeds.

### Lyra Adoption
- **§4.5 Router** should support per-role model assignment (not just per-task)
- **Thinking-uncoupled-from-tools** is a concrete design pattern Lyra should adopt for complex reasoning
- **Critique model** as a separate, cheaper model that checks the main model's reasoning

---

## 2. Extended ReAct Loop (4 Phases per Turn)

```
┌──────────────────────────────────────────────────────┐
│           Extended ReAct Loop (OpenDev)               │
│                                                       │
│  Turn N:                                               │
│  1. Automatic Context Compaction (if threshold hit)   │
│  2. Optional Thinking Phase (no tools in schema)      │
│  3. Optional Self-Critique Phase (critique model)     │
│  4. Action Phase (full tools, thinking trace injected)│
│       ↓                                                │
│  5. Observe (tool results)                            │
│       ↓                                                │
│  Turn N+1 (repeat)                                    │
└──────────────────────────────────────────────────────┘
```

### Lyra Adoption
- Lyra's agent loop should separate thinking, critique, and action phases
- Thinking phase: strong reasoning model, no tools, 30s timeout
- Critique phase: cheap model checks if thinking is coherent
- Action phase: thinking trace injected as system reminder

---

## 3. Adaptive Context Compaction (5 Graduated Levels)

| Threshold | Strategy | Action |
|-----------|----------|--------|
| **70%** | Warning | Log: "Context filling up" |
| **80%** | Observation Masking | Hide verbose tool outputs from context |
| **85%** | Fast Pruning | Remove low-signal turns (exploratory dead ends) |
| **90%** | Aggressive Masking | Keep only decisions + key findings |
| **99%** | Full LLM Compaction | Distill everything into structured summary |

**Result:** ~54% reduction in peak context; sessions extend from 15-20 turns to 30-40 turns.

### Critical Design Detail: Progressive, Not Binary
Compaction isn't on/off — it's progressive. Each level activates at a specific threshold, buying incremental headroom. The agent never hits a hard wall.

### Lyra Adoption
- Implement 5-level ACC as Lyra's default context management
- Per-provider thresholds (DeepSeek 128K starts compacting earlier than Claude 200K)
- Observation masking: tool outputs >N tokens get replaced with `[output truncated: N tokens]`
- LLM compaction prompt: "Distill the conversation into decisions made, key findings, current state, and next steps."

---

## 4. Dual-Memory Architecture

```
Episodic Memory (LLM-generated, ~every 5 messages)
├── Decisions made
├── Goals and sub-goals
├── Key findings
└── Errors and learnings

Working Memory (verbatim, last N message pairs)
├── Recent tool calls + outputs
├── Recent reasoning traces
└── Current task state
```

### Key Insight
Episodic memory is **regenerated on compaction** — it's not append-only. When the context compacts, the episodic summary is rewritten from scratch, incorporating the latest turns. This prevents staleness.

### Lyra Adoption
- Dual memory as default: Episodic (summaries, injected as system reminders) + Working (verbatim recent turns)
- Episodic regeneration on compaction — rewrite, don't append
- Working memory size: configurable per provider (larger for long-context models)

---

## 5. Event-Driven System Reminders (24 Named Reminders in 6 Categories)

The paper identifies **attention decay** as a critical failure mode in long-running agents: instructions in the system prompt lose salience over time as conversation history dominates. The fix: **event-driven reminders** injected using `role:user` (higher recency salience than `role:system`).

### 6 Categories
1. **Tool Usage:** "Prefer grep over find for exact symbol searches"
2. **Code Conventions:** "Use immutable patterns; never mutate in place"
3. **Git Workflow:** "Commit after each logical change with descriptive message"
4. **Error Recovery:** "If a command fails, read the error before retrying"
5. **Context Awareness:** "You are in project X, branch Y, working on feature Z"
6. **Safety:** "Never delete files without explicit user confirmation"

### Why `role:user`?
LLMs attend more to recent messages and user messages. A `role:system` reminder at position 5K is nearly invisible by turn 50. A `role:user` reminder injected at turn 49 has high salience.

### Lyra Adoption
- Define 24 Lyra-specific reminders across 6 categories
- Inject as `role:user` right before decision points
- Trigger on events: before file writes, before git commits, on error, on task switch
- Track which reminders are most effective (correlate with outcome quality)

---

## 6. 5-Layer Safety Architecture

| Layer | Mechanism | What It Prevents |
|-------|-----------|-----------------|
| **1. Prompt-Level** | Security policies, git conventions, read-before-edit | Accidental violations |
| **2. Schema-Level** | Tool gating: unsafe tools ABSENT from schema | Deliberate tool misuse |
| **3. Runtime Approval** | Manual/Semi-Auto/Auto, persistent permissions, doom-loop detection | Unauthorized actions |
| **4. Tool-Level** | DANGEROUS_PATTERNS blocklist, stale-read detection | Catastrophic commands |
| **5. Lifecycle Hooks** | External scripts that hard-block, mutate args, observe events | Bypass of layers 1-4 |

### The Schema-Gating Insight (Most Important)
> "Schema gating is fundamentally more robust than runtime permission checks — when a tool is absent from the agent's schema, the model cannot reason about invoking it, argue for exceptions, or probe for bypass conditions."

### Lyra Adoption
- **Layer 2 (Schema Gating) for Plan Mode:** Write tools completely absent from schema
- **Layer 4 (Tool-Level):** DANGEROUS_PATTERNS = [`rm -rf /`, `curl | bash`, `fork()`, `:(){ :|:& };:`]
- **Layer 5 (Hooks):** PostToolUse hooks validate tool outputs before agent sees them

---

## 7. Skills System (Progressive Disclosure)

```
Agent initially sees:
  [SKILL] code-review: Review code for bugs, style, and security
  [SKILL] debug: Debug build failures, test failures, and runtime errors
  [SKILL] research: Deep research using web search and document analysis
  (only names + descriptions — minimal tokens)

Agent selects skill → loads full SKILL.md:
  # code-review
  ## Instructions
  (detailed markdown with step-by-step process)

Skill references external files:
  → loads only when task reaches that step
```

### Key Insight: 3-Tier Progressive Disclosure
1. **Tier 1:** Names + 1-line descriptions (always in context, ~50 tokens each)
2. **Tier 2:** Full SKILL.md body (loaded on selection, ~500-2000 tokens)
3. **Tier 3:** Referenced files (loaded when task reaches relevant step)

### Lyra Adoption
- Already planned in §4.4 — this paper validates the progressive disclosure design
- 3-tier loading is the right granularity
- Per-provider trigger strategy: Claude auto-triggers well; DeepSeek needs keyword matching fallback

---

## 8. Model-Agnostic by Construction

Every component (action model, thinking model, critique model, etc.) is independently configurable and provider-swappable. The system doesn't depend on any provider-specific behavior.

### Key Design Principles
1. **Separation of concerns:** Each component independently replaceable
2. **Progressive degradation:** System functions as components become unavailable
3. **Transparency over magic:** Every action observable and overridable
4. **Context as budget:** Treat context window as finite resource
5. **Safety through architecture:** Dangerous capabilities structurally impossible

### Lyra Adoption
- These 5 principles should be Lyra's architectural north star
- Provider abstraction layer (§4.5) enables per-component model selection
- Progressive degradation: if critique model unavailable, skip critique phase (don't fail)

---

## 9. Implementation Priority for Lyra

| Priority | Component | Effort | Rationale |
|----------|-----------|--------|-----------|
| **P0** | 5-level Adaptive Context Compaction | Medium | Single highest-impact reliability improvement |
| **P0** | Schema gating for Plan mode (Layer 2) | Low | Safety-critical, cheap to implement |
| **P0** | Thinking/Action phase separation | Low | Quality improvement for complex tasks |
| **P1** | Dual memory (Episodic + Working) | Medium | Foundation for §4.2 memory architecture |
| **P1** | Event-driven system reminders (24 total) | Medium | Counter attention decay in long sessions |
| **P1** | DANGEROUS_PATTERNS blocklist (Layer 4) | Low | Catastrophic failure prevention |
| **P2** | 5-role compound AI system | High | Requires multi-model configuration |
| **P2** | 3-tier progressive skill disclosure | Medium | Already planned in §4.4 |
| **P3** | Full 5-layer safety architecture | Very High | Phased rollout alongside §4.17 |
