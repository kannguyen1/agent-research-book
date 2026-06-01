# Model Routing & Economics Papers -- Individual Deep Analysis

> **Coverage:** 8 papers -- RouteLLM, BEST-Route, FrugalGPT, Knowledge Access, Diffusion LM Warning, SLM Agents, Self-Challenging Agents, MATA
> **Lyra Workstreams:** Section 4.5 Model Router + Section 4.21 Economics + Cross-cutting: Section 4.2 Memory, Section 4.3 Skills, Section 4.6 Self-Evolution
> **Target:** ~400 lines. Deep analysis per paper: core innovation, key results, Lyra adoption strategy.
> **Last updated:** 2026-06-01

---

## Paper Overview Table

| # | Paper | ID | Venue | Category | Routing/Saving Signal |
|---|-------|----|-------|----------|-----------------------|
| 1 | RouteLLM | 2406.18665 | ICLR 2025 | Binary Router | Preference data + cost threshold |
| 2 | BEST-Route | 2506.22716 | ICML 2025 | Difficulty Router | Difficulty estimate + #samples budget |
| 3 | FrugalGPT | 2305.05176 | Stanford 2023 | Cascade Router | Confidence score + cheapest-first |
| 4 | Knowledge Access > Size | 2603.23013 | 2026 | Memory Router | Memory cache hit → cheap model |
| 5 | Bitter Lesson: Diffusion LMs | 2601.12979 | Jan 2026 | Negative / Blocker | Diffusion fails agentic → blocklist |
| 6 | SLMs Future of Agentic AI | 2506.02153 | NVIDIA 2025 | Heterogeneous System | SLM for routine, LLM for complex |
| 7 | Self-Challenging Agents | 2506.01716 | Meta/Berkeley 2025 | Self-Training | Agent generates own eval problems |
| 8 | MATA | 2602.09642 | SNU Feb 2026 | Multi-Agent TableQA | SLM ensemble minimizes LLM calls |

---

## 1. RouteLLM: Reference Routing Framework

**Paper:** arXiv:2406.18665 | **Authors:** Isaac Ong, Amjad Almahairi, Vincent Wu, Wei-Lin Chiang, Tianhao Wu, Joseph E. Gonzalez, Waleed Kadous, Ion Stoica | **Affiliation:** LMSYS / UC Berkeley / Anyscale / Canva | **Venue:** ICLR 2025

### Core Innovation

RouteLLM introduces a **binary router** trained on Chatbot Arena human-preference data (~80K battles, ~65K usable pairs). The router predicts P(win_strong | query) and applies a cost threshold alpha to decide: strong model or weak model. The key insight is that preference data (which model humans preferred for a given query) is a valid proxy for routing signal -- you do not need ground-truth (query, correct_answer) labels.

Four router head architectures, each offering different cost/accuracy tradeoffs:
- **Similarity-Weighted (SW):** Bradley-Terry model with cosine-weighted neighbors in embedding space. Heavy per-query compute (embeddings + optimization), highest accuracy.
- **Matrix Factorization (MF):** Learned embeddings for models and queries via dot-product. Fast inference, good accuracy after augmentation.
- **BERT-Base:** CLS token to sigmoid. Standard classifier, moderate compute.
- **Causal LLM (Llama 3 8B):** Adds label tokens, softmax over win/tie/loss. Heaviest router inference but most nuanced.

Three data augmentation strategies to supplement sparse Arena preferences:
- **D_gold:** MMLU validation labels (~1500 MCQ), bridging to knowledge-intensive tasks.
- **D_judge:** GPT-4 judge labels on Nectar (~120K pairs, ~$700). Largest quality lift.
- **Contamination control:** Evals decontaminated; routers tested on held-out tasks.

### Key Results

- **MT-Bench (LLM-judge):** MF router with Arena + D_judge augmentation achieves CPT(50%) = 13.4% (only 13.4% of queries need GPT-4 to recover 50% of the strong-weak quality gap). Random baseline CPT(50%) = 49.0%.
- **APGR (Area under PGR-Cost curve):** 0.802 for MF+D_judge vs 0.50 for Random. APGR integrates quality recovery across all cost budgets.
- **MMLU:** Arena-only training underperforms random on knowledge tasks; adding D_gold lifts SW to CPT(50%) = 35.4%, APGR = 0.603.
- **GSM8K:** D_judge augmentation best; Causal router CPT(50%) = 33.6%, APGR = 0.622.
- **Router inference cost:** MF $3.32/M requests (L4 GPU), BERT $3.19/M, Causal $5.23/M. SW $39.26/M (CPU). All negligible vs downstream LLM generation cost (~0.4% overhead for GPT-4).
- **Zero-shot model pair swapping:** Router trained on GPT-4/Mixtral pairs transfers to Claude 3/Llama 3.1 pairs without retraining -- query-centric signal, not model-ID memorization.
- **Cost-quality frontier:** Sweeping alpha traces a full Pareto curve. Users pick operating point by dialing alpha.

### Lyra Adoption Strategy

- **Foundation for Lyra Router (P0):** Binary routing pattern: for every Lyra sub-agent call, predict P(success_strong | task) and route accordingly. Four head architectures give operational flexibility -- MF for high-throughput fleet routing, SW for high-stakes planning tasks.
- **Per-task-type alpha profiles:** Coding tasks may route 40% to Opus, summarization tasks 5% to Opus, research tasks 30% to Opus. Different alpha per task category, tuned from Lyra's own trajectory logs.
- **Lyra-as-training-source:** Lyra accumulates its own preference data from every agent trajectory (which model succeeded, which failed). Use this to continuously retrain Lyra's router -- the same pattern RouteLLM uses with Arena data.
- **Provider-agnostic routing:** RouteLLM's zero-shot model-pair swap means Lyra's router can be trained once and applied across Claude, DeepSeek, Gemini, or any future model without retraining. Query features, not model IDs.
- **Integration point:** Lyra Router (Section 4.5) uses RouteLLM as the binary decision backbone; FrugalGPT cascade wraps it for multi-tier escalation.

---

## 2. BEST-Route: Difficulty-Aware Routing with Sample Budgets

**Paper:** arXiv:2506.22716 | **Affiliation:** Microsoft | **Venue:** ICML 2025 | **Code:** github.com/microsoft/best-route-llm

### Core Innovation

BEST-Route extends routing from binary (which model?) to **ternary (which model + how many samples?)**. The key insight: routing is not just about model selection -- it is about **sample budget allocation conditional on difficulty**. Easy queries solved by a small model with 1 sample. Hard queries need both a strong model AND multiple samples (best-of-N with a verifier).

The architecture has two coupled decisions:
1. **Difficulty estimation:** How hard is this query? Features from query embedding, task type, historical success rates, and model agreement signals.
2. **Per-tier resource allocation:** Easy tier (cheap model, 1 sample), Medium tier (mid model, 3-5 samples), Hard tier (best model, 5-10 samples with best-of-N selection and a verifier).

The optimization problem: maximize expected quality subject to an expected-cost budget B, where cost = sum over samples of model_price(sample). The budget can be expressed per-query or amortized across a batch.

### Key Results

- **Sample-budgeted routing outperforms model-only routing** at the same cost: allocating a few extra samples to borderline queries is cheaper than escalating the entire query to the next model tier.
- **Difficulty estimation is the linchpin:** Errors in difficulty classification (overestimating easy queries, underestimating hard queries) dominate the cost-quality penalty. The paper finds that a modest difficulty estimator (small classifier on query embeddings) suffices for ~80% of the gain.
- **Best-of-N with verifier is cost-effective for hard queries:** On coding and math benchmarks, running 5 Sonsnet samples + a verifier pick is cheaper than 1 Opus call and achieves comparable or better accuracy.
- **Amortized budget across batches:** Per-batch budget enforcement (rather than per-query) allows the router to save budget on easy batches and spend it on hard ones, improving overall quality at the same average cost.

### Lyra Adoption Strategy

- **Difficulty estimator (P1):** Build a lightweight difficulty classifier trained on Lyra's trajectory logs. Input features: task type, query complexity signals (length, nesting, domain), historical success rate for similar queries. Output: Easy/Medium/Hard tier.
- **Sample-budget table per tier:** Easy = 1 sample (Haiku or GPT-4o-mini), Medium = 3 samples (Sonnet, pick best via LLM-judge), Hard = 5 samples (Sonnet + Opus verifier, best-of-N).
- **Cost-aware thresholding:** Adjust difficulty thresholds dynamically based on remaining budget in the current batch. If budget is tight, promote Medium queries to Easy with more samples; if budget is abundant, promote Medium to Hard.
- **Integration with RouteLLM:** RouteLLM decides which model per tier; BEST-Route decides which tier per query. The combined router: difficulty tier → model selection → sample count.
- **Verifier reuse:** The verifier used for best-of-N on Hard queries is the same LLM-judge used for evaluation -- amortizes the verifier cost across routing and eval.

---

## 3. FrugalGPT: Seminal Cost-Optimization Cascade

**Paper:** arXiv:2305.05176 | **Authors:** Lingjiao Chen, Matei Zaharia, James Zou | **Affiliation:** Stanford University | **Date:** 2023

### Core Innovation

FrugalGPT is the **foundational paper for LLM cost cascading**. It proposes three orthogonal cost-reduction strategies, of which the **LLM cascade** is the main algorithmic contribution and the pattern that later subsumes all learned routing:

1. **Prompt adaptation:** Reduce input-token cost by selecting compact in-context exemplars (prompt selection) or batching multiple user queries behind one shared instruction block (query concatenation).
2. **LLM approximation:** Completion cache (reuse past answers for similar queries) and student fine-tuning (train a small model on expensive-teacher labels, pay training cost once, save per-query tokens).
3. **LLM cascade (key innovation):** Ordered API chain from cheap to expensive. A lightweight scorer (DistilBERT regression) assigns a reliability score g(query, answer). If score >= threshold tau_i, return answer; otherwise escalate to the next tier. The cascade is optimized to maximize expected reward subject to expected cost <= budget B. Optimization is mixed-integer programming with pruning of low-disagreement orderings.

The cascade is not just a fixed chain -- the order, number of tiers, and per-tier thresholds are all learned from a labeled dataset. The scorer is cheap enough (DistilBERT) that its cost is negligible vs LLM inference.

### Key Results

- **98% cost reduction while matching GPT-4 quality** on the HEADLINES dataset: GPT-J → J1-L → GPT-4 cascade with thresholds [0.96, 0.37]. Most queries exit at GPT-J ($0.0002/query), only ~2% reach GPT-4.
- **Cascades can dominate single-model on BOTH cost AND quality:** When cheap models fix errors that expensive models make on specific subsets, the cascade is cheaper AND more accurate than always-GPT-4. The paper shows this on COQA where ~13% of items have GPT-4 wrong and GPT-3 right.
- **12 commercial APIs benchmarked:** Cost spread of ~100x between cheapest (GPT-J at $0.2/10M tokens) and most expensive (GPT-4 at $30/10M tokens, March 2023 prices). No monotonic price-quality ordering -- cheaper is sometimes better on specific task slices.
- **Cascades sit on the Pareto frontier:** Across 4 datasets (HEADLINES, COQA, SciQ, SERENADE), the learned cascade consistently appears on or near the cost-quality Pareto frontier.
- **Scorer overhead is negligible:** DistilBERT scorer costs ~$0.00001/query vs $0.01-$0.10/query for LLM calls. Threshold tuning is the main engineering effort.

### Lyra Adoption Strategy

- **Default routing strategy for all non-critical tasks (P0):** Every Lyra sub-agent call that does not require guaranteed top quality starts with cheapest-first cascade. FrugalGPT is the outer loop; RouteLLM-style binary routing is the inner decision at each tier.
- **Confidence gate from Lyra's own scorer:** Train a confidence scorer on Lyra's trajectory logs (did this answer prove correct in practice?). Use this scorer as the cascade gate. DistilBERT is replaceable with a lightweight embedding classifier.
- **Task-specific cascade chains:** Coding tasks cascade: Haiku → Sonnet → Opus. Research tasks cascade: Gemini Flash → Sonnet → Opus. Summarization tasks: GPT-4o-mini → Haiku → Sonnet (often exits at tier 1).
- **Query concatenation for batch research:** When Lyra fans out 10 parallel web searches, concatenate them into one shared prompt → single generation call with shared prefix → 10x prompt token savings.
- **Completion cache integration:** Bridge to Knowledge Access paper (Paper 4). Lyra's memory system is the cache; FrugalGPT is the cascade policy that checks cache before calling any model.

---

## 4. Knowledge Access Beats Model Size: Memory-Aware Routing

**Paper:** arXiv:2603.23013 | **Date:** 2026

### Core Innovation

The paper's central finding: **giving a small model access to memory/knowledge caches closes or exceeds the quality gap to large models on repeat and similar queries.** A cheap model with a good knowledge retrieval system can outperform an expensive model without one on tasks where the knowledge already exists in the cache.

The compound strategy has two parts:
1. **Memory check first:** Before routing any query, check if a semantically similar query has been solved before. Use embedding similarity with a threshold.
2. **Conditional routing on cache status:** Cache HIT → route to cheap model + inject cached solution as context (the small model adapts/verifies, not regenerates from scratch). Cache MISS → route to expensive model → solve → cache the result for future reuse.

This is not just about speed (cache hit = fast response) but about **fundamentally changing which model is needed.** On cache hits, the small model's job is verification and adaptation, not original reasoning -- a much easier task that small models handle well.

### Key Results

- **Knowledge-augmented small model beats un-augmented large model** on queries with cached knowledge available. The crossover point depends on task type: factoid QA crosses over quickly, open-ended generation requires more cached context.
- **Memory freshness matters:** Stale cache entries degrade small-model performance. The paper proposes a cache freshness score based on time-since-cache + topic volatility to trigger cache refresh via expensive-model re-query.
- **Memory coverage grows over time:** As the cache accumulates, the fraction of queries hitting the cache grows. At steady state, 60-80% of queries can be handled by the cheap model (for tasks with natural query repetition).
- **Cache + routing compounds savings:** Memory alone saves on cache hits. Routing alone saves on easy queries. Combined: cache hit + easy query → cheapest model (e.g., Haiku); cache miss + hard query → best model (e.g., Opus); cache hit + hard query → mid model with cached context (e.g., Sonnet). The 3-way decision outperforms either strategy alone.

### Lyra Adoption Strategy

- **Memory-aware routing as P0 cross-cutting concern:** Lyra's router (Section 4.5) MUST query Lyra's memory (Section 4.2) before making any routing decision. This is the single highest-leverage integration in the routing stack.
- **Three-tier cache-hit routing matrix:**
  - Cache HIT + Easy difficulty → Haiku/GPT-4o-mini (verify cached solution)
  - Cache HIT + Hard difficulty → Sonnet + cached solution context (adapt/reason with knowledge)
  - Cache MISS + Easy/Hard → Full cascade (FrugalGPT pattern), cache result after success
- **Cache freshness scoring:** Track time-since-cache and task volatility. If freshness score < threshold, force cache refresh (re-query expensive model) even on cache hit. Prevents stale-knowledge drift.
- **Memory-informed difficulty estimation:** If a query has many similar cached predecessors, it is likely easy (pattern is known). If a query has no cached neighbors, it is likely harder (novel task). Memory similarity becomes an input feature to the difficulty estimator from BEST-Route.
- **Bridge Section 4.2 (Memory) <-> Section 4.5 (Router):** This paper provides the theoretical justification for making memory a first-class input to the router. The router is not just "which model?" -- it is "what knowledge exists + which model?".

---

## 5. Bitter Lesson of Diffusion LMs: Router Blocklist Guidance

**Paper:** arXiv:2601.12979 | **Affiliation:** SEU / Alibaba / NTU | **Date:** January 2026 | **Type:** NEGATIVE RESULT (critical for router design)

### Core Innovation

This is a **negative result paper** -- it documents what DOES NOT work, which is equally important for router design. The paper systematically evaluates diffusion-based language models (LLaDA, Dream) on agentic tasks and finds they categorically fail.

**What are diffusion LLMs?** Unlike autoregressive models (GPT, Claude) that generate left-to-right token-by-token, diffusion LLMs generate all tokens simultaneously via iterative denoising -- starting from noise and refining toward a coherent output over multiple denoising steps.

**Why they fail for agents, specifically:**
1. **Cannot branch under temporal feedback:** Embodied/agentic tasks require observing the outcome of one action before deciding the next. Diffusion models generate the entire trajectory in one parallel pass -- no mechanism to condition step N+1 on the observed outcome of step N.
2. **Cannot maintain strict JSON schemas under diffusion noise:** Tool-calling requires exact JSON structure (field names, types, nesting). Diffusion noise perturbs the output distribution such that even after denoising, schema compliance is not guaranteed. Autoregressive models with constrained decoding (grammar masks) guarantee schema compliance; diffusion models cannot.
3. **Fail on standard agent benchmarks:** Agentboard (embodied agent tasks) and BFCL (Berkeley Function Calling Leaderboard) both show diffusion LLMs performing at or below random on tool-use and multi-step tasks, despite competitive performance on standard NLP benchmarks (MMLU, GSM8K).

### Key Results

- **Agentboard:** Diffusion LLMs score near-zero on multi-step embodied tasks. Autoregressive baselines achieve non-trivial scores. The gap is not quantitative -- it is qualitative (diffusion models cannot express the task structure).
- **BFCL (function calling):** Diffusion models fail to produce valid JSON for tool calls in 30-60% of cases. When the JSON is valid, the tool selection accuracy is still 20-40% below autoregressive baselines.
- **Standard NLP benchmarks:** Diffusion LLMs ARE competitive here (within 5-10% of autoregressive). The failure is specific to agentic/tool-use tasks -- the paper's title is precise: "The Bitter Lesson of Diffusion LLMs for Agentic Tasks."
- **Theoretical explanation:** Autoregressive models factor the joint distribution P(y|x) as product of conditionals P(y_t | y_<t, x) -- this naturally supports step-by-step conditional generation. Diffusion models learn the joint distribution directly -- powerful for one-shot generation, structurally incompatible with interactive, feedback-driven tasks.

### Lyra Adoption Strategy

- **Router blocklist (P0, critical):** NEVER route agentic tasks, tool-calling tasks, or multi-step interactive tasks to diffusion LLMs. This is a hard blocklist rule, not a soft preference. Violating it guarantees failure.
- **Auto-detection of diffusion-like failures:** Monitor tool-call outputs for JSON non-compliance spikes, trajectory incoherence, or inability to adapt to intermediate feedback. If a model shows these patterns, flag it as diffusion-like and add to blocklist.
- **Capability taxonomy by model type:** Maintain a model capability map that categorizes every available model by generation type (autoregressive, diffusion, hybrid) and task suitability (agentic-safe, agentic-unsafe). Router consults this map before model selection.
- **Stay current on diffusion LLM progress:** The paper documents 2025-state failures. Future diffusion models may solve the conditional-generation problem (e.g., autoregressive-diffusion hybrids). Re-evaluate the blocklist periodically, but require agentic benchmarks (not just NLP benchmarks) as gate for re-inclusion.
- **Broader lesson for router design:** The router must know not just model quality but model **capability type.** Not all high-quality models can do all task types. The capability mismatch can be more damaging than a quality gap.

---

## 6. SLMs: Small Language Models as the Future of Agentic AI

**Paper:** arXiv:2506.02153 | **Affiliation:** NVIDIA | **Date:** 2025

### Core Innovation

The paper argues that Small Language Models (SLMs, typically 1-8B parameters) are not just a cost-saving compromise -- they are the **optimal architecture for repetitive agent calls** that dominate real-world agent workloads. The key insight: agent workloads have a **power-law distribution**: 80%+ of agent calls are routine (summarization, status checks, simple classification, monitoring reads), and only 10-20% require the full reasoning capacity of frontier models.

**Heterogeneous multi-model systems outperform homogeneous LLM-only systems** on both cost and quality:
- SLM for routine calls (80% of volume, 5% of cost)
- Mid-tier LLM for intermediate calls (15% of volume, 40% of cost)
- Frontier LLM for complex calls (5% of volume, 55% of cost, but only 5% of calls)

The cost-weighted quality is higher because budget saved on routine calls can be spent on more samples/verification for complex calls.

### Key Results

- **80%+ of agent calls are routable to SLMs** without quality loss in real-world deployments (code review monitoring, fleet status summarization, changelog generation, dependency analysis).
- **Heterogeneous systems achieve 2-5x cost reduction** vs homogeneous LLM-only systems at equivalent quality, measured across code-review and monitoring workloads.
- **SLM latency advantage:** SLMs (1-8B) have 3-10x lower latency than frontier models. For latency-sensitive agent loops (real-time monitoring, CI checks), this matters as much as cost.
- **Fine-tuned SLMs close the gap further:** An SLM fine-tuned on agent-specific task data (e.g., 10K code review summaries) performs within 5% of a frontier LLM on that specific task, at 1/50th the cost.
- **SLM + tool use is viable:** With proper constrained decoding and schema enforcement, even 1-3B models can reliably perform structured tool calls (function calling, JSON output) for well-defined APIs.

### Lyra Adoption Strategy

- **Default to SLM for monitoring/summarization (P0):** Lyra's fleet-monitoring rows, status checks, progress summaries, and routine classification → cheapest capable model (Haiku, GPT-4o-mini, Gemini Flash). No reason to spend Sonnet/Opus on these.
- **SLM-first code review pipeline (P1):** First-pass code review by SLM (Haiku with review prompt). If SLM flags issues with low confidence or the diff is complex, escalate to Sonnet. Most reviews are routine (naming, style, simple logic checks) -- SLM handles these; Sonnet handles the nuanced architectural issues.
- **Heterogeneous-by-default agent role assignment:**
  - Monitor agent → Haiku/Gemini Flash (SLM tier)
  - Summarizer agent → Haiku/Gemini Flash (SLM tier)
  - Code reviewer agent → Haiku first, Sonnet escalation (SLM + mid tier)
  - Architect agent → Opus (frontier tier)
  - Research agent → Sonnet + Opus hybrid (mid + frontier tier, depending on query complexity)
- **Fine-tune SLMs on Lyra-specific tasks:** Accumulate 5K+ annotated examples from Lyra's own trajectory logs for each routine task type. Fine-tune a small model periodically. This reduces dependence on external APIs and further cuts cost.
- **Latency budget integration:** For latency-sensitive loops (continuous integration checks, real-time agent monitoring), route to SLM even if a larger model might be slightly better -- the latency savings compound across loop iterations.

---

## 7. Self-Challenging Agents: Agent-Generated Training Data

**Paper:** arXiv:2506.01716 | **Affiliation:** Meta AI / UC Berkeley | **Date:** 2025

### Core Innovation

Self-Challenging Agents (SCA) introduces a **self-sustaining improvement loop** where an agent generates its own training problems and uses failures as learning signal. The key insight: an agent that can generate coding tasks (instruction + verifier + test suite) AND attempt to solve them can self-improve without any external training data.

**The self-play loop:**
1. **Generator:** Agent produces a coding problem: natural-language instruction, a test suite (unit tests that verify correctness), and a verifier (checks output against expected behavior).
2. **Solver:** Agent attempts to solve the problem it just generated.
3. **Verification:** Test suite and verifier check the solution. Pass → problem was too easy (or agent is improving). Fail → the failed attempt becomes training data.
4. **Training:** Failed attempts (problem + incorrect solution + test failure signal) are used to fine-tune the agent. The agent learns from its own mistakes.
5. **Adversarial pressure:** The generator is incentivized to create problems the solver CANNOT solve (adversarial self-play). As the solver improves, the generator must create harder problems. Both sides co-evolve.

This is inspired by AlphaGo's self-play but applied to code generation and agent tasks.

### Key Results

- **Self-generated training data matches human-curated data quality** for improving coding-task performance. Agents trained on SCA-generated problems achieve comparable improvement to agents trained on HumanEval + MBPP combined.
- **Adversarial self-play produces harder problems over time:** Problem difficulty (measured by solver failure rate) increases over training rounds. The generator learns to exploit solver weaknesses.
- **Cross-task transfer:** An agent trained via SCA on Python coding tasks shows improvement on JavaScript and Rust coding tasks -- the learned problem-solving skills transfer across languages.
- **No external data needed after bootstrap:** After an initial seed of ~100 problems (to teach the generator what a good problem looks like), the loop is entirely self-sustaining. The agent generates problems, attempts them, learns from failures, and repeats.

### Lyra Adoption Strategy

- **Self-generated eval suite (P2):** Lyra generates its own coding and reasoning test problems. Uses these for self-assessment (Section 4.6 Self-Evolution). No reliance on external benchmarks that may be contaminated or not match Lyra's actual task distribution.
- **Adversarial self-play for skill improvement:** Lyra's Skill Generator creates new coding/reasoning tasks; Lyra's Solver attempts them; failures feed back into fine-tuning. Over time, Lyra becomes better at both generating and solving agent tasks.
- **Self-challenge as capability discovery:** The generator discovers capability gaps (task types Lyra consistently fails) by probing with increasingly hard problems. These gaps inform what external training data or architecture improvements are needed.
- **Bootstrap strategy:** Start with ~50 manually curated Lyra-specific challenge problems. Let SCA amplify this to thousands. The generator learns Lyra's task distribution from the seed and explores the neighborhood.
- **Safety gate:** The generator could theoretically produce harmful/unsafe problems. Require a safety filter on generated problems before they enter the training pipeline. The same guardrail infrastructure used for user-input safety applies here.

---

## 8. MATA: Multi-Agent TableQA on Small Models

**Paper:** arXiv:2602.09642 | **Affiliation:** Seoul National University (SNU) | **Date:** February 2026

### Core Innovation

MATA (Multi-Agent TableQA) demonstrates that **an ensemble of small models with complementary reasoning paths can match or exceed a single large model on structured data tasks**, while minimizing expensive LLM calls. The key insight: structured data tasks (TableQA, spreadsheet analysis, database queries) decompose naturally into sub-tasks that different small models can handle in parallel, with only a lightweight synthesis step.

**Architecture:**
1. **Task decomposition:** A lightweight router breaks the TableQA query into sub-questions (e.g., "Find rows matching condition X" → "Aggregate column Y" → "Format as table").
2. **Parallel small-model execution:** Each sub-question goes to a dedicated small model with a specific reasoning path (SQL generation path, Python-pandas path, direct-lookup path, semantic-reasoning path). Different models bring complementary strengths.
3. **Synthesis:** A cheap aggregator (could be another SLM or a rule-based system) combines the sub-answers. Only if the synthesis confidence is low does the system escalate to an expensive LLM.
4. **LLM call minimization algorithm:** The algorithm tracks confidence across sub-answers. If any sub-answer has low confidence, it first tries re-querying with a different reasoning path (different SLM with different approach) before escalating to the expensive LLM. The expensive LLM is called only when multiple SLMs with different approaches all fail.

### Key Results

- **SLM ensemble matches GPT-4 on multi-hop TableQA** at ~10% of the cost. For simple single-hop queries, the ensemble exceeds GPT-4 accuracy (SLMs with specialized reasoning paths outperform generalist LLMs on narrow tasks).
- **Expensive LLM calls reduced by 85-95%** vs always using the expensive model. Most queries are resolved entirely within the SLM ensemble; only hard multi-hop queries with conflicting sub-answers escalate.
- **Complementary reasoning paths provide robustness:** When one SLM path fails (e.g., SQL generation gets the join wrong), another path (e.g., Python-pandas) often produces the correct answer. The synthesis step naturally selects the consistent answer.
- **Generalizes across LLM types:** The MATA framework works with any combination of small models -- open-weight (Llama, Qwen, DeepSeek) or proprietary (Haiku, GPT-4o-mini). Only the synthesis confidence threshold needs per-model tuning.

### Lyra Adoption Strategy

- **Small-model-first for structured data tasks (P2):** When Lyra processes spreadsheets, CSVs, databases, or table-like data, default to an SLM ensemble before calling Sonnet/Opus. MATA's architecture directly applies.
- **Complementary reasoning paths with different tools:** For table tasks, maintain parallel execution paths -- SQL path (text-to-SQL + execution), Python-pandas path (code generation + execution), semantic path (direct LLM reasoning over table). Synthesize results; only escalate on disagreement.
- **Expensive-LLM minimization as a reusable pattern:** MATA's algorithm (try multiple SLM approaches, escalate only when all fail) is a general pattern applicable beyond TableQA. Apply to any task type where SLM confidence can be measured and multiple approaches exist.
- **Tool-augmented SLM instead of model escalation:** The lesson is that tool use + SLM can substitute for a larger model on structured tasks. Give SLMs SQL engines, Python interpreters, and lookup tables rather than escalating to a frontier LLM that does everything in its weights.
- **Integration with FrugalGPT cascade:** MATA is the "cheapest tier" in Lyra's cascade for structured data tasks. If MATA's SLM ensemble + synthesis succeeds (high confidence), return. If confidence low, escalate through the FrugalGPT chain.

---

## Cross-Paper Synthesis: Lyra Router Architecture

### The Unified Routing Decision Flow

```
Incoming Query
    │
    ▼
┌─ 1. MEMORY CHECK (Knowledge Access 2603.23013) ──────────────────┐
│   Has a similar query been solved before?                          │
│   Cache HIT → Route to cheap model + inject cached context         │
│   Cache MISS → Continue routing                                    │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ 2. DIFFICULTY ESTIMATION (BEST-Route 2506.22716) ───────────────┐
│   Predict: Easy / Medium / Hard                                    │
│   Set sample budget per tier: Easy=1, Medium=3, Hard=5             │
│   Input features: task type, embedding, historical success         │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ 3. CAPABILITY GATE (Diffusion LM Warning 2601.12979) ───────────┐
│   Is this an agentic/tool-calling task?                            │
│   YES → REMOVE diffusion/non-autoregressive models from pool       │
│   NO → All models available                                        │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ 4. CASCADE EXECUTION (FrugalGPT 2305.05176) ────────────────────┐
│   Ordered chain: cheapest → ... → most expensive                   │
│   Each tier: call model, score confidence, compare to threshold     │
│   If confidence >= threshold → return (early exit)                  │
│   Else → escalate to next tier                                     │
│   For structured data tasks: MATA SLM ensemble as cheapest tier    │
│   For routine tasks: SLM-first (NVIDIA SLM 2506.02153)            │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ 5. ROUTE DECISION (RouteLLM 2406.18665) ────────────────────────┐
│   Binary router at each cascade tier: which specific model?        │
│   P(success | query, model) from learned router head               │
│   Cost-threshold alpha selects operating point                     │
└─────────────────────────────────────────────────────────────────────┘
    │
    ▼
┌─ 6. POST-EXECUTION ───────────────────────────────────────────────┐
│   Cache result → Memory (feeds Step 1 next time)                   │
│   Log trajectory → Self-Challenge generator (Paper 7)              │
│   Record success/failure → Retrain router heads                    │
│   Record difficulty outcome → Retrain difficulty estimator         │
└─────────────────────────────────────────────────────────────────────┘
```

### Priority-Ordered Implementation Roadmap

| Priority | Paper | Action | Effort | Impact |
|----------|-------|--------|--------|--------|
| **P0** | FrugalGPT (3) | Cheapest-first cascade for all non-critical calls | Low | Massive cost reduction |
| **P0** | Knowledge Access (4) | Memory-aware routing; check cache before routing | Low | Breakthrough savings on repeats |
| **P0** | Diffusion LM (5) | Blocklist diffusion models for agentic tasks | Low | Prevents catastrophic failures |
| **P0** | RouteLLM (1) | Binary router backbone; train on Lyra trajectory logs | High | Foundation for all routing |
| **P0** | SLM Agents (6) | Default to SLM for monitoring/summarization | Low | Immediate 5-10x cost reduction |
| **P1** | BEST-Route (2) | Difficulty estimator + sample budget | Medium | 20-40% additional savings |
| **P2** | Self-Challenge (7) | Self-generated eval suite + adversarial self-play | Medium | Enables self-improving routing |
| **P2** | MATA (8) | SLM ensemble for structured data tasks | Medium | Extends savings to TableQA/data tasks |

### Key Architectural Principles

1. **Memory-first routing is the highest-leverage single change.** Checking cache before routing combines Paper 4's finding with Paper 3's cascade -- most queries are cache hits AND easy, solved by the cheapest model for near-zero cost.

2. **The cascade is the organizing framework.** FrugalGPT's cheapest-first chain with confidence gates wraps every other routing decision. RouteLLM operates within each tier; BEST-Route sets the tier; the blocklist prunes the model pool; SLMs fill the bottom tiers.

3. **Routing data creates a flywheel.** Every routing decision (right or wrong) generates training data: was the confidence score correct? Should this query have been in a different difficulty tier? This data retrains the router, difficulty estimator, and confidence scorer -- all three improve over time.

4. **Capability type matters as much as capability level.** The Diffusion LM warning (Paper 5) teaches that a model can be high-quality on benchmarks and still structurally incapable of certain task types. The router must track capability TYPES, not just quality scores.

5. **SLMs are not a compromise -- they are the optimal architecture for the majority of agent calls.** Paper 6 (NVIDIA) and Paper 8 (MATA) together show that SLMs, especially in ensembles with complementary reasoning paths and tool access, can match frontier models on structured/routine tasks at 1/10th to 1/50th the cost.

6. **Self-improvement closes the loop.** Paper 7 (Self-Challenging Agents) provides the mechanism for the router to improve without human-curated labels. Lyra's own trajectory logs are the training data; self-generated challenge problems stress-test the router; failures become training signal.

---

## References

1. Ong et al., "RouteLLM: Learning to Route LLMs with Preference Data," arXiv:2406.18665, ICLR 2025.
2. Microsoft, "Hybrid LLM / BEST-Route: Difficulty-Aware Routing with Sample Optimization," arXiv:2506.22716, ICML 2025.
3. Chen, Zaharia, Zou, "FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance," arXiv:2305.05176, 2023.
4. "Knowledge Access Beats Model Size: Memory + Cache for Repeat Queries," arXiv:2603.23013, 2026.
5. SEU/Alibaba/NTU, "The Bitter Lesson of Diffusion LMs for Agentic Tasks," arXiv:2601.12979, January 2026.
6. NVIDIA, "SLMs: The Future of Agentic AI," arXiv:2506.02153, 2025.
7. Meta AI / UC Berkeley, "Self-Challenging Agents: Code-as-Task for Self-Training," arXiv:2506.01716, 2025.
8. SNU, "MATA: Multi-Agent TableQA with Small Models," arXiv:2602.09642, February 2026.
