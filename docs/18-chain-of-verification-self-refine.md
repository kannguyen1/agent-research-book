# 18 — Chain-of-Verification & Self-Refine

**Definition.** Two complementary self-critique patterns that improve LLM output quality through iterative refinement without external tools. **Self-Refine** (Madaan et al., 2023, NeurIPS) loops the model through generate → critique → refine cycles until the critique finds no issues. **Chain-of-Verification (CoVe)** (Dhuliawala et al., 2023) goes further: after drafting, the model plans verification questions about its own claims, answers them *independently* (without seeing the draft), and revises based on discrepancies. Both are model-only defenses against hallucination — no retrieval, no tools, no human. CoVe's key innovation is independence: the verification step is quarantined from the draft to prevent confirmation bias.

## The Self-Reinforcement Problem

An LLM, asked "Is this correct?", defaults to "yes" if it generated the answer. This is the fundamental challenge: the model and its critic share the same weights, same training data, same blind spots. Yet Self-Refine and CoVe show consistent improvement despite this — because the framing of the critique task forces the model into a different cognitive mode. When asked to *evaluate* rather than *generate*, the same model finds errors it previously produced. The prompts create cognitive distance.

The deeper insight from Madaan et al.'s ablation studies: the magnitude of improvement depends on the task type. Code generation (with compiler errors as implicit ground truth) improves more than creative writing (where criteria are subjective). Math word problems improve more than translation (where errors are harder to self-detect). The pattern: tasks with *verifiable intermediate structure* benefit more from self-critique than tasks where quality is purely holistic.

## Self-Refine: The Three-Step Loop

Introduced by Aman Madaan, Niket Tandon, Prakhar Gupta, Skyler Hallinan, Luyu Gao, Sarah Wiegreffe, Uri Alon, Nouha Dziri, Shrimai Prabhumoye, Yiming Yang, Sean Welleck, Bodhisattwa Prasad Majumder, Shashank Gupta, Amir Yazdanbakhsh, and Peter Clark at NeurIPS 2023 (arXiv:2303.17651).

The loop is deceptively simple:

```
1. GENERATE: model(x, "produce an answer")            → y_0
2. FEEDBACK: model(x, y_i, "critique this answer")    → c_i
3. REFINE:   model(x, y_i, c_i, "improve the answer") → y_{i+1}
4. If c_i says "no issues" OR iteration budget reached → RETURN y_{i+1}
   Else → go to 2 with y_{i+1}
```

The paper tested on: dialogue response generation, code optimization, math reasoning, sentiment reversal, acronym generation, and constrained text generation. Across all tasks, 80%+ of the improvement happened in the first refinement (iteration 2). Iterations 3-4 added diminishing returns. The maximum tested was 4 iterations.

Key finding: the feedback must be *structured*. When the model was prompted with "provide feedback," it often produced vague praise ("the answer is well-written but could be improved"). When prompted with "list specific issues. For each, quote the problematic text and explain why it's wrong," the feedback quality — and subsequent refinement quality — improved dramatically. The structure forces specificity.

## Chain-of-Verification (CoVe): Four Stages with Independence

Introduced by Shehzaad Dhuliawala, Mojtaba Komeili, Jing Xu, Roberta Raileanu, Xian Li, Asli Celikyilmaz, and Jason Weston at Meta AI (arXiv:2309.11495). CoVe's contribution is the *independence discipline*: stage 3 must not see the stage 1 draft.

```
STAGE 1: Baseline response
  Model drafts an answer to the user question.
  May contain hallucinations.

STAGE 2: Plan verifications
  Model: "Given ONLY the user question (NOT your draft), list factual
  questions whose answers would verify the claims a typical answer
  would make." This is critical — the verification questions must
  be derived from the question, not from the draft, to avoid anchoring.

STAGE 3: Execute verifications
  For each verification question, answer it INDEPENDENTLY.
  The model sees ONLY the verification question — not the original
  draft, not other verification answers. This is where CoVe differs
  from naive "check your work": the model cannot simply re-read its
  draft and say "looks correct."

  Implementation trick: each verification Q&A is a separate LLM call
  with a clean context. No history, no draft.

STAGE 4: Final response
  The model sees: the original question + verification Q&A pairs.
  It produces the corrected answer. If a verification answer
  contradicts a claim in the draft, the final answer must reflect
  the verification answer, not the draft.
```

The paper tested on: WikiBio (biography generation), Wizards of Wikipedia (dialogue), and FEVER (fact verification). CoVe reduced hallucination rates by 28-36% across these benchmarks while increasing factual precision by 14-23%. The cost: ~3x the base LLM calls (1 baseline + N verification Q&As + 1 final). For N=4 verification questions, that is ~6 calls vs. 1.

## Mermaid Flow Diagram: CoVe

```mermaid
flowchart TD
    Q["User Question"] --> S1["Stage 1: Draft baseline response<br/>(one LLM call)"]
    S1 --> Draft["Draft answer<br/>(may contain hallucinations)"]

    Q --> S2["Stage 2: Plan verifications<br/>(one LLM call, sees question only)"]
    S2 --> VQs["Verification questions:<br/>Q1, Q2, Q3, Q4"]

    VQs --> VQ1["Stage 3a: Answer Q1<br/>(clean context, no draft)"]
    VQs --> VQ2["Stage 3b: Answer Q2<br/>(clean context, no draft)"]
    VQs --> VQ3["Stage 3c: Answer Q3<br/>(clean context, no draft)"]
    VQs --> VQ4["Stage 3d: Answer Q4<br/>(clean context, no draft)"]

    VQ1 --> VA1["Verified answer 1"]
    VQ2 --> VA2["Verified answer 2"]
    VQ3 --> VA3["Verified answer 3"]
    VQ4 --> VA4["Verified answer 4"]

    Q --> S4["Stage 4: Final response<br/>(one LLM call)"]
    VA1 --> S4
    VA2 --> S4
    VA3 --> S4
    VA4 --> S4
    S4 --> Final["Corrected answer<br/>with contradictions resolved"]
```

## Concrete Code: Self-Refine Implementation

```python
import json
from dataclasses import dataclass

@dataclass
class RefinementResult:
    answer: str
    iterations: int
    critiques: list[str]
    converged: bool

class SelfRefine:
    """Self-Refine: iterative improve with structured self-feedback."""

    MAX_ITERATIONS = 4

    def __init__(self, model):
        self.model = model

    def refine(self, task: str, domain: str = "general") -> RefinementResult:
        critiques = []
        current = self._generate(task, domain)

        for i in range(self.MAX_ITERATIONS):
            critique = self._critique(task, current, domain)
            critiques.append(critique)

            if self._no_issues(critique):
                return RefinementResult(
                    answer=current, iterations=i+1,
                    critiques=critiques, converged=True)

            current = self._refine(task, current, critique, domain)

        return RefinementResult(
            answer=current, iterations=self.MAX_ITERATIONS,
            critiques=critiques, converged=False)

    def _critique(self, task: str, answer: str, domain: str) -> dict:
        """Structured critique that forces specificity."""
        prompt = f"""Review the following answer for the task.

Task: {task}
Answer: {answer}

Provide a structured critique:
1. List each specific issue. Quote the problematic text.
2. For each issue, explain why it's wrong.
3. If no issues, respond with {{"issues": []}}.

Respond as JSON: {{"issues": [{{"quote": "...", "problem": "...", "severity": "blocking|minor"}}]}}"""

        response = self.model(prompt)
        return json.loads(response)

    def _no_issues(self, critique: dict) -> bool:
        return len(critique.get("issues", [])) == 0

    def _generate(self, task: str, domain: str) -> str:
        return self.model(f"Task: {task}\n\nProvide a thorough answer.")

    def _refine(self, task: str, answer: str, critique: dict, domain: str) -> str:
        issues_text = "\n".join(
            f"- Issue: {i['problem']}\n  Quote: {i['quote']}"
            for i in critique.get("issues", [])
        )
        return self.model(f"""Task: {task}

Current answer:
{answer}

Identified issues:
{issues_text}

Produce an improved answer that addresses ALL listed issues.""")
```

## Concrete Code: CoVe Implementation

```python
class ChainOfVerification:
    """CoVe: verify claims independently, then rewrite."""

    def __init__(self, model, num_verifications: int = 4):
        self.model = model
        self.num_verifications = num_verifications

    def verify_and_refine(self, question: str) -> str:
        # Stage 1: Draft
        draft = self.model(f"Answer this question:\n{question}")

        # Stage 2: Plan verifications (derived from QUESTION, not draft)
        vq_prompt = f"""Given this question (do NOT try to answer it):
{question}

Generate {self.num_verifications} factual verification questions
whose answers would confirm or refute the key claims a typical
answer would make. Output as a numbered list."""
        v_questions = self._parse_questions(self.model(vq_prompt))

        # Stage 3: Execute verifications (independent, clean contexts)
        v_answers = []
        for vq in v_questions:
            # CRITICAL: clean context — no draft, no other VQs
            answer = self.model(f"Answer this factual question concisely:\n{vq}")
            v_answers.append({"question": vq, "answer": answer})

        # Stage 4: Final response using verified facts
        verification_text = "\n".join(
            f"Q: {va['question']}\nA: {va['answer']}"
            for va in v_answers
        )
        final_prompt = f"""Original question: {question}

Verified facts (independently checked):
{verification_text}

Using ONLY the verified facts above, produce a final answer.
If any verified fact contradicts your knowledge, trust the verified fact."""

        return self.model(final_prompt)

    def _parse_questions(self, text: str) -> list[str]:
        import re
        return re.findall(r"\d+\.\s*(.+)", text)
```

## Trade-off: When Self-Critique Helps vs. Hurts

### Helps:
- **Code tasks with runtime feedback.** The model generates code → critique notices the function signature mismatch → refine fixes it. When the critique can point at a concrete, checkable error, improvement is near-guaranteed.
- **Structured output with known constraints.** The task says "output valid JSON with fields A, B, C." The critique checks: "Does the output validate? If not, quote the invalid field." This is near-deterministic improvement.
- **Factual writing with checkable facts.** CoVe specifically targets these: claims about real entities with publicly verifiable attributes.

### Hurts:
- **Critique-induced hallucination (the "helpful critic" problem).** The model invents a criticism that isn't real: "The answer uses passive voice, which is unclear" — when the answer uses no passive voice. The refiner, trying to address the invented issue, introduces a real error. The fix: require critiques to quote the exact problematic text; if the quote doesn't exist in the original, flag the critique as invalid.
- **Overfitting to the critic's quirks.** After 3+ iterations, the answer optimizes to pass the specific critic's preferences rather than to serve the user. The output becomes "satisfying to the critic" and loses any personality, creativity, or useful deviation. Mitigation: constrain critiques to factual and logical issues, not style preferences.
- **Cost without benefit.** For simple classification, extraction, or translation tasks, the model either gets it right or doesn't — and self-critique rarely flips a wrong answer to right. The extra 3-6x cost adds no value.

## Hallucination Reduction Strategies: A Comparison

| Strategy | How it works | Hallucination reduction | Cost multiplier |
|----------|-------------|------------------------|-----------------|
| Single-pass with instructions | "Be accurate, cite sources" | ~5-10% | 1x |
| Self-Refine (2 iterations) | Generate → Critique → Refine | ~15-25% | 3x |
| CoVe (independence) | Draft, independently verify, rewrite | ~28-36% | 5-7x |
| RAG (retrieve then generate) | Ground in retrieved docs | ~40-60% | 2-3x |
| Tool-grounded verification (CRITIC) | Verify with search/calculator/code | ~50-70% | 4-8x |
| Human review | Human checks every claim | ~80-95% | 100-1000x |

CoVe occupies a sweet spot: better than naive self-checking, worse than tool-grounded verification, but applicable to any domain without requiring retrieval infrastructure or specialized tools. For Lyra, this means CoVe is the default "safety net" when RAG and tool-based verification are not available for a particular claim domain.

## Lyra's Adoption

Lyra implements a tiered verification pipeline that escalates based on claim criticality:

1. **Low-criticality output** (internal notes, drafts): Single pass, no verification.
2. **Medium-criticality output** (code review comments, research summaries): Self-Refine with 2 iterations. The critique is structured to check: factual consistency (does the output contradict itself?), constraint satisfaction (are all required fields present?), and citation hygiene (does every citation actually exist?).
3. **High-criticality output** (deploy commands, user-facing answers, research conclusions): CoVe with N=5 verification questions. The verification answers must independently confirm every factual claim above a confidence threshold.
4. **Maximum-criticality output** (database migrations, financial calculations, security conclusions): Tool-grounded verification (CRITIC-style) where every verifiable claim is checked against an external ground truth — a test run, a calculator, a schema validator — before the output is accepted.

The tiered approach means Lyra's cost profile scales with risk, not uniformly. A code-review comment costs 3x the base call; a database migration plan costs 8x. This is intentional.

## Nested Research: Deeper Dimensions

### Constitutional AI Connection

Anthropic's Constitutional AI (Bai et al., 2022) is Self-Refine industrialized at training time. The model generates a response, critiques it against a constitution of principles (e.g., "Choose the response that is most helpful and harmless"), refines based on the critique, and the refined outputs become training data for RLHF. Self-Refine is this loop at inference time; Constitutional AI is this loop at scale to produce the model itself. The patterns are identical — the difference is the scale (billions of training examples vs. a single inference-time iteration).

### The Role of Temperature in Self-Critique

An under-explored variable: the critique step should use temperature 0 for determinism (the same answer should get the same critique every time), but the generation step may benefit from non-zero temperature for diversity. Madaan et al. used temperature 0.7 for generation and 0 for critique. Follow-up experiments suggest that critique quality degrades at temperature > 0.3 — the model starts hallucinating issues rather than observing real ones.

### CoVe vs. Self-Consistency for Factuality

Self-consistency (sample N answers, majority vote or ensemble) is a competitive baseline to CoVe. On factual tasks where the model has strong parametric knowledge, self-consistency at N=5 often matches CoVe's accuracy at lower cost. CoVe's advantage is robustness: when the model's parametric knowledge is wrong or outdated, self-consistency reinforces the wrong answer (all N samples share the same training-data bias), while CoVe's independent verification questions sometimes surface the truth. The hybrid — CoVe with self-consistency at the verification stage — combines both strengths.

## References

- Madaan et al., "Self-Refine: Iterative Refinement with Self-Feedback", NeurIPS 2023 — https://arxiv.org/abs/2303.17651
- Dhuliawala et al., "Chain-of-Verification Reduces Hallucination in LLMs", 2023 — https://arxiv.org/abs/2309.11495
- Gou et al., "CRITIC: LLMs Can Self-Correct with Tool-Interactive Critiquing", 2023 — https://arxiv.org/abs/2305.11738
- Bai et al., "Constitutional AI: Harmlessness from AI Feedback", 2022 — https://arxiv.org/abs/2212.08073
- Wang et al., "Self-Consistency Improves Chain-of-Thought Reasoning", 2023 — https://arxiv.org/abs/2203.11171
- Chen et al., "Hallucination Detection: A Survey", 2024 — comprehensive survey of hallucination mitigation strategies
