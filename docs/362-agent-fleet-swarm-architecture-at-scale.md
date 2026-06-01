# 362 — Agent Fleet & Swarm Architecture at Scale: Orchestrating 1000+ Agents

**One-line definition.** Agent fleet architecture is the discipline of scaling from single-agent execution to massive parallel agent fleets — with DAG-based orchestration, squad topology, latent-space inter-agent communication, and zero-trust federation — because a Principal who can only run one agent at a time is a Principal whose platform has a throughput ceiling of 1.

**Why this chapter exists.** Lyra's fleet subsystem (lyra-agent-swarm, lyra-colony, lyra-emergent-coord, lyra-recursive-link) represents the most advanced multi-agent orchestration architecture in existence: fan-out across hundreds of agents, squad organization with role specialization (PM → Architect → Engineer → QA), RecursiveLink latent-space communication achieving 75.6% token reduction, DAG-based dependency resolution, and a real-time fleet dashboard. This chapter deconstructs the architecture of scale.

---

## 1. The Fleet Thesis

### 1.1 Why Single Agents Hit a Wall

```
THE SINGLE-AGENT CEILING:

  One agent can:
  ├── Analyze 1 codebase at a time (~10-50 files)
  ├── Run 1 tool at a time (sequential execution)
  ├── Hold 1 context (~200K tokens)
  ├── Make 1 decision at a time (single threaded)
  └── Complete 1 task at a time

  But real Principal-level work requires:
  ├── Analyzing 12 microservices simultaneously (code audit)
  ├── Running 200 unit tests in parallel (test generation)
  ├── Comparing 50 supplier contracts side-by-side (procurement)
  ├── Migrating 1000 files from JavaScript to TypeScript (refactoring)
  └── Researching a topic across 30+ papers simultaneously

  THE MATH:
    1 agent × 1 task at a time = 8 tasks per day
    32 agents × parallel execution = 256 tasks per day
    → 32× throughput. Not 32× cost (agents share infrastructure).

THE FLEET THESIS:
  Don't make one agent smarter. Deploy many agents in parallel.
  One orchestrator decomposes the problem into a DAG of sub-tasks.
  Squads execute sub-tasks in parallel with role specialization.
  Results are aggregated, verified, and synthesized.
  The orchestrator never does the work — it coordinates the workers.
```

### 1.2 The Fleet Topology

```
┌──────────────────────────────────────────────────────────────────────┐
│                     LYRA FLEET TOPOLOGY                                │
│                                                                       │
│  FLEET (1 per major objective)                                        │
│  ├── Lead Orchestrator                                                │
│  │   ├── Task Decomposer: "Refactor microservices" → DAG of 300 tasks │
│  │   ├── Dependency Resolver: Task 47 must complete before Task 48    │
│  │   ├── Resource Allocator: 32 agents, 4 squads, assign optimally    │
│  │   ├── Result Aggregator: Collect squad outputs, synthesize         │
│  │   └── Health Monitor: Detect stalled agents, reassign tasks        │
│  │                                                                    │
│  ├── SQUADS (1-N, each with role specialization)                      │
│  │   ├── Squad Lead: Specialist orchestrator for one sub-problem      │
│  │   ├── PM Agent: Define scope, acceptance criteria, dependencies    │
│  │   ├── Architect Agent: Design the solution structure               │
│  │   ├── Engineer Agents (3-12): Execute implementation tasks         │
│  │   ├── Test Agent: Verify outputs, run test suites                  │
│  │   ├── Review Agent: Cross-check squad outputs for consistency      │
│  │   └── Squad Memory: Shared context bus within the squad            │
│  │                                                                    │
│  ├── WORKER POOL (hot standby)                                        │
│  │   ├── Idle agents waiting for task assignment                      │
│  │   ├── Pre-warmed worktrees (no cold start)                         │
│  │   └── Model slot reservations (guaranteed capacity)                │
│  │                                                                    │
│  └── FLEET MEMORY (cross-squad)                                       │
│      ├── Shared knowledge graph (what has the fleet discovered?)       │
│      ├── Gossip protocol (squads share findings asynchronously)        │
│      └── Collective memory: what the fleet learned, forever            │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. The DAG Orchestration Engine

### 2.1 Task Decomposition and Dependency Resolution

```python
class FleetOrchestrator:
    """Decompose objectives into DAGs of tasks with dependency resolution.
    
    Lyra implementation: lyra-agent-swarm/fleet_orchestrator.py
    """
    
    def decompose(self, objective: str, context: dict) -> TaskDAG:
        """Break down a major objective into a dependency graph."""
        
        # Step 1: Decompose the objective into sub-tasks
        # "Refactor all microservices to async" →
        #   ├── Audit: Identify all sync endpoints across 12 services
        #   ├── Design: Async patterns for each service
        #   ├── Implement: Convert endpoints to async (per-service)
        #   ├── Test: Verify async behavior (per-service)
        #   ├── Review: Cross-service consistency check
        #   └── Deploy: Rolling deployment with canary validation
        
        sub_tasks = self.decomposer.decompose(objective, context)
        
        # Step 2: Build dependency graph
        # "Implement Service B" depends on "Design Service B"
        # "Deploy" depends on "Test ALL services" AND "Review"
        # "Review" depends on "Implement ALL services"
        
        dag = TaskDAG()
        for task in sub_tasks:
            dag.add_node(task)
        
        for task in sub_tasks:
            deps = self.resolver.resolve_dependencies(task, sub_tasks)
            for dep in deps:
                dag.add_edge(dep, task)  # dep must complete before task
        
        # Step 3: Identify parallelism opportunities
        # "Implement Service A", "Implement Service B", ... → ALL parallel
        # "Test Service A", "Test Service B", ... → ALL parallel (after respective implements)
        
        dag.identify_parallel_groups()
        
        return dag
    
    def allocate(self, dag: TaskDAG, resources: FleetResources) -> Allocation:
        """Assign tasks to squads and agents optimally."""
        
        allocation = Allocation()
        
        # Critical path tasks → most capable agents (Opus)
        # Leaf tasks → standard agents (Sonnet)
        # Simple tasks → cheapest agents (Haiku)
        
        for task in dag.topological_order():
            if task.on_critical_path:
                agent = resources.best_agent(required="reasoning")
            elif task.complexity < 3:
                agent = resources.cheapest_agent()
            else:
                agent = resources.available_agent()
            
            allocation.assign(task, agent)
        
        return allocation
```

### 2.2 The Fleet Dashboard

```
┌─ Lyra Fleet Dashboard ─────────────────────────────────────────────┐
│ Fleet: refactor-fleet-01  │  Uptime: 02:34:12  │  Status: ACTIVE  │
├────────────────────────────────────────────────────────────────────┤
│ ╔══════════════════════╗  ╔══════════════════════════════════════╗ │
│ ║     FLEET STATS      ║  ║         TASK PROGRESS               ║ │
│ ╠══════════════════════╣  ╠══════════════════════════════════════╣ │
│ ║ Agents:   24/32      ║  ║ ████████████░░░░░░  62% (186/300)  ║ │
│ ║ Active:   18         ║  ║ Completed:  156     Failed:   8     ║ │
│ ║ Idle:      6         ║  ║ Running:     22     Queued:  114   ║ │
│ ║ Squads:    4         ║  ║                                      ║ │
│ ╠══════════════════════╣  ╠══════════════════════════════════════╣ │
│ ║ Avg Task Time: 47s   ║  ║ Cost: $3,247     Est Remain: $1,892 ║ │
│ ║ Success Rate:  94.3% ║  ║ Tokens: 2.1M     Est Remain: 1.3M  ║ │
│ ║ Bottlenecks:   None  ║  ║ Efficiency: 87%  (active/total)    ║ │
│ ╚══════════════════════╝  ╚══════════════════════════════════════╝ │
├────────────────────────────────────────────────────────────────────┤
│ SQUAD STATUS                                                        │
│ Squad Alpha (api-refactor):  ████████████████  92%  │ Lead: Active │
│ Squad Beta  (db-migration):  ██████████░░░░░░  58%  │ Lead: Active │
│ Squad Gamma (test-coverage): ████████████████  95%  │ Lead: IDLE   │
│ Squad Delta (docs-update):   ████░░░░░░░░░░░░  21%  │ Lead: Active │
├────────────────────────────────────────────────────────────────────┤
│ RECENT EVENTS                                                       │
│ [14:32:14] Squad Gamma completed: test-coverage (187 tests, 94.1%) │
│ [14:31:47] Agent-12 reassigned: db-migration → Squad Beta          │
│ [14:30:02] Bottleneck detected: Squad Delta blocked by Squad Beta   │
│ [14:29:18] Squad Beta agent-07 recovered from stall (Pivot/Refine)  │
└────────────────────────────────────────────────────────────────────┘
```

---

## 3. RecursiveLink: Latent-Space Inter-Agent Communication

### 3.1 The Communication Cost Problem

```
WHY AGENTS CAN'T JUST TALK TO EACH OTHER:

  Traditional inter-agent communication: "I'll send you my full context."
  
  Agent A: "I analyzed the payment service. Here's my 15,000-token analysis."
  Agent B: reads 15,000 tokens. "Got it. Here's my 12,000-token response."
  Agent C: reads both. "Adding my 10,000-token analysis."
  
  N agents × verbose communication = O(N²) token explosion.
  4-squad fleet with 3 messages each = 120K+ tokens just in communication.
  
  This is why most multi-agent systems collapse beyond 3-4 agents.
```

### 3.2 RecursiveLink Architecture

```python
class RecursiveLink:
    """Latent-space agent communication achieving 75.6% token reduction.
    
    Based on: RecursiveMAS (2026)
    Lyra implementation: lyra_recursive_link/
    
    THE INSIGHT:
      Don't send raw text. Send a compressed latent representation.
      Each agent encodes its findings into a compact embedding.
      Receiving agents decode only what's relevant to their task.
      
      Result: 1,000 tokens of latent representation carries the
      information of ~4,100 tokens of raw text → 75.6% reduction.
    """
    
    def encode(self, agent_output: str, context: dict) -> LatentMessage:
        """Compress agent output into latent representation."""
        # Extract key findings, decisions, and open questions
        # Encode as structured latent vector (not raw text)
        key_points = self._extract_key_points(agent_output)
        
        return LatentMessage(
            agent_id=context["agent_id"],
            findings=key_points["findings"],       # What was discovered
            decisions=key_points["decisions"],     # What was decided
            assumptions=key_points["assumptions"], # What was assumed
            questions=key_points["questions"],     # What remains open
            confidence=key_points["confidence"],   # How certain
            embedding=self._encode_latent(key_points),  # For semantic routing
            token_count=len(key_points) * 250,     # ~1K tokens vs ~4.1K
        )
    
    def decode(self, message: LatentMessage, task_context: dict) -> str:
        """Decode latent message, extracting only what's relevant."""
        # Agent B only needs to know about findings relevant to ITS task
        relevant = self._filter_relevant(message, task_context)
        
        # Expand back to natural language, but only the relevant parts
        return self._generate_summary(relevant, task_context)
    
    def broadcast(self, squad_id: str, finding: str):
        """One agent broadcasts a finding to its squad. All receive it."""
        latent = self.encode(finding, {"squad": squad_id})
        
        for agent in self._squad_members(squad_id):
            if agent.id != finding.agent_id:  # Don't echo back
                agent.receive(latent)

# REAL-WORLD EXAMPLE:
#   Squad Alpha finds: "The payment service has 47 sync endpoints across
#   12 files. Root cause: legacy Express middleware pattern. Migration
#   approach: async wrapper with Promise.all for parallel DB calls."
#   
#   Without RecursiveLink: 4,100 tokens sent to every other squad.
#   With RecursiveLink: 1,000-token latent message sent.
#   
#   Squad Beta (DB migration) decodes: "Payment service endpoints block
#   on DB calls. When we migrate DB access patterns, coordinate."
#   → Extracted only what's relevant to THEIR task. ~250 tokens.
```

---

## 4. Colony & Federation Models

### 4.1 Colony: Agents That Spawn Agents

```
COLONY PATTERN (emergent, bottom-up):

  Think: an ant colony. No central planner. Each agent follows simple
  rules that produce complex collective behavior.

  COLONY RULES:
  ├── If you find a task you can't handle → spawn a specialist
  ├── If you complete a task → broadcast findings to neighbors
  ├── If you find another agent's finding relevant → incorporate it
  ├── If you're idle → query the task queue for relevant work
  └── If resource usage exceeds threshold → reduce spawning rate

  WHEN TO USE COLONY:
  ├── Exploratory tasks: "Research all approaches to X"
  ├── Open-ended problems: "Find security vulnerabilities in the codebase"
  ├── Creative generation: "Generate 100 test scenarios for this API"
  └── Characteristic: You don't know in advance how many agents you need.

  WHEN TO USE FLEET (hierarchical, top-down):
  ├── Structured tasks: "Migrate 12 microservices to async"
  ├── Pipeline tasks: "Audit → Design → Implement → Test → Deploy"
  ├── Production operations: "Run CI/CD across 50 repos"
  └── Characteristic: You can decompose the work upfront.
```

### 4.2 Federation: Zero-Trust Cross-Organization Agent Collaboration

```yaml
# Federation Architecture (Lyra: lyra-federation)
federation:
  principle: "Zero-trust. Every agent is a potential adversary."
  
  identity:
    agent_id: "lyra-procurement-agent-042"
    org: "acme-corp"
    capabilities: ["supplier_analysis", "contract_review"]
    public_key: "ed25519:abc123..."
    
  trust_scoring:
    behavioral:
      - "Has this agent ever sent malformed messages?"
      - "Has this agent ever requested unauthorized data?"
      - "Has this agent's success rate changed suddenly?"
    reputational:
      - "How long has this agent been in the federation?"
      - "How many successful collaborations?"
      - "Peer reviews from other federated agents?"
    
  communication:
    protocol: "mTLS + message signing"
    encryption: "Per-message, forward secrecy"
    audit: "Every cross-org message logged and replayable"
    
  constraints:
    - "Never share PII outside organizational boundary"
    - "Never execute tools on another org's infrastructure"
    - "Never persist another org's data without explicit contract"
    - "Rate limit: max 100 cross-org messages per minute"
```

---

## 5. Fleet Anti-Patterns

```
ANTI-PATTERN 1: THE SINGLE POINT OF FAILURE
├── The orchestrator crashes. All 300 tasks are orphaned.
├── Agents keep running but nobody aggregates results.
└── FIX: Orchestrator checkpointing. If orchestrator dies, replacement
    reads checkpoint and resumes. Tasks are idempotent.

ANTI-PATTERN 2: THE COMMUNICATION EXPLOSION
├── 32 agents, each broadcasting to all others: 992 messages/minute.
├── 80% of tokens spent on agent-to-agent communication, not on work.
└── FIX: RecursiveLink latent comms. Squads communicate via shared
    memory bus, not point-to-point. Broadcast only squad-level findings.

ANTI-PATTERN 3: THE STALL CASCADE
├── Squad Beta is blocked waiting for Squad Alpha.
├── Squad Gamma is blocked waiting for Squad Beta.
├── 24 agents idle. 0 progress. The fleet is deadlocked.
└── FIX: DAG-aware scheduling. Tasks without unresolved dependencies
    are prioritized. Stalled agents are reassigned after timeout.

ANTI-PATTERN 4: THE ROGUE AGENT
├── Agent-17 enters an infinite loop. Burns $2,300 in tokens.
├── Other agents depend on Agent-17's output. They wait forever.
└── FIX: Per-agent budget caps. Stall detection. Automatic kill + reassign.
    "If an agent hasn't produced output in 10 minutes, kill it."

ANTI-PATTERN 5: THE MONOCULTURE
├── All 32 agents use the same model (Sonnet).
├── Sonnet has a blind spot on SQL migration patterns.
├── All 32 agents make the same mistake. Nobody catches it.
└── FIX: Deliberate model diversity. Each squad has at least 2 model
    families. Cross-model verification catches blind spots.
```

---

## 6. Systems to Build

1. **Fleet Orchestrator Service** — DAG-based task decomposition, dependency resolution, resource allocation across agent pools. Dashboard with real-time fleet status. Checkpoint system for orchestrator durability.

2. **RecursiveLink Communication Bus** — Latent-space inter-agent messaging with 75%+ token reduction. Encodes agent findings as structured latent messages. Decodes only task-relevant portions for receiving agents.

3. **Fleet Health Monitor** — Per-agent stall detection, budget enforcement, anomaly detection. Automatic agent kill + task reassignment. Model diversity verification (no monoculture).

4. **Colony Runtime** — Emergent agent spawning with resource governance. Task discovery via shared queue. Finding broadcast via gossip protocol. Colony-level metrics: agents spawned, tasks discovered, emergence events.

---

## References

- Lyra ARCHITECTURE.md — Fleet: FleetOrchestrator, SquadLead, RecursiveLink
- [LYRA_ULTRA_PLAN_12_AGENT_FLEET_SWARM.md](plans/) — Complete fleet blueprint
- [LYRA_ULTRA_PLAN_29_AGENT_TEAMS_FLEET_UPGRADE.md](plans/) — Fleet upgrade
- [RecursiveMAS (2026)](https://arxiv.org/abs/2604.25917) — 75.6% token reduction
- Chapter 337: Multi-Agent Coordination Patterns — 5 coordination patterns
- Chapter 334: Distributed & Multi-Cloud Agent Architectures — scaling across regions
