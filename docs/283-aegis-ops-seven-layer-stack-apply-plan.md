# 283 -- Aegis-Ops: Architecture of an Operator-Role SRE Agent

**Anchors.** Aegis-Ops -- operations / SRE / monitoring agent ([projects/aegis-ops](../projects/aegis-ops/)). Extends [221-aegis-ops-multi-hop-collaborative-apply-plan](221-aegis-ops-multi-hop-collaborative-apply-plan.md). Synthesis anchors: [225](225-agent-era-scaling-synthesis.md), [258](258-agent-protocol-stack-synthesis-2026.md), [263](263-production-agent-runtime-synthesis-2026.md), [268](268-agent-operations-synthesis-2026.md), [273](273-agent-security-synthesis-2026.md), [267](267-agent-sre.md), [49-agents-of-chaos-red-teaming](49-agents-of-chaos-red-teaming.md), [53-chaos-engineering-next-era](53-chaos-engineering-next-era.md).

**One-line definition.** Aegis-Ops is the **operator-role agent** that watches production systems, correlates alerts, executes runbooks, manages capacity, schedules maintenance, and generates postmortems. It is an agent that operates other systems and itself -- making its own operational discipline recursive and load-bearing. Its architecture is built around a LangGraph state-machine runbook executor with `interrupt()` human-in-the-loop gates at every production-modifying step, micro-VM isolation for all prod-touching actions, the strictest bright-line discipline in the ecosystem, and multi-channel alerting that ensures the right human sees the right alert at the right severity. The architectural principle: the agent that runs other agents must be the most disciplined.

---

## 1. Core Architecture

### 1.1 Alert Correlation Pipeline

Aegis-Ops ingests alerts from multiple sources and correlates them into incidents:

```
[PagerDuty] [Datadog] [Grafana] [Phoenix] [CloudWatch] [Custom Webhooks]
     │          │         │         │          │            │
     └──────────┴─────────┴─────────┴──────────┴────────────┘
                              │
                    [Alert Ingestion Layer]
                  (normalize to InternalAlert)
                              │
                    [Deduplication Engine]
                (hash by fingerprint: service + error_type)
                              │
                    [Correlation Engine]
            (temporal proximity + service topology + causal chain)
                              │
                    [Incident Builder]
        (group correlated alerts → create/update Incident object)
                              │
                    [Severity Classifier]
            (P0: data loss / P1: degraded / P2: anomaly / P3: noise)
                              │
                    [Routing Engine]
         (route to: auto-handle / escalate-human / handoff-cipher-sec)
```

**Deduplication:** Each incoming alert is hashed into a fingerprint based on: `{service_name, error_type, error_signature}`. Alerts with the same fingerprint within a 5-minute window are deduplicated; only the first creates an incident, subsequent alerts increment the incident's counter and update its "latest occurrence" timestamp.

**Correlation:** The correlation engine uses two strategies. (1) Temporal proximity: alerts within 60 seconds of each other are candidates for grouping. (2) Service topology graph: alerts on service A followed within 120 seconds by alerts on services that depend on A are grouped as a causal chain. The topology graph is maintained as a dependency map ingested from infrastructure-as-code configurations (Terraform state, Kubernetes manifests, service meshes).

**Severity Classification:**
- **P0 (Critical):** Data loss, security breach, complete service outage. Triggers immediate PagerDuty escalation + Slack @channel + SMS to on-call.
- **P1 (High):** Partial degradation, elevated error rates, latency spike over SLO. Triggers Slack notification + auto-executes diagnostic runbook.
- **P2 (Medium):** Anomalous but non-blocking behavior, soft SLO breach, capacity warning. Queued for batch review.
- **P3 (Low):** Noise, informational, self-resolving transient errors. Logged, not actioned.

### 1.2 Runbook Execution State Machine

Runbook execution is the core operational primitive. Each runbook is modeled as a LangGraph StateGraph where each step is a node and transitions between steps are conditional edges:

```
[Incident Created]
        │
        ▼
[Diagnose]  ← read logs, check metrics, query service health
        │
        ├──(diagnosis: known pattern)──► [Mitigate]  ← execute known fix
        │
        └──(diagnosis: unknown)────────► [Escalate to Human]
                                               │
                                               ▼
                                        [Human provides fix]
                                               │
                                               ▼
[Verify]  ← confirm mitigation worked; re-run health checks
        │
        ├──(success)──► [Document]  ← write incident record
        │
        └──(failure)──► [Rollback + Escalate]  ← revert, escalate higher
                              │
                              ▼
                        [Diagnose] (loop)
```

**Key architectural properties of runbook execution:**

1. **Every production-modifying step requires a bright-line gate.** Nodes like `kubectl apply`, `terraform apply`, `restart service`, `scale resource`, `config change` are gated with `interrupt()` in the LangGraph workflow. The human must explicitly approve each such step.

2. **Idempotency on every external action.** Every kubectl command, API call, and configuration change is issued with an idempotency key derived from `{incident_id}-{step_number}-{action_hash}`. If the executor crashes and restarts, replayed steps are safely deduplicated.

3. **Time-bound steps.** Each runbook step has a configurable timeout. If a step does not complete within its timeout (e.g., a rolling restart takes too long), the runbook escalates to a human.

4. **Rollback capability.** Every production-modifying step records a "reverse action" before execution. If verification fails, the reverse action is applied to restore the previous state.

### 1.3 Capacity Forecasting Engine

Aegis-Ops maintains predictive models for three resource dimensions:

- **Token consumption rate:** Based on historical agent run data from the observability pipeline. Projects usage for each consumer project 7, 30, and 90 days forward using exponential smoothing with trend detection. Alerts at 80% and 95% of budget thresholds.
- **Compute utilization:** CPU, memory, GPU hours across the deployment infrastructure. Correlated with token consumption to predict infrastructure scaling needs.
- **Storage growth:** Observability data, memory stores, checkpoint artifacts. Extrapolated from compound monthly growth rate.

The forecasting engine emits scheduled reports and triggers alerts when projections cross pre-configured thresholds. It is implemented as a routine that runs nightly.

### 1.4 Postmortem Generator

When an incident is resolved, aegis-ops generates a structured postmortem:

1. **Trace replay:** The full incident trace (all alerts, runbook steps, human actions, verifications) is replayed from the HIR event log.
2. **MAST classification:** The incident is classified using the Multi-Agent Systems Taxonomy (MAST) from [251](251-multi-agent-teams-2026-synthesis.md): which failure cluster (cluster-1/2/3), which specific failure mode, and which contributing factor.
3. **Timeline generation:** A chronological narrative is constructed from the trace, with timestamps, actors, and outcomes for each event.
4. **Action items:** The LLM generates a prioritized list of corrective actions, each with an owner, a due date, and a verification criterion.
5. **Blame-free language:** The postmortem generation prompt is explicit about using blame-free, system-focused language.

---

## 2. Component Breakdown by Seven-Layer Stack

### L1 -- Foundation (Operator-Grade)

Aegis-Ops's foundation is hardened for the operator role:

- **Permission Bridge:** Strictest discipline in the ecosystem. Every `ActionKind` related to production modification is bright-lined by default. Default-deny on any unknown action kind. Per-environment permission contexts (staging has fewer restrictions than production).
- **Daemon:** Always-on monitoring substrate. Polls alert sources at configurable intervals. Maintains a watchlist of critical services with health-check endpoints. Heartbeat signal monitored by an external dead-man's-switch.
- **Bright-Line Gates:** KUBECTL_APPLY, TERRAFORM_APPLY, DB_MIGRATION, CONFIG_PROD_CHANGE, RESTART_SERVICE, SCALE_RESOURCE, DELETE_LOG, MODIFY_IAM, ROTATE_SECRET. Each gate requires explicit human approval with a justification. Two-person review for the highest-impact actions (database migrations, IAM changes, secret rotation).

### L2 -- Capability (Alert-Aware + Runbook-Aware)

- **Pretraining (A1):** The primary reasoning model is Claude Sonnet 4.6 for its strong system-prompt adherence and structured output capabilities. A smaller model (Haiku 4.5) handles alert triage, deduplication, and simple health checks on every polling cycle.
- **Test-Time Compute (A2):** Extended thinking enabled for root-cause analysis and postmortem generation. Minimal TTC for alert triage (latency matters -- an alert must be triaged in < 5 seconds).
- **Trajectory Budget (A3):** Short trajectories for alert triage (3-5 steps). Medium trajectories for runbook execution (5-20 steps, depending on runbook complexity). Long trajectories for postmortem generation (can run for minutes, is not latency-sensitive).
- **Multi-Agent (A4):** Agent Teams pattern for parallel-investigation incidents: when an incident has multiple possible root causes, aegis-ops spawns a team of specialists (one per hypothesis) that investigate in parallel. The lead (aegis-ops) aggregates findings and selects the most-likely root cause.
- **Verifier (V):** Cross-channel verifier on root-cause determinations and mitigation plans. Before executing a production-modifying action, a second model validates that the action is appropriate for the diagnosed root cause.

### L3 -- Protocol Stack (Ops Integrations)

- **MCP** ([256](256-mcp-2025-2026-evolution.md)): A comprehensive set of ops MCP servers: kubectl MCP (Kubernetes operations), terraform MCP (infrastructure-as-code), cloud-provider MCPs (AWS/GCP/Azure), monitoring MCPs (Datadog/Grafana/Phoenix/Prometheus), CI/CD MCPs (GitHub Actions/GitLab CI), incident-management MCPs (PagerDuty/Opsgenie), and communication MCPs (Slack/email/SMS for alerting). Read-only MCP servers are the default; write-MCP servers are gated by bright-line.
- **A2A** ([254](254-a2a-protocol-deep-dive.md)): Aegis-Ops exposes A2A endpoints for incident-handoff. Security incidents are handed off to Cipher-Sec ([284](284-cipher-sec-seven-layer-stack-apply-plan.md)). Capacity-related incidents can be handed off to specialized capacity-planning agents. Aegis-Ops also consumes A2A endpoints from the systems it monitors (health-check endpoints).
- **AGNTCY** ([255](255-agntcy-oasf-acp-deep-dive.md)): Published OASF manifest with trust attributes: `verified-vendor`, `sandboxed` (for prod-modifying actions), `audited`.
- **Tailscale + NATS** ([253](253-tailscale-nats-mesh-for-distributed-agents.md)): Aegis-Ops on the tailnet for secure access to all monitored services. NATS for alert pub-sub: monitored services publish alert events; aegis-ops subscribes.
- **SKILL.md + Marketplace** ([257](257-agent-skill-marketplace-landscape.md)): Runbook-skills served through argus's marketplace with `audited` trust tier minimum. Runbooks are version-controlled artifacts that can be independently updated and rolled back.
- **Routines + Agent Teams** ([252](252-routines-pattern-for-self-hosted-agents.md), [250](250-anthropic-agent-teams.md)): Routines for periodic health checks (every 60 seconds), nightly capacity forecasting, and weekly game-day chaos exercises. Agent Teams for parallel-investigation incidents.

### L4 -- Runtime (LangGraph for State-Machine Runbook Execution)

LangGraph ([259](259-langgraph-deep-dive.md)) is the natural runtime for runbook execution: each runbook is a state machine, each step is a node, `interrupt()` provides the human-in-the-loop gate, and the Postgres checkpointer provides durability and auditability.

**Runbook step types:**
```python
class RunbookStep(TypedDict):
    step_id: str
    step_type: Literal["diagnose", "mitigate", "verify", "escalate", "document"]
    action: str  # description of what to do
    tool: str  # MCP tool to invoke
    requires_approval: bool  # if True, interrupt() before execution
    timeout_seconds: int
    rollback_action: str | None  # reverse action if verification fails
    success_condition: str  # how to verify this step succeeded
```

### L5 -- Security (Operator-Role Security)

Aegis-Ops touches production infrastructure; its security discipline must be the highest:

- **Prompt-injection defense:** Spotlight prompting on all alert content, especially user-reported alerts and alerts from external tools. Classifier ensemble at alert ingestion boundary. Instruction hierarchy in system prompts.
- **Supply chain security:** Vendored runbooks primary (bundled with aegis-ops deployment). Marketplace runbooks require `audited` trust tier with manual review for runbooks that include production-modifying steps. SBOM enumerating all MCP servers and their permissions.
- **Isolation:** Per-incident worktree for filesystem isolation. Container for runbook execution. **Micro-VM (Firecracker) for production-modifying actions** -- no prod-touching command ever executes on the host. Network egress allowlist: only target services (no arbitrary outbound internet).
- **Bright-line gates:** The strictest in the ecosystem (see L1). Two-person review for highest-impact actions. Cross-channel verifier on every mitigation plan before execution.
- **Audit logging:** Every action -- especially every production-modifying action -- is logged with: timestamp, action, approver, justification, outcome, and rollback status. This audit trail is stored in tamper-evident storage (S3 Object Lock or Sigstore transparency log).

### L6 -- Operations (Recursive -- Aegis-Ops Operates Itself)

Aegis-Ops must operate itself as rigorously as it operates other systems:

- **Observability:** Full OTel + HIR event emission. Aegis-Ops's own spans, latencies, and error rates are visible in the same dashboards as the systems it monitors. Alerts on aegis-ops's own SLOs.
- **Evaluation:** Runbook-correctness eval suite: does the runbook resolve the incident? Alert-classification eval: does aegis-ops correctly classify alert severity? Runbook-execution-time eval: do runbooks complete within their expected durations?
- **Durability:** LangGraph Postgres checkpointer. Idempotency on every kubectl/terraform/API call. Saga pattern for multi-step production changes with compensating actions.
- **SRE:** Recursive -- aegis-ops has its own SLOs, its own runbooks (for aegis-ops failure modes), its own on-call rotation, and its own postmortems. The runbook for "aegis-ops is down" is a manual runbook executed by the human SRE team. The architecture ensures that aegis-ops's own failure does not prevent humans from operating the systems it monitors.

### L7 -- Compliance (SOC 2 + Audit-Grade)

- **SOC 2 Type II:** Mandatory for any commercial deployment where aegis-ops manages production infrastructure.
- **EU AI Act:** High-risk classification if aegis-ops manages critical infrastructure (Annex III, point 2). Risk-tier classification per deployment environment.
- **Audit trail:** Every production action logged with who-approved-what and when. Tamper-evident storage. Six-year retention for SOC 2.
- **GDPR:** Logs may contain personal data (IP addresses, user IDs in error messages). Data processing agreement required. Retention policies enforced.

---

## 3. Integration Patterns

### 3.1 Alert → Incident → Resolution Flow
```
Service health check fails → Monitoring system generates alert
→ Aegis-Ops ingests alert → deduplicates → correlates → creates/updates incident
→ Severity classifier assigns P0/P1/P2/P3
→ P0: immediate human escalation + auto-starts diagnostic runbook
→ P1: auto-starts diagnostic runbook with notification
→ P2/P3: logged, queued for batch review
→ Runbook executes through LangGraph state machine → resolves or escalates
→ Postmortem generated → published to incident log
```

### 3.2 Aegis-Ops → Cipher-Sec Handoff
```
Incident classified as security incident → Aegis-Ops A2A: handoff to cipher-sec
→ Cipher-Sec receives incident context + initial diagnostics → begins security investigation
→ Aegis-Ops continues monitoring for related alerts → feeds new alerts to cipher-sec
→ Resolution: cipher-sec returns findings → aegis-ops documents and closes incident
```

---

## 4. Deployment Architecture

```
[Aegis-Ops Primary]  ← high-availability daemon, active-passive pair
    │
    ├── [Alert Ingestion Layer]  ← multi-source, deduplication, correlation
    │
    ├── [Runbook Executor (LangGraph)]  ← state-machine per incident
    │       ├── [Diagnose Node] → MCP: read logs, metrics, health checks
    │       ├── [Mitigate Node] → MCP: kubectl, terraform, config change (BRIGHT-LINE)
    │       ├── [Verify Node] → MCP: re-check health, compare metrics
    │       ├── [Escalate Node] → Slack, PagerDuty, email, SMS
    │       └── [Document Node] → incident record, postmortem
    │
    ├── [Capacity Forecaster]  ← scheduled routine (nightly)
    │
    ├── [Postmortem Generator]  ← trace replay + MAST classification + action items
    │
    ├── [Chaos Scheduler]  ← game-day routines per [49](49-agents-of-chaos-red-teaming.md)
    │
    └── [Self-Monitoring]  ← aegis-ops monitors aegis-ops
```

---

**One-line takeaway.** Aegis-Ops is the operator-role agent that watches production systems through a multi-source alert correlation pipeline, executes runbooks as LangGraph state machines with `interrupt()` human-in-the-loop gates at every production-modifying step, isolates all prod-touching actions in Firecracker micro-VMs, enforces the strictest bright-line discipline in the ecosystem (two-person review for database migrations, IAM changes, and secret rotation), and operates recursively -- monitoring itself with the same rigor it applies to other systems; the agent that runs other agents must be the most disciplined, and its own failure modes must have manual fallbacks that do not depend on agent-based automation.
