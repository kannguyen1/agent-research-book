# 337 — Multi-Agent Coordination Patterns: Orchestrating Fleets

**One-line definition.** Multi-agent coordination is the engineering discipline of designing how multiple AI agents divide work, share context, resolve conflicts, and merge results — turning a single-agent system into a scalable, parallelized, fault-tolerant agent fleet that solves problems too large for any one agent to handle.

**Why this chapter exists.** SAP's JD explicitly asks for "agent orchestration frameworks where multiple agents collaborate." NVIDIA's JD: "multi-agent collaboration patterns." 12 of 15 Principal JDs mention "multi-agent" as a required skill. A Principal who can only build single-agent systems is a Senior engineer. A Principal who can design agent fleets is worth $500K+.

---

## 1. The Coordination Taxonomy

### 1.1 Five Fundamental Patterns

```
PATTERN 1: SEQUENTIAL PIPELINE
  Agent₁ → Agent₂ → Agent₃ → Output
  
  Each agent does one phase of work, hands off to the next.
  
  Best for: Tasks with clear phases (research → analyze → write)
  Risk: Errors compound. Agent₂ can't fix Agent₁'s mistakes.
  Cost: Sum of all agent costs. No parallelism savings.
  
  Example: Procurement pipeline
    Research Agent: Gather supplier data
    → Analysis Agent: Identify risks
    → Report Agent: Write findings

PATTERN 2: PARALLEL FAN-OUT
           ┌→ Agent₁ (subtask A) ─┐
  Orchestrator → Agent₂ (subtask B) ─→ Merge → Output
           └→ Agent₃ (subtask C) ─┘
  
  Orchestrator decomposes task, fans out to N agents, merges results.
  
  Best for: Independent subtasks (analyze 3 regions in parallel)
  Risk: Merge quality depends on orchestrator. Redundant work possible.
  Cost: Higher (N× context overhead) but lower latency.
  
  Example: Supplier risk by region
    Orchestrator: "Analyze risk in APAC, EMEA, AMER"
    → Agent_APAC (12 suppliers)
    → Agent_EMEA (18 suppliers)
    → Agent_AMER (20 suppliers)
    → Orchestrator: Merge into global risk report

PATTERN 3: DEBATE & CONSENSUS
  Agent₁ (position A) ─┐
  Agent₂ (position B) ─┼→ Judge Agent → Decision
  Agent₃ (position C) ─┘
  
  Multiple agents argue different positions. Judge evaluates.
  
  Best for: High-stakes decisions with ambiguity
  Risk: Groupthink if agents share same model/bias. Expensive.
  Cost: 3-5× single-agent cost.
  
  Example: Should we flag Supplier X as critical risk?
    Agent₁: "Yes — 8 late deliveries, financial instability"
    Agent₂: "No — they're recovering, 2 recent on-time deliveries"
    Agent₃: "Conditional yes — flag but note recovery trend"
    Judge: "Conditional flag. Agent₃'s nuanced position is best."

PATTERN 4: HIERARCHICAL DELEGATION
  Manager Agent
  ├── Team Lead Agent (Data)
  │   ├── Agent: DB query
  │   └── Agent: API fetch
  └── Team Lead Agent (Analysis)
      ├── Agent: Risk scoring
      └── Agent: Trend analysis
  
  Manager decomposes high-level goal. Team leads decompose further.
  
  Best for: Very complex tasks (>20 subtasks)
  Risk: Deep hierarchy amplifies errors. Manager hallucination = catastrophic.
  Cost: Highest (many agents, many context passes).
  
  Example not recommended for most cases. Use Pattern 2 + iterative refinement.

PATTERN 5: SWARM (Emergent Coordination)
  Agents observe shared state. Each decides its own action.
  No central orchestrator. Coordination emerges from rules.
  
  Best for: Exploration, simulation, open-ended problems
  Risk: Unpredictable. Hard to debug. Can diverge.
  Cost: Variable. Can be cheap or catastrophic.
  
  Currently experimental. Not recommended for production before 2027.
```

### 1.2 The Coordination Decision Matrix

```
FACTOR               | SEQUENTIAL | FAN-OUT   | DEBATE    | HIERARCHICAL
---------------------|------------|-----------|-----------|-------------
Task Decomposability | Low        | High      | Medium    | Very High
Parallelism          | None       | Full      | Full      | Partial
Error Resilience     | Low        | Medium    | High      | Low
Cost                 | Low        | Med-High  | High      | Very High
Latency              | High       | Low       | Low       | Low-Medium
Debuggability        | High       | Medium    | Medium    | Low
Production Readiness | ✅ Ready    | ✅ Ready   | ⚠️ Careful | ⚠️ Rarely needed
```

---

## 2. The Fan-Out Pattern in Depth

### 2.1 The Orchestrator Agent

The orchestrator is the most important agent in any multi-agent system. It decomposes, delegates, and merges. Get the orchestrator right, and the rest follows.

```python
class OrchestratorAgent:
    """Decomposes tasks, fans out to sub-agents, merges results."""
    
    DECOMPOSE_PROMPT = """You are a task decomposition specialist.
Given a complex task, break it into independent subtasks that can
run in parallel. Each subtask must:
1. Be self-contained (no dependency on other subtasks)
2. Have clear inputs and expected outputs
3. Be completable by a single agent in <20 steps
4. Include the specific tools/data sources needed

Return a JSON list of subtask objects."""

    MERGE_PROMPT = """You are a result synthesis specialist.
Given {n} sub-results from parallel agents, synthesize them into
one coherent output. Resolve any contradictions. Flag areas where
results disagree or data is missing.

Original task: {task}
Results from agents: {results}

Produce the final merged output."""

    def __init__(self, model: str = "claude-opus-4"):
        self.model = model
    
    async def execute(self, task: str, sub_agents: list["SubAgent"]) -> dict:
        # Phase 1: Decompose
        subtasks = await self._decompose(task)
        
        # Phase 2: Fan-out (parallel)
        results = await asyncio.gather(*[
            agent.run(subtask) 
            for agent, subtask in zip(sub_agents, subtasks)
        ])
        
        # Phase 3: Merge
        final_output = await self._merge(task, results)
        
        # Phase 4: Verify
        verified = await self._verify(final_output, task)
        
        return verified
    
    async def _decompose(self, task: str) -> list[dict]:
        """Break task into parallel subtasks."""
        response = await call_llm(
            model=self.model,
            system=self.DECOMPOSE_PROMPT,
            messages=[{"role": "user", "content": task}],
        )
        subtasks = json.loads(response)
        
        # Validate: no more than 8 subtasks (diminishing returns)
        if len(subtasks) > 8:
            subtasks = subtasks[:8]
        
        return subtasks
    
    async def _merge(self, task: str, results: list[dict]) -> dict:
        """Synthesize parallel results into one output."""
        return await call_llm(
            model=self.model,
            system=self.MERGE_PROMPT.format(
                n=len(results),
                task=task,
                results=json.dumps(results, indent=2),
            ),
        )
```

### 2.2 Anti-Patterns That Kill Fan-Out

```
ANTI-PATTERN 1: THE DEPENDENCY TRAP
  Subtask A: "Get all suppliers in APAC"
  Subtask B: "For each supplier from Subtask A, check risk"
  → These are NOT parallel. Subtask B depends on A's output.
  Fix: Restructure. "Get suppliers in Japan" || "Get suppliers in Korea" || ...

ANTI-PATTERN 2: THE CONTEXT BLOAT
  Orchestrator sends 50KB of context to each sub-agent.
  Sub-agent 1 only needed 2KB. Sub-agent 2 needed different 2KB.
  → 48KB × N of wasted context = $$$$
  Fix: Selective context passing. Each agent gets only what it needs.

ANTI-PATTERN 3: THE MERGE HALLUCINATION
  Sub-agent 1: "Supplier X risk: 8.7/10"
  Sub-agent 2: "Supplier X risk: 4.2/10" (different methodology)
  Orchestrator: "Supplier X risk: 6.5/10" (averaged — wrong!)
  Fix: Flag contradictions, don't average. Ask humans to resolve.

ANTI-PATTERN 4: THE SILENT FAILURE
  Sub-agent 3 fails silently. Returns empty result.
  Orchestrator merges results from agents 1, 2, and [...nothing from 3].
  → Output is incomplete. Nobody knows.
  Fix: Every sub-agent result includes status. Orchestrator verifies all succeeded.

ANTI-PATTERN 5: THE ORCHESTRATOR BOTTLENECK
  Orchestrator is Opus. Costs $0.50 per orchestration.
  100 tasks/day = $50/day just for orchestration.
  Fix: Route orchestration by task complexity. Simple tasks → Sonnet orchestrator.
```

---

## 3. Shared Context & Memory in Multi-Agent Systems

### 3.1 The Shared Memory Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     SHARED MEMORY BUS                             │
│                                                                   │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐       │
│  │ Agent A  │  │ Agent B  │  │ Agent C  │  │ Human    │       │
│  │ (Risk)   │  │ (Price)  │  │ (Legal)  │  │ (Review) │       │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘       │
│       │             │             │             │               │
│       └─────────────┼─────────────┼─────────────┘               │
│                     │             │                              │
│              ┌──────▼─────┐ ┌────▼────────┐                     │
│              │  Episodic  │ │  Semantic   │                     │
│              │  Memory    │ │  Memory     │                     │
│              │  "What     │ │  "What we   │                     │
│              │  happened" │ │  learned"   │                     │
│              └────────────┘ └─────────────┘                     │
│                     │             │                              │
│              ┌──────▼─────────────▼────────┐                     │
│              │       KNOWLEDGE GRAPH        │                     │
│              │  Entities + relationships    │                     │
│              │  Supplier → Contract → Risk  │                     │
│              └─────────────────────────────┘                     │
└─────────────────────────────────────────────────────────────────┘

KEY PRINCIPLES:
├── WRITE ONCE, READ BY ALL: Any agent can write findings.
├── PROVENANCE TRACKING: Who wrote this? Based on what data?
├── CONTRADICTION DETECTION: Agent B says X, Agent C says not-X → Flag.
├── TTL ON FINDINGS: "This risk score is valid for 24 hours."
└── HUMAN ANNOTATIONS: Humans can override, annotate, and pin facts.
```

### 3.2 The Shared Context Protocol

```python
@dataclass
class SharedFinding:
    """A fact discovered by one agent, available to all."""
    
    id: str
    agent_id: str          # Who discovered this
    agent_run_id: str      # Which run
    timestamp: datetime
    
    fact_type: str         # "risk_score" | "supplier_status" | "price_trend"
    entity_id: str         # Which entity this is about (e.g., "SUPP-001")
    
    claim: str             # The factual claim
    confidence: float      # 0.0 to 1.0
    evidence: list[str]    # Data sources supporting the claim
    
    ttl_seconds: int       # How long is this valid?
    superseded_by: str | None = None  # If a newer finding replaces this
    
    human_verified: bool = False
    human_annotation: str | None = None


class SharedMemoryBus:
    """Central memory that all agents in a fleet read/write."""
    
    def __init__(self):
        self.findings: dict[str, SharedFinding] = {}
        self.contradictions: list[tuple[str, str]] = []  # (finding_a_id, finding_b_id)
    
    def write(self, finding: SharedFinding):
        # Check for contradictions with existing findings
        for existing in self.findings.values():
            if existing.entity_id == finding.entity_id:
                if self._contradicts(existing, finding):
                    self.contradictions.append((existing.id, finding.id))
        
        self.findings[finding.id] = finding
    
    def read_by_entity(self, entity_id: str) -> list[SharedFinding]:
        """Get all findings about a specific entity."""
        return [
            f for f in self.findings.values()
            if f.entity_id == entity_id and not f.is_expired()
        ]
    
    def get_contradictions(self) -> list[tuple[SharedFinding, SharedFinding]]:
        """Get all contradictory findings for resolution."""
        return [
            (self.findings[a], self.findings[b])
            for a, b in self.contradictions
        ]
    
    def _contradicts(self, a: SharedFinding, b: SharedFinding) -> bool:
        """Detect if two findings contradict each other."""
        # Simple heuristic: same fact_type, same entity, very different values
        if a.fact_type != b.fact_type:
            return False
        # In production: use semantic similarity + numeric comparison
        return True
```

---

## 4. Agent Squads — The Production Pattern

### 4.1 Squad Architecture

```
SQUAD: A persistent team of specialized agents with shared memory.

┌─────────────────────────────────────────────────────────────────┐
│              PROCUREMENT INTELLIGENCE SQUAD                       │
│                                                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │ Researcher   │  │ Analyst      │  │ Writer               │  │
│  │ Agent        │  │ Agent        │  │ Agent                │  │
│  │ Skills:      │  │ Skills:      │  │ Skills:              │  │
│  │ · DB query   │  │ · Risk model │  │ · Report gen         │  │
│  │ · API fetch  │  │ · Statistics │  │ · Slide creation     │  │
│  │ · Web search │  │ · Anomaly    │  │ · Email drafting     │  │
│  │              │  │   detection  │  │                      │  │
│  └──────┬───────┘  └──────┬───────┘  └──────────┬───────────┘  │
│         │                 │                      │               │
│         └─────────────────┼──────────────────────┘               │
│                           │                                      │
│                  ┌────────▼────────┐                             │
│                  │  SHARED MEMORY  │                             │
│                  │  + TASK QUEUE   │                             │
│                  └────────┬────────┘                             │
│                           │                                      │
│                  ┌────────▼────────┐                             │
│                  │  SQUAD LEAD     │                             │
│                  │  (Orchestrator) │                             │
│                  │  Coordinates,   │                             │
│                  │  delegates,     │                             │
│                  │  quality-gates  │                             │
│                  └─────────────────┘                             │
└─────────────────────────────────────────────────────────────────┘

WHY SQUADS BEAT AD-HOC AGENTS:
├── Shared context: Researcher's findings automatically inform Analyst.
├── Role specialization: Each agent's prompt and tools are role-specific.
├── Persistent memory: Squad remembers across tasks. Learning compounds.
├── Quality gating: Writer reviews Analyst's work. Squad Lead reviews everything.
└── Cost attribution: Per-squad, not per-agent.
```

### 4.2 Squad Configuration

```yaml
# squads/procurement-intelligence.yaml
api_version: v1
kind: AgentSquad
metadata:
  name: procurement-intelligence
  owner: procurement-team@company.com
  tier: production

spec:
  squad_lead:
    agent: orchestrator-v3
    model: claude-opus-4
    
  members:
    - role: researcher
      agent: data-researcher-v2
      model: claude-sonnet-4
      tools:
        - search_procurement_db
        - query_supplier_risk_api
        - web_search
      max_parallel_tasks: 3
      
    - role: analyst
      agent: risk-analyst-v2
      model: claude-sonnet-4
      tools:
        - compute_risk_score
        - detect_anomalies
        - run_statistical_test
      depends_on: [researcher]  # Analyst gets researcher's output
      
    - role: writer
      agent: report-writer-v3
      model: claude-sonnet-4
      tools:
        - generate_report
        - create_slides
        - draft_email
      depends_on: [analyst]  # Writer gets analyst's output
  
  shared_memory:
    backend: postgres
    ttl_days: 30
    contradiction_detection: enabled
    
  quality_gates:
    - gate: hallucination_check
      apply_to: [writer]
    - gate: pii_scan
      apply_to: [researcher, analyst, writer]
    - gate: human_review
      apply_to: [writer]
      condition: "risk_level == 'critical'"
```

---

## 5. Coordination at Scale

### 5.1 Fleet-Wide Patterns

```
PATTERN: PRIORITY QUEUES
  ┌─────────────────────────────────────────┐
  │ CRITICAL Queue (human-triggered)         │
  │ → Immediate execution, preempt if needed │
  ├─────────────────────────────────────────┤
  │ HIGH Queue (SLA: 5 min)                  │
  │ → Dedicated agent pool                   │
  ├─────────────────────────────────────────┤
  │ NORMAL Queue (SLA: 30 min)               │
  │ → Shared agent pool, auto-scale          │
  ├─────────────────────────────────────────┤
  │ BATCH Queue (SLA: 24 hours)              │
  │ → Off-peak execution, batch API pricing  │
  └─────────────────────────────────────────┘

PATTERN: LOAD SHEDDING
  When queue depth > 1000:
  ├── Reject new LOW-priority tasks (return 429)
  ├── Degrade NORMAL tasks (use cheaper models)
  ├── Preserve HIGH and CRITICAL at full quality
  └── Auto-scale agent pods (up to max)

PATTERN: CROSS-SQUAD COLLABORATION
  Procurement Squad needs data from Finance Squad.
  → Finance Squad exposes a "squad API":
    POST /squads/finance/query
    Body: {"question": "What's the budget for Q3 supplier contracts?"}
  → Finance Squad's lead agent processes and returns.
  → Procurement Squad continues with enriched context.
```

### 5.2 Coordination Metrics

```
SQUAD HEALTH DASHBOARD:

PERFORMANCE:
├── Tasks completed: 1,247 today
├── Average task duration: 45.3s
├── Sub-agent utilization: 73% (target: 60-85%)
└── Queue wait time (P95): 12.4s

QUALITY:
├── Squad success rate: 96.2%
├── Merge errors (contradictions unresolved): 1.3%
├── Human overrides per 100 tasks: 4.2
└── Hallucinations detected per 100 tasks: 1.8

COST:
├── Average cost per squad task: $1.83
├── Orchestrator cost share: 22%
├── Sub-agent cost share: 78%
└── Cost trend: -8% QoQ (routing optimization)

COORDINATION HEALTH:
├── Subtask dependency violations: 3 today (agents blocked waiting)
├── Duplicate work detected: 12 findings (two agents found same thing)
├── Contradictions flagged: 5 (pending human review)
└── Stale findings (>TTL) used: 0
```

---

## 6. Systems to Build

1. **Fleet Orchestrator** — A service that accepts complex tasks, decomposes them, fans out to sub-agents, merges results, and applies quality gates. Supports sequential, fan-out, and debate patterns.

2. **Shared Memory Bus** — A centralized memory system for multi-agent squads with write-once-read-all semantics, provenance tracking, contradiction detection, and TTL-based expiration.

3. **Squad Manager** — A configuration-driven system for defining, deploying, and monitoring persistent agent squads. Teams define their squad in YAML; the platform handles the rest.

4. **Cross-Squad API Gateway** — A service mesh for agent squads to query each other's knowledge and capabilities without tight coupling. Like an internal API marketplace for agent teams.

---

## References

- Chapter 2: Subagent Delegation
- Chapter 26: Multi-Head Agent Loop — parallel tool execution, branching, merging
- Chapter 39: Hyperagents — Meta FAIR multi-agent systems
- Chapter 121: Multi-Agent Coordination Patterns
- Chapter 187: Multi-Agent Shared Memory
- Chapter 189: Recursive Multi-Agent Systems
- Chapter 198-199: Multi-Hop Reasoning Datasets & Techniques
- [AutoGen (Microsoft)](https://github.com/microsoft/autogen) — multi-agent conversation framework
- [CrewAI](https://github.com/crewAIInc/crewAI) — role-based agent orchestration
