# 373 — Agent Interpretability & Decision Transparency

## Why Agent Decisions Must Be Legible

An agent that produces correct answers through opaque reasoning is a ticking time bomb. When it eventually fails — and it will — the postmortem question is always the same: *why did it do that?* Without interpretability infrastructure, the answer is *we don't know*. The trace is gone. The context was compacted. The decision was made 3 hours and 47 turns ago.

Agent interpretability is fundamentally harder than model interpretability for three reasons:

1. **Multi-step trajectories**: An agent decision isn't one model call — it's a chain of 20-100 calls, each conditioned on the results of previous tool invocations. Attribution must span the full trajectory.

2. **Tool-mediated causality**: The agent's actions change the world state, which changes subsequent observations, which changes subsequent decisions. You can't understand the decision without understanding the tool interaction graph.

3. **Temporal distance**: The root cause of a bad decision might be a compaction event 40 turns earlier that dropped a critical constraint. The debugging surface spans the entire session.

This chapter deconstructs Lyra's interpretability architecture across 12+ packages: the core `InterpretabilityEngine` for decision tracing and feature attribution, the `lyra-counterfactual` abduction-action-prediction pipeline, the `lyra-verification` 4-layer guard system, the `lyra-reasoning` graph with evidence edges, and the `lyra-otel-tracer` distributed tracing infrastructure.

---

## 1. The Interpretability Stack

### 1.1 Seven Layers of Legibility

| Layer | Package(s) | Question Answered |
|---|---|---|
| Decision Tracing | lyra-interpretability | What did the agent decide and why? |
| Feature Attribution | lyra-interpretability | Which factors most influenced the decision? |
| Saliency Mapping | lyra-interpretability | Which parts of the input drove the output? |
| Counterfactual Reasoning | lyra-counterfactual, lyra-causal-graph | What would have changed the decision? |
| Claim Attestation | lyra-attestor, lyra-claim-verification | Can each factual claim be verified? |
| Verification Gates | lyra-verification (4 layers) | Does the output pass safety/correctness checks? |
| Distributed Tracing | lyra-otel-tracer, lyra-observability | What happened across the full agent fleet? |

Each layer answers a different stakeholder's question:
- **Engineer debugging a failure**: Decision tracing + feature attribution
- **Compliance auditor**: Claim attestation + verification gates
- **Product manager evaluating quality**: Counterfactual reasoning + saliency
- **SRE investigating an incident**: Distributed tracing

### 1.2 The Immutable Trace Principle

Every interpretability artifact is a frozen dataclass. Once recorded, a `DecisionTrace` cannot be modified. This is not a performance optimization — it's an **auditability guarantee**. If a trace says the agent considered alternatives A, B, and C at timestamp T, that record is immutable. Post-hoc analysis can't be accused of tampering.

```python
@dataclass(frozen=True)
class DecisionTrace:
    decision_id: str
    agent_id: str
    timestamp: float
    input_summary: str
    reasoning_steps: list[str]           # chain-of-thought breakdown
    key_factors: list[str]               # what drove the decision
    confidence: float
    alternatives_considered: list[str]   # what was rejected and why
```

---

## 2. Decision Tracing & Feature Attribution

### 2.1 The InterpretabilityEngine

`InterpretabilityEngine` in `lyra-interpretability` is the central recording and querying system:

```python
class InterpretabilityEngine:
    def trace_decision(self, agent_id, input_text, reasoning, 
                       decision, confidence, alternatives) -> DecisionTrace
    def attribute_features(self, decision_text, method) -> list[FeatureAttribution]
    def generate_counterfactual(self, trace, changed_factor, new_value) -> CounterfactualExplanation
    def compute_saliency(self, text, method) -> SaliencyMap
    def generate_report(self, agent_id) -> InterpretabilityReport
    def explain_decision(self, agent_id, decision_id) -> str
```

### 2.2 Feature Attribution via Keyword-Density Scoring

The current attribution method uses domain-keyword density with position weighting:

```python
DOMAIN_KEYWORDS = [
    "safety", "security", "performance", "accuracy", "speed",
    "cost", "latency", "reliability", "scalability", "quality",
    "efficiency", "robustness", "usability", "privacy", "compliance",
    "maintainability", "availability", "throughput", "fidelity", "coverage"
]

def _score_keyword_density(text: str, keyword: str) -> float:
    positions = [i for i, word in enumerate(text.split()) 
                 if keyword.lower() in word.lower()]
    if not positions:
        return 0.0
    count = len(positions)
    avg_position_ratio = (sum(positions) / len(positions)) / len(text.split())
    return count * (1.0 - 0.1 * avg_position_ratio)
```

The position weighting reflects a key insight: **factors mentioned earlier in the reasoning chain carry more weight**. An agent that says "The primary concern is safety, and secondarily performance..." is signaling that safety dominates. The position-weighted score captures this implicit prioritization.

The result is a ranked list of `FeatureAttribution` objects:

```python
@dataclass(frozen=True)
class FeatureAttribution:
    feature: str           # the domain keyword
    score: float           # density × position weight
    method: AttributionMethod
    rank: int              # 1 = most influential
    evidence: str          # excerpt from reasoning that supports this
```

### 2.3 Attribution Methods (Pluggable)

The engine supports 6 attribution methods via the `AttributionMethod` enum, though the current implementation is keyword-heuristic:

| Method | Approach | Current Status |
|---|---|---|
| GRADIENT | Backpropagate output → input | Placeholder (requires model internals) |
| INTEGRATED_GRADIENTS | Path-integrated gradients | Placeholder |
| SHAPLEY | Marginal contribution of each feature | Placeholder |
| LIME | Local linear surrogate model | Placeholder |
| ATTENTION | Attention weight aggregation | Placeholder |
| OCCLUSION | Remove features, measure impact | Feasible with current architecture |

The keyword-density method is the practical starting point — it works without model internals, runs in microseconds, and produces interpretable results. The other methods are architecture-ready extension points for when model-level access is available.

---

## 3. Saliency Mapping

### 3.1 Token-Level Importance

`compute_saliency()` produces token-level importance scores using a TF-IDF-like heuristic:

```python
@dataclass(frozen=True)
class SaliencyMap:
    target_text: str
    tokens: list[str]
    scores: list[float]        # one per token, normalized [0, 1]
    method: AttributionMethod
    normalized: bool
```

The algorithm:
1. Tokenize the input text
2. For each token, compute TF (frequency in this text) × IDF boost (if domain keyword, 1.5×; otherwise 1.0)
3. Normalize scores to [0, 1] range
4. Return the ordered (token, score) mapping

The domain keyword boost (+0.5) reflects the prior that domain-relevant terms are more likely to be decision-driving. This is a heuristic shortcut — a proper saliency method would use gradient-based attribution — but it provides immediate, zero-latency insight.

### 3.2 Spectral Decomposition (Advanced)

`AttributionEigenvalues` in `lyra-verification/models.py` provides a more sophisticated approach:

```python
@dataclass(frozen=True)
class AttributionEigenvalues:
    eigenvalues: list[float]         # spectrum of attention head importance
    spectral_gap: float              # λ₁ - λ₂ (larger gap = more focused attention)
    effective_rank: int              # number of significantly contributing heads
```

By decomposing the attention matrix and analyzing its eigenvalue spectrum, the system can detect when the model is "focusing" (high spectral gap, low effective rank) vs. "diffusing" (low spectral gap, high effective rank). Diffusion during a critical decision is a warning signal — the model isn't attending strongly to anything in particular.

---

## 4. Counterfactual Reasoning

### 4.1 The Abduction-Action-Prediction Pipeline

`lyra-counterfactual` implements Pearl's three-step counterfactual framework:

```
Step 1: ABDUCTION — Given the observed outcome, infer the most likely latent state
Step 2: ACTION — Modify the causal model to reflect the counterfactual intervention
Step 3: PREDICTION — Compute what would have happened under the modified model
```

```python
class CounterfactualEngine:
    def compute_counterfactual(self, scm, evidence, intervention) -> CounterfactualResult:
        # Step 1: Abduction
        latent_state = self.abduction_engine.infer_latents(scm, evidence)
        
        # Step 2: Action (do-operator)
        modified_scm = scm.intervene(intervention)
        
        # Step 3: Prediction
        outcome = self.prediction_engine.predict(modified_scm, latent_state)
        
        return CounterfactualResult(
            original_outcome=evidence["outcome"],
            counterfactual_outcome=outcome,
            intervention=intervention,
            confidence=self._estimate_confidence(latent_state, modified_scm)
        )
```

### 4.2 Abduction Strategies

`AbductionEngine` supports 5 strategies for inferring latent states:

| Strategy | Algorithm | Use Case |
|---|---|---|
| INVERSION | Invert structural equations | Deterministic SCMs |
| MCMC | Markov Chain Monte Carlo sampling | Probabilistic SCMs with complex posteriors |
| OPTIMIZATION | MAP estimation via gradient descent | High-dimensional latent spaces |
| REJECTION | Rejection sampling | Simple distributions, low dimensions |
| VARIATIONAL | Variational inference with learned approximator | Large-scale, amortized inference |

### 4.3 Uncertainty Quantification

`PredictionEngine` quantifies uncertainty in counterfactual outcomes:

```python
@dataclass(frozen=True)
class UncertaintyMetrics:
    entropy: float                     # predictive entropy
    quantile_range: tuple[float, float] # 5th-95th percentile range
    distribution_shape: str            # "unimodal", "bimodal", "uniform", "heavy_tailed"
```

Distribution shape detection is particularly valuable: a bimodal counterfactual distribution means the outcome hinges on a binary latent variable — find that variable and you've found the decision pivot point.

---

## 5. Causal Attribution & Root Cause Analysis

### 5.1 Causal Graph Construction

`lyra-causal-graph` builds causal graphs from observational data using two algorithms:

**PC Algorithm** (constraint-based):
```
Phase 1 — Skeleton Discovery:
    Start with fully connected undirected graph
    For each pair (X, Y):
        If X ⊥ Y | Z for some conditioning set Z:
            Remove edge X-Y
    Progressively increase conditioning set size

Phase 2 — Edge Orientation:
    For each unshielded triple X-Z-Y:
        If Z was NOT in the separating set for (X, Y):
            Orient as X → Z ← Y (collider)
    Apply Meek's orientation rules (R1-R4) for propagation
```

**FCI Algorithm**: Extends PC to handle latent confounders. Produces a Partial Ancestral Graph (PAG) with additional edge types (o→, o-o, ↔) that encode uncertainty about latent variables.

### 5.2 Root Cause Analysis

`RootCauseAnalyzer` traces causal chains backward from an observed anomaly:

```python
@dataclass(frozen=True)
class RootCause:
    node: str
    attribution_score: float           # Shapley-inspired marginal contribution
    causal_path: list[str]             # chain of causation: root → ... → anomaly
    path_strength: float               # ∏ of edge strengths along path × length_penalty
    evidence: dict[str, float]         # statistical evidence for each link
```

The algorithm:
1. Identify anomalous nodes (z-score > 3.0)
2. For each anomalous node, traverse incoming edges backward
3. Score each path: `path_strength = ∏(edge_strengths) × (0.9 ^ path_length)`
4. Attribute anomaly magnitude to root causes via Shapley-inspired decomposition
5. Rank root causes by attribution score

The length penalty (0.9 per hop) encodes the prior that longer causal chains are less certain — each hop compounds model uncertainty.

### 5.3 LI-CTE: Late-Interaction Conditional Transfer Entropy

For time-series causal analysis, the system computes LI-CTE (Late-Interaction Conditional Transfer Entropy):

```
CTE(X → Y | Z) = I(X_past ; Y_present | Y_past, Z)
```

This measures whether X's history provides information about Y's present state, beyond what Y's own history and Z already tell us. A non-zero CTE implies a directed causal influence. The "late-interaction" variant computes this efficiently by factorizing the mutual information computation.

---

## 6. The 4-Layer Verification Architecture

### 6.1 Layer 1: Inline Guards (<200ms)

`lyra-verification/inline_guards.py` runs deterministic, sub-200ms checks on every agent output:

| Guard | Detection | Action on Violation |
|---|---|---|
| PII Scanner | Regex + NER for SSN, CC, phone, email, address | Redact before output |
| Toxicity Filter | Toxicity classifier score > 0.7 | Block output, log warning |
| NLI Entailment | Output contradicts known facts (NLI score) | Flag for review |
| Token Entropy | Unusually high entropy distribution | Flag for review |

These are cheap enough to run inline without perceptible latency. They catch the obvious failures before they reach the user.

### 6.2 Layer 2: Hallucination Detection (HaMI)

`lyra-verification/hallucination.py` implements the HaMI (Hallucination Mitigation Interface) protocol:

1. **Entity Grounding**: Every named entity in the output is checked against a knowledge base. Ungrounded entities are flagged.
2. **Claim Extraction**: The output is decomposed into atomic claims.
3. **Claim Verification**: Each claim is checked against source documents using NLI (Natural Language Inference).
4. **Citation Audit**: Claims that reference sources are checked for faithful representation.

```python
@dataclass(frozen=True)
class HallucinationSignal:
    entity_grounding: EntityGrounding
    nli_scores: dict[str, float]         # claim → entailment score
    unsupported_claims: list[str]
    fabricated_citations: list[str]
```

### 6.3 Layer 3: LLM-as-Judge with Debiasing

`lyra-verification/judge.py` uses an LLM judge for holistic quality evaluation with debiasing:

**Debiasing techniques:**
1. **Position bias**: Randomize the order of options being judged
2. **Length bias**: Normalize scores by output length
3. **Self-enhancement bias**: Use a different model family for judging than for generation
4. **Verbosity bias**: Include a "conciseness" dimension in the rubric

```python
@dataclass(frozen=True)
class JudgeEvaluation:
    scores: dict[str, float]             # dimension → score
    debiasing_applied: list[str]
    confidence: float                    # judge's self-reported confidence
    calibration_history: list[float]     # past accuracy of this judge configuration
```

### 6.4 Layer 4: Behavioral Fingerprint Regression

`lyra-verification/regression.py` maintains a `BehavioralFingerprint` — a vector of behavioral metrics tracked across versions:

```python
@dataclass(frozen=True)
class BehavioralFingerprint:
    dimensions: dict[str, float]    # e.g., verbosity, helpfulness, creativity, caution
    baseline: dict[str, float]      # established normal range
    drift_vector: dict[str, float]  # current - baseline per dimension

@dataclass(frozen=True)
class RegressionVerdict:
    is_regression: bool
    regressed_dimensions: list[str]
    severity: float                 # magnitude of drift
    recommended_action: str         # "block", "warn", "log", "none"
```

This catches silent regressions — the agent didn't violate any rule, but its behavior shifted in ways that correlate with downstream quality issues.

### 6.5 Continuous Drift Monitoring

`lyra-verification/monitoring.py` runs the behavioral fingerprint comparison on a sliding window, alerting when any dimension drifts beyond its established baseline by more than the configured threshold.

---

## 7. Claim Attestation & Verification DAGs

### 7.1 Pramana-Format Claims

`lyra-attestor` implements the Pramana (Sanskrit: "source of valid knowledge") claim format:

```python
@dataclass(frozen=True)
class MeasurementClaim:
    """A claim derived from a measurement/tool output."""
    claim_id: str
    value: Any
    source_tool: str
    source_invocation_id: str
    timestamp: float
    
@dataclass(frozen=True)
class InferenceClaim:
    """A claim derived via reasoning from other claims."""
    claim_id: str
    conclusion: str
    premises: list[str]          # IDs of supporting claims
    inference_rule: str          # deduction, induction, abduction
    confidence: float
```

Four claim types form a complete evidence taxonomy:
- **MeasurementClaim**: Direct observation from a tool
- **InferenceClaim**: Logical conclusion from other claims
- **AnalogyClaim**: Conclusion drawn by analogy to a known case
- **CitationClaim**: Assertion backed by an external source

### 7.2 The Attestation Graph

`AttestationGraph` (`lyra-claim-verification`) builds a DAG of claims:

```
MeasurementClaims → InferenceClaims → HigherLevelClaims → FinalClaim
       ↓                   ↓                    ↓
   (verified)          (verified)          (verified)
```

Each claim must be traceable back to MeasurementClaims (direct observations) through a chain of valid inference steps. Claims that can't be traced to a measurement are flagged as unverifiable.

Recursive verification traverses the DAG bottom-up: verify all MeasurementClaims (check tool outputs), then verify InferenceClaims whose premises are verified, and so on upward.

---

## 8. Reasoning Graphs with Evidence Edges

### 8.1 Structured Reasoning Traces

`lyra-reasoning/reasoning_graph.py` models multi-hop reasoning as a graph:

```python
@dataclass(frozen=True)
class EvidenceNode:
    node_id: str
    content: str              # the claim or intermediate conclusion
    node_type: str            # "observation", "inference", "assumption", "conclusion"
    confidence: float
    sources: list[str]        # references to tool outputs or external docs

@dataclass(frozen=True)
class ReasoningEdge:
    source_id: str
    target_id: str
    edge_type: str            # "supports", "contradicts", "elaborates", "assumes"
    strength: float           # 0.0 – 1.0
```

### 8.2 Graph Operations

| Operation | Description |
|---|---|
| **Support chain extraction** | Find all evidence paths from conclusions back to observations |
| **Contradiction detection** | Find nodes connected by "contradicts" edges |
| **Confidence propagation** | Belief propagation from evidence nodes to conclusion nodes |
| **Pattern mining** | Identify recurring reasoning subgraphs across tasks |
| **Graph merging** | Combine reasoning graphs from parallel agents for consensus |

### 8.3 The ReasoningBank

Reasoning graphs that prove reliable (10+ reuses, 90%+ success rate) are promoted to the `ReasoningBank` — a persistent library of proven reasoning patterns. New tasks retrieve relevant patterns as scaffolding, reducing the search space for novel reasoning.

---

## 9. Observability & Distributed Tracing

### 9.1 OpenTelemetry Integration

`lyra-otel-tracer` instruments the full agent lifecycle with OpenTelemetry spans:

```python
class SpanManager:
    def start_agent_span(self, agent_id, task_id) -> AgentSpan
    def start_tool_span(self, tool_name, parent_span) -> Span
    def start_llm_span(self, model_name, token_count, parent_span) -> Span
    def record_decision(self, span, decision_trace: DecisionTrace)
```

Each span captures:
- **AgentSpan**: agent_id, task_id, session_id, start/end timestamps
- **ToolSpan**: tool_name, arguments (sanitized), result summary, latency
- **LLMSpan**: model_name, provider, token_count, cost, latency, prompt_hash

### 9.2 Specialized Detectors

The OTEL tracer includes specialized inline detectors:

- **CostAttributor**: Attributes LLM cost to specific agents, tasks, and users
- **DriftIntegrator**: Feeds behavioral metrics from Layer 4 verification into tracing
- **HallucinationDetector**: Integrates Layer 2 signals into spans for cross-referencing
- **LatencyMonitor**: Tracks P50/P95/P99 latency per operation type
- **TokenTracker**: Real-time token consumption with budget alerting

### 9.3 The Token Observatory

`src/monitoring/token_observatory.py` classifies token usage into 13 activity categories:

| Category | Example |
|---|---|
| REASONING | Chain-of-thought, planning |
| CODE_GENERATION | Writing implementation |
| CODE_REVIEW | Analyzing diffs |
| TOOL_OUTPUT_PROCESSING | Reading tool results |
| ERROR_RECOVERY | Handling and retrying failures |
| CONTEXT_MANAGEMENT | Compaction, memory operations |
| ... | (7 more categories) |

The `WasteAnalyzer` detects wasteful token patterns: repeated reasoning, redundant tool calls, excessive verbosity in simple answers. These feed into the context optimization feedback loop (Chapter 371).

---

## 10. Knowing-Doing Gap Detection

### 10.1 The Gap

`lyra-integrity` detects the **knowing-doing gap**: when the agent's stated understanding contradicts its actions.

```python
@dataclass(frozen=True)
class KnowingDoingGap:
    stated_knowledge: str          # what the agent said it knows
    actual_action: str             # what the agent actually did
    contradiction_type: str        # "ignored_constraint", "violated_rule", "bypassed_safety"
    severity: float
    evidence: list[str]            # excerpts showing the contradiction
```

Example: The agent states "I must never hardcode credentials" in its reasoning, then generates code containing `API_KEY = "sk-abc123"`. The `KnowingDoingDetector` flags this as a CRITICAL gap.

### 10.2 Adversarial Quality Gate

`AdversarialQualityGate` runs a final adversarial check: a separate agent instance (with different model family) reviews the output and tries to find problems. This is the "red team as quality assurance" pattern — adversarial review catches issues that structural verification misses.

---

## 11. Interpretability Report Generation

### 11.1 The Aggregated Report

`InterpretabilityEngine.generate_report()` produces a comprehensive interpretability report:

```python
@dataclass(frozen=True)
class InterpretabilityReport:
    agent_id: str
    timestamp: float
    decision_traces: list[DecisionTrace]
    top_attributions: list[FeatureAttribution]
    counterfactuals: list[CounterfactualExplanation]
    overall_transparency_score: float   # ratio of traces with ≥1 attribution
```

The `overall_transparency_score` is a single number that captures interpretability health: what fraction of decisions have at least one attributed feature? A score below 0.5 means more than half the agent's decisions are uninterpretable — an architectural red flag.

### 11.2 Natural Language Explanation

`explain_decision(agent_id, decision_id)` produces human-readable text:

```
Decision: Use PostgreSQL with read replicas instead of single-instance MongoDB
Confidence: 0.87
Reasoning chain:
  1. Requirement analysis identified "high read throughput" as primary constraint
  2. Evaluated MongoDB (good write perf, weak read scaling for complex queries)
  3. Evaluated PostgreSQL (mature read replicas, strong consistency guarantees)
  4. Team expertise weighted toward SQL (3 of 4 engineers)
  5. Selected PostgreSQL with 3 read replicas

Key factors:
  - Read throughput requirements (score: 0.92)
  - Team expertise alignment (score: 0.78)
  - Consistency requirements (score: 0.71)

Alternatives considered:
  - MongoDB: rejected due to read scaling limitations
  - CockroachDB: rejected due to operational complexity
  - Single PostgreSQL: rejected due to throughput ceiling

Counterfactual: If team expertise were NoSQL-dominant, 
  MongoDB would have scored 0.84 vs PostgreSQL 0.82, 
  likely changing the decision (confidence delta: -0.15)
```

---

## 12. Systems to Build

1. **Gradient-Based Attribution Pipeline**: Integrate with model inference to extract actual gradients/attention weights for SHAPLEY, INTEGRATED_GRADIENTS, and ATTENTION attribution methods. Replace keyword-density heuristic with model-grounded attribution.

2. **Interpretability Dashboard**: Real-time visualization of decision traces, attribution scores, counterfactuals, and transparency metrics. Drill-down from fleet-level → agent-level → decision-level → token-level.

3. **Automated Postmortem Generator**: Given a failed agent run + HIR event stream, automatically generate a postmortem identifying the root cause decision, the factors that drove it, and the counterfactual that would have prevented the failure.

4. **Interpretability Regression Testing**: Run the same task through agent v1.0 and v1.1. Compare decision traces. Flag decisions that changed without attributable reason. This catches silent behavioral drift before users notice.

5. **Causal Intervention Recommender**: Given a recurring failure pattern, automatically propose causal interventions: "If we add a constraint check after tool X, the root cause path is severed. Expected failure reduction: 73%."

6. **Transparency Score SLO**: Set an SLO on `overall_transparency_score` (e.g., ≥ 0.80). If it drops below threshold, block deployment and investigate which decision types lost interpretability.

7. **Cross-Model Interpretability Comparison**: Run the same task through Claude, GPT, and Gemini. Compare decision traces, attribution patterns, and counterfactuals. Surface model-specific blind spots.

8. **User-Facing Explanation API**: Expose `explain_decision()` as a user-facing endpoint. When an agent makes a recommendation, the user can click "Why?" and get the full reasoning chain, key factors, and counterfactuals.

---

## References

- `lyra-interpretability/src/lyra_interpretability/__init__.py` — 676-line core engine
- `lyra-counterfactual/src/lyra_counterfactual/` — counterfactual, abduction, action_prediction, prediction
- `lyra-causal-graph/src/lyra_causal_graph/` — causal_graph, scm, intervention, counterfactual, root_cause
- `lyra-verification/src/lyra_verification/` — models, inline_guards, hallucination, judge, regression, monitoring
- `lyra-attestor/src/lyra_attestor/__init__.py` — Pramana-format claim attestation
- `lyra-claim-verification/src/lyra_claim_verification/__init__.py` — AttestationGraph, ClaimDAG
- `lyra-reasoning/src/lyra_reasoning/reasoning_graph.py` — EvidenceNode, ReasoningEdge, ReasoningGraph
- `lyra-otel-tracer/src/lyra_otel_tracer/` — agent_spans, cost_attributor, drift_integrator, hallucination_detector, token_tracker
- `lyra-integrity/src/lyra_integrity/__init__.py` — KnowingDoingDetector, AdversarialQualityGate
- `src/monitoring/token_observatory.py` — TokenObservatory, ActivityClassifier, WasteAnalyzer
- `docs/122-explainability-compliance.md` — Explainability patterns for agents
- Companion chapters: 365 (Reasoning Architecture), 366 (HIR), 367 (Beliefs), 369 (Causal Reasoning), 371 (Context Optimization)
