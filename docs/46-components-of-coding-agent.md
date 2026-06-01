# 46 -- Six Components of a Coding Agent (Raschka)

**Definition.** Sebastian Raschka's "Components of a Coding Agent" (April 2026) identifies **six core components** that distinguish an effective coding agent from a bare LLM chat interface: (1) Live Repo Context, (2) Prompt Shape and Cache Reuse, (3) Tool Access and Use, (4) Context Reduction, (5) Structured Session Memory, (6) Bounded Subagents. His central claim: a well-designed harness can make a non-reasoning model feel substantially stronger -- the harness does much of the work people attribute to the model. The accompanying `mini-coding-agent` GitHub repository provides a pure-Python reference implementation with all six components explicitly annotated.

## Problem it solves

Engineers comparing coding agents often misattribute differences to model quality when in fact the harness accounts for most of the gap. Raschka's decomposition is a corrective: inspect these six components in any coding agent and you can reason about why it performs as it does. Teams also use the list as a checklist when building or evaluating their own agent.

The evidence for the "harness > model" thesis:
- The same model can show a 6x performance gap depending on harness design.
- A Haiku-class model on a well-designed harness can outperform Opus on a bare chat interface.
- Claude Code's 98.4% harness-to-AI-logic ratio (per the MBZUAI analysis of the leaked codebase) confirms that the harness, not the model, is where the engineering complexity lives.

## The six components -- deep analysis

### Component 1: Live Repo Context

On session start, the harness gathers workspace metadata: git branch status, project layout (depth-limited tree), documentation files (CLAUDE.md, README, AGENTS.md). This snapshot gives the agent a map before any action.

```
┌─────────────────────────────────────────────────────────┐
│              LIVE REPO CONTEXT ASSEMBLY                  │
│                                                          │
│  On Session Start:                                      │
│                                                          │
│  1. Git status snapshot                                  │
│     ├── Current branch, HEAD commit hash                 │
│     ├── Modified files (names only)                      │
│     └── Recent commits (last 5, one-line summaries)      │
│                                                          │
│  2. Project layout                                       │
│     ├── Directory tree (depth-limited, e.g., 3 levels)   │
│     └── Key files identified (package.json, pyproject)   │
│                                                          │
│  3. Documentation files                                  │
│     ├── CLAUDE.md / AGENTS.md (project conventions)      │
│     ├── README.md (project overview)                     │
│     └── CONTRIBUTING.md (if present)                     │
│                                                          │
│  4. Environment info                                     │
│     ├── OS, shell, language versions                     │
│     └── Available tools (npm, pip, docker, etc.)         │
│                                                          │
│  Total context: ~2-5KB (small, high-signal, cacheable)   │
│                                                          │
│  Without this: Agent's first tool call is an orientation  │
│  search -- wasted cost, wasted tokens, wrong assumptions. │
└─────────────────────────────────────────────────────────┘
```

**Key design choices:**
- Depth-limited tree (not full recursive listing) -- prevents context waste on `node_modules` and `.git`.
- Git status provides the "why are we here?" signal -- the agent knows what's dirty, what branch, what's recent.
- Documentation files are concurrency-safe: they're snapshotted at session start, so concurrent edits don't cause stale reads.
- Refresh on major events: if a new branch is checked out or a major file is created, re-snapshot.

### Component 2: Prompt Shape and Cache Reuse

The prompt is designed as a **stable prefix + changing suffix**:

```
┌──────────────────────────────────────────────────────────┐
│              PROMPT CACHING ARCHITECTURE                  │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  STABLE PREFIX (cached, rarely changes)             │  │
│  │  - System instructions (role, rules)                │  │
│  │  - Tool schemas (names + descriptions)              │  │
│  │  - Workspace summary (git, layout, docs)            │  │
│  │  - CLAUDE.md contents                               │  │
│  │  → Same for EVERY turn in the session               │  │
│  │  → Cache hit: ~25 tokens consumed, not 5000+        │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌────────────────────────────────────────────────────┐  │
│  │  DYNAMIC SUFFIX (changes each turn)                 │  │
│  │  - Recent conversation turns                        │  │
│  │  - New user message                                 │  │
│  │  - Latest tool results                              │  │
│  │  → Not cached (or cache breakpoints at turn bounds) │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  Cost Impact: 50-90% reduction in input token cost        │
│  per turn for long sessions (Anthropic caching: write      │
│  once, reuse N turns).                                    │
│                                                           │
│  Implementation requirement: NEVER rebuild the prompt      │
│  from scratch. Append to the dynamic suffix.               │
└──────────────────────────────────────────────────────────┘
```

This is not a trivial optimization -- it is architectural. The prompt structure *is* the caching strategy. Anthropic prompts that share a common prefix are automatically cached; the only thing the developer must do is not rebuild the prefix each turn. The Deep Agents AnthropicPromptCachingMiddleware handles this automatically.

### Component 3: Tool Access and Use

The model picks from **predefined, validated tools**, not free-form shell. The harness:

```
┌──────────────────────────────────────────────────────────┐
│              TOOL EXECUTION PIPELINE                      │
│                                                           │
│  LLM selects tool + arguments                             │
│       │                                                  │
│       ▼                                                  │
│  1. VALIDATION: Is this a known tool?                    │
│     ├── Tool name in registered set?                     │
│     ├── Arguments match schema?                          │
│     └── All required arguments present?                  │
│       │                                                  │
│       ▼                                                  │
│  2. PERMISSION CHECK: Is this operation allowed?         │
│     ├── Path within workspace boundary?                  │
│     ├── Operation tier ≤ current permission level?       │
│     └── Any deny-list match?                             │
│       │                                                  │
│       ▼                                                  │
│  3. EXECUTION: Run the tool                              │
│     ├── Sandboxed (container, chroot, or policy)         │
│     └── Timeout and resource limits enforced             │
│       │                                                  │
│       ▼                                                  │
│  4. RESULT CAPTURE: Return output to LLM                 │
│     ├── Truncate if > N lines (with truncation marker)   │
│     └── Deduplicate if identical to prior result         │
└──────────────────────────────────────────────────────────┘
```

"Tool" here is specifically a typed operation with a schema -- not "bash with some examples." This is the discipline that prevents most agent escapes. The Claude Code leak revealed 40+ purpose-built tools; the most surprising finding was that internal search uses `grep`/`ripgrep`, not vector DBs or semantic retrieval -- the simplest, most predictable, most debuggable tool is preferred.

### Component 4: Context Reduction

Coding sessions are verbose. A single `grep -r` can dump tens of thousands of lines. The harness applies:

- **Clipping:** Overlong tool outputs (>N lines) are truncated with a "truncated" marker and a hint ("use grep with a narrower pattern").
- **Deduplication:** The agent doesn't need the same 500-line file five times. Second-and-subsequent reads of identical content are replaced with a brief reference.
- **Compression:** Older transcript turns are progressively summarized (see [08-context-compaction.md](08-context-compaction.md)). The agent's current reasoning is preserved verbatim; older turns are collapsed to summaries.

```
┌────────────────────────────────────────────────────────┐
│         CONTEXT REDUCTION STRATEGIES                    │
│                                                         │
│  Strategy         │ Applied To       │ Preserves        │
│  ─────────────────┼──────────────────┼──────────────────│
│  Clipping         │ Tool outputs     │ First N lines +  │
│                   │ > threshold      │ truncation marker │
│                   │                  │                   │
│  Deduplication    │ Repeat file     │ First read full;  │
│                   │ reads            │ subsequent: ref   │
│                   │                  │                   │
│  Summarization    │ Old transcript  │ Key decisions,    │
│                   │ turns            │ errors, user asks │
│                   │                  │                   │
│  Spilling         │ Large artifacts │ Write to virtual  │
│                   │                  │ FS; reference     │
└────────────────────────────────────────────────────────┘
```

### Component 5: Structured Session Memory

Two layers, separated by purpose:

```
┌──────────────────────────────────────────────────────────┐
│              DUAL-LAYER SESSION MEMORY                     │
│                                                           │
│  Layer 1: Full Transcript (durable, for humans + recovery)│
│  ┌────────────────────────────────────────────────────┐  │
│  │  - Complete conversation history (JSON on disk)    │  │
│  │  - Every user message, tool call, model response   │  │
│  │  - Purpose: resumption, audit, debugging           │  │
│  │  - Not loaded into LLM context (except recent N)   │  │
│  │  - Append-only; never compacted at this layer      │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  Layer 2: Working Memory (in-context, for the agent)      │
│  ┌────────────────────────────────────────────────────┐  │
│  │  - Current task focus (what are we doing?)         │  │
│  │  - Key decisions made (what did we decide?)        │  │
│  │  - Open questions (what's unresolved?)             │  │
│  │  - Active files (what are we working on?)          │  │
│  │  - Purpose: task continuity, context efficiency     │  │
│  │  - Loaded into every prompt (small, high-signal)   │  │
│  └────────────────────────────────────────────────────┘  │
│                                                           │
│  The separation keeps active context lean while preserving│
│  full history for when it's needed (recovery, audit).     │
└──────────────────────────────────────────────────────────┘
```

The working-memory layer is what the model attends to; the transcript is there for humans and for re-hydration. Separating them keeps the active context lean. Raschka's implementation stores the transcript as a JSON file on disk and builds the working memory from the most recent N turns + explicitly tracked state.

### Component 6: Bounded Subagents

Side tasks (search the codebase, run a specific test, check a condition) are delegated to subagents with tighter scope than the parent.

```
┌──────────────────────────────────────────────────────────┐
│              BOUNDED SUBAGENT CONTRACT                    │
│                                                           │
│  Parent delegates: "Find all callers of function X"       │
│                                                           │
│  Subagent receives:                                       │
│    ├── Task: specific, narrow, one-verb                   │
│    ├── Context: sufficient for the task, not full parent  │
│    ├── Tools: restricted allowlist (read-only typically)  │
│    ├── Budget: token cap, turn cap, time cap              │
│    └── Output contract: return a single structured result  │
│                                                           │
│  Parent receives:                                         │
│    ├── Result: the structured output (or error)           │
│    └── No context pollution: subagent's verbose search    │
│        stays in the subagent's context window             │
│                                                           │
│  Safety properties:                                       │
│    ├── Blast radius containment (tools restricted)        │
│    ├── Context isolation (verbose work stays scoped)      │
│    └── Parallelism: N subagents can run concurrently      │
└──────────────────────────────────────────────────────────┘
```

Raschka's emphasis: subagents *inherit sufficient context* but don't carry the parent's full state. The context they inherit is task-specific, not a copy of the parent's entire transcript. This is the difference between "delegation with isolation" and "forking the conversation."

## Architecture diagram

```
┌─────────────────────────────────────────────────────────────┐
│              CODING AGENT ARCHITECTURE                       │
│  (Raschka's Six Components in Context)                      │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                 SESSION START                          │  │
│  │  [C1] Live Repo Context: collect git, layout, docs    │  │
│  └───────────────────────┬───────────────────────────────┘  │
│                          │                                   │
│  ┌───────────────────────▼───────────────────────────────┐  │
│  │                   EACH TURN                            │  │
│  │                                                        │  │
│  │  [C2] Prompt Assembly:                                 │  │
│  │     stable prefix (cached) + dynamic suffix            │  │
│  │                          │                             │  │
│  │                          ▼                             │  │
│  │  [C5] Working Memory: inject current task state        │  │
│  │                          │                             │  │
│  │                          ▼                             │  │
│  │  LLM Inference                                          │  │
│  │                          │                             │  │
│  │                    ┌─────┴─────┐                       │  │
│  │              text? │           │ tool call?            │  │
│  │                    ▼           ▼                       │  │
│  │          Stream to user  [C3] Tool Pipeline:           │  │
│  │                             validate → check → exec    │  │
│  │                                    │                   │  │
│  │                                    ▼                   │  │
│  │                          [C4] Context Reduction:       │  │
│  │                             clip, dedup, compress      │  │
│  │                                                        │  │
│  │                          [C6] Subagents (on demand):   │  │
│  │                             spawn, bound, collect     │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌───────────────────────────────────────────────────────┐  │
│  │                 SESSION END                            │  │
│  │  [C5] Write full transcript to disk                   │  │
│  │  [C5] Consolidate working memory → durable store       │  │
│  └───────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Concrete pattern -- minimum viable harness checklist

```
- [C1] On session start, collect and cache:
    git status (branch, dirty files, recent commits)
    directory tree (depth-limited to 3 levels)
    README / CLAUDE.md / AGENTS.md

- [C2] System prompt is stable across turns:
    Identical prefix for every turn in the session
    Only the most recent user message + tool results change
    Cache breakpoints only at turn boundaries

- [C3] Tools are typed and validated:
    Read, Grep, Edit, Write, Bash(allowlist), plus MCP
    No free-form command builder
    Permission check before every execution

- [C4] Every tool output > N lines is clipped:
    Truncation marker with actionable hint
    Repeat file reads are deduplicated

- [C5] Maintain separate working-memory and transcript:
    Working memory: current task, decisions, open questions
    Transcript: durable JSON on disk, append-only

- [C6] One tool spawn_subagent(type, prompt):
    Subagent receives bounded context, tool allowlist, token cap
    Returns structured result; verbose work stays scoped

Any coding-agent harness scoring zero on any of these has room
for a straightforward, high-ROI improvement.
```

## Lyra relevance

Lyra is not a coding agent per se, but every component transfers to a research agent:

1. **Live Repo Context → Live Research Context.** On session start, Lyra should gather the research question, known constraints, prior findings, and domain knowledge base -- the research equivalent of git status + CLAUDE.md.
2. **Prompt Shape and Cache Reuse.** Lyra's research system prompt (role, tool schemas, research methodology) is a stable prefix. Caching this alone cuts API costs 40-60% for long research sessions.
3. **Tool Access and Use.** Lyra's tools (WebSearch, WebFetch, Write, Read) should be typed, validated, and permission-gated -- never free-form shell.
4. **Context Reduction.** Research sessions produce enormous context (full papers, long search results). Clipping, deduplication, and summarization are essential.
5. **Structured Session Memory.** Lyra needs both full research transcript (for audit and reproducibility) and working memory (current findings, open questions, confidence scores). The separation is architecturally load-bearing.
6. **Bounded Subagents.** Lyra's research fan-out (delegate a sub-topic to a subagent) needs bounded context, tool allowlists, and structured output contracts. Without Component 6, subagent verbosity pollutes the parent's context.

## Variants and related techniques

- **Prompt caching** (Anthropic / OpenAI) -- concrete Component 2 mechanism; see [24-observability-tracing.md](24-observability-tracing.md) for cost attribution.
- **Memory files** ([09-memory-files.md](09-memory-files.md)) -- where Live Repo Context persists beyond a single session.
- **Subagent delegation** ([02-subagent-delegation.md](02-subagent-delegation.md)) -- Component 6 in depth.
- **Context compaction** ([08-context-compaction.md](08-context-compaction.md)) -- Component 4 in depth.
- **Twelve harness patterns** ([43-twelve-harness-patterns.md](43-twelve-harness-patterns.md)) / **Dive into Claude Code** ([29-dive-into-claude-code.md](29-dive-into-claude-code.md)) -- overlapping but broader catalogs.
- **Four pillars** ([44-four-pillars-harness-engineering.md](44-four-pillars-harness-engineering.md)) -- Components 1-2 = Context pillar, 3 = Guardrails, 4-5 = State/Context, 6 = State/Context.
- **`mini-coding-agent`** (Raschka's reference implementation) -- pure Python, all six components explicitly annotated. https://github.com/rasbt/mini-coding-agent

## Failure modes and anti-patterns

- **Ignoring cache reuse.** Rebuilding prompts means burning tokens on unchanged prefixes. A classic easy-50%-cost-cut that most teams miss.
- **Raw shell masquerading as tools.** If `Bash` is your main tool, you don't really have "tool access and use" discipline. The Claude Code leak showed 40+ typed tools for a reason.
- **Transcript as working memory.** Mixing the two means working memory is lost to context rot. Keep them separate with different lifecycles.
- **Unlimited subagent tokens.** Subagents inherit tight scope *including* budget; unbounded subagents just relocate the context explosion. A subagent that burns 50K tokens searching is no better than the parent doing it.
- **Stale live-repo context.** Snapshot at session start is fine for a 10-minute session; stale for a 3-hour session. Refresh on major events: branch changes, major file creations, user says "I switched to a different approach."
- **Memoization without cache invalidation.** Caching the stable prefix is good; never invalidating it means the agent carries stale system instructions. Invalidate on config changes.

## When to use (and when not to)

Essentially **always**, if you're building a coding agent (or a research agent like Lyra). The components are foundational enough that a system missing any of them will be measurably weaker than one with them. The only reason to skip a component: you're deliberately building a minimal Q&A interface, not a tool-using agent. Even then, Components 2 (caching) and 4 (context reduction) apply.

## References

- Sebastian Raschka, "Components of a Coding Agent" (April 2026). https://magazine.sebastianraschka.com/p/components-of-a-coding-agent
- `mini-coding-agent` reference implementation. https://github.com/rasbt/mini-coding-agent
- Anthropic prompt caching docs. https://docs.claude.com/en/docs/build-with-claude/prompt-caching
- Anthropic Engineering, "Building agents with the Claude Agent SDK". https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk
- "Dive into Claude Code" (arXiv:2604.14228). https://arxiv.org/abs/2604.14228
- Generative Programmer, "12 Agentic Harness Patterns". https://generativeprogrammer.com/p/12-agentic-harness-patterns-from
- Related files: [02-subagent-delegation.md](02-subagent-delegation.md), [04-skills.md](04-skills.md), [08-context-compaction.md](08-context-compaction.md), [09-memory-files.md](09-memory-files.md), [29-dive-into-claude-code.md](29-dive-into-claude-code.md), [43-twelve-harness-patterns.md](43-twelve-harness-patterns.md), [44-four-pillars-harness-engineering.md](44-four-pillars-harness-engineering.md).
