# 289 -- Vertex-Eval: Architecture of an Evaluation Provider Agent

**Anchors.** Vertex-Eval -- evaluation framework / benchmarking agent serving as the evaluation provider for the in-tree ecosystem ([projects/vertex-eval](../projects/vertex-eval/)). Companion: [115-evaluating-llm-systems](115-evaluating-llm-systems.md), [21-llm-as-judge-trajectory-eval](21-llm-as-judge-trajectory-eval.md), [265-agent-evaluation-2026](265-agent-evaluation-2026.md). Synthesis anchors: [225](225-agent-era-scaling-synthesis.md), [258](258-agent-protocol-stack-synthesis-2026.md), [263](263-production-agent-runtime-synthesis-2026.md), [268](268-agent-operations-synthesis-2026.md), [273](273-agent-security-synthesis-2026.md).

**One-line definition.** Vertex-Eval is the **evaluation provider** in the in-tree ecosystem -- every other project runs their CI eval pipeline through Vertex-Eval's benchmark services. Its architecture is built around a benchmark execution engine that runs standardized test suites (GAIA, OSWorld, SWE-bench Verified, MultiAgentBench, GDPval, MAST) against any agent, a calibrated LLM-judge framework with multi-model ensemble judging and statistical rigor, a CI integration layer that makes eval-driven development a mechanical part of every project's pull-request workflow, and an eval dataset management system that maintains decontamination records, version-controlled gold labels, and production-eval feedback loops. The load-bearing property is judge calibration -- if the judge is wrong, every downstream decision based on eval scores is wrong.

---

## 1. Core Architecture

### 1.1 Benchmark Execution Engine

The benchmark execution engine runs standardized test suites against any A2A-addressable agent:

```
[Eval Request]  ← from CI pipeline or manual trigger
    {agent_id, benchmark, suite_version, judge_config, statistical_config}
        │
        ▼
[Suite Loader]  ← fetch benchmark dataset (version-pinned, decontamination-checked)
        │
        ▼
[Agent Runner]  ← submit each task to the agent under test via A2A
        │
        ├── [Task 1] → POST /a2a/v1/tasks → agent processes → returns result
        ├── [Task 2] → POST /a2a/v1/tasks → agent processes → returns result
        └── [Task N] → ...
        │
        ▼
[Judge Runner]  ← evaluate each agent output against gold labels
        │
        ├── [Hard-Rule Judge]  ← exact match, regex, structural comparison (fast, deterministic)
        ├── [PRM Judge]  ← process reward model for step-level evaluation (math, code)
        ├── [LLM Judge Ensemble]  ← 3-model ensemble for open-ended tasks (expensive, calibrated)
        └── [Human Judge]  ← spot-check for calibration, edge cases (slow, gold standard)
        │
        ▼
[Statistical Analyzer]  ← compute aggregate metrics, confidence intervals, significance tests
        │
        ▼
[Eval Report]  ← structured report with per-task scores, aggregate metrics, regressions detected
```

**Key design decisions:**
- The judge hierarchy (hard-rule > PRM > LLM-judge > human) is ordered by cost and reliability. Hard-rule judges are used whenever possible because they are deterministic and auditable. LLM judges are reserved for open-ended tasks where hard rules cannot capture quality.
- Benchmark datasets are version-pinned and content-hashed. A model cannot be evaluated against a dataset it was trained on (decontamination check using n-gram overlap and embedding similarity against the training corpus).
- Eval runs are reproducible: given the same agent, benchmark version, and judge configuration, the same scores should be produced (within the judge's inherent non-determinism, quantified by repeated measurements).

### 1.2 Judge Calibration Pipeline

LLM-judge calibration is the single most important quality property of the eval system:

```
[Calibration Dataset]  ← human-annotated examples with known ground-truth quality
        │
        ▼
[Calibration Run]  ← run the LLM judge on the calibration dataset
        │
        ▼
[Calibration Metrics]
        │
        ├── [Agreement Rate]  ← how often does the judge agree with human annotators?
        ├── [Bias Analysis]  ← does the judge favor certain models, styles, or output lengths?
        ├── [Confidence Calibration]  ← does the judge's confidence correlate with accuracy?
        ├── [Position Bias]  ← does the judge prefer the first or last option in pairwise comparisons?
        └── [Verbosity Bias]  ← does the judge prefer longer outputs regardless of quality?
        │
        ▼
[Calibration Report]
        │
        ├── (agreement >= 0.85, bias within tolerance) → judge is calibrated; use for eval
        └── (agreement < 0.85 OR bias detected) → judge needs recalibration or replacement
```

The judge ensemble uses 3 model families specifically to detect and mitigate individual model biases. If one judge's scores systematically diverge from the other two, that judge is flagged for investigation. The ensemble's aggregated score is the median of the three judges' scores (median is more robust to outliers than mean).

### 1.3 CI Integration Layer

Vertex-Eval integrates into every project's CI pipeline to make eval-driven development mechanical:

```
[PR Opened in Any Project]
        │
        ▼
[CI Workflow Triggers]
        │
        ├── [Unit Tests] → standard pytest
        ├── [Lint/Type Check] → ruff, mypy
        ├── [Security Scan] → bandit, safety
        └── [Eval Suite] → triggers Vertex-Eval via API
                │
                ▼
        [Vertex-Eval runs benchmark suite against PR's agent build]
                │
                ▼
        [Eval Report generated]
                │
                ├── (all scores within baseline ± CI) → CI pass
                ├── (any score regressed beyond CI threshold) → CI fail, block merge
                └── (new capability detected) → CI pass with annotation (new baseline established)
                │
                ▼
        [PR comment with eval results and trends]  ← automated
```

Statistical methodology for CI eval:
- Minimum sample size per benchmark: determined by power analysis (α=0.05, β=0.2, minimum detectable effect = 5% relative change).
- Paired comparison between PR build and baseline: paired t-test or Wilcoxon signed-rank test (depending on score distribution normality).
- Bonferroni correction for multiple benchmark comparisons.
- Regression threshold: any benchmark where the PR build's score is significantly lower than baseline (p < 0.05 after correction) blocks merge.

### 1.4 Eval Dataset Management

- **Version control:** Every dataset is pinned to a specific version (git tag or content hash). Dataset updates are treated as breaking changes that require baseline re-establishment.
- **Decontamination tracking:** Every task is checked against known training corpora for the models being evaluated. Tasks with n-gram overlap > 0.3 or embedding similarity > 0.9 with training data are flagged as potentially contaminated and excluded from aggregate scores.
- **Production-eval feedback loop:** HIR traces from production agent runs are annotated with eval-links ("this production interaction maps to benchmark task X"). Annotated traces are periodically reviewed for addition to the eval dataset, creating a feedback loop where real production behavior informs eval coverage.

---

## 2. Component Breakdown by Seven-Layer Stack

### L1 -- Foundation

Standard `harness_core/foundation/`. Permission Bridge with eval-specific bright-lines: EVAL_PUBLISH (publish eval results externally), EVAL_OVER_BUDGET (eval run exceeding compute budget), BENCHMARK_MODIFY (modify benchmark dataset or gold labels).

### L2 -- Capability (Judge-Calibrated)

- **Pretraining (A1):** The judge ensemble uses three model families deliberately: Anthropic (Claude), OpenAI (GPT), and open-source (DeepSeek-R1). Architectural diversity ensures no single training pipeline's biases dominate the eval scores. The calibration dataset is never used for judge model training.
- **Test-Time Compute (A2):** High TTC for LLM judges (extended thinking for complex evaluation tasks). Minimal for hard-rule judges (deterministic computation, no LLM).
- **Trajectory Budget (A3):** Long trajectories for comprehensive benchmark runs (SWE-bench can take hours). Medium for statistical analysis and report generation.
- **Multi-Agent (A4):** The judge ensemble is itself a multi-agent system: three judges independently evaluate each output, then an aggregator computes the consensus score. Disagreement triggers diagnostic review.
- **Verifier (V):** Meta-evaluation: the judges are themselves evaluated against human judgments on a held-out calibration set. Meta-evaluation passes only when judges achieve agreement ≥ 0.85 with humans across all evaluation dimensions.

### L3 -- Protocol Stack (Eval-as-a-Service)

- **MCP** ([256](256-mcp-2025-2026-evolution.md)): Benchmark-runner MCP, judge-result MCP, statistical-analysis MCP, calibration-report MCP.
- **A2A** ([254](254-a2a-protocol-deep-dive.md)): Vertex-Eval exposes capabilities: `eval_suite_run` (run a full benchmark suite), `compare_agents` (pairwise comparison of two agents), `judge_calibrate` (calibrate a judge against human annotations), `eval_history` (query historical eval results). These are consumed by every other project's CI pipeline.
- **AGNTCY** ([255](255-agntcy-oasf-acp-deep-dive.md)): Published OASF manifest with trust attributes: `verified-vendor`, `audited`, `calibration-verified`.
- **Routines** ([252](252-routines-pattern-for-self-hosted-agents.md)): Scheduled "weekly eval sweep" (run all benchmarks against all registered agents), "regression on every dependency update" (triggered by dependency-change webhooks), "judge recalibration" (monthly, against updated human-annotation dataset).

### L4 -- Runtime (LangGraph for Eval Workflows)

LangGraph ([259](259-langgraph-deep-dive.md)) for eval workflow state machines: load suite → run agent → run judge → analyze → publish report. Postgres checkpointer for reproducibility and audit.

### L5 -- Security

- **Prompt-injection defense (Critical):** Eval datasets often contain adversarial inputs by design (GAIA and OSWorld specifically include tasks that test robustness). The eval runner must not let these adversarial inputs escape the sandbox or influence the judge. Defense: all eval task execution runs in isolated containers. Judge prompts use instruction hierarchy to treat eval-task content as untrusted data.
- **Supply chain security:** SBOM of all benchmark datasets (with content hashes), all judge models (with version fingerprints), and all evaluation tools. Signed eval datasets (cosign/Sigstore) to prevent tampering.
- **Isolation:** Per-eval-run container. Adversarial benchmark tasks run in dedicated micro-VMs. Network egress: only the agent under test's A2A endpoint.
- **Bright-line gates:** EVAL_PUBLISH (benchmark results published externally -- must be reproducible and calibrated), BENCHMARK_MODIFY (gold label changes require human review).

### L6 -- Operations (Statistical-Rigor SRE)

- **Observability:** Per-eval-run spans with per-task latency and per-judge scores. Judge agreement metrics tracked over time (drift detection). Cost attribution per eval run.
- **Evaluation (Meta-Eval):** The judges themselves are evaluated. Meta-eval SLO: judge-human agreement ≥ 0.85. Judge drift detection: if agreement drops below 0.80, automatic recalibration is triggered. Inter-judge agreement tracked (should be high but not perfect -- perfect agreement suggests collusion or lack of diversity).
- **Durability:** Durable across long benchmark runs (SWE-bench can take hours). Per-task checkpoint so that a mid-run failure does not require re-running completed tasks.
- **SRE:** SLO on eval-suite reproducibility: repeated runs of the same agent on the same benchmark should produce scores within the confidence interval of the initial run 95% of the time. SLO on eval-suite availability: > 99% during business hours (when CI pipelines run). Runbooks for: judge drift (recalibration procedure), benchmark contamination (dataset rollback), eval cost runaway (per-task cost caps), agent-under-test timeout (configurable per-task timeout with graceful failure).

### L7 -- Compliance

- **EU AI Act:** Vertex-Eval contributes to conformity assessment evidence for high-risk AI systems under Annex III. Evaluations performed by Vertex-Eval can be submitted as part of the technical documentation required under Art. 11. Vertex-Eval must therefore maintain calibration records, methodology documentation, and audit trails for all evaluations used in conformity assessments.
- **SOC 2 Type II:** Required if Vertex-Eval is offered as a commercial service.

---

## 3. Integration Patterns

### 3.1 Project CI → Vertex-Eval
```
Project pushes PR → CI triggers eval workflow → POST to Vertex-Eval API: eval_suite_run
→ Vertex-Eval runs benchmarks → returns eval report with pass/fail and statistical analysis
→ CI gates PR merge on eval results
```

### 3.2 Production Eval Feedback Loop
```
Production agent run → HIR events with eval-link annotations
→ Vertex-Eval consumes production traces → adds to eval dataset (with human verification)
→ Eval dataset grows to cover production-realistic scenarios → improves eval coverage
```

---

## 4. Implementation Considerations

### 4.1 Judge Drift Detection and Recalibration

LLM judges drift over time. Model updates, subtle prompt changes, and shifting data distributions all affect judge behavior. Vertex-Eval maintains a **drift detection pipeline**:

- **Monthly recalibration run:** The judge ensemble is re-run against the held-out calibration dataset. If agreement with human annotators drops below 0.85, the judge is flagged for recalibration.
- **Inter-judge agreement monitoring:** If one judge's scores systematically diverge from the other two (2+ standard deviations from the mean inter-judge agreement), that judge is flagged for investigation. This catches model-update-induced drift before it affects eval results.
- **Production-eval feedback calibration:** Human annotations on production traces (from the eval-link feedback loop) are periodically added to the calibration dataset, ensuring the calibration set reflects current production distributions.

### 4.2 Benchmark Versioning and Migration

When a benchmark is updated (new tasks, revised gold labels, changed evaluation criteria), existing eval baselines become invalid:

- **Version pinning:** Every eval run records the benchmark version, dataset content hash, judge version, and judge model fingerprint. Reproducibility requires version-pinned everything.
- **Baseline migration:** When a benchmark version changes, a new baseline is established by running the new benchmark against the current production model. The old baseline is archived with its version tag.
- **Cross-version comparability:** Scores across benchmark versions are not directly comparable. Trends are computed within a version, not across versions. When a version change occurs, the trend is reset.

### 4.3 Statistical Rigor in CI Eval

CI eval must balance statistical rigor with practical speed. The pipeline:
- Runs a power analysis to determine minimum sample size for the configured minimum detectable effect.
- Uses paired comparison (paired t-test for normally-distributed scores, Wilcoxon signed-rank for non-normal).
- Applies Bonferroni correction for multiple benchmark comparisons within the same eval run.
- Reports not just pass/fail but also the effect size and confidence interval, so developers can judge practical significance alongside statistical significance.
- Caches eval results: if the same agent build is evaluated twice, the cached result is returned. Cache key: {agent_version, benchmark_version, judge_version}.

### 4.4 Eval Dataset Quality Assurance

Eval datasets degrade over time. Tasks leak into training data. Gold labels contain human annotation errors. Data distributions drift from production distributions:
- **Decontamination scanning:** Every task in every benchmark dataset is scanned against known training corpora for the models being evaluated. N-gram overlap and embedding similarity are computed. Tasks above threshold are flagged and excluded from aggregate scores.
- **Gold label audit:** A random sample of gold labels is periodically re-reviewed by human annotators. If inter-annotator agreement drops below threshold, the dataset is flagged for re-annotation.
- **Distribution monitoring:** The distribution of task difficulties, task types, and task domains in the eval dataset is compared to the distribution in production. If the eval distribution diverges significantly, new tasks are sourced from production to close the gap.

---

**One-line takeaway.** Vertex-Eval is the evaluation provider whose architecture is founded on judge calibration -- if the judge is wrong, every downstream eval-based decision is wrong. It runs benchmark suites (GAIA, OSWorld, SWE-bench, MultiAgentBench, MAST) through a hierarchical judge pipeline (hard-rule > PRM > 3-model LLM ensemble > human spot-check) with statistical rigor (power analysis, paired comparisons, Bonferroni correction), integrates into every project's CI to make eval-driven development a mechanical PR gate, and maintains decontamination records and production-eval feedback loops to ensure eval datasets measure real capability rather than training-set memorization; the 3-model-family judge ensemble with architectural diversity is the load-bearing quality control that prevents a single model's biases from dominating the entire ecosystem's quality measurements.
