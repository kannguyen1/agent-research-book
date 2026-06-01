# 88 — Confidence-Driven LLM Router: Semantic Entropy as the Routing Signal

**Paper.** Tuo Zhang, Asal Mehradfar, Dimitrios Dimitriadis, Salman Avestimehr — *Leveraging Uncertainty Estimation for Efficient LLM Routing* — arXiv:2502.11021v1 [cs.NI] — 16 February 2025 — University of Southern California; Amazon AI.

**One-line definition.** A routing architecture that replaces human preference labels with **semantic entropy** (multi-sample, paraphrase-aware uncertainty clustering) as the training signal for a learned router, adding a normalized difference threshold to decide when escalation from weak to strong model is justified — and when both models are equally uncertain, deferring to the cheaper path.

## Why This Paper Matters

The routing literature has a three-generation arc, and this paper represents the third: **(1) Heuristic cascades** (FrugalGPT, 2023) run cheap-to-expensive models in sequence with hand-tuned scoring thresholds. **(2) Learned routers** (RouteLLM, 2024) train a binary classifier on Chatbot Arena human preferences — effective but bottlenecked by the cost and sparsity of human preference data. **(3) Calibration-based routers** (this work, 2025) derive routing labels from the models' own uncertainty structures, eliminating the need for external preference labels entirely.

The breakthrough insight is that human preference labels are not just expensive — they are **non-monotonic with scale**. The authors show in Figure 1 that adding more Arena training samples to RouteLLM can actually **degrade** routing efficiency, because human preferences contain noise, biases, and inconsistencies that a larger dataset amplifies rather than resolves. A routing signal derived from the model's own semantic self-consistency sidesteps this problem entirely: it measures something observable about each query-model pair (how "spread out" are the answer clusters in meaning space?) rather than relying on aggregate human taste.

The paper's evaluation framework also introduces a tighter coupling between routing decisions and output quality: they use **GPT-o1** as a judge scoring both correctness and reasoning precision, rather than relying on accuracy alone. This matters because two models can both be "correct" while differing sharply in the reliability of their reasoning — a dimension that accuracy-only metrics miss but that downstream agent systems depend on.

## Problem It Solves

**Three interconnected problems in LLM routing:**

1. **The human-label bottleneck.** RouteLLM's Chatbot Arena dataset required ~80K human pairwise judgments from LMSYS. Collecting equivalently sized preference datasets for each new model pair, domain, or deployment is economically infeasible. Human raters are slow, expensive (~$0.50–$2.00 per comparison at scale), and inconsistent — inter-annotator agreement on subjective quality judgments rarely exceeds 75–80%. A routing paradigm that does not require any human labels at all is architecturally preferable for deployments that iterate on models or serve diverse query distributions.

2. **The non-monotonicity of preference data.** The paper's Figure 1 is a striking empirical finding: for certain Arena-based router training setups, adding more training examples **decreases** routing quality. This inverts the standard ML assumption that more data monotonically helps. The authors attribute this to preference noise — as the training set grows, the router encounters increasingly contradictory preference signals (e.g., the same query submitted to different Arena battles receiving different win/loss labels due to rater variance, presentation order effects, or model nondeterminism). A signal derived from the model's internal uncertainty avoids this self-contradiction problem.

3. **The accuracy-confidence gap.** Two models can produce the same correct answer through very different reasoning paths — one confident and well-grounded, the other lucky but uncertain. A router trained only on accuracy labels treats these as equivalent. A router trained on semantic entropy distinguishes them: the confident model gets low SE, the lucky model gets high SE, and the router learns to prefer the confident one even when both pass accuracy checks. In agent systems that chain multiple LLM calls, this distinction is load-bearing — a "correct but uncertain" intermediate step propagates fragile reasoning downstream.

## Core Idea

For each query, draw **K stochastic samples** from both the strong model and the weak model. Cluster those samples into **meaning-equivalence classes** using a bidirectional natural language entailment (NLI) classifier — two paraphrases belong to the same cluster if they mutually entail each other. Compute **semantic entropy (SE)** over the cluster distribution: low SE means the model's samples all land in the same meaning bucket (tight, confident); high SE means they scatter across different meanings (uncertain, inconsistent).

The routing label is derived from a **normalized difference** δ_SE = (SE_weak − SE_strong) / SE_strong. Only when |δ_SE| exceeds a hand-tuned threshold τ is a "winner" assigned (to whichever model has lower SE). Otherwise, a **tie** is recorded. Ties are the mechanism's core insight: when both models are equally uncertain about a query, there is no reason to prefer the expensive one — route to the cheap model by default, and only escalate when the strong model is **demonstrably more confident in meaning space**.

This label set — {strong_wins, weak_wins, tie} — becomes the supervision for training a standard router head (Similarity-Weighted/Bradley–Terry, Matrix Factorization, MLP, or kNN). At inference time, the router is a single forward pass over the query embedding — no multi-sample generation, no NLI clustering, no SE computation. The expensive computation is amortized over the training set and paid once.

## Mechanism (Step by Step)

### (a) Semantic Entropy Computation (Training Only)

The paper adopts Kuhn et al.'s (ICLR 2023) formulation of semantic entropy, which differs critically from naive token-level entropy or log-probability-based uncertainty:

1. **Sample generation.** For a given query, generate K completions from a model (K typically 5–10 in their experiments). Use temperature > 0 to induce diversity.
2. **Bidirectional entailment clustering.** For each pair of completions (c_i, c_j), run a DeBERTa-large–style NLI model to check whether c_i entails c_j AND c_j entails c_i. If both directions hold, the two completions are meaning-equivalent and placed in the same cluster. This is stricter than unidirectional entailment and more semantically meaningful than surface-form similarity (e.g., BLEU, ROUGE, or embedding cosine).
3. **Cluster probability estimation.** For each meaning cluster C, estimate p(C|x) = (1/K) * Σ_i 1[c_i ∈ C]. This is the empirical frequency of the model landing in that meaning bucket.
4. **Semantic entropy.** SE(x) = −Σ_C p(C|x) * log p(C|x). This is Shannon entropy over the discrete meaning-cluster distribution. Low SE = tight clustering; high SE = scattered meanings.

The key property making SE superior to token-level alternatives: **paraphrase invariance.** A model that says the same thing 10 different ways has low SE despite high surface-form diversity. A model that says 2 contradictory things 5 times each has high SE despite lower surface-form diversity. SE measures what matters for routing: does the model have a coherent answer or is it guessing?

### (b) Normalized Difference and Thresholding

The raw SE values are model-specific (GPT-4 tends to have lower absolute SE than Mixtral due to training differences). The normalized difference corrects for this:

```
δ_SE = (SE_weak − SE_strong) / SE_strong
```

Division by SE_strong (not SE_weak) is intentional: it measures how much "worse" (more uncertain) the weak model is relative to the strong model's baseline. A positive δ_SE means the weak model is more uncertain; a negative value means the strong model is surprisingly more uncertain (rare but possible on niche queries).

**Threshold τ** is the critical hyperparameter:
- **High τ:** Only assign non-tie labels when models disagree sharply. This produces fewer but cleaner training labels, aligned with traditional accuracy-style "who is clearly better?" logic. Risk: too few labels for router training.
- **Low τ:** Assign labels for subtler disagreements. More training data but noisier — some "winner" assignments may reflect sampling variance rather than genuine model superiority.

The paper explicitly frames τ as trading sensitivity to fine-grained linguistic variation against alignment with accuracy-style judgments. In practice, τ ≈ 0.1–0.3 in their experiments, but the optimal value depends on the deployment's tolerance for false escalations vs. missed escalation opportunities.

### (c) Router Training on SE-Derived Labels

Once the training set has {winner_a, winner_b, tie} labels for each query, four router architectures are evaluated:

1. **Similarity-Weighted (SW) / Bradley–Terry.** Embed each query; at inference, compute cosine similarity to all training queries; aggregate weighted Bradley–Terry scores from similar neighbors. This is the most interpretable head but also the most expensive at inference (requires embedding lookup + neighbor search).
2. **Matrix Factorization (MF).** Learn low-rank embeddings for queries and models; predict win probability as σ(w_model^T · v_query). Fastest at inference but least expressive.
3. **MLP.** Feed query embedding through a small feedforward network; output win probability via sigmoid. Good speed-quality tradeoff.
4. **kNN.** Store all training embeddings; at inference, retrieve k nearest neighbors and majority-vote on their labels. Simple and effective but storage grows with training data.

The paper finds **no universal winner** — architecture choice interacts with task distribution. On MT-Bench, MF+judge augmentation achieves CPT(50%) of 13.4% (the best number in their comparison); on GSM8K, Confidence-Driven MF achieves the best CPT(50%) at 41.89%.

### (d) The Training Pipeline

Three phases:

**Phase 1 — Multi-sample generation.** For each of N = 12,247 training prompts (drawn from Natural Questions, TriviaQA, PopQA, and MAWPS), generate K samples from both GPT-4 (strong) and Mixtral-8x7B (weak). The training set size is intentionally matched to RouteLLM's to isolate the effect of label quality vs. data quantity.

**Phase 2 — SE-based labeling.** Cluster samples per model via bidirectional entailment; compute SE; apply δ_SE > τ rule; assign {winner, tie} labels. The resulting label distribution depends on τ: at τ = 0.2, roughly 60% of queries produce non-tie labels.

**Phase 3 — Router training.** Embed prompts (text-embedding-3-small or similar); train the chosen router head on the derived labels; evaluate with CPT and dollar cost.

### (e) Cost-Aware Evaluation: CPT and Dollars

**CPT(x%)** = minimum fraction of queries routed to the strong model needed to achieve x% of the quality gain from always using the strong model. Lower is better — it means the router recovers more of the strong model's benefit while sending fewer queries there.

At **CPT(80%)** on **MT-Bench**, the paper reports API costs: Random $4.06; TO-Router $3.88; RouteLLM $4.04; Confidence-Driven Router **$3.74** (lowest). This is the headline cost result — the router trained on SE-derived labels achieves the cheapest strong-model usage at a fixed quality target.

However, **CPT alone does not tell the full story.** On MT-Bench in Table 1, the numerically lowest CPT values belong to RouteLLM SW (CPT(50%) 27.31%, CPT(80%) 55.61%), not to the Confidence-Driven variants. But the Confidence-Driven router wins on **dollar cost at fixed CPT** and on **judge-assessed quality at fixed CPT** — a different optimization objective (cost-quality bundle, not CPT minimization). This distinction is important for harness designers: you must choose whether your primary constraint is the fraction of calls that hit the expensive model, or the total dollar spend and end-to-end quality of the system.

## The Calibration Philosophy

"Calibration" in this framework does not mean ECE (Expected Calibration Error) on token probabilities. It means something more operational: **τ sets the sensitivity of the routing boundary, and ties absorb borderline cases where no model is clearly better.** This is a design philosophy rather than a statistical property:

- Traditional calibration asks: "Are the model's confidence scores aligned with its empirical accuracy?"
- This paper's calibration asks: "At what uncertainty gap do we stop trusting the cheap model and pay for the expensive one?"

The answer is encoded in τ, which must be re-tuned when models change, when query distributions shift, or when the entailment classifier's behavior changes on new domains. This is **operational calibration** — a deployment-time knob, not a training-time property.

## Empirical Results

**Setup.** Strong: GPT-4 (gpt-4-0613); weak: Mixtral-8x7B; test: MT-Bench, GSM8K, MMLU.

**CPT and cost (Table 1).** Split by benchmark:

| Benchmark | Metric | Random | TO-Router | RouteLLM (best) | Confidence-Driven (best) |
|-----------|--------|--------|-----------|-----------------|--------------------------|
| MT-Bench | CPT(50%) | 49.0% | — | **27.31%** (SW) | 35.54% (MLP) |
| MT-Bench | CPT(80%) | 78.1% | — | **55.61%** (SW) | 63.53% (MF) |
| MT-Bench | Cost at CPT(80%) | $4.06 | $3.88 | $4.04 | **$3.74** |
| GSM8K | CPT(50%) | ~50% | — | 54.56% | **41.89%** (MF) |
| GSM8K | CPT(80%) | ~78% | — | 81.34% | **75.34%** (MF) |

**Judge quality (Table 2, GSM8K).** At matched CPT tiers, the Confidence-Driven router produces outputs that GPT-o1 judges as higher quality:

| CPT Tier | TO-Router | RouteLLM | Confidence-Driven |
|----------|-----------|----------|-------------------|
| CPT(50%) | 78.88 | 79.72 | **79.95** |
| CPT(80%) | 85.97 | 88.88 | **89.21** |

The consistent quality edge (small but present at every tier) suggests that SE-derived labels select for models that are not just correct but **confidently correct** — outputs with tighter meaning distributions that read as more authoritative and better-reasoned to a judge LLM.

## Variants and Ablations

**Router head architecture (Table 1).** On MT-Bench, MLP achieves the best CPT among Confidence-Driven variants (35.54% at CPT(50%)); on GSM8K, MF leads (41.89%). The interaction between head architecture and task is not fully explained — the paper treats it as an empirical tuning question.

**Uncertainty definitions (related but not ablated in-paper).** The paper uses semantic entropy exclusively. Alternative signals that could be studied: (i) mean token log-likelihood (simpler but paraphrase-sensitive), (ii) self-consistency without semantic clustering (catches fewer meaning-level disagreements), (iii) MARS-style response-assessment scorers (Bakman et al., 2024), and (iv) verifier-first gating where an external correctness check replaces uncertainty entirely. The authors argue SE is the right signal because it directly measures what routers need to know — "does this model have a coherent answer?" — but acknowledge that a systematic comparison of uncertainty estimators for routing is future work.

**τ sensitivity.** The paper reports that τ must be co-tuned with the router head and the task distribution. Too low and ties vanish — the router is forced to make winner/loser calls where models are indistinguishable, injecting noise. Too high and too few non-tie labels remain, starving the router of training signal. A practical rule of thumb from their experiments: aim for 40–60% of training queries to produce non-tie labels.

## Failure Modes and Limitations

**1. Overconfident but wrong — the fundamental weakness.** SE measures diversity in meaning space, not ground-truth correctness. A model that confidently and consistently produces the **same wrong answer** has low SE and will never trigger escalation. This is the same pathology that affects all confidence-based dispatch systems without external verifiers. In agent harnesses, this means SE-based routing must be **complemented by verification** — a downstream tool execution check, a factuality validator, or a human-in-the-loop gate for high-stakes decisions. SE tells you the model is confident; it does not tell you the model is right.

**2. Entailment classifier domain sensitivity.** The bidirectional NLI model (DeBERTa-large–style) that performs meaning clustering is itself a trained classifier with domain-specific behavior. On medical, legal, or highly technical text, entailment boundaries shift — statements that an NLI model treats as equivalent in open-domain text may be meaningfully different in a specialist context, and vice versa. This means the SE values and the resulting routing labels are only as reliable as the entailment model is on the target domain. For deployment in specialized verticals, the entailment model must be fine-tuned or validated on in-domain paraphrase pairs.

**3. Tie overuse / underuse.** τ is a single global threshold but the optimal "decide vs. tie" boundary almost certainly varies by query type. Factual questions with clear answers may benefit from a lower τ (models either know or don't); opinion or creative questions may need a higher τ (legitimate disagreement in meaning space). A static τ is a coarse approximation.

**4. Training cost.** K samples from two models per training query is expensive. For 12K queries with K=10, that is ~240K LLM calls (120K from the strong model, 120K from the weak) plus ~12K × K² entailment checks for clustering. This is a one-time training cost, but it is substantial — comparable to collecting a modest human preference dataset, which partially undermines the "no human labels" selling point. The advantage is not zero cost but **label quality and consistency**: once paid, the SE labels are deterministic (same model + same samples → same labels), whereas human labels have irreducible inter-rater variance.

**5. Text-only scope.** The paper explicitly limits itself to text routing. Multimodal uncertainty (images, audio, video) requires different clustering primitives — you cannot run bidirectional entailment on a generated image. VLMs and multimodal agents need uncertainty estimators that operate in their native modality spaces.

**6. Router inference overhead not profiled.** The paper does not report the latency or throughput cost of the router head at production QPS. For the heavier architectures (SW with embedding lookup and neighbor search), router inference could add meaningful latency to every query. At high throughput, this overhead must be measured against the savings from routing cheap queries to the weak model.

## When to Use, When Not

**Use when:**
- You can afford K > 1 samples per query from both models during a one-time training phase (or you have a distilled surrogate that approximates SE cheaply).
- Your quality constraint is measurable by LLM-as-judge or task-specific metrics, not just accuracy — the router's quality edge shows up in judge scores.
- Your failure profile is "sometimes the small model is lost in hypothesis space" (high SE, good candidate for escalation) rather than "the small model silently hallucinates a single line" (low SE on wrong answer, SE routing won't help).
- You deploy in an edge-cloud setting where the cost of cloud escalation is high and the value of avoiding it is measurable.

**Avoid when:**
- Multi-sample generation at inference is unacceptable (SE computation is training-only, but if you ever need to re-train the router, you pay the multi-sample cost again).
- The entailment classifier is unreliable on your domain (low-resource languages, highly technical jargon, creative/narrative text where entailment is ill-defined).
- Regulatory settings require an auditable, rule-based escalation policy without learned routing on top of uncertainty-derived ties. SE-derived labels produce a black-box router; explaining why a specific query was routed to the strong model requires pointing at δ_SE and τ, which is interpretable but not as simple as a fixed rule.
- Your weak model has near-zero SE on most queries (very confident, very wrong) — the router will never escalate and you will silently serve bad answers.

## Implications for Harness Engineering

This paper completes the three-generation routing arc in this corpus:

| Generation | Paper | Label Source | Key Limitation |
|------------|-------|-------------|----------------|
| 1. Heuristic | FrugalGPT [86] | Hand-tuned scoring + thresholds | Manual design per task |
| 2. Learned | RouteLLM [87] | Human preferences (Arena) | Expensive, non-monotonic |
| 3. Calibration | Confidence-Driven [88] | Model self-uncertainty (SE) | Requires multi-sample training, entailment dependency |

For harness engineering, the key insight is **where in the stack the routing decision should live**:

- **Upstream of the verifier:** SE-based routing answers "is the cheap model already sharp in meaning space?" before any verification happens. This is the natural place for it — as a **pre-verification filter** that reduces the load on more expensive downstream checks.
- **Downstream of the router:** A verifier/evaluator answers "is the chosen output actually true?" This is a separate concern and should remain a separate module. SE-based routing does not replace verification; it reduces how often verification needs to run on expensive model outputs.

**Production composition:** SE-based tiering → weak model output → verifier check → if verification fails AND the failure pattern suggests the weak model was uncertain (retrospective SE check), escalate to strong model. This is a two-stage architecture: routing reduces expected cost, verification catches the residual errors that routing misses.

**Observability requirements:** Expose SE features, τ, and router head predictions in monitoring dashboards. Track the fraction of queries that produce ties (should be stable for a given τ and query distribution — a sudden spike in ties suggests distribution shift). Track the correlation between SE and downstream verification failures (if the router is working, routed-to-weak outputs that fail verification should have had high SE at training time). When models are upgraded, re-run the SE labeling pipeline and re-train the router — SE values are not comparable across model versions.

## Connections to Other Work

- **[86-frugalgpt](86-frugalgpt.md), [87-routellm](87-routellm.md):** Same multi-expert routing problem, three different label sources. FrugalGPT uses hand-tuned scoring; RouteLLM uses human preferences; this paper uses model self-uncertainty. The arc is toward cheaper, more scalable label generation.
- **[11-verifier-evaluator-loops](11-verifier-evaluator-loops.md):** Verifiers are the downstream complement to SE-based routing. SE answers "should I pay for the expensive model?"; verifiers answer "is the answer actually correct?" The two are independent and should be composed.
- **Kuhn et al. (ICLR 2023):** The semantic entropy formulation used here. Kuhn et al. developed SE for uncertainty estimation in NLG; this paper repurposes it as a routing signal. The key adaptation is the normalized difference δ_SE and the tie mechanism, which convert an uncertainty measure into a comparative label.
- **Edge-cloud deployment literature:** The paper explicitly targets edge-cloud settings where a small on-device or edge model handles most queries and a cloud frontier model handles the hard ones. This is the same architecture as Apple Intelligence, Samsung Gauss, and other on-device/cloud hybrid deployments.

## Key Takeaways

1. **Semantic entropy** (clustered, paraphrase-aware multi-sample analysis) is a trainable, comparable stand-in for "which model to trust" — cheaper and more consistent than human preference labels at scale.
2. **Normalized difference δ_SE + threshold τ** implements a hysteresis-like "only decide when models disagree in meaning-space spread" policy. Ties default to the cheap model — the mechanism is cost-aware by construction.
3. **Lowest API cost at CPT(80%) on MT-Bench ($3.74)** and **highest judge scores at matched CPT tiers on GSM8K** — the router optimizes a cost-quality bundle, not CPT alone. CPT minimization favors RouteLLM SW in some cells, but total cost and output quality favor the SE-trained router.
4. **Low SE does not equal correctness.** A confidently wrong model has low SE and will never be escalated. This is the fundamental limitation of all confidence-based routing. Compensate with verification, tool execution checks, or human oversight for high-stakes outputs.
5. **The router is not the verifier.** SE-based routing should live upstream of verification in the agent stack. It is a cost-optimization lever, not a safety lever.

## References

1. T. Zhang, A. Mehradfar, D. Dimitriadis, S. Avestimehr. *Leveraging Uncertainty Estimation for Efficient LLM Routing.* arXiv:2502.11021, 2025.
2. L. Kuhn, Y. Gal, S. Farquhar. *Semantic Uncertainty: Linguistic Invariances for Uncertainty Estimation in Natural Language Generation.* ICLR 2023.
3. I. Ong et al. *RouteLLM: Learning to Route LLMs with Preference Data.* arXiv:2406.18665, 2024. ICLR 2025.
4. D. Stripelis et al. *TensorOpera Router (TO-Router): A Multi-Model Router for Efficient LLM Inference.* EMNLP 2024.
5. L. Chen, M. Zaharia, J. Zou. *FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance.* arXiv:2305.05176, 2023.
6. W.-L. Chiang et al. *Chatbot Arena.* arXiv:2403.04132, 2024.
7. A. Mehradfar et al. Dataset `uncertainty_0.1` on HuggingFace: `AsalMehradfar/uncertainty_0.1`.
