# 09 -- Memory Files

**Definition.** Memory files are durable, human-readable markdown files the agent writes to and reads from, persisting knowledge across turns, compactions, and sessions. Unlike transcript context (ephemeral, evicted on compaction), memory files live on disk and are curated over weeks and months. The canonical examples are `CLAUDE.md`, `AGENTS.md`, and the `~/.claude/memory/` directory structure.

> **Nested Origins.** The memory file pattern inherits from three traditions: (1) Unix `~/.bashrc` -- a file the shell reads at startup to know how you want it to behave; (2) the Zettelkasten method (Luhmann, 1952) -- atomic, interlinked notes that form a personal knowledge graph; (3) the PDP-10 ITS operating system's `HACKMEM` file -- a communal text file where AI Lab researchers dumped discoveries, conventions, and lore. Memory files are the agent's HACKMEM.

---

## Problem It Solves

Context is forgotten after compaction. Compaction summaries are forgotten when the session ends. If the agent learned something durable -- "the user prefers integration tests against a real Postgres container, not mocks" -- that knowledge must live somewhere more persistent than a transcript.

The alternatives all have worse trade-offs:

| Approach | Write Latency | Retrieval | Editability | Auditability |
|----------|--------------|-----------|-------------|-------------|
| **Fine-tuning** | Hours/days, expensive | Automatic (in weights) | Impossible without retrain | Opaque weights |
| **Vector memory** | Milliseconds, API cost | Semantic similarity | Opaque vectors | Non-diffable embeddings |
| **External memory service** | Milliseconds, network | API query | API-dependent | Service-side logs only |
| **Memory files (markdown)** | Sub-millisecond, local | grep/full-load | Any text editor | Full git history |

Memory files are the vertical winner on editability and auditability. The user can open the file, read what the agent "knows," and redact, correct, or delete with confidence. That transparency is essential for trust, especially when agents accumulate personal workflow knowledge over months.

**Anthropic's 2026 Memory Files launch** formalized this as a product feature: agents auto-write to `~/.claude/projects/<project>/memory/`, learning build commands, debug patterns, and style conventions across sessions. The system is deliberately simple -- no vectors, no embeddings, no external dependencies. Markdown files, git-versioned, human-auditable.

---

## Mechanism: The Three-Tier Memory Architecture

```mermaid
graph TB
    subgraph Tier1["Tier 1: System (loaded every session)"]
        S1["~/.claude/CLAUDE.md<br/>User preferences, role, identity"]
        S2["<project>/CLAUDE.md<br/>Build commands, architecture, conventions"]
        S3[".claude/settings.json<br/>Permissions, env vars, hooks"]
    end

    subgraph Tier2["Tier 2: Memory Index (eager loaded)"]
        M1["~/.claude/memory/MEMORY.md<br/>One-line-per-file index"]
    end

    subgraph Tier3["Tier 3: Memory Files (lazy loaded)"]
        F1["feedback_testing.md<br/>Integration tests over mocks"]
        F2["project_auth_migration.md<br/>Current initiative context"]
        F3["reference_linear.md<br/>External system pointers"]
        F4["user_role.md<br/>Who the user is, what they know"]
    end

    Agent["Agent Loop"] -->|"loads at start"| Tier1
    Agent -->|"reads index"| Tier2
    Agent -->|"selectively loads when relevant"| Tier3

    Tier3 -->|"writes/updates"| Agent
```

Three tiers, loaded at different times:

1. **Tier 1 -- System prompts (eager, every session).** `CLAUDE.md` at user and project levels, plus hooks/permissions config. These form the immutable base of every session. Typically 2-10K tokens total.

2. **Tier 2 -- Memory index (eager, every session).** `MEMORY.md` is a lightweight index (~200 line hard cap, ~25KB) with one-line summaries per memory file. The entire index loads into context so the agent knows what it knows.

3. **Tier 3 -- Individual memory files (lazy, on-topic).** The agent selectively loads specific files when a turn touches their topic. "We're writing tests? Let me check `feedback_testing.md`."

The critical insight: **retrieval is LLM-driven, not embedding-driven.** The agent reads the index, decides which files are relevant based on filename and one-line description, and loads them. No vector similarity search, no top-k chunk retrieval from a vector DB. This is simpler, more transparent, and -- given the current size of memory stores (~20-50 files) -- more than sufficient.

---

## Memory File Format

Each file has YAML frontmatter for structured metadata and a markdown body for content. The `type` field enables tooling to filter:

```markdown
---
name: testing_preference
description: Integration tests against real Postgres, never mocks
type: feedback
created: 2026-01-15
updated: 2026-05-30
---

Integration tests must hit a real Postgres container; do not mock the database layer.

**Why:** Q4 2025 incident -- mocked tests passed, but the production migration
failed because the mock didn't replicate Postgres's transactional DDL behavior.
The mock/prod divergence masked a broken schema migration.

**How to apply:** When adding tests for DB-touching code:
1. Use the test Postgres container (see `docker-compose.test.yml`)
2. Never `jest.mock` or `unittest.mock` on database calls
3. If the test is slow, parallelize -- don't mock

**Last validated:** 2026-05-30, auth migration test suite, 142 tests ran in 3.8s.
```

Standard memory types:

| Type | Purpose | Example Content |
|------|---------|----------------|
| **user** | Who the user is, their role, knowledge level | "Backend engineer focused on auth, knows Python/Postgres deeply, learning Rust" |
| **feedback** | Corrections and validated choices with rationale | "Prefer integration tests; mocks caused Q4 incident" |
| **project** | Current initiative, deadlines, stakeholders | "Auth migration: 42 endpoints, deadline June 30, blocked on captcha sign-off" |
| **reference** | Pointers to external systems | "Linear project: INGEST, Grafana dashboard: auth-service/overview" |
| **convention** | Team-specific rules not in code | "Commit messages use imperative mood; branches named `type/description`" |

---

## Memory Files vs. The Alternatives

A detailed comparison with the two leading alternative approaches as of 2026:

### Mem0: Vector + Graph Automatic Extraction

**How it works:** Mem0 extracts discrete facts from conversations, stores them as vector embeddings, and retrieves via semantic similarity. The write path uses an external LLM to deduplicate and merge facts. Retrieval is automatic -- the agent does not decide what to load.

**Strengths:** Fully automatic (no manual note-taking), context-aware retrieval, mature ecosystem (55.6K GitHub stars, $24M raised), broad integrations.

**Weaknesses:** Opaque storage (not human-diffable), fact extraction produces noise (~21% false positive rate: "the user likes cats" stored as a relevant memory), no project isolation (Project A memories bleed into Project B sessions), retrieval accuracy in independent benchmarks is ~49-62% (far below the claimed ~91%).

### Letta (formerly MemGPT): OS-Inspired Tiered Memory

**How it works:** Three-tier architecture inspired by OS virtual memory: Core Memory (in-context, like RAM), Recall Memory (paged in/out via tool calls), Archival Memory (external DB, like disk). The agent itself manages memory -- it decides what to write, when to retrieve, and how to organize, using tools like `core_memory_append` and `archival_memory_search`.

**Strengths:** Most architecturally ambitious -- mimics human memory management; highest benchmark accuracy among open-source alternatives (~83.2% on LongMemEval); MemFS option stores as markdown files.

**Weaknesses:** Significant inference overhead (agent spends tokens reasoning about memory management); steepest learning curve (~45 min setup); self-editing can silently mutate past entries; simple tasks become more expensive.

### Memory Files (Claude Code): File-System Transparency

**How it works:** Plain markdown files, no vectors, no embeddings, no external DB. Agent reads from and writes to them using standard file tools. The user can edit them directly.

**Strengths:** Fully transparent (read what the agent "knows"), git-versionable, zero external dependencies, free (no LLM API calls for memory operations), user has direct editorial control.

**Weaknesses:** No intelligent retrieval (all or nothing via the index), 200-line cap on `MEMORY.md` means most knowledge is pruned, requires manual maintenance (agent will not auto-consolidate), full amnesia between sessions unless agent writes to memory.

---

## The Write Discipline

The rule of thumb for what belongs in memory:

**Write**: user preferences the agent should honor, feedback (corrections with *why*), project context that will not survive in code (deadlines, initiatives, rationale for architectural decisions), pointers to external systems.

**Do NOT write**: code conventions derivable from the repo itself (lint config, file structure, framework choice), one-off debugging solutions (belong in commit messages), current-task scratch state (use a todo/plan file -- see chapter 12), judgments about the user ("bad at frontend"), secrets (memory files are plaintext on disk).

**When to write**: on *surprise*. The agent wrote code that the user corrected. The agent made an assumption that was wrong. The agent learned something the codebase would not tell it on a fresh clone. These are the events worth remembering. Do not write on every turn -- the signal-to-noise ratio collapses.

**Staleness management**: Claude Code's `memoryAge.ts` appends warnings like "This memory is 47 days old. Claims may be outdated" to memories over a configurable age threshold. Lyra extends this with a **verification prompt**: before acting on any memory older than 30 days that names a specific path, function, or external system, the agent must verify it still exists.

---

## The 200-Line Problem

Mem0 and Letta have no practical memory limit -- they can hoard indefinitely. Claude Code's `MEMORY.md` has a hard 200-line cap; anything beyond is silently truncated. This is both a bug and a feature. It forces discipline: if the index is 200 lines, most of those lines are noise. But the truncation is silent -- the agent does not know what was dropped.

Lyra's approach: 200-line cap on the *index*, but the index entries can be granular. Rather than one line per file, the index can group related files. The agent periodically runs a `consolidate_memories` pass (inspired by Claude Code's DreamTask module) that merges overlapping memories, archives stale ones, and prunes the index. The consolidation report is itself reviewable -- the user sees what was merged and can revert.

```markdown
## MEMORY.md (after consolidation pass, 2026-05-30)

- [testing](feedback_testing.md) -- Integration tests with real DB; mocks caused Q4 incident.
- [responses](feedback_responses.md) -- No trailing summaries; use diffs. (last validated May 20)
- [auth-migration](project_auth_migration.md) -- Endpoints 8/42 done; blocked on captcha sign-off.
- [merge-freeze](project_merge_freeze.md) -- Absolute dates: May 30-June 2 config freeze.

## Auto-archived (stale > 90 days)
- old-project-setup.md (last accessed Jan 12) → .claude/memory/archive/
- database-migration-2025-Q3.md (complete) → .claude/memory/archive/
```

---

## Lyra Implementation: The Memory Curator

Lyra's memory system extends the baseline file-system model with three additions:

1. **Memory-level agent.** A background "curator" subagent (Haiku, runs during idle periods) scans the memory directory, flags stale entries, proposes merges, and writes a consolidation plan. The plan is a file the user reviews before the curator applies it -- the curator never mutates memory without user approval.

2. **Staleness grading.** Each memory file carries `created`, `updated`, and `last_validated` timestamps. Lyra computes a staleness score (0-100) based on age, access frequency, and whether the underlying facts it references (file paths, URLs, project names) still resolve. Memories scoring > 70 trigger a verification prompt on next load.

3. **Topic-based selective loading.** Lyra's index groups files by topic (`testing`, `deployment`, `architecture`, `user-prefs`). When the agent's current task matches a topic, only that topic's files load. The full index is always visible, but file bodies are lazy-loaded. This avoids the 200-line problem: the index stays lean because file bodies are not counted against it.

4. **Memory file as capability.** Lyra exposes memory operations as standard tools (`memory_search`, `memory_write`, `memory_prune`) that the agent can call during a session. This makes memory part of the agent's normal workflow rather than a separate system it forgets about.

---

## Wiki-Like User Control

A defining advantage of file-system memory is that the user can directly edit, reorganize, and delete memory files using their normal text editor. No API, no dashboard, no opaque database. This "wiki-like" model gives the user three modes of interaction that are unavailable with vector-based or service-based memory:

1. **Direct edit.** Open `feedback_testing.md`, change "use real Postgres" to "use SQLite test fixtures for local dev, real Postgres for CI." The agent now follows the updated rule. No retraining, no re-embedding, no API call.

2. **Bulk reorganization.** Split a bloated `MEMORY.md` into topic files. Merge two overlapping memories into one. Archive stale project memories to `.claude/memory/archive/`. All standard file operations, all instantly effective.

3. **Redact and forget.** Delete a memory the agent wrote that is wrong, embarrassing, or no longer true. With vector memory, "deletion" may leave residual embeddings that still surface in semantic search. With files, `rm` is authoritative.

**The counterpoint:** user control requires user engagement. If the user never reviews or curates memory, the agent's knowledge drifts. This is the fundamental trade-off: transparency requires maintenance. Organizations that want "set and forget" memory with zero user involvement should use Mem0 or Letta, accepting the opacity cost.

## The Forgetting Problem

None of the three leading memory systems (Claude Code, Mem0, Letta) properly implement *forgetting* -- the systematic decay of irrelevant memories over time:

- **Claude Code**: Silent truncation at 200 lines. Crude, but at least old entries are dropped.
- **Mem0**: Hoards everything. Vector stores grow without bound. No decay function.
- **Letta**: The agent *can* forget, but there is no systematic forgetting curve -- it is up to the agent's discretion on each turn whether to prune.

The Ebbinghaus forgetting curve (1885) shows humans forget most things rapidly and retain only what is reinforced. AI agents need the same: a **relevance decay function** weighted by access frequency, age, and cross-session reinforcement. A memory accessed 50 times in 2 weeks is "active." A memory unaccessed for 180 days should be archived or deleted. Lyra's staleness grading (0-100 score) implements this curve operationally.

## Memory for Agent Fleets

When multiple agents share memory (team orchestration, chapter 30), file-system memory faces a challenge: concurrent writes to the same file produce conflicts. Three patterns address this:

1. **Per-agent memory namespace.** Each agent writes to its own subdirectory (`memory/agent-alpha/`, `memory/agent-beta/`); a shared index aggregates pointers to all agents' memories.

2. **Append-only log with merge.** Agents append learned facts to a shared `memory/journal.md`; a curator subagent periodically merges, deduplicates, and archives the journal into structured topic files.

3. **Git-backed merge.** Treat the memory directory as a git repo. Agents commit their memory changes; conflicts surface as merge conflicts the user resolves. This is the simplest pattern and works well for 2-5 agents.

## Failure Modes and Anti-Patterns

- **Memory bloat.** The index grows to hundreds of lines; relevant memories are unfindable. Fix: consolidate pass at 200-line cap; auto-archive entries unaccessed for > 90 days.
- **Stale memories.** "Shipping on March 5" survives to June. Fix: absolute dates only; staleness grading; verification prompt on load of old memories.
- **Storing what the code says.** "This repo uses FastAPI" is derivable from `pyproject.toml`. Memory should hold only what is non-obvious on a fresh clone.
- **Judgment memories.** "The user is bad at frontend" is not useful and erodes trust. Rule: write what helps future collaboration, not evaluations of the user.
- **Silent truncation.** The agent exceeds the 200-line cap and the newest entries are lost. Fix: the cursor agent must report "index at capacity; running consolidation" rather than silently dropping.
- **No retrieval mechanism.** Loading all memories every session wastes context. Fix: topic-based lazy loading; keep the index small enough that eager-loading it costs < 500 tokens.
- **Memory by accident.** The agent writes to memory on a turn that the user later corrects, creating a contradictory entry. Fix: prefer recent explicit user instructions over old memory entries; always surface the conflict.

---

## When to Use (and When Not to)

**Use** memory files for:

- User preferences the agent should honor across sessions (response style, testing conventions, communication patterns).
- Feedback (corrections and validated choices) with the *why* preserved.
- Project context that will not survive in code: deadlines, initiative rationale, "why are we building this?"
- Pointers to external systems (Linear, Grafana, Slack channels, runbooks).

**Do not** use memory files for:

- Code conventions -- the code and CLAUDE.md are the source of truth.
- Debugging solutions -- they belong in commit messages and test comments.
- Current-task scratch state -- use a todo/plan file; ephemeral by design.
- Secrets -- memory files are plaintext on disk; use a secrets manager.

---

## References

- Claude Code docs, Memory -- https://docs.claude.com/en/docs/claude-code/memory
- Anthropic, "Effective context engineering for AI agents" -- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Anthropic Cookbook, "Context engineering: memory, compaction, and tool clearing" (March 2026) -- https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools
- Cloudflare, "Agents that remember: introducing Agent Memory" -- https://blog.cloudflare.com/introducing-agent-memory/
- "Memory in the Age of AI Agents: A Survey" (arXiv:2512.13564) -- https://arxiv.org/abs/2512.13564
- Letta / MemGPT, "LLMs as Operating Systems" -- https://memgpt.ai/
- Mem0 -- https://mem0.ai/
- Mnemonic: Persistent filesystem-based memory for Claude Code -- https://github.com/zircote/mnemonic
- "I Tested 5 AI Memory Tools So You Don't Have To (2026 Comparison)" -- https://dev.to/fransys/i-tested-5-ai-memory-tools-so-you-dont-have-to-2026-comparison-2ode
- "Memory Is the Unsolved Problem of AI Agents" (dev.to, 2026) -- https://dev.to/jihyunsama/memory-is-the-unsolved-problem-of-ai-agents-heres-why-everyones-getting-it-wrong-4066
