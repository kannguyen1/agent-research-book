# 286 -- Atlas-Research: Architecture of a Research Literature Retrieval and Synthesis Agent

**Anchors.** Atlas-Research -- research-literature retrieval + ReWOO planning + citation verification agent ([projects/atlas-research](../projects/atlas-research/)). Extends [218-atlas-research-multi-hop-collaborative-apply-plan](218-atlas-research-multi-hop-collaborative-apply-plan.md), [17-rewoo](17-rewoo.md). Synthesis anchors: [225](225-agent-era-scaling-synthesis.md), [258](258-agent-protocol-stack-synthesis-2026.md), [263](263-production-agent-runtime-synthesis-2026.md), [268](268-agent-operations-synthesis-2026.md), [273](273-agent-security-synthesis-2026.md). Core techniques: [199-multi-hop-reasoning-techniques-arc](199-multi-hop-reasoning-techniques-arc.md), [200-graph-grounded-multi-hop-retrieval](200-graph-grounded-multi-hop-retrieval.md), [198-multi-hop-qa-datasets-canon](198-multi-hop-qa-datasets-canon.md), [201-compositionality-gap-canon](201-compositionality-gap-canon.md), [223-verifier-and-best-of-n-scaling](223-verifier-and-best-of-n-scaling.md).

**One-line definition.** Atlas-Research is the **research literature retrieval and ReWOO-planned synthesis agent** that serves as a literature-search service consumed by Polaris, Mentat-Learn, and other research-oriented agents. Its architecture is built around a ReWOO (Reasoning WithOut Observation) planning pipeline that decomposes research questions into multi-step retrieval plans, a citation-graph traversal engine that follows chains of evidence across paper databases (Semantic Scholar, arXiv, PubMed, OpenAlex), a citation verifier that cross-checks every factual claim against its source, and a scheduled lit-watch daemon that monitors for new publications in configured topic areas. It exposes its capabilities as A2A endpoints (`lit-search`, `multi-hop-synthesis`, `citation-verify`) consumed by the broader ecosystem.

---

## 1. Core Architecture

### 1.1 ReWOO Planning Pipeline

The ReWOO (Reasoning WithOut Observation) paradigm is the central architectural pattern. Unlike ReAct (which interleaves reasoning and action), ReWOO separates planning from execution:

```
[Research Question]
        │
        ▼
[ReWOO Planner]  ← LLM generates a plan as a DAG of retrieval steps
        │         Each step: {query, source, expected_output_type}
        │         DAG edges express dependencies: step 3 depends on results of steps 1+2
        │
        ▼
[Plan Executor]  ← deterministic scheduler executes the plan DAG
        │
        ├── [Step 1: Semantic Scholar search] ──► results
        ├── [Step 2: arXiv keyword search]    ──► results
        ├── [Step 3: Citation graph traverse] ──► results (depends on 1+2)
        ├── [Step 4: Cross-source triangulate]──► results (depends on 3)
        └── [Step 5: Full-text retrieval]     ──► results (depends on 3)
                    │
                    ▼
            [Synthesizer]  ← LLM synthesizes findings from all plan outputs
                    │
                    ▼
            [Citation Verifier]  ← cross-checks each claim against its cited source
                    │
                    ▼
            [Output: Structured Literature Review]
```

**Key design decisions:**
- The ReWOO planner produces a JSON DAG of retrieval steps, not natural-language instructions. This makes the plan machine-executable and reproducible.
- The plan executor is deterministic: given the same plan and the same databases, it produces the same retrieval actions. The LLM is only used for planning and synthesis, not for execution decisions.
- Plans are cached and versioned. Repeated queries with similar structure reuse existing plan templates with parameter substitution.
- Planning errors (missing a key database, incorrect step ordering) are detected by the citation verifier post-hoc and fed back into planner improvement.

### 1.2 Multi-Hop Retrieval Engine

The multi-hop retrieval engine follows chains of evidence across papers and databases:

```
[Seed Paper / Query]
        │
        ▼
[Level 0: Direct Search]  ← search databases for papers matching query
        │
        ▼
[Citation Graph Traversal]  ← for each found paper:
        │
        ├── [Forward citations]  ← papers that cite this paper (newer work, follow-ups)
        ├── [Backward citations] ← papers cited by this paper (foundational work, evidence chain)
        └── [Related papers]    ← co-citation, shared authors, shared venue
        │
        ▼
[Level 1: Abstract Screening]  ← LLM screens abstracts for relevance (fast, cheap model)
        │
        ▼
[Level 2: Full-Text Retrieval] ← fetch full text for relevant papers (rate-limited, batched)
        │
        ▼
[Level 3: Evidence Extraction] ← LLM extracts specific evidence from full text
        │
        ▼
[Citation Graph Enrichment]    ← newly found evidence → new citation paths → repeat Levels 1-3
```

The traversal depth is configurable. Default: depth 2 (direct matches + one hop of citation traversal). Deep research mode: depth 4. Each hop increases the paper count exponentially, so depth is gated by a per-hop paper budget to prevent combinatorial explosion.

### 1.3 Citation Verifier

The citation verifier is the quality-gate component that validates every factual claim against its source:

```
[Synthesis Output]  ← structured literature review with {claim, citation, confidence}
        │
        ▼
[Verifier: Per-Claim Validation]
        │
        ├── [Retrieve Source]  ← fetch the cited paper's full text or abstract
        ├── [Extract Evidence] ← locate the specific passage that supports the claim
        ├── [Compare Claim vs Evidence] ← LLM judges: does the evidence support the claim?
        │       ├── EXACT_MATCH: claim directly quotes or paraphrases evidence
        │       ├── SUPPORTED: evidence supports claim with minor interpretation
        │       ├── PARTIALLY_SUPPORTED: evidence partially supports claim
        │       ├── UNSUPPORTED: no evidence found for claim
        │       └── CONTRADICTED: evidence contradicts claim
        └── [Assign Confidence] ← per-claim confidence score
                    │
                    ▼
[Verification Report]  ← per-claim verdicts, overall synthesis trust score
```

Claims with UNSUPPORTED or CONTRADICTED verdicts are either removed from the synthesis or flagged with explicit caveats. The verification report is included alongside the synthesis output, enabling consumers (Polaris, Mentat-Learn) to make informed decisions about which claims to trust.

### 1.4 Scheduled Lit-Watch Daemon

Atlas-Research includes a daemon-driven scheduled literature watch:

```
[Lit-Watch Config]  ← {topic, databases, frequency, depth, output_channel, consumer_project}
        │
        ▼
[Daemon fires on schedule]  ← cron trigger
        │
        ▼
[Runs ReWOO pipeline with search query = "recent papers in {topic} since {last_run}"]
        │
        ▼
[Produces Literature Review]
        │
        ▼
[Delivers to consumer]  ← A2A task result or NATS event notification
```

---

## 2. Component Breakdown by Seven-Layer Stack

### L1 -- Foundation

Standard `harness_core/foundation/`. Permission Bridge gates external API calls (Semantic Scholar, arXiv, PubMed, OpenAlex). Daemon for the scheduled lit-watch. Bright-line gates on RATE_LIMIT_OVERRIDE (never exceed API rate limits) and FULL_TEXT_BULK_DOWNLOAD (copyright compliance).

### L2 -- Capability (Retrieval-Optimized)

- **Pretraining (A1):** The synthesis model uses a reasoning-optimized base (Claude Sonnet 4.6 or DeepSeek-R1). The abstract-screening model uses a cheap, fast model (Haiku 4.5). The planning model uses a structured-output-optimized model.
- **Test-Time Compute (A2):** High TTC for multi-hop synthesis and evidence comparison. Medium TTC for plan generation. Low TTC for abstract screening.
- **Trajectory Budget (A3):** Trajectory length is bounded by the plan DAG depth + citation graph traversal depth. Typical trajectory: 10-50 retrieval steps for a comprehensive literature review.
- **Multi-Agent (A4):** The ReWOO architecture naturally decomposes into an Agent Team: Planner + Retriever + Screener + Synthesizer + Verifier. Each is a specialized agent with its own model tier and tool set. They communicate via structured outputs (JSON DAG plans, ranked paper lists, verification reports) through a shared task list ([251](251-multi-agent-teams-2026-synthesis.md)).
- **Verifier (V):** The citation verifier is the primary verifier. A cross-model verifier pair validates high-confidence claims in the final synthesis. The verifier is not optional -- every Atlas-Research output passes through it.

### L3 -- Protocol Stack (Research-Service Provider)

- **MCP** ([256](256-mcp-2025-2026-evolution.md)): Semantic Scholar MCP, arXiv MCP, PubMed MCP, OpenAlex MCP, CrossRef MCP, citation-graph MCP. All MCP servers use read-only access; no write operations.
- **A2A** ([254](254-a2a-protocol-deep-dive.md)): Atlas-Research exposes three A2A capabilities:
  - `lit-search`: basic literature search with ranked results and abstracts.
  - `multi-hop-synthesis`: comprehensive literature review with citation-graph traversal and evidence synthesis.
  - `citation-verify`: standalone citation verification for claims from any source.
  Each capability is published as a Signed Agent Card with `audited` trust tier.
- **AGNTCY** ([255](255-agntcy-oasf-acp-deep-dive.md)): Published OASF manifest with trust attributes: `audited`, `research-use-only`.
- **Tailscale + NATS** ([253](253-tailscale-nats-mesh-for-distributed-agents.md)): Not load-bearing (most operations are read-only API calls). Used for lit-watch notifications via NATS subjects.
- **SKILL.md + Marketplace** ([257](257-agent-skill-marketplace-landscape.md)): Literature-search and synthesis skills served through argus marketplace. Vendored fallback for core retrieval skills.
- **Routines** ([252](252-routines-pattern-for-self-hosted-agents.md)): Scheduled lit-watch routines per topic, with configurable frequency and output delivery.

### L4 -- Runtime (LangGraph for ReWOO State Machine)

LangGraph ([259](259-langgraph-deep-dive.md)) is the ideal runtime for the ReWOO pipeline:

- **Plan → Execute → Synthesize → Verify** is a state machine with conditional edges (planning errors trigger re-planning; verification failures trigger re-synthesis).
- **Postgres checkpointer** provides reproducibility: the complete research trace (plan, retrievals, screening decisions, synthesis, verification) is check-pointed for replay and audit.
- **ReWOO's separation of planning from execution** maps naturally to LangGraph's separation of graph structure (compile time) from state transitions (run time).

### L5 -- Security (External-Content Defense)

- **Prompt-injection defense (Critical):** Atlas-Research reads attacker-controllable content (web pages, PDFs, paper abstracts from untrusted sources). Full defense: (1) classifier ensemble at retrieval boundaries, (2) instruction hierarchy in system prompts, (3) maximum-isolation spotlight prompting on all retrieved content. The primary attack vector is a malicious paper abstract or PDF that contains prompt-injection payloads designed to manipulate the synthesis output.
- **Supply chain security:** Vendored skills primary for core retrieval operations. Marketplace skills require `audited` trust tier. SBOM enumerating all data source APIs and their access patterns.
- **Isolation:** Container per research session. Network egress allowlist: only academic APIs (Semantic Scholar, arXiv, PubMed, OpenAlex, CrossRef). No arbitrary internet access.
- **Bright-line gates:** PUBLISH_REPORT (the synthesis output), RATE_LIMIT_OVERRIDE (never), FULL_TEXT_BULK_DOWNLOAD (copyright compliance check).

### L6 -- Operations (Research-Grade)

- **Observability:** Full OTel + HIR per retrieval step, per paper screened, per claim verified. Per-citation provenance chain (which paper → which claim → which evidence → which verdict).
- **Evaluation:** Citation-correctness eval suite (does the claim match the cited evidence?). Multi-hop-faithfulness eval against gold-standard multi-hop QA datasets ([198](198-multi-hop-qa-datasets-canon.md)). Compositionality-gap eval ([201](201-compositionality-gap-canon.md)). ReWOO plan-optimality eval.
- **Durability:** LangGraph Postgres checkpointer. Idempotency on API calls (rate-limited APIs penalize duplicate requests). Per-session research trace persisted for reproducibility.
- **SRE:** SLO on citation-correctness ≥ 95% (claims match cited evidence). SLO on P95 synthesis latency (depends on depth; typically 2-10 minutes for depth-2 synthesis). Runbooks for: API rate-limit cascade, database outage (fail over to alternative databases), verifier false-positive flood.

### L7 -- Compliance

- **EU AI Act:** Limited risk (research assistance). Transparency obligation: AI-assistance disclosure on all outputs.
- **GDPR:** Minimal -- no personal data unless user-provided query contains personal data.
- **Copyright compliance:** Full-text retrieval respects publisher API terms. Bulk downloading is gated. Attribution maintained in all outputs.
- **Provenance audit trail:** Citation chain-of-custody maintained in the research trace. Every claim → source → evidence mapping is preserved.

---

## 3. Integration Patterns

### 3.1 Polaris → Atlas-Research (Primary Consumer)
```
Polaris research program requires literature review → A2A: lit-search or multi-hop-synthesis
→ Atlas-Research executes ReWOO pipeline → returns structured synthesis with citation verification
→ Polaris integrates findings into research program → cross-checks with its own verifier
```

### 3.2 Lit-Watch → Consumer Notification
```
Atlas-Research lit-watch fires (cron) → runs ReWOO pipeline on recent publications
→ Produces structured review → A2A task result delivered to consumer
→ OR → NATS: lit_watch.{topic}.{consumer} event with review summary
→ Consumer (Polaris/Mentat-Learn) receives notification with link to full review
```

---

## 4. Deployment Architecture

```
[Atlas-Research Daemon]
    │
    ├── [ReWOO Planner]  ← LLM: generates DAG plans from research questions
    │
    ├── [Plan Executor (LangGraph)]  ← deterministic DAG execution
    │       ├── [Search Node]  ← MCP: Semantic Scholar, arXiv, PubMed, OpenAlex
    │       ├── [Screen Node]  ← LLM (Haiku): abstract relevance screening
    │       ├── [Traverse Node]  ← citation graph forward/backward traversal
    │       ├── [Retrieve Node]  ← full-text retrieval (rate-limited, batched)
    │       └── [Extract Node]  ← LLM (Sonnet): evidence extraction from full text
    │
    ├── [Synthesizer]  ← LLM (Sonnet/Opus): structured literature review
    │
    ├── [Citation Verifier]  ← per-claim validation against source evidence
    │
    ├── [A2A Server]  ← exposes lit-search, multi-hop-synthesis, citation-verify
    │
    └── [Lit-Watch Scheduler]  ← cron-driven recurring literature reviews
```

---

**One-line takeaway.** Atlas-Research is the research literature service consumed by the ecosystem -- it decomposes research questions into ReWOO DAG plans that separate planning from execution, traverses citation graphs forward and backward across five academic databases with configurable depth, verifies every factual claim against its source evidence through a per-claim validation pipeline with five verdict levels (EXACT_MATCH through CONTRADICTED), exposes its capabilities as A2A endpoints (`lit-search`, `multi-hop-synthesis`, `citation-verify`) consumed by Polaris and other research agents, and runs a scheduled lit-watch daemon that monitors topics for new publications -- the citation verifier is the load-bearing quality gate that transforms "the model synthesized a review" into "the review's claims are verified against their cited sources."
