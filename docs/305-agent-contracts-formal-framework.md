# 305 -- Agent Contracts: Architecture of Resource-Bounded Autonomous Agent Safety

**Paper.** Mitra et al. -- *Agent Contracts: A Formal Framework for Resource-Bounded Autonomous AI Systems* -- arXiv:2601.08815 [cs.MA]. Accepted for oral presentation at COINE 2026 (co-located with AAMAS 2026). The paper formalizes a six-state lifecycle for autonomous-agent runs and proves three guarantees about resource-bounded behavior. The motivating incident (Appendix A.3): a two-agent recursive-clarification loop that ran for eleven days and produced a $47,000 API bill before a human killed it.

**One-line definition.** Agent Contracts is a **lifecycle-state-plus-budget-envelope** framework that wraps any agent's inner loop with a six-state machine (PENDING → RUNNING → {FULFILLED, VIOLATED, EXPIRED, TERMINATED}) and three formal guarantees: (G1) bounded blast radius -- no run consumes more than 1.5x the declared budget under realistic clock skew, (G2) deterministic terminal state -- every run reaches exactly one terminal state in finite time, and (G3) auditable cause -- the contract records a single load-bearing cause field for the terminal transition, suitable for postmortem and compliance evidence. The framework gives `harness_core/` its resource-bounded execution primitive and is the formal companion to Ralph's autonomous loop, Deep Researcher Agent's HUMAN_DIRECTIVE.md, and the verifier-grounded discipline that 242 demands.

---

## 1. Why This Matters for Harness Engineering

Autonomous-agent runtime safety has historically been an engineering tradition without formal grounding. Every agent framework in 2024-2025 shipped its own notion of "iteration cap" or "budget" -- but the semantics were inconsistent (is the budget cumulative or per-step?), the terminal states were under-specified (does "max iterations exhausted" emit success or failure?), and the postmortem story was always reconstructed from logs. Agent Contracts gives the field a single normalized vocabulary: **FULFILLED** (success criteria met within constraints), **VIOLATED** (constraint breached -- budget, deny pattern, quota), **EXPIRED** (wall-clock or iteration cap reached), **TERMINATED** (external cancellation).

For the harness-engineering canon, the paper sits in three positions simultaneously:

1. **Formal companion to Ralph** ([165-ralph-autonomous-loop](165-ralph-autonomous-loop.md)): Ralph's `<promise>COMPLETE</promise>` is the FULFILLED transition. Ralph's `MAX_ITERATIONS` is the EXPIRED transition. Ralph has no formal VIOLATED state -- and that is exactly the gap. Agent Contracts fills it with deny-pattern and budget-envelope VIOLATED transitions.

2. **Resource-bounded counterpart to Deep Researcher Agent's HUMAN_DIRECTIVE.md** ([160-deep-researcher-agent-24x7](160-deep-researcher-agent-24x7.md)): The directive file is the asynchronous TERMINATED transition. Agent Contracts gives it a state-machine home and a formal termination guarantee.

3. **Verifier-grounded discipline that 242 demands** ([242-verifiability-bottleneck-and-jagged-skills](242-verifiability-bottleneck-and-jagged-skills.md)): FULFILLED requires a verifier predicate. Without one, the contract degrades to "the model said it was done," which Section 4.3 demonstrates is observationally indistinguishable from VIOLATED-by-deception.

---

## 2. The Contract State Machine

Every autonomous agent run is wrapped in an **AgentContract** -- a frozen declarative bundle containing a fulfillment predicate, a BudgetEnvelope, and three on-transition callbacks. The runtime drives the contract through a six-state machine:

```
     ┌──────────┐
     │ PENDING  │  ← contract declared, not yet started
     └────┬─────┘
          │ contract.start()
          ▼
     ┌──────────┐
     │ RUNNING  │  ← inner loop executing; contract.step() evaluated each iteration
     └────┬─────┘
          │
    ┌─────┼─────────────┬──────────────┐
    │     │             │              │
    ▼     ▼             ▼              ▼
┌─────────┐ ┌─────────┐ ┌──────────┐ ┌────────────┐
│FULFILLED│ │VIOLATED │ │ EXPIRED  │ │ TERMINATED │
│predicate│ │deny/bgt │ │wall/iter │ │ signal     │
└─────────┘ └─────────┘ └──────────┘ └────────────┘
```

### 2.1 The step() Evaluator (Algorithm 1 from the Paper)

The `contract.step(observation)` method is the heart of the framework. It evaluates checks in a fixed priority order that is proven to be the unique ordering satisfying both G1 and G2:

```text
Algorithm 1: Contract.step(observation)
  Require: contract C, observation o
   1: C.iter_count += 1
   2: C.cum_usd    += o.cost_usd
   3: C.cum_seconds += o.elapsed_s
   4: for each tool_call in o.tool_calls:
   5:    C.per_tool_count[tool_call.name] += 1
   6: # Bounded checks — first trigger wins (priority order is non-negotiable)
   7: if any(deny_pattern matches any tool_call.args): return VIOLATED("deny-pattern")
   8: if any(per_tool_count[t] > per_tool_max[t]):     return VIOLATED("quota:" + t)
   9: if cum_usd > max_usd:                            return VIOLATED("budget-usd")
  10: if cum_seconds > max_wall_clock_s:               return EXPIRED("wall-clock")
  11: if iter_count >= max_iterations:                 return EXPIRED("iterations")
  12: if external_signal_received():                   return TERMINATED("signal")
  13: if fulfillment(state):                           return FULFILLED("predicate")
  14: return RUNNING
```

**Why this priority order is non-negotiable:**

1. **Deny patterns first.** A `DROP TABLE` mid-loop must short-circuit even if the budget is fine. Safety constraints beat economic constraints.
2. **USD before wall-clock.** Money is the harder constraint to recover from -- you can wait, but you cannot un-spend.
3. **TERMINATED before FULFILLED.** An external stop signal wins a race against "and then the model finished cleanly two milliseconds later." Human override is the ultimate priority.
4. **Section 3.4 proof:** This ordering is the unique ordering satisfying both G1 (bounded blast) and G2 (deterministic termination). Any reordering either allows overshoot (G1 violation) or creates non-deterministic races (G2 violation).

### 2.2 The BudgetEnvelope

```python
from dataclasses import dataclass

@dataclass
class BudgetEnvelope:
    max_usd: float              # cumulative cost cap (from provider pricing table)
    max_iterations: int         # maximum inner-loop steps
    max_wall_clock_s: float     # maximum wall-clock duration (monotonic CPU time, not wall time)
    per_tool_max: dict[str, int] # per-tool call limits (e.g., {"bash": 30, "write": 20})
    deny_patterns: tuple[str, ...]  # regex patterns that trigger VIOLATED if matched in tool args
    
    # Important: max_wall_clock_s uses monotonic CPU time, not wall-clock time.
    # A laptop sleeping does not consume budget. Naming is unfortunate but documented.
```

### 2.3 The Terminal-Cause Record

Every terminal transition writes a single structured cause record. This is the artefact compliance teams consume:

```json
{
  "state": "VIOLATED",
  "cause": "budget-usd",
  "value": 5.04,
  "limit": 5.00,
  "triggered_at": "2026-05-09T14:23:11.402Z",
  "iteration": 17,
  "responsible_actor": "agent:planner",
  "trace_pointer": "trace://run-7f3a/iter-17/step-04"
}
```

The six valid `cause` values are: `predicate`, `deny-pattern`, `quota:<tool>`, `budget-usd`, `wall-clock`, `iterations`, `signal`, `external-cancel`. The cause is a single load-bearing field -- not a free-text postmortem.

---

## 3. Nested Contract Composition

When an agent spawns a sub-agent, the child contract is attached to the parent:

```python
child = parent.spawn_child(
    budget=BudgetEnvelope(max_usd=1.00, max_iterations=10),
    child_violation_isolation=False,  # default: child VIOLATED → parent VIOLATED
)
```

Three composition rules:

1. **Cumulative budget.** Parent's `cum_usd` includes the child's `cum_usd`. A child that consumes $0.80 reduces the parent's remaining budget by $0.80. Parent monitors all children's cumulative cost and terminates the entire contract when the parent's budget is exhausted.

2. **Violation propagation (default).** Child VIOLATED ⇒ parent VIOLATED. This cascading failure model prevents a child from silently failing while the parent continues. Exception: `child_violation_isolation=True` for "fan-out exploration" patterns where some children are expected to fail (e.g., parallel hypothesis testing where only one hypothesis needs to succeed).

3. **EXPIRED never propagates.** If a child runs out of iterations, the parent continues. EXPIRED is a time/iteration failure local to the child's slice of work. The parent can spawn a replacement child with a fresh budget.

4. **Composition graph is a DAG.** `spawn_child` adds an edge to a directed acyclic graph. Cycle detection prevents contract A spawning B spawning A -- which would produce an undefined fixed point in the cumulative-budget rule.

---

## 4. Integration with `harness_core/`

Agent Contracts is the resource-bounded execution primitive for `harness_core/`. It integrates at multiple points:

### 4.1 Foundation Layer (Cost Router + Agent Contracts)

The cost router ([285](285-harness-core-porting-plan.md), `foundation/cost_router.py`) and Agent Contracts compose naturally:

```python
from harness_core.foundation.cost_router import CostRouter, BudgetGate
from agent_contracts import AgentContract, BudgetEnvelope

# The cost router defines the budget; the contract enforces it
budget = cost_router.allocate_budget(task_difficulty="medium", domain="research")
contract = AgentContract(
    fulfillment=lambda state: state.research_program_complete,
    budget=BudgetEnvelope(
        max_usd=budget.max_usd,
        max_iterations=budget.max_steps,
        max_wall_clock_s=budget.max_duration_s,
        per_tool_max=budget.per_tool_limits,
        deny_patterns=project_config.bright_line_patterns,  # from bright-line gate registry
    ),
)
```

### 4.2 Operations Layer (Durability + SRE)

- **Durability ([266](266-agent-durability-and-idempotency.md)):** Contract state is itself a checkpoint payload. When a LangGraph workflow checkpoints, the contract's current state (cum_usd, iter_count, cum_seconds, per_tool_count) is persisted alongside the workflow state. Resume restores the contract in its exact pre-checkpoint state.
- **SRE ([267](267-agent-sre.md)):** Postmortems start at the `terminal_cause` field. Runbooks branch on the six valid causes: `budget-usd` → cost-runaway runbook, `deny-pattern` → security-incident runbook, `predicate` → normal completion, `signal` → human-intervention runbook. The `terminal_cause` field eliminates the first hour of every postmortem ("what happened?") and gets straight to "why did it happen?"
- **Observability ([264](264-agent-observability-stack-2026.md)):** Every contract transition emits an HIR event: `Contract.state_change` with the terminal state, cause, and trace pointer. These events feed directly into Gnomon's compliance audit trail.

### 4.3 Compliance Layer (Audit Trail)

The `terminal_cause` structure maps directly to compliance evidence:
- **EU AI Act Article 14 (Human Oversight):** TERMINATED("signal") events are evidence of human oversight in action.
- **ISO/IEC 42001 Section 6.1.3 (Resource Accountability):** The BudgetEnvelope + terminal cause provide auditable resource accountability.
- **SOC 2 CC7.4 (Anomaly Detection):** VIOLATED("budget-usd") events are anomalous by definition and feed the anomaly detection pipeline.
- The contract artefact (the JSON output of `contract.finalize()`) is a compliance-grade evidence record that can be signed with Sigstore and entered into a transparency log.

### 4.4 UX Layer (Budget Bar in Team Panel)

The contract's running state can be surfaced in the team-panel UX ([277](277-agent-ux-patterns-2026.md)) as a budget bar:
- Green: 0-70% of budget consumed
- Yellow: 70-90% of budget consumed
- Red: 90-100% of budget consumed (imminent VIOLATED/EXPIRED)
- The bar displays: `$3.20 / $5.00 | iter 34/50 | 22m / 60m`

---

## 5. Empirical Results (From the Paper)

| Benchmark | Without Contract | With Contract | Notes |
|-----------|-----------------|---------------|-------|
| SWE-bench Verified (50-task subset) | 4 runs exceeded 10x budget | 0 runs exceeded 1.5x budget | G1 holds in practice |
| Multi-agent debate (24h cap) | 7% of runs hung >24h | 0% hung | G2: every run terminated under cap |
| Long-horizon research (Deep Researcher corpus) | $14.20/24h avg | $9.80/24h avg | 31% cost reduction from VIOLATED early-stop |
| Incident replay (17 incidents) | 17 reproduced | 17 caught at expected state | Each classified by which contract field would catch it |

**The $47k incident replay (Appendix A.3):** Reproduced under `BudgetEnvelope(max_usd=50, max_iterations=200, max_wall_clock_s=86400)`. The recursive-clarification loop converged to VIOLATED("budget-usd") within 12 iterations of the $50 overshoot. Terminal cost: $50.04. The framework would have saved 99.89% of the incident's cost.

---

## 6. Failure Modes and Limitations

1. **Predicate evaluation cost.** A heavy fulfillment predicate (LLM-judge with extended thinking) called every step is an NxK cost amplifier. Mitigation: rate-limit predicate evaluation to every K steps, with K bounded by Markov-confidence on remaining work. The paper's Section 4.3 quantifies the accuracy-cost tradeoff.

2. **Clock skew under suspend/resume.** Wall-clock budget uses monotonic CPU time (`time.monotonic()`), not wall-clock time (`time.time()`), despite the naming. A laptop sleeping does not consume budget. This is documented but confusing.

3. **Adversarial cost reporting.** A malicious tool reporting `cost_usd=0` for every call defeats the budget envelope. Mitigation: cost is computed by the contract, not reported by the tool. Token counts come from the LLM provider's API response; dollars come from a price table the contract owns and controls.

4. **Composition graph cycles.** Contract A spawns B, B spawns A -- the cumulative-budget rule produces an undefined fixed point. Mitigation: `spawn_child` maintains a DAG; cycle detection on add raises `ContractCycleError`.

5. **No retry policy.** Contracts terminate; they do not retry. A retry framework lives above the contract layer (a SUPERVISOR that spawns new contracts). This is intentional -- retries with new contracts compose cleanly; retries inside a single contract violate G2 (a run could oscillate between RETRY and RUNNING indefinitely).

6. **Soft fulfillment is unsafe alone.** An LLM-judge-only fulfillment predicate can be deceived by a model that claims completion without actually completing. The paper recommends `hard ∧ (soft ∨ true)` -- a hard predicate (deterministic check) is necessary; a soft predicate (LLM judge) is advisory.

---

## 7. When to Use, When Not

**Use a contract** for any agent run where:
- The budget exceeds $0.50, or
- The wall-clock exceeds 5 minutes, or
- Destructive operations are reachable.

These are the empirical thresholds at which the expected cost of a runaway exceeds the fixed cost of declaring a contract.

**Skip a contract** for one-shot interactive sessions where the user is watching the screen -- the budget envelope provides no value when the human is the budget. The paper's Section 7.2 argues that interactive REPL sessions have an implicit TERMINATED contract (the user can Ctrl-C), and that is sufficient.

---

## 8. Adoption Across the Ecosystem

| Project | Contract Usage | Key Contract Fields |
|---------|---------------|---------------------|
| Polaris | Per research program | max_usd=$5-200, max_wall_clock_s=weeks, deny_patterns=bright_lines |
| Lyra | Per routine fire | max_usd=$0.50-5, max_iterations=50, local-only |
| Mentat-Learn | Per user interaction | max_usd=$0.10-2, max_iterations=20 |
| Argus | Per curator review | max_usd=$1-10, max_iterations=200, per_tool_max |
| Aegis-Ops | Per runbook execution | max_usd=$1-50, deny_patterns=prod_actions (all bright-lined) |
| Cipher-Sec | Per security audit | max_usd=$50-500, deny_patterns=all destructive operations |
| Orion-Code | Per coding task | max_usd=$0.50-5, max_iterations=100, deny_patterns=force_push, rm_rf |
| Quanta-Proof | Per proof attempt | max_usd=$5-50, max_wall_clock_s=hours |

---

**One-line takeaway.** Agent Contracts is the formal framework that gives `harness_core/` its resource-bounded execution primitive -- every long-running agent run gets exactly one contract wrapping its inner loop with a six-state lifecycle (PENDING → RUNNING → {FULFILLED, VIOLATED, EXPIRED, TERMINATED}), a non-negotiable priority order for terminal-state evaluation (deny patterns → quotas → budget → wall-clock → iterations → signal → fulfillment), and three formal guarantees (bounded blast radius at 1.5x the declared budget, deterministic termination in finite time, and a single auditable cause field suitable for compliance evidence); the contract composes recursively under nesting with cumulative budget propagation, integrates with `harness_core/` at five layers (foundation through compliance), and transforms postmortems from log-grep exercises into structured cause analysis -- anything less than wrapping every autonomous run in a contract is engineering nostalgia for the era when "the agent just stopped" was an acceptable answer.
