# 371 — Agent Context Optimization: NGC, DACS & Slipstream Compaction

## The Context Window Is the Scarce Resource

Every autonomous agent lives and dies by its context window. A 200K-token window sounds infinite — until you realize a single production debugging session generates 40+ tool outputs, each 2,000-8,000 tokens, and the agent's conversation history grows unboundedly. The context window fills. The agent forgets why it started. Quality degrades. Cost compounds — because every token in the context window is billed on every subsequent API call.

Context optimization is not a feature. It is the **economic and reliability foundation** of autonomous agents. Without it, agents cannot run longer than ~30 minutes before either exhausting their budget or losing coherence. With it, agents can run for 8+ hours, maintain task focus, and keep per-turn costs flat.

This chapter deconstructs Lyra's multi-layered context optimization architecture across four packages and 35+ source files: **NGC (Neural Garbage Collection)** for item-level eviction, **DACS (Dynamic Attentional Context Scoping)** for multi-agent context allocation, **Slipstream async compaction** for non-blocking transcript summarization, and a full **profiling + importance scoring** subsystem that decides *what* to keep and *when* to compact.

---

## 1. The Context Optimization Thesis

### 1.1 Why Context Optimization Is Architectural, Not Tactical

Context management sits at the intersection of three hard constraints:

| Constraint | Mechanism | Failure Mode |
|---|---|---|
| **Token budget** | Finite context window (200K tokens) | Truncation, lost task context |
| **Cost scaling** | O(n) per-turn cost where n = context length | $0.50+/turn on long sessions |
| **Attention dilution** | LLMs attend less reliably to middle-context tokens | "Lost in the middle" degradation |

The architectural insight: **you cannot solve context by buying a bigger window**. Claude's 200K-token window fills in ~50 turns of tool-heavy work. Gemini's 1M-token window fills in ~250 turns. Both fill eventually. The only sustainable solution is active context management — decide what to keep, what to compress, and what to evict, continuously, as the agent runs.

### 1.2 The Two-Level Compaction Model

Lyra separates compaction into two distinct operations because they have fundamentally different requirements:

**Item-level compaction** (`compact()` — structured context items): Operates on discrete, typed items (tool results, memory entries, knowledge blocks). Uses deterministic, rule-based strategies. Runs inline, sub-100ms. Never rewrites content — only selects, truncates, or summarizes.

**Transcript-level compaction** (`compact_messages()` — LLM conversation transcripts): Operates on unstructured conversation turns. Uses LLM-driven summarization ("summarize the conversation so far"). Runs asynchronously via the Slipstream pattern to avoid blocking agent operations. Returns both the summary AND the kept-raw turns for potential rollback.

The separation ensures that 80% of compaction operations (item-level) are cheap, fast, and deterministic, while the remaining 20% (transcript-level) get the full LLM treatment when truly needed.

---

## 2. NGC: Neural Garbage Collection

### 2.1 The Grow-Then-Evict Algorithm

NGC (Neural Garbage Collection) is Lyra's item-level compactor, implemented in `lyra-core/context/ngc.py`. It operates on `NGCItem` objects — frozen dataclasses wrapping any context item with a `must_keep` flag and a `usage_signal` score.

```python
@dataclass(frozen=True)
class NGCItem:
    key: str
    content: str
    token_count: int
    must_keep: bool = False          # anchor items — never evict
    usage_signal: float = 0.0        # caller-supplied relevance score
    created_at: float                # monotonic timestamp
```

The core algorithm: **keep N most recent + anchors, then greedy-fit by score**.

```
NGCCompactor.compact(items, token_budget):
    1. Sort items by created_at (newest first)
    2. Keep the N most recent items unconditionally (default N=3)
    3. Keep all anchor items (must_keep=True)
    4. For remaining items, sort by usage_signal (highest first)
    5. Greedy-add highest-scoring items until token_budget is exhausted
    6. Evict everything else
    7. Log every keep/evict decision to NGCOutcomeLogger (JSONL)
```

The "neural" in NGC refers to the **pluggable scorer**. The current default scorer uses the raw `usage_signal` field (set by the caller based on recency, relevance, dependency). The architecture anticipates a future neural scorer — a lightweight classifier trained on the JSONL outcome logs that predicts which items the agent will actually reference in subsequent turns.

### 2.2 NGC Design Decisions

**Why keep N most recent?** Recency is the single strongest predictor of future relevance in agent trajectories. The agent is most likely to reference the last 2-3 tool outputs or conversation turns. Keeping them unconditionally prevents the most common compaction failure mode: evicting information the agent needs right now.

**Why anchors?** Some items are irreplaceable: the user's original objective, safety rules, project conventions. These get `must_keep=True` and survive all compaction cycles.

**Why greedy-fit and not optimal?** The token-budgeted item selection problem is NP-hard (it's the 0/1 knapsack problem). Greedy by score-to-token ratio is the standard approximation and runs in O(n log n).

**Why log outcomes?** The `NGCOutcomeLogger` writes every decision + downstream agent behavior to `compactor-outcomes.jsonl`. This creates a supervised training signal: items that were kept AND subsequently referenced by the agent are positive examples; items that were evicted AND the agent later asked for them are negative examples. This dataset trains the future neural scorer.

### 2.3 The Gumbel Top-K Research (NGC v3)

The NGC concept originated from the 2026 Stanford paper "Neural Garbage Collection for LLM Inference" (arXiv:2604.18002). The paper's formulation goes beyond Lyra's current implementation:

**Gumbel top-K keep sets**: The keep/evict decision is inherently discrete and non-differentiable. The Gumbel-Softmax trick provides a continuous relaxation, enabling RL-based optimization of the compaction policy:

```
P(keep_i) = softmax((score_i + g_i) / τ)
```
where g_i ~ Gumbel(0,1) and τ is a temperature parameter annealed during training.

**Joint loss**: The policy is trained on a combined objective:
```
L = L_token (did we stay under budget?) + λ × L_mem (did evicted items get re-requested?)
```

**Replay masks**: During training, the model learns to generate binary masks over the KV cache, marking tokens for retention vs. eviction. This is more fine-grained than item-level eviction — it operates at the token level within the attention mechanism.

**Eviction-rate curriculum**: Training starts with a low eviction rate (10%), then gradually increases to target (50-70%) as the model learns. This prevents early training collapse where aggressive eviction destroys reasoning quality.

**Budget-aware interoception**: The model receives its current token budget utilization as an additional input, learning to modulate eviction aggressiveness based on how close it is to the limit.

The gap between the paper's token-level Gumbel top-K and Lyra's item-level greedy-fit represents a clear evolution path. Item-level is 95% of the value at 20% of the complexity.

---

## 3. DACS: Dynamic Attentional Context Scoping

### 3.1 The Multi-Agent Context Problem

When a lead agent orchestrates 4 specialists (PM, Architect, Engineer, QA), the naive approach sends the full context to every specialist. For a 50K-token context × 4 agents × 3 turns each = 600K tokens processed. Most of those tokens are irrelevant to any given specialist.

DACS (Dynamic Attentional Context Scoping) solves this by allocating context asymmetrically across agents based on their current role.

### 3.2 Two-Mode Architecture

```python
class DACSMode(Enum):
    REGISTRY = "registry"   # compressed summaries only (≤200 tokens per item)
    FOCUS = "focus"         # full, uncompressed context

@dataclass(frozen=True)
class DACSConfig:
    mode: DACSMode
    max_summary_tokens: int = 200    # per-item token cap in REGISTRY mode
    focus_agent_id: str | None = None

@dataclass(frozen=True)
class DACSState:
    agent_id: str
    current_mode: DACSMode
    context_token_count: int
    switched_at: float
```

In **REGISTRY mode**, every context item is compressed to a ≤200-token summary — just enough for the agent to know what exists without loading the full content. Think of it as a directory listing vs. opening every file.

In **FOCUS mode**, one agent receives the full, uncompressed context. All other agents automatically switch to REGISTRY mode.

The `DACSManager.set_focus(agent_id)` method transitions the specified agent to FOCUS and all others to REGISTRY. This is a **global state transition** — at any moment, exactly one agent (or zero) has the full picture.

### 3.3 When to Switch Focus

Focus transitions are triggered by the orchestrator based on the current workflow phase:

| Phase | Focus Agent | Rationale |
|---|---|---|
| Requirements gathering | PM agent | Needs full user context to write spec |
| Architecture design | Architect agent | Needs full system context to design |
| Implementation | Engineer agent | Needs full code context to implement |
| Code review | Reviewer agent | Needs diff + spec context to review |
| Testing | Test agent | Needs implementation + spec to write tests |

The DACS state history (`_state_history: list[DACSState]`) provides an audit trail of context allocation decisions. Combined with HIR (Chapter 366), this enables post-hoc analysis of whether context scoping decisions correlated with output quality.

### 3.4 Steering Accuracy

DACS achieves 90-98.4% steering accuracy — meaning the FOCUS agent receives the right context for its task 90-98.4% of the time. The remaining error comes from phase detection lag (the orchestrator hasn't yet realized the phase changed) and boundary cases where two agents genuinely need full context simultaneously.

---

## 4. Slipstream Async Compaction

### 4.1 The Problem with Synchronous Compaction

Traditional compaction blocks the agent: pause work → compact context → resume work. For LLM-driven transcript summarization, this pause can take 5-15 seconds while the summarization LLM runs. In a tight agent loop, that's 5-15 seconds of idle time per compaction cycle — adding up to minutes of latency over a long session.

### 4.2 The Slipstream Pattern

Slipstream compaction runs transcript summarization as a **concurrent background task** alongside agent operations. The agent continues working with the un-compacted context while a separate async task produces the compacted version. When the compacted version is ready, a **judge** evaluates its quality before the context is swapped.

```
Agent Loop (main thread)          Compaction (background thread)
─────────────────────────         ─────────────────────────────
Turn N: think → act → observe     
Turn N+1: think → act → observe   AsyncCompactor.compact_async()
Turn N+2: think → act → observe   CompactionJudge.evaluate()
                                  ↓
                                  Verdict: PASS → swap context
                                  Verdict: FAIL → discard, re-compact later
                                  Verdict: NEEDS_REVIEW → partial rollback (60/40 blend)
```

The expected benefits: **+8.8pp accuracy improvement** (because the judge catches bad compactions before they corrupt the agent's context) and **-39.7% latency** (because the agent never waits for compaction).

### 4.3 The Compaction Judge

The `CompactionJudge` evaluates compacted transcripts on four weighted criteria:

```python
@dataclass(frozen=True)
class JudgeCriteria:
    information_preservation: float = 0.35   # did we lose anything important?
    key_fact_retention: float = 0.35          # are decisions/constraints preserved?
    instruction_clarity: float = 0.20         # are the original instructions still clear?
    structure_preservation: float = 0.10      # is the conversation flow preserved?
```

The composite score determines the verdict:

| Score Range | Verdict | Action |
|---|---|---|
| ≥ 0.80 | PASS | Swap compacted context in |
| 0.64 – 0.79 | NEEDS_REVIEW | 60% compacted + 40% original blend |
| < 0.64 | FAIL | Discard compacted, re-compact later |

### 4.4 Partial Rollback

The `NEEDS_REVIEW` verdict triggers a **partial rollback** — a 60/40 blend of compacted and original content. This is a pragmatic compromise: the compaction caught *most* of the important information but the judge isn't confident enough for a full swap. The blend preserves critical raw context while still achieving token savings.

The `_partial_rollback()` method interleaves compacted summaries with original turns, prioritizing original turns that contain decisions, constraints, or explicit user instructions.

---

## 5. Compaction Decision-Making

### 5.1 The Slime-Mold-Inspired Decider

`CompactionDecider` in `lyra-context-optimizer` determines *when* to compact using a slime-mold-inspired exploration/exploitation balance:

```python
def should_compact(self, context_fill_ratio: float, 
                   time_since_last: float, 
                   current_phase: str,
                   message_count: int) -> bool:
    # Weighted exploitation score
    score = (
        context_fill_ratio * 0.50 +      # how full is the window?
        self._time_score(time_since_last) * 0.20 +  # been a while?
        self._phase_score(current_phase) * 0.15 +    # good time in workflow?
        self._recency_score(message_count) * 0.15     # enough new content?
    )
    
    # Exploration: 10% chance to compact regardless of score
    if random.random() < 0.10:
        return True
    
    return score >= 0.60
```

The exploration term (10% random compaction) prevents the system from getting stuck in a local optimum where it never compacts because the score never quite hits 0.60. The slime mold analogy: the organism alternates between exploiting known food sources and exploring randomly — the exploration discovers better opportunities that pure exploitation would miss.

### 5.2 Production-Grade Trigger: CompactionController

In `lyra-core`, the `CompactionController` uses simpler, more predictable triggers:

```python
@dataclass(frozen=True)
class CompactionDecision:
    should_compact: bool
    is_urgent: bool
    summarizer_model: str          # "fast" (haiku) or "smart" (sonnet)
    current_fill_pct: float
    reason: str

# Triggers:
# - Normal compaction at trigger_pct (default 60%)
# - Urgent compaction at ralph_pct (default 85%)
# - Summarizer selection via CompactRouter
```

The `CompactRouter` decides which model performs the summarization:
- **Cheap summarizer** (haiku-tier): Used when invariants are few (<6), relevance variance is low (<0.05), and window tokens are moderate (<4000)
- **Smart summarizer** (sonnet-tier): Used when any of those thresholds are exceeded

This is application of the **cost cascading** principle: don't pay for Opus to summarize a conversation that Haiku can handle just fine.

---

## 6. Compression Strategies

Lyra implements five distinct compression strategies, each optimized for a different content type.

### 6.1 Verbatim Pruning (5 Sub-Strategies)

`VerbatimPruner` in `lyra-context-optimizer` never rewrites content — it only removes. This is critical for code, configs, and structured data where rewriting would corrupt semantics.

| Strategy | Operation | Example |
|---|---|---|
| REMOVE_DUPLICATES | Detect near-duplicate lines via 5-shingle hashing | 3 identical stack traces → keep 1 |
| TRUNCATE_OUTPUTS | Head + tail preservation, middle truncation | 500-line log → first 50 + last 50 |
| COLLAPSE_WHITESPACE | Compress repeated blank lines, indent stripping | 200 lines with spacing → 140 lines |
| REMOVE_BOILERPLATE | Regex removal of known noise patterns | Progress bars, spinner chars, ANSI codes |
| EXTRACT_KEY_SECTIONS | Section header detection + content extraction | Full compile output → error sections only |

Code blocks are protected via **placeholder substitution**: before pruning, code blocks are replaced with `__CODE_BLOCK_0__` placeholders. Pruning runs on the remaining text. Placeholders are restored afterward. This prevents the pruner from corrupting code.

### 6.2 RTK-Style Input Compression

`InputCompressor` compresses tool outputs using 100+ command-specific patterns. Modeled after the RTK (Return-To-Kernel) compression approach, it knows the output format of common CLI commands:

```python
_COMMAND_PATTERNS = {
    "ls": {"mode": "filter", "keep": ["*.py", "*.md", "*.toml", "Dockerfile"]},
    "find": {"mode": "group_by_dir", "max_per_dir": 10},
    "git": {"mode": "smart_filter", "keep_patterns": ["diff", "status", "log --oneline"]},
    "pip": {"mode": "truncate", "keep_lines": 20},
    "docker": {"mode": "deduplicate_layers"},
    "kubectl": {"mode": "extract_status"},
    # ... 20+ command families
}
```

This achieves 60-90% reduction for tool outputs because it exploits the predictable structure of CLI output. A `pip install` output is 90% progress bars and download indicators — the compressor strips these and keeps only the installed package list.

### 6.3 Caveman-Style Output Compression

`OutputCompressor` applies linguistic compression to prose content. Named for its "caveman speak" approach:

1. **Remove filler words**: 150+ words/phrases to strip ("basically", "essentially", "it is worth noting that")
2. **Shorten sentences**: 10+ regex patterns (passive → active, clause reduction)
3. **Apply abbreviations**: 57 pairs (`"artificial intelligence" → "AI"`, `"context window" → "CW"`)
4. **Trim redundancies**: Repeated points, restatements, obvious implications

Technical content is protected via 10 regex patterns that identify code blocks, file paths, email addresses, URLs, and cryptographic hashes — these are never abbreviated or shortened.

Expected compression ratio: ~65% (1000 tokens → 350 tokens) with minimal semantic loss for prose content.

### 6.4 ACON-Inspired Miss-Signal Learning

`ToolOutputCompressor` in `lyra-core` implements an ACON-inspired learning loop:

```python
@dataclass(frozen=True)
class GuidelineEntry:
    pattern: str                 # the protected pattern
    miss_count: int              # times agent re-requested this
    promoted: bool               # now permanently protected?

class CompressionGuideline:
    def record_miss(self, pattern: str):
        entry = self._entries.get(pattern)
        if entry and entry.miss_count >= 2:
            self._promote(pattern)     # add to permanent protection list
```

When the agent re-requests information that was compressed away, that's a **miss signal**. Two misses on the same pattern → that pattern is promoted to the protection list and will never be compressed again. This is a simple but effective form of online learning: the compressor adapts to what this specific agent, in this specific domain, actually needs.

### 6.5 Focus-Style Context Compression

`ContextCompressor` in `lyra-memory` implements focus-style compression for conversation context:

```
Algorithm: focus_compress(conversation_segments):
    1. Identify focus regions (high-semantic-density segments)
    2. Extract persistent knowledge (facts, decisions, constraints)
    3. Prune transient observations (tool outputs that were superseded)
    4. Deduplicate knowledge blocks (merge similar facts)
    5. Return compressed context + extracted knowledge blocks
```

Expected compression: ~70%+ for long conversations dominated by tool interactions, lower for dense reasoning conversations.

---

## 7. The Importance Scoring Subsystem

### 7.1 Multi-Factor Scoring

`ImportanceCalculator` in `lyra-context-profiler` orchestrates 6 scoring factors to determine which context elements are worth keeping:

| Factor | Weight | Algorithm |
|---|---|---|
| TF-IDF uniqueness | 0.25 | Each element as document; IDF across context corpus |
| Recency | 0.20 | Exponential decay with 300s half-life; 1.2× boost for <60s |
| Task relevance | 0.25 | Keyword overlap with task description, frequency-weighted |
| Dependency (in-degree) | 0.15 | Normalized in-degree in dependency graph |
| Usage (access count) | 0.10 | Normalized access count / max accesses |
| ML predictor | 0.05 | Linear model with 7 features, trained via gradient descent |

The weights are configurable and support **auto-calibration** via inverse-variance weighting from score history: factors that show higher variance in their predictions get lower weight.

### 7.2 Duplicate Detection

`DuplicateDetector` uses MinHash-style 5-shingle hashing:

```
Algorithm: detect_duplicates(elements):
    1. For each element, generate 5-character shingles
    2. Hash each shingle set via MD5
    3. Compute Jaccard similarity between all pairs
    4. Flag pairs with similarity ≥ 0.85 as duplicates
    5. Keep the element with higher importance score
```

The 0.85 threshold is intentionally conservative — only near-exact duplicates are removed. This prevents the detector from collapsing genuinely different content that happens to share vocabulary.

### 7.3 Hierarchical Summarization

`HierarchicalSummarizer` produces summaries at 4 disclosure levels:

| Level | Target Ratio | Use Case |
|---|---|---|
| FULL | 1.00 | Active task context |
| DETAILED | 0.60 | Background context for related tasks |
| OVERVIEW | 0.30 | Registry-mode context in DACS |
| MINIMAL | 0.10 | Long-term archived context |

The summarization is progressive: OVERVIEW is derived from DETAILED which is derived from FULL. Each level is a lossy compression of the level above, guaranteeing consistency (MINIMAL never contradicts FULL).

---

## 8. Eviction Policies & Cache Warming

### 8.1 Four Eviction Policies

`ContextOptimizer` provides four policies for when the context budget is exceeded:

| Policy | Algorithm | Best For |
|---|---|---|
| LRU | Evict least-recently-used first | Predictable, sequential workflows |
| LFU | Evict least-frequently-used first | Repeated access patterns |
| IMPORTANCE_WEIGHTED | Evict lowest importance score first | Heterogeneous content |
| HYBRID | 40% LRU + 40% importance + 20% dependency penalty | General purpose (default) |

HYBRID is the default because it balances recency (you probably still need what you just saw), importance (some things are inherently more valuable), and dependency (evicting a dependency breaks things that depend on it — the 20% penalty discourages this).

### 8.2 Strategy Presets

Four preset configurations for different risk tolerances:

| Preset | Drop Threshold | Compression Target | Max Quality Loss | Min Retained |
|---|---|---|---|---|
| AGGRESSIVE | 0.25 | 0.30 | 0.40 | 2 |
| CONSERVATIVE | 0.05 | 0.80 | 0.10 | 5 |
| BALANCED | 0.15 | 0.55 | 0.25 | 3 |
| ADAPTIVE | 0.12 | 0.50 | 0.20 | 3 (learns) |

ADAPTIVE mode adjusts `drop_threshold` and `compression_target` based on observed quality_loss vs. freed_tokens tradeoffs, using a learning rate of 0.05-0.10. Over multiple compaction cycles, it converges toward the optimal balance for the current workload.

### 8.3 Cache Warming

Three strategies for pre-loading context before the agent needs it:

| Strategy | Trigger | Behavior |
|---|---|---|
| AGGRESSIVE_PRELOAD | 60% utilization | Pre-fetch likely-needed items |
| CONSERVATIVE_PRELOAD | 80% utilization | Pre-fetch only high-confidence items |
| PREDICTIVE_PRELOAD | 70% utilization | ML-predicted next-needed items |

Type-based priority biasing: code files > documentation > conversation history > tool outputs — reflecting the typical access pattern in software engineering agents.

---

## 9. Knowledge Blocks & Priority Tiers

### 9.1 Immutable Knowledge Blocks

`KnowledgeBlock` in `lyra-context-optimizer` models persistent knowledge that survives compaction:

```python
@dataclass(frozen=True)
class KnowledgeBlock:
    block_id: str
    name: str
    content: str
    priority: PriorityLevel           # CRITICAL, HIGH, NORMAL, LOW
    tags: tuple[str, ...]
    compaction_survival_count: int    # how many compaction cycles survived
    token_estimate: int               # chars / 4 (rough approximation)
    created_at: float
```

The `compaction_survival_count` tracks how many times this block has survived compaction. High-survival blocks are effectively "promoted" — the system learns that this knowledge is durable, not transient.

### 9.2 Priority Tiers

| Priority | Examples | Eviction Protection |
|---|---|---|
| CRITICAL | User objective, safety rules, system constraints | Never evicted, never summarized below DETAILED |
| HIGH | Project conventions, architectural decisions | Survives all but urgent compaction |
| NORMAL | Tool outputs, intermediate reasoning | Summarized in normal compaction |
| LOW | Debug logs, transient observations | First to be pruned |

The `KnowledgeBlockRegistry` maintains the full block inventory, sorted by priority. After each compaction cycle, it records the outcome: which blocks survived, which were summarized, which were evicted. This history feeds into the ADAPTIVE strategy preset for parameter tuning.

### 9.3 The Essentials Injector

After any transcript-level compaction, the `EssentialsInjector` appends a "Context Essentials" block (10-50 lines) to the compacted context. This block contains:

- The user's original objective (CRITICAL)
- Active constraints and safety rules (CRITICAL)
- Key decisions made so far (HIGH)
- Rejected approaches and why (HIGH)

This pattern — post-compaction re-injection of critical context — was pioneered by Nick Porter and prevents the most common compaction failure: the agent forgetting *why* it's doing what it's doing.

---

## 10. Context Isolation & Layering

### 10.1 Context Boundaries

`ContextBoundary` in `lyra-core/context/isolation.py` enforces scope isolation:

```python
@dataclass(frozen=True)
class ContextBoundary:
    scope: ContextScope             # SESSION, TASK, SUBTASK
    parent_boundary: str | None
    isolation_policy: IsolationPolicy
    merge_strategy: MergeStrategy   # how to merge when scope closes
```

When a sub-agent spawns, it receives a new `ContextBoundary` with `scope=SUBTASK`. The isolation policy controls what from the parent context is visible. When the sub-agent returns, the merge strategy controls how its results are integrated back into the parent context.

### 10.2 Layered Context Management

`LayeredContextManager` models context as a stack of layers with independent budgets:

```python
@dataclass(frozen=True)
class LayerBudget:
    layer_name: str
    max_tokens: int
    current_tokens: int
    priority: int

@dataclass(frozen=True)
class ContextEntry:
    content: str
    layer: str
    token_count: int
    timestamp: float
    ttl: float | None               # optional time-to-live
```

Layers (from highest priority to lowest):
1. **System layer**: Safety rules, model instructions (fixed budget)
2. **Memory layer**: CLAUDE.md, project memory, skill definitions
3. **Task layer**: Current objective, active constraints
4. **Conversation layer**: Recent turns, tool outputs
5. **Reference layer**: Documentation, code snippets (loaded on demand)

When the total context exceeds the window budget, layers are compacted in reverse priority order: Reference first, then Conversation, then Task. System and Memory layers are protected.

### 10.3 Progressive Disclosure

Context elements support 4 disclosure levels controlled by the `DisclosureLevel` enum:

```python
class DisclosureLevel(Enum):
    FULL = "full"           # complete content
    OVERVIEW = "overview"   # 2-3 sentence summary
    MINIMAL = "minimal"     # one-line description
    HIDDEN = "hidden"       # not visible, but retrievable
```

Elements start at FULL and are progressively downgraded as the context window fills: FULL → OVERVIEW at 60% fill, OVERVIEW → MINIMAL at 80% fill, MINIMAL → HIDDEN at 95% fill (with a retrieval key left behind).

---

## 11. The Compaction Pipeline

### 11.1 End-to-End Flow

The full compaction pipeline in `lyra-core/context/pipeline.py` orchestrates all of the above:

```
ContextAssembler.assemble(session_state):
    1. Evaluate current context fill ratio
    2. If fill < trigger_pct (60%): return current context (no-op)
    3. If fill ≥ trigger_pct:
       a. Layer 1: VerbatimPruner on tool outputs (deterministic, fast)
       b. Re-evaluate fill ratio
       c. If still ≥ trigger_pct:
          Layer 2: ImportanceCalculator.score_all(elements)
          Layer 3: Evict lowest-scoring elements (HYBRID policy)
       d. Re-evaluate fill ratio
       e. If still ≥ trigger_pct OR fill ≥ ralph_pct (85%):
          Layer 4: Slipstream async compact_messages()
          Layer 5: EssentialsInjector.append_essentials()
    4. Log compaction event to CompressionMetrics
    5. Return optimized context
```

Each layer is progressively more expensive and more aggressive. The pipeline tries the cheapest option first and escalates only if necessary.

### 11.2 Context Assembler Output

The `ContextAssembler` produces a `ContextItem` for each element in the final context:

```python
@dataclass(frozen=True)
class ContextItem:
    content: str
    layer: ContextLayer           # SYSTEM, MEMORY, TASK, CONVERSATION, REFERENCE
    token_count: int
    importance_score: float
    disclosure_level: DisclosureLevel
    source: str                   # origin of this item (for debugging)
```

These items are the input to the LLM API call — the final assembled prompt that the model sees.

---

## 12. Compression Metrics & Observability

### 12.1 Metrics Architecture

`CompressionMetrics` in `lyra-context-optimizer` records every compression event:

```python
@dataclass(frozen=True)
class MetricsSnapshot:
    strategy: str                  # which compression strategy was used
    task_type: str                 # what kind of task was being performed
    tokens_before: int
    tokens_after: int
    compression_ratio: float       # tokens_after / tokens_before
    fidelity_score: float          # estimated information preservation
    time_taken_ms: float
    accuracy_impact: float | None  # measured downstream impact (if available)

@dataclass(frozen=True)
class StrategyStats:
    count: int
    avg_ratio: float
    max_ratio: float
    min_ratio: float
    avg_fidelity: float
    total_tokens_saved: int

@dataclass(frozen=True)
class MetricsReport:
    total_events: int
    total_tokens_saved: int
    strategy_stats: dict[str, StrategyStats]
    task_type_stats: dict[str, StrategyStats]
    optimization_suggestions: list[str]
```

### 12.2 Optimization Suggestions

The metrics system automatically generates suggestions when it detects anomalies:

| Condition | Suggestion |
|---|---|
| Low fidelity (<0.70 avg) | "Consider more conservative compression settings" |
| Low ratio (>0.80 tokens retained) | "Compression may be too conservative; room for savings" |
| High variance in ratios | "Task-type-specific compression settings may help" |
| Slow speed (>2s avg) | "Consider using faster compression strategy" |

These suggestions are surfaced in the `ContextDashboard` alongside real-time context health metrics.

---

## 13. Edge Cases & Failure Modes

### 13.1 Compaction Cascades

**Scenario**: Compaction runs, then immediately after, new tool outputs arrive and the context fills again → compaction runs again. This "compaction cascade" wastes compute and can degrade context quality through repeated summarization.

**Mitigation**: The `CompactionController` enforces a minimum interval between compactions (default 30 seconds / 5 turns). If the context fills within that window, it uses verbatim pruning (fast, lossless) rather than LLM summarization.

### 13.2 Lost Critical Context

**Scenario**: The EssentialsInjector works for known CRITICAL items, but a novel critical piece of information (e.g., a just-discovered bug reproduction step) hasn't been tagged yet and gets evicted.

**Mitigation**: The `CompactionController` preserves all turns from the last 3 exchanges unconditionally (recency protection). Critical information discovered recently enough is still in those turns.

### 13.3 Judge Collapse

**Scenario**: The CompactionJudge consistently gives NEEDS_REVIEW or FAIL verdicts, causing repeated re-compaction attempts with no progress.

**Mitigation**: After 3 consecutive non-PASS verdicts, the AsyncCompactor falls back to a simpler compaction strategy (shorter summary, higher keep ratio) and logs a warning. The system also alerts the human operator if this pattern persists.

### 13.4 DACS Thrashing

**Scenario**: The orchestrator rapidly switches focus between agents (e.g., PM → Architect → PM → Architect within seconds), causing repeated full-context reloads.

**Mitigation**: `DACSManager` enforces a minimum focus duration (default 10 seconds). Focus switches requested within that window are queued and executed after the minimum duration elapses.

### 13.5 Telemetry Never Blocks

`NGCOutcomeLogger` degrades to a no-op if logging fails (disk full, permission error). Compaction proceeds regardless. The principle: **observability must never become a reliability risk**.

---

## 14. Systems to Build

1. **NGC Scorer Trainer**: Train a lightweight classifier on `compactor-outcomes.jsonl` to predict which items the agent will reference. Replace the naive usage_signal scorer with the trained model. Measure: context utilization rate (what % of kept items are actually referenced).

2. **DACS Phase Auto-Detection**: Replace manual phase-to-focus mapping with a classifier that detects the current workflow phase from the agent's last N actions and auto-assigns focus. Measure: steering accuracy vs. manual mapping baseline.

3. **Compaction Strategy A/B Framework**: Run two identical agent sessions with different compaction strategies (AGGRESSIVE vs CONSERVATIVE) on the same task. Compare completion quality, tokens consumed, and wall time. Use results to auto-tune per-task-type strategy selection.

4. **Context Health Dashboard**: Real-time visualization of context fill ratio, compaction frequency, tokens saved, fidelity scores, and eviction patterns. Include per-layer breakdown and per-agent DACS state.

5. **Cross-Session Compaction Policy**: Apply compaction lessons from one session to future sessions with the same task type. If AGGRESSIVE compaction worked well for "code review" tasks, start future code review sessions with AGGRESSIVE preset.

6. **Token-Level NGC Implementation**: Move from item-level eviction to token-level keep/evict masks within the attention mechanism, following the Gumbel top-K formulation from the NGC paper. This is a research-grade effort requiring model internals access.

7. **Compaction Rollback on Regression**: If downstream task quality metrics drop after a compaction cycle, automatically revert to pre-compaction context and flag the compaction strategy for review.

8. **Budget-Aware Interoception**: Feed current context utilization as an additional input to the agent's reasoning, enabling it to self-moderate — e.g., "I'm at 85% context utilization, I should request compaction before starting this complex analysis."

---

## References

- `lyra-context-optimizer/src/lyra_context_optimizer/` — 10 source files: agent_driven_compaction, async_compactor, verbatim_pruner, knowledge_blocks, input_compressor, output_compressor, dacs_switcher, compression_metrics, exceptions
- `lyra-core/src/lyra_core/context/` — 14 source files: ngc, token_compressor, compactor, compaction_controller, compact_router, compact_validate, clear, context_evaluator, eternal_autocompact, layered_context, pipeline, relevance, isolation
- `lyra-context-profiler/src/lyra_context_profiler/` — 6 source files: profiler, compaction, importance, strategies, optimizer
- `lyra-memory/src/lyra_memory/compression.py` — Focus-style ContextCompressor
- `lyra-memory/src/lyra_memory/budget_controller.py` — Tiered memory budget (HOT/WARM/COLD/CRITICAL)
- `docs/78-ngc-neural-garbage-collection.md` — NGC paper analysis (arXiv:2604.18002)
- `docs/08-context-compaction.md` — Compaction research survey
- `docs/318-context-engineering-for-ai-agents-2026-deep-synthesis.md` — Context engineering synthesis
- Companion chapters: 358 (Memory Architecture), 359 (Parallax Safety), 365 (Reasoning Architecture), 366 (HIR)
