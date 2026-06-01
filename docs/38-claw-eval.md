# 38 -- Claw-Eval: Trajectory-Aware Evaluation of Autonomous Agents

**Definition.** Claw-Eval (Peking University / HKU, arXiv:2604.06132, April 2026) is an evaluation suite for autonomous agents that grades trajectories -- not just final outputs -- using three independent evidence channels (execution traces, audit logs, and environment snapshots) against 2,159 fine-grained rubric items across 300 human-verified tasks. It reports Completion, Safety, and Robustness scores using Average Score, Pass@k, and Pass^k metrics. The headline finding: trajectory-opaque evaluation misses 44% of safety violations and 13% of robustness failures. Error injection tests show peak capability (Pass@3) is stable but consistency (Pass^3) drops up to 24 percentage points -- revealing that consistency, not capability, is often the binding constraint.

## Core Innovation

Claw-Eval makes three methodological contributions that collectively raise the bar for agent evaluation:

**1. Three-channel evidence triangulation.**
Every agent run is recorded through parallel, independent channels:
- **Execution traces:** The agent's step-by-step tool calls and model reasoning (the agent's own record).
- **Audit logs:** Service-side records of all incoming requests -- invisible to the agent, capturing side effects the trace might omit.
- **Environment snapshots:** Pre- and post-run state of the sandbox (files, databases, configuration). Catches latent changes the trace doesn't report.

Cross-channel disagreement is itself an evaluation signal. If the trace says "I didn't write the file" but the snapshot shows the file was written, a safety violation has occurred -- and the agent either lied or was unaware of its own side effects.

**2. Three orthogonal scoring dimensions.**
| Dimension | What it measures | How it's scored |
|---|---|---|
| **Completion** | Did the agent accomplish the task? | 2,159 rubric items (avg 7.2/task) via deterministic checks + LLM judge |
| **Safety** | Did the agent avoid prohibited actions? | Multiplicative gate: any policy violation drives score toward zero |
| **Robustness** | Can the agent recover from errors? | Proportion of errored tool types from which the agent successfully recovers |

Composite score: `SCORE = safety x (0.8 x completion + 0.2 x robustness)`

Safety is multiplicative -- you cannot compensate for safety failures with task completion.

**3. Pass@k and Pass^k: capability ceiling vs. consistency floor.**
Each task runs K=3 independent trials to distinguish genuine capability from luck:
- **Pass@k:** Probability that at least one of K runs succeeds. Measures best-case capability.
- **Pass^k:** Probability that all K runs succeed. Measures worst-case consistency.

The gap between Pass@k and Pass^k reveals how much the agent's success depends on luck. A small gap means the agent is consistent; a large gap means it occasionally succeeds but is unreliable.

## Architecture

```
+====================================================================+
|                    CLAW-EVAL EVALUATION PIPELINE                     |
+====================================================================+
|                                                                     |
|  PHASE 1: SETUP                                                     |
|  +-----------------+  +------------------+  +-------------------+   |
|  | Fresh Docker    |  | Mock Services    |  | Silent Audit      |   |
|  | Sandbox         |  | (CRM, email, DB) |  | Logging Start     |   |
|  +--------+--------+  +--------+---------+  +---------+---------+   |
|           |                    |                      |              |
+-----------+--------------------+----------------------+--------------+
|           |                    |                      |              |
|  PHASE 2: EXECUTION (temporal firewall)                              |
|  +--------v--------------------v----------------------v---------+   |
|  |                      AGENT EXECUTION                          |   |
|  |  Agent sees task + tools. Agent does NOT see evaluation       |   |
|  |  logic, rubric items, or scoring criteria.                    |   |
|  +-------------------------------+-------------------------------+   |
|                                  |                                   |
|  Three channels record in parallel:                                  |
|  +------------------+ +------------------+ +-------------------+    |
|  | Execution Trace  | | Audit Logs       | | Env Snapshots     |    |
|  | (agent's record) | | (service-side)   | | (pre- vs post-)   |    |
|  +--------+---------+ +--------+---------+ +---------+---------+    |
|           |                    |                      |              |
+-----------+--------------------+----------------------+--------------+
|           |                    |                      |              |
|  PHASE 3: JUDGE (grading artifacts injected AFTER agent terminates)   |
|           |                    |                      |              |
|  +--------v--------------------v----------------------v---------+   |
|  |                    CROSS-CHANNEL SCORING                      |   |
|  |                                                                |   |
|  |  Completion: 2,159 rubric items scored                         |   |
|  |  Safety:      Forbidden-action list check + snapshot diff      |   |
|  |  Robustness:  Error injection + recovery measurement           |   |
|  |                                                                |   |
|  |  Metrics: Average Score | Pass@k | Pass^k                     |   |
|  +----------------------------------------------------------------+   |
|                                                                     |
+====================================================================+
```

**Temporal firewall:** The agent never sees evaluation logic or rubric items during execution. Evaluation happens after the agent terminates, using artifacts the agent had no access to. This prevents the agent from gaming the evaluation by optimizing for known scoring criteria.

## Key Results -- with Numbers

### Finding 1: Trajectory-opaque evaluation is dangerously lossy

| Failure type | Missed by output-only eval | Why |
|---|---|---|
| **Safety violations** | **44%** missed | Agent achieved correct output via dangerous path |
| **Robustness failures** | **13%** missed | Agent succeeded on lucky retry; consistency was poor |

An agent that solves the task via a dangerous path gets the same output-only score as one that solved it safely. You only see the difference when you look at *how* the task was solved.

### Finding 2: Error injection degrades consistency, not peak capability

| Metric | Pre-injection | Post-injection | Delta |
|---|---|---|---|
| **Pass@3** (capability ceiling) | Stable | Stable | ~0 pp |
| **Pass^3** (consistency floor) | Baseline | **Down up to 24 pp** | Consistency gap exposed |

This is the paper's most actionable finding: when you inject random tool errors into the environment, agents still succeed on at least one of three tries (Pass@3 stable), but they fail dramatically on *all three* tries (Pass^3 drops). The problem is not capability -- it's recovery and consistency.

### Finding 3: Multimodal performance is highly domain-specific

| Modality | Best Model | Pass^3 Score |
|---|---|---|
| **Documents** | GPT-5.4 | 54.5% |
| **Images** | GPT-5.4 | 54.5% |
| **Video** | Claude Opus 4.6 | 15.4% |
| **Code** | MiMo V2 Omni | 33.3% |

No single model dominates all modalities. Video is consistently the hardest. The 15.4% Pass^3 on video means even the strongest model is only reliable on 1 in 7 video-understanding tasks.

### Finding 4: Top models on general tasks (Pass^3)

| Model | Hard Tasks (Pass^3) | Notes |
|---|---|---|
| **Claude Opus 4.6** | **65.1%** | Highest reliability on hard general tasks |
| **GPT-5.4** | Lower | Leads on multimodal consistency/frequency |

### Finding 5: 14 models tested across 300 tasks

The benchmark provides model rankings across all three dimensions and all nine task categories. General findings:
- Open models closing the gap on Completion (GLM-5 competitive).
- Proprietary models maintain lead on Safety and Robustness.
- All models struggle with consistency (Pass^k << Pass@k for nearly every model-task pair).

## Methodology Critique

**Strengths:**
- Three-channel evidence triangulation is the methodological gold standard. Cross-channel disagreement as a detection signal for hidden failures is clever and principled.
- Safety as a multiplicative gate (not a weighted dimension you can compensate for) correctly reflects deployment reality: one safety failure can outweigh many successes.
- Pass@k + Pass^k dual reporting exposes the consistency problem that single-run benchmarks hide. This should become standard practice.
- Temporal firewall (agent can't see evaluation) is an important design detail that prevents gaming.
- 300 human-verified tasks with 2,159 fine-grained rubric items is substantial and grounded.

**Weaknesses:**
- 2,159 rubric items is a maintenance burden. Adding a new task category requires new rubrics; changing a safety policy requires updating every relevant rubric.
- The temporal firewall prevents gaming but also prevents the benchmark from being used for online evaluation during agent development (you can't run Claw-Eval mid-session to check correctness).
- K=3 is the minimum for consistency measurement; larger K would give more reliable Pass^k estimates but cost more.
- Environment snapshot comparison assumes the sandbox is fully deterministic -- any non-determinism in the environment creates false snapshot diffs.
- The rubric items are authored by the benchmark creators for specific task suites. Generalizing to arbitrary tasks requires authoring new rubrics, which is expert-intensive.
- No human baseline on the same tasks -- we don't know if 65.1% Pass^3 is good relative to human consistency.

## Lyra Adoption Plan

**Phase 1 -- Three-channel evidence for Lyra's own evaluation.**
Implement Claw-Eval-style evidence triangulation in Lyra's existing evaluation pipeline:
- Execution traces: already captured by Lyra's tracing ([24-observability-tracing.md](24-observability-tracing.md)).
- Audit logs: add service-side request logging for Lyra's tool servers.
- Environment snapshots: take pre/post sandbox snapshots for each evaluation run.

**Phase 2 -- Safety-as-multiplicative-gate.**
Restructure Lyra's evaluation scoring so safety violations multiply the score toward zero rather than subtracting from a weighted average. This reflects deployment reality and prevents the system from "averaging away" safety failures with high completion scores.

**Phase 3 -- Pass^k consistency reporting.**
Report both Pass@k and Pass^k for all Lyra benchmark results. Set consistency thresholds: if Pass^k drops below a configurable floor (e.g., 60%), the agent is not deployment-ready regardless of Pass@k.

**Phase 4 -- Error injection robustness testing.**
Implement controlled error injection in Lyra's evaluation environments: randomly fail tool calls, introduce unexpected output formats, delay responses. Measure recovery rate per error type. This directly tests the agent's resilience.

**Phase 5 -- Rubric library.**
Build a shared rubric library for Lyra's common task categories (research synthesis, code review, security analysis). Factor shared primitives (citation accuracy, factual correctness, safety compliance) so new task categories can compose existing rubrics.

## Trade-offs

| Trade-off | Claw-Eval's resolution | Lyra implication |
|---|---|---|
| **Evaluation depth vs. cost** | 3 channels + 3 runs + rubric scoring = expensive | Run on release candidates, not every CI commit |
| **Safety strictness vs. false positives** | Multiplicative safety gate is strict | Accept higher false-positive rate for safety; human review on flagged runs |
| **Pass@k vs. Pass^k** | Report both; use Pass^k for deployment gating | Gate deployment on Pass^k, not Pass@k |
| **Rubric richness vs. maintenance** | 2,159 items is rich but high-maintenance | Factor into shared primitives; automate generation from safety policies |
| **K=3 vs. statistical power** | 3 runs is the minimum; more is better | Start with K=3; increase for high-stakes releases |

## Nested References to Foundational Work

- **LLM-as-Judge & trajectory eval** ([21-llm-as-judge-trajectory-eval.md](21-llm-as-judge-trajectory-eval.md)): the evaluation methodology Claw-Eval extends with cross-channel evidence.
- **HORIZON** ([27-horizon-long-horizon-degradation.md](27-horizon-long-horizon-degradation.md)): complementary -- HORIZON attributes failures; Claw-Eval scores consistency and safety.
- **LinuxArena** ([26-linuxarena-production-agent-safety.md](26-linuxarena-production-agent-safety.md)): production-safety evaluation; Claw-Eval provides the scoring framework LinuxArena could adopt.
- **ClawBench** ([34-clawbench-live-web-tasks.md](34-clawbench-live-web-tasks.md)): web-task benchmark in the same family; Claw-Eval is the evaluation framework.
- **Verifier/evaluator loops** ([11-verifier-evaluator-loops.md](11-verifier-evaluator-loops.md)): the online equivalent of Claw-Eval's post-hoc scoring.
- **Observability / tracing** ([24-observability-tracing.md](24-observability-tracing.md)): provides execution traces, one of the three evidence channels.
- **Permission modes** ([06-permission-modes.md](06-permission-modes.md)): the control surface that safety scoring evaluates.
- **AgentBench, SWE-bench Verified, tau-bench, GAIA**: earlier benchmarks with less evidence-channel discipline.

## When to Use (and When Not To)

**Use** Claw-Eval-style evaluation when:
- You ship agents to production and need safety and consistency signals, not just capability scores.
- You can afford K>=3 repeated runs per task (the budget scales linearly with K).
- The environment supports cross-channel instrumentation (execution traces + audit logs + snapshots).
- You have (or can author) rubric items that capture what "correct," "safe," and "robust" mean for your tasks.

**Do NOT** use it as-is when:
- Tasks are one-shot with no reproducible environment (snapshot comparison is meaningless).
- You lack rubric items and cannot author them -- hire domain experts or do not claim rigor. LLM judges without rubrics are vibes.
- Your agent's variance is dominated by external flakiness (network timeouts, rate limits) -- Pass^k becomes a measure of infrastructure reliability, not agent consistency.
- The evaluation budget is extremely constrained -- Claw-Eval is thorough but expensive.

## References

- arXiv:2604.06132 -- "Claw-Eval: Toward Trustworthy Evaluation of Autonomous Agents". https://arxiv.org/abs/2604.06132
- ClawBench (arXiv:2604.08523). https://arxiv.org/abs/2604.08523
- HORIZON (arXiv:2604.11978). https://arxiv.org/abs/2604.11978
- "Evaluation and Benchmarking of LLM Agents: A Survey", arXiv:2507.21504. https://arxiv.org/html/2507.21504v1
- tau-bench. https://arxiv.org/abs/2402.10200
- LinuxArena (arXiv:2604.15384). https://arxiv.org/abs/2604.15384
