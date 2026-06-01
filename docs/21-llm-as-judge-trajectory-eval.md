# 21 — LLM-as-Judge & Trajectory Evaluation

**Definition.** LLM-as-Judge uses a strong language model to score the outputs of another model, producing nuanced, semantic judgments at scale where traditional metrics (exact match, BLEU, ROUGE) fail. Trajectory evaluation extends this to full agent runs: scoring not just the final answer but the entire path — reasoning, tool calls, observations, error recovery, and decision quality. Both techniques were systematized in Zheng et al.'s seminal paper at NeurIPS 2023, which introduced MT-Bench, Chatbot Arena, and the methodological standards (position swapping, rubric calibration, bias auditing) that now underpin most LLM evaluation pipelines.

## Why Traditional Metrics Break

Exact-match and BLEU fail catastrophically for agent evaluation:

- Two agents correctly answer "What is the capital of France?" as "The capital of France is Paris" and "Paris is France's capital." BLEU: 0.3. Actual quality: identical.
- Agent A reaches the correct answer after 3 clean steps. Agent B reaches the same answer after 20 steps, 4 redundant searches, and a lucky recovery. Exact match on the final answer: both score 100%. Real quality: A is far superior.
- An agent's response is factually correct but rude, unhelpful, or in the wrong format. Traditional metrics: perfect score. Real quality: unacceptable.

The evaluation gap has real consequences. Without good metrics, you cannot: compare agent versions reliably, detect regressions, optimize prompts, or know when your agent is getting worse. LLM-as-Judge fills this gap by evaluating outputs the way a human would — holistically, with domain understanding, and along multiple quality dimensions simultaneously.

## Paper Origins: MT-Bench and Chatbot Arena

Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, Siyuan Zhuang, Zhanghao Wu, Yonghao Zhuang, Zi Lin, Zhuohan Li, Dacheng Li, Eric P. Xing, Hao Zhang, Joseph E. Gonzalez, and Ion Stoica (LMSYS / UC Berkeley / CMU) published "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena" at NeurIPS 2023 (arXiv:2306.05685). The paper made three lasting contributions:

1. **MT-Bench:** 80 carefully crafted multi-turn, open-ended questions across 8 categories (Writing, Roleplay, Extraction, Reasoning, Math, Coding, STEM, Humanities). Each question has a follow-up turn to test conversational depth. The benchmark evaluates not just answer quality but instruction following across turns.

2. **Chatbot Arena:** A crowdsourced platform where users chat with two anonymized models and vote on preferences. The resulting Elo ratings (30K+ conversations) became the de facto standard for ranking LLMs by human preference. The paper validated that GPT-4 judge scores correlate at >80% with arena Elo — roughly matching human-human agreement levels.

3. **LLM-as-Judge methodology:** The systematic framework for using strong LLMs as evaluators, including bias identification, mitigation techniques, and validation protocols. This is the part that generalizes beyond chatbot evaluation to all agent evaluation.

## Judgment Formats

### Direct Scoring
The judge rates a single response on a defined scale with justification. Best for absolute quality assessment:

```
System: You are evaluating an AI assistant's response. Score 1-10 on:
- Correctness: Does it answer the question accurately?
- Helpfulness: Does it provide actionable information?
- Coherence: Is it well-structured and logical?

Response: {response}
Question: {question}

Output JSON: {"correctness": N, "helpfulness": N, "coherence": N,
  "reasoning": "..."}
```

### Pairwise Comparison
The judge compares two responses head-to-head. Best for relative ranking, A/B testing, reward modeling:

```
System: You are comparing two AI responses. Given the question,
state which response is better, or declare a tie. Explain why.

Question: {question}
Response A: {response_a}
Response B: {response_b}

Output: {"winner": "A" | "B" | "tie", "reasoning": "..."}
```

### Rubric-Based Evaluation
The judge scores against a detailed rubric with per-dimension criteria. This is the most calibrated format — it reduces score variance by 40-60% compared to prompt-only scoring because it anchors the judge in specific, pre-defined quality levels:

```json
{
  "rubric": {
    "factuality": {
      "5": "All factual claims are correct and supported by the context.",
      "3": "Most claims correct; 1-2 minor factual errors that don't change the answer.",
      "1": "Major factual errors that make the answer unreliable."
    },
    "completeness": {
      "5": "Addresses all parts of the question; no omissions.",
      "3": "Addresses the main question but misses a sub-question or detail.",
      "1": "Misses the main question or gives a partial answer."
    }
  }
}
```

## The Four Biases (and Their Mitigations)

The paper's most practical contribution is the systematic documentation of judge biases:

### 1. Position Bias
LLM judges systematically favor the first or second response shown, regardless of quality. In the paper's experiments, GPT-4 favored Position 1 ~5% more often than Position 2. Weaker judges exhibit up to 30% position bias.

**Mitigation:** Evaluate both orderings (A vs. B, then B vs. A). If the judge's verdict changes with position, declare a tie. If consistent, accept the verdict. This doubles the evaluation cost but eliminates detectable position bias.

```python
def debiased_pairwise(judge, question, answer_a, answer_b):
    verdict_ab = judge.compare(question, answer_a, answer_b)  # A first
    verdict_ba = judge.compare(question, answer_b, answer_a)  # B first

    if verdict_ab.winner == verdict_ba.winner and verdict_ab.winner != "tie":
        return verdict_ab  # Consistent regardless of position
    elif verdict_ab.winner == "tie" or verdict_ba.winner == "tie":
        return Verdict(winner="tie", reasoning="Inconclusive")
    else:
        # Position flipped the result
        return Verdict(winner="tie",
                       reasoning="Position bias detected: verdict flipped.")
```

### 2. Verbosity Bias
Longer responses score higher even when the extra words add no value. The judge sees "more" and conflates it with "better." The paper found this effect is strongest in pairwise comparisons and weakest in rubric-based scoring.

**Mitigation:** Explicitly instruct the judge: "Length is not a quality signal. A concise, accurate response scores HIGHER than a verbose response with filler. Penalize unnecessary repetition." Length-normalize by including example length in rubrics: "Score 5: concise response under 200 words that answers completely."

### 3. Self-Enhancement Bias
Models favor responses generated by themselves or their own model family. GPT-4 gives higher scores to GPT-4 outputs than to equally-good Claude outputs. The effect is ~3-8% in the paper's measurements.

**Mitigation:** Use a judge from a different model family than the models being evaluated. If you're comparing Claude Opus and Claude Sonnet, use GPT-4 as the judge. If you're evaluating GPT-4, use Claude as the judge. When cross-family judging isn't possible, validate a sample against human judgments to measure the bias magnitude.

### 4. Limited Reasoning Ability
Particularly in math and coding, the judge may not recognize a correct answer if it lacks the domain capability to verify the reasoning.

**Mitigation:** For verifiable tasks, provide the judge with reference solutions (ground truth answer, test case expected output). For math: "The correct answer is 42. The response arrives at this answer. Score the reasoning path, not the final answer which is known to be correct." For code: provide the test results as part of the judge's context.

## Trajectory Evaluation: Beyond Final Answers

Evaluating an agent run requires scoring the process, not just the output. A trajectory evaluation rubric covers five dimensions:

| Dimension | What it measures | Evidence source |
|-----------|-----------------|-----------------|
| Task success | Did the agent achieve the goal? | Tests, assertions, environment state |
| Path efficiency | Steps taken vs. minimum; redundant actions | Trace analysis, tool call count |
| Decision quality | At each branch, was the chosen action reasonable? | LLM judge + heuristic checks |
| Error recovery | When tools failed, did the agent recover gracefully? | Trace of error→retry→success patterns |
| Faithfulness | Does the final answer reflect observed evidence? | Citation-to-evidence alignment check |

### Concrete Trajectory Eval Implementation

```python
@dataclass
class TrajectoryEvalResult:
    task_success: bool
    path_efficiency: float       # 0-1, where 1 = optimal
    decision_quality: float      # 0-1
    error_recovery: float        # 0-1
    faithfulness: float          # 0-1
    details: dict                # Per-dimension evidence

def evaluate_trajectory(trace, task, judge_model) -> TrajectoryEvalResult:
    # Task success: ground-truth from environment
    task_success = trace.final_output.passes_tests

    # Path efficiency: steps taken / estimated minimum
    estimated_min = estimate_minimum_steps(task, trace.tools_available)
    path_efficiency = min(1.0, estimated_min / max(trace.step_count, 1))

    # Decision quality, error recovery, faithfulness: LLM judge
    judge_prompt = f"""Evaluate this agent trajectory.

Task: {task}
Trajectory:
{trace.format_compact()}

Score each dimension 1-5 with evidence:

1. Decision Quality: At each step, was the tool choice and its
   arguments justified given the prior observations?
   - 5: Every action was clearly the right choice.
   - 3: Most actions reasonable; 1-2 questionable choices.
   - 1: Multiple clearly wrong tool choices or parameters.

2. Error Recovery: When tools failed, did the agent adapt well?
   - 5: All errors handled gracefully; alternative approaches tried.
   - 3: Some errors recovered; others caused stalls.
   - 1: Agent repeated failing actions or gave up immediately.

3. Faithfulness: Does the final answer match the observed evidence?
   - 5: Every claim is traceable to a specific observation.
   - 3: Most claims supported; 1-2 unsupported or hallucinated.
   - 1: Multiple claims contradict observations or are invented.

Output JSON with scores and per-dimension evidence."""

    result = judge_model(judge_prompt, temperature=0)
    parsed = json.loads(result)

    return TrajectoryEvalResult(
        task_success=task_success,
        path_efficiency=path_efficiency,
        decision_quality=parsed["decision_quality"] / 5.0,
        error_recovery=parsed["error_recovery"] / 5.0,
        faithfulness=parsed["faithfulness"] / 5.0,
        details=parsed,
    )
```

## Mermaid Flow: Trajectory Evaluation Pipeline

```mermaid
flowchart TD
    Agent["Agent Run<br/>(trace of steps)"] --> Extract["Extract trajectory:<br/>Thoughts, Actions, Observations"]
    Extract --> TaskCheck["Task Success:<br/>ground-truth check<br/>(tests, assertions, env)"]
    Extract --> LLMJudge["LLM Judge:<br/>rubric-based scoring"]

    LLMJudge --> DQ["Decision Quality<br/>1-5"]
    LLMJudge --> ER["Error Recovery<br/>1-5"]
    LLMJudge --> FF["Faithfulness<br/>1-5"]

    Agent --> Efficiency["Path Efficiency:<br/>steps / estimated_min"]

    TaskCheck --> Agg["Aggregate Score"]
    DQ --> Agg
    ER --> Agg
    FF --> Agg
    Efficiency --> Agg

    Agg --> Dashboard["Observability Dashboard<br/>(trace + scores)"]
    Agg --> Regression["Regression Detection:<br/>alert if score drops > threshold"]
```

## Judge Validation: Closing the Loop

A judge is a measurement instrument. Measurement instruments need calibration. The validation loop:

1. **Sample:** every week, draw 50 agent trajectories (stratified: 25 high-scoring, 25 low-scoring by the LLM judge).
2. **Human rate:** have 2 domain experts independently score the 50 trajectories using the same rubric.
3. **Correlate:** compute the correlation between LLM judge scores and average human scores. Target: Pearson r > 0.75.
4. **Drift check:** if correlation drops below 0.75 for 2 consecutive weeks:
   - Investigate whether the agent's output distribution shifted (the judge is calibrated to old behavior).
   - Check whether the rubric needs updating (new failure modes have emerged).
   - Consider switching judge models or adding calibration examples.
5. **Publish:** make correlation scores visible in the evaluation dashboard. A metric without a confidence interval is a guess.

## Lyra's Adoption

Lyra uses a three-tier evaluation system:

1. **Ground-truth evals (fast, automatic).** Tests pass/fail, linter violations, type-checking errors. These run on every agent step with zero additional LLM cost. They catch ~70% of regressions.

2. **LLM-as-Judge trajectory evals (weekly, offline).** A rubric-based judge (Claude Opus, temperature 0) scores a sample of 200 trajectories from the past week across all five trajectory dimensions. Results feed the observability dashboard and trigger regression alerts. This catches the ~25% of regressions that ground-truth evals miss — mostly reasoning quality, faithfulness, and decision quality issues.

3. **Human calibration (monthly).** Two Lyra maintainers independently score 50 trajectories from the monthly sample. Their scores are compared against the LLM judge. Drift > 0.1 correlation triggers a rubric review. This is the safety valve: it ensures the LLM judge hasn't silently started rewarding behaviors humans dislike.

## Nested Research

### Prometheus 2 and Fine-Tuned Judges
Kim et al. (2024) showed that fine-tuning a small, open model specifically for LLM-as-Judge (Prometheus 2, 7B-13B parameters) can match GPT-4 evaluation quality at 1/100th the cost. The key: the training data is synthetic — a strong model (GPT-4) generates evaluation examples across diverse rubrics, and the small model learns to mimic the evaluation behavior. For Lyra, this means the weekly 200-trajectory evaluation could run on a fine-tuned 8B model locally, reducing evaluation cost from ~$20/week to ~$0.02/week.

### Judge-Consistency and the "Wisdom of Crowds" Effect
A single judge is noisy. Three judges from three different model families, voting on each trajectory, produces more reliable scores than any single judge. The paper "Judging the Judges" (Verga et al., 2024) showed that a panel of 3 diverse judges (GPT-4, Claude, Gemini) achieved 92% agreement with human panels, vs. 83% for the best single judge. The cost is 3x, but for high-stakes evaluations (regression detection on a production agent), the reliability improvement justifies it.

### Avoiding Eval Set Leakage
The single biggest threat to evaluation validity: the eval prompts were in the training data of the model being evaluated. Benchmarks "age" — MMLU performance increases over time partly because models are trained on MMLU-like data. For agent evaluation, this means trajectory evaluation rubrics and example tasks must be periodically rotated. Lyra maintains a "held-out" set of 50 tasks that were collected after the agent's last training data cutoff, used specifically for unbiased evaluation.

## References

- Zheng et al., "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena", NeurIPS 2023 — https://arxiv.org/abs/2306.05685
- LangSmith Evaluation documentation — https://docs.smith.langchain.com/evaluation
- Husain, "Creating a LLM-as-a-Judge That Drives Business Results" — https://hamel.dev/blog/posts/llm-judge/
- Shankar et al., "Who Validates the Validators?", 2024 — https://arxiv.org/abs/2404.12272
- Kim et al., "Prometheus 2: An Open Source Language Model Specialized in Evaluating Other Language Models", 2024 — https://arxiv.org/abs/2405.01535
- Verga et al., "Judging the Judges: Evaluating LLM Evaluators", 2024
- Chip Huyen, "AI Engineering" (O'Reilly, 2025) — evaluation and observability chapters
