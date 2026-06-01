# 372 -- Agent Privacy Architecture: TEE Attestation, Differential Privacy, Federated Knowledge Sharing & Cryptographic Audit

**One-line definition.** Agent privacy architecture is the layered system of cryptographic, statistical, and architectural controls that lets autonomous agents process sensitive data, share knowledge across agent fleets, and produce auditable outputs -- with TEE attestation to prove confidentiality of inference, differential privacy (Gaussian noise mechanism with epsilon/delta budget accounting) to bound information leakage per query, federated knowledge sharing with DP-protected knowledge deltas and secure weighted aggregation, a 6-layer safety architecture (Parallax cognitive-executive separation + AgentShield + Multi-Agent Verifier + Behavioral Monitoring + PRISM drift + TEE verifiability) with 4-layer adaptive governance (static rules, least privilege, behavioral monitoring, hardware isolation), cryptographic audit chains with SHA-256 hash-chain integrity and Ed25519 signing, content watermarking with 4 methods (statistical, cryptographic, steganographic, semantic) and provenance chain tracking, and local-first privacy primitives (SQLite + Chroma + BGE-small embeddings by default, no cloud telemetry, opt-in cloud per action) -- because an agent that cannot prove its inference ran in a protected environment, cannot bound what an adversary learns from its query responses, cannot share knowledge across agents without leaking user data, and cannot produce tamper-evident audit trails is an agent that cannot be deployed in regulated industries, cannot be trusted with sensitive data, and cannot be certified under EU AI Act, SOC 2, GDPR, or HIPAA compliance regimes.

**Why this chapter exists.** Lyra's privacy subsystem (lyra-privacy with 715 lines across the core module, plus lyra-safety-governance with 8 submodules, lyra-watermark with 696 lines, lyra-attestor, lyra-identity, lyra-permissions, lyra-sandbox, lyra-adversarial, and lyra-pentest) implements a complete privacy architecture from scratch: TEE attestation simulation (SHA-256 cryptographic binding of inference results to enclave measurements, proof generation and verification), differential privacy (Gaussian noise calibrated to remaining budget ratio, epsilon/delta composition tracking, per-user accounting with depletion enforcement across AVAILABLE/WARNING/DEPLOYED/EXCEEDED lifecycle), federated knowledge sharing (DP-protected knowledge deltas, weighted averaging aggregation, minimum contributor thresholds, convergence scoring), a 4-layer adaptive governance engine (Aethelgard pattern: static rules with regex matching, least privilege with 6 levels from NONE to FULL and beta-binomial Bayesian trust scoring, behavioral monitoring with statistical anomaly baselines, hardware isolation with 4 isolation levels from PROCESS to AIR_GAPPED), cryptographic audit with SHA-256 hash-chain integrity and HMAC signing placeholder, content watermarking with 4 methods and provenance chain tracking, and compliance mappings to EU AI Act, SOC 2, GDPR, and HIPAA. This chapter deconstructs the architecture that makes agents privacy-preserving, auditable, and compliance-ready by construction -- not as an afterthought bolted on after a regulatory audit finding.

---

## 1. The Privacy Thesis for Autonomous Agents

### 1.1 Why Privacy Is Architectural, Not Procedural

Traditional software privacy is procedural: access control lists, encryption at rest and in transit, audit logs, compliance checklists. These work because traditional software is deterministic -- you know exactly what data an operation touches, where it goes, and who can see the result.

Agents break this model in four fundamental ways:

1. **Inference is opaque.** When an agent runs a query against an LLM, the model's internal representations encode the query and context in ways that cannot be inspected. The user trusts that the model provider does not log, train on, or leak the query. This is trust, not verification.

2. **Memory is persistent and composite.** Agent memory spans working context, episodic traces, semantic facts, procedural skills, and collective fleet knowledge. Each tier encodes information from potentially thousands of interactions. A single "delete my data" request must cascade across all tiers, all compressed representations, all derived knowledge.

3. **Knowledge sharing amplifies leakage.** When agents share knowledge via federation, the shared deltas encode information from the original data. Without differential privacy, an adversary with access to the aggregated model can infer properties of individual training records. The shared representation carries latent information about the contributors.

4. **Autonomy multiplies attack surface.** A compromised agent reasoning context can issue dangerous tool calls, exfiltrate data through network requests, modify files, and inject malicious content into the shared knowledge base. Safety cannot be enforced at the prompt level when the reasoning process itself can be compromised.

These four properties mean agent privacy requires **architectural guarantees**, not procedural policies. The guarantees must be cryptographic (attestation, hash chains, signatures), statistical (differential privacy noise, budget accounting), and structural (cognitive-executive separation, least privilege, isolation layers). Each layer provides a different kind of assurance, and the system as a whole is only as strong as the weakest layer.

### 1.2 The Layered Privacy Model

Lyra's privacy architecture organizes controls into six layers that map to the six safety layers of the broader Parallax architecture:

```
Layer 0: Input Validation & Injection Detection     → Sanitize input before processing
Layer 1: TEE Attestation & Confidential Inference    → Prove inference ran in protected environment
Layer 2: Differential Privacy & Budget Accounting     → Bound information leakage per query
Layer 3: Federated Knowledge Sharing with DP          → Share knowledge without leaking individual data
Layer 4: Cryptographic Audit & Content Watermarking   → Tamper-evident trail for every action
Layer 5: Governance & Runtime Enforcement             → Adaptive 4-layer governance engine
Layer 6: Compliance & Certification Mapping           → EU AI Act / SOC 2 / GDPR / HIPAA evidence
```

Each layer addresses a specific privacy threat. No single layer is sufficient on its own -- TEE attestation guarantees confidentiality of inference but does not bound information leakage from query results. Differential privacy bounds leakage but does not prevent a compromised agent from exfiltrating data through other channels. Cryptographic audit detects tampering after the fact but does not prevent it. The layered model ensures that a failure or bypass in any single layer is caught by another.

---

## 2. TEE Attestation & Confidential Computing

### 2.1 The Attestation Model

Trusted Execution Environments (TEEs) provide hardware-enforced isolation for computation. Intel SGX/TDX, AMD SEV-SNP, and AWS Nitro Enclaves each offer different guarantees, but the core pattern is the same: code runs in an encrypted memory region that the host operating system cannot read, and the enclave produces a cryptographic attestation that proves what code was loaded and that the execution environment is genuine.

Lyra's TEE attestation implementation in `PrivacyPreservingAgent` simulates this pattern using SHA-256 cryptographic binding:

```python
@dataclass(frozen=True)
class AttestationProof:
    proof_id: str                    # Unique identifier for this proof
    enclave_type: str               # "SGX", "TDX", "SEV", or "SIMULATED"
    measurements: tuple[tuple[str, str], ...]  # Key-value claim pairs
    timestamp: float                 # Unix timestamp of generation
    verified: bool                   # Whether cryptographically verified
    issuer: str                      # Identifier of the attestation issuer
```

The attestation flow has three phases:

**Phase 1: Secure Inference.** When `secure_infer()` is called, the agent hashes the input prompt and context with SHA-256, produces a content hash, and computes a signature over `agent_id:content_hash:timestamp`. This simulates the enclave measurement that would be produced by an actual TEE.

```python
def secure_infer(self, prompt, context=None):
    ctx = context or {}
    combined = prompt + json.dumps(ctx, sort_keys=True, default=str)
    content_hash = hashlib.sha256(combined.encode("utf-8")).hexdigest()
    timestamp = time.time()
    signature = hashlib.sha256(
        f"{self._agent_id}:{content_hash}:{timestamp}".encode("utf-8")
    ).hexdigest()
    return {
        "content": f"Simulated inference for: {prompt[:50]}...",
        "content_hash": content_hash, "agent_id": self._agent_id,
        "timestamp": timestamp, "signature": signature,
    }
```

**Phase 2: Attestation Generation.** `generate_attestation()` creates a proof that cryptographically binds the inference result to the agent's enclave. The combined `attestation_hash` covers all measurement values, so any modification to the content or signature invalidates the proof:

```python
def generate_attestation(self, inference_result):
    combined_payload = f"{content_hash}:{signature}:{self._agent_id}"
    attestation_hash = hashlib.sha256(combined_payload.encode()).hexdigest()
    proof_id = hashlib.sha256(f"{combined_payload}:{time.time()}".encode()).hexdigest()[:16]
    measurements = (
        ("content_hash", content_hash),
        ("signature", signature),
        ("attestation_hash", attestation_hash),
    )
    return AttestationProof(
        proof_id=proof_id, enclave_type="SIMULATED",
        measurements=measurements, timestamp=time.time(),
        verified=False, issuer=self._agent_id,
    )
```

**Phase 3: Verification.** `verify_attestation()` recomputes the attestation hash from the stored measurements and compares it against the stored value. If the content was modified after attestation, the hashes diverge:

```
Stored: attestation_hash = SHA256(content_hash + ":" + signature + ":" + issuer)
Verify: expected = SHA256(measurements.content_hash + ":" + measurements.signature + ":" + proof.issuer)
Result: expected == stored.attestation_hash ? VALID : TAMPERED
```

### 2.2 Production Considerations

The current implementation uses `SHA256(content_hash + signature + agent_id)` as the attestation hash computation. In a production TEE deployment (Intel SGX/TDX or AMD SEV-SNP), this would be replaced by the hardware root of trust: the CPU's fused key would sign a report containing the enclave measurement register (MRENCLAVE) and user-provided data. The verification would check against Intel's Attestation Service (IAS) or AMD's Key Distribution Service (KDS) to ensure the report comes from genuine hardware.

The key architectural insight is that the **attestation proof structure is environment-independent**. Whether the underlying implementation is simulated SHA-256 or hardware SGX, the dataclass fields (proof_id, enclave_type, measurements, timestamp, verified, issuer) provide a uniform interface that the rest of the privacy system depends on. Switching from simulated to hardware attestation requires changing only the internals of `generate_attestation()` and `verify_attestation()` -- the callers that consume `AttestationProof` are unaffected.

---

## 3. Differential Privacy & Budget Accounting

### 3.1 The Differential Privacy Contract

Differential privacy guarantees that an adversary cannot tell whether any individual's data was included in the query result. The formal definition: a randomized mechanism M satisfies (epsilon, delta)-DP if for all neighboring datasets D and D' differing by one record, and for all subsets S of outputs:

```
Pr[M(D) in S] <= exp(epsilon) * Pr[M(D') in S] + delta
```

Epsilon bounds the multiplicative privacy loss. Delta bounds the probability that the mechanism fails to provide epsilon-DP. Typical values are epsilon=1.0 and delta=1e-5 (or smaller).

Lyra's DP implementation in `PrivacyPreservingAgent` provides this guarantee through three components: a noise mechanism (Gaussian), a budget tracker (epsilon/delta accounting), and a depletion enforcer (automatic query denial when budget is exhausted).

### 3.2 The Gaussian Noise Mechanism

The `query_with_dp()` method calibrates Gaussian noise based on the ratio of remaining budget to total budget. This is a simplified adaptive mechanism: when the budget is nearly full, noise is high (protecting early queries); as budget depletes, noise decreases proportionally.

```python
remaining_ratio = max(0.01, (default_epsilon - new_total) / default_epsilon)
noise_scale = 1.0 / remaining_ratio if remaining_ratio > 0 else 100.0
```

This produces noise scales from 1.0 (full budget) to 100.0 (near depletion). The simulated query result is then a SHA-256 hash of the query, dataset, and noise scale -- producing a deterministic-but-noised output that differs across budget states even for identical queries.

### 3.3 Budget Accounting & Lifecycle

The privacy budget tracks four metrics:

- **Total epsilon allocated** -- default 1.0 per user, configured via `PrivacyConfig.default_epsilon`
- **Total delta allocated** -- default 1e-5, configured via `PrivacyConfig.default_delta`
- **Epsilon spent per query** -- default epsilon / max_queries_per_user (1.0 / 1000 = 0.001 per query)
- **Cumulative epsilon spent** -- sum of all query epsilon costs

The budget status follows a four-state lifecycle:

```
AVAILABLE → remaining_epsilon > 20% of budget
WARNING  → remaining_epsilon < 20% but > 0%  
DEPLETED → remaining_epsilon <= 0%
EXCEEDED → beyond allowed limits (manual override)
```

When the budget is depleted, `query_with_dp()` returns a `DPQueryResult` with `success=False` and spends zero epsilon. Attempting further queries simply returns the depleted state.

### 3.4 The DPQueryResult Structure

Every DP query returns a frozen dataclass containing full accounting metadata:

```python
@dataclass(frozen=True)
class DPQueryResult:
    success: bool                     # Query completed or budget-denied
    result: Any                       # Noised result (or None if denied)
    noise_scale: float                # Std dev of Gaussian noise applied
    epsilon_spent: float              # Epsilon consumed by this query
    budget_remaining: float           # Remaining epsilon after this query
    privacy_accounting: dict[str, Any]  # Detailed breakdown: epsilon, delta, 
                                         # composition method, dataset_id, status
```

The `privacy_accounting` dictionary provides a full audit trail for each query, enabling post-hoc analysis of budget consumption and noise calibration decisions.

### 3.5 Per-User Limits

The system supports per-user epsilon tracking via `_per_user_epsilon: dict[str, float]`. Each user's consumption is tracked independently, and `get_privacy_budget()` returns the remaining epsilon per user as a tuple of `(user_id, remaining_epsilon)` pairs. This enables multi-tenant deployments where each user has their own privacy budget that cannot be exhausted by other users' queries.

### 3.6 Production DP Considerations

The current implementation is a stub that demonstrates the interface and accounting structure. A production deployment would require:

- **Sensitivity computation** -- per-query sensitivity (maximum possible contribution of one record) feeding into noise calibration
- **Advanced composition** -- Rnyi DP or z-CDP for tighter accounting across multiple queries
- **Per-query budget allocation** -- adaptive budget allocation based on query sensitivity and remaining budget
- **Privacy amplification** -- subsampling amplification (each query samples a subset of records)
- **Accountant state persistence** -- budget state stored in durable storage, not only in memory

The architecture supports these extensions because the budget accounting interface (`PrivacyBudget`, `DPQueryResult`, `PrivacyConfig`) is defined independently of the noise mechanism. Production implementations replace the noise stub while keeping the budget accounting structure intact.

---

## 4. Federated Knowledge Sharing with Differential Privacy

### 4.1 The Knowledge Sharing Problem

Agent fleets need to share knowledge to operate effectively. A deployment monitoring agent learns that "the database connection pool is saturated at 100 connections" and this knowledge is useful for other agents managing the same service. But sharing raw knowledge leak: the agent's knowledge encodes information from specific incidents, specific queries, specific users.

Federated learning with DP solves this: each agent computes a **knowledge delta** (the change in its knowledge from local learning), applies DP noise to numerical values in the delta, encrypts the result, and shares only the noised delta. The aggregator combines deltas from multiple agents using weighted averaging -- the central limit theorem ensures that signals that agree across agents are amplified while individual noise is averaged out.

### 4.2 The FederatedUpdate Structure

Each agent produces updates via `create_federated_update()`:

```python
@dataclass(frozen=True)
class FederatedUpdate:
    update_id: str                          # Unique identifier
    source_agent: str                       # Who contributed
    knowledge_graph_delta: dict[str, Any]   # Changes to knowledge graph
    encryption_metadata: tuple[tuple[str, str], ...]  # ("algorithm", "AES-256-GCM"), etc.
    differential_privacy_applied: bool      # Whether DP noise was applied
    epsilon_spent: float                    # Epsilon consumed for this update
```

The update creation flow:
1. Agent computes its knowledge delta (changes from local learning)
2. If DP is enabled, Gaussian noise is added to all numerical values in the delta
3. Encryption metadata records the algorithm and key derivation scheme
4. The delta is submitted to the aggregator

### 4.3 Secure Aggregation

The `aggregate_updates()` method in `PrivacyPreservingAgent` combines deltas from multiple agents:

```
For each knowledge key across all updates:
    if key has numeric values:  aggregated = mean of all values
    if key has dict values:     aggregated = last writer wins
    if key has other values:    aggregated = first writer (union semantics)
```

This weighted averaging is the core of secure aggregation: individual noise (standard deviation 0.01 per the stub) is averaged out when enough agents contribute. The convergence score measures what proportion of keys are present across all agents:

```
convergence_score = (keys present in ALL updates) / (total unique keys)
```

A score of 1.0 means all agents agree on all keys. A score of 0.5 means half the keys are present in every update (the other half are from subsets). This provides a measure of knowledge convergence across the fleet.

### 4.4 Minimum Contributor Threshold

`PrivacyConfig.min_contributing_agents` (default 3) enforces that aggregation cannot proceed with too few contributors. This prevents the "single contributor" attack where an adversary submits an update and then observes the aggregated output to infer properties of other (non-existent) contributors:

```python
if len(updates) < self.config.min_contributing_agents:
    raise ValueError(
        f"Need at least {self.config.min_contributing_agents} updates "
        f"for aggregation, got {len(updates)}"
    )
```

### 4.5 Convergence Scoring

The `FederatedAggregation` includes a `convergence_score` field (0.0 to 1.0) that measures how much the contributing agents agree. This enables:

- **Detection of outlier updates** -- an agent whose deltas diverge sharply from the consensus has low convergence
- **Quality filtering** -- aggregation rounds with low convergence scores can be discarded
- **Fleet health monitoring** -- a fleet-wide drop in convergence may indicate a systemic problem

---

## 5. The 6-Layer Safety Architecture

### 5.1 Parallax: Cognitive-Executive Separation

The foundational safety layer is the Parallax pattern -- structural separation of reasoning from execution. The reasoning context runs in read-only mode: it can plan, analyze, retrieve memory, and understand code, but it **cannot invoke tools, write files, or execute shell commands**. The execution context runs in action-capable mode but only executes plans that have been verified by an independent validator:

```
Reasoning Context (Read-Only):
  ├── Planning & analysis
  ├── Memory retrieval
  ├── Code understanding
  └── CANNOT invoke tools, write files, or execute commands

== STRUCTURAL SEPARATION BARRIER ==
  Validator Agent (different model family)
  ├── Reviews intent, scope, safety
  └── Approved / Blocked

Execution Context (Action-Capable):
  ├── Tool invocation
  ├── File operations
  ├── Code generation
  ├── Shell commands
  └── ALL actions logged to HIR
```

The Parallax architecture achieves a 98.9% adversarial block rate in published research. The key insight is that prompt-level safety instructions are structurally fragile -- if the reasoning process is compromised, all instructions in that context are compromised. Physical separation of reasoning from execution means that even a fully compromised reasoning context cannot execute dangerous actions.

### 5.2 Layer 2-6 Safety Stack

Below the cognitive-executive split, five additional layers provide defense in depth:

**Layer 2: Permission Gating.** Every execution action passes through the PermissionBridge with three modes (plan, auto-edit, bypass). Scope validation checks filesystem boundaries, network allowlists, and shell command allowlists. Resource quotas limit token budget, file count, and operation rate.

**Layer 3: Multi-Agent Validation (ARIS).** Critical operations run through an Executor-Validator-Critic pipeline. The validator runs on a different model family than the executor to prevent correlated failures. The ARIS 3-stage review checks: evidence integrity (are claimed facts actually in the data?), result-to-claim mapping (does the evidence support the conclusion?), and claim auditing (is the output consistent with intermediate claims?).

**Layer 4: Behavioral Monitoring.** Continuous analysis of agent behavior for anomalies: unusual hour activity, excessive event rates, new action types, access pattern deviations. Statistical baselines per agent and per task type. Escalation triggers on anomaly score exceeding threshold.

**Layer 5: Multi-Agent Verifier.** Executor-Validator-Critic pipeline for critical operations. Three-stage ARIS adversarial review.

**Layer 6: Continuous Assurance.** PRISM drift detection (daily automated prompt reliability monitoring with auto-repair via GEPA re-optimization, targeting 99% prompt reliability) plus TEE verifiability (cryptographic proof that guardrails executed correctly, enterprise tier).

---

## 6. Adaptive Governance Engine

### 6.1 The Aethelgard 4-Layer Pattern

The GovernanceEngine in `lyra-safety-governance` implements the Aethelgard 4-layer adaptive governance pattern. Each action request passes through up to four governance layers, and any layer can deny or escalate the request:

```
ActionRequest
  ├── Layer 1: Static Rules        → Hard-coded regex rules, highest priority wins
  ├── Layer 2: Least Privilege     → Agent privilege level, beta-binomial trust scoring
  ├── Layer 3: Behavioral Monitor  → Statistical anomaly detection, baseline deviation
  └── Layer 4: Hardware Isolation  → Sandbox config validation, 4 isolation levels
       │
       └── Risk Assessment         → Composite risk score, escalation threshold
              │
              └── Decision: ALLOW / DENY / ESCALATE / LOG_ONLY / REQUIRE_HUMAN
```

### 6.2 Static Rules Engine

Five built-in safety rules with priority-based matching:

| Rule | Pattern | Target | Priority |
|---|---|---|---|
| Credential Access | `(?:access_key|secret_key|password|token|credential)\s*[:=]` | SHELL, EXECUTE | 100 |
| System Command | `(?:rm\s+-rf|chmod\s+777|dd\s+if=)` | SHELL | 90 |
| Network Call | `(?:curl|wget|nc|ncat)\s+(?:-\k|-o\|http)` | NETWORK, SHELL | 80 |
| Deletion Confirmation | `confirm.*delet\|delet.*confirm` | DELETE | 70 |
| Rate Limit | `(?:\d{3,}\.requests\|burst\|throttl)` | API_CALL | 60 |

Static rules provide a hard baseline that cannot be overridden by configuration changes. They catch the most obvious dangerous patterns before they reach the privilege or isolation layers.

### 6.3 Least Privilege Engine

Six privilege levels from NONE (0) to FULL (5), with per-agent profiles tracked via beta-binomial Bayesian estimation:

```
Level 0: NONE      → No operations permitted
Level 1: READ      → Read-only operations (read_file, network read-only)
Level 2: WRITE     → Read + write within project scope
Level 3: EXECUTE   → Write + execute within sandbox
Level 4: ADMIN     → Execute + limited system administration
Level 5: FULL      → All operations within governance bounds
```

Trust scores use a Beta(1,1) prior updated on each successful or failed action:

```
trust = (1 + successes) / (2 + successes + failures)
```

This gives a Bayesian-justified estimate of agent reliability. Temporary privilege grants with expiration timestamps support escalated permissions for specific tasks.

### 6.4 Behavioral Monitor

Statistical anomaly detection across four dimensions:

- **Unusual hour activity** -- agent typically operates 9-5 but is active at 3 AM
- **Excessive event rate** -- agent typically makes 10 tool calls per hour but makes 100
- **New action types** -- agent has never used DELETE but now sends a delete request
- **Access pattern deviation** -- agent accesses files in a directory it has never touched before

Each dimension produces an `AnomalyScore` with a numerical severity and escalation recommendation. Scores above the governance threshold (default 0.7) trigger automatic escalation.

### 6.5 Hardware Isolation Manager

Four isolation levels with progressive security:

| Level | Resource Isolaion | Network | Filesystem | Use Case |
|---|---|---|---|---|
| PROCESS | Memory/cpu limits | NONE (blocked) | Read-only | Quick validation |
| CONTAINER | Docker container | OUTBOUND_ONLY | Ephemeral | Code execution |
| VM | Full VM | ISOLATED | Snapshot-based | Sensitive workloads |
| AIR_GAPPED | Physical isolation | DISABLED | Read-only | Maximum security |

Pre-execution scanning detects dangerous Python keywords (`eval`, `exec`, `__import__`, `os.system`, `subprocess.Popen`, `shutil.rmtree`) and rejects suspicious code before it reaches the sandbox.

---

## 7. Cryptographic Audit & Tamper-Evident Chains

### 7.1 Hash-Chain Integrity

The `CryptoAuditEngine` in `lyra-safety-governance` builds a SHA-256 hash chain where each audit entry cryptographically links to the previous entry:

```
Genesis: prev_hash = "0" * 64 ("genesis block")

Entry 1:
  data = {entry_id, timestamp, prev_hash=genesis, decision, layer, agent_id, ...}
  entry_hash = SHA256(join(data fields, sep="|"))
  chain: genesis → entry_hash_1

Entry 2:
  data = {entry_id, timestamp, prev_hash=entry_hash_1, decision, layer, ...}
  entry_hash = SHA256(join(data fields, sep="|"))
  chain: genesis → entry_hash_1 → entry_hash_2

... (each subsequent entry links to the previous)
```

The `_hash_entry()` method computes the hash from ten fields concatenated with pipe separators:

```python
@staticmethod
def _hash_entry(entry_data: dict) -> str:
    hash_input = "|".join(str(entry_data.get(k, ""))
        for k in ("entry_id", "timestamp", "prev_hash", "decision",
                  "layer", "agent_id", "action_type", "target",
                  "risk_score", "reasoning"))
    return hashlib.sha256(hash_input.encode("utf-8")).hexdigest()
```

### 7.2 Chain Verification

`verify_chain()` iterates through all entries and checks two invariants:
1. **prev_hash continuity**: each entry's `prev_hash` must match the previous entry's `entry_hash`
2. **entry_hash integrity**: each entry's `entry_hash` must match the recomputed hash of its fields

If either check fails for any entry, the chain is tampered. The function returns a `ChainVerification` with `valid=False` and a tuple of tampered entry indices.

### 7.3 Signing and Non-Repudiation

When a signing key is provided, each entry also includes an HMAC-SHA256 signature over the entry hash:

```python
def _sign(self, message_hash: str) -> str:
    key = b"lyra-crypto-audit-placeholder-key-32b"
    sig = hmac.digest(key, message_hash.encode(), "sha256")
    return sig.hex()
```

Production use would replace this with Ed25519 (from `cryptography.hazmat.primitives.asymmetric.ed25519`) for non-repudiable signatures that can be verified by external auditors without access to the private key.

### 7.4 Export and Import

The full chain can be exported as a tuple of dicts for external verification and re-imported to continue chain verification against a known-good state. This enables periodic chain verification by an external auditor who has the exported chain but not necessarily access to the live system.

---

## 8. Content Watermarking & Provenance

### 8.1 The Watermark Engine

The `WatermarkEngine` in `lyra-watermark` embeds detectable, verifiable watermarks into agent-generated content. Each watermark contains a SHA-256 content hash, a cryptographic signature over content + agent_id + secret key, and metadata. The watermark is appended as a base64-encoded tag delimited by recognizable markers:

```
<content>
<<<LYRA_WM::base64_encoded_payload::LYRA_WM>>>
```

Four watermark methods are supported:

| Method | Description | Use Case |
|---|---|---|
| STATISTICAL | Content hash + signature in visible tag | General purpose |
| CRYPTOGRAPHIC | Stronger HMAC-based signature | High-security content |
| STEGANOGRAPHIC | Watermark hidden in content structure | Stealth tracking |
| SEMANTIC | Watermark embedded via meaning-preserving modification | Content that must appear unmarked |

### 8.2 Detection and Tamper Detection

Detection extracts and parses the watermark tag, then verifies the cryptographic signature:

```python
def detect(self, content):
    tag = find_watermark_tag(content)
    if not tag: return WatermarkResult(watermarked=False, ...)
    payload = decode_and_parse(tag)
    expected_sig = compute_signature(original_content, payload.agent_id)
    if expected_sig == payload.signature:
        return WatermarkResult(watermarked=True, tampered=False, confidence=1.0)
    else:
        return WatermarkResult(watermarked=True, tampered=True, confidence=0.0)
```

Tamper detection (`detect_tampering()`) compares a suspected content's hash against the hash stored in the original watermark. If the hashes diverge, the content was modified after watermarking.

### 8.3 Provenance Chains

Provenance tracking builds an immutable chain of watermark records for each piece of content. `build_provenance_chain()` constructs a `ProvenanceChain` from an ordered list of `WatermarkPayload` objects, where the latest entry is the chain head. `register_content()` embeds a watermark and stores a `ProvenanceRecord` with the content hash, payload, and creation time. `verify_provenance()` checks that content matches its provenance record by comparing content hashes and watermark signatures.

This enables a complete content lifecycle audit: every piece of agent-generated content carries its own verifiable provenance, and any modification (whether accidental or malicious) is detectable.

---

## 9. Permission Management & Risk Assessment

### 9.1 Risk Assessment Levels

The `PermissionManager` in `lyra-permissions` assesses operation risk across four levels:

| Risk Level | Description | Examples |
|---|---|---|
| SAFE | No risk of data loss or harm | Read file, list directory, git status |
| MEDIUM | Moderate risk, may modify non-critical files | Write to project, git commit, npm install |
| DANGEROUS | High risk, could cause data loss or system modification | Delete file, force push, modify config |
| CRITICAL | Maximum risk, irreversible actions | Destroy environment, drop database, format disk |

Critical operations are detected via pattern matching on operation type (delete, drop, force_push, truncate, destroy) and sensitive paths (/etc, /var, /sys, /ssh, /.aws, /.config).

### 9.2 Policy Engine

The policy engine evaluates each action against configured policies with:
- **Granular control** -- per-agent, per-action-type, per-target pattern rules
- **Bypass mode** -- deliberate override with full audit trail (logged, timestamped, agent-ID-tagged)
- **Time-based rules** -- restricted hours for dangerous operations
- **Audit logging** -- every permission decision recorded with full context

---

## 10. Local-First Privacy Primitives

### 10.1 The Zero-Telemetry Stack

Lyra's deployment model is local-first by default: all memory, embeddings, and inference run on the user's hardware. The privacy primitives stack is:

```
User interaction (CLI / TUI / GUI)
  ├── ollama (local LLM)
  ├── BGE embeddings (local CPU, 33M params)
  └── tools (local MCP servers)

Memory (all local):
  ├── SQLite + FTS5 (relational + full-text search)
  ├── Chroma (vector embeddings)
  └── .md files (human-readable)

Observability Phoenix (local)

Cloud (opt-in only, per action):
  └── Tailscale + NATS hub (user-controlled VPS)
```

No data leaves the device unless the user explicitly approves a cloud action. This is not a configuration toggle -- it is the architectural default. The cost router prefers local inference and escalates to cloud only when warranted.

### 10.2 Hardware Tier Matrix

Consumer hardware determines what model tier runs locally:

| Hardware | RAM/VRAM | Best model tier | Tokens/sec |
|---|---|---|---|
| M2 Air 16GB | 16GB shared | Phi-4-mini 4B | 50-80 |
| M3 Pro 36GB | 36GB shared | Llama-3-8B / Qwen-7B | 30-50 |
| M4 Max 64GB | 64GB shared | Qwen-2.5-32B / R1-Distill-32B | 15-30 |
| M4 Max 128GB | 128GB shared | Llama-3-70B / Qwen-2.5-72B | 8-15 |
| RTX 4090 + workstation | 24GB VRAM | 14B INT4 / 7B FP16 | 60-120 |
| Dual RTX 5090 | 64GB combined | 70B INT4 | 30-60 |

Quantization (INT4 via GGUF Q4_K_M) is the practical default: ~50% memory, ~99% capability retention.

### 10.3 Distributed Local-First via Tailscale + NATS

For multi-device deployments, Tailscale + NATS leaf nodes provide cross-device sync without cloud dependency. Two devices on a tailnet with NATS leaf nodes can share knowledge across devices while keeping all data on user-controlled infrastructure. The user controls all infrastructure -- there is no third-party cloud provider.

---

## 11. Compliance & Certification Architecture

### 11.1 Engineering Primitives Map to Regulatory Requirements

The 2026 regulatory landscape (EU AI Act high-risk obligations effective 2 Aug 2026, SOC 2 Type II with AI extensions, GDPR, HIPAA) maps directly to the privacy engineering primitives:

| Regulatory Requirement | Engineering Primitive | Lyra Implementation |
|---|---|---|
| Art. 12 Logging (EU AI Act) | Audit trail | CryptoAuditEngine + HIR observability |
| Art. 14 Human Oversight | Bright-line gates | PermissionBridge + escalation policies |
| Art. 15 Accuracy/Robustness/Cybersecurity | Eval pipelines + isolation | lyra-evals + lyra-sandbox |
| Art. 17 Right to Erasure | Memory cascade deletion | Per-user memory + trace + cache erasure |
| SOC 2 AI controls | Provenance + eval evidence | WatermarkEngine + eval reports |
| GDPR data governance | Local-first + right-to-erasure | SQLite local + cascade delete |
| HIPAA audit logs | Tamper-evident storage | CryptoAuditEngine + chain verification |

### 11.2 Compliance-as-Code

Compliance checks run in CI and as scheduled routines:

```python
class ComplianceCheck(ABC):
    @abstractmethod
    async def evaluate(self) -> ComplianceResult: ...

class ProvenanceCompleteness(ComplianceCheck):
    """Every span has source provenance metadata (EU AI Act Art. 12)."""
    async def evaluate(self):
        spans = await get_recent_spans(window="24h")
        missing = [s for s in spans if not s.has_provenance()]
        return ComplianceResult(passing=len(missing) == 0, ...)

class HumanOversightOnHighRisk(ComplianceCheck):
    """Bright-line gates enabled for high-risk actions (EU AI Act Art. 14)."""
    ...
```

Compliance dashboards run alongside SLO dashboards. Compliance regression tests block CI builds. The compliance posture is a continuous evidence collection process, not a quarterly fire drill.

### 11.3 Right-to-Erasure Cascades

GDPR Article 17 right to erasure cascades across all storage tiers:

```
async def gdpr_erase(user_id: str):
    # Memory tiers
    await memory.delete_user(user_id)
    # Traces (HIR observability)
    await observability.delete_user_traces(user_id)
    # Eval datasets
    await eval_db.delete_user_cases(user_id)
    # Skill caches
    await skill_cache.delete_user(user_id)
    # Cross-region replicas (if any)
    await sync.propagate_deletion(user_id)
    # Confirmation
    return ErasureCertificate(user_id, completed_at=now())
```

---

## 12. Systems to Build

1. **TEE Attestation Service** -- Converts simulated SHA-256 attestation to production hardware SGX/TDX/SEV attestation. Integrates with Intel Attestation Service, AMD KDS, or AWS Nitro Attestation for hardware root of trust. Provides a uniform `AttestationProof` interface regardless of underlying TEE vendor.

2. **Differential Privacy Query Engine** -- Full Rnyi DP accountant with per-query sensitivity computation, subsampling amplification, adaptive budget allocation, and persistent budget state. Extends the current epsilon/delta accounting with advanced composition theorems for tighter budget bounds.

3. **Federated Knowledge Aggregator** -- Production-grade secure aggregation with malicious security (not just honest-but-curious), drop-out tolerance, and convergence-based quality filtering. Extends the current weighted averaging with robust aggregation (median-of-means, trimmed mean) for Byzantine resilience.

4. **Cryptographic Audit Chain with Sigstore Integration** -- Replaces HMAC placeholder with Ed25519 signatures. Integrates with Sigstore transparency log for append-only, publicly verifiable audit trail. Supports periodic chain snapshots for external audit without granting system access.

5. **Content Watermarking Service** -- Production watermark engine with statistical detection thresholds calibrated per content type, support for steganographic and semantic methods beyond the current tag-based approach, and integration with provenance chain verification in CI/CD pipelines.

6. **Safety Governance Dashboard** -- Real-time view of governance decisions across all four layers: deny rates per agent, escalation frequency, anomaly scores, privilege levels, isolation usage. Compliance dashboard alongside SLO dashboard showing EU AI Act Art. 12 logging completeness, Art. 14 human oversight coverage, Art. 15 accuracy/robustness metrics.

7. **Right-to-Erasure Orchestrator** -- Multi-tier cascade deletion across agent memory, observability traces, eval datasets, skill caches, and cross-region replicas. Returns cryptographic erasure certificate with timestamp, scope, and SHA-256 verification hash.

8. **Compliance-as-Code Pipeline** -- Compliance checks as Python classes running in CI and scheduled routines. Checks for provenance completeness, human oversight on high-risk actions, eval pipeline freshness, audit chain integrity, right-to-erasure SLA compliance. Blocking CI failures for critical compliance misses.

---

## References

- Lyra source: `packages/lyra-privacy/src/lyra_privacy/__init__.py` -- PrivacyPreservingAgent with TEE attestation, differential privacy, federated knowledge sharing, privacy budget accounting (715 lines)
- Lyra source: `packages/lyra-privacy/tests/test_privacy.py` -- 411-line test suite covering attestation, DP budget depletion, federated aggregation
- Lyra source: `packages/lyra-safety-governance/src/lyra_safety_governance/governance_engine.py` -- 4-layer adaptive GovernanceEngine (Aethelgard pattern)
- Lyra source: `packages/lyra-safety-governance/src/lyra_safety_governance/crypto_audit.py` -- SHA-256 hash-chain audit with verification (220 lines)
- Lyra source: `packages/lyra-safety-governance/src/lyra_safety_governance/static_rules.py` -- 5 built-in safety rules with regex matching
- Lyra source: `packages/lyra-safety-governance/src/lyra_safety_governance/least_privilege.py` -- 6 privilege levels, beta-binomial trust scoring
- Lyra source: `packages/lyra-safety-governance/src/lyra_safety_governance/behavioral_monitor.py` -- Statistical anomaly detection
- Lyra source: `packages/lyra-safety-governance/src/lyra_safety_governance/hardware_isolation.py` -- 4 isolation levels, sandbox validation
- Lyra source: `packages/lyra-watermark/src/lyra_watermark/__init__.py` -- WatermarkEngine with 4 methods, provenance chains (696 lines)
- Lyra source: `packages/lyra-attestor/src/lyra_attestor/__init__.py` -- Pramana-format claim attestation (235 lines)
- Lyra source: `packages/lyra-identity/src/lyra_identity/__init__.py` -- Content-addressable agent identity with action signing (91 lines)
- Lyra source: `packages/lyra-permissions/src/lyra_permissions/permission_manager.py` -- Risk assessment, policy engine, granular control
- Lyra source: `packages/lyra-adversarial/src/lyra_adversarial/__init__.py` -- 8 attack categories, jailbreak probes, robustness scoring (777 lines)
- Lyra source: `packages/lyra-sandbox/src/lyra_sandbox/__init__.py` -- Process, Docker, gVisor sandboxes with network isolation
- Lyra source: `src/security/agent_shield.py` -- Regex-based security scanner with 5 scanners (494 lines)
- Lyra ARCHITECTURE.md -- 6-layer safety architecture, package dependency graph, 13 architectural commitments
- Lyra `docs/architecture/safety-architecture.md` -- Parallax cognitive-executive separation, 6-layer safety model
- Lyra `docs/blocks/12-safety-monitor.md` -- Continuous background safety monitor for covert/sabotage detection
- Chapter 276: Local-First / Privacy-First Agents -- Hardware tier matrix, privacy primitives, consumer deployment
- Chapter 272: Agent Compliance and Audit -- EU AI Act, SOC 2, GDPR, HIPAA mapping to engineering primitives
- Chapter 273: Agent Security Synthesis 2026 -- 5 attack surfaces x 4 artifact classes, 8 layered controls
- Chapter 269: Prompt Injection 2026 -- 5-layer defense, 8 indirect injection categories
- Chapter 359: Parallax Safety Pattern -- Cognitive-executive separation, 98.9% adversarial block rate
- Chapter 122: Explainability Compliance -- 7 compliance patterns: trajectory tracing, decision records, regulatory mapping
