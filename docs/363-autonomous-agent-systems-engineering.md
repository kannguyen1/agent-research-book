# 363 — Autonomous Agent Systems Engineering: Continuous Mode, Goals & Checkpoints

**One-line definition.** Autonomous agent systems engineering is the discipline of designing agents that run continuously for hours or days — with goal decomposition, triple-budget governance, stall detection, checkpoint-recovery, and hook-driven lifecycle management — because an agent that needs a human to click "continue" every 10 minutes is not an agent; it's a chatbot with extra steps.

**Why this chapter exists.** Lyra's autonomous subsystem (Goal System, Continuous Mode, Scheduler, HookEngine with 27+ events, Checkpoint System with snapshot/rewind/30-day retention) represents the production engineering required to let agents run unattended for extended periods. This is the architecture that turns "the agent did one thing" into "the agent worked on this for 8 hours while I slept, and here's what it accomplished."

---

## 1. The Autonomy Thesis

### 1.1 Why Manual Mode Doesn't Scale

```
THE ATTENTION BOTTLENECK:

  Human attention is the scarcest resource in agent operations.
  
  Interactive mode: Human → prompt → agent works 2 min → "Continue?" → Human clicks
  ├── 30 interactions per day. Each requires human attention.
  ├── Agent spends 50% of wall time waiting for human.
  └── Human can't do deep work. Constantly interrupted.

  Continuous mode: Human → objective → agent works 8 hours → summary
  ├── 1 interaction per day. Human attention freed.
  ├── Agent spends 95%+ of wall time working.
  └── Human does deep work. Reviews agent output when convenient.

THE AUTONOMY THESIS:
  The highest-leverage agent is the one you don't have to watch.
  But "unwatched" doesn't mean "uncontrolled." It means:
  ├── Goals are decomposed, tracked, and reported on.
  ├── Budgets (token, time, cost) are enforced automatically.
  ├── Stalls are detected and recovered without human intervention.
  ├── State is checkpointed so crashes don't lose progress.
  └── Humans set the destination. The agent navigates the path.
```

### 1.2 The Autonomous Subsystem

```
┌──────────────────────────────────────────────────────────────────────┐
│                LYRA AUTONOMOUS SUBSYSTEM                               │
│                                                                       │
│  GOAL SYSTEM                                                         │
│  ├── Goal: "Migrate all microservices to async"                      │
│  ├── Decomposed into: Milestones → Tasks → Steps                     │
│  ├── Progress tracking: 62% complete, 186/300 tasks                  │
│  ├── Dependency awareness: Task 47 waiting for Task 46 completion     │
│  └── Re-planning: "Milestone 3 is blocked. Re-prioritize Milestone 4."│
│                                                                       │
│  CONTINUOUS MODE                                                      │
│  ├── Auto-loop: Agent completes task → picks next → continues        │
│  ├── No human prompt between tasks (goal provides direction)          │
│  ├── Periodic status reports: hourly summaries to human              │
│  └── Human override: "Pause." "Skip milestone 3." "Change priority." │
│                                                                       │
│  TRIPLE-BUDGET GOVERNANCE                                             │
│  ├── Token budget: Max 2M tokens per continuous session               │
│  ├── Time budget: Max 8 hours per continuous session                  │
│  ├── Cost budget: Max $50 per continuous session                      │
│  ├── Early warning: 80% consumed → notify human                       │
│  ├── Graceful stop: 95% consumed → finish current task, then stop     │
│  └── Hard stop: 100% consumed → stop immediately, checkpoint state    │
│                                                                       │
│  STALL DETECTION & RECOVERY                                           │
│  ├── "Agent hasn't produced output in 10 minutes" → investigate       │
│  ├── "Agent has been on the same task for 30 minutes" → escalate      │
│  ├── "Agent is looping (same action 5+ times)" → Pivot/Refine         │
│  └── "Agent is dead (process exited)" → restore from checkpoint       │
│                                                                       │
│  SCHEDULER                                                            │
│  ├── Cron-based: "Run supplier audit every Monday at 6am"             │
│  ├── Event-based: "When new data arrives in S3 → run analysis"        │
│  ├── Dependency-based: "When Squad Alpha finishes → start Squad Beta" │
│  └── Recurring: "Every hour, check for security advisories"           │
│                                                                       │
│  CHECKPOINT SYSTEM                                                    │
│  ├── Snapshot: Full state capture (goals, progress, memory, context)  │
│  ├── Frequency: Every 5 minutes + on every milestone completion       │
│  ├── Rewind: Restore to any checkpoint                                │
│  └── Retention: 30 days (configurable)                                │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. The Triple-Budget Governance Model

### 2.1 Why Budgets, Not Prompts, Control Autonomous Agents

```python
class TripleBudgetGovernor:
    """Token + Time + Cost budget enforcement for autonomous agents.
    
    Based on: Continuous-Claude relay-race pattern
    Lyra implementation: lyra-autonomous/budget_governor.py
    
    THE INSIGHT:
      Prompts can't control autonomous agents because the agent
      decides what to do next. Prompts are suggestions. Budgets are
      hard limits. When the budget runs out, the agent stops — period.
    """
    
    def __init__(self, config: dict):
        self.token_budget = config.get("max_tokens", 2_000_000)
        self.time_budget = config.get("max_duration_minutes", 480)  # 8 hours
        self.cost_budget = config.get("max_cost_usd", 50.00)
        
        self.tokens_used = 0
        self.start_time = None
        self.cost_incurred = 0.0
        
        # Warning thresholds
        self.WARN_PCT = 0.80   # 80% → notify human
        self.SOFT_STOP = 0.95  # 95% → finish current task, then stop
        self.HARD_STOP = 1.00  # 100% → stop immediately
    
    def check(self, agent_state: dict) -> str:
        """Check budgets. Return: 'continue', 'warn', 'soft_stop', 'hard_stop'."""
        
        token_pct = self.tokens_used / self.token_budget
        time_pct = (time.time() - self.start_time) / (self.time_budget * 60)
        cost_pct = self.cost_incurred / self.cost_budget
        
        # Take the most consumed budget
        most_consumed = max(token_pct, time_pct, cost_pct)
        
        if most_consumed >= self.HARD_STOP:
            return "hard_stop"  # STOP NOW. Checkpoint. Report.
        
        if most_consumed >= self.SOFT_STOP:
            return "soft_stop"  # Finish current task, then stop.
        
        if most_consumed >= self.WARN_PCT:
            self._notify_human({
                "token_pct": token_pct,
                "time_pct": time_pct,
                "cost_pct": cost_pct,
                "estimated_remaining": self._estimate_remaining(),
            })
            return "warn"  # Continue, but human has been notified.
        
        return "continue"
    
    def _on_hard_stop(self, agent):
        """Graceful shutdown with state preservation."""
        agent.checkpoint()       # Save everything
        agent.summarize()        # Write human-readable summary
        agent.cleanup()          # Close connections, release resources
        self._notify_human("Agent stopped: budget exhausted. Checkpoint saved.")
```

### 2.2 The Budget Configuration

```yaml
# Autonomous agent budget configurations by risk profile
budget_profiles:
  low_risk:       # Code analysis, documentation, research
    max_tokens: 5_000_000
    max_duration_minutes: 1440  # 24 hours
    max_cost_usd: 100.00
    human_approval: "notify_only"
    
  medium_risk:    # Code generation, test writing, data processing
    max_tokens: 2_000_000
    max_duration_minutes: 480   # 8 hours
    max_cost_usd: 50.00
    human_approval: "approve_milestones"
    
  high_risk:      # Production deployments, financial operations
    max_tokens: 500_000
    max_duration_minutes: 120   # 2 hours
    max_cost_usd: 25.00
    human_approval: "approve_every_step"
    
  critical:       # Safety-critical, PII, legal
    max_tokens: 100_000
    max_duration_minutes: 30
    max_cost_usd: 10.00
    human_approval: "approve_every_action"
```

---

## 3. The Checkpoint System

### 3.1 Why Checkpoints

```
THE CRASH PROBLEM:

  Agent runs for 6 hours. Completes 187 of 300 tasks. Spends $34.12.
  Then the process crashes (OOM, network partition, pod eviction).
  
  Without checkpoints: All 6 hours of progress lost. Restart from zero.
  With checkpoints: Restore from last checkpoint (5 minutes ago).
                    Resume at task 184. Lost 3 tasks of progress.
                    
  COST OF NO CHECKPOINTS:
  ├── Lost compute: 6 hours × 32 agents = 192 agent-hours
  ├── Lost cost: $34.12 in LLM spend (charged, work lost)
  ├── Lost time: Human waits another 6 hours for results
  └── Lost trust: "Can I rely on this agent for long tasks?" → No.
```

### 3.2 Checkpoint Architecture

```python
class CheckpointSystem:
    """Snapshot-based state preservation with rewind capability.
    
    Lyra implementation: lyra_core/checkpoint/
    
    CHECKPOINT CONTAINS:
      - Goal state: what are we trying to achieve? progress so far?
      - Agent state: current task, context window summary, memory pointers
      - Tool state: open files, active connections, pending operations
      - Budget state: tokens used, time elapsed, cost incurred
      - Fleet state (if applicable): squad assignments, DAG progress
    
    RETENTION POLICY:
      - Every 5 minutes: keep all (in-memory, fast)
      - Every milestone: keep all (persisted, durable)
      - Older than 1 hour: keep 1 per 15 minutes
      - Older than 1 day: keep 1 per hour
      - Older than 7 days: keep 1 per day
      - Older than 30 days: delete
    """
    
    def snapshot(self, agent) -> str:
        """Capture full agent state. Return checkpoint ID."""
        state = {
            "goals": agent.goals.serialize(),
            "progress": agent.progress.serialize(),
            "memory": agent.memory.snapshot(),
            "context": agent.context.summarize(),
            "budgets": agent.budget_governor.state(),
            "fleet": agent.fleet.snapshot() if agent.fleet else None,
            "timestamp": time.time(),
            "agent_version": agent.version,
        }
        
        checkpoint_id = self._save(state)
        
        # Prune old checkpoints according to retention policy
        self._prune()
        
        return checkpoint_id
    
    def restore(self, checkpoint_id: str) -> Agent:
        """Restore agent to a previous checkpoint."""
        state = self._load(checkpoint_id)
        
        agent = Agent.spawn(
            goals=state["goals"],
            memory=state["memory"],
            version=state["agent_version"],
        )
        agent.progress.restore(state["progress"])
        agent.budget_governor.restore(state["budgets"])
        
        if state["fleet"]:
            agent.fleet.restore(state["fleet"])
        
        return agent
    
    def rewind(self, agent, num_checkpoints: int = 1) -> Agent:
        """Rewind agent N checkpoints back. Useful after a bad decision."""
        checkpoints = self.list(agent.id)
        target = checkpoints[-(num_checkpoints + 1)]
        return self.restore(target)
```

---

## 4. The HookEngine: Event-Driven Agent Lifecycle

### 4.1 27+ Lifecycle Events

```python
class HookEngine:
    """Event-driven lifecycle management with 27+ hook points.
    
    Lyra implementation: lyra-hooks/
    
    HOOK TYPES:
      PreToolUse: Before any tool execution → Validate parameters, check permissions
      PostToolUse: After any tool execution → Format output, log, check invariants
      Lifecycle: Agent state transitions → Checkpoint, notify, update dashboard
      Session: Session start/end → Load memory, run Dream consolidation
      Notification: Human communication events → Format for channel, throttle
    """
    
    LIFECYCLE_EVENTS = [
        # Session lifecycle
        "SESSION_START",        # Agent initializes
        "SESSION_END",          # Agent completes or is killed
        "SESSION_PAUSE",        # Agent pauses (human interrupt)
        "SESSION_RESUME",       # Agent resumes from pause
        
        # Goal lifecycle
        "GOAL_CREATED",         # New goal defined
        "GOAL_DECOMPOSED",      # Goal broken into sub-tasks
        "MILESTONE_STARTED",    # Beginning a major milestone
        "MILESTONE_COMPLETED",  # Milestone achieved
        "GOAL_COMPLETED",       # Entire goal achieved
        "GOAL_FAILED",          # Goal cannot be completed
        "GOAL_REPLANNED",       # Goal strategy changed mid-execution
        
        # Task lifecycle
        "TASK_STARTED",         # Beginning a unit of work
        "TASK_COMPLETED",       # Task finished successfully
        "TASK_FAILED",          # Task could not be completed
        "TASK_RETRYING",        # Failed task being retried
        "TASK_REASSIGNED",      # Task moved to different agent
        
        # Budget lifecycle
        "BUDGET_WARNING",       # 80% of any budget consumed
        "BUDGET_SOFT_LIMIT",    # 95% consumed → finishing current task
        "BUDGET_EXHAUSTED",     # 100% consumed → hard stop
        
        # Anomaly lifecycle
        "STALL_DETECTED",       # Agent unresponsive > 10 min
        "LOOP_DETECTED",        # Same action repeated 5+ times
        "ANOMALY_DETECTED",     # Unusual behavior pattern
        "AGENT_KILLED",         # Agent terminated by watchdog
        
        # Checkpoint lifecycle
        "CHECKPOINT_CREATED",   # State snapshot saved
        "CHECKPOINT_RESTORED",  # Agent restored from checkpoint
        "CHECKPOINT_REWOUND",   # Agent rewound to earlier state
        
        # Human interaction
        "HUMAN_OVERRIDE",       # Human changed goal/priority
        "HUMAN_APPROVAL_NEEDED",# Waiting for human decision
        "STATUS_REPORT_DUE",    # Time for hourly status update
    ]
    
    def fire(self, event: str, agent, context: dict = None):
        """Fire a lifecycle event. Run all registered handlers."""
        handlers = self._handlers_for(event)
        
        for handler in handlers:
            try:
                handler(agent, context)
            except Exception as e:
                # Hook failure must not crash the agent
                self._log_hook_failure(event, handler, e)
```

---

## 5. Stall Detection & Pivot/Refine Recovery

```python
class StallDetector:
    """Detect and recover from agent stalls.
    
    Lyra implementation: lyra_core/loop/pivot_refine.py
    
    STALL TYPES:
      1. Output stall: No output produced in 10 minutes
      2. Progress stall: On same task for 30 minutes
      3. Loop stall: Same action repeated 5+ times
      4. Error loop: Failing, retrying, failing (same error)
      5. Decision paralysis: Agent keeps analyzing without acting
    """
    
    def detect(self, agent) -> str:
        """Check for all stall types. Return: 'ok' or stall type."""
        
        if self._time_since_last_output(agent) > 600:  # 10 minutes
            return "output_stall"
        
        if self._time_on_current_task(agent) > 1800:  # 30 minutes
            return "progress_stall"
        
        if self._consecutive_identical_actions(agent) >= 5:
            return "loop_stall"
        
        if self._error_loop_detected(agent):
            return "error_loop"
        
        return "ok"
    
    def recover(self, agent, stall_type: str):
        """Attempt recovery based on stall type."""
        
        if stall_type == "output_stall":
            # Agent might be stuck in an expensive reasoning step
            agent.interject("You've been silent for 10 minutes. Status?")
        
        elif stall_type == "progress_stall":
            # Agent is stuck on a task. Pivot: try a different approach.
            agent.pivot("This task has taken 30 minutes. Try an alternative approach or escalate.")
        
        elif stall_type == "loop_stall":
            # Agent is repeating. Force a different action.
            agent.refine("You've repeated the same action 5 times. Try something different. If the task is impossible, mark it as failed and move on.")
        
        elif stall_type == "error_loop":
            # Agent is failing and retrying with the same fix
            agent.checkpoint()  # Save state before escalation
            agent.escalate("Repeated failure on task. Human review needed.")
        
        # If recovery fails 3 times → escalate to human
        self.failed_recovery_count += 1
        if self.failed_recovery_count >= 3:
            agent.escalate("Cannot recover from stall after 3 attempts.")
```

---

## 6. Systems to Build

1. **Continuous Mode Runtime** — Goal decomposition engine, triple-budget governor, stall detector with Pivot/Refine recovery, checkpoint system with snapshot/rewind, and periodic status reporting. The runtime that makes "run for 8 hours unattended" reliable.

2. **Autonomous Session Dashboard** — Real-time view of running autonomous sessions: goal progress, budget consumption, recent activity, stall events, checkpoint history. Human can pause, re-prioritize, or kill any session.

3. **HookEngine Service** — Event-driven lifecycle management with 27+ hook points. Pluggable handlers. Hook failure isolation (hook crash must not crash agent). Hook execution audit trail.

4. **Checkpoint Manager** — Tiered retention (5-min → hourly → daily → 30-day). Snapshot integrity verification. Rewind testing (monthly: verify checkpoints actually restore correctly).

---

## References

- Lyra ARCHITECTURE.md — Autonomous Systems: Goal System, Continuous Mode, Scheduler, HookEngine, Checkpoint System
- [Continuous-Claude](https://github.com/AnandChowdhary/continuous-claude) — Relay-race autonomy pattern
- [LYRA_ULTRA_PLAN_11_AUTONOMOUS_SYSTEMS.md](plans/) — Complete autonomous blueprint
- [LYRA_ULTRA_PLAN_23_AGENT_AUTONOMY_FEDERATION.md](plans/) — Federation + autonomy
- Chapter 01: Agent Loop Architecture — the think→act→observe loop
- Chapter 29: Agent Durability & Idempotency — checkpointing, replay safety
