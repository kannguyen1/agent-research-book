# 43 -- Twelve Agentic Harness Patterns (Catalog)

**Definition.** The "12 Agentic Harness Patterns from the Claude Code Leak" (Generative Programmer, April 2026, by Bilgin Ibryam, author of *Kubernetes Patterns*) catalogues twelve recurring patterns that structure modern coding-agent harnesses, grouped by concern: memory and context, workflow and orchestration, tools and permissions, and automation. Several patterns already have their own deep-dive in this folder; the catalog's value is the *grouping*, the concrete naming, and the design-checklist function.

## Problem it solves

Working engineers face an overwhelming catalog of primitives -- skills, hooks, permission modes, MCP servers, subagents, todo tools, compaction pipelines. Without shared names, every team invents its own vocabulary and re-learns the same trade-offs. A pattern catalog -- in the tradition of GoF Design Patterns -- gives the community a shared language and a decision surface.

The catalog's emergence from the Claude Code leak is significant: the patterns are not theoretical; they are extracted from a production system handling millions of sessions. Each pattern name corresponds to specific, identifiable code in the 512,000-line TypeScript codebase. A community `npx skills add agentic-harness-patterns` package now makes the catalog installable as an agent skill.

## Architectural map: the four groups

```
┌─────────────────────────────────────────────────────────────┐
│         12 AGENTIC HARNESS PATTERNS — ARCHITECTURAL MAP      │
│                                                              │
│  ┌─────────────────────┐    ┌─────────────────────┐         │
│  │ MEMORY & CONTEXT    │    │ WORKFLOW & ORCH.    │         │
│  │                     │    │                     │         │
│  │ 1. Persistent       │    │ 6. Explore-Plan-Act │         │
│  │    Instruction File │    │ 7. Context-Isolated │         │
│  │ 2. Scoped Context   │    │    Subagents        │         │
│  │    Assembly         │    │ 8. Fork-Join        │         │
│  │ 3. Tiered Memory    │    │    Parallelism      │         │
│  │ 4. Dream Con-       │    │                     │         │
│  │    solidation       │    │                     │         │
│  │ 5. Progressive      │    │                     │         │
│  │    Context Compaction│   │                     │         │
│  └─────────────────────┘    └─────────────────────┘         │
│                                                              │
│  ┌─────────────────────┐    ┌─────────────────────┐         │
│  │ TOOLS & PERMISSIONS │    │ AUTOMATION          │         │
│  │                     │    │                     │         │
│  │ 9. Progressive Tool │    │ 12. Deterministic   │         │
│  │    Expansion        │    │     Lifecycle Hooks │         │
│  │ 10. Command Risk    │    │                     │         │
│  │     Classification  │    │                     │         │
│  │ 11. Single-Purpose  │    │                     │         │
│  │     Tool Design     │    │                     │         │
│  └─────────────────────┘    └─────────────────────┘         │
└─────────────────────────────────────────────────────────────┘
```

## The twelve patterns -- deep analysis

### Group 1: Memory and Context (Patterns 1-5)

These patterns govern how the agent knows what it knows, across sessions and within a session.

**1. Persistent Instruction File Pattern.**
Project-level configuration (CLAUDE.md, AGENTS.md) loaded at session start, defining commands, conventions, and coding standards. The file is: (a) version-controlled, (b) human-authored and agent-amended, (c) loaded as a system-prompt prefix (cacheable). The Claude Code leak revealed this file should be kept under 60 lines -- anything longer and the agent's attention degrades in the "dumb zone" (the region of the context window where model performance drops). See [09-memory-files.md](09-memory-files.md).

**2. Scoped Context Assembly Pattern.**
Multiple instruction files at different directory levels (project root, subdirectory, user home), composed dynamically as the agent traverses the codebase. When the agent opens `src/api/`, the `src/api/CLAUDE.md` activates; when it leaves, the file is unloaded. This is progressive disclosure applied to context assembly: the agent never sees instructions irrelevant to its current location. The Claude Code implementation is directory-scoped; OpenClaw extends this to channel-scoped (different instructions for Slack vs. WhatsApp).

Anti-pattern: dumping all project conventions into one file forces the agent to parse 500+ lines of mostly-irrelevant instructions every turn.

**3. Tiered Memory Pattern.**
Three tiers of agent memory:

```
┌────────────────────────────────────────────┐
│           TIERED MEMORY ARCHITECTURE        │
│                                            │
│  Tier 1: Instruction Memory (curated)      │
│    - CLAUDE.md, AGENTS.md                  │
│    - Always loaded                         │
│    - User-authored, agent cannot modify    │
│    - ~1-5KB typical, hard cap              │
│                                            │
│  Tier 2: Auto-Memory (agent-written)       │
│    - Preferences, facts, conventions       │
│    - Loaded on relevance match             │
│    - Agent writes, user can override       │
│    - ~10-50KB typical, pruned regularly    │
│                                            │
│  Tier 3: Session Extraction (derived)      │
│    - Summaries of recent conversations     │
│    - 7-day TTL, auto-expire                │
│    - Used for "where were we?" resumption  │
│    - Not loaded unless explicitly queried  │
└────────────────────────────────────────────┘
```

Key insight from the leak: the instruction file should contain "who and how" (identity, conventions), not "what" (facts, code). Facts go in Tier 2. The separation prevents instruction bloat and keeps the stable prefix cacheable.

**4. Dream Consolidation Pattern.**
A background process ("autoDream" in Claude Code) periodically deduplicates, reorganizes, and prunes memory during idle time. This is the harness-level analogue of human memory consolidation during sleep:

- **Deduplication:** "User prefers TypeScript" stored 14 times across sessions → collapse to one entry with confidence score.
- **Conflict resolution:** "User deploys on Fridays" vs. "User deploys on Mondays" from different sessions → flag for user resolution.
- **Staleness pruning:** Facts not referenced in 30+ days → demote or expire.
- **Index rebuilding:** After consolidation, rebuild the similarity index for relevance matching.

The daemon runs asynchronously between sessions so consolidation latency is never user-visible. Without it, memory becomes an ever-growing, increasingly stale append-only log.

**5. Progressive Context Compaction Pattern.**
Multiple compression stages progressively collapse older turns while keeping recent context raw. Claude Code's implementation is a 9-stage pipeline (detailed in [40-harness-engineering-principles.md](40-harness-engineering-principles.md)). The critical invariant: **user messages are never compacted** -- only tool outputs and older agent reasoning are compressed. This preserves user intent across long sessions. See [08-context-compaction.md](08-context-compaction.md).

### Group 2: Workflow and Orchestration (Patterns 6-8)

**6. Explore-Plan-Act Loop Pattern.**
Three phases with increasing permissions, not a single undifferentiated execution mode:

```
┌──────────────────────────────────────────┐
│       EXPLORE ──> PLAN ──> ACT           │
│                                           │
│  Explore:  Read-only tools                │
│    - grep, ls, read, glob                 │
│    - No write, no execute, no network     │
│    - Goal: understand the problem space   │
│                                           │
│  Plan:     Discussion tools               │
│    - write_todos, propose, draft          │
│    - Can write plan files, not code       │
│    - Goal: produce a reviewable plan      │
│                                           │
│  Act:      Full tool access               │
│    - write, edit, execute, web, MCP       │
│    - Still gated by permission pipeline   │
│    - Goal: execute the approved plan      │
└──────────────────────────────────────────┘
```

This is more than structural -- it is a safety architecture. The Explore phase cannot alter the system; the Plan phase produces artifacts the user can review; the Act phase executes against a plan, not an unbounded exploration. See [03-plan-mode.md](03-plan-mode.md).

**7. Context-Isolated Subagents Pattern.**
Separate agents with their own context windows and restricted tools. Subagents inherit a bounded, task-specific slice of the parent's context -- not the full transcript. This serves three purposes: (a) delegation (offload work), (b) context isolation (the subagent's verbose exploration does not pollute the parent's context), (c) blast-radius containment (a misbehaving subagent is bounded by its tool allowlist). See [02-subagent-delegation.md](02-subagent-delegation.md).

The Claude Code leak revealed that subagents can be spawned with explicit `allowedTools` and `contextBudget` -- structural guardrails, not just prompts.

**8. Fork-Join Parallelism Pattern.**
Subagents work in parallel on independent repo copies (worktrees), with no sequential bottleneck. Claude Code's worktree system gives each subagent an isolated filesystem view. LangChain Deep Agents' async subagents ([42-langchain-deep-agents.md](42-langchain-deep-agents.md)) are the framework-level realization. The pattern requires: (a) provably independent sub-tasks, (b) isolated state (no shared mutable state between agents), (c) a merge/join protocol for combining results. Without true parallelism, multi-agent systems are just sequential pipelines with more overhead.

### Group 3: Tools and Permissions (Patterns 9-11)

**9. Progressive Tool Expansion Pattern.**
The agent starts with a small default toolset (<20 tools) and activates more on demand, rather than exposing everything at once. Claude Code implements this as lazy tool loading: the ToolSearch tool is always available, letting the agent discover and activate tools as needed. Benefits: (a) smaller tool schemas → lower context cost per turn, (b) reduced attack surface (tools the agent doesn't need are tools it can't misuse), (c) clear intent signal (activating a messaging tool means the agent genuinely intends to send a message).

**10. Command Risk Classification Pattern.**
Deterministic pre-parsing + per-tool rules classify shell command risk, auto-approving low-risk (read-only, constrained), gating high-risk (write, network, destructive). Claude Code's four-layer permission pipeline ([40-harness-engineering-principles.md](40-harness-engineering-principles.md)) implements this: hardcoded blocklist (instant-reject known dangerous patterns) → rule-based classifier (regex + path-matching for auto-approve) → ML classifier (separate Sonnet model scores 0-1) → user confirmation. The ML classifier is critical: it reduces permission fatigue by auto-approving operations that are safe in context, reducing the confirmation rate to ~10-15% of tool calls.

**11. Single-Purpose Tool Design Pattern.**
Purpose-built tools (typed inputs, bounded scope) replace general shell for common operations. Instead of `bash: "find all TypeScript files"`, the agent uses `glob: "**/*.ts"`. Instead of `bash: "check if the file contains FOO"`, it uses `grep: pattern="FOO"`. The principle: every tool has a narrow, well-defined purpose; shell is the escape hatch, not the default. The Claude Code leak revealed 40+ purpose-built tools, each with its own input schema and permission tier. See [05-hooks.md](05-hooks.md) and [07-model-context-protocol.md](07-model-context-protocol.md).

### Group 4: Automation (Pattern 12)

**12. Deterministic Lifecycle Hooks Pattern.**
Actions that must happen consistently (formatting, validation, notify) execute at lifecycle points, not via prompt. Claude Code exposes 27 hook event nodes across the agent lifecycle. Hooks are deterministic code (not LLM calls), so they execute with 100% reliability. Example: a PostToolUse hook runs a linter after every file write; if the linter fails, the hook blocks the agent from proceeding until the lint error is fixed. See [05-hooks.md](05-hooks.md).

## Concrete pattern -- using the catalog as a design audit

Treat the twelve as a design checklist when building or auditing a harness:

```
For each of the 12 patterns, answer:
  - Do we have this pattern?
  - Where is it implemented (file / config / service)?
  - What failure modes does it protect against?
  - What does its absence cost us?

Missing pattern ≠ bug, but each absence should be a deliberate choice,
not an oversight. Document the reason for every "no" answer.
```

### Lyra pattern coverage audit (example)

| # | Pattern | Lyra Status | Action |
|---|---------|-------------|--------|
| 1 | Persistent Instruction | PARTIAL (CLAUDE.md exists, no directory scoping) | Add directory-scoped instructions |
| 2 | Scoped Context Assembly | ABSENT | Implement progressive disclosure for research domains |
| 3 | Tiered Memory | PARTIAL (memory files exist, no tier separation) | Separate instruction vs auto-memory tiers |
| 4 | Dream Consolidation | ABSENT | Implement background memory dedup/prune daemon |
| 5 | Progressive Compaction | PRESENT (via Deep Agents summarization) | -- |
| 6 | Explore-Plan-Act | PARTIAL (plan mode exists, no explicit explore phase) | Add read-only explore phase |
| 7 | Context-Isolated Subagents | PRESENT (via Deep Agents subagents) | -- |
| 8 | Fork-Join Parallelism | PRESENT (via async subagents) | -- |
| 9 | Progressive Tool Expansion | ABSENT (all tools loaded at start) | Implement lazy tool loading |
| 10 | Command Risk Classification | ABSENT | Implement permission pipeline for Bash tool |
| 11 | Single-Purpose Tool Design | PARTIAL | Audit tools for scope discipline |
| 12 | Lifecycle Hooks | PARTIAL (some hooks exist) | Expand hook coverage to all lifecycle points |

## Variants and related techniques

The catalog sits alongside and largely overlaps with:

- **Dive into Claude Code** ([29-dive-into-claude-code.md](29-dive-into-claude-code.md)) -- academic formalization with five values and thirteen principles. The patterns catalog is the engineering companion volume.
- **Harness engineering principles** ([40-harness-engineering-principles.md](40-harness-engineering-principles.md)) -- BDTechTalks industry framing; the patterns are the implementation detail behind the principles.
- **Four-pillars harness engineering** ([44-four-pillars-harness-engineering.md](44-four-pillars-harness-engineering.md)) -- pillars-level view; each pillar maps to 2-4 patterns.
- **Components of a Coding Agent** ([46-components-of-coding-agent.md](46-components-of-coding-agent.md)) -- Raschka's six-component view; each component maps to one or more patterns.
- **OpenClaw plugin hooks** ([52-dive-into-open-claw.md](52-dive-into-open-claw.md)) -- OpenClaw's 25 lifecycle hooks are the open-source implementation of Pattern 12.

Each catalog is lossy; cross-referencing them is how you find gaps.

## Failure modes and anti-patterns

- **Pattern-cargo-culting.** Adding Dream Consolidation because the catalog lists it, without a concrete memory problem. Fix: tie each pattern adoption to a failure mode you actually observe.
- **Treating patterns as complete.** Twelve is not exhaustive; novel patterns emerge fast in this space. The catalog is a starting point, not a final design.
- **Ignoring negative-space.** The absence of a pattern can be correct for your use case. Document the reason -- it demonstrates intentionality.
- **Pattern inflation.** A pattern catalog invites adding too many names; some "patterns" in adjacent catalogs are really variations of one pattern. Cross-reference before adding.
- **Confusing pattern presence with pattern quality.** Having a "Context-Isolated Subagents" pattern is not enough if subagents inherit unbounded context. The pattern must be implemented with discipline, not just named.

## When to use the catalog

- When auditing an existing harness (like Lyra's) for gaps.
- When onboarding a new engineer who needs a map of the design space.
- When documenting design choices for reviewers -- "we deliberately omitted Pattern 4 because..." is a strong signal.
- When comparing peer harnesses -- patterns present/absent is a useful diff that reveals design philosophy.
- When writing a harness from scratch -- use the catalog as a checklist, not a blueprint.

## References

- Generative Programmer (Bilgin Ibryam), "12 Agentic Harness Patterns from the Claude Code Leak" (April 2026). https://generativeprogrammer.com/p/12-agentic-harness-patterns-from
- BDTechTalks, "The art of AI harness engineering". https://bdtechtalks.com/2026/04/06/ai-harness-engineering-claude-code-leak/
- "Dive into Claude Code" (arXiv:2604.14228). https://arxiv.org/abs/2604.14228
- Anthropic Engineering, "Building agents with the Claude Agent SDK". https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk
- awesome-claude-code community patterns. https://github.com/hesreallyhim/awesome-claude-code
- `npx skills add agentic-harness-patterns` -- community-installable skill version of the catalog.
- Related files: [02-subagent-delegation.md](02-subagent-delegation.md), [03-plan-mode.md](03-plan-mode.md), [04-skills.md](04-skills.md), [05-hooks.md](05-hooks.md), [06-permission-modes.md](06-permission-modes.md), [08-context-compaction.md](08-context-compaction.md), [09-memory-files.md](09-memory-files.md), [29-dive-into-claude-code.md](29-dive-into-claude-code.md), [40-harness-engineering-principles.md](40-harness-engineering-principles.md), [44-four-pillars-harness-engineering.md](44-four-pillars-harness-engineering.md), [46-components-of-coding-agent.md](46-components-of-coding-agent.md).
