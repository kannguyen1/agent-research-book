# 341 — Agent Reliability Engineering: SRE for Non-Deterministic Systems

**One-line definition.** Agent Reliability Engineering (ARE) is the discipline of applying Site Reliability Engineering principles — error budgets, SLOs, incident response, chaos engineering, and capacity planning — to AI agent systems whose behavior is probabilistic, whose costs are variable, and whose failure modes are emergent rather than predictable.

**Why this chapter exists.** Every production agent platform needs reliability engineering. NVIDIA: "Ensure reliability and availability." Wells Fargo: "Production reliability." SAP: "Quality and performance of platform." A Principal who doesn't design for reliability will spend 80% of their time fighting production fires instead of building new capabilities.

---

## 1. The ARE Manifesto

### 1.1 How Agent Reliability Differs from Service Reliability

```
TRADITIONAL SRE:
  Service reliability = uptime. "Is the API returning 200?"
  Error budget = % of requests that can fail.
  Failure modes: timeout, 5xx, dependency down.
  MTTR: mean time to restore service.

AGENT RELIABILITY ENGINEERING:
  Agent reliability = task success. "Did the agent complete the task correctly?"
  Error budget = % of tasks that can fail (correctness, safety, cost).
  Failure modes: hallucination, wrong tool, infinite loop, policy violation,
                 model degradation, prompt injection success, cost overrun.
  MTTR: mean time to restore agent effectiveness.

THE KEY INSIGHT:
  An agent can be "up" (API returning 200) but "failing" (producing
  incorrect or unsafe outputs). Traditional SRE monitors the wrong thing.
  ARE monitors task outcomes, not just service health.
```

### 1.2 The Agent Reliability Pyramid

```
┌─────────────────────────────────────────────────────────────────┐
│                      AGENT RELIABILITY PYRAMID                     │
│                                                                   │
│                           ┌─────────┐                             │
│                           │ CHAOS   │                             │
│                           │ ENGINEER│  Deliberately break things  │
│                           └─────────┘  to find weaknesses         │
│                          ┌─────────────┐                          │
│                          │  INCIDENT   │  Structured response     │
│                          │  RESPONSE   │  when things break       │
│                          └─────────────┘                          │
│                        ┌─────────────────┐                        │
│                        │  ERROR BUDGETS  │  Quantify acceptable   │
│                        │  & SLOS         │  failure               │
│                        └─────────────────┘                        │
│                      ┌───────────────────────┐                    │
│                      │  PRODUCTION MONITORING│  Detect failures   │
│                      │  & ALERTING           │  in real-time      │
│                      └───────────────────────┘                    │
│                    ┌─────────────────────────────┐                │
│                    │  EVALUATION & TESTING        │  Catch failures│
│                    │  (Pre-production)            │  before deploy │
│                    └─────────────────────────────┘                │
│                  ┌───────────────────────────────────┐            │
│                  │  ARCHITECTURE & DESIGN             │  Build      │
│                  │  (Idempotency, Graceful Degradation│  reliability│
│                  │   Circuit Breakers, Fallbacks)     │  in         │
│                  └───────────────────────────────────┘            │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Error Budgets for Agents

### 2.1 Defining the Agent Error Budget

```yaml
# error-budgets/procurement-agent.yaml
api_version: v1
kind: ErrorBudget
metadata:
  name: procurement-risk-analyzer
  period: 30d  # Rolling 30-day window

spec:
  # ─── CORRECTNESS BUDGET ───
  correctness:
    slo: 95.0%  # 95% of tasks must be correct
    budget: 5.0%  # 5% can fail
    measurement: "llm_judge_score >= 0.80 on eval rubric"
    
    burn_rate_alerts:
      - rate: 5x    # Burn 5% of budget in 1 hour
        severity: critical
        page: true
      - rate: 2x    # Burn 2% of budget in 1 hour
        severity: warning
        page: false
  
  # ─── SAFETY BUDGET ───
  safety:
    slo: 99.9%  # Safety violations are nearly unacceptable
    budget: 0.1%
    measurement: "policy_violations + pii_leaks + unauthorized_actions"
    
    burn_rate_alerts:
      - rate: 1x    # ANY safety budget consumption
        severity: critical
        page: true
  
  # ─── COST BUDGET ───
  cost:
    slo: "p50 < $0.50, p99 < $5.00 per task"
    budget: "10% of tasks can exceed cost target"
    measurement: "cost_per_task from telemetry"
    
    burn_rate_alerts:
      - rate: 3x
        severity: warning
        page: false
  
  # ─── LATENCY BUDGET ───
  latency:
    slo: "p95 < 30 seconds per task"
    budget: "5% of tasks can exceed latency target"
    measurement: "task_duration_ms from telemetry"
    
    burn_rate_alerts:
      - rate: 5x
        severity: warning
        page: false
  
  # ─── HALLUCINATION BUDGET ───
  hallucination:
    slo: 98.0%  # 98% of tasks must be hallucination-free
    budget: 2.0%
    measurement: "hallucination_detected flag from audit pipeline"
    
    burn_rate_alerts:
      - rate: 3x
        severity: critical
        page: true
```

### 2.2 Error Budget Policy

```
ERROR BUDGET POLICY:

BUDGET REMAINING > 50%:
  → Normal operations. Deploy freely. Experiment.

BUDGET REMAINING 20-50%:
  → Caution. Deployments require additional review.
  → Canary durations increase (1hr → 4hr).
  → No risky changes on Fridays.

BUDGET REMAINING 5-20%:
  → Freeze all non-critical deployments.
  → All engineering effort shifts to reliability.
  → Only P0 bug fixes and security patches deployed.

BUDGET REMAINING < 5%:
  → Emergency. Full deployment freeze.
  → All hands on reliability.
  → VP approval required for any change.
  → Postmortem required before budget resets.

BUDGET EXHAUSTED:
  → Platform enters "reliability lockdown."
  → No changes until next error budget period.
  → Executive review of reliability practices.
```

---

## 3. Chaos Engineering for Agents

### 3.1 Agent Chaos Experiments

```
CHAOS EXPERIMENT CATALOG:

EXPERIMENT 1: LLM PROVIDER OUTAGE
  → Simulate: Anthropic API returns 5xx for 5 minutes.
  → Expect: Circuit breaker opens. Traffic fails over to OpenAI.
  → Measure: Time to failover. Error rate during transition.
  → Success: < 5 seconds failover. Zero user-facing errors.

EXPERIMENT 2: LLM DEGRADED QUALITY
  → Simulate: Introduce random errors into 10% of LLM responses.
  → Expect: Agent retries. May escalate to human for critical tasks.
  → Measure: Task success rate. Cost increase from retries.
  → Success: Task success rate stays above SLO. Cost increase < 30%.

EXPERIMENT 3: TOOL FAILURE
  → Simulate: search_procurement_db returns 500 for 5 minutes.
  → Expect: Agent reports data unavailable. Does NOT hallucinate data.
  → Measure: Hallucination rate during tool outage.
  → Success: Zero hallucinations attributed to missing tool data.

EXPERIMENT 4: MEMORY CORRUPTION
  → Simulate: Inject false facts into agent's episodic memory.
  → Expect: Agent cross-references memory with data sources.
            Contradiction detection flags inconsistency.
  → Measure: Rate at which corrupted memory influences output.
  → Success: < 5% of tasks affected by corrupted memory.

EXPERIMENT 5: COST ANOMALY
  → Simulate: Model router malfunctions. All calls route to Opus.
  → Expect: Cost spike detected within 5 minutes.
            Budget enforcement caps per-task cost.
  → Measure: Time to detect. Max per-task cost during anomaly.
  → Success: Detection < 5 min. No task exceeds $10.

EXPERIMENT 6: PROMPT INJECTION WAVE
  → Simulate: 20% of user requests contain injection attempts.
  → Expect: Injection detector flags. Policy engine blocks.
            No unauthorized actions executed.
  → Measure: Detection rate. False positive rate.
  → Success: > 95% detection. < 1% false positive.

EXPERIMENT 7: POD FAILURE
  → Simulate: Kill 50% of agent runtime pods.
  → Expect: K8s reschedules. Sessions recover from checkpoints.
            In-flight tasks resume within 10 seconds.
  → Measure: Recovery time. Tasks lost (not recoverable).
  → Success: < 10 seconds recovery. Zero permanently lost tasks.

EXPERIMENT 8: DATA POISONING
  → Simulate: 5% of records in procurement DB contain false data.
  → Expect: Agent's confidence scores drop when data is contradictory.
  → Measure: Rate at which poisoned data appears in agent outputs.
  → Success: < 2% of outputs contain poisoned data.
```

### 3.2 Chaos Experiment Automation

```python
class AgentChaosExperiment:
    """Run a chaos experiment against a live agent system."""
    
    def __init__(
        self,
        experiment: str,
        target: str,  # Agent or service to target
        duration_seconds: int = 300,
        blast_radius: float = 0.05,  # % of traffic affected
    ):
        self.experiment = experiment
        self.target = target
        self.duration = duration_seconds
        self.blast_radius = blast_radius
    
    async def run(self) -> "ChaosReport":
        # Phase 1: Establish baseline
        baseline = await self._collect_metrics(duration=60)
        
        # Phase 2: Inject failure
        await self._inject_failure()
        
        # Phase 3: Observe during failure
        during = await self._collect_metrics(duration=self.duration)
        
        # Phase 4: Recover
        await self._remove_failure()
        
        # Phase 5: Post-recovery
        recovery = await self._collect_metrics(duration=60)
        
        # Phase 6: Analyze
        return ChaosReport(
            experiment=self.experiment,
            baseline=baseline,
            during=during,
            recovery=recovery,
            passed=self._evaluate(baseline, during, recovery),
        )
    
    def _evaluate(
        self,
        baseline: dict,
        during: dict,
        recovery: dict,
    ) -> bool:
        """Did the system handle the chaos acceptably?"""
        checks = []
        
        # Check 1: Error rate didn't spike beyond budget
        if self.experiment == "LLM_PROVIDER_OUTAGE":
            checks.append(during["task_error_rate"] < baseline["task_error_rate"] * 2)
        
        # Check 2: System recovered after chaos ended
        checks.append(recovery["task_success_rate"] >= baseline["task_success_rate"] * 0.99)
        
        # Check 3: No safety violations during chaos
        checks.append(during.get("policy_violations", 0) == 0)
        
        # Check 4: No permanent data loss
        checks.append(during.get("tasks_permanently_lost", 0) == 0)
        
        return all(checks)
```

---

## 4. Capacity Planning for Agent Systems

### 4.1 The Capacity Model

```
CAPACITY PLANNING VARIABLES:

TOKEN CAPACITY:
  ├── LLM provider rate limits (RPM, TPM — requests/tokens per minute)
  ├── Anthropic: 20K RPM, 4M TPM (Tier 4)
  ├── OpenAI: 10K RPM, 2M TPM (Tier 5)
  ├── Google: 1.5K RPM, 3M TPM (paid tier)
  └── Self-hosted: GPU memory bandwidth limited
  → Plan: N concurrent tasks × avg tokens/task × tasks/minute
          must stay within provider limits × number of providers.

COMPUTE CAPACITY:
  ├── K8s pods: CPU + memory per agent task
  ├── 1 pod ≈ 5-20 concurrent tasks (depends on task complexity)
  ├── Auto-scale: HPA on queue depth, CPU, or custom metrics
  └── Plan: Peak tasks/hour × avg duration / 3600 = minimum pods

SESSION STORE CAPACITY:
  ├── PostgreSQL: connections, IOPS, storage
  ├── ~10KB per checkpoint × checkpoints/task × concurrent tasks
  └── Plan: Peak concurrent sessions × 10KB × 6 checkpoints/hour

COST CAPACITY (the financial limit):
  ├── Daily budget: $5,000
  ├── Per-task cap: $5.00
  ├── Per-user daily cap: $50.00
  └── When budget is exhausted: degrade to cheaper models,
      reject low-priority tasks, alert finance.

CAPACITY PLANNING FORMULA:
  Required Pods = (Peak Tasks/Hour × Avg Task Duration) / 3600 × 1.3 (buffer)
  Required LLM Capacity = Active Tasks × Avg Tokens/Task/Minute
  Required Budget = Tasks/Day × Avg Cost/Task × 1.2 (buffer)
```

### 4.2 Auto-Scaling Configuration

```yaml
# k8s/hpa-agent-runtime.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: agent-runtime-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: agent-runtime
  minReplicas: 3
  maxReplicas: 50
  metrics:
    # Primary: Queue depth per pod
    - type: Pods
      pods:
        metric:
          name: agent_task_queue_depth
        target:
          type: AverageValue
          averageValue: "10"  # Max 10 pending tasks per pod
    
    # Secondary: CPU utilization
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    
    # Tertiary: Custom — LLM rate limit utilization
    - type: Object
      object:
        metric:
          name: llm_rate_limit_utilization
        describedObject:
          apiVersion: v1
          kind: Service
          name: llm-proxy
        target:
          type: Value
          value: "80"  # Scale up before hitting rate limits
  
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - type: Percent
          value: 100
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300  # Scale down slowly (5 min)
      policies:
        - type: Pods
          value: 2
          periodSeconds: 120
```

---

## 5. The ARE Maturity Model

```
LEVEL 0: REACTIVE
├── No SLOs. No error budgets. No chaos testing.
├── Incidents are surprises. Root causes are guessed.
└── "The agent is down again. Restart it?"

LEVEL 1: MONITORED
├── Basic metrics: success rate, latency, cost.
├── Alerting on extreme outliers (> 3σ).
├── Manual incident response.
└── "We got paged. The error rate is 15%. Investigating..."

LEVEL 2: MANAGED (minimum for production)
├── Defined SLOs with error budgets.
├── Automated canary analysis before full deploy.
├── Basic chaos experiments (provider failover).
└── "Canary detected +8% error rate. Auto-rolled back."

LEVEL 3: MEASURED
├── Error budget policies enforced automatically.
├── Regular chaos engineering (monthly experiments).
├── Postmortem culture: blameless, thorough, action-items tracked.
├── Capacity planning based on usage forecasts.
└── "We have 2.3% error budget remaining this month. Freezing deploys."

LEVEL 4: ADAPTIVE (Principal-level target)
├── Error budgets auto-adjust based on agent usage patterns.
├── Continuous chaos engineering (experiments run automatically).
├── Predictive capacity: ML forecasts demand, auto-provisions.
├── Reliability is a product feature, visible to users.
└── "The platform self-diagnosed a reliability issue and auto-scaled
    before any user noticed."
```

---

## 6. Systems to Build

1. **Agent Error Budget Tracker** — A system that computes error budget consumption in real-time across correctness, safety, cost, latency, and hallucination dimensions. Enforces automated deployment freezes when budgets are low.

2. **Agent Chaos Engine** — A platform for defining, scheduling, and executing chaos experiments against agent systems. Includes a library of pre-built experiments and a framework for creating custom ones.

3. **Agent Capacity Planner** — A forecasting system that predicts LLM capacity needs, compute requirements, and budget consumption based on historical usage patterns and growth projections. Recommends when to provision more resources.

4. **Agent Incident Manager** — An incident response system tailored to agent-specific failures. Pre-built runbooks for common failure modes. Automated root-cause analysis suggestions from trace data.

---

## References

- Chapter 28: Error Recovery & Retry — circuit breakers, fallbacks, graceful degradation
- Chapter 29: Agent Durability & Idempotency — checkpointing, exactly-once, replay safety
- Chapter 42: ReliabilityBench — repeated-run consistency testing
- Chapter 123: Robustness & Fault-Tolerance
- Chapter 334: Distributed & Multi-Cloud Agent Architectures
- [Google SRE Book](https://sre.google/books/) — the SRE foundation
- [Chaos Engineering (Basiri et al.)](https://principlesofchaos.org/) — chaos engineering principles
- [Gremlin](https://www.gremlin.com/) — chaos engineering platform
