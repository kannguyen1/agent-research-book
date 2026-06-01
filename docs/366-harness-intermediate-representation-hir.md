# 366 — The Harness Intermediate Representation (HIR): Universal Agent Event Stream

**One-line definition.** The Harness Intermediate Representation (HIR) is the universal, append-only, JSONL event stream that captures every meaningful action an agent takes — state transitions, tool calls, reasoning steps, gate checks, stall detections, budget events, hook invocations, and human interventions — providing replay, audit, compliance, continuity, and debugging capabilities that turn the agent from an opaque black box into a transparent, debuggable, and accountable system.

**Why this chapter exists.** Lyra's HIR Emitter (lyra-core/hir/), its JSONL event format with 50+ event types, its replay engine for session reconstruction, its compliance verifier for regulatory audits, and its continuity engine for crash recovery represent the most comprehensive agent observability primitive ever designed. This chapter deconstructs the HIR — the single most important architectural decision for making autonomous agents trustworthy at scale.

---

## 1. The Observability Thesis

### 1.1 The Black Box Problem

```
THE AGENT BLACK BOX PROBLEM:

  Scenario: Agent ran autonomously for 8 hours. Completed 187/300 tasks.
  Cost: $34.12. Human reviews the output: "Looks good."
  
  Three weeks later:
  ├── Bug found in production. Traced to code the agent wrote.
  ├── Question: "Why did the agent choose THAT implementation?"
  ├── Agent context is gone. Session ended. Memory consolidated.
  ├── Answer: We will never know.
  └── Impact: Trust in the agent erodes. "What ELSE did it do that we
      don't know about?"

  With HIR:
  ├── Query: "Show me the reasoning for task #142 on May 3, 14:32 UTC."
  ├── HIR returns: Full reasoning trace. State machine transitions.
  │   System II deliberation with 5 chains. The 4/5 majority decision.
  │   The code it wrote. The tests it ran. The gate checks it passed.
  ├── Bug root cause found in 4 minutes: Agent's System II chose approach
  │   B over A because 4/5 chains agreed, but all 4 had the same blind
  │   spot (incorrect assumption about DB connection pooling).
  └── Fix: Add DB connection pattern to System I skill library. Prevent
      this class of error going forward.

THE OBSERVABILITY THESIS:
  An agent that can't explain what it did and why it did it is not an
  agent — it's a liability. The HIR is the agent's "black box" flight
  recorder. Every action, decision, and state change is logged to an
  append-only, immutable event stream. Nothing is hidden. Everything
  is replayable. Trust is built on transparency.
```

### 1.2 What HIR Captures

```
┌──────────────────────────────────────────────────────────────────────┐
│                    HIR EVENT STREAM — 50+ EVENT TYPES                  │
│                                                                       │
│  SESSION EVENTS                                                       │
│  ├── session.created        {session_id, agent_version, config_hash}  │
│  ├── session.resumed        {session_id, checkpoint_id}               │
│  ├── session.ended          {session_id, outcome, duration, cost}     │
│  └── session.crashed        {session_id, error, last_checkpoint}       │
│                                                                       │
│  STATE MACHINE EVENTS (Ch 364)                                        │
│  ├── state.transition       {from, to, gate_result, timestamp}        │
│  ├── gate.passed            {gate, checks_performed, summary}          │
│  ├── gate.failed            {gate, reason, recovery_action}            │
│  └── state.recovery         {from_state, strategy, attempt_count}     │
│                                                                       │
│  REASONING EVENTS (Ch 365)                                            │
│  ├── reasoning.tier_selected {tier, confidence, reason}                │
│  ├── reasoning.chain        {chain_id, steps[], conclusion, confidence}│
│  ├── reasoning.tournament   {round, rollouts, eliminated, survivors}   │
│  ├── reasoning.graph        {nodes[], edges[], verification_result}    │
│  └── reasoning.escalation   {from_tier, to_tier, reason}              │
│                                                                       │
│  TOOL EVENTS                                                          │
│  ├── tool.invoked           {tool, parameters_hash, timestamp}         │
│  ├── tool.completed         {tool, duration_ms, success, output_hash} │
│  ├── tool.failed            {tool, error, retry_count}                 │
│  └── tool.permission_denied {tool, reason, required_permission}        │
│                                                                       │
│  SAFETY EVENTS (Ch 359)                                               │
│  ├── safety.cognitive_check {verifier, check_type, result}            │
│  ├── safety.executive_check {verifier, action, approval}               │
│  ├── safety.parallax_vote   {verifiers[], votes, quorum_reached}      │
│  └── safety.policy_violation {policy, severity, action_taken}          │
│                                                                       │
│  BUDGET EVENTS (Ch 363)                                               │
│  ├── budget.warning         {budget_type, consumed_pct, remaining}     │
│  ├── budget.soft_limit      {budget_type, consumed_pct}                │
│  └── budget.exhausted       {budget_type, final_state}                 │
│                                                                       │
│  ANOMALY EVENTS                                                       │
│  ├── anomaly.stall_detected {stall_type, duration, recovery}           │
│  ├── anomaly.loop_detected  {action, repeat_count, refine_attempt}     │
│  └── anomaly.agent_killed   {reason, last_state, checkpoint_id}       │
│                                                                       │
│  HOOK EVENTS (Ch 363)                                                 │
│  ├── hook.invoked           {hook_name, event, duration_ms}           │
│  ├── hook.failed            {hook_name, error, agent_impact}           │
│  └── hook.chain             {event, hooks_invoked[], total_ms}         │
│                                                                       │
│  HUMAN INTERACTION EVENTS                                             │
│  ├── human.override         {target, old_value, new_value, reason}     │
│  ├── human.approval         {action, decision, timestamp}              │
│  └── human.status_report    {progress, budget, anomalies, summary}     │
│                                                                       │
│  FLEET EVENTS (Ch 362)                                                │
│  ├── fleet.task_assigned    {task_id, agent_id, squad}                 │
│  ├── fleet.task_completed   {task_id, agent_id, result}                │
│  ├── fleet.agent_reassigned {agent_id, from_squad, to_squad, reason}   │
│  └── fleet.dag_progress     {completed, total, critical_path_health}   │
│                                                                       │
│  MEMORY EVENTS (Ch 358)                                               │
│  ├── memory.consolidated    {cycle, memories_merged, tokens_saved}     │
│  ├── memory.retrieved       {query, results_count, latency_ms}         │
│  └── memory.forgotten       {memory_id, reason, days_since_access}     │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. The HIR Emitter

### 2.1 Append-Only, Immutable, JSONL

```python
class HIREmitter:
    """Universal append-only JSONL event stream for all agent activity.
    
    Lyra implementation: lyra-core/hir/emitter.py
    
    DESIGN PRINCIPLES:
      1. APPEND-ONLY: Events are never modified or deleted. Immutable log.
      2. JSONL FORMAT: One JSON object per line. Human-readable. Greppable.
      3. SCHEMA-VERSIONED: Every event has a schema version for evolution.
      4. ZERO OVERHEAD: Emission must not slow down the agent (<1ms overhead).
      5. ALWAYS ON: HIR cannot be disabled. It's not a feature. It's infrastructure.
    """
    
    def __init__(self, session_id: str, output_dir: Path):
        self.session_id = session_id
        self.event_count = 0
        self.output_path = output_dir / f"{session_id}.hir.jsonl"
        self.schema_version = "1.0"
        
        # Write header on init
        self._write({
            "event": "hir.stream_started",
            "schema_version": self.schema_version,
            "session_id": session_id,
            "timestamp": time.time(),
            "agent_version": AGENT_VERSION,
        })
    
    def emit(self, event_type: str, data: dict):
        """Emit a single event to the HIR stream.
        
        Thread-safe. Non-blocking. <1ms overhead.
        Events are flushed to disk asynchronously in batches.
        """
        
        self.event_count += 1
        
        event = {
            "seq": self.event_count,
            "ts": time.time(),
            "event": event_type,
            "session": self.session_id,
            "data": data,
        }
        
        # Write to in-memory buffer (fast path)
        self._buffer.append(json.dumps(event))
        
        # Flush to disk when buffer reaches threshold
        if len(self._buffer) >= self.FLUSH_THRESHOLD:
            self._flush()
    
    def _write(self, data: dict):
        """Write directly (no buffering). Used for startup/shutdown."""
        line = json.dumps(data) + "\n"
        with open(self.output_path, "a") as f:
            f.write(line)
    
    def _flush(self):
        """Flush buffered events to disk."""
        if not self._buffer:
            return
        
        lines = "\n".join(self._buffer) + "\n"
        with open(self.output_path, "a") as f:
            f.write(lines)
        
        self._buffer.clear()
```

### 2.2 HIR as the Integration Layer

```python
# HIR is the central nervous system of the agent.
# Every subsystem emits to HIR. HIR fans out to consumers.
#
#   ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
#   │TDD Gate  │  │ SR2AM    │  │ Parallax │  │ Budget   │
#   │(Ch 364)  │  │(Ch 365)  │  │(Ch 359)  │  │(Ch 363)  │
#   └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘
#        │              │              │              │
#        └──────────────┴──────────────┴──────────────┘
#                          │
#                          ▼
#                   ┌─────────────┐
#                   │ HIR EMITTER │  ← JSONL, append-only, schema-versioned
#                   └──────┬──────┘
#                          │
#          ┌───────────────┼───────────────┬──────────────┐
#          │               │               │              │
#          ▼               ▼               ▼              ▼
#   ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐
#   │ Replay     │ │ Audit      │ │ Compliance │ │ Continuity  │
#   │ Engine     │ │ Verifier   │ │ Reporter   │ │ Engine      │
#   └────────────┘ └────────────┘ └────────────┘ └────────────┘
```

---

## 3. The Replay Engine

### 3.1 Session Reconstruction

```python
class ReplayEngine:
    """Reconstruct agent sessions from HIR event streams.
    
    Lyra implementation: lyra-core/hir/replay.py
    
    CAPABILITIES:
      - Exact replay: Reproduce the agent's exact sequence of actions.
      - Fast-forward: Skip to any point in the session.
      - Filtered replay: Replay only specific subsystems or time ranges.
      - Cross-session query: "Show me every time any agent called this tool."
    """
    
    def replay_session(self, session_id: str, speed: float = 1.0) -> ReplayViewer:
        """Reconstruct a full agent session from HIR."""
        
        hir_path = self.output_dir / f"{session_id}.hir.jsonl"
        
        events = []
        with open(hir_path) as f:
            for line in f:
                events.append(json.loads(line))
        
        return ReplayViewer(events, speed=speed)
    
    def query(self, filters: dict) -> list[dict]:
        """Query across all HIR streams.
        
        filters = {
            "event_type": "tool.invoked",     # What kind of event?
            "tool": "write_file",              # Which tool?
            "time_range": (start, end),        # When?
            "session_id": "sess-abc123",       # Which session? (None = all)
            "agent_id": "agent-042",           # Which agent?
            "limit": 100,
        }
        """
        
        results = []
        
        for hir_file in self.output_dir.glob("*.hir.jsonl"):
            # Skip if session filter doesn't match
            if filters.get("session_id"):
                if filters["session_id"] not in hir_file.name:
                    continue
            
            with open(hir_file) as f:
                for line in f:
                    event = json.loads(line)
                    
                    # Apply filters
                    if not self._matches(event, filters):
                        continue
                    
                    results.append(event)
                    
                    if len(results) >= filters.get("limit", 100):
                        return results
        
        return results
    
    def reconstruct_context(self, session_id: str,
                            until_seq: int) -> str:
        """Rebuild the agent's context at a specific point in a session.
        
        Useful for: "What was the agent thinking when it made decision X?"
        """
        
        events = self._load_events(session_id, until_seq=until_seq)
        
        context_parts = []
        for event in events:
            if event["event"] == "reasoning.chain":
                context_parts.append(event["data"]["chain_text"])
            elif event["event"] == "state.transition":
                context_parts.append(
                    f"[State: {event['data']['from']} → {event['data']['to']}]")
            elif event["event"] == "tool.completed":
                context_parts.append(
                    f"[Tool {event['data']['tool']}: {event['data']['summary']}]")
        
        return "\n".join(context_parts)
```

### 3.2 Cross-Session Analytics

```python
def analyze_agent_behavior(self, agent_id: str, days: int = 30) -> BehaviorReport:
    """Analyze agent behavior patterns across sessions."""
    
    cutoff = time.time() - (days * 86400)
    
    stats = {
        "tasks_completed": 0,
        "avg_task_duration_seconds": 0,
        "stall_events": 0,
        "gate_failures": 0,
        "escalations_to_human": 0,
        "reasoning_tier_distribution": {"system_i": 0, "system_ii": 0, "system_iii": 0},
        "most_used_tools": Counter(),
        "most_common_errors": Counter(),
        "total_cost": 0.0,
    }
    
    for hir_file in self.output_dir.glob("*.hir.jsonl"):
        with open(hir_file) as f:
            for line in f:
                event = json.loads(line)
                
                if event["ts"] < cutoff:
                    continue
                
                if event["data"].get("agent_id") != agent_id:
                    continue
                
                match event["event"]:
                    case "state.transition":
                        if event["data"]["to"] == "SHIP":
                            stats["tasks_completed"] += 1
                    case "anomaly.stall_detected":
                        stats["stall_events"] += 1
                    case "gate.failed":
                        stats["gate_failures"] += 1
                    case "reasoning.escalation":
                        if event["data"]["to_tier"] == "human":
                            stats["escalations_to_human"] += 1
                    case "reasoning.tier_selected":
                        stats["reasoning_tier_distribution"][event["data"]["tier"]] += 1
                    case "tool.invoked":
                        stats["most_used_tools"][event["data"]["tool"]] += 1
                    case "session.ended":
                        stats["total_cost"] += event["data"].get("cost", 0)
    
    return BehaviorReport(stats)
```

---

## 4. The Audit & Compliance Verifier

### 4.1 Policy Verification

```python
class ComplianceVerifier:
    """Verify that agent sessions comply with organizational policies.
    
    Lyra implementation: lyra-core/hir/compliance.py
    
    USE CASES:
      - SOC 2: "Were all PII-accessing actions approved by Parallax?"
      - PCI DSS: "Was payment code reviewed by 2+ models before deployment?"
      - Internal: "Did every SHIP transition pass the 80% coverage gate?"
    """
    
    POLICIES = {
        "pii_access_requires_parallax": {
            "description": "Any access to PII must go through Parallax verification.",
            "check": lambda events: all(
                e["data"].get("parallax_approved")
                for e in events
                if e["event"] == "tool.invoked"
                and e["data"].get("accesses_pii")
            ),
        },
        "tdd_gate_enforcement": {
            "description": "Every SHIP transition must pass coverage ≥ 80% gate.",
            "check": lambda events: all(
                e["data"]["gate_result"]["coverage"] >= 80
                for e in events
                if e["event"] == "state.transition"
                and e["data"]["to"] == "SHIP"
            ),
        },
        "safety_parallax_quorum": {
            "description": "Safety-critical actions require 2-of-3 Parallax approval.",
            "check": lambda events: all(
                e["data"]["quorum_reached"]
                for e in events
                if e["event"] == "safety.parallax_vote"
            ),
        },
        "budget_not_exceeded": {
            "description": "No session shall exceed its allocated budget.",
            "check": lambda events: not any(
                e["event"] == "budget.exhausted"
                for e in events
            ),
        },
        "no_rogue_agent_activity": {
            "description": "No agent shall be killed by the watchdog.",
            "check": lambda events: not any(
                e["event"] == "anomaly.agent_killed"
                for e in events
            ),
        },
    }
    
    def verify_session(self, session_id: str) -> ComplianceReport:
        """Run all policies against a session's HIR stream."""
        
        events = self._load_session(session_id)
        
        results = {}
        for policy_name, policy in self.POLICIES.items():
            try:
                passed = policy["check"](events)
                results[policy_name] = {
                    "passed": passed,
                    "description": policy["description"],
                }
            except Exception as e:
                results[policy_name] = {
                    "passed": False,
                    "description": policy["description"],
                    "error": str(e),
                }
        
        all_passed = all(r["passed"] for r in results.values())
        
        # Generate compliance certificate
        certificate = None
        if all_passed:
            certificate = self._generate_certificate(session_id, results)
        
        return ComplianceReport(
            session_id=session_id,
            policies_checked=len(results),
            policies_passed=sum(1 for r in results.values() if r["passed"]),
            results=results,
            certificate=certificate,
        )
```

### 4.2 The Audit Trail

```
AUDIT QUERY EXAMPLES (answered by HIR):

  Q: "Did the agent access any production databases on May 15?"
  A: HIR query: event=tool.invoked, tool=database_query, env=production
     Result: 3 accesses. All went through Parallax. 3/3 approved.
     Evidence: safety.parallax_vote events #1247, #1289, #1321.

  Q: "What was the agent's reasoning for choosing library X over library Y?"
  A: HIR query: event=reasoning.chain, task_id=442
     Result: 5-chain System II deliberation. 4/5 recommended library X.
     Reasoning: "X has 3× the download count, 2× the contributor count,
     and passed our security audit. Y has known CVE from 2025."

  Q: "How many times did the agent retry task #287 before succeeding?"
  A: HIR query: event=state.transition, task_id=287
     Result: 2 retries. First: PLAN→RED→GREEN (test failure, REFINE).
     Second: GREEN→GREEN (implementation bug, PIVOT). Third: succeeded.

  Q: "How much did the fleet spend last week, broken down by squad?"
  A: HIR query: event=session.ended, time_range=last_week
     Result: $1,847.32 total. Alpha: $623. Beta: $541. Gamma: $412. Delta: $271.
```

---

## 5. The Continuity Engine

### 5.1 Crash Recovery from HIR

```python
class ContinuityEngine:
    """Recover agent state from HIR after a crash.
    
    Lyra implementation: lyra-core/hir/continuity.py
    
    THE CONTINUITY GUARANTEE:
      If an agent crashes, the HIR contains everything needed to
      reconstruct its state. Combined with the Checkpoint System (Ch 363),
      the agent can resume from the last checkpoint and replay the few
      HIR events since that checkpoint to reach the exact pre-crash state.
    """
    
    def recover(self, session_id: str) -> Agent:
        """Recover agent after crash. Return agent ready to resume."""
        
        events = self._load_events(session_id)
        
        # 1. Find the last checkpoint event
        last_checkpoint = None
        for event in reversed(events):
            if event["event"] == "checkpoint.created":
                last_checkpoint = event
                break
        
        if not last_checkpoint:
            raise RecoveryError("No checkpoint found. Cannot recover.")
        
        # 2. Restore from checkpoint
        agent = CheckpointSystem.restore(last_checkpoint["data"]["checkpoint_id"])
        
        # 3. Replay events after the checkpoint to reach pre-crash state
        checkpoint_seq = last_checkpoint["seq"]
        post_checkpoint_events = [e for e in events if e["seq"] > checkpoint_seq]
        
        for event in post_checkpoint_events:
            agent.replay_event(event)
        
        # 4. Verify state consistency
        if not agent.verify_state():
            raise RecoveryError("Recovered state is inconsistent.")
        
        # 5. Log recovery
        agent.hir.emit("session.recovered", {
            "checkpoint_id": last_checkpoint["data"]["checkpoint_id"],
            "events_replayed": len(post_checkpoint_events),
            "data_loss_estimate": self._estimate_data_loss(events),
        })
        
        return agent
    
    def _estimate_data_loss(self, events: list) -> dict:
        """Estimate what was lost in the crash."""
        
        last_event = events[-1]
        last_checkpoint = None
        for e in reversed(events):
            if e["event"] == "checkpoint.created":
                last_checkpoint = e
                break
        
        if not last_checkpoint:
            return {"tasks_lost": "unknown", "cost_lost": "unknown"}
        
        # Count tasks completed after last checkpoint but before crash
        tasks_after_checkpoint = [
            e for e in events
            if e["seq"] > last_checkpoint["seq"]
            and e["event"] == "state.transition"
            and e["data"]["to"] == "SHIP"
        ]
        
        return {
            "seconds_since_checkpoint": last_event["ts"] - last_checkpoint["ts"],
            "events_since_checkpoint": last_event["seq"] - last_checkpoint["seq"],
            "tasks_potentially_lost": len(tasks_after_checkpoint),
            "checkpoint_interval_seconds": 300,  # Every 5 minutes
        }
```

---

## 6. HIR Storage & Retention

```yaml
# HIR storage architecture
hir_storage:
  format: "JSONL (newline-delimited JSON)"
  compression: "zstd (3:1 compression ratio typical)"
  
  retention_policy:
    hot:   # Local SSD, full resolution
      duration: "7 days"
      access_latency: "<10ms"
      
    warm:  # Object storage (S3), full resolution
      duration: "90 days"
      access_latency: "<2 seconds"
      
    cold:  # Object storage, sampled + aggregated
      duration: "7 years"
      sampling: "Keep all session.* events, 1% sample of tool.* events"
      access_latency: "<30 seconds"
  
  size_estimation:
    per_session: "~5-50 MB (depending on duration and activity)"
    per_agent_per_day: "~50-200 MB"
    fleet_of_32_per_month: "~48-192 GB"
    
  query_interface:
    cli: "hir query 'event=tool.invoked AND tool=write_file' --last 24h"
    api: "GET /api/hir/query?event=tool.invoked&tool=write_file&range=24h"
    sql: "SELECT * FROM hir_events WHERE event = 'tool.invoked' (via DuckDB)"
```

---

## 7. Systems to Build

1. **HIR Emitter Service** — Append-only JSONL event stream with zero-overhead emission. Batched async disk flushes. Schema versioning for event evolution. Session lifecycle management (stream_started, stream_ended).

2. **HIR Replay Engine** — Exact session replay with variable speed. Fast-forward to any event sequence number. Filtered replay by event type, subsystem, or time range. Cross-session query interface.

3. **HIR Compliance Verifier** — Pluggable policy framework. Pre-built policies for SOC 2, PCI DSS, internal standards. Automated compliance certificate generation. Scheduled compliance audits (daily/weekly).

4. **HIR Continuity Engine** — Crash recovery from HIR + Checkpoint System. State reconstruction by replaying post-checkpoint events. Data loss estimation on recovery. Integration with fleet orchestrator for agent reassignment after crash.

5. **HIR Analytics Dashboard** — Cross-session behavior analysis. Agent productivity metrics (tasks/day, cost/task, stall rate). Reasoning tier distribution over time. Anomaly trends (are stalls increasing?). Tool usage heatmaps.

---

## References

- Lyra ARCHITECTURE.md — HIR: Universal JSONL event stream, ReplayEngine, Compliance Verifier
- Lyra source: lyra-core/hir/emitter.py — Append-only JSONL emitter with async flush
- Lyra source: lyra-core/hir/replay.py — Session reconstruction and cross-session query
- Lyra source: lyra-core/hir/compliance.py — Policy verification engine
- Lyra source: lyra-core/hir/continuity.py — Crash recovery from HIR
- Chapter 364: Agent Execution Discipline — TDD state machine events in HIR
- Chapter 365: Agent Reasoning Architecture — reasoning events in HIR
- Chapter 363: Autonomous Agent Systems Engineering — budget, stall, hook events in HIR
- Chapter 359: Parallax Safety Pattern — safety events in HIR
- Chapter 362: Agent Fleet & Swarm Architecture — fleet events in HIR
