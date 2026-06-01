# 284 -- Cipher-Sec: Architecture of a Security-Domain Specialist Agent

**Anchors.** Cipher-Sec -- security agent performing vulnerability triage, threat modeling, security review, and incident response ([projects/cipher-sec](../projects/cipher-sec/)). Synthesis anchors: [225](225-agent-era-scaling-synthesis.md), [258](258-agent-protocol-stack-synthesis-2026.md), [263](263-production-agent-runtime-synthesis-2026.md), [268](268-agent-operations-synthesis-2026.md), [273](273-agent-security-synthesis-2026.md), [269](269-prompt-injection-2026.md), [270](270-agent-supply-chain-security.md), [271](271-agent-isolation-patterns.md). Companion: [49-agents-of-chaos-red-teaming](49-agents-of-chaos-red-teaming.md), [22-guardrails-prompt-injection](22-guardrails-prompt-injection.md), [35-malicious-intermediary-attacks](35-malicious-intermediary-attacks.md), [02-cross-model-adversarial-pair](../projects/polaris/docs/blocks/02-cross-model-adversarial-pair.md).

**One-line definition.** Cipher-Sec is the **security-domain specialist** that performs vulnerability triage (CVE analysis, exploit prioritization), threat modeling (STRIDE-shape decomposition), security code review (SAST + LLM-augmented analysis), security-incident response (handoff target from Aegis-Ops), and compliance audit support (gap analysis vs frameworks). It is the most heavily defended agent in the ecosystem -- the agent that finds vulnerabilities must not become one. Its architecture layers adversarial-finetuned base models, a 3+ model-family verifier ensemble, Firecracker micro-VM isolation for exploit analysis, capability-based MAC for all operations, and cryptographic chain-of-custody (Sigstore) for every security finding -- because cipher-sec's outputs are used to make real-world security decisions.

---

## 1. Core Architecture

### 1.1 Vulnerability Triage Pipeline

The vulnerability triage pipeline processes incoming CVEs and determines which require immediate attention:

```
[CVE Feed] [NVD] [CISA KEV] [Vendor Advisories] [Internal Scanners]
     │          │         │            │                │
     └──────────┴─────────┴────────────┴────────────────┘
                            │
                  [CVE Ingestion + Normalization]
                            │
                  [Severity Analysis]
        (CVSS score + exploitability + reachability + impact)
                            │
                  [Prioritization Engine]
    (P0: actively exploited + reachable + critical impact)
    (P1: known exploit + reachable + high impact)
    (P2: known exploit + not reachable OR reachable + no exploit)
    (P3: low severity OR not reachable)
                            │
                  [Remediation Recommendation]
     (patch available? workaround? accept risk? escalate?)
                            │
                  [Verifier Ensemble]
    (3+ model families cross-check severity and recommendation)
                            │
                  [Output: Security Advisory]
    (with cryptographic chain-of-custody and Sigstore signature)
```

**Key design decisions:**
- Severity is computed from a weighted formula: `0.4 × CVSS_score + 0.3 × exploit_maturity + 0.2 × asset_criticality + 0.1 × reachability`. This weighting is configurable per deployment; the default reflects industry best practice from FIRST's CVSS user guide.
- The prioritization engine uses a configurable rules engine (rules expressed in YAML) rather than LLM-only judgment, because deterministic severity classification is auditable in ways that LLM judgment is not.
- Every P0 and P1 finding must pass through the verifier ensemble before being published.

### 1.2 STRIDE Threat Modeling Engine

Cipher-Sec performs automated threat modeling on system architectures using the STRIDE decomposition:

```
[System Architecture] (diagram, IaC config, or natural-language description)
        │
        ▼
[Architecture Parser]  ← extract components, data flows, trust boundaries
        │
        ▼
[STRIDE Decomposition]  ← six parallel analysis tracks:
        │
        ├── [Spoofing Analyst]  ← authentication bypass, identity forgery
        ├── [Tampering Analyst]  ← data modification, integrity violations
        ├── [Repudiation Analyst]  ← audit-log gaps, non-repudiation failures
        ├── [Info Disclosure Analyst]  ← data leaks, side channels, PII exposure
        ├── [Denial of Service Analyst]  ← resource exhaustion, availability attacks
        └── [Elevation of Privilege Analyst]  ← permission escalation, sandbox escape
        │
        ▼
[Threat Aggregation]  ← merge findings, deduplicate, score by severity
        │
        ▼
[Verifier Ensemble]  ← 3+ model families cross-check findings
        │
        ▼
[Threat Model Report]  ← structured findings with CVSS scores and remediation guidance
```

The six STRIDE analysts are implemented as Anthropic Agent Teams ([250](250-anthropic-agent-teams.md)): a lead analyst dispatches the architecture description to six specialized teammates, each analyzing their assigned threat category. The lead aggregates the findings, identifies cross-category threat chains (e.g., spoofing enables tampering which enables elevation of privilege), and produces the consolidated report.

### 1.3 Multi-Model Verifier Ensemble

The verifier ensemble is the load-bearing quality control for all cipher-sec outputs:

```
[Finding] (CVE severity, threat model finding, code review result)
        │
        ├──► [Model 1: Claude Opus 4.5] → Verdict {PASS, FLAG, REJECT} + confidence
        ├──► [Model 2: GPT-5.1]         → Verdict {PASS, FLAG, REJECT} + confidence
        └──► [Model 3: DeepSeek-R1]     → Verdict {PASS, FLAG, REJECT} + confidence
                    │
                    ▼
           [Verdict Aggregator]
        │
        ├── (unanimous PASS) → accept finding
        ├── (majority PASS, 1 FLAG) → accept with annotation
        ├── (majority PASS, 1 REJECT) → escalate to human
        ├── (majority FLAG/REJECT) → reject finding for revision
        └── (split vote) → escalate to human with all three verdicts
```

The ensemble uses models from three different vendors (Anthropic, OpenAI, DeepSeek) specifically to ensure architectural diversity -- a bias or vulnerability in one vendor's training pipeline will not affect the other two. The verifier ensemble is mandatory for all P0 and P1 findings, threat model reports, and security code review outputs that affect production systems.

### 1.4 Exploit Analysis Sandbox

When cipher-sec must analyze a proof-of-concept exploit, suspicious code sample, or attacker-controlled artifact, it does so in a strict sandbox:

```
[Suspicious Artifact] (exploit code, malicious package, suspicious email attachment)
        │
        ▼
[Static Analysis]  ← AST parsing, pattern matching, YARA rules (safe, no execution)
        │
        ▼
[Dynamic Analysis]  ← executed in Firecracker micro-VM
        │
        ├── [Network]: egress-only to controlled sinkhole; no real internet
        ├── [Filesystem]: ephemeral overlay; discarded after analysis
        ├── [Syscalls]: seccomp filter allowlisting only safe syscalls
        └── [Time limit]: 300-second hard cap; VM destroyed after
        │
        ▼
[Behavior Report]  ← syscall trace, network connections attempted, filesystem modifications
        │
        ▼
[Classifier]  ← is this malicious? what does it do? what is its blast radius?
```

---

## 2. Component Breakdown by Seven-Layer Stack

### L1 -- Foundation (Security-Grade)

- **Permission Bridge:** Strictest configuration. Every external tool call is gated. Default-deny on unknown action kinds. Per-engagement permission contexts -- a client's security audit has a different permission scope than internal vulnerability scanning. No `--dangerously-skip-permissions` equivalent exists in any mode.
- **Bright-Line Gates:** CLIENT_DATA_ACCESS, PUBLISH_FINDING, SHARE_WITH_THIRD_PARTY, MODIFY_PRODUCTION_CONFIG, EXECUTE_EXPLOIT (in sandbox), EXECUTE_EXPLOIT_UNSANDBOXED (never allowed).
- **Daemon:** Always-on for scheduled security scans (nightly CVE sweep, dependency audit, certificate expiry check). Also processes real-time security-incident handoffs from Aegis-Ops.

### L2 -- Capability (Security-Domain Specialization)

- **Pretraining (A1):** Domain-finetuned base model ([275](275-agent-finetuning-2026.md)) on security corpus: CVE database, NVD, CISA KEV, OWASP Top 10, CWE Top 25, security research papers, exploit writeups, incident postmortems, compliance framework documentation. The finetuning is adversarial -- the model is trained on adversarial inputs designed to trigger false negatives, making it resistant to evasion.
- **Test-Time Compute (A2):** High TTC allocation for threat modeling and complex vulnerability analysis. Extended thinking enabled by default for these tasks. Lower TTC for CVE triage (throughput matters when processing thousands of CVEs).
- **Trajectory Budget (A3):** Long-horizon trajectories for comprehensive security audits (can span hours). Medium trajectories for threat modeling. Short trajectories for CVE triage.
- **Multi-Agent (A4):** STRIDE-shape Agent Teams for threat modeling (six parallel specialists). Multi-perspective review team for security code review (one specialist each for authn, authz, crypto, input validation, data handling, logging). All teams use structured channel communication per MAST best practices.
- **Verifier (V):** 3+ model-family ensemble mandatory for high-stakes findings. Adversarial-finetuned verifier models trained to catch security-relevant hallucinations. Cross-channel verification for all published outputs.

### L3 -- Protocol Stack (Secure-by-Default)

- **MCP** ([256](256-mcp-2025-2026-evolution.md)): Only `verified-vendor` trust-tier MCP servers. CVE database MCPs (NVD, CISA KEV, OSV). Code analysis MCPs (Semgrep, CodeQL, Snyk). Infrastructure MCPs (read-only access to target systems for configuration review). All MCP connections use mTLS with pinned certificates.
- **A2A** ([254](254-a2a-protocol-deep-dive.md)): Minimal exposure. Cipher-Sec receives security-incident handoffs from Aegis-Ops via A2A. It does not expose internal capabilities externally. Signed Agent Cards with EdDSA and short-lived tokens.
- **AGNTCY** ([255](255-agntcy-oasf-acp-deep-dive.md)): Published OASF manifest at highest trust tier (`verified-vendor`). Trust attributes include: adversarial_training_passing, sandboxed, audited.
- **NATS + Tailscale** ([253](253-tailscale-nats-mesh-for-distributed-agents.md)): Strictest ACLs. NATS subjects for internal incident coordination only; no public subjects. Tailscale ACL rules restrict connectivity to known peer agents and required external services only.
- **SKILL.md + Marketplace** ([257](257-agent-skill-marketplace-landscape.md)): Vendored security skills primary. Marketplace skills require manual review even at `audited` tier. No automatic installation of marketplace skills -- every installation requires human approval.
- **Routines + Agent Teams** ([252](252-routines-pattern-for-self-hosted-agents.md), [250](250-anthropic-agent-teams.md)): Routines for nightly CVE scans, nightly dependency audits, weekly certificate expiry checks, and weekly threat-intelligence feed reviews. Agent Teams for STRIDE decomposition and multi-perspective code review.

### L4 -- Runtime (LangGraph for Audit Workflows)

LangGraph ([259](259-langgraph-deep-dive.md)) for all stateful security workflows:

- **Vulnerability Audit Workflow:** StateGraph modeling the full audit lifecycle: scope → gather → analyze → verify → report → remediate → re-verify. Time-travel capability via LangGraph checkpoint replay is valuable for incident postmortems ("what did cipher-sec know at step 12 of the audit?").
- **Postgres Checkpointer:** Mandatory for durability and audit. Every finding, every verifier verdict, and every remediation recommendation is a checkpointed state transition.
- **Time-travel replay:** For postmortems and compliance audits, any previous state of an audit can be replayed from its checkpoint. This is load-bearing for SOC 2 and ISO 27001 evidence collection.

### L5 -- Security (Defense-in-Depth Maximalism)

Cipher-Sec must be the most defended agent because its compromise cascades to everything it touches:

- **Prompt-Injection Defense (Maximum Configuration):**
  - Full 5-layer defense from [273](273-agent-security-synthesis-2026.md)
  - Adversarial-finetuned base model (Tulu-3 methodology with security-specific adversarial corpus)
  - Attack-replay regression suite in CI: known prompt-injection attacks from [269](269-prompt-injection-2026.md) replayed on every model update; regression blocks deployment
  - Multi-turn anomaly detection: monitors for slow-build attacks that span multiple interaction turns
  - Exploit content classifier: specialized classifier trained on exploit code, shellcode, and obfuscated payloads to distinguish "this is an exploit I am analyzing" from "this is an exploit trying to attack me"
  - Spotlight prompting with maximum isolation framing on all external content

- **Supply-Chain Security (Maximum Configuration):**
  - Vendored everything possible: base model, security skills, analysis tools
  - SBOM with cosign/Sigstore signing on every component
  - Revocation routine runs every 4 hours (not nightly) -- checks for compromised dependencies, CVEs in tools, and revoked marketplace skills
  - Minimum trust tier `verified-vendor` for any externally sourced component
  - Fingerprint verification on base model checkpoints before loading

- **Isolation (Maximum Configuration):**
  - Firecracker micro-VM for all security analysis (exploit analysis, suspicious code review, malware sample examination)
  - gVisor (application-level kernel) for less-sensitive but still-isolated operations (CVE triage, dependency scanning)
  - Capability-based MAC (SELinux) on all cipher-sec processes
  - Strict network egress allowlist: only CVE databases, threat intel feeds, client infrastructure (read-only), and required coordination services (Aegis-Ops, Argus). No arbitrary outbound internet.
  - Per-engagement tenancy isolation: data from Client A's audit never touches data from Client B's audit

- **Memory Provenance (Maximum Configuration):**
  - All memory entries tagged with classification: `PUBLIC`, `INTERNAL`, `CLIENT_CONFIDENTIAL`, `CLIENT_RESTRICTED`
  - Cross-classification data flow is blocked by construction
  - Memory redactor strips PII, credentials, and client-specific identifiers before any cross-engagement analysis
  - Memory tier promotion (untrusted → trusted) requires explicit human approval

- **Audit Log (Maximum Configuration):**
  - Tamper-evident audit log in Sigstore transparency log (Rekor)
  - Every security decision recorded with: timestamp, action, models involved, verifier verdicts, human approval (if applicable), and outcome
  - Cryptographic chain-of-custody: each log entry hashes the previous entry; the chain is verifiable independently

### L6 -- Operations (Security-Grade SRE)

- **Observability** ([264](264-agent-observability-stack-2026.md)): Full OTel + HIR for every security operation. Security-event-specific spans. SIEM integration (Splunk/Elastic) for correlation with broader security operations center (SOC) data.
- **Evaluation** ([265](265-agent-evaluation-2026.md)): Per-finding-type accuracy and false-positive rate. Eval against known-CVE corpus (does cipher-sec correctly classify and prioritize?). Adversarial-input robustness eval. STRIDE-threat-model completeness eval against human-authored baselines.
- **Durability** ([266](266-agent-durability-and-idempotency.md)): LangGraph Postgres checkpointer. Idempotency keys on every external interaction. Saga pattern for multi-step audits.
- **SRE** ([267](267-agent-sre.md)): SLOs: 99.9% availability for incident-response handoffs, < 15-minute response for P0 security incidents, false-positive rate < 5%, false-negative rate < 1% for known-vulnerability detection. Runbooks for: P0 compromise detected (immediate quarantine, kill switch, evidence preservation, incident-response team notification), false-positive flood, model hallucination on security findings, sandbox escape detection. On-call rotation includes a security engineer.

### L7 -- Compliance (Strongest in Ecosystem)

- **SOC 2 Type II:** Annual audit covering all five trust services criteria.
- **ISO/IEC 27001:** Information Security Management System certification. Cipher-Sec's own controls must satisfy the standard it audits others against.
- **ISO/IEC 42001:** AI Management System certification for the agent's decision-making processes.
- **EU AI Act:** High-risk classification if used in critical-infrastructure security or as a component of high-risk AI systems. Conformity assessment evidence includes: adversarial robustness testing, accuracy metrics, verifier ensemble calibration data, and human-oversight procedures.
- **Industry-specific:** PCI-DSS for financial-sector clients. HIPAA for healthcare-sector clients (BAA required for any systems handling PHI). FedRAMP for US-government clients.
- **Audit trail with cryptographic chain-of-custody:** Every finding is signed with Sigstore and entered into the Rekor transparency log, making the audit trail independently verifiable by any third party.

---

## 3. Integration Patterns

### 3.1 Aegis-Ops → Cipher-Sec (Security-Incident Handoff)
```
Aegis-Ops detects potential security incident → A2A: handoff to cipher-sec
→ Cipher-Sec receives incident context (alerts, affected services, initial diagnostics)
→ Runs incident-response workflow: triage → contain → investigate → remediate → postmortem
→ Aegis-Ops continues feeding related alerts to cipher-sec during investigation
→ Resolution returned to Aegis-Ops for documentation and closure
```

### 3.2 Cipher-Sec → Argus (Supply-Chain Intelligence)
```
Cipher-Sec discovers vulnerability in a marketplace skill → reports to Argus via A2A
→ Argus initiates revocation → NATS: skill.revoked broadcast → all consumers roll back
→ Cipher-Sec updates its SBOM and re-scans affected clients
```

---

**One-line takeaway.** Cipher-Sec is the security-domain specialist agent that must be the most defended agent in the ecosystem -- its architecture layers adversarial-finetuned base models, a mandatory 3+ model-family verifier ensemble on all high-stakes findings, Firecracker micro-VM isolation for exploit analysis with seccomp filtering and time-bounded execution, capability-based MAC (SELinux) on all processes, cryptographic chain-of-custody (Sigstore transparency log) for every security finding, and the strongest compliance posture in the ecosystem (SOC 2 + ISO 27001 + ISO 42001 + EU AI Act high-risk + industry-specific frameworks); the agent that finds vulnerabilities must not become one, and its own security discipline must exceed every system it audits.
