# 364 — Agent Execution Discipline: The TDD State Machine & Pivot/Refine Recovery

**One-line definition.** The TDD state machine is the disciplined execution backbone of an agent — a finite-state automaton (IDLE → PLAN → RED → GREEN → REFACTOR → SHIP) enforced by gate checks at every transition, with Pivot/Refine recovery loops and a LifecycleBus fan-out that broadcasts every state change to 6+ subscribers — because an agent without a disciplined execution state machine is an agent that ships untested code, loops indefinitely, and has no audit trail of what it did or why.

**Why this chapter exists.** Lyra's TDD gate (lyra-core/tdd/), Pivot/Refine recovery loop (lyra-core/loop/pivot_refine.py), HIR Emitter (lyra-core/hir/), and LifecycleBus fan-out architecture represent the most rigorous agent execution discipline in existence. This chapter deconstructs the state machine that ensures every agent action is planned, tested, verified, and auditable — the engineering discipline that separates a reliable autonomous agent from a stochastic text generator with a tool belt.

---

## 1. The Execution Discipline Thesis

### 1.1 Why Agents Need a State Machine

```
THE UNDISCIPLINED AGENT PROBLEM:

  Agent receives task: "Add user authentication to the API."
  
  Without state machine:
  ├── Agent writes code immediately (no plan, no tests)
  ├── Agent runs code → it fails → agent patches → fails again → patches
  ├── 20 minutes later: 8 patch attempts, no tests, uncertain correctness
  ├── Human reviews: "This... might work? I need to test it myself."
  └── Net result: Agent spent $4.20. Human still needs to verify everything.

  With TDD state machine:
  ├── IDLE → PLAN: Agent writes a plan. Gate: plan must cover all requirements.
  ├── PLAN → RED: Agent writes failing tests. Gate: tests must compile AND fail.
  ├── RED → GREEN: Agent writes minimal implementation. Gate: all tests pass.
  ├── GREEN → REFACTOR: Agent improves code. Gate: tests STILL pass after refactor.
  ├── REFACTOR → SHIP: Agent validates. Gate: coverage ≥ 80%, no regressions.
  └── Net result: Agent spent $3.80. Human can trust the output.

THE EXECUTION DISCIPLINE THESIS:
  The difference between a reliable agent and an unreliable one isn't
  the model. It's the execution discipline. A Haiku with a TDD state
  machine outperforms an Opus without one on any engineering task.
  
  The state machine provides:
  ├── Predictability: Every task follows the same disciplined path.
  ├── Auditability: Every state transition is logged (HIR event stream).
  ├── Recoverability: Stuck states have defined recovery transitions.
  └── Trust: Humans can verify "did it follow the process?" not "is the output right?"
```

### 1.2 The Full State Machine

```
┌──────────────────────────────────────────────────────────────────────┐
│                 LYRA TDD STATE MACHINE                                  │
│                                                                       │
│                        ┌─────────┐                                    │
│                        │  IDLE   │  ← Agent spawned, awaiting task     │
│                        └────┬────┘                                    │
│                             │ task_received                           │
│                             ▼                                         │
│                        ┌─────────┐                                    │
│                   ┌───→│  PLAN   │  ← Decompose, research, design     │
│                   │    └────┬────┘                                    │
│                   │         │ plan_approved (gate: requirements met)  │
│                   │         ▼                                         │
│                   │    ┌─────────┐                                    │
│                   │    │  RED    │  ← Write failing tests             │
│                   │    └────┬────┘                                    │
│                   │         │ tests_failing (gate: compile + fail)    │
│                   │         ▼                                         │
│                   │    ┌─────────┐                                    │
│                   │    │  GREEN  │  ← Write minimal implementation    │
│                   │    └────┬────┘                                    │
│                   │         │ tests_passing (gate: all green)         │
│                   │         ▼                                         │
│                   │    ┌──────────┐                                   │
│                   │    │ REFACTOR │  ← Improve, optimize, clean       │
│                   │    └────┬─────┘                                   │
│                   │         │ refactor_complete (gate: tests still pass)│
│                   │         ▼                                         │
│                   │    ┌─────────┐                                    │
│                   │    │  SHIP   │  ← Final validation, merge, deploy │
│                   │    └────┬────┘                                    │
│                   │         │ task_complete                           │
│                   │         ▼                                         │
│                   │    ┌─────────┐                                    │
│                   │    │  IDLE   │  ← Ready for next task             │
│                   │    └─────────┘                                    │
│                   │                                                   │
│                   │    RECOVERY TRANSITIONS (from any state):         │
│                   │    ├── STALL_DETECTED → PIVOT → back to PLAN      │
│                   │    ├── LOOP_DETECTED  → REFINE → back to RED      │
│                   │    ├── ERROR_LOOP     → ESCALATE → human reviews  │
│                   │    └── BUDGET_CRITICAL → CHECKPOINT → HARD_STOP   │
│                   └───────────────────────────────────────────────────┘
│                                                                       │
│  GATE CHECKS (enforced at every transition, not optional):            │
│  ├── PLAN gate:   All requirements covered? Dependencies identified?  │
│  ├── RED gate:    Tests compile? Tests actually FAIL (not pass/skip)? │
│  ├── GREEN gate:  All tests pass? No regressions? Coverage ≥ baseline?│
│  ├── REFACTOR gate: Tests still pass? Complexity reduced? No new deps?│
│  └── SHIP gate:   Coverage ≥ 80%? Security scan? Performance regress? │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. The TDD State Machine Implementation

### 2.1 State Transitions with Gate Enforcement

```python
class TDDStateMachine:
    """Disciplined execution state machine with gate-enforced transitions.
    
    Lyra implementation: lyra-core/tdd/gate.py
    
    Every state transition is:
      a) Gated (pre-conditions must be satisfied)
      b) Logged (HIR event emitted)
      c) Recoverable (failed gates → recovery path, not crash)
    """
    
    STATES = ["IDLE", "PLAN", "RED", "GREEN", "REFACTOR", "SHIP"]
    VALID_TRANSITIONS = {
        "IDLE":     ["PLAN"],
        "PLAN":     ["RED", "IDLE"],           # Back to IDLE if plan rejected
        "RED":      ["GREEN", "PLAN"],          # Back to PLAN if tests reveal design flaw
        "GREEN":    ["REFACTOR", "RED"],        # Back to RED if implementation breaks tests
        "REFACTOR": ["SHIP", "GREEN"],          # Back to GREEN if refactor introduces bug
        "SHIP":     ["IDLE"],                   # Task complete → next task
    }
    
    def __init__(self):
        self.state = "IDLE"
        self.hir = HIREmitter()       # Universal event stream (Ch 366)
        self.bus = LifecycleBus()     # Fan-out to subscribers
    
    def transition(self, target: str, context: dict) -> bool:
        """Attempt a state transition. Gate check must pass."""
        
        if target not in self.VALID_TRANSITIONS[self.state]:
            raise InvalidTransition(f"Cannot transition {self.state} → {target}")
        
        # GATE CHECK: pre-conditions for entering the target state
        gate_result = self._gate_check(self.state, target, context)
        
        if not gate_result.passed:
            # Gate failed. Log, emit event, and route to recovery.
            self.hir.emit("gate_failed", {
                "from": self.state,
                "to": target,
                "reason": gate_result.reason,
                "context": context,
            })
            self._handle_gate_failure(gate_result)
            return False
        
        # Transition approved
        old_state = self.state
        self.state = target
        
        # Emit HIR event for audit trail
        self.hir.emit("state_transition", {
            "from": old_state,
            "to": target,
            "gate_check": gate_result.summary,
            "timestamp": time.time(),
        })
        
        # Fan-out to lifecycle subscribers
        self.bus.publish(f"state.{target}", {
            "agent_id": context.get("agent_id"),
            "previous_state": old_state,
            "gate_result": gate_result.summary,
        })
        
        return True
    
    def _gate_check(self, from_state: str, to_state: str, ctx: dict) -> GateResult:
        """Run the gate check for this specific transition."""
        
        if to_state == "PLAN":
            return self._plan_gate(ctx)
        elif to_state == "RED":
            return self._red_gate(ctx)
        elif to_state == "GREEN":
            return self._green_gate(ctx)
        elif to_state == "REFACTOR":
            return self._refactor_gate(ctx)
        elif to_state == "SHIP":
            return self._ship_gate(ctx)
        
        return GateResult(passed=True, reason="no_gate", summary="No gate required")
    
    def _red_gate(self, ctx: dict) -> GateResult:
        """RED gate: tests must exist, compile, and FAIL."""
        tests = ctx.get("tests_written", [])
        
        if not tests:
            return GateResult(False, "no_tests", "No tests were written.")
        
        for test in tests:
            if not test.compiles:
                return GateResult(False, "compile_error",
                    f"Test '{test.name}' does not compile: {test.error}")
            if test.status == "pass":
                return GateResult(False, "test_already_passing",
                    f"Test '{test.name}' passes — it's not a failing test.")
            if test.status == "skip":
                return GateResult(False, "test_skipped",
                    f"Test '{test.name}' is skipped — must actually run.")
        
        return GateResult(True, "red_gate_passed",
            f"All {len(tests)} tests written, compile, and FAIL as expected.")
    
    def _green_gate(self, ctx: dict) -> GateResult:
        """GREEN gate: all tests must pass, coverage must not regress."""
        results = ctx.get("test_results", {})
        
        if results.get("failures", 0) > 0:
            return GateResult(False, "tests_failing",
                f"{results['failures']} test(s) still failing.")
        
        if results.get("errors", 0) > 0:
            return GateResult(False, "test_errors",
                f"{results['errors']} test(s) errored.")
        
        # Coverage must not regress from baseline
        current_cov = results.get("coverage", 0)
        baseline_cov = ctx.get("baseline_coverage", 0)
        if current_cov < baseline_cov:
            return GateResult(False, "coverage_regression",
                f"Coverage dropped from {baseline_cov}% to {current_cov}%.")
        
        return GateResult(True, "green_gate_passed",
            f"All tests pass. Coverage: {current_cov}%.")
    
    def _ship_gate(self, ctx: dict) -> GateResult:
        """SHIP gate: coverage ≥ 80%, security scan, no performance regression."""
        results = ctx.get("test_results", {})
        
        if results.get("coverage", 0) < 80:
            return GateResult(False, "coverage_below_threshold",
                f"Coverage {results['coverage']}% < 80% minimum.")
        
        security = ctx.get("security_scan", {})
        if security.get("critical", 0) > 0 or security.get("high", 0) > 0:
            return GateResult(False, "security_issues",
                f"Security: {security['critical']} critical, {security['high']} high.")
        
        perf = ctx.get("performance", {})
        if perf.get("regression_pct", 0) > 10:
            return GateResult(False, "performance_regression",
                f"Performance degraded by {perf['regression_pct']}%.")
        
        return GateResult(True, "ship_gate_passed", "Ready to ship.")
```

### 2.2 Gate Failure Recovery

```python
def _handle_gate_failure(self, result: GateResult):
    """Route gate failures to appropriate recovery strategy."""
    
    # Track consecutive gate failures
    self.gate_failure_count += 1
    
    if self.gate_failure_count >= 3:
        # Three failed gates in a row → escalate to human
        self.bus.publish("escalate.human_review", {
            "reason": f"Gate failed 3 consecutive times: {result.reason}",
            "state": self.state,
            "context": result.context,
        })
        return
    
    # Route based on failure type
    if result.reason == "compile_error":
        # Agent wrote broken test code → PIVOT back to RED
        self.pivot("Tests don't compile. Rewrite with correct syntax.")
    
    elif result.reason == "test_already_passing":
        # Agent wrote a test that doesn't test anything new → PIVOT
        self.pivot("Test already passes. Write a test for behavior that DOESN'T exist yet.")
    
    elif result.reason in ("tests_failing", "test_errors"):
        # Implementation is incorrect → REFINE back to GREEN
        self.refine("Tests are failing. Fix the implementation, not the tests.")
    
    elif result.reason == "coverage_regression":
        # Agent removed tests or added untested code → PIVOT
        self.pivot("Coverage dropped. Add tests for new code before proceeding.")
    
    elif result.reason == "coverage_below_threshold":
        # Not enough tests → PIVOT back to RED
        self.pivot(f"Coverage below 80%. Write additional tests.")
```

---

## 3. Pivot/Refine: The Agent Recovery Loop

### 3.1 Why Agents Get Stuck

```
HOW AGENTS FAIL (taxonomy from production Lyra traces):

  LOOP FAILURES (42% of stalls):
  ├── Agent writes code → runs tests → fails → writes same code → fails
  ├── Root cause: Agent doesn't recognize it's repeating.
  └── Fix: LoopDetector identifies 3+ near-identical actions → REFINE.

  STAGNATION FAILURES (31% of stalls):
  ├── Agent keeps analyzing, never acts. "Let me think about this..."
  ├── Root cause: Agent's reasoning budget consumed by indecision.
  └── Fix: ProgressMonitor detects 30min on same task → PIVOT.

  APPROACH FAILURES (18% of stalls):
  ├── Agent's approach is fundamentally wrong but agent doesn't realize it.
  ├── Root cause: Agent committed to first approach, never reconsidered.
  └── Fix: ApproachAuditor suggests alternative strategies → PIVOT.

  SILENT FAILURES (9% of stalls):
  ├── Agent process is alive but not producing output. Deadlocked.
  └── Fix: OutputWatchdog detects 10min silence → interject → PIVOT.
```

### 3.2 The Pivot/Refine Loop

```python
class PivotRefineLoop:
    """Agent recovery loop: detect stalls, apply recovery strategy.
    
    Lyra implementation: lyra-core/loop/pivot_refine.py
    
    TWO RECOVERY STRATEGIES:
      PIVOT:  Change the approach. "What you're doing isn't working.
              Try a completely different approach."
      REFINE: Improve the current approach. "You're close. Fix the
              specific thing that's failing."
    
    RULE OF THUMB:
      PIVOT after 2 REFINE attempts failed → approach is wrong.
      ESCALATE after 3 PIVOT attempts failed → human needed.
    """
    
    MAX_REFINE_ATTEMPTS = 2   # Refine twice before pivoting
    MAX_PIVOT_ATTEMPTS = 3    # Pivot three times before escalating
    
    def __init__(self, state_machine: TDDStateMachine):
        self.sm = state_machine
        self.refine_count = 0
        self.pivot_count = 0
        self.approach_history = []  # Track approaches tried
    
    def detect_stall(self, agent) -> str:
        """Return: 'ok', 'loop', 'stagnation', 'approach', 'silent'"""
        
        # Check: repeating the same action?
        recent = agent.action_history[-10:]
        if self._count_similar_actions(recent) >= 3:
            return "loop"
        
        # Check: stuck on same task too long?
        if agent.time_on_current_task > 1800:  # 30 minutes
            return "stagnation"
        
        # Check: no output in 10 minutes?
        if time.time() - agent.last_output_time > 600:
            return "silent"
        
        return "ok"
    
    def refine(self, agent, reason: str):
        """REFINE: Improve the current approach without changing it."""
        
        if self.refine_count >= self.MAX_REFINE_ATTEMPTS:
            # Too many refines → escalate to PIVOT
            self.pivot(agent, f"Refine failed {self.refine_count} times. {reason}")
            return
        
        self.refine_count += 1
        
        # Inject a refinement prompt into the agent's context
        agent.interject(f"""
        [REFINE ATTEMPT {self.refine_count}/{self.MAX_REFINE_ATTEMPTS}]
        Your current approach isn't working: {reason}
        
        Do NOT change your overall approach. Instead:
        1. Identify the specific thing that's failing.
        2. Fix JUST that thing.
        3. Verify the fix works before continuing.
        
        If this is your second refine attempt, consider that the approach
        itself may be wrong and a pivot will be triggered next.
        """)
    
    def pivot(self, agent, reason: str):
        """PIVOT: Abandon the current approach. Try something different."""
        
        if self.pivot_count >= self.MAX_PIVOT_ATTEMPTS:
            # Too many pivots → escalate to human
            agent.escalate(
                f"Cannot complete task after {self.pivot_count} pivots "
                f"and {self.refine_count} refines. Last reason: {reason}"
            )
            return
        
        self.pivot_count += 1
        self.refine_count = 0  # Reset refine counter for new approach
        
        # Save the failed approach for learning
        self.approach_history.append({
            "approach": agent.current_approach,
            "reason_failed": reason,
            "refine_attempts": self.refine_count,
        })
        
        # Send agent back to PLAN with a pivot directive
        agent.interject(f"""
        [PIVOT {self.pivot_count}/{self.MAX_PIVOT_ATTEMPTS}]
        Your current approach has failed: {reason}
        
        Approaches already tried (and failed):
        {self._format_approach_history()}
        
        ABANDON your current approach entirely. Return to PLAN state.
        Design a COMPLETELY DIFFERENT approach. Consider:
        - Different library or framework
        - Different architectural pattern
        - Decomposing the problem differently
        - Asking for human clarification if requirements are ambiguous
        
        The state machine will route you: SHIP → IDLE → PLAN (new approach).
        """)
        
        # Route back to PLAN via the state machine
        self.sm.transition("PLAN", {"reason": "pivot", "detail": reason})
```

---

## 4. The LifecycleBus: Fan-Out Architecture

### 4.1 Why a Bus, Not Direct Calls

```
WHY DIRECT SUBSCRIBER CALLS DON'T SCALE:

  Naive approach: When state changes, call each subscriber directly.
  
  class Agent:
      def on_state_change(self, new_state):
          self.hir.emit(new_state)         # HIR event stream
          self.skills.on_state(new_state)   # Skill activation
          self.dashboard.update(new_state)  # UI update
          self.metrics.record(new_state)    # Metric collection
          self.scheduler.on_state(new_state)# Cron/schedule
          self.memory.on_state(new_state)   # Memory consolidation
          self.hooks.fire(new_state)        # Hook execution
  
  Problems:
  ├── Adding a subscriber requires modifying Agent class (violates OCP).
  ├── Subscriber order is hardcoded (what if HIR should be last?).
  ├── Subscriber failure can crash the agent (no isolation).
  ├── Testing requires mocking all subscribers.
  └── Each subscriber runs synchronously → state transitions get slower.
```

### 4.2 The LifecycleBus Architecture

```python
class LifecycleBus:
    """Publish-subscribe event bus for agent lifecycle events.
    
    Lyra implementation: lyra-core/lifecycle/bus.py
    
    DESIGN PRINCIPLES:
      - Fire-and-forget: Publishers don't know about subscribers.
      - Isolated execution: Subscriber failure doesn't crash the agent.
      - Ordered fan-out: Subscribers with priority ordering.
      - Async-first: Non-critical subscribers run in background.
      - Observable: Every publish is logged to HIR for audit.
    """
    
    def __init__(self):
        self._subscribers: dict[str, list[Subscriber]] = {}
        self.hir = HIREmitter()
    
    def subscribe(self, event_pattern: str, handler: Callable,
                  priority: int = 100, async_mode: bool = True):
        """Register a subscriber for an event pattern.
        
        event_pattern: 'state.*' matches all state changes
                       'state.GREEN' matches only GREEN transitions
                       'gate.*' matches all gate events
        """
        sub = Subscriber(
            handler=handler,
            priority=priority,
            async_mode=async_mode,
        )
        
        if event_pattern not in self._subscribers:
            self._subscribers[event_pattern] = []
        self._subscribers[event_pattern].append(sub)
        self._subscribers[event_pattern].sort(key=lambda s: s.priority)
    
    def publish(self, event: str, data: dict):
        """Fan-out an event to all matching subscribers."""
        
        matched = self._match_subscribers(event)
        
        # 1. Synchronous subscribers first (critical path)
        for sub in matched:
            if not sub.async_mode:
                self._dispatch_sync(sub, event, data)
        
        # 2. Async subscribers (non-critical, fire-and-forget)
        for sub in matched:
            if sub.async_mode:
                self._dispatch_async(sub, event, data)
        
        # 3. Always log to HIR last (after all handlers)
        self.hir.emit(event, data)


# BUILT-IN SUBSCRIBERS (registered at agent init):

# Priority 10: HIR Emitter (always runs first)
bus.subscribe("*", hiremitter.record, priority=10, async_mode=False)

# Priority 20: State Validator (prevents invalid transitions)
bus.subscribe("state.*", state_validator.check, priority=20, async_mode=False)

# Priority 30: Hook Engine (27+ lifecycle hooks)
bus.subscribe("*", hook_engine.fire, priority=30, async_mode=True)

# Priority 40: Skill Activation (keyword-triggered skills)
bus.subscribe("state.PLAN", skill_registry.activate, priority=40, async_mode=True)

# Priority 50: Memory Consolidation (Dream cycle trigger)
bus.subscribe("state.SHIP", memory_consolidator.run, priority=50, async_mode=True)

# Priority 60: Dashboard Update (real-time UI)
bus.subscribe("*", dashboard.update, priority=60, async_mode=True)

# Priority 70: Metrics Collection (OpenTelemetry)
bus.subscribe("*", metrics.collect, priority=70, async_mode=True)

# Priority 80: Scheduler (cron/event/dependency triggers)
bus.subscribe("state.IDLE", scheduler.check_queue, priority=80, async_mode=True)

# Priority 90: Notification (human status updates)
bus.subscribe("state.SHIP", notifier.status_report, priority=90, async_mode=True)
bus.subscribe("gate.failed", notifier.warn_human, priority=90, async_mode=True)
```

---

## 5. The Full Execution Trace

```
WHAT HAPPENS WHEN AN AGENT COMPLETES A TASK:

  1. IDLE → PLAN
     ├── GATE: task_received (always passes)
     ├── HIR: {"event": "state_transition", "from": "IDLE", "to": "PLAN"}
     ├── LifecycleBus fans out to 7 subscribers
     ├── Skills activated: "planning" skill triggered by state.PLAN
     └── Agent writes plan in working memory

  2. PLAN → RED
     ├── GATE: plan_approved → requirements covered? dependencies identified?
     ├── HIR: {"event": "state_transition", "from": "PLAN", "to": "RED"}
     ├── Agent writes tests → they compile → they FAIL
     └── Gate passes: 3 tests written, all compile, all fail

  3. RED → GREEN
     ├── GATE: tests_failing → all compile? all fail?
     ├── HIR: {"event": "state_transition", "from": "RED", "to": "GREEN"}
     ├── Agent writes implementation → runs tests → 3/3 pass
     ├── STALL DETECTED: Agent stuck on one test for 12 minutes → REFINE
     ├── REFINE: "Fix the DB mock, not the test logic" → test passes
     └── Gate passes: all tests green, coverage 78% (baseline was 76%)

  4. GREEN → REFACTOR
     ├── GATE: tests_passing → all green? coverage not regressed?
     ├── HIR: {"event": "state_transition", "from": "GREEN", "to": "REFACTOR"}
     ├── Agent extracts helper, renames variables, removes duplication
     ├── Runs tests: still 3/3 pass, coverage 82%
     └── Gate passes: all tests still green, coverage improved

  5. REFACTOR → SHIP
     ├── GATE: refactor_complete → tests still pass? complexity reduced?
     ├── HIR: {"event": "state_transition", "from": "REFACTOR", "to": "SHIP"}
     ├── Final validation: security scan clean, no perf regression
     ├── Coverage check: 82% ≥ 80% minimum ✓
     └── Gate passes: ready to ship

  6, SHIP → IDLE
     ├── HIR: {"event": "state_transition", "from": "SHIP", "to": "IDLE"}
     ├── Memory consolidation triggered (Dream cycle)
     ├── Scheduler checks for next task
     ├── Status report sent to human
     └── Agent ready for next task

  TOTAL: 6 state transitions, 4 minutes 12 seconds, $0.87 in LLM costs.
  HUMAN: Reviews final output once. Confident because the process was followed.
```

---

## 6. Systems to Build

1. **TDD State Machine Runtime** — Finite-state automaton with gate-enforced transitions. All 6 states with recovery transitions. Gate check library (compile, fail, coverage, security, performance). Gate failure counter with escalation threshold.

2. **Pivot/Refine Recovery Engine** — Stall type detection (loop, stagnation, approach, silent). Refine strategy (fix specific failure, up to 2 attempts). Pivot strategy (abandon approach, redesign, up to 3 attempts). Escalation after all strategies exhausted.

3. **LifecycleBus Service** — Pattern-matching pub/sub with priority ordering. Synchronous critical path + async fire-and-forget. Subscriber isolation (one crash doesn't crash agent). Built-in subscribers: HIR, validator, hooks, skills, memory, dashboard, metrics, scheduler, notifier.

4. **Execution Audit Trail** — Every state transition, gate check, stall detection, and recovery action logged to HIR. Generate human-readable execution summary. Compliance verification: "Did the agent follow the TDD process for this task? Yes — here's the evidence."

---

## References

- Lyra ARCHITECTURE.md — Execution Engine: TDD Gate, Pivot/Refine, HIR Emitter, LifecycleBus
- Lyra source: lyra-core/tdd/gate.py — TDD state machine with gate enforcement
- Lyra source: lyra-core/loop/pivot_refine.py — Pivot/Refine recovery loop
- Lyra source: lyra-core/lifecycle/bus.py — LifecycleBus pub/sub architecture
- Chapter 338: Agent Skills Engineering & Tool Design — skill integration with state machine
- Chapter 363: Autonomous Agent Systems Engineering — stall detection, checkpoint, HookEngine
- Chapter 366: The Harness Intermediate Representation — HIR event stream, the universal audit trail
