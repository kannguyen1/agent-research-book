# 287 -- Helix-Bio: Architecture of a Biology-Domain Specialist Agent

**Anchors.** Helix-Bio -- biology / bioinformatics agent performing sequence analysis, structure prediction, and lab notebook integration ([projects/helix-bio](../projects/helix-bio/)). Extends [219-helix-bio-multi-hop-collaborative-apply-plan](219-helix-bio-multi-hop-collaborative-apply-plan.md). Companion: Biopython skill, [33-dnahnet-genomic-foundation](33-dnahnet-genomic-foundation.md), [28-radagent-agentic-radiology](28-radagent-agentic-radiology.md). Synthesis anchors: [225](225-agent-era-scaling-synthesis.md), [258](258-agent-protocol-stack-synthesis-2026.md), [263](263-production-agent-runtime-synthesis-2026.md), [268](268-agent-operations-synthesis-2026.md), [273](273-agent-security-synthesis-2026.md), [275](275-agent-finetuning-2026.md).

**One-line definition.** Helix-Bio is the **biology-domain specialist agent** operating across sequence analysis (BLAST, multiple sequence alignment), structure prediction (AlphaFold, ESMFold), literature context (PubMed, UniProt), and lab notebook integration. Its architecture is distinguished by the **regulated-domain compliance overlay** -- HIPAA for clinical work, FDA QSR for medical-device-adjacent operations, and IRB/ethics review for human research -- that constrains every architectural decision from data handling to model selection to audit logging. The bioinformatics tool chain is exposed through specialized MCP servers; the analysis pipeline runs as durable LangGraph workflows that can span hours for structure predictions; and all clinical/regulated data carries chain-of-custody through tamper-evident audit trails.

---

## 1. Core Architecture

### 1.1 Multi-Stage Bioinformatics Analysis Pipeline

Helix-Bio's core workflow processes biological data through a configurable analysis pipeline:

```
[Input: Sequence / Structure / Literature Query]
        │
        ▼
[Stage 1: Data Acquisition]
        │
        ├── [Sequence Retrieval]  ← NCBI GenBank, UniProt, Ensembl
        ├── [Structure Retrieval] ← PDB, AlphaFold DB, ESM Atlas
        └── [Literature Retrieval] ← PubMed, bioRxiv, Europe PMC
        │
        ▼
[Stage 2: Primary Analysis]
        │
        ├── [Sequence Analysis]  ← BLAST, HMMER, Clustal Omega, MUSCLE
        ├── [Structure Prediction] ← AlphaFold, ESMFold, RoseTTAFold
        ├── [Variant Annotation] ← Ensembl VEP, SnpEff, ANNOVAR
        └── [Phylogenetic Analysis] ← IQ-TREE, RAxML, BEAST
        │
        ▼
[Stage 3: Integration and Interpretation]
        │
        ├── [Sequence-Structure Integration] ← map variants to 3D structure
        ├── [Pathway Enrichment] ← GO, KEGG, Reactome
        ├── [Network Analysis] ← STRING, Cytoscape
        └── [Literature Contextualization] ← PubMed-verified functional annotations
        │
        ▼
[Stage 4: Verification]
        │
        ├── [Statistical Validation] ← appropriate multiple-testing correction
        ├── [Reproducibility Check] ← re-run with different random seeds / parameters
        ├── [Bio-PRM Verification] ← domain-tuned Process Reward Model
        └── [Human Review Gate] ← for clinical/regulated findings (bright-line)
        │
        ▼
[Output: Analysis Report + Lab Notebook Entry]
```

**Key design decisions:**
- Each stage is a LangGraph node, enabling checkpointing after every computationally expensive step (a 2-hour AlphaFold run should not need to be restarted if the subsequent interpretation step fails).
- Tools are exposed as MCP servers so they can be used independently or composed in analysis pipelines.
- The Bio-PRM (Process Reward Model) evaluates sub-step quality in sequence analysis and structure prediction -- it is a domain-specific verifier trained on bioinformatics tasks.

### 1.2 Regulated-Data Handling Architecture

Clinical and regulated data flows through a separate, hardened path from research data:

```
[Data Input]
    │
    ├── (research data) → [Standard Pipeline] → standard isolation, standard audit
    │
    └── (clinical/regulated data) → [Regulated Pipeline]
            │
            ├── [Data Classification]  ← PHI? Human subjects? FDA-relevant?
            ├── [De-identification]  ← scrub PHI, assign study codes
            ├── [Consent Verification]  ← IRB protocol compliance check
            ├── [Isolated Processing]  ← dedicated VM, no cross-contamination
            ├── [Audit Logging]  ← every data access, transformation, and output logged
            └── [Chain-of-Custody]  ← Sigstore transparency log for all clinical outputs
```

The regulated pipeline is **physically isolated** from the standard pipeline -- different VMs, different databases, different network segments. Clinical data from one study never touches clinical data from another study. This is not an optimization; it is a regulatory requirement under HIPAA and FDA QSR.

### 1.3 Lab Notebook Integration

Helix-Bio integrates with electronic lab notebooks (ELNs) for reproducible research:

```
[Analysis Complete]
        │
        ▼
[Lab Notebook Entry Generator]
        │
        ├── [Methods Section]  ← auto-generated from pipeline config + tool parameters
        ├── [Results Section]  ← analysis outputs, tables, figures
        ├── [Discussion Template]  ← LLM-generated interpretation with human-editable fields
        ├── [Provenance Block]  ← all inputs, tool versions, model versions, random seeds
        └── [Data References]  ← immutable pointers to raw data, intermediate files, outputs
        │
        ▼
[Entry Written to ELN]  ← Benchling, LabArchives, RSpace, or custom ELN API
```

---

## 2. Component Breakdown by Seven-Layer Stack

### L1 -- Foundation (Clinical-Grade)

Standard `harness_core/foundation/` with regulated-domain hardening:

- **Permission Bridge:** Strictest configuration for any action touching clinical data. `ActionKind` enumeration extended with: PATIENT_DATA_ACCESS, PHI_VIEW, CLINICAL_DECISION_SUPPORT_OUTPUT, IRB_PROTOCOL_MODIFICATION.
- **Bright-Line Gates:** PATIENT_DATA_ACCESS (requires documented purpose + IRB approval reference), EXTERNAL_DATA_SHARE (requires data-sharing agreement verification), CLINICAL_DECISION_SUPPORT_OUTPUT (requires "not for diagnostic use without physician review" disclaimer), PUBLISH_FINDING (requires co-author review).
- **Daemon:** Schedules long-running structure predictions during off-peak hours. Manages the lab-notebook sync cycle.

### L2 -- Capability (Domain-Tuned)

- **Pretraining (A1):** Domain-finetuned base model on bioinformatics corpus: PubMed, UniProt, NCBI GenBank, PDB, bioRxiv, and published bioinformatics workflows. Finetuning uses the Tulu-3 methodology ([275](275-agent-finetuning-2026.md)) with biology-specific instruction data.
- **Test-Time Compute (A2):** High TTC for hypothesis generation and multi-evidence integration. Extended thinking enabled for novel-sequence analysis and structure-function relationship reasoning. Low TTC for routine BLAST searches and format conversions.
- **Trajectory Budget (A3):** Very long trajectories for multi-stage analyses (can span hours). The LangGraph checkpointer makes this tractable -- an AlphaFold run that takes 2 hours can be checkpointed and resumed.
- **Multi-Agent (A4):** STRIDE-shape biology team: sequence specialist, structure specialist, pathway specialist, literature specialist, and verifier. Parallel analysis of the same biological question from different angles.
- **Verifier (V):** Bio-PRM (domain-specific Process Reward Model trained on bioinformatics tasks). Cross-channel verifier for clinical/regulated findings. Statistical-rigor verifier (checks for proper multiple-testing correction, appropriate statistical tests).

### L3 -- Protocol Stack (Bioinformatics-Tool MCP Ecosystem)

- **MCP** ([256](256-mcp-2025-2026-evolution.md)): Comprehensive bioinformatics MCP server ecosystem:
  - Sequence tools: BLAST MCP, HMMER MCP, Clustal Omega MCP, MUSCLE MCP
  - Structure tools: AlphaFold MCP, ESMFold MCP, PyMOL MCP
  - Database tools: NCBI GenBank MCP, UniProt MCP, PDB MCP, Ensembl MCP
  - Literature tools: PubMed MCP, bioRxiv MCP, Europe PMC MCP
  - Analysis tools: Biopython MCP, ScanPy MCP, DESeq2 MCP
  - Lab notebook tools: Benchling MCP, LabArchives MCP, RSpace MCP
- **A2A** ([254](254-a2a-protocol-deep-dive.md)): Helix-Bio exposes capabilities: `sequence-analysis`, `structure-prediction`, `variant-annotation`, `literature-context`, `pathway-enrichment`. Available for cross-agent composition.
- **AGNTCY** ([255](255-agntcy-oasf-acp-deep-dive.md)): Published OASF with trust attributes: `verified-vendor`, `sandboxed` (for clinical data handling), `audited`, `hipaa_compliant`.
- **Tailscale + NATS** ([253](253-tailscale-nats-mesh-for-distributed-agents.md)): Lab-notebook sync across instruments and computational resources via tailnet. NATS for analysis-progress events (long-running predictions emit periodic status updates).
- **SKILL.md + Marketplace** ([257](257-agent-skill-marketplace-landscape.md)): Bioinformatics skills via argus marketplace. Strict trust tier: `verified-vendor` minimum for clinical-use skills; `audited` minimum for research-use skills.
- **Routines** ([252](252-routines-pattern-for-self-hosted-agents.md)): Scheduled sequence-database updates (NCBI, UniProt), periodic re-analysis of stored sequences with updated tools, weekly literature alerts for specific genes/pathways.

### L4 -- Runtime (LangGraph for Long-Running Workflows)

LangGraph ([259](259-langgraph-deep-dive.md)) is the primary runtime:

- **StateGraph** for each analysis pipeline stage, with checkpoints after every computationally expensive step.
- **Postgres checkpointer** for durability across hours-long runs.
- **Human-in-the-loop** via `interrupt()` at clinical decision points and publication gates.
- **Saga pattern** for multi-step analyses where a late-stage failure requires cleanup of early-stage outputs (e.g., a structure prediction used in downstream analysis is later invalidated by new experimental data -- the downstream analyses should be flagged for re-evaluation).

### L5 -- Security (Regulated-Domain Defense)

- **Prompt-injection defense:** Critical -- Helix-Bio reads PubMed articles, bioRxiv preprints, and user-uploaded sequence files that can contain injection payloads. Full 5-layer defense. Spotlight prompting on all retrieved literature and user-provided sequences.
- **Supply chain security:** Vendored bioinformatics skills primary. SBOM enumerating all bioinformatics tools and their versions (tool version pinning is critical for reproducibility). Marketplace skills require manual review for clinical use.
- **Isolation:** Container per analysis session for research use. Dedicated VM with capability MAC for clinical/regulated use. Clinical data never processed on shared infrastructure. Network egress allowlist: only bioinformatics databases and tools.
- **Memory provenance:** Clinical data tagged as `PHI`, `CLINICAL`, or `HUMAN_SUBJECTS` and stored in encrypted, access-controlled memory partitions. Research data in standard memory tiers.
- **Bright-line gates (clinical):** PATIENT_DATA_ACCESS, EXTERNAL_DATA_SHARE, CLINICAL_DECISION_SUPPORT_OUTPUT, IRB_PROTOCOL_DEVIATION. Each requires documented justification and human approval.

### L6 -- Operations (Reproducibility-Focused)

- **Observability:** Full OTel + HIR with per-analysis-step provenance. Reproducibility metadata captured: tool versions, model versions, random seeds, parameter settings. Cost attribution per analysis type.
- **Evaluation:** Domain-specific eval suites: sequence-analysis accuracy, structure-prediction quality scores (lDDT-Cα, TM-score), variant-annotation accuracy, literature-grounding correctness. Bio-PRM calibration against human expert judgments.
- **Durability:** LangGraph Postgres checkpointer (critical for hours-long structure predictions). Idempotency on all database queries and API calls. Per-analysis checkpoint that enables exact reproduction.
- **SRE:** SLO on analysis reproducibility (same input + same tools + same seeds → same output within floating-point tolerance). SLO on clinical-output correctness (Bio-PRM verified + human-reviewed). Runbooks for: long-running prediction failure (checkpoint restore), database outage (fail over to mirror), tool-version incompatibility (pinned versions, staged rollouts).

### L7 -- Compliance (Regulated-Domain Maximal)

- **HIPAA:** For any clinical or patient data. Business Associate Agreement (BAA) required with all model providers, cloud services, and tool vendors. Audit logs retained for minimum 6 years. PHI encryption at rest and in transit. Access logging for every PHI access.
- **FDA QSR (21 CFR Part 820):** For medical-device-adjacent operations. Design controls for analysis pipelines. Document controls for lab notebook entries. Corrective and preventive action (CAPA) process for analysis errors.
- **EU AI Act:** High-risk classification if used in clinical decision support (Annex III, point 1 -- medical devices). Conformity assessment evidence required: accuracy metrics, robustness testing, human oversight documentation, and risk management file per ISO 14971.
- **IRB / Ethics Review:** For any human-subjects research. Protocol compliance verification before data access. Informed-consent verification. De-identification verification.
- **GDPR:** Health data is special-category data under Art. 9. Explicit consent required. Data processing impact assessment (DPIA) required for clinical use.

---

## 3. Integration Patterns

### 3.1 Helix-Bio → Atlas-Research (Literature Context)
```
Helix-Bio analysis identifies gene of interest → A2A: literature-context query to Atlas-Research
→ Atlas-Research returns structured literature review → Helix-Bio integrates into analysis report
```

### 3.2 Helix-Bio → Polaris (Cross-Domain Research)
```
Helix-Bio produces biological findings → A2A: handoff to Polaris for broader research integration
→ Polaris combines with ML/chemistry/physics findings → multi-domain research synthesis
```

---

## 4. Deployment Architecture

```
[Helix-Bio Daemon]  ← always-on for scheduled analysis and lab-notebook sync
    │
    ├── [Research Pipeline (LangGraph)]  ← standard isolation, research data
    │       ├── [Data Acquisition Node] → MCP: NCBI, UniProt, PDB, PubMed
    │       ├── [Primary Analysis Node] → MCP: BLAST, AlphaFold, HMMER
    │       ├── [Integration Node] → pathway, network, literature
    │       └── [Verification Node] → Bio-PRM, statistical checks, reproducibility
    │
    ├── [Clinical Pipeline (LangGraph)]  ← PHYSICALLY ISOLATED VM
    │       ├── [De-identification Node] ← PHI scrubbing
    │       ├── [Consent Verification Node] ← IRB protocol compliance
    │       ├── [Clinical Analysis Node] ← same tools, stricter controls
    │       └── [Clinical Audit Node] ← chain-of-custody, tamper-evident logging
    │
    ├── [Lab Notebook Integration]  ← ELN API client (Benchling, LabArchives, RSpace)
    │
    ├── [Bio-PRM]  ← domain-specific process reward model for sub-step verification
    │
    └── [Compliance Dashboard]  ← HIPAA, FDA, IRB, EU AI Act status per analysis
```

---

**One-line takeaway.** Helix-Bio is the biology-domain specialist agent whose architecture is defined by the tension between scientific capability and regulatory constraint -- it layers a multi-stage bioinformatics analysis pipeline (BLAST → AlphaFold → pathway enrichment → literature context) over LangGraph state machines with checkpoints for hours-long structure predictions, exposes the bioinformatics tool chain through a comprehensive set of MCP servers, maintains strict physical isolation between research and clinical data pipelines (separate VMs, separate audit trails, separate compliance postures), and carries chain-of-custody through Sigstore transparency logs for every clinical output; the regulatory burden (HIPAA + FDA QSR + IRB + EU AI Act high-risk) is the binding constraint, but the seven-layer stack maps cleanly to FDA-grade evidence collection -- audit logging is observability, design controls are LangGraph workflows, CAPA is SRE runbooks, and verification is Bio-PRM + human review.
