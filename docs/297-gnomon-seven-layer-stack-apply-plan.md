# 297 -- Gnomon: Architecture of an Observability Provider Agent

**Anchors.** Gnomon -- observability / tracing / metrics agent serving as the centralized observability provider for the in-tree ecosystem ([projects/gnomon](../projects/gnomon/)). Companion: [16-observability-hir](../projects/polaris/docs/blocks/16-observability-hir.md), [24-observability-tracing](24-observability-tracing.md), [264-agent-observability-stack-2026](264-agent-observability-stack-2026.md). Synthesis anchors: [225](225-agent-era-scaling-synthesis.md), [258](258-agent-protocol-stack-synthesis-2026.md), [268](268-agent-operations-synthesis-2026.md), [273](273-agent-security-synthesis-2026.md).

**One-line definition.** Gnomon is the **observability provider** in the in-tree ecosystem -- every other project sends its HIR-shape events to Gnomon for centralized aggregation, correlation, and analysis. Its architecture is built around an OTel-compatible collector that ingests spans from all projects, a Phoenix-shape consumer for trace visualization and query, a cross-runtime correlation engine that links spans across A2A and MCP boundaries via `traceparent` propagation, an anomaly detection pipeline that identifies unusual patterns in agent behavior, and a tamper-evident audit log (Sigstore transparency log) for compliance-relevant events. Gnomon's provider role makes its availability as critical as argus's -- if Gnomon is down, no project can observe its own behavior.

---

## 1. Core Architecture

### 1.1 Span Ingestion Pipeline

```
[Agent Projects]  ← Polaris, Lyra, Mentat-Learn, Argus, Aegis-Ops, Cipher-Sec, ...
        │
        │  Emit HIR-shape typed events + OTel-compatible spans
        │  with traceparent propagation across all boundaries
        │
        ▼
[Gnomon Ingestion Layer]
        │
        ├── [OTel Collector]  ← OTLP gRPC/HTTP receiver
        │       │                Standard OTel pipeline: receiver → processor → exporter
        │       │
        │       ├── [Batch Processor]  ← aggregate spans into batches for efficiency
        │       ├── [Tail Sampling Processor]  ← sample high-volume spans; keep all error spans
        │       ├── [PII Redaction Processor]  ← redact PII from span attributes
        │       └── [HIR-OTel Bridge Processor]  ← map HIREventKind → OTel span kind + attributes
        │
        ├── [NATS JetStream Consumer]  ← high-throughput span ingestion via NATS
        │       │                          For projects that prefer push-based ingestion
        │       │                          Durable consumer with replay capability
        │
        └── [Direct HIR Ingestion]  ← for projects emitting raw HIR events
                │                       Mapped to OTel spans by the HIR-OTel bridge
                │
                ▼
[Columnar Storage]  ← ClickHouse or Parquet on S3
        │              Columnar format optimized for time-series span data
        │              Partitioned by: project_id + date
        │
        ▼
[Query Layer]  ← SQL over columnar storage + full-text search over span attributes
```

**Key design decisions:**
- Dual ingestion path (OTLP for standard OTel clients, NATS for push-based high-throughput, direct HIR for legacy compatibility) ensures every project can send spans regardless of its observability maturity.
- Tail sampling: 100% of error spans and compliance-relevant spans are retained; high-volume success spans are sampled at configurable rates (default: 10% for tool calls, 1% for LLM calls). Sampling policy is configurable per project.
- Columnar storage (ClickHouse or Parquet) is chosen because observability data is write-heavy, read-light, and queried in time-range slices with aggregation -- exactly the workload columnar databases optimize for.
- PII redaction happens at ingestion, not query time. Personal data (user IDs, email addresses, IPs, API keys) is redacted before spans enter storage. Redaction rules are configurable per project and per compliance domain.

### 1.2 HIR Event Taxonomy

Gnomon standardizes the HIR (Human-Interpretable Representation) event taxonomy from [16-observability-hir](../projects/polaris/docs/blocks/16-observability-hir.md) as the canonical event schema for the ecosystem:

```
HIREventKind Taxonomy:
    │
    ├── AgentLoop.*       ← agent lifecycle events
    │   ├── .start        ← agent run begins
    │   ├── .step         ← individual agent step
    │   └── .end          ← agent run ends (with terminal state)
    │
    ├── Tool.*            ← tool interaction events
    │   ├── .call         ← tool invocation (with parameters)
    │   └── .result       ← tool result (with output, latency, error)
    │
    ├── LLM.*             ← model interaction events
    │   ├── .call          ← LLM invocation (with model, tokens, cost)
    │   └── .response      ← LLM response (with output, finish_reason)
    │
    ├── Verifier.*        ← verification events
    │   └── .verdict       ← verifier decision (PASS/FLAG/REJECT + confidence + reasoning)
    │
    ├── Permission.*      ← authorization events
    │   └── .decision      ← permission bridge decision (ALLOW/DENY/ESCALATE + reason)
    │
    ├── BrightLine.*      ← safety events
    │   └── .escalation    ← bright-line gate triggered (action, reason, approval status)
    │
    ├── Memory.*          ← memory events
    │   ├── .read          ← memory retrieval
    │   └── .write         ← memory write (with tier + provenance)
    │
    ├── Skill.*           ← skill events
    │   └── .invoke        ← skill invocation (skill_id, version, outcome)
    │
    ├── Routine.*         ← routine events
    │   ├── .fire_start    ← routine triggered
    │   └── .fire_end      ← routine completed (with status)
    │
    ├── Team.*            ← multi-agent events
    │   ├── .spawn         ← sub-agent spawned
    │   └── .message       ← inter-agent message
    │
    ├── Cost.*            ← cost events
    │   └── .attribution   ← cost attributed to project/task/model
    │
    └── Compliance.*      ← compliance events
        └── .audit_record  ← auditable event for compliance trail
```

Each event carries: `event_id`, `timestamp`, `traceparent` (for cross-runtime correlation), `project_id`, `agent_id`, `session_id`, event-kind-specific `payload`, and optional `eval_link` (for production-eval feedback loop).

### 1.3 Cross-Runtime Trace Correlation

The `traceparent` header (W3C Trace Context standard) is the mechanism for correlating spans across runtime boundaries:

```
[Project A: LangGraph Agent]
        │  traceparent: 00-{trace_id}-{span_id}-01
        │
        ├── [A2A Call to Project B]
        │       │  Propagates traceparent in A2A task metadata
        │       │
        │       ▼
        │   [Project B: AutoGen Agent]
        │       │  traceparent: 00-{same_trace_id}-{new_span_id}-01
        │       │  parent_span_id: {span_id from Project A}
        │       │
        │       └── [MCP Call to Argus]
        │               │  Propagates traceparent in MCP request metadata
        │               │
        │               ▼
        │           [Argus: FastAPI Service]
        │               traceparent: 00-{same_trace_id}-{new_span_id}-01
        │
        ▼
[Gnomon Correlation Engine]  ← reconstructs the full trace across all three projects
                                Groups spans by trace_id → builds tree by parent_span_id
                                → identifies latency bottlenecks, error propagation paths
```

### 1.4 Anomaly Detection Pipeline

Gnomon runs scheduled anomaly detection on the aggregated span data:

```
[Nightly Anomaly Detection Routine]
        │
        ▼
[Per-Project Baseline Comparison]  ← compare today's metrics to 7-day rolling baseline
        │
        ├── [Cost Anomaly]  ← cost-per-task > 3σ above baseline
        ├── [Latency Anomaly]  ← P95 latency > 2× baseline
        ├── [Error Rate Anomaly]  ← error rate > 2σ above baseline
        ├── [Tool Failure Anomaly]  ← tool failure rate spike
        └── [Verifier Disagreement Anomaly]  ← verifier disagreement rate spike
        │
        ▼
[Alert Generation]  ← for anomalies exceeding thresholds → alert to project's SRE channel
```

---

## 2. Component Breakdown by Seven-Layer Stack

### L1 -- Foundation

Standard `harness_core/foundation/`. Permission Bridge gates writes to the centralized observability store. Daemon as always-on collector and query server. Bright-line gates: SPAN_DELETE (requires justification + approval), RETENTION_POLICY_CHANGE (requires data-governance review), CROSS_PROJECT_QUERY (requires both projects' approval for cross-project trace viewing).

### L2 -- Capability

- **OTel-compatible span ingestion:** Standard OTLP protocol for maximum compatibility.
- **HIR-shape typed events:** Canonical event taxonomy for the ecosystem.
- **Cross-runtime correlation:** `traceparent` propagation and reconstruction.
- **Anomaly detection:** Statistical baseline comparison with configurable thresholds.

### L3 -- Protocol Stack (Observability Provider)

- **MCP** ([256](256-mcp-2025-2026-evolution.md)): Query-spans MCP (search and retrieve spans), query-metrics MCP (aggregate metrics from spans), alert-config MCP (configure anomaly detection thresholds), dashboard-data MCP (pre-computed dashboard datasets).
- **A2A** ([254](254-a2a-protocol-deep-dive.md)): Gnomon exposes capabilities: `query_traces` (search and retrieve trace data), `correlate_runtime_calls` (cross-reference spans across projects), `compute_slo` (calculate SLO metrics from span data), `detect_anomalies` (run anomaly detection on demand).
- **AGNTCY** ([255](255-agntcy-oasf-acp-deep-dive.md)): Published OASF manifest with trust attributes: `verified-vendor`, `audited`, `gdpr_compliant` (PII redaction at ingestion).
- **NATS + Tailscale** ([253](253-tailscale-nats-mesh-for-distributed-agents.md)): NATS as high-throughput transport for span ingestion (projects push spans to NATS subjects; Gnomon consumes). NATS JetStream for durable span delivery.
- **Routines** ([252](252-routines-pattern-for-self-hosted-agents.md)): Scheduled SLO computation, nightly anomaly detection, capacity forecasting (observability storage growth projection), retention-policy enforcement (purge spans beyond retention period).

### L4 -- Runtime (LangGraph + Phoenix-Shape Consumer)

- **LangGraph** ([259](259-langgraph-deep-dive.md)): For analytical pipelines: anomaly detection workflow, SLO computation workflow, root-cause analysis workflow. Postgres checkpointer for durable analytics.
- **High-Volume Ingestion:** Phoenix-shape consumer for span visualization and query. ClickHouse or Parquet for columnar storage of high-volume span data. The ingestion path is optimized for throughput (writes/second), not latency.

### L5 -- Security

- **Trace data privacy:** PII redaction at ingestion (configurable per project and per compliance domain). Redaction rules include: user IDs → hash, email addresses → remove, IP addresses → truncate to /24, API keys → remove. The redaction is irreversible (redacted data cannot be recovered from storage).
- **Tamper-evident audit log:** For compliance-relevant events (BrightLine.escalation, Permission.decision for production actions, Compliance.audit_record), Gnomon writes a secondary copy to a Sigstore transparency log (Rekor). This provides cryptographic proof that the event was recorded at a specific time and has not been modified.
- **Isolation:** Multi-tenant per-project isolation. Project A's spans cannot be queried by Project B without explicit cross-project authorization. Per-project retention policies and access controls.
- **Bright-line gates:** SPAN_DELETE, CROSS_PROJECT_QUERY, RETENTION_POLICY_CHANGE.

### L6 -- Operations (Recursive Observability)

- **Recursive Observability:** Gnomon observes itself. Its own spans (ingestion throughput, query latency, storage growth) are ingested into its own pipeline. Gnomon's health is visible in the same dashboards as the projects it monitors.
- **Evaluation:** Trace-correctness eval (does Gnomon correctly correlate spans across runtimes?). Correlation-accuracy eval (are trace trees reconstructed correctly?). Anomaly-detection precision/recall.
- **Durability:** NATS JetStream for durable span delivery (spans are not lost if Gnomon restarts). Columnar storage with replication.
- **SRE:** SLOs: 99.9% availability (Gnomon is critical infrastructure), ingestion-rate SLO (must handle peak throughput without dropping spans), query-latency SLO (P95 < 2s for trace queries). Runbooks for: ingestion backpressure (scale out consumers), storage capacity (roll out retention policy, add storage), query performance degradation (index optimization, data compaction), PII redaction failure (pause ingestion, investigate, re-process affected spans).

### L7 -- Compliance

- **SOC 2 Type II:** Mandatory. Gnomon is shared infrastructure; its audit controls must satisfy SOC 2 for all consumer projects.
- **GDPR:** PII redaction at ingestion. Data processing agreement with each consumer project. Right-to-erasure: ability to delete all spans for a specific user/session across all storage tiers.
- **EU AI Act Article 12 (Record-Keeping):** Gnomon's tamper-evident audit log satisfies Art. 12 logging requirements for high-risk AI systems. The audit log records: model used, inputs, outputs, verifier decisions, and human oversight actions.
- **Data retention:** Configurable per project and per compliance domain. Default: 90 days for diagnostic spans, 7 years for compliance-relevant spans.

---

## 3. Integration Patterns

### 3.1 Project → Gnomon (Span Emission)
```
Agent project runs → emits HIR events via `harness_core.operations.observability.HIREmitter`
→ HIREmitter sends spans to Gnomon via OTLP or NATS
→ Gnomon ingests, processes, stores, indexes
→ Project queries Gnomon for dashboards, debugging, SLO computation
```

### 3.2 Compliance Audit → Gnomon
```
Compliance audit request → Gnomon: query audit trail for project X, date range Y
→ Gnomon returns tamper-evident log entries with Sigstore verification
→ Auditor verifies log integrity via Rekor transparency log
```

---

**One-line takeaway.** Gnomon is the observability provider whose architecture serves as the centralized nervous system of the in-tree ecosystem -- it ingests HIR-shape typed events and OTel-compatible spans from all projects via dual ingestion paths (OTLP + NATS JetStream), correlates traces across runtime boundaries through W3C `traceparent` propagation, stores high-volume span data in columnar format (ClickHouse/Parquet) optimized for time-series aggregation queries, redacts PII at ingestion to satisfy GDPR by construction, writes compliance-relevant events to a Sigstore transparency log for tamper-evident audit trails, and observes itself recursively with the same rigor it applies to other projects -- Gnomon's availability (99.9% SLO) is as critical as argus's because when Gnomon is down, no project can observe its own behavior, and when Gnomon's audit log is needed for a compliance audit, its tamper-evident chain-of-custody is what makes the evidence admissible.
