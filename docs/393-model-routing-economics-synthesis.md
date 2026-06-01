# §3.14 + §3.22 Synthesis: Model Routing & Cost Economics — Deep Research

> **Master Prompt Sections:** §3.14 Model Routing + §3.22 Cost/Latency Economics  
> **Lyra Workstreams:** §4.5 Intelligent Model Router + §4.21 Performance Economics  
> **Covered:** RouteLLM (2406.18665), Hybrid LLM/BEST-Route (2506.22716), FrugalGPT (2305.05176), Knowledge Access Beats Model Size (2603.23013), Bitter Lesson of Diffusion LMs (2601.12979), Cost-Augmented MCTS (2505.14656), Speculative Decoding (2211.17192), Prompt Caching

---

# Part A: Model Routing (§3.14)

## 1. RouteLLM — Reference Routing Framework
**Paper:** [arxiv.org/abs/2406.18665](https://arxiv.org/abs/2406.18665) | **Code:** [github.com/lm-sys/RouteLLM](https://github.com/lm-sys/RouteLLM) | LMSYS/Berkeley

### Core Idea
Route each query to the cheapest model that can handle it well:
- **Router model:** Trained to predict which model will succeed on a given query
- **Cost-quality trade-off:** User specifies budget; router optimizes quality within budget
- **Multiple strategies:** Similarity-based, learned router, cascade, matrix factorization

### Lyra Adoption
- **Base routing infrastructure:** Use RouteLLM patterns for Lyra's router
- **Extend to Lyra-specific task types:** Coding, research, planning, review → different routing strategies
- **Per-provider routing profiles:** Claude routing strategy ≠ DeepSeek routing strategy

---

## 2. Hybrid LLM / BEST-Route — Difficulty-Aware Routing
**Paper:** [arxiv.org/abs/2506.22716](https://arxiv.org/abs/2506.22716) | **Code:** [github.com/microsoft/best-route-llm](https://github.com/microsoft/best-route-llm) | Microsoft, ICML 2025

### Core Innovation
Route not just by model but by **#samples by difficulty**:
- Easy queries → small model, 1 sample
- Medium queries → medium model, few samples
- Hard queries → large model, many samples (best-of-N)

### Lyra Adoption
- **Difficulty estimation:** Before routing, estimate task difficulty
- **Sample budget per difficulty:** Easy→1, Medium→3, Hard→5-10
- **Cost-aware difficulty threshold:** Adjust thresholds based on budget

---

## 3. FrugalGPT — Seminal Cost-Optimization Cascade
**Paper:** [arxiv.org/abs/2305.05176](https://arxiv.org/abs/2305.05176) | Stanford

### Core Idea
LLM cascade: try cheapest model first → if confidence low → try next tier → repeat. Most queries solved at cheapest tier.

### Lyra Adoption
- **Default: cheapest-first cascade** for all non-critical tasks
- **Confidence gate:** If cheap model's confidence < threshold, escalate to next tier
- **Cost savings:** 50-90% on routine tasks vs always using largest model

---

## 4. Knowledge Access Beats Model Size (⭐ Key Router-Memory Bridge)
**Paper:** [arxiv.org/abs/2603.23013](https://arxiv.org/abs/2603.23013) | 2026

### Core Finding
**Memory lets a cheap small model answer repeat queries while the expensive model handles only the first time.** Compound strategy: memory + routing = massive cost savings.

### Lyra Adoption
- **Memory-aware routing:** Before routing to expensive model, check memory for similar past queries
- **Cache hit → cheap model:** If a similar query was solved before, let cheap model use cached solution
- **Cache miss → expensive model:** First-time query goes to strong model; result cached for next time
- **Bridge §4.2 Memory ↔ §4.5 Router:** Memory informs routing decisions

---

## 5. Bitter Lesson of Diffusion LMs — Negative Result (Router Guidance)
**Paper:** [arxiv.org/abs/2601.12979](https://arxiv.org/abs/2601.12979) | SEU/Alibaba/NTU, Jan 2026

### Core Warning
Diffusion LLMs (LLaDA, Dream) CANNOT handle agentic tasks:
- Can't branch under temporal feedback in embodied tasks
- Can't hold strict JSON schemas under diffusion noise in tool-calling
- Fail on Agentboard and BFCL benchmarks

### Lyra Adoption
- **Router blocklist:** NEVER route agentic/tool tasks to diffusion LLMs
- **Capability map per provider:** Track which model types can handle which task types
- **Auto-detect:** If model shows diffusion-like behavior (non-deterministic tool calls), flag

---

# Part B: Cost & Latency Economics (§3.22)

## 6. Cost-Augmented MCTS — Budget-Aware Search
**Paper:** [arxiv.org/abs/2505.14656](https://arxiv.org/abs/2505.14656)

### Core Idea
MCTS where each node expansion has a cost. The search algorithm optimizes for **value per token**, not just value. Stops expanding when marginal value < marginal cost.

### Lyra Adoption
- **Budget-aware planning (§4.20):** Planner considers token cost of each sub-task
- **Cost-value threshold:** Don't expand a search branch if expected value < cost
- **Workflow budget caps:** Each workflow has a token budget; agents must request allocation

---

## 7. Speculative Decoding — Latency Optimization
**Paper:** [arxiv.org/abs/2211.17192](https://arxiv.org/abs/2211.17192) | Leviathan et al., ICML 2023

### Core Idea
Small draft model generates tokens quickly → large model verifies in parallel. 2-3× speedup with no quality loss.

### Lyra Adoption
- **Provider-level optimization:** Use if provider supports speculative decoding API
- **Latency-critical paths:** Voice mode, interactive mode
- **Not Lyra-level:** This is a provider optimization, not something Lyra implements directly

---

## 8. Prompt Caching / KV-Cache Reuse

### Pattern
Reuse KV-cache prefixes across turns and agents working on the same codebase. If Agent A and Agent B both read `main.py`, cache the KV representation — second read is near-free.

### Lyra Adoption
- **Cross-agent cache sharing:** Agents in the same swarm share KV-cache prefixes
- **System prompt caching:** Lyra's system prompt is identical across agents → cache once
- **Codebase caching:** Files read by multiple agents → cache KV representation
- **Savings:** 50-90% token reduction on cached reads

---

## 9. Amdahl's Law for Agents

### Principle
Maximum speedup from parallel agents is limited by the **sequential fraction** of the task. If 20% of a task is inherently sequential (planning, synthesis), maximum parallel speedup is 5× regardless of how many agents you add.

### Lyra Adoption
- **Parallelism budget per task type:** Estimate sequential fraction → cap concurrency
- **Don't over-parallelize:** Adding more agents beyond the Amdahl limit wastes tokens
- **Task decomposition analysis:** Identify which sub-tasks can truly be parallelized

---

## Synthesis: Lyra Router + Economics Architecture

```
┌──────────────────────────────────────────────────────────────┐
│           Lyra Model Router (§4.5 + §4.21)                    │
│                                                               │
│  ROUTING STRATEGY (per query):                                │
│                                                               │
│  1. Check Memory (Knowledge Access Beats Model Size)          │
│     → Similar query solved before?                            │
│     → YES: route to cheap model + cached solution             │
│     → NO: continue to step 2                                  │
│                                                               │
│  2. Estimate Difficulty (Hybrid LLM / BEST-Route)            │
│     → Easy → cheap model, 1 sample                            │
│     → Medium → medium model, 3 samples                        │
│     → Hard → best model, 5-10 samples                         │
│                                                               │
│  3. Cascade (FrugalGPT)                                       │
│     → Try cheapest first                                      │
│     → Confidence < threshold? → escalate to next tier         │
│     → Continue until confidence OK or max tier reached        │
│                                                               │
│  4. Route (RouteLLM)                                          │
│     → Task-specific routing profile:                          │
│       • Coding → Claude/DeepSeek-Coder                        │
│       • Research → Claude/DeepSeek-Pro (reasoning)           │
│       • Planning → Claude/DeepSeek-Pro (reasoning)           │
│       • Review → Claude/DeepSeek-fast (cheap)                │
│       • Summarization → cheapest available                    │
│       • Monitoring/Status → cheapest available (Haiku)       │
│                                                               │
│  COST CONTROLS:                                               │
│  • Per-workflow token budget cap                              │
│  • Budget-aware MCTS: expand only if value > cost             │
│  • Amdahl limit: cap concurrency at sequential fraction       │
│  • KV-cache sharing across swarm agents                       │
│  • Tool output lazy loading (MCP code-exec pattern)          │
│                                                               │
│  BLOCKLIST:                                                   │
│  • NEVER route agentic/tool tasks to diffusion LLMs           │
│  • NEVER route safety-critical tasks to smallest tier         │
│  • NEVER route without checking memory first                  │
│                                                               │
│  PROVIDER ABSTRACTION LAYER:                                  │
│  • Normalize message format per provider                      │
│  • Normalize tool-call schema per provider                    │
│  • Normalize streaming per provider                           │
│  • Normalize token accounting per provider                    │
│  • Capability map per provider (tools? JSON? vision? context?)│
│  • Fallback chain: provider A fails → provider B              │
└──────────────────────────────────────────────────────────────┘
```

## Implementation Priority

| Priority | Component | Effort | Impact |
|----------|-----------|--------|--------|
| **P0** | Provider abstraction layer | High | Foundation |
| **P0** | Cheapest-first cascade (FrugalGPT pattern) | Medium | High cost savings |
| **P0** | Router blocklist (no diffusion LLMs for agentic) | Low | Prevents failures |
| **P1** | Memory-aware routing (Knowledge Access paper) | Medium | High cost savings |
| **P1** | Difficulty estimation + sample budget | Medium | Quality/cost balance |
| **P1** | KV-cache sharing across swarm | High | High cost savings |
| **P2** | Budget-aware MCTS | High | Medium |
| **P2** | Amdahl concurrency caps | Low | Prevents waste |
| **P2** | Per-workflow token budgeting | Medium | Cost control |
