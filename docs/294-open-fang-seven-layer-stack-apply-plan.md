# 294 -- Open-Fang: Architecture of the Most-Mature In-Tree Research Agent (v8 Reference)

**Anchors.** Open-Fang -- autonomous AI research agent specialized for AI / Agent / Harness Engineering literature, the most-mature in-tree project as of v8 (May 2026) ([projects/open-fang](../projects/open-fang/)). As of v8: 612 tests green, DAG Teams orchestration, 3-tier progressive-disclosure memory, SQLite+FTS5 KB with weighted citation graph + multi-hop synthesis, hardened 5-tier verifier, 9-specialist research cohort, 7-tool MCP server, agentskills.io-compliant skills, claude-mem tool-name parity, Atropos-compatible trajectory export, HAFC-lite primitive-level failure attribution, ReBalance confidence-steered halt, multica runtime adapter.

**One-line definition.** Open-Fang is the **reference implementation** for the in-tree ecosystem -- the project that took its production discipline seriously from v1 and reached v8 ahead of the field. Its architecture demonstrates that many seven-layer-stack primitives are implementable without `harness_core/` (it ships its own Permission Bridge, its own Daemon, its own 5-tier verifier, its own DAG Teams orchestrator, its own memory stack), and the purpose of this document is to extract the architectural patterns from Open-Fang that should inform `harness_core/` reference implementations and guide other projects. The task is **harmonization** with the shared library, not rebuilding -- Open-Fang's implementations are reference-grade and should be promoted, not replaced.

---

## 1. Core Architecture (What Open-Fang Got Right)

### 1.1 DAG Teams Orchestration (Phase-1 LLM Planner + Phase-2 Deterministic Scheduler)

Open-Fang's multi-specialist research cohort is orchestrated through a two-phase DAG Teams pattern that predates and independently validates the MAST recommendation for structured channels:

```
[Research Question]
        │
        ▼
[Phase 1: LLM Planner]  ← plans a DAG of specialist tasks
        │                  {nodes: [task1, task2, ...], edges: [dep1→task3, dep2→task3, ...]}
        │
        ▼
[Phase 2: Deterministic Scheduler]  ← executes the DAG
        │
        ├── [Specialist 1: Literature Retriever]  ← runs when no dependencies pending
        ├── [Specialist 2: Paper Parser]          ← runs when retriever produces papers
        ├── [Specialist 3: Citation Graph Walker] ← runs when parser produces citations
        ├── [Specialist 4: Evidence Extractor]    ← runs when graph walker produces paths
        ├── [Specialist 5: Claim Synthesizer]     ← runs when evidence is extracted
        ├── [Specialist 6: Verifier (5-tier)]     ← runs when claims are synthesized
        ├── [Specialist 7: Contradiction Detector] ← runs when verifier produces findings
        ├── [Specialist 8: Report Writer]         ← runs when all verification passes
        └── [Specialist 9: Quality Reviewer]      ← runs before final output
        │
        ▼
[ReBalance Confidence-Steered Halt]  ← terminates when confidence threshold met
```

**Architectural insight:** The separation of planning (Phase 1, LLM-driven) from execution (Phase 2, deterministic DAG scheduler) is the ReWOO paradigm applied to multi-agent research. The LLM plans once; the scheduler executes without further LLM intervention. This eliminates the coordination overhead of ReAct-style multi-agent systems where every agent step requires an LLM call. The research from [17-rewoo](17-rewoo.md) validates this pattern: ReWOO achieves comparable or better accuracy with 5x fewer tokens than ReAct for multi-step tasks.

### 1.2 5-Tier Verifier (The Strongest In-Tree Verification)

Open-Fang's 5-tier verifier is the most comprehensive verification system in the in-tree ecosystem and should be promoted as the reference implementation in `harness_core/operations/evaluation/multi_tier_verifier.py`:

```
[Claim to Verify]
        │
        ▼
[Tier 1: Lexical]  ← rule-based checks
        │            - Spelling, grammar, formatting consistency
        │            - Citation format compliance
        │            - Numeric value sanity (no $0 for everything, no negative counts)
        │            Deterministic, zero-cost, catches ~15% of errors
        │
        ▼
[Tier 2: Mutation]  ← perturb inputs, observe output stability
        │            - Reorder evidence → does claim change?
        │            - Remove one source → does claim remain supported?
        │            - Add noise to numeric values → does interpretation change?
        │            Catches overfitting to specific evidence ordering, ~10% of errors
        │
        ▼
[Tier 3: LLM-Judge]  ← single-model evaluation
        │              - Does the evidence support the claim?
        │              - Is the reasoning chain coherent?
        │              - Are there logical gaps?
        │              Catches most semantic errors, ~40% of errors, but model-biased
        │
        ▼
[Tier 4: Executable]  ← code-based verification
        │               - If claim is "the algorithm achieves X% accuracy," run the code
        │               - If claim is numeric, recompute from raw data
        │               - If claim cites a paper, verify the paper actually says this
        │               Deterministic for executable claims, catches ~20% of errors
        │
        ▼
[Tier 4.5: Symbolic Claim-Number]  ← specialized numeric claim verifier
        │                           - Extracts all numeric claims from text
        │                           - Cross-references with source data
        │                           - Flags discrepancies > 1% relative error
        │                           Catches numeric hallucination, ~5% of errors
        │
        ▼
[Tier 5: Cross-Channel]  ← multi-model ensemble verification
                          - 3+ model families independently evaluate the claim
                          - Unanimous PASS → claim accepted
                          - Majority FLAG → claim annotated with caveats
                          - Majority REJECT → claim rejected
                          Catches model-specific blind spots, ~10% of errors
```

The tiered architecture optimizes for cost and reliability: cheap, deterministic tiers run first and catch the easiest errors; expensive LLM tiers run later on claims that pass the early tiers; the most expensive cross-channel tier runs only on high-stakes claims. This tiered architecture is a design pattern that should be adopted by all verifier implementations in the ecosystem.

### 1.3 HAFC-lite Primitive-Level Failure Attribution

HAFC-lite (v6.0) performs failure attribution at the primitive level rather than the task level. When a research run fails, HAFC-lite classifies the failure not as "the research agent failed" but as which specific primitive failed:

```
[Failed Research Run]
        │
        ▼
[HAFC-lite Analysis]
        │
        ├── [Primitive 1: Retrieval]  ← did retrieval fail to find relevant papers?
        ├── [Primitive 2: Parsing]    ← did paper parsing extract incorrect information?
        ├── [Primitive 3: Reasoning]  ← did the reasoning chain contain a logical error?
        ├── [Primitive 4: Synthesis]  ← did synthesis combine evidence incorrectly?
        ├── [Primitive 5: Verification] ← did the verifier miss an error?
        └── [Primitive 6: Writing]    ← did the report contain factual errors?
        │
        ▼
[Attribution Report]  ← which primitive(s) failed → what to fix → how to prevent recurrence
```

This maps directly to MAST failure-mode classification (cluster-1: capability, cluster-2: coordination, cluster-3: environment) and should inform the `harness_core/operations/sre/failure_attribution.py` reference implementation.

### 1.4 3-Tier Progressive-Disclosure Memory

Open-Fang's memory architecture demonstrates the progressive-disclosure pattern:

```
[Memory Query]
        │
        ▼
[Tier 1: SQLite+FTS5]  ← fast keyword/structured search
        │                 Full-text search over titles, authors, abstracts, tags
        │                 Response time: < 10ms
        │
        ▼ (if Tier 1 results insufficient)
[Tier 2: Chroma Vector DB]  ← semantic similarity search
        │                       Embedding-based retrieval over full-text
        │                       Response time: < 200ms
        │
        ▼ (if Tier 2 results insufficient)
[Tier 3: Full Context Retrieval]  ← load full documents for LLM processing
                                     Most expensive; only invoked when cheaper tiers fail
                                     Response time: < 2s
```

The progressive disclosure pattern minimizes cost: 80% of memory queries are satisfied by Tier 1 (fast, cheap); 15% require Tier 2; only 5% require Tier 3 (slow, expensive). This pattern should inform `harness_core/memory/` implementations.

---

## 2. Harmonization Strategy

Open-Fang already implements most seven-layer-stack primitives independently. The task is to **harmonize** with `harness_core/` without rebuilding:

### 2.1 Patterns to Promote to `harness_core/`

| Open-Fang Pattern | Target `harness_core/` Module | Rationale |
|-------------------|-------------------------------|-----------|
| 5-Tier Verifier | `operations/evaluation/multi_tier_verifier.py` | Most comprehensive in-tree verification |
| HAFC-lite | `operations/sre/failure_attribution.py` | Primitive-level failure attribution |
| DAG Teams (Phase 1+2) | `syndicate/` orchestration patterns | ReWOO applied to multi-agent research |
| 9-Specialist Cohort | `syndicate/` team formation | Domain-specific specialist team |
| Atropos Trajectory Export | `operations/trajectory_export/` | Standard format for interop |
| ReBalance Halt | `capability/trajectory.py` | Confidence-steered early termination |
| 3-Tier Memory | `memory/` progressive disclosure | Cost-optimized tiered retrieval |

### 2.2 Interfaces to Align with `harness_core/`

- **Permission Bridge:** Open-Fang has its own permission system. Harmonization: add a thin adapter that maps Open-Fang's permission checks to `harness_core.foundation.permissions.PermissionBridge.decide()`. Keep Open-Fang's internal permission logic; expose the `harness_core` interface for interoperability.
- **HIR Observability:** Open-Fang uses Gnomon span integration (v4.4). Harmonization: emit `harness_core.operations.observability.HIREventKind` events alongside existing Gnomon spans. Adopt `traceparent` propagation.
- **A2A Endpoints:** Expose Open-Fang's research capabilities as A2A endpoints using `harness_core.protocols.a2a.server.A2AServer`. Publish Signed Agent Cards.
- **AGNTCY:** Publish OASF manifest using `harness_core.protocols.agntcy.oasf` models.
- **SKILL.md:** Open-Fang's agentskills.io-compliant skills are already aligned. Integrate with argus marketplace via `harness_core.skills.marketplace_client`.
- **Routines:** Open-Fang's opt-in weekly feed cron is already a Routine pattern. Adopt `harness_core.routines` for config management.

### 2.3 What Open-Fang Keeps Custom

- **DAG Teams Orchestrator:** Open-Fang's Phase-1 LLM planner + Phase-2 deterministic scheduler is a reference implementation. Keep it; expose it as a reference for Syndicate.
- **5-Tier Verifier:** Keep; promote to `harness_core/` as the reference.
- **Multi-Specialist Cohort:** Keep; open-fang's 9-specialist team is tuned for AI/Agent/Harness literature specifically.
- **SQLite+FTS5 KB:** Keep; the weighted citation graph + FTS5 is a domain-specific optimization for literature-heavy research.

---

## 3. Integration with the Ecosystem

### 3.1 Open-Fang → Polaris (Research Delegation)
```
Polaris needs AI/Agent literature review → A2A: open-fang-research
→ Open-Fang runs DAG Teams pipeline → returns verified synthesis with 5-tier verifier report
→ Polaris integrates findings → Polaris's own verifier cross-checks key claims
```

### 3.2 Open-Fang → Argus (Skill Publication)
```
Open-Fang completes research task → Hermes-style pattern extraction → SKILL.md draft
→ Submit to Argus curator via A2A → Argus reviews, signs, publishes → Other projects install
```

### 3.3 Open-Fang → Gnomon (Observability)
```
Open-Fang research run → HIR events + Gnomon spans → Gnomon aggregates for ecosystem-wide observability
```

---

## 4. The Architectural Lesson of Open-Fang

Open-Fang reached v8 (612 tests, mature architecture) ahead of other in-tree projects not because it had better ideas, but because it took its production discipline seriously from v1. The architectural lesson for the ecosystem:

1. **Verification early, verification often.** The 5-tier verifier was built at v2.5, not retrofitted at v7. Early investment in verification catches errors before they compound.
2. **Structured execution beats free-form exploration.** The DAG Teams pattern (plan then execute) eliminates the coordination failures that plague ReAct-style multi-agent systems.
3. **Tiered everything.** Memory, verification, model selection -- Open-Fang tiers by cost and reliability, running cheap tiers first and escalating to expensive tiers only when necessary.
4. **Primitive-level observability.** HAFC-lite's primitive-level failure attribution makes debugging tractable. "The agent failed" is not actionable; "the retrieval primitive returned 0 relevant papers for query X" is.
5. **Interop from the start.** Atropos trajectory export (v3.3), Gnomon span integration (v4.4), agentskills.io compliance (v7) -- Open-Fang built for the ecosystem before the ecosystem existed.

---

**One-line takeaway.** Open-Fang is the most-mature in-tree project (v8, 612 tests green) and its architecture demonstrates patterns the rest of the ecosystem should adopt: a two-phase DAG Teams orchestrator (LLM planner + deterministic scheduler) that validates the ReWOO paradigm for multi-agent research, a 5-tier verifier (lexical → mutation → LLM-judge → executable → cross-channel) that progressively escalates cost and reliability, HAFC-lite primitive-level failure attribution that makes debugging tractable, 3-tier progressive-disclosure memory that minimizes retrieval cost, and Atropos-compatible trajectory export for ecosystem interop; the task is harmonization with `harness_core/` shared interfaces, not rebuilding -- Open-Fang's implementations are reference-grade and several (5-tier verifier, HAFC-lite, DAG Teams, Atropos export) should be promoted as `harness_core/` reference implementations that guide the rest of the ecosystem.
