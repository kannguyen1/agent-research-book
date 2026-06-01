# 97 — Qwen2.5-Math PRM: Lessons in Building Process Reward Models

**Paper.** Zhenru Zhang, Chujie Zheng, Yangzhen Wu, Beichen Zhang, Runji Lin, Bowen Yu, Dayiheng Liu, Jingren Zhou, Junyang Lin — *The Lessons of Developing Process Reward Models in Mathematical Reasoning* — arXiv:2501.07301 — Qwen Team, Alibaba Group — 2025 (v2: 5 Jun 2025). Models: [Qwen2.5-Math-PRM-7B](https://hf.co/Qwen/Qwen2.5-Math-PRM-7B), [Qwen2.5-Math-PRM-72B](https://hf.co/Qwen/Qwen2.5-Math-PRM-72B).

**One-line definition.** A practitioner report on what works (and does not) when training process reward models (PRMs) for mathematical reasoning: Monte Carlo (MC) rollouts produce value estimators, not step-verifiers; LLM-as-judge labels improve step identification but not Best-of-N; the consensus filter (keep only examples where MC and judge agree on the first error location) is the practical recipe — retaining ~40% of data while improving both prm@8 and ProcessBench F1; and released 7B/72B PRMs achieve 67.6/69.3 prm@8 and 73.5/78.3 ProcessBench F1.

## Why This Paper Matters

Process reward models are becoming critical infrastructure for agent systems. Search, tree expansion (MCTS, Tree-of-Thoughts), and preference optimization (RLHF, DPO) all need per-step value signals to prune, select, and learn. A PRM should answer: "Is this reasoning step correct?" — a fundamentally different question than "Will this reasoning chain eventually reach the right answer?" (which is what outcome reward models, or ORMs, answer).

The paper's central empirical finding is that the most common PRM training recipe — Math-Shepherd–style Monte Carlo estimation — systematically produces **value models, not verifiers.** An MC-trained PRM learns to predict "will this step lead to the correct final answer?" rather than "is this step logically valid?" This distinction matters enormously for deployment: a value model is useful for Best-of-N selection (ranking complete solutions); a verifier is useful for step-level intervention (stopping a bad reasoning chain mid-way, guiding tree search, or providing feedback to a student). Using a value model where a verifier is needed causes silent failures — the PRM approves incorrect intermediate steps that happen to correlate with correct final answers in the training distribution.

The paper's second major contribution is the **consensus filter** — a practical, inexpensive technique for improving PRM training data quality without requiring expensive human annotation. By combining two noisy but complementary label sources (MC estimation and LLM-as-judge) and keeping only examples where they agree on the first error location, the paper achieves better results with 40% of the data. This is a generalizable data-cleaning pattern applicable beyond PRMs to any setting with multiple noisy annotators.

## Problem It Solves

**1. Label scale vs. quality tradeoff.** Human annotation (PRM800K) produces high-quality step labels but does not scale — ~264K examples cost significant human effort. MC estimation (Math-Shepherd) scales to millions of examples automatically but produces labels that are noisy and semantically different from human correctness judgments. The paper quantifies this tradeoff: MC labels on 860K examples achieve prm@8 65.9 (better than human labels at 64.9) but ProcessBench F1 40.1 (worse than human labels at 56.5). There is a **metric inversion** — the "best" training data depends on what you are optimizing for.

**2. Best-of-N is a biased evaluation lens for PRMs.** If the policy model often produces right answers with wrong derivations — 5.1% on GSM8K, rising to 43.4% on Omni-MATH in the paper's manual study — a PRM that correctly penalizes those wrong derivations loses BoN credit. The BoN selector picks the highest-scoring solution; if the highest-scoring solution is a wrong-derivation-right-answer one, the PRM is "wrong" by BoN metrics even though it correctly identified the derivation as flawed. Conversely, a PRM that is lenient on wrong derivations inflates BoN by tolerating "lucky" wrong-process solutions.

**3. MC-trained PRMs drift toward outcome reward behavior.** The paper's Figure 8 shows that many public PRMs concentrate 40–54% of their minimum scores on the final answer step — meaning the PRM is effectively judging the whole solution by its last token, behaving like an ORM. This is rational under MC training (the final step is the best predictor of final answer correctness) but defeats the purpose of a process model.

**4. Scoring rule mismatch.** For MC-trained PRMs, using the last-step score for BoN works best (because MC estimates are dependent across steps — later steps carry more information about final correctness). For human- or judge-trained PRMs, using the product or minimum of step scores works best (because each step judgment is intended to be independent). Using the wrong aggregation rule silently changes what you optimized — an MC-trained PRM evaluated with product-of-scores will underperform the same model evaluated with last-step score, and vice versa.

## Core Idea

A PRM should implement **deterministic step correctness** — "is this reasoning step logically valid given the preceding steps?" MC estimation instead estimates **rollout value** — "from this step, what is the probability of eventually reaching the correct answer?" The gap between these two definitions is the source of most PRM pathologies documented in the paper.

The solution is not to abandon MC estimation (it scales) or to rely solely on human annotation (it doesn't scale), but to **combine complementary noisy signals and filter for agreement.** The consensus filter: generate MC labels AND LLM-as-judge labels for each step in each training example. Keep only examples where the two methods agree on the **index of the first incorrect step.** This filter retains ~40% of the original data (~350K from 860K) and the resulting PRM outperforms models trained on either signal alone on both prm@8 and ProcessBench.

After filtering, use **hard binary labels** (step is correct or incorrect) rather than soft labels (empirical success rate). The paper shows that hard labels markedly outperform soft labels after consensus filtering (they are nearly tied before filtering). Soft labels smear deterministic correctness with stochastic completion frequencies — a step that is actually correct might get a soft score of 0.7 because the completion model happened to produce wrong answers from that step in 30% of rollouts.

## Mechanism (Step by Step)

### (a) Data Construction: Three Annotation Strategies

**MC Estimation (Math-Shepherd style):**
1. For each question, collect 6–8 complete solutions from the policy model (Qwen2/Qwen2.5-Math-Instruct, 7B/72B).
2. Split each solution into steps (on `\n\n` boundaries).
3. For each step in each solution, run 8 independent completions from that step forward using the policy model.
4. **Hard label:** Any completion reaches the gold answer → step is "correct" (positive).
5. **Soft label:** Empirical success rate = (# completions reaching gold answer) / 8.
6. Truncate after the first incorrect step (all subsequent steps are also marked incorrect).

The paper uses 860K in-house MC examples (vs. Math-Shepherd's 440K). More MC data helps prm@8 (65.9 vs. 64.3) and ProcessBench F1 (40.1 vs. 28.9), but ProcessBench remains far below human annotation levels.

**Human Annotation (PRM800K):**
~264K examples after deduplication. Produces the best ProcessBench F1 (56.5) but the worst prm@8 (64.9) in the 264K run. Human annotators judge step correctness, not eventual answer correctness — which is why human labels excel at ProcessBench (step identification) but underperform on BoN (where eventual answer correctness is what matters).

**LLM-as-Judge:**
Qwen2.5-72B-Instruct scores each step using a structured template (Appendix C of the paper). On the same 860K trajectories, achieves prm@8 65.3 (below MC 65.9) but ProcessBench F1 46.5 (above MC 40.1). Judge labels are better at step identification than MC, worse at BoN optimization — the same inversion pattern as human labels, but with a smaller gap.

### (b) The Consensus Filter

The filter's logic is simple but effective:

```python
def consensus_filter(samples):
    """
    For each sample (question, solution steps, gold answer),
    compute MC labels and judge labels for each step.
    Keep only samples where MC and judge agree on the
    INDEX of the first incorrect step.
    """
    kept = []
    for s in samples:
        i_mc = first_error_index(s.mc_label_per_step)
        i_j = first_error_index(s.judge_label_per_step)
        if i_mc == i_j:       # Agreement on WHERE the error is
            kept.append(s)
    return kept   # ~40% of original 860K samples retained
```

**Why it works:** MC estimation is good at identifying which solutions eventually reach the right answer (outcome signal). LLM-as-judge is good at identifying which steps look logically valid (process signal). When they agree on the error location, it is likely that the step is genuinely wrong — the outcome and process signals converge. When they disagree, at least one signal is noisy — discard rather than resolve.

**Scale-up behavior:** At 3M MC examples → consensus filter → 1.5M kept. The filter scales linearly — 40% retention is consistent across data sizes in the paper's experiments. Post-filter PRMs trained on 1.5M consensus examples outperform models trained on 3M unfiltered examples — quality beats quantity when the filter removes noisy labels.

### (c) PRM Model Architecture

- **Base model:** Qwen2.5-Math-7B/72B-Instruct.
- **Modification:** Replace the LM head with a small scalar head (two linear layers).
- **Scoring:** Each step is treated as a span; the PRM produces a score on the last token of each step.
- **Response-level score (for BoN):** Product of step scores (for judge/human-trained models); last-step score (for MC-trained models, per the paper's scoring rule findings).
- **ORM baseline:** A separate Qwen2.5-Math-RM-72B that scores the entire response at once.

### (d) Loss Formulations

- **Primary release configuration:** Binary cross-entropy on the terminal token of each step, using hard (0/1) step labels, trained on consensus-filtered data.
- **Preliminary MC experiments:** Also tested MSE for soft targets. Abandoned in favor of hard labels after consensus filtering.
- **Threshold sensitivity (Figure 5):** For raw (unfiltered) MC data, the threshold for defining a "positive" step matters. The strictest threshold (any completion hits answer = positive, i.e., 0/8 threshold for negative) works best. Any stricter threshold (1/8, 2/8, ..., 7/8 completions must hit answer) **hurts** both prm@8 and ProcessBench — being more conservative about labeling steps as correct reduces training signal without improving label quality.

### (e) Best-of-N vs. Majority Vote

- **pass@8 (oracle upper bound):** 74.7 average across seven math benchmarks.
- **maj@8 (majority vote):** 66.2.
- **Qwen2.5-Math-PRM-7B prm@8:** **67.6** — +1.4 over maj@8, beats maj@8 on all seven tasks.
- **Qwen2.5-Math-PRM-72B prm@8:** **69.3** — still far from pass@8 (74.7), indicating large remaining headroom.

The gap between prm@8 (69.3) and pass@8 (74.7) is the paper's explicit frontier — even the best open PRM leaves ~5.4 points of potential BoN gain on the table. This is the motivation for continued PRM research.

### (f) The Trap: Single-Metric Optimization Hides Regression

The paper's most important methodological contribution is demonstrating that optimizing for one metric (prm@8) can silently regress another (ProcessBench F1):

| Data Source | prm@8 | ProcessBench F1 |
|------------|-------|-----------------|
| MC (860K) | **65.9** (best) | 40.1 (worst) |
| LLM-as-judge (860K) | 65.3 | 46.5 |
| Human (264K) | 64.9 (worst) | **56.5** (best) |
| Consensus (350K) | ~66+* | ~46+* |

*Post-filter numbers are estimated from Figure 2 — the paper shows consensus PRMs matching full-judge ProcessBench F1 while beating unfiltered MC on both metrics.

**The implication:** A research team optimizing only prm@8 would choose MC labels and conclude their PRM is state-of-the-art. But that PRM would have ProcessBench F1 of 40.1 — nearly useless for step-level error detection in practice. The paper's prescription: always report both BoN (response-level) and ProcessBench (step-level) metrics, and always test on the hard subset (right answer, wrong derivation) where the distinction between value models and verifiers is most visible.

## Empirical Results

### BoN Performance (Table 3, prm@8, mean over 7 benchmarks)

| Data Construction | # Samples | Avg. prm@8 |
|-------------------|----------|------------|
| MC (Math-Shepherd) | 440K | 64.3 |
| MC (Qwen in-house) | 860K | **65.9** |
| LLM-as-judge (Qwen) | 860K | 65.3 |
| Human (PRM800K) | 264K | 64.9 |

### ProcessBench F1 (Table 4, mean over GSM8K/MATH/OlympiadBench/Omni-MATH)

| Method | # Samples | Avg. F1 |
|--------|----------|---------|
| MC (Math-Shepherd) | 440K | 28.9 |
| MC (Qwen in-house) | 860K | 40.1 |
| LLM-as-judge (Qwen) | 860K | 46.5 |
| Human (PRM800K) | 264K | **56.5** |

### Released Models

| Model | Avg. prm@8 | Avg. ProcessBench F1 |
|-------|------------|----------------------|
| maj@8 baseline | 66.2 | — |
| Qwen2.5-Math-PRM-7B | **67.6** | **73.5** |
| Qwen2.5-Math-PRM-72B | **69.3** | **78.3** |
| o1-mini (judge, not PRM) | — | 87.9 |
| GPT-4o-0806 | — | 61.9 |
| Qwen2.5-Math-7B-PRM800K | 64.9 | 56.5 |

### Hard Case Detection (Table 5, MATH subset: right answer, wrong derivation)

Most open PRMs detect <50% of cases where the answer is correct but the reasoning is wrong. Qwen2.5-Math-PRM-72B reaches **76.6%** — substantially better than other open models but still missing nearly a quarter of wrong-reasoning cases. o1-mini achieves 87.9% ProcessBench F1, suggesting frontier proprietary models have significantly better step-level verification.

## Variants and Ablations

**MC scale:** 860K (Qwen) vs. 440K (Math-Shepherd) — both prm@8 and ProcessBench F1 improve with the larger corpus, but the ProcessBench gains are modest (40.1 vs. 28.9 — still far below human).

**Soft vs. hard labels on MC data:**
- Pre-consensus-filter: Nearly identical performance. Soft and hard labels are equally noisy.
- Post-consensus-filter: **Hard labels substantially beat soft** on both metrics. The consensus filter removes the label noise that made soft and hard tied; what remains is better captured by deterministic correct/incorrect labels than by stochastic success rates.

**3M → 1.5M filtered:** The hard-vs-soft gap widens at scale (Figures 3–4). Consensus benefits both label types, but the benefit is larger for hard labels — at scale, soft labels systematically underestimate step correctness for steps where the completion model is weak.

**MC threshold sweep (3M unfiltered):** Any threshold above 0/8 for a positive step hurts (Figure 5). Being more conservative about labeling steps as correct does not improve label quality — it only reduces training data.

**Scoring rule for BoN (Figure 9):**
- MC-trained PRMs: **Last-step** score correlates best with BoN performance. This is because MC estimates at different steps are not independent — later steps carry strictly more information about final correctness.
- Human/judge-trained PRMs: **Product** or **minimum** of step scores works best. These steps are intended to be independent correctness judgments.
- Using the wrong rule silently changes what you optimized. An MC-trained PRM with product-of-scores for BoN will underperform the same model with last-step score.

## Failure Modes and Limitations

**Gap to pass@8.** Even the best prm@8 (69.3, 72B) is far from pass@8 (74.7) — ~5.4 points of headroom. The paper acknowledges this explicitly as a limitation.

**Open RL recipes unexplored.** "Best practices for utilizing PRMs in RL" are not studied. PRMs are demonstrated for BoN selection and step identification, but their use as reward models for RL training (PPO, GRPO) is left as future work.

**Human + weak supervision curriculum unexplored.** Merging the consensus pipeline with more human data in a curriculum (human labels for the hardest cases, consensus labels for the rest) is suggested but not tested.

**Proprietary ceiling.** o1-mini achieves 87.9 ProcessBench F1 vs. 78.3 for the 72B PRM. Frontier proprietary models maintain a significant lead on step-level verification. Whether this gap is due to model scale, training data, or architecture is unknown.

**BoN as sole fitness encourages outcome drift.** Optimizing only prm@8 causes PRMs to weight final steps heavily (Figure 8: many public PRMs have 40–54% of minimum scores on the last step). The PRM becomes an ORM in practice — it judges solutions by their final answer, not by intermediate correctness. This is optimal for BoN but defeats the purpose of a process model for step-level intervention.

**Consensus filter assumes complementary error models.** The filter works because MC and LLM-as-judge make different types of errors. If both annotation sources share a systematic bias (e.g., both tend to miss a particular class of logical errors), the consensus filter amplifies rather than removes the bias. The paper does not analyze the correlation structure of errors between the two sources.

## When to Use, When Not

**Use a PRM with consensus-filtered training when:**
- You need search-time pruning in math-style chains of reasoning.
- You need step-level auditing or feedback (ProcessBench-style evaluation matters to your use case).
- You can pay for both MC and judge annotation during development — the consensus filter requires both.
- You evaluate on both BoN AND ProcessBench — not just prm@N.

**Use last-step BoN scoring (value-model semantics) when:**
- You must use an MC-estimated model and cannot afford consensus filtering.
- Your only deployment need is Best-of-N selection of complete solutions.
- You accept that the PRM will behave like an ORM in practice.

**Do not:**
- Trust prm@N alone as a measure of PRM quality — it hides regression on step identification.
- Expect MC-trained PRMs to perform reliable step-level intervention without consensus filtering or human calibration.
- Use product-of-scores for MC-trained models or last-step for human-trained models — the scoring rule must match the training semantics.

## Implications for Harness Engineering

PRMs are **harness-time evaluator infrastructure.** Multi-step agent systems need per-step scores aligned with environment verifiers, not just final reward. The paper's lessons directly inform harness design:

- **[11-verifier-evaluator-loops](11-verifier-evaluator-loops.md):** Outcome RMs are not interchangeable with process verifiers. When policies can get lucky (right answer, wrong reasoning), only a process verifier catches the error. Harnesses using ORMs for step-level decisions are silently vulnerable.
- **[21-llm-as-judge-trajectory-eval](21-llm-as-judge-trajectory-eval.md):** LLM-as-judge labels are cheap but not equivalent to MC or human labels. The consensus filter shows how to combine them — disagreement drives filtering, not resolution by trusting one source.
- **[15-tree-of-thoughts-lats](15-tree-of-thoughts-lats.md):** A value-flavored PRM misprioritizes search branches when completion luck differs from local validity. If your tree search uses a PRM trained with MC labels and product-of-scores, you may be pruning the wrong branches.
- **[18-chain-of-verification-self-refine](18-chain-of-verification-self-refine.md):** Refinement needs process signal — knowing which step was wrong, not just that the final answer was wrong. BoN-only training drifts PRMs toward final-step weighting, making them useless for refinement.

**Data hygiene principle:** Annotation source and BoN scoring rule can invert which checkpoint looks best. Always evaluate PRMs on both response-level (BoN) and step-level (ProcessBench) metrics, including the hard subset where answer correctness and reasoning correctness diverge.

## Connections to Other Work

- **PRM800K (Lightman et al., 2023):** Human-annotated process supervision data — the gold standard for step verification, but doesn't scale.
- **Math-Shepherd (Wang et al., 2024):** MC-based automatic PRM data generation — scales but produces value models, not verifiers.
- **ProcessBench (Zheng et al., 2024):** The step-level evaluation benchmark used throughout the paper — essential for distinguishing verifiers from value models.
- **ORM vs. PRM literature:** The paper provides the clearest empirical characterization of when and why PRMs trained as ORMs (via MC) behave differently from PRMs trained as verifiers (via human or consensus labels).
- **Eurus (Yuan et al., 2024):** Implicit PRM line — models trained with preference optimization that develop step-level evaluation capabilities without explicit step labels.

## Key Takeaways

1. **MC labels push PRMs toward value-model behavior** — strong BoN, weak step identification. **Human labels** do the reverse. **Consensus filtering** finds a middle ground that improves both metrics.
2. **Consensus on first-error index** retains ~40% of data (~350K from 860K), lifts both prm@8 and ProcessBench vs. raw MC.
3. **Hard labels after filtering beat soft.** Raw MC threshold 0/8 for positive steps beats stricter thresholds (Figure 5).
4. **Report both BoN and ProcessBench** (and the hard subset: right answer, wrong derivation). Scoring rule: last-step for MC-trained, product/min for judge/human-trained (Figure 9).
5. **Qwen2.5-Math-PRM-7B/72B:** prm@8 67.6/69.3, ProcessBench F1 73.5/78.3. Still 5.4 points below pass@8 (74.7); still 9.6 points below o1-mini on ProcessBench (87.9).

## References

- Zhang et al. (2025). *The Lessons of Developing Process Reward Models in Mathematical Reasoning.* arXiv:2501.07301v2.
- Lightman et al. (2023). *Let's Verify Step by Step.* (PRM800K)
- Wang et al. (2024). *Math-Shepherd: Verify and Reinforce LLMs Step-by-Step without Human Annotations.*
- Zheng et al. (2024). *ProcessBench: Identifying Process Errors in Mathematical Reasoning.*
- Qwen2.5-Math (Qwen Team, 2024). Base model family.
