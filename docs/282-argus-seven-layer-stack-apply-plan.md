# 282 -- Argus: Architecture of a Provider-Grade Skill Marketplace and Curator

**Anchors.** Argus -- provider of marketplace, trust tiering, and skill-auto-creation services ([projects/argus](../projects/argus/)). Anchored in [194-argus-omega-enhanced-design](194-argus-omega-enhanced-design.md), [195-argus-omega-vol-2-trajectory-temporal-horizon](195-argus-omega-vol-2-trajectory-temporal-horizon.md), [196-argus-vs-field-skill-loading-comparison](196-argus-vs-field-skill-loading-comparison.md), [197-argus-omega-vol-3-recursive-skills-curator](197-argus-omega-vol-3-recursive-skills-curator.md), [180-argus-skill-router-agent-design](180-argus-skill-router-agent-design.md), [209-argus-multi-hop-collaborative-apply-plan](209-argus-multi-hop-collaborative-apply-plan.md). Synthesis anchors: [225](225-agent-era-scaling-synthesis.md), [255](255-agntcy-oasf-acp-deep-dive.md), [257](257-agent-skill-marketplace-landscape.md), [258](258-agent-protocol-stack-synthesis-2026.md), [263](263-production-agent-runtime-synthesis-2026.md), [268](268-agent-operations-synthesis-2026.md), [273](273-agent-security-synthesis-2026.md).

**One-line definition.** Argus is the **provider** in the in-tree ecosystem -- the centralized marketplace, trust-tiering authority, and recursive skill curator that every other project depends on for skill discovery, installation, and quality assurance. It inverts the consumer pattern: instead of consuming marketplace services, argus IS the marketplace. Its architecture is built around three core services (Skill Router, Skill Auto-Creator, Recursive Curator) operating on a LangGraph-backed durable pipeline with Postgres persistence, AGNTCY-shape registry implementation, signed SKILL.md package distribution, and provider-grade security including supply-chain attestation (cosign/Sigstore), submission sandboxing, and cross-channel multi-perspective curator review. Its availability SLOs are the strictest in the ecosystem because argus's outages affect every consumer project simultaneously.

---

## 1. Core Architecture

### 1.1 The Provider Inversion

Argus inverts the consumer pattern used by every other in-tree project. Polaris consumes skills from a marketplace; Lyra consumes memory primitives; Mentat-Learn consumes skills and persona tools. Argus **provides** the marketplace, the trust tiering, and the skill curation that those projects consume. This inversion has structural consequences:

- **High-availability is mandatory.** If argus is down, no project can install new skills, update existing skills, or verify skill trust tiers. Existing installed skills continue to function (vendored fallback), but the ecosystem's improvement velocity drops to zero.
- **Trust is transitive.** Argus's trust tier assignments are consumed by every project's security posture. If argus incorrectly marks a compromised skill as `audited`, the blast radius spans all consumers. Argus is the single point of trust in the ecosystem, which means its own security and audit discipline must exceed every consumer's.
- **Provider economics differ from consumer economics.** Argus's costs are fixed infrastructure (hosting, compute for curator runs, storage for the skill registry) amortized across all consumers. Its value is measured not by its own usage but by the usage of the skills it distributes.

### 1.2 Three Core Services

Argus is composed of three interacting services, each with its own agent loop and persistence model:

**Service 1: Skill Router** ([180-argus-skill-router-agent-design](180-argus-skill-router-agent-design.md))

The skill router is the query-time service that matches consumer requests to skills in the registry. When a consumer project (e.g., Polaris) needs a skill for a specific task, it sends a query to the Skill Router:

```
Consumer → A2A: marketplace.search({domain: "bioinformatics", task: "sequence alignment", min_trust: "audited"})
→ Skill Router loads registry index (FAISS + metadata DB)
→ Retrieves top-K candidate skills by embedding similarity + trust tier filter
→ Ranks candidates by: relevance score × trust score × install count × recency
→ Returns ranked list with SKILL.md manifests, signatures, and trust attributes
```

The Skill Router uses a hybrid retrieval architecture: FAISS for semantic similarity search over skill descriptions, filtered by structured metadata (domain, trust tier, capability tags, dependency requirements). The ranking function is a weighted product of relevance, trust, popularity, and freshness -- tuned so that trust tier dominates (a `verified-vendor` skill with marginally lower relevance outranks an `audited` skill with higher relevance).

**Service 2: Skill Auto-Creator** ([10-skill-auto-creator](../projects/polaris/docs/blocks/10-skill-auto-creator.md))

The skill auto-creator consumes production traces from consumer projects and extracts candidate skills:

```
Consumer project → NATS: "trajectory.export.{project_id}" → stream of completed agent trajectories
→ Auto-Creator ingests trajectory batches
→ LLM analyzes trajectories: "What reusable pattern did this agent just demonstrate?"
→ Extracts pattern: {trigger, context, steps, tools, expected_output}
→ Drafts SKILL.md with agentskills.io schema
→ Queues candidate for curator review
```

The auto-creator runs as a scheduled routine (nightly batch processing of the day's accumulated trajectories). It uses a specialized extraction prompt that separates the "what" (the skill's behavior) from the "how" (the specific implementation details that should not be encoded in a portable skill). Each candidate skill is tagged with its source project, source model, and the trajectory that inspired it -- creating an audit chain from production behavior to published skill.

**Service 3: Recursive Curator** ([197-argus-omega-vol-3-recursive-skills-curator](197-argus-omega-vol-3-recursive-skills-curator.md))

The curator is the quality-gate service that reviews skill candidates before publication:

```
Candidate skill → Curator receives from auto-creator queue
→ Phase 1: Security Scan
    - Prompt injection detection (classifier ensemble)
    - Supply-chain analysis (dependency verification)
    - Scope-expansion attack detection
    - Sleeper-agent trigger pattern detection
→ Phase 2: Capability Evaluation
    - Run skill in sandbox on 5-10 canonical tasks
    - Measure success rate, token efficiency, edge-case handling
→ Phase 3: Cross-Channel Verifier Review
    - 3+ model families independently evaluate skill quality
    - Verdicts aggregated; disagreement triggers escalation
→ Phase 4: Trust Tier Assignment
    - Based on security scan + capability eval + verifier consensus
    - Tiers: verified-vendor > audited > community > experimental > untrusted
→ Phase 5: Sign and Publish
    - Sign SKILL.md with cosign/Sigstore
    - Publish to registry
    - Emit NATS event: "skill.published.{skill_id}"
```

The recursive aspect: the curator itself uses skills from the marketplace to perform its review tasks (security-scanner skills, capability-evaluator skills, verifier-aggregator skills). The curator improves itself by submitting its own curation patterns back through the auto-creator -- a recursive self-improvement loop at the meta level.

---

## 2. Component Breakdown by Seven-Layer Stack

### L1 -- Foundation (Provider-Grade)

Argus's foundation is hardened for provider availability:

- **High-Availability Daemon:** Active-passive failover pair. The primary daemon runs the Skill Router (query-time) and the Auto-Creator + Curator (batch). The passive standby syncs registry state via Postgres streaming replication and takes over within 30 seconds of primary failure detection.
- **Permission Bridge:** Per-tenant contexts. Each consumer project gets its own permission scope with API-key-authenticated access to marketplace operations. Admin permissions for curator operations are separate from consumer permissions for search/install operations.
- **Bright-Line Gates:** SKILL_PUBLISH (publish a skill to the registry), TRUST_TIER_CHANGE (upgrade or downgrade a skill's trust tier), SKILL_REVOKE (emergency revocation of a compromised skill), CURATOR_OVERRIDE (human override of curator verdict).

### L2 -- Capability (Recursive Skill Curator + Router + Auto-Creator)

Argus's distinctive capability profile:

- **Pretraining (A1):** The curator uses a multi-model ensemble for review (Claude Sonnet 4.6 + GPT-5.1 + DeepSeek-R1). The router's embedding model is a fine-tuned sentence-transformer trained on skill description → task matching.
- **Test-Time Compute (A2):** High TTC allocation for curator reviews (each candidate skill gets 3-10 minutes of review compute). Low TTC for router queries (sub-second response required for consumer API calls).
- **Trajectory Budget (A3):** Long-horizon curator reviews (multi-step evaluation pipeline). Short-horizon router queries (single retrieval + ranking call).
- **Multi-Agent (A4):** The curator team is a Multi-Perspective Review team ([197](197-argus-omega-vol-3-recursive-skills-curator.md)): security reviewer, capability reviewer, quality reviewer, and a lead curator that aggregates their verdicts. Each reviewer is a separate agent with domain-specific evaluation criteria.
- **Verifier (V):** Cross-channel verifier ensemble (3+ model families) mandatory for every curator verdict. Disagreement triggers human escalation.

### L3 -- Protocol Stack (AGNTCY Backbone)

Argus is the AGNTCY implementation in the in-tree ecosystem:

- **MCP** ([256](256-mcp-2025-2026-evolution.md)): Argus exposes registry operations as MCP tools: `marketplace.search`, `marketplace.install`, `marketplace.get_skill`, `marketplace.list_by_domain`, `marketplace.audit_log`. These are consumable by any MCP client in the ecosystem.
- **A2A** ([254](254-a2a-protocol-deep-dive.md)): Argus exposes A2A endpoints for all three services: `argus-skill-router`, `argus-curator-submit` (for auto-creator submissions), `argus-curator-review` (for human curator review). Each endpoint publishes a Signed Agent Card.
- **AGNTCY OASF + ACP** ([255](255-agntcy-oasf-acp-deep-dive.md)): Argus self-hosts the AGNTCY discovery layer. Every skill in the registry has an OASF manifest. The ACP REST API enables lightweight skill invocation without full A2A setup. SLIM (mTLS-over-QUIC) is used for intra-datacenter skill distribution between argus replicas.
- **NATS + Tailscale** ([253](253-tailscale-nats-mesh-for-distributed-agents.md)): NATS JetStream for durable skill-publication and revocation events. Consumers subscribe to `skill.published.*` and `skill.revoked.*` subjects for real-time updates. Tailscale for encrypted connectivity between argus instances and consumer projects on the tailnet.
- **SKILL.md + Marketplace** ([257](257-agent-skill-marketplace-landscape.md)): Argus is the marketplace. SKILL.md packages are stored with their signatures, trust attributes, and version history in the registry. OAuth 2.1 install flows protect skill installation.
- **Routines + Agent Teams** ([252](252-routines-pattern-for-self-hosted-agents.md), [250](250-anthropic-agent-teams.md)): Routines for nightly auto-creator batch runs, nightly revocation checks, and weekly curator statistics. Agent Teams for multi-perspective curator review.

### L4 -- Runtime (LangGraph + Postgres)

Argus uses LangGraph ([259](259-langgraph-deep-dive.md)) as its primary runtime for all stateful workflows:

- **Curator Review Pipeline:** A LangGraph StateGraph modeling the 5-phase review process (security scan → capability eval → verifier review → trust tier → sign/publish) with `interrupt()` calls at trust-tier-assignment and publish decision points for optional human review.
- **Skill Auto-Creator Pipeline:** A StateGraph for pattern extraction (ingest trajectories → analyze patterns → draft SKILL.md → validate → submit to curator).
- **Postgres Checkpointer:** Mandatory for durability and audit. Every curator decision, trust tier change, and skill publication is a checkpointed state transition with an immutable audit record.
- **Skill Router:** Not a state machine (query-time, stateless). Implemented as a FastAPI service with FAISS index and PostgreSQL metadata store, running behind the LangGraph workflow for lifecycle management.

### L5 -- Security (Provider-Grade Defense-in-Depth)

Argus's security posture is the strictest in the ecosystem because compromise of argus = compromise of all consumers:

- **Supply-Chain Attestation (Critical):**
  - Every SKILL.md published by argus is signed with cosign/Sigstore, generating a transparency log entry in the public Rekor instance. Consumers can verify the signature independently.
  - Vendor-tier reputation: skills are attributed to their source project; a project with a history of high-quality submissions gains reputation; a project with a compromised submission loses reputation and its skills are downgraded.
  - Revocation propagation: when a skill is retracted (due to CVE, prompt injection, or quality regression), argus publishes a NATS event `skill.revoked.{skill_id}` with the revocation reason and a replacement skill ID if available. Consumers subscribed to this subject auto-rollback to the previous version.

- **Submission Scanning:**
  - Every skill candidate is scanned in a micro-VM sandbox (Firecracker) before review. The sandbox runs the skill on synthetic inputs and monitors for: outbound network calls, filesystem writes outside the sandbox, excessive token consumption, and pattern-matches against known prompt-injection payloads.
  - Sleeper-agent trigger detection: skills are evaluated over multiple "time steps" in the sandbox to detect delayed-trigger attacks that activate only after N interactions.

- **Curator Team Security:**
  - Cross-channel verifier across 3 model families ensures no single model's bias or compromise can pass a malicious skill.
  - Human curator review required for: trust tier upgrades, skills in high-risk domains (code execution, financial operations, healthcare), and skills from new or unverified source projects.
  - Curator audit log: every curator decision is recorded with the reviewing models, their individual verdicts, and the human reviewer (if applicable).

- **Isolation:**
  - Skill evaluation runs in per-candidate Firecracker micro-VMs, destroyed after evaluation.
  - The curator team itself runs in containers with network egress allowlists (only registry DB, sandbox manager, and required external services).
  - Per-tenant isolation for consumer queries: one consumer's queries cannot affect another's.

- **Bright-Line Gates:** SKILL_PUBLISH (with cosign signature), TRUST_TIER_CHANGE (requires human approval), SKILL_REVOKE (emergency -- can be automated with immediate notification), CURATOR_OVERRIDE (human override -- logged and audited).

### L6 -- Operations (High-Availability + SRE)

- **Observability** ([264](264-agent-observability-stack-2026.md)): Full OTel + HIR event emission for every curator review, router query, and auto-creator batch run. Per-tenant attribution for consumer queries. Published status page showing registry health, curator backlog, and skill publication rate.
- **Evaluation** ([265](265-agent-evaluation-2026.md)): Per-skill regression suite -- every published skill has a canonical eval that runs on every registry update. Blocked-merge on regression (a skill update that degrades eval scores is rejected). Curator accuracy eval: how often does the curator's trust tier assignment match human judgment? Router relevance eval: NDCG on ranked retrieval results.
- **Durability** ([266](266-agent-durability-and-idempotency.md)): Postgres checkpointer for stateful workflows. Saga pattern for multi-step skill publication (publish → sign → notify consumers → update index). Outbox pattern for NATS event delivery (guarantees that every published skill generates exactly one publication event).
- **SRE** ([267](267-agent-sre.md)): SLOs: 99.9% availability for router queries, < 24-hour curator review latency for standard submissions, < 4-hour review latency for security-critical submissions, < 5-minute revocation propagation latency. Runbooks for: marketplace compromise (revoke affected skills, notify all consumers, escalate to security team), submission flood (rate-limit auto-creator, prioritize manual review), curator overload (scale out curator worker pool), revocation propagation lag (health-check on NATS consumers).

### L7 -- Compliance (SOC 2 Type II + Provider Obligations)

- **SOC 2 Type II:** Annual audit covering all five trust services criteria (security, availability, confidentiality, privacy, processing integrity). Argus is the only project in the ecosystem where SOC 2 is mandatory rather than optional -- its provider role makes it a service organization for all consumer projects.
- **GDPR:** Argus is a data processor (consumers are controllers). Skill metadata does not contain personal data, but consumer project identifiers and API usage logs may. Data processing agreement required with each consumer project.
- **EU AI Act:** Argus is a **provider of GPAI components** (skills). Transparency obligations apply: every skill must document its capabilities, limitations, and intended use. High-risk classification applies if the skills are used in high-risk AI systems (Annex III) -- argus must provide the technical documentation to enable downstream conformity assessments.
- **ISO/IEC 42001:** Voluntary certification for AI Management System, covering the curator's quality management processes.
- **Vendor-tier compliance metadata:** Every skill's OASF manifest includes compliance-relevant fields: `audit_date`, `vulnerability_scan_passing`, `regulatory_domain` (if applicable), `data_handling_classification`.

---

## 3. Integration Patterns

### 3.1 Consumer → Argus (Skill Discovery and Installation)
```
Consumer (Polaris/Lyra/Mentat-Learn/etc.) → MCP: marketplace.search({domain, task, min_trust})
→ Argus Skill Router → returns ranked skill list with signatures
→ Consumer verifies signature (cosign verify) → MCP: marketplace.install({skill_id})
→ Argus returns SKILL.md package + installation metadata → Consumer installs skill → registers with local skill engine
```

### 3.2 Consumer → Argus (Trajectory Export for Auto-Creation)
```
Consumer (after completing agent run) → NATS: trajectory.export.{project_id} → publishes trajectory batch
→ Argus Auto-Creator receives → processes during nightly batch → extracts candidate skills → submits to curator
```

### 3.3 Argus → Consumers (Revocation Propagation)
```
Argus detects compromised skill → NATS: skill.revoked.{skill_id} → all subscribers receive event
→ Consumer checks if skill is installed → auto-rollback to previous version or vendored fallback
→ Consumer emits HIR event: Skill.revoked → observable in consumer's monitoring dashboard
```

---

## 4. Cost Economics

Argus runs as shared infrastructure:

| Component | Monthly Cost Estimate |
|-----------|----------------------|
| Primary + Standby VPS/VM (4 vCPU, 8GB) | $100-200 |
| Managed Postgres | $50-100 |
| Compute for curator batch runs | $50-200 |
| Sandbox (Firecracker micro-VMs) | $30-100 |
| NATS + Tailscale (self-hosted) | $0-20 |
| Sigstore/cosign infrastructure | $0 (public good) |
| **Total per month** | **$230-620** |

Amortized across 14+ consumer projects: $16-44/project/month. Revenue model: free for in-tree projects, sustainable via foundation funding or sponsorship for the OSS infrastructure.

---

**One-line takeaway.** Argus is the provider architecture in the in-tree ecosystem -- a centralized marketplace and recursive skill curator that implements the AGNTCY-shape registry, signs every SKILL.md package with Sigstore transparency log entries, runs multi-perspective curator reviews across 3+ model families in Firecracker micro-VM sandboxes, propagates revocations to all consumers within 5 minutes via NATS JetStream, and maintains the strictest availability SLO (99.9%) and security posture (SOC 2 Type II, supply-chain attestation) because its compromise would compromise every consumer simultaneously; the recursive curator pattern -- where the curator uses marketplace skills to review new skill submissions, and its own curation patterns are fed back through the auto-creator -- makes argus a self-improving quality engine for the entire ecosystem's skill supply chain.
