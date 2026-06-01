# 96 — GDPval: Evaluating AI on Real-World Economically Valuable Tasks

**Paper.** Tejal Patwardhan, Rachel Dias, Elizabeth Proehl, Grace Kim, Michele Wang, Olivia Watkins, Simon Posada Fishman, Marwan Aljubeh, Phoebe Thacker, and colleagues — *GDPval: Evaluating AI Model Performance on Real-World Economically Valuable Tasks* — OpenAI — arXiv:2510.04374v1 [cs.LG] — 5 October 2025.

**One-line definition.** A benchmark of 1,320 tasks across 44 occupations spanning the nine U.S. sectors with the largest GDP share, each defined by an expert-authored request plus reference files and a professional deliverable, evaluated primarily with blinded pairwise human judgments of model output versus human expert work — measuring not abstract reasoning scores but the frequency with which a model's deliverable is ranked at least tied with an experienced professional on realistic, O*NET-anchored occupational tasks.

## Why This Paper Matters

GDPval represents a category shift in AI evaluation: from **capability benchmarks** (can the model reason about math, code, or science?) to **economic value benchmarks** (can the model produce work that a professional would be paid for?). The distinction is not academic — it is the difference between "the model scores 90% on a multiple-choice test" and "the model's output is preferred over a human expert's 40% of the time on tasks that take professionals hours to complete."

The paper's core finding — that frontier models sit at roughly 40–48% win-or-tie rates against human experts on professionally-scoped, multi-hour, multi-file deliverables — is both impressive and sobering. It is impressive because these tasks require integrating scattered information across multiple reference documents, producing format-correct outputs (spreadsheets with formulas, CAD files, legal documents with proper formatting), and meeting professional standards for completeness and polish. It is sobering because the rate implies that on the majority of professional tasks, the human expert's output is still strictly better — a gap that no existing benchmark captures because most benchmarks are saturated (models score >90%) or measure narrow capabilities rather than holistic professional competence.

For harness engineering, GDPval defines a third evaluation axis alongside OSWorld (computer-use trajectories) and SWE-bench (code patches): **produce the client-facing artifact.** A harness that optimizes only for coding or only for GUI manipulation misses the GDPval surface — file craftsmanship, professional formatting, audience-appropriate tone, and integration of heterogeneous inputs into a polished deliverable.

## Problem It Solves

**The gap between benchmark scores and real economic productivity.** Academic benchmarks reward correctness on closed-form items: multiple-choice questions, function-completion tasks, single-step reasoning problems. These benchmarks saturate quickly (models reach >90% accuracy), creating a misleading impression of capability. But professional work differs from benchmark tasks along multiple dimensions:

1. **Input complexity:** Professional tasks involve multiple reference files (mean ~2 on gold set, up to 38 on full set, including PDFs, spreadsheets, CAD files, emails, meeting notes), not a single self-contained prompt.
2. **Output complexity:** Deliverables are multi-page documents, formatted spreadsheets with formulas, slide decks with consistent styling, CAD models — not a single token or a short answer.
3. **Format fidelity:** A correct answer in the wrong format (plain text instead of a formatted memo, CSV instead of a styled XLSX) is a professional failure.
4. **Subjective quality:** "Correctness" is necessary but insufficient — deliverables must also be clear, well-organized, audience-appropriate, and visually professional.
5. **Time and cost:** Professional tasks take hours (mean ~404 minutes for human experts in GDPval), costing hundreds of dollars in labor. A model that produces equivalent output in seconds represents genuine economic value.

GDPval compresses the chain from model behavior to a labor-market-relevant object: a deliverable with imputed cost (OEWS median wage × self-reported expert time), compared head-to-head to an expert on identical specifications.

## Mechanism (Step by Step)

### (a) Curation: Occupations, Experts, and Task Design

**Sector selection:** Nine U.S. sectors each contributing >5% of GDP in Q2 2024 (FRED value-added by industry):
- Real Estate and Leasing (~13.8%)
- Government (~11.3%)
- Manufacturing (~10.0%)
- Professional/Scientific/Technical Services (~8.1%)
- Health Care (~7.6%)
- Finance and Insurance (~7.4%)
- Retail Trade (~6.3%)
- Wholesale Trade (~5.8%)
- Information (~5.4%)

**Occupation selection:** Within each sector, 5 occupations with the highest wage bill (employment × median wage) AND classified as "predominantly digital" — defined as ≥60% of O*NET tasks (weighted by relevance, importance, and frequency) labeled as digital by GPT-4o. Digital share is validated to correlate with non-routine cognitive and anti-manual patterns in the Acemoglu-Autor (2011) task-content decomposition. Total: 44 occupations, 5 per sector.

**Expert recruitment and qualification:** Experts must have ≥4 years in-role, pass interview and background checks, and map each authored task to O*NET for coverage validation. Mean experience ~14 years. Each expert authors 30 tasks for the full set (1,320 total); 5 of those 30 are released as the public gold set (220 total). Expert-identifying material is scrubbed from released tasks.

**Task value calculation:** Estimated hours × OEWS median wage for the occupation. Full-set per-task value averages ~$391 with a long right tail (max in thousands to tens of thousands of dollars). This is the paper's economic grounding — each task has a dollar value based on what the labor market actually pays for that work.

### (b) Task Structure

Each task is a self-contained unit:

- **Request:** Natural-language instructions describing the deliverable, specifications, and constraints.
- **Reference files:** Attached documents needed to complete the task — spreadsheets with raw data, PDF reports, email threads, CAD files, meeting transcripts, legal templates. Mean ~2 files on gold set, up to 38 on full set.
- **Target deliverable:** The expected output format — a formatted spreadsheet, a polished slide deck, a CAD model, a legal memo, a marketing plan, a financial analysis.
- **Expert's own output:** The human expert completes the task themselves, producing the reference deliverable for comparison.

### (c) Pairwise Human Evaluation

**Grading protocol (gold set):** Additional occupational experts (different from the task authors) compare unlabeled model and human deliverables side by side, given the same request and reference files. Each comparison takes over one hour on average. Graders assign:

- Model strictly better (win): 1
- Tie: 0.5
- Human strictly better (loss): 0

**Blinding:** Comparisons are intended to be blind, but the paper documents leakage risks — models have stylistic tics (Claude uses em dashes and first-person constructions, Grok self-references, GPT models have characteristic formatting patterns) that expert graders may recognize. Blinding is imperfect but the best available method for subjective professional quality assessment.

**Inter-rater agreement:** Human-human agreement is ~71% on the gold set. This caps what any automated grader can achieve — the ceiling is human agreement, not 100%. The automated grader (GPT-5–based) achieves ~66% agreement vs. ~71% human-human — within ~5 points of the inter-rater ceiling.

### (d) Cost and Speed Analysis (Table 2)

| Actor | Time (mean) | Cost (mean) |
|-------|------------|-------------|
| Human expert (completing task) | ~404 minutes | ~$361 |
| Human expert (reviewing model output) | ~109 minutes | ~$86 |
| Model (API inference) | Seconds to minutes | Variable |

**The naive speedup is misleading.** GPT-5 might complete a task in 1/90th of the time it takes a human. But this ignores review, revision, and fallback. When the model produces a subpar output, a human must review it (109 minutes), identify issues, and either fix them or redo the work. Table 2 contrasts the naive ratio with "try once then complete yourself" and "try n times" scenarios that land near 1.1–1.4× realized speedup once review and fallbacks are included at measured win rates. The gap between naive speedup (90×) and realized speedup (1.1–1.4×) is the paper's most important economic insight: model speed is not model value — review cost dominates.

## Empirical Results

### Overall Win Rates (Gold Set, 220 Tasks)

| Model | Reported Number | Type |
|-------|----------------|------|
| Claude Opus 4.1 | 47.6% | Win or tie vs. expert (Section 3.1) |
| GPT-5 | 39.0% | Strict win rate (Table 2, model strictly better) |
| o3 | 35.2% | Strict win rate |
| o4-mini | 29.1% | Strict win rate |
| GPT-4o | 12.5% | Strict win rate |

**Important distinction:** Claude's 47.6% counts wins AND ties; GPT-5's 39.0% counts only strict wins (not ties). Do not directly compare these numbers — they measure different things.

**How to interpret these numbers:**
- ~40% strict win rate means the model's output is strictly preferred over a professional with ~14 years of experience on ~40% of tasks.
- ~48% win-or-tie means the model is at least as good as the professional on nearly half the tasks.
- The complement (~52–60%) means the professional's output is still clearly better on the majority of tasks.

**Sector variation (Appendix, Figure 10):** Government, Retail Trade, and Wholesale Trade are sectors where frontier models approach parity with experts. Other sectors remain low for all models. The variance across sectors is large — "average 40% win rate" obscures 70% on some task types and 10% on others.

**Deliverable type variation (Figure 12, Appendix A.2.4):** Claude leads on most file types; GPT-5 leads on pure text outputs — though absolute win rates on text-only tasks remain low. The formats that models handle best (text, simple spreadsheets) are not necessarily the highest-value professional outputs (CAD models, legal documents, financial models with cross-sheet formulas).

**Duration effect (Figure 13):** Win rates are highest for short tasks (0–2 hours of expert time) and decline with task duration. Longer tasks require sustained coherence, multi-step reasoning, and error recovery that current models struggle with. This aligns with the long-horizon degradation documented in [27-horizon-long-horizon-degradation](27-horizon-long-horizon-degradation.md).

### Prompting and Environment Ablations

**Baseline vs. optimized prompting:** A general prompt with "rigorous formatting, LibreOffice-based PDF, render-to-PNG self-check, reduce Unicode hazards" instructions plus best-of-4 with a GPT-5 judge and container GET access:
- Largely removes "black square" PDF rendering artifacts
- Cuts severe PowerPoint issues from 86% to 64%
- Raises agents actually inspecting their own deliverables as images from 15% to 97%
- Lifts human-preference win rates by approximately 5 percentage points (Figure 9b)

**Under-contextualized experiment:** Replacing the full reference files with ~42% token-length compressed versions worsens GPT-5 performance by forcing the model to discover what to do — isolating long-horizon scoping that full prompts hide. This is important for harness designers: the model's ability to produce good output depends heavily on receiving complete context. Truncating or summarizing reference material before the model sees it will degrade output quality.

**Reasoning effort:** For o3 and GPT-5, higher reasoning effort (more test-time compute) monotonically improves results (Figure 9a). This is the same test-time scaling pattern observed in coding and math benchmarks — spending more inference compute on professional tasks yields better outputs.

### Automated Grader

- Released for the 220-item gold set (12 items excluded: internet-only, polyglot runtimes, font rendering, speech).
- GPT-5–based grader achieves ~66% agreement with human experts vs. ~71% human-human.
- Grader is least aligned for strong OpenAI model outputs — consistent with self-favoritism bias (Panickssery et al., 2024).

## Failure Modes and Limitations

**Blinding is imperfect.** Models have detectable stylistic signatures (em dashes, first-person constructions, formatting patterns). Expert graders may recognize which deliverable is model-generated, introducing unconscious bias.

**Subjective dimensions dominate.** Aesthetics, taste, audience fit, and professional judgment are central to many occupations. Two experts may disagree on whether a marketing plan is "good" — the 71% inter-rater agreement reflects genuine professional disagreement, not measurement error.

**V1 coverage is limited.** 44 digital-heavy occupations exclude manual labor, in-person services, and roles requiring physical presence. The tasks are self-contained and well-specified (~89% well-specified) — they underweight the real professional work of eliciting requirements, managing ambiguity, and iterating with stakeholders.

**A polished artifact is not the full job.** Professional work involves client relationships, organizational context, liability, and trust — none of which are captured by a static deliverable comparison. A model-produced legal memo may be correct but lacks the professional judgment about what to include, what to omit, and how to frame recommendations for a specific client.

**Catastrophic tail risk is under-modeled.** Table 2's speedup analysis assumes normal distributions of output quality. In practice, model outputs occasionally contain catastrophic errors (completely wrong financial calculations, fabricated legal citations, nonsensical CAD geometry). These tail events dominate expected cost in high-stakes domains but are rare in a 220-item evaluation set. The paper notes that ~3% of GPT-5's losses are "catastrophic" and that this is under-modeled in ratio analyses.

**U.S.-centric.** The O*NET, OEWS, and GDP data are U.S.-specific. Occupations, wage structures, and task compositions differ across countries. The 44-occupation set is not globally representative.

## When to Use, When Not

**Use GDPval when:**
- Evaluating whether a harness produces executive-grade files across heterogeneous formats (spreadsheets, documents, presentations, CAD).
- You can pay for expert time or use the gold set + automated grader for trends.
- You need to calibrate product claims about "AI replacing professional work" against a rigorous, economically-grounded benchmark.
- You want to measure the impact of prompting, environment, and scaffolding improvements on professional-quality output.

**Do not use GDPval as:**
- A licensure or safety certification — professional licensure requires demonstrated competence under supervision, not a static output comparison.
- A full macro-economic forecast — 44 digital occupations in 9 U.S. sectors is not the global labor market.
- A substitute for OS desktop control tests ([95-osworld](95-osworld.md)) — GDPval measures output quality, not whether the agent can operate the software to produce it.
- Globally representative — the benchmark is U.S. BLS–based.

## Implications for Harness Engineering

GDPval defines a **third evaluation axis** for agent harnesses:

| Axis | Benchmark | What It Measures |
|------|-----------|-----------------|
| Operate the machine | OSWorld [95] | Can the agent click, type, and navigate real software? |
| Ship the code | SWE-bench | Can the agent produce correct, tested code patches? |
| Produce the artifact | GDPval [96] | Can the agent create a professional-quality deliverable from heterogeneous inputs? |

For harness engineering, the key insight is that **optimal performance on GDPval requires different scaffolding than optimal performance on OSWorld or SWE-bench:**

- **Format rendering:** The model must produce files (XLSX, DOCX, PPTX, CAD) that render correctly. The paper's prompting ablation shows that self-render checks (generate → render to PNG → inspect → fix) significantly improve output quality. Harnesses must include rendering and self-inspection loops.
- **File input handling:** Reference files span many formats. The harness must parse, extract, and present file contents to the model in a way that preserves structure (spreadsheet formulas, slide layouts, document formatting). Lossy extraction degrades output.
- **Iterative refinement with expert review:** The 1.1–1.4× realized speedup (vs. 90× naive) implies that production harnesses should optimize the human review loop — make it fast for experts to identify issues, suggest fixes, and approve model outputs.
- **Long-horizon scoping:** The duration effect (win rates decline with task duration) and under-contextualized ablation suggest that harnesses need staged information discovery — present the model with the full context, let it scope the task, then generate — rather than truncating context upfront.

## Connections to Other Work

- **[95-osworld](95-osworld.md):** Orthogonal evaluation axis — OSWorld measures environment interaction; GDPval measures professional deliverable quality.
- **[21-llm-as-judge-trajectory-eval](21-llm-as-judge-trajectory-eval.md):** Expert pairwise grading is the validity anchor; the automated grader inherits LLM-judge biases.
- **[38-claw-eval](38-claw-eval.md):** Tool-rich container evaluation patterns — relevant for running models with file I/O and rendering pipelines.
- **[27-horizon-long-horizon-degradation](27-horizon-long-horizon-degradation.md):** Reinforced by GDPval's duration and under-context ablation results.
- **Panickssery et al. (2024):** LLM evaluator self-favoritism — relevant to the automated grader's bias patterns.
- **Acemoglu & Autor (2011):** Task-content decomposition used to validate digital occupation classification.
- **U.S. Bureau of Labor Statistics (O*NET, OEWS):** Occupational data underlying the benchmark.

## Key Takeaways

1. **1,320 tasks across 44 occupations × 9 GDP sectors.** Gold set: 220 tasks, publicly released. Expert-authored, O*NET-mapped, wage-imputed.
2. **Mid-40% win-or-tie (Claude 4.1) vs. ~39% strict-win (GPT-5)** — expert-graded, not saturated. Models are competitive on roughly half of professional tasks, strictly preferred on roughly 2/5.
3. **Naive model speed (90×) is misleading** — review + fallback collapses realized speedup to 1.1–1.4× at measured win rates. The gap is the difference between model capability and deployable value.
4. **File-type and duration effects are large.** Prompting + rendering checks yield multi-percentage-point lifts. Harness design matters as much as model version for professional output quality.
5. **Catastrophic tail risk (~3% of losses)** is under-modeled in ratio analyses but dominates expected cost in high-stakes domains.

## Deeper Analysis: What the Numbers Actually Mean for Harness Designers

The headline numbers (40% win-or-tie, 39% strict win) are deceptively simple. The real insights for harness engineering are in the distributional details:

**Sector heterogeneity is massive.** A harness that achieves 60% win rates on Retail Trade tasks may achieve 15% on Manufacturing tasks. The optimal model, prompting strategy, and scaffolding differ by sector. GDPval implies that production harnesses need **sector-specific evaluation suites** — the aggregate number is a headline; the sector breakdowns are what guide deployment decisions.

**Duration as a proxy for task complexity.** The finding that win rates decline with task duration (Figure 13) aligns with the long-horizon degradation documented in [27-horizon-long-horizon-degradation](27-horizon-long-horizon-degradation.md). Tasks taking professionals 4+ hours require sustained coherence that current models cannot maintain. For harness design, this means long tasks must be decomposed into shorter subtasks with explicit state handoffs — a single prompt for an 8-hour professional deliverable will produce worse results than 8 sequential prompts for 1-hour sub-deliverables with intermediate verification.

**The format rendering gap is a harness problem, not a model problem.** The paper's prompting ablation shows that explicit rendering checks (generate → render to PNG → inspect → fix) improve output quality substantially. This is pure harness engineering — the model is capable of producing good output, but the default pipeline loses quality in format translation. Harnesses must include rendering verification loops for any deployment producing formatted deliverables (PDFs, presentations, spreadsheets).

**Review cost dominates realized economics.** The 90× naive speedup collapsing to 1.1–1.4× realized speedup is the single most important number for business-case calculations. It means the harness's job is not just to maximize model output quality but to **minimize review cost** — make it fast for human experts to verify, correct, and approve model outputs. UX patterns for expert review (side-by-side diffs, one-click approvals, structured feedback templates) are as important as prompt engineering for realized ROI.

## References

1. Patwardhan, T. et al. (2025). *GDPval: Evaluating AI Model Performance on Real-World Economically Valuable Tasks.* arXiv:2510.04374v1.
2. U.S. Bureau of Labor Statistics, O*NET, OEWS, National Employment Matrix.
3. Federal Reserve Bank of St. Louis, FRED — value added by industry (GDP share).
4. Panickssery, A., Bowman, S. R., & Feng, S. (2024). *LLM evaluators recognize and favor their own generations.* arXiv:2404.13076.
5. Acemoglu, D., & Autor, D. H. (2011). *Skills, tasks and technologies.* Handbook of Labor Economics, 4.
6. OpenAI. Automated grading interface: `https://evals.openai.com`
