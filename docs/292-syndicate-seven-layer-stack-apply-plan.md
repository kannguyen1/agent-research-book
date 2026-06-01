# 292 -- Syndicate: Architecture of a Multi-Agent Orchestration Substrate

**Anchors.** Syndicate -- multi-agent collaboration / orchestration framework providing a reusable orchestration substrate ([projects/syndicate](../projects/syndicate/)). Companion: [121-multi-agent-coordination-patterns](121-multi-agent-coordination-patterns.md), [189-recursive-multi-agent-systems](189-recursive-multi-agent-systems.md), [193-recursive-world-organizations-synthesis](193-recursive-world-organizations-synthesis.md), [251-multi-agent-teams-2026-synthesis](251-multi-agent-teams-2026-synthesis.md). Synthesis anchors: [225](225-agent-era-scaling-synthesis.md), [250](250-anthropic-agent-teams.md), [258](258-agent-protocol-stack-synthesis-2026.md), [263](263-production-agent-runtime-synthesis-2026.md), [268](268-agent-operations-synthesis-2026.md), [273](273-agent-security-synthesis-2026.md).

**One-line definition.** Syndicate is the **multi-agent orchestration substrate** that turns the consensus 2026 architecture (lead-and-spokes hierarchical with structured channels per [251](251-multi-agent-teams-2026-synthesis.md)) into a reusable framework other projects deploy on top of. Its architecture implements: the lead-and-spokes default pattern for team formation, structured communication channels (shared task list + mailbox + plan approvals) as the primary comms mechanism instead of free-form GroupChat, MAST-aware observability (every team trace tagged for failure-mode classification per cluster-1/2/3), recursive multi-agent depth bounded by bright-line gates, and a hybrid runtime abstraction layer that enables cross-runtime team composition (LangGraph orchestrator + AutoGen actors + Agent Teams parallel workers + A2A cross-vendor peers) -- all sharing the `harness_core/protocols/` package as the communication substrate.

---

## 1. Core Architecture

### 1.1 Lead-and-Spokes Default Pattern

The lead-and-spokes pattern is the default team structure. It replaces the free-form GroupChat pattern that dominated 2024 multi-agent systems and was demonstrated by MAST to be the primary source of coordination failures:

```
[Team Lead]  ← orchestrator, planner, aggregator
    │
    │  Structured channels:
    │
    ├── [Shared Task List]  ← the single source of truth for work items
    │       │                  Lead creates tasks; teammates claim and execute
    │       │                  Status: TODO → IN_PROGRESS → DONE → VERIFIED
    │       │
    ├── [Mailbox]  ← point-to-point messages between members
    │       │          Structured message types: plan_proposal, plan_approval,
    │       │          finding_report, clarification_request, handoff
    │       │
    └── [Plan Approvals]  ← lead reviews and approves/disapproves teammates' plans
            │                 before execution begins
            │
    ┌───────┬───────┬───────┬───────┐
    │       │       │       │       │
[Spoke 1] [Spoke 2] [Spoke 3] [Spoke N]
```

**Why structured channels instead of GroupChat:**
- MAST cluster-2 failures (coordination failures -- deadlock, starvation, thrashing, coherence collapse, authority conflict) occur primarily in free-form GroupChat where agents talk past each other, issue conflicting commands, or get stuck in infinite debate loops.
- Structured channels eliminate these failures by construction: the shared task list prevents duplicate work, the mailbox provides clear sender/receiver semantics (no "who was that message for?"), and plan approvals enforce a hierarchical authority structure that prevents authority conflicts.
- The design follows the MAST recommendation: "Structured channels (shared task list + mailbox + plan approvals) as primary comms; free-form chat only for unstructured exploration, and even then bounded by a moderator."

### 1.2 Team Formation and Lifecycle

```
[Team Formation Request]  ← {goal, required_capabilities, budget, depth_limit}
        │
        ▼
[Capability Discovery]  ← query AGNTCY registry for agents with required capabilities
        │
        ▼
[Team Assembly]  ← select agents by: capability match + trust tier + availability + cost
        │
        ▼
[Team Initialization]
        │
        ├── [Lead Agent Spawn]  ← orchestrator with full context
        ├── [Shared Task List Init]  ← lead populates with decomposed tasks from plan
        ├── [Mailbox Init]  ← per-member mailbox channels
        └── [Spoke Agents Spawn]  ← each in isolated worktree/container
        │
        ▼
[Team Execution]  ← lead monitors, reallocates, escalates as needed
        │
        ├── [Periodic Sync]  ← lead aggregates progress from spokes
        ├── [Deadlock Detection]  ← monitor for stalled tasks, no-progress spokes
        ├── [Reallocation]  ← reassign stalled tasks to different spokes
        └── [Escalation]  ← escalate unresolved issues to human
        │
        ▼
[Team Teardown]
        │
        ├── [Output Aggregation]  ← lead synthesizes all spoke outputs
        ├── [Verification]  ← cross-channel verifier on aggregated output
        ├── [Resource Cleanup]  ← remove worktrees, containers, stop agents
        └── [Trace Archive]  ← persist team trace for postmortem and future learning
```

### 1.3 Recursive Multi-Agent Depth Management

Syndicate supports recursive multi-agent structures (teams within teams), but bounds them by depth:

```
[Depth 0: Root Orchestrator]
        │
        ├── [Depth 1: Sub-Team Lead A]  ← spawned by Root
        │       ├── [Depth 2: Spoke A1]
        │       └── [Depth 2: Spoke A2]
        │
        └── [Depth 1: Sub-Team Lead B]
                ├── [Depth 2: Spoke B1]
                └── [Depth 2: Sub-Team Lead C]  ← spawned by B
                        └── [Depth 3: Spoke C1]  ← max depth (configurable)
```

**Depth management rules:**
- Maximum depth is configurable (default: 3). Exceeding the depth limit triggers a bright-line escalation.
- Each level of nesting adds coordination overhead: more communication, more aggregation, more potential for failure propagation.
- The depth limit exists because recursive multi-agent systems without depth bounds are known to exhibit unbounded coordination costs and emergent pathological behaviors ([189-recursive-multi-agent-systems](189-recursive-multi-agent-systems.md)).
- When a task requires depth beyond the limit, it is decomposed differently (broader tasks at higher depth) rather than exceeding the limit.

### 1.4 Hybrid Runtime Abstraction

Syndicate's key architectural contribution is the runtime abstraction layer that enables cross-runtime team composition:

```
[Syndicate Orchestration Layer]
        │
        │  The syndicate runtime abstracts over:
        │
        ├── [LangGraph Runtime]  ← for state-machine workflows (research, audit)
        │                             Lead and spokes are LangGraph nodes
        │
        ├── [AutoGen v0.4 Runtime]  ← for event-driven actor patterns
        │                                Lead and spokes are AutoGen agents on a message bus
        │
        ├── [Agent Teams Runtime]  ← for parallel review (code review, threat modeling)
        │                              Uses Anthropic Agent Teams lead-and-spokes
        │
        ├── [A2A Runtime]  ← for cross-vendor peers
        │                      Agents from different frameworks communicate via A2A
        │
        └── [CrewAI Runtime]  ← for declarative role-playing crews
```

The runtime abstraction works because all runtimes are adapted through `harness_core/runtime/*_adapter.py` and all communication uses `harness_core/protocols/` (A2A for inter-agent task submission, NATS for pub/sub events, AGNTCY for discovery). The orchestration layer does not need to know which runtime each agent uses -- it only needs to know the agent's A2A endpoint and capabilities.

---

## 2. Component Breakdown by Seven-Layer Stack

### L1 -- Foundation

Standard `harness_core/foundation/`. Permission Bridge with per-team scope -- each team member has a permission context scoped to the team's task. Bright-line gates: RECURSIVE_DEPTH_EXCEEDED (escalate, do not proceed), CROSS_VENDOR_INVOKE (requires explicit approval for cross-runtime communication), MEMORY_PROMOTE (untrusted memory from spoke to lead requires approval), TEAM_DISSOLVE (requires lead confirmation).

### L2 -- Capability (Orchestration-Native)

- **Pretraining (A1):** The lead orchestrator uses a model with strong planning and coordination capabilities (Sonnet 4.6 or Opus 4.5). Spoke agents use models appropriate to their tasks (domain-specific). The orchestrator model is more important for team success than any individual spoke model -- a good orchestrator with mediocre spokes outperforms a mediocre orchestrator with good spokes.
- **Test-Time Compute (A2):** High TTC for lead's planning and aggregation. Standard TTC for spokes' domain work.
- **Trajectory Budget (A3):** Team-level trajectory budget is the sum of all members' trajectories plus coordination overhead. Budget allocated per-member with lead having override authority for reallocation.
- **Multi-Agent (A4):** Syndicate IS the multi-agent layer. Team formation, structured communication, depth management, and teardown are its core capabilities. Trained orchestrator support (Puppeteer-shape RL on orchestration traces) for optimized team coordination.
- **Verifier (V):** Cross-channel verifier mandatory at integration boundary (where spoke outputs are aggregated). The lead serves as the primary aggregator; the verifier is a second pass by a model from a different family.

### L3 -- Protocol Stack (Multi-Runtime Communication Substrate)

- **MCP** ([256](256-mcp-2025-2026-evolution.md)): Shared task list MCP, mailbox MCP, plan-approval MCP. These are the MCP implementations of the structured channels.
- **A2A** ([254](254-a2a-protocol-deep-dive.md)): Every team member is A2A-addressable. Cross-vendor team composition is possible because A2A provides a runtime-agnostic task-submission protocol. The lead communicates with spokes via A2A regardless of the spokes' runtime.
- **AGNTCY** ([255](255-agntcy-oasf-acp-deep-dive.md)): Team-member discovery via AGNTCY registry. Agents are discovered by capability and trust tier. OASF manifests describe what each agent can do.
- **NATS + Tailscale** ([253](253-tailscale-nats-mesh-for-distributed-agents.md)): NATS pub/sub for inter-member communication, with subjects routed by team/role/message-kind. JetStream for durable message delivery (ensures no message is lost if a spoke restarts).
- **SKILL.md + Marketplace** ([257](257-agent-skill-marketplace-landscape.md)): Orchestration skills via argus. Team-formation strategies, coordination patterns, and aggregation techniques as portable skills.
- **Routines + Agent Teams** ([252](252-routines-pattern-for-self-hosted-agents.md), [250](250-anthropic-agent-teams.md)): Syndicate is the native implementation of both. Routines fire team-formation workflows. Agent Teams is one of the supported runtime patterns.

### L4 -- Runtime (Hybrid Abstraction Layer)

The runtime abstraction layer is Syndicate's core architectural contribution:

```python
# syndicate orchestrator interface
class TeamOrchestrator:
    def form_team(self, spec: TeamSpec) -> Team:
        """Assemble a team from agents discovered via AGNTCY."""
        
    def assign_task(self, team: Team, task: Task) -> None:
        """Assign a task to the shared task list."""
        
    def monitor(self, team: Team) -> TeamStatus:
        """Monitor team progress; detect deadlocks, staleness."""
        
    def aggregate(self, team: Team) -> TeamOutput:
        """Aggregate spoke outputs; verify; synthesize."""
        
    def dissolve(self, team: Team) -> None:
        """Teardown team; cleanup resources; archive traces."""
```

The orchestrator implementation is runtime-agnostic. It uses `harness_core/protocols/a2a/` for all inter-agent communication and `harness_core/protocols/nats_transport/` for all pub/sub events. The choice of runtime for individual agents is transparent to the orchestrator.

### L5 -- Security (MAST Cluster-2 Mitigation)

- **MAST cluster-2 mitigation (Coordination Failures):**
  - Structured channels enforced by construction (shared task list, mailbox, plan approvals -- no free-form GroupChat).
  - Authority hierarchy: the lead has final authority over task assignments and plan approvals. No dual-authority conflicts.
  - Deadlock detection: if no spoke has progressed in the last N seconds, the lead intervenes (reassigns tasks, escalates to human, or dissolves the team).
  - Recursive depth limits prevent unbounded coordination cost growth.
- **Cross-channel verifier:** Mandatory at team integration boundary (where spoke outputs are aggregated).
- **Per-member isolation:** Worktree + container per team member. Members cannot access each other's filesystems or memory partitions.
- **Memory tier isolation:** Untrusted memory from a spoke cannot promote to trusted tier without explicit lead approval and bright-line gate.
- **Bright-line gates:** RECURSIVE_DEPTH_EXCEEDED, CROSS_VENDOR_INVOKE, MEMORY_PROMOTE, TEAM_DISSOLVE, SPOKE_REPLACE (replacing a malfunctioning spoke during execution).

### L6 -- Operations (MAST-Aware SRE)

- **MAST-Aware Observability:** Every team trace is tagged for MAST classification. HIR events track: team-formation events, task-assignment events, spoke-progress events, inter-spoke communication events, aggregation events, and team-dissolution events. The trace enables post-hoc MAST failure-mode classification.
- **Evaluation:** Per-team-pattern eval suite (from MultiAgentBench / MARBLE). Team-success-rate as the primary SLI. Per-pattern efficacy (how well does lead-and-spokes perform vs other patterns for the same task?).
- **Durability:** LangGraph checkpointer per team (team state persisted). Saga pattern for multi-step orchestration (team formation → execution → aggregation → teardown, with compensating actions for each step).
- **SRE:** SLO on team-success-rate. Runbooks for cluster-1/2/3 failures per MAST taxonomy. Runbook for: team deadlock (lead intervention → human escalation), spoke failure (replace spoke with backup), orchestrator failure (standby lead takes over from checkpoint).

### L7 -- Compliance

- **SOC 2 Type II:** For commercial deployment.
- **EU AI Act:** Tier classification per use case. Multi-agent systems introduce additional transparency requirements (the user must understand that multiple AI agents are coordinating).
- **MAST-cluster-rate reporting** in compliance documentation: how often do MAST cluster-1/2/3 failures occur? What mitigations are in place? This is load-bearing for EU AI Act Art. 15 (accuracy, robustness, and cybersecurity).

---

## 3. Integration Patterns

### 3.1 Project → Syndicate (Team Formation)
```
Project needs multi-agent team → Syndicate: form_team({goal, capabilities, budget})
→ Syndicate discovers agents via AGNTCY → assembles team → initializes structured channels
→ Returns Team handle → project monitors via Syndicate API → receives aggregated output on completion
```

### 3.2 Cross-Runtime Team Composition
```
Lead (LangGraph) → A2A: assign_task → Spoke 1 (AutoGen v0.4 actor)
Lead (LangGraph) → A2A: assign_task → Spoke 2 (OpenAI Agents SDK agent)
Lead (LangGraph) → A2A: assign_task → Spoke 3 (External agent via A2A)
All spokes communicate results back via A2A task completion → Lead aggregates
```

---

**One-line takeaway.** Syndicate is the multi-agent orchestration substrate that replaces the chaotic GroupChat pattern of 2024 with structured, MAST-safe team coordination -- it enforces lead-and-spokes hierarchy with three structured channels (shared task list for work assignment, mailbox for point-to-point messages, plan approvals for authority enforcement), bounds recursive team depth with bright-line gates to prevent unbounded coordination cost, provides a runtime abstraction layer that composes agents across LangGraph, AutoGen, Agent Teams, and A2A through the shared `harness_core/protocols/` communication substrate, and instruments every team trace for MAST failure-mode classification so that coordination failures are detectable, classifiable, and mitigatable -- the architectural insight from MAST is that most multi-agent failures are coordination failures (cluster-2), and they are prevented by structured channels and authority hierarchies, not by better individual agents.
