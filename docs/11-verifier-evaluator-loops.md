# 11 -- Verifier / Evaluator Loops

**Definition.** Verifier loops pair a *generator* agent that produces work with a separate *evaluator* agent (or deterministic check) that scores it, sending failing work back to the generator with structured feedback. In the limit, a *planner* agent sets the specification. The three-agent architecture -- Planner, Generator, Evaluator (PGE) -- is the 2026 reference design for long-running autonomous coding, modeled directly on Generative Adversarial Networks.

> **Nested Origins.** The core insight comes from Goodfellow et al.'s GANs (2014): a generator network and a discriminator network trained in opposition produce higher-quality outputs than either alone. Anthropic's 2026 harness engineering team (Prithvi Rajasekaran et al.) adapted this to LLM agents: the generator produces code; the evaluator tries to break it; this adversarial pressure produces quality neither agent reaches alone. The third player -- the planner -- provides the objective function both agents compete over.

---

## Problem It Solves

A single agent is a poor judge of its own work. It declares "done" when tests fail, misses edge cases it did not think to try, and its own reasoning is rewarded by the same mechanism that produced the code. This is not a prompt-engineering problem -- it is structural. The *same* context that generated the output also decides whether the output is good. Every cognitive bias that affects human self-assessment (overconfidence, sunk-cost, confirmation bias) transfers directly to LLM self-evaluation.

Splitting generation from evaluation into different agents with different prompts, different context windows, and (ideally) different models breaks this bias. The evaluator has fresh eyes and a narrower mandate: "given this spec and this artifact, does it meet the bar?" It has no attachment to how the code was written or how long it took.

---

## Architecture: The GAN-Inspired Trio

```mermaid
graph TD
    P["Planner Agent<br/>Spec + Acceptance Criteria"]
    G["Generator Agent<br/>Writes Code + Produces Artifacts"]
    E["Evaluator Agent<br/>Scores Against Criteria"]

    P -->|"feature list + AC"| G
    P -->|"evaluation rubric"| E

    G -->|"artifacts: code, tests, diffs"| E
    E -->|"ACCEPT: merge, update state"| Done["Done"]
    E -->|"REJECT: structured critique"| G

    G -->|"K rejections on same criterion<br/>→ escalate to Planner"| P
```

### 1. Planner Agent

- Receives a high-level goal (1-4 sentences from the user) and expands it into a specification: feature list, acceptance criteria, architectural constraints, and explicit "definition of done" per feature.
- Deliberately **avoids over-specifying implementation**: "The auth module must reject expired tokens within 1 second" is a good acceptance criterion; "Use JWT with RS256" over-specifies. The planner sets what success looks like, not how to achieve it.
- Runs once per milestone. Re-invoked only if the evaluator repeatedly rejects generator output on the same criterion, signaling that the plan itself may be wrong.

### 2. Generator Agent

- Works per sprint (one feature at a time, one session's worth of work).
- Before starting, negotiates a **Sprint Contract** with the evaluator: "I will build X. It will be verified by Y. Success means Z." The evaluator confirms the contract is correct before coding begins.
- Produces artifacts: code, tests, and evidence of correctness. Does not decide when it is done -- the evaluator does.

### 3. Evaluator Agent

- Receives only the plan's acceptance criteria and the generator's artifacts. No history of how the code was written, no sunk-cost reasoning.
- Runs objective checks first (tests pass? lint clean? types check?). Only if all objectives pass does it invoke the subjective LLM evaluator.
- Returns exactly one of two verdicts: **ACCEPT** (work meets all criteria) or **REJECT** (structured critique with specific file:line evidence and fix hints).
- Critiques must be **actionable**. "This is wrong" is rejected by the harness. "The `/auth/refresh` endpoint at `routes.py:42` does not check token expiration before issuing a new token. Add `if token.expired: raise TokenExpiredError` before line 50." is acceptable.

For maximum adversarial quality, the evaluator should use a **different model family** than the generator. Sonnet generates; Opus evaluates. Or, in cost-constrained settings, Haiku generates; Sonnet evaluates. The asymmetry is essential to the adversarial dynamic.

---

## The pass@k Metric

pass@k is the standard metric for evaluator-gated code generation: generate k candidate solutions; the evaluator passes any that meet all criteria. pass@1 measures raw generation quality; pass@k measures the generator's ability to produce at least one acceptable solution given k attempts.

The critical nuance: pass@k is only meaningful above a capability threshold. If the generator's underlying probability of producing correct code is < 0.5, pass@k inflates the appearance of competence. The gap between pass@1 and pass@k *should narrow* as capability improves. A large gap at high capability signals that the evaluator is too lenient or the task is underspecified.

```
pass@1 = 0.82  →  82% of first attempts pass
pass@5 = 0.97  →  97% have at least one passing candidate in 5 attempts
Gap = 0.15     →  Evaluator leniency or task underspecification?
```

**pass^k** (strict): all k candidates must pass. Used for safety-critical tasks. If any candidate fails, the entire generation batch is suspect.

**Trajectory-level analysis** is preferred over raw pass@k numbers. The question is not just "did it pass?" but "where along the reasoning trajectory did it fail?" Diagnosing failure locations is more actionable than a summary statistic.

---

## The Evaluation Saturation Trap

An evaluator that approves everything is useless. This sounds obvious, but the trap is subtle: as generators improve, evaluators tend to approve more, and the pass rate asymptotically approaches 100%. At 100% pass rate, the evaluator provides exactly zero signal. The evaluation system is *saturated* -- dead, despite the dashboard showing green.

**Detection signals:**
- Pass rate > 97% across diverse tasks.
- Evaluator critiques become stylistic ("consider renaming this variable") rather than substantive ("this endpoint is missing rate limiting").
- Generator quality does not improve when moving from pass@1 to pass@5 (the evaluator is not discriminating).

**Remediation:**
1. **Raise the bar.** If the evaluator consistently approves, the acceptance criteria are too weak. Add criteria for edge-case handling, performance, security.
2. **Adversarial probes.** Inject known-broken code into the evaluation queue. If the evaluator does not reject it, the evaluator is broken.
3. **Simulation personas.** Evaluate from the perspective of different user types -- novice vs. expert, internal vs. external, attacker vs. legitimate user. Different personas expose different failure modes.
4. **Evaluator rotation.** Periodically swap evaluator models; a fresh model family catches patterns the previous evaluator learned to ignore.

---

## LLM-as-Judge: Scientific Validity

Using LLMs to evaluate LLMs seems circular, but the 2026 literature shows it works with proper calibration:

**Agent-as-Judge** (Zhuge et al., ICML 2025; Jung & Na, arXiv:2604.00477, April 2026): the evaluator *interacts with* the system under test rather than passively scoring output. 960 sessions across 32 persona-conditioned judges produced scores **statistically indistinguishable from human scores** (p = 0.38).

**The correlated-error problem** (Kohli, May 2026): 9 frontier LLM judges from 7 model families provide only ~2 independent votes' worth of information. Models make the same mistakes on the same items; ~75% of nominal independence is lost. The practical consequence: **the best single judge often matches or outperforms the full panel.** More judges do not help; *diverse* judges do.

**Score-vs-Coverage dissociation** (Jung & Na, 2026): Scoring reliability improves logarithmically with panel size and saturates at ~8 agents. But unique issue discovery follows a sublinear power law (b = 0.69) -- requiring much larger panels to find rare corner cases. N=4-8 for continuous quality monitoring; N=32+ for milestone evaluations.

**Self-preference bias:** Models score their own family's outputs 10-25% higher (confirmed across Llama, Claude, GPT). Always use a different model family for evaluation than generation.

---

## Concrete Pattern: Evaluator Implementation

```python
from dataclasses import dataclass
from enum import Enum
import subprocess, json

class Verdict(Enum):
    ACCEPT = "accept"
    REJECT = "reject"

@dataclass
class Critique:
    criterion: str       # which acceptance criterion failed
    evidence: str        # file:line or test output
    fix_hint: str        # specific, actionable suggestion

@dataclass
class EvalResult:
    verdict: Verdict
    failures: list[Critique]
    objective_checks: dict[str, bool]

def evaluate(plan: dict, branch: str, diff: str) -> EvalResult:
    """Run objective checks first. Only invoke LLM if all pass."""
    obj = {
        "tests_pass": subprocess.run(["pytest", "-q"]).returncode == 0,
        "types_clean": subprocess.run(["mypy", "src"]).returncode == 0,
        "lint_clean": subprocess.run(["ruff", "check", "src"]).returncode == 0,
        "coverage_ok": check_coverage(threshold=0.80),
        "plan_items_touched": all(
            f in diff for f in plan["expected_files"]
        ),
    }

    if not all(obj.values()):
        failures = [
            Critique(c, "see build output", "fix build error and re-run")
            for c, passed in obj.items() if not passed
        ]
        return EvalResult(Verdict.REJECT, failures, obj)

    # Subjective LLM evaluation only after objective gates clear
    return llm_evaluate(plan, diff, branch)

def llm_evaluate(plan, diff, branch) -> EvalResult:
    """Invoke an evaluator LLM (Opus, different family from generator)."""
    prompt = f"""
You are an adversarial evaluator. Your job is to BREAK the generator's work.
Given the plan's acceptance criteria and the diff, find failures.

PLAN CRITERIA:
{json.dumps(plan['criteria'], indent=2)}

DIFF:
{diff}

For each criterion, state:
- MET: (quote specific evidence from the diff)
- NOT MET: (file:line, specific failure, what the generator should do)

Respond strictly in JSON:
{{"verdict": "accept" | "reject",
 "failures": [{{"criterion": "...", "evidence": "...", "fix_hint": "..."}}]}}
"""
    response = call_opus(prompt)
    return parse_eval(response)
```

Key design decisions:
1. **Objective first.** Never run the LLM evaluator when tests fail or lint is broken. Those are deterministic gates.
2. **Evaluator sees plan + artifact only.** No generator reasoning, no history, no sunk-cost context.
3. **JSON output format.** Unambiguous; parsable; forces the evaluator to be structured.
4. **Different model family.** Evaluator uses Opus; generator uses Sonnet (or Sonnet/Haiku split).

---

## The Sprint Contract

Before the generator writes a line of code, it proposes a contract to the evaluator:

```markdown
## Sprint Contract — /auth/login endpoint migration

**What I will build:**
- POST /auth/login endpoint in FastAPI
- Request: { "email": str, "password": str }
- Response: { "access_token": str, "refresh_token": str, "expires_in": int }

**How it will be verified:**
1. `pytest tests/auth/test_login.py -q` — 8 test cases, all must pass
2. Response time < 200ms p95 (load test with 100 concurrent users)
3. Invalid credentials → 401 with `{"error": "invalid_credentials"}`
4. Rate limit: 5 attempts/minute → 429

**Success means:**
- All 8 tests pass
- Types clean, lint clean
- Coverage on new code >= 85%
- Behavior matches existing Flask endpoint (diff test output)
```

The evaluator confirms or amends the contract before the generator begins. This ensures alignment on "done" *before* work starts, not after.

---

## Lyra Implementation: The Adversarial Gate

Lyra's evaluator implements:

1. **Objective gate (deterministic).** Test runner, type checker, linter, coverage threshold, and a custom `lyra-verify` tool that checks the work item's specific acceptance criteria. Runs in < 5 seconds -- cheap enough to gate every commit attempt.

2. **LLM gate (adversarial, single-judge).** A single Opus instance, prompted adversarially ("your job is to find failures, not to give compliments"). The prompt explicitly instructs the evaluator to search for 8 classes of defect: missing edge cases, security vulnerabilities, performance regressions, API contract violations, state corruption, race conditions, error-handling gaps, and specification drift.

3. **Sprint contract negotiation.** Before each work item, the generator and evaluator negotiate the contract. The evaluator confirms or amends; if they cannot agree within 3 rounds, the planner intervenes.

4. **Retry budget with escalation.** The generator gets 3 attempts per work item. On the 3rd rejection, the item is escalated to the planner, which either relaxes the criteria (if they were unreasonable) or decomposes the item further (if it is too large for one session).

5. **Saturation monitoring.** Lyra tracks the evaluator's pass rate over a rolling window of 50 evaluations. If the pass rate exceeds 95% for 2 consecutive windows, the harness flags the evaluator for recalibration: "Your pass rate is 97%. You may be too lenient. Review your last 10 decisions and identify any that should have been rejected." This self-audit keeps the adversarial dynamic alive.

---

## Failure Modes and Anti-Patterns

- **Evaluator too lenient.** Approves work that is plausibly wrong. Fix: objective checks first; inject adversarial probes (known-broken code); recalibrate when pass rate > 95%.
- **Evaluator too strict.** Rejects on stylistic quibbles forever; generator spirals. Fix: separate blocking criteria from advisory criteria. Only blocking criteria cause rejection.
- **Circular reasoning.** Generator sends its own reasoning along with the artifact; evaluator is convinced because the generator is. Fix: evaluator only sees plan + artifact; no reasoning, no history.
- **Critique without fix hints.** "Wrong." Generator does not know what to change. Fix: evaluator must return file:line evidence and a specific correction.
- **Same model, same blind spot.** Both agents share the same base model and hallucinate the same assumptions. Fix: different model families for generation and evaluation.
- **Evaluator cost blowup.** Every step triggers a full LLM evaluation. Fix: gate first on objective checks; evaluate only when the generator declares "done."
- **Planner drift.** Over many rejection cycles, the planner amends the plan to match what the generator *can* do, not what was needed. Fix: the *initial* plan is the source of truth; amendments require explicit justification and user approval.
- **Score-vs-Coverage dissociation neglect.** You measure pass rate but not issue discovery rate. Fix: periodically run a larger panel (N=12+) to discover edge cases; use the small panel (N=4) for continuous monitoring.

---

## When to Use (and When Not to)

**Use** verifier/evaluator loops when:

- The task has non-trivial "done" criteria: tests, acceptance tests, coverage, performance targets.
- The task runs autonomously and cannot rely on a human to catch bad completions.
- You are assembling a long-running harness (chapter 10) and need per-session quality gates.
- The cost of shipping broken code exceeds the cost of adversarial rework.
- You have access to a stronger model for evaluation than for generation.

**Do not** use them when:

- The task is short and the user will inspect results immediately.
- You lack objective criteria and the evaluator would just be second-guessing without evidence.
- The evaluator model is not reliably better than the generator on the problem domain.
- The adversarial dynamic is not worth the 2-3x cost multiplier -- a single round of human review may be cheaper.

---

## References

- Anthropic, "Harness design for long-running application development" (March 2026) -- https://www.anthropic.com/engineering/harness-design-long-running-apps
- Anthropic, "Effective harnesses for long-running agents" -- https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- InfoQ, "Anthropic Designs Three-Agent Harness" -- https://www.infoq.com/news/2026/04/anthropic-three-agent-harness-ai/
- GitHub, anthropics/cwc-long-running-agents (open-source PGE harness) -- https://github.com/anthropics/cwc-long-running-agents
- Goodfellow et al., "Generative Adversarial Networks" (2014, arXiv:1406.2661) -- https://arxiv.org/abs/1406.2661
- Jung & Na, "Logarithmic Scores, Power-Law Discoveries" (arXiv:2604.00477, April 2026) -- https://arxiv.org/abs/2604.00477
- Kohli, "Nine Judges, Two Effective Votes" (May 2026) -- correlation in LLM judge panels
- Zhuge et al., "Agent-as-a-Judge" (ICML 2025) -- interactive LLM evaluation framework
- Saha et al., "LLM-as-Judge on a Budget" (arXiv:2602.15481, April 2026) -- bandit-based judge allocation
- SEAL: Seeded Elimination with Adaptive LLM-as-Meta-Judge (arXiv, May 2026)
- "CRITIC: LLMs Can Self-Correct with Tool-Interactive Critiquing" (arXiv:2305.11738) -- https://arxiv.org/abs/2305.11738
- G-Eval 2026 production guide -- https://futureagi.com/blog/g-eval-definitive-guide-2026/
