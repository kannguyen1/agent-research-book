# 54 -- SemaClaw: Harness-Engineered General-Purpose Personal Agents

**Definition.** SemaClaw (Midea AIRC, arXiv:2604.11548, April 2026; MIT-licensed code at github.com/midea-ai/SemaClaw) is an open-source multi-agent application framework that positions itself as a step toward **general-purpose personal AI agents through harness engineering**. Its four named contributions -- (1) a DAG-based two-phase hybrid agent-team orchestration, (2) the **PermissionBridge** behavioral-safety system, (3) a three-tier context management architecture anchored by a **SOUL.md** persona partition, and (4) an **agentic wiki skill** for automated personal knowledge-base construction -- together form an opinionated take on what the next-generation personal-agent harness looks like.

## Problem it solves

The rise of OpenClaw in early 2026 ([52-dive-into-open-claw.md](52-dive-into-open-claw.md)) pushed personal AI agents from demo to mass deployment -- millions of users delegating travel planning, multi-step research, and household coordination. Two bottlenecks surfaced immediately:

1. **Orchestration fragility.** Free-form multi-agent chat produces incoherent outputs (the Cognition "don't build multi-agents" argument); purely static pipelines can't adapt to novel tasks. Neither extreme handles real personal tasks.
2. **Trust and persona drift.** Personal agents that forget preferences across sessions, or silently change tone and priorities, erode the long-term relationship that makes the product valuable. OpenClaw ships strong primitives but treats persona and cross-session identity largely as conventions.

SemaClaw argues the harness layer -- not the model -- is where these are solved, and ships a first concrete architecture designed specifically for them.

## Architecture -- the four contributions

```
┌──────────────────────────────────────────────────────────────┐
│              SEMACLAW ARCHITECTURE                             │
│                                                               │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  1. DAG TEAMS (Orchestration)                           │  │
│  │     Two-phase: LLM plans DAG → deterministic scheduler  │  │
│  └────────────────────────────────────────────────────────┘  │
│                         │                                     │
│                         ▼                                     │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  2. PERMISSIONBRIDGE (Safety)                           │  │
│  │     Runtime authorization checkpoints, not LLM gates    │  │
│  └────────────────────────────────────────────────────────┘  │
│                         │                                     │
│  ┌────────────┬────────┴────────┬────────────┐               │
│  │            │                 │            │               │
│  ▼            ▼                 ▼            ▼               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
│  │ SOUL.md  │ │Working   │ │ External │ │ Agentic Wiki │   │
│  │(Identity)│ │ Memory   │ │ Memory   │ │ (KB Skill)   │   │
│  └──────────┘ └──────────┘ └──────────┘ └──────────────┘   │
│                                                               │
│  3. THREE-TIER CONTEXT             4. AGENTIC WIKI            │
└──────────────────────────────────────────────────────────────┘
```

### 1. DAG Teams -- two-phase hybrid orchestration

The central orchestration innovation. A **two-stage** scheme combining dynamic planning with graph-structured execution:

**Stage 1 -- Dynamic Decomposition (LLM):**
An LLM planner emits a task DAG whose nodes are sub-tasks and edges are explicit dependencies. Nodes are typed: search, reason, call-tool, hand-off, permission-required. The DAG is schema-validated before execution proceeds.

**Stage 2 -- Deterministic Scheduling (DispatchBridge):**
A non-LLM scheduler (DispatchBridge) walks the DAG, polling at 300ms intervals:
- Dispatches nodes when all predecessors complete.
- Runs independent branches in parallel (fork-join within DAG constraints).
- Collects partial failures at node granularity -- a node-level failure does not poison the whole plan.
- Supports retry, timeout, and permission-pending states.
- Upstream failure treated as terminal for dependent nodes (prevents cascading poison).

```
┌──────────────────────────────────────────────────────────┐
│              DAG TEAMS EXECUTION MODEL                    │
│                                                           │
│  Task: "Plan next weekend's trip to Kyoto"                │
│                                                           │
│         ┌──────────┐  ┌──────────┐                       │
│         │#1 Search │  │#2 Search │  (parallel)            │
│         │ flights  │  │ hotels   │                       │
│         └────┬─────┘  └────┬─────┘                       │
│              │             │                              │
│         ┌────┴─────────────┴────┐                         │
│         │#3 Read SOUL.md        │ (persona: budget)       │
│         │   + wiki.lookup       │                         │
│         └───────────┬───────────┘                         │
│                     │                                     │
│         ┌───────────┴───────────┐                         │
│         ▼                       ▼                         │
│  ┌──────────────┐       ┌──────────────┐                 │
│  │#4 Filter     │       │#5 Filter     │  (parallel)      │
│  │  flights     │       │  hotels      │                 │
│  └──────┬───────┘       └──────┬───────┘                 │
│         │                      │                          │
│         └──────────┬───────────┘                          │
│                    ▼                                      │
│          ┌──────────────────┐                             │
│          │#6 Draft itinerary│                             │
│          └────────┬─────────┘                             │
│                   │                                       │
│          ┌────────┴─────────┐                             │
│          ▼                  ▼                             │
│   ┌────────────┐    ┌──────────────┐                     │
│   │#7 Book     │    │#8 Send       │  (permission-       │
│   │ flight     │    │ calendar     │   gated; parked     │
│   │ [PARKED]   │    │ invite       │   until token)      │
│   └────────────┘    │ [PARKED]     │                     │
│                     └──────────────┘                     │
│                                                           │
│  Nodes 7 and 8 DO NOT block node 6. Itinerary produced    │
│  while user decides on booking authorization.             │
└──────────────────────────────────────────────────────────┘
```

The key win is **fault locality + observability** with dynamic flexibility. This is the personal-agent analogue of ReWOO ([17-rewoo.md](17-rewoo.md)) and Subagent Delegation ([02-subagent-delegation.md](02-subagent-delegation.md)), tightened for personal-task scale.

### 2. PermissionBridge -- behavioral safety as a runtime primitive

Instead of treating permission as prompt instructions or wrapper policies, PermissionBridge **embeds authorization checkpoints as first-class execution primitives** in the runtime:

```
┌──────────────────────────────────────────────────────────┐
│              PERMISSIONBRIDGE ARCHITECTURE                │
│                                                           │
│  Operation proposed: "send.calendar_invite"               │
│       │                                                  │
│       ▼                                                  │
│  ┌──────────────────────────────────────────────────┐    │
│  │ 1. DETERMINISTIC RISK TIER CHECK                  │    │
│  │    - Operation tier: HIGH (external messaging)    │    │
│  │    - User standing authorization:                 │    │
│  │        • Long-lived: read calendar ✓              │    │
│  │        • Bounded: none                           │    │
│  │        • Bundled: none                           │    │
│  │    → NO STANDING AUTHORIZATION FOUND              │    │
│  └──────────────────────┬───────────────────────────┘    │
│                         │                                │
│                         ▼                                │
│  ┌──────────────────────────────────────────────────┐    │
│  │ 2. NODE PARKED                                    │    │
│  │    - DAG node flagged "requires_permission"       │    │
│  │    - Scheduler parks node (does not block DAG)    │    │
│  │    - Other independent nodes continue             │    │
│  │    - Authorization request dispatched to user     │    │
│  └──────────────────────┬───────────────────────────┘    │
│                         │                                │
│                         ▼                                │
│  ┌──────────────────────────────────────────────────┐    │
│  │ 3. AUTHORIZATION RECEIVED                         │    │
│  │    - User approves calendar send for this task    │    │
│  │    - Token injected into node's execution context  │    │
│  │    - Node unparked, executed immediately          │    │
│  └──────────────────────────────────────────────────┘    │
│                                                           │
│  KEY PROPERTIES:                                          │
│  - Check is deterministic (not LLM). Cannot be gamed.     │
│  - Authorization modes: long-lived, bounded (approve-     │
│    once), bundled (pre-auth pattern for N minutes).       │
│  - Parked nodes don't block the DAG.                      │
└──────────────────────────────────────────────────────────┘
```

This is the same philosophical bet as Permission Modes ([06-permission-modes.md](06-permission-modes.md)) and Hooks ([05-hooks.md](05-hooks.md)), elevated from "configure in settings.json" to "schema-declared on every action at runtime."

### 3. Three-tier context architecture (with SOUL.md)

Context in SemaClaw spans three layers with distinct lifecycles:

```
┌──────────────────────────────────────────────────────────────┐
│            THREE-TIER CONTEXT ARCHITECTURE                    │
│                                                               │
│  TIER 1: Compressed Working Memory (short-lived)              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  - Survives within a single DAG run                     │  │
│  │  - 75% auto-compression threshold                       │  │
│  │  - Equivalent to Orion-Code context engine L3-L4        │  │
│  │  - Discarded after task completion                      │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                               │
│  TIER 2: Retrieval-Based External Memory (durable)            │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  - Episodic and semantic content                        │  │
│  │  - Indexed for similarity retrieval                     │  │
│  │  - MEMORY.md + rolling diary (hybrid retrieval)         │  │
│  │  - Three-level retrieval degradation:                   │  │
│  │      semantic → keyword → full scan                     │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                               │
│  TIER 3: Persona Partition — SOUL.md (permanent, protected)   │
│  ┌────────────────────────────────────────────────────────┐  │
│  │  - Agent identity, role, tone, conventions              │  │
│  │  - Human-authored AND agent-amended                     │  │
│  │  - Loaded into EVERY session; NEVER compacted           │  │
│  │  - Version-controlled (git-tracked)                     │  │
│  │  - Hard size cap; strict "identity only" scope          │  │
│  │  - Separate from workspace directory (project context)  │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

SOUL.md is SemaClaw's operational answer to the identity-drift problem. It is cousin to Memory Files ([09-memory-files.md](09-memory-files.md)) but narrower: not "everything the agent remembers," just "who the agent *is*." That boundary keeps SOUL.md small, stable, and trustworthy. It is the architectural defense against the "your agent slowly becomes a different person over 50 sessions" problem.

### 4. Agentic wiki skill -- automated personal knowledge base

An always-on background skill that watches the session stream and promotes durable facts -- decisions, preferences, people, recurring tasks -- into a user-private knowledge wiki:

```
┌──────────────────────────────────────────────────────────┐
│              AGENTIC WIKI LIFECYCLE                       │
│                                                           │
│  SESSION STREAM (continuous)                              │
│       │                                                  │
│       ▼                                                  │
│  ┌──────────────────────────────────────────────────┐    │
│  │ FACT EXTRACTION (background)                      │    │
│  │  - Watches conversation for durable statements    │    │
│  │  - "User prefers Kyoto over Osaka for culture"    │    │
│  │  - "Recurring task: Friday investor update"       │    │
│  │  - "Contact: Alice (PM), prefers Slack DMs"       │    │
│  └──────────────────────┬───────────────────────────┘    │
│                         │                                │
│                         ▼                                │
│  ┌──────────────────────────────────────────────────┐    │
│  │ WIKI ENTRY CREATED (Markdown file)                │    │
│  │  - Diffable and editable by user                  │    │
│  │  - Cited back to conversation turn of origin      │    │
│  │  - TTL: decays unless refreshed by re-use         │    │
│  │  - Organized by topic, not by time                │    │
│  └──────────────────────┬───────────────────────────┘    │
│                         │                                │
│                         ▼                                │
│  ┌──────────────────────────────────────────────────┐    │
│  │ FUTURE RETRIEVAL                                 │    │
│  │  - Wiki entries take precedence over general      │    │
│  │    memory (personal facts > generic retrieval)    │    │
│  │  - Loaded on-demand, not pre-loaded               │    │
│  └──────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

The wiki is a "vibe learning" system: human and agent co-edit knowledge; the wiki learns what matters through use.

## Four-mode task scheduling

SemaClaw classifies tasks into four execution modes, matching execution cost to task complexity:

| Mode | Cost | Example | Execution |
|------|------|---------|-----------|
| **Pure notification** | 0 tokens | "Remind me at 3pm" | No LLM call, just cron trigger |
| **Pure script** | 0 LLM tokens | "Sort this CSV" | Deterministic code, no model |
| **Pure agent** | Full LLM | "Plan my trip to Kyoto" | DAG Teams orchestration |
| **Hybrid script+agent** | Partial | "Search flights, filter on budget" | Script for search, agent for filter |

This classification prevents the common anti-pattern of routing a 0-token task through a full LLM pipeline.

## Open problems (the paper's intellectual honesty)

The paper's Section 4 candidly lists five unsolved problems:

1. **Persistent identity vs. virtual agents:** SOUL.md identity drifts over time; agent rosters are rigid. The tension between stable identity and adaptive behavior is unsolved.
2. **Can harness engineering substitute for model capability?** An unverified working hypothesis: mid-tier model + excellent harness ≈ top-tier model + no harness. SemaClaw assumes this is true but has not demonstrated it.
3. **Memory ownership and privacy:** Human-agent co-created knowledge has unclear legal/ethical ownership. Who owns the wiki entries the agent wrote from conversation with you?
4. **Stateful harness plugins:** Knowledge-base plugins modify the harness itself, requiring a different permission model than stateless tools. Plugin state management is an open design problem.
5. **Community ecosystem governance:** Cross-operator agent authentication, capability discovery, and trust propagation are unsolved for decentralized agent communities.

## Lyra relevance

SemaClaw's architecture maps directly onto several Lyra design concerns:

1. **DAG Teams for research planning.** Lyra's research tasks have complex dependency structures. DAG Teams' two-phase approach (LLM plans DAG, scheduler executes) is a natural fit for research workflows where some sub-tasks depend on others and independent branches can run in parallel.
2. **PermissionBridge for research tool safety.** Lyra's Write, Execute, and external-messaging tools should route through a deterministic permission checkpoint -- not an LLM deciding whether the operation is safe.
3. **SOUL.md for Lyra's research identity.** Lyra needs a stable research persona: methodology preferences, domain expertise, citation standards, caution thresholds. SOUL.md is the right pattern: a small, version-controlled identity file that persists across sessions and is never compacted.
4. **Agentic wiki for research knowledge management.** Lyra's research findings should auto-populate a personal wiki, cited to sources, with TTL decay. The wiki separates durable knowledge from ephemeral conversation.
5. **Four-mode scheduling for research cost control.** Lyra should route trivial operations (fact lookups, date calculations) to pure-script or hybrid modes, reserving full-agent mode for genuine research complexity.

## Comparison with peers

| Feature | SemaClaw | OpenClaw | Hermes Agent | Deep Agents |
|---------|----------|----------|--------------|-------------|
| **Orchestration** | DAG Teams (2-phase) | Plugin-defined (flexible) | Single-agent loop | LangGraph state graph |
| **Safety** | PermissionBridge (runtime) | Plugin hooks (25 events) | Permissive by default | HITL middleware |
| **Identity** | SOUL.md (permanent) | Conventions | USER.md + MEMORY.md | Memory middleware |
| **Learning** | Wiki (knowledge base) | Configuration | Skill auto-generation | Memory middleware |
| **Target** | General-purpose personal | General-purpose personal | Continual-learning personal | Framework for any agent |
| **Multi-agent** | Central (DAG dispatch) | Plugin-flexible | Single-agent only | Subagent middleware |

## Failure modes and anti-patterns

- **DAG hallucination.** The planner emits edges that don't encode real dependencies, or misses critical ones. Mitigation: schema validation on the DAG; runtime detection of data-dependency violations; replanner for detected cycles and orphans.
- **PermissionBridge bypass via prompting.** If the checkpoint is implemented as "LLM decides if operation is allowed" instead of runtime enforcement, the entire safety property collapses. Discipline: the check is runtime-enforced, never a model decision.
- **SOUL.md bloat.** Treating SOUL.md as "everything about the user" turns it into a general memory store. Discipline: hard size cap; strict "identity + conventions only" scope; separate from general memory.
- **Wiki pollution.** The agentic wiki may promote a misheard fact. Mitigation: diffable entries; user-visible surface; TTL decay on unrefreshed items; source-turn citation.
- **DAG + permission deadlock.** A node parked on permission blocks downstream nodes. Mitigation: scheduler treats permission-pending as non-terminal; parallelizes around parked nodes; explicit time-out with escalation.
- **Two-phase cost on trivial tasks.** The LLM-plan step pays an upfront cost that small tasks don't need. Mitigation: confidence-gated "skip DAG" path for trivial tasks; four-mode scheduling routes simple tasks to pure-script.

## When to use (and when not to)

**Use** SemaClaw-style harness when:
- You are building a **personal** agent product (vs. ops, research, coding).
- Cross-session identity and relationship continuity matter -- the agent is a companion, not a tool.
- Tasks are non-trivial and benefit from parallelism + fault locality.
- You want permission enforcement that's provably not gamable by the model.

**Don't** use it when:
- The problem is single-shot Q&A -- DAG Teams overhead isn't justified.
- The agent's role is one-off and has no persona to preserve.
- You need a fully-managed SaaS; SemaClaw is a framework, not a product.
- Your primary concern is multi-agent research infrastructure -- SemaClaw is designed for personal tasks, not research pipelines.

## References

- SemaClaw paper: arXiv:2604.11548 (April 2026). https://arxiv.org/abs/2604.11548
- SemaClaw GitHub (Midea AIRC, MIT licensed). https://github.com/midea-ai/SemaClaw
- npm package: `semaclaw`
- OpenClaw -- direct predecessor and contrast. https://github.com/openclaw/openclaw
- *Externalization in LLM Agents: A Unified Review* -- arXiv:2604.08224.
- *M-star: Every Task Deserves Its Own Memory Harness* -- arXiv:2604.11811.
- Related files: [02-subagent-delegation.md](02-subagent-delegation.md), [04-skills.md](04-skills.md), [05-hooks.md](05-hooks.md), [06-permission-modes.md](06-permission-modes.md), [09-memory-files.md](09-memory-files.md), [17-rewoo.md](17-rewoo.md), [20-metagpt-role-based-workflows.md](20-metagpt-role-based-workflows.md), [42-langchain-deep-agents.md](42-langchain-deep-agents.md), [52-dive-into-open-claw.md](52-dive-into-open-claw.md), [55-hermes-agent-self-improving.md](55-hermes-agent-self-improving.md).
