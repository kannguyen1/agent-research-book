# 336 — Agent Observability & Production Debugging: Seeing the Invisible

**One-line definition.** Agent observability is the discipline of instrumenting multi-step, non-deterministic AI agents so that every decision, tool call, model inference, cost accrual, and failure mode is traceable, queryable, and debuggable in production — because "the agent gave a wrong answer" is not a bug report, it's the start of an investigation.

**Why this chapter exists.** Every Principal JD requires observability. NVIDIA: "Tracing, logging, monitoring infrastructure." SAP: "Monitoring architecture for agent fleets." Wells Fargo: "Rigorous validation and monitoring." An agent platform without observability is a black box that will be shut down after the first production incident.

---

## 1. Why Agent Observability Is Harder Than Microservice Observability

### 1.1 The Fundamental Difference

```
MICROSERVICE REQUEST (easy to observe):
  GET /api/suppliers/ABC-123 → 200 OK (143ms)
  ├── DB query: 12ms
  ├── Cache check: 1ms
  └── Serialization: 2ms
  → Deterministic. Same input = same trace structure. Easy.

AGENT TASK (hard to observe):
  "Analyze supplier risk in APAC region"
  ├── Step 1: Plan → "I'll query the DB, check risk API, search KB"
  ├── Step 2: Tool call search_procurement_db("APAC suppliers risk") → 23 rows
  ├── Step 3: Think → "23 suppliers found. Need risk scores. Call risk API."
  ├── Step 4: Tool call query_supplier_risk(["SUPP-001", ...]) → 12 results
  ├── Step 5: Think → "3 high-risk. Should I check financial data too?"
  ├── Step 6: Tool call check_financial_health("SUPP-X-001") → Risk 8.7/10
  ├── Step 7: Tool call search_knowledge_base("mitigation strategies")
  ├── Step 8: Think → "I have enough. Generating report."
  ├── Step 9: Generate final output (3-page report)
  └── Step 10: Done
  → Non-deterministic. Different every time. LLM decides the path.
```

### 1.2 The Observability Stack

```
┌─────────────────────────────────────────────────────────────────┐
│                    AGENT OBSERVABILITY STACK                       │
│                                                                   │
│  LAYER 4: BUSINESS METRICS (what value did we create?)           │
│  ├── Tasks completed, time saved, ROI, user satisfaction         │
│  └── Tool: Metabase, Looker, custom dashboards                   │
│                                                                   │
│  LAYER 3: AGENT ANALYTICS (how well is the agent performing?)    │
│  ├── Success rate, step count, cost, latency, model distribution │
│  ├── Hallucination rate, policy violations, human override rate  │
│  └── Tool: LangFuse, LangSmith, Weave, custom analytics          │
│                                                                   │
│  LAYER 2: DISTRIBUTED TRACING (what happened step by step?)      │
│  ├── Full trace: every step, tool call, LLM call, decision point │
│  ├── Span attributes: model, tokens, cost, latency, cache hit    │
│  └── Tool: OpenTelemetry + Tempo/Honeycomb/Datadog               │
│                                                                   │
│  LAYER 1: INFRASTRUCTURE (is the system healthy?)                │
│  ├── CPU, memory, pod status, queue depth, error rate            │
│  ├── LLM provider health, rate limit status, circuit breakers    │
│  └── Tool: Prometheus + Grafana, Datadog, CloudWatch             │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. The Agent Trace — Your Most Important Artifact

### 2.1 The Ideal Trace Schema

```python
from dataclasses import dataclass, field
from datetime import datetime
from enum import Enum
import uuid

class SpanKind(Enum):
    TASK = "task"            # Entire user request
    STEP = "step"            # One iteration of the agent loop
    LLM_CALL = "llm_call"    # One call to an LLM
    TOOL_CALL = "tool_call"  # One tool invocation
    PLANNING = "planning"    # Agent planning/thinking
    EVALUATION = "evaluation"# Verifier/evaluator pass

@dataclass
class AgentSpan:
    span_id: str = field(default_factory=lambda: str(uuid.uuid4()))
    trace_id: str = ""
    parent_span_id: str | None = None
    kind: SpanKind = SpanKind.STEP
    
    # Timing
    start_time: datetime = field(default_factory=datetime.utcnow)
    end_time: datetime | None = None
    
    # Identity
    agent_id: str = ""
    agent_version: str = ""
    session_id: str = ""
    user_id: str = ""
    
    # Content (for debugging)
    input: dict | None = None       # What went in
    output: dict | None = None      # What came out (truncated)
    thinking: str | None = None     # Model's reasoning trace
    
    # Model details (for LLM spans)
    model: str | None = None
    input_tokens: int = 0
    output_tokens: int = 0
    cache_hit_tokens: int = 0
    cost_usd: float = 0.0
    
    # Tool details (for tool spans)
    tool_name: str | None = None
    tool_input: dict | None = None
    tool_output_summary: str | None = None
    tool_error: str | None = None
    
    # Status
    status: str = "ok"  # ok | error | timeout | policy_blocked
    error_message: str | None = None
    
    # Metadata
    tags: dict = field(default_factory=dict)
    
    @property
    def duration_ms(self) -> float:
        if self.end_time:
            return (self.end_time - self.start_time).total_seconds() * 1000
        return 0
```

### 2.2 The Three Questions Every Trace Must Answer

```
QUESTION 1: WHAT HAPPENED?
  "The agent took 8 steps, called 3 tools, used Claude Sonnet,
   cost $0.47, and completed in 12.3 seconds."
  → Answered by: trace visualization (waterfall chart)

QUESTION 2: WHY DID IT HAPPEN?
  "The agent chose to call the risk API because it found 23
   suppliers in the procurement DB and needed risk scores.
   It used Sonnet instead of Opus because the task was classified
   as 'standard analysis' by the model router."
  → Answered by: thinking traces + decision annotations

QUESTION 3: WAS IT WORTH IT?
  "The agent spent $0.47 to save 15 minutes of analyst time
   worth $8.50. ROI: 18:1. The analysis was 94% accurate vs.
   human baseline of 97% at 100× the cost."
  → Answered by: business metrics layer
```

---

## 3. The Production Debugging Workflow

### 3.1 The Diagnosis Hierarchy

```
WHEN AN AGENT FAILS IN PRODUCTION:

LEVEL 1: CHECK THE TRACE (5 seconds)
  └── Open trace URL. Skim the waterfall.
      "Is there an obvious error? Tool timeout? LLM refused?
       Policy blocked?"

LEVEL 2: CHECK THE METRICS (30 seconds)
  └── Is this an isolated incident or a pattern?
      "Error rate for this agent: 0.3% → 12% in last hour."
      → Something changed. Check recent deploys.

LEVEL 3: READ THE THINKING TRACE (2 minutes)
  └── What was the agent thinking when it failed?
      "Ah — the model hallucinated a supplier ID and the
       subsequent tool call failed with 'not found'."

LEVEL 4: REPRODUCE LOCALLY (15 minutes)
  └── Replay the exact session with the same inputs.
      "Does it fail deterministically or was this a sampling fluke?"

LEVEL 5: CHECK THE DATA (30 minutes)
  └── Was the input data different from training/eval data?
      "The supplier had a null field that the agent wasn't
       expecting. The tool schema didn't mark it as optional."

LEVEL 6: DEEP DIVE (hours)
  └── Full root cause analysis. Update eval suite with this case.
      "This is a new failure mode. Add to eval dataset, retrain
       prompt, update tool schema, deploy fix."
```

### 3.2 Common Failure Modes and Their Traces

```
FAILURE: "Agent got stuck in a loop"
TRACE SIGNATURE:
  Step 5: search_kb("mitigation strategies") → "No results"
  Step 6: search_kb("mitigation") → "No results"
  Step 7: search_kb("strategies") → "No results"
  Step 8: search_kb("mitigate") → "No results"
  ...
  Step 23: Budget exhausted
  
  DIAGNOSIS: Tool returned empty results. Agent kept re-querying
  instead of reporting "I couldn't find mitigation strategies."
  
  FIX: Add instruction: "If search returns no results after 2 attempts,
  report that information is unavailable and proceed."

FAILURE: "Agent hallucinated data"
TRACE SIGNATURE:
  Step 2: search_procurement_db("Q2 supplier performance") → 23 rows
  Step 5: Agent output: "Supplier X revenue declined 12% YoY to $4.2B"
  But: revenue data was NOT in the 23 rows returned.
  
  DIAGNOSIS: Agent invented plausible-sounding numbers.
  
  FIX: Add hallucination check: "Every numerical claim must cite
  the exact tool call and row that produced it."

FAILURE: "Agent cost spike"
TRACE SIGNATURE:
  Step 1: Opus model (planning) — $0.15
  Step 3: Opus model (simple extraction) — $0.42  ← should be Haiku!
  Step 7: Opus model (formatting) — $0.38  ← should be Haiku!
  
  DIAGNOSIS: Model router misclassifying tasks. Opus used for
  extraction and formatting instead of just planning.
  
  FIX: Update router rules. Add step-type annotations to agent definition.
```

---

## 4. Building the Observability Platform

### 4.1 The Agent Telemetry SDK

```python
class AgentTelemetry:
    """Drop-in observability for any agent loop."""
    
    def __init__(self, exporter: TraceExporter):
        self.exporter = exporter
        self._active_traces: dict[str, AgentSpan] = {}
    
    def start_task(
        self,
        task_id: str,
        instruction: str,
        agent_id: str,
        user_id: str,
    ) -> AgentSpan:
        span = AgentSpan(
            trace_id=str(uuid.uuid4()),
            kind=SpanKind.TASK,
            agent_id=agent_id,
            user_id=user_id,
            input={"instruction": instruction},
            tags={"task_id": task_id},
        )
        self._active_traces[task_id] = span
        return span
    
    def start_step(
        self,
        task_id: str,
        step_number: int,
    ) -> AgentSpan:
        parent = self._active_traces[task_id]
        span = AgentSpan(
            trace_id=parent.trace_id,
            parent_span_id=parent.span_id,
            kind=SpanKind.STEP,
            agent_id=parent.agent_id,
            tags={"step_number": step_number},
        )
        return span
    
    def record_llm_call(
        self,
        task_id: str,
        parent_span: AgentSpan,
        model: str,
        input_tokens: int,
        output_tokens: int,
        cache_hit_tokens: int,
        thinking: str,
    ) -> AgentSpan:
        span = AgentSpan(
            trace_id=parent_span.trace_id,
            parent_span_id=parent_span.span_id,
            kind=SpanKind.LLM_CALL,
            model=model,
            input_tokens=input_tokens,
            output_tokens=output_tokens,
            cache_hit_tokens=cache_hit_tokens,
            cost_usd=compute_cost(model, input_tokens, output_tokens, cache_hit_tokens),
            thinking=thinking,
        )
        self.exporter.export(span)
        return span
    
    def record_tool_call(
        self,
        task_id: str,
        parent_span: AgentSpan,
        tool_name: str,
        tool_input: dict,
        tool_output: str,
        duration_ms: float,
        error: str | None = None,
    ) -> AgentSpan:
        span = AgentSpan(
            trace_id=parent_span.trace_id,
            parent_span_id=parent_span.span_id,
            kind=SpanKind.TOOL_CALL,
            tool_name=tool_name,
            tool_input=tool_input,
            tool_output_summary=tool_output[:1000],  # Truncate for storage
            tool_error=error,
            duration_ms=duration_ms,
            status="error" if error else "ok",
        )
        self.exporter.export(span)
        return span
    
    def finish_span(self, span: AgentSpan, output: dict | None = None):
        span.end_time = datetime.utcnow()
        if output:
            span.output = {k: str(v)[:500] for k, v in output.items()}
        self.exporter.export(span)
```

### 4.2 The Debugging UI

A Principal must be able to give a support engineer this URL: `https://obs.company.com/traces/trace_abc123` and have them understand what happened in under 60 seconds.

```
THE TRACE VIEWER UI:

┌─────────────────────────────────────────────────────────────────┐
│ Trace: trace_abc123                   Duration: 12.3s  Cost: $0.47│
│ Agent: procurement-risk-analyzer v2.4  User: maria.garcia@sap.com│
├─────────────────────────────────────────────────────────────────┤
│                                                                   │
│  ██████ STEP 1: Planning (Opus)                   0.8s    $0.15  │
│  ├─ Thinking: "I need to query procurement data..."              │
│                                                                   │
│  ██████████ STEP 2: search_procurement_db        2.1s    $0.00  │
│  ├─ Query: "supplier risk APAC Q2 2026"                          │
│  └─ Result: 23 rows returned                                    │
│                                                                   │
│  ████ STEP 3: LLM Call (Sonnet)                   0.3s    $0.08  │
│  ├─ Thinking: "23 suppliers. Need risk scores..."                │
│                                                                   │
│  ██████████████ STEP 4: query_supplier_risk      3.5s    $0.00  │
│  ├─ Input: ["SUPP-001", "SUPP-002", ...] (12 IDs)               │
│  └─ Result: 12 risk scores returned                             │
│                                                                   │
│  ████ STEP 5: LLM Call (Sonnet)                   0.2s    $0.06  │
│  ├─ Thinking: "3 high-risk. Checking financials..."              │
│                                                                   │
│  ██████ STEP 6: check_financial_health           1.8s    $0.00  │
│  └─ Result: SUPP-X-001: Risk 8.7, SUPP-Y-045: Risk 7.9         │
│                                                                   │
│  ██ STEP 7: LLM Call (Haiku)                     0.1s    $0.02  │
│  └─ Extraction: structured risk factors                         │
│                                                                   │
│  ██████ STEP 8: LLM Call (Sonnet — final)         2.2s    $0.16  │
│  └─ Output: 3-page risk analysis report                         │
│                                                                   │
├─────────────────────────────────────────────────────────────────┤
│  SUMMARY                                                          │
│  Steps: 8  |  LLM Calls: 4  |  Tool Calls: 3                    │
│  Models: Opus×1, Sonnet×3, Haiku×1                              │
│  Tokens: 12,450 in, 3,210 out  |  Cache hits: 4,200             │
│  Cost: $0.47  |  Saved vs all-Opus: $1.83 (79% savings)         │
│                                                                   │
│  [Export Trace] [Share Link] [Add to Eval Dataset] [Flag Issue]  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 5. Alerting & SLOs for Agent Systems

### 5.1 Agent SLO Definitions

```yaml
# slo/agent-platform-slo.yaml
api_version: v1
kind: SLO

service: agent-platform

slos:
  - name: task_success_rate
    description: "Percentage of agent tasks that complete successfully"
    threshold: 99.5%  # 30-day rolling window
    severity: critical
    alert_after: "5 minutes below threshold"
    
  - name: task_latency_p95
    description: "95th percentile task completion time"
    threshold: 30_000  # milliseconds
    severity: warning
    alert_after: "15 minutes above threshold"
    
  - name: hallucination_rate
    description: "Tasks containing at least one detected hallucination"
    threshold: 2.0%
    severity: critical
    alert_after: "immediate"
    
  - name: cost_per_task_p50
    description: "Median cost per completed task"
    threshold: 1.00  # USD
    severity: warning
    alert_after: "1 hour above threshold"
    
  - name: policy_violation_rate
    description: "Actions blocked by governance policy"
    threshold: 0.1%
    severity: info
    alert_after: "immediate (for audit)"

error_budget:
  task_success_rate:
    monthly_budget: 0.5%  # Can tolerate 0.5% failures
    burn_rate_alert: "Consumed 50% of monthly budget in 1 day"
```

### 5.2 The On-Call Runbook

```
ALERT: agent_task_success_rate < 99.5%

STEP 1: Check provider health (1 min)
  → Grafana: LLM Provider Health dashboard
  → Is Anthropic/OpenAI/Google degraded?
  → If yes: verify circuit breakers tripped, traffic on fallback.
  → If no: go to step 2.

STEP 2: Check recent deploys (2 min)
  → git log --oneline --since="2 hours ago"
  → Any agent definition changes? Policy updates? Model routing changes?
  → If yes: rollback suspect deploy.
  → If no: go to step 3.

STEP 3: Check error patterns (5 min)
  → LangFuse: filter traces with status=error, last 1 hour
  → Cluster by error type. Identify top error.
  → If single error type dominating: investigate root cause.
  → If diverse errors: possible infrastructure issue.

STEP 4: Deep dive on top error (15 min)
  → Pick the most frequent error type.
  → Open 5 representative traces.
  → Read thinking traces. Identify common pattern.
  → Fix: update prompt, tool schema, policy, or model routing.

STEP 5: Deploy fix + verify (10 min)
  → Canary deploy fix to 5% traffic.
  → Monitor error rate for 10 minutes.
  → If improved: full deploy.
  → If not: rollback, continue investigation.

ESCALATE TO PRINCIPAL IF:
  → Root cause unclear after 30 minutes
  → Fix would require architectural change
  → Incident affects > 10% of users
  → Compliance/regulatory impact (PII leak, policy bypass)
```

---

## 6. Systems to Build

1. **Agent Telemetry SDK** — Drop-in instrumentation library that wraps any agent loop and exports OpenTelemetry-compatible traces with agent-specific attributes (model, tokens, cost, thinking traces, tool details).

2. **Agent Trace Viewer** — A web UI for exploring agent traces. Waterfall view of steps, expandable thinking traces, cost breakdowns, comparison mode (diff two traces side by side).

3. **Agent Alerting Engine** — SLO-based alerting with agent-specific metrics (hallucination rate, policy violations, cost anomaly detection). Pre-built dashboards for common failure modes.

---

## References

- Chapter 24: Agent Observability — tracing, span logging, metrics, replay
- Chapter 43: AgentBenchOps — benchmark + observability + ops
- Chapter 264: Production Observability for Agent Systems
- Chapter 322: Agent Split View Monitoring 2026
- Chapter 325: Agent View for AI Agents 2026
- [OpenTelemetry](https://opentelemetry.io) — tracing standard
- [LangFuse](https://langfuse.com) — open-source LLM observability
- [Honeycomb](https://honeycomb.io) — high-cardinality observability
