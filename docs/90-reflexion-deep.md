# 90 — Reflexion (Paper Deep-Dive): Verbal Reinforcement for Language Agents

**Paper.** Noah Shinn, Federico Cassano, Edward Berman, Ashwin Gopinath, Karthik Narasimhan, Shunyu Yao — *Reflexion: Language Agents with Verbal Reinforcement Learning* — Northeastern University / MIT / Princeton — NeurIPS 2023 — arXiv:2303.11366.

**One-line definition.** Reflexion is a gradient-free, weight-free optimization loop in which an Actor rollouts a trajectory, an Evaluator emits a scalar reward, and a Self-Reflection LLM distills that signal into first-person verbal reinforcement — a natural-language diagnosis of what went wrong and what to do differently — which is appended to episodic memory and re-injected on the next trial, turning sparse binary feedback into a semantic improvement direction without backprop or fine-tuning.

## Why This Paper Matters

Reflexion is the **ancestral paper for agent self-improvement without training.** Before Reflexion, the dominant paradigm for improving LLM agent behavior was either (a) better prompting (prompt engineering), (b) fine-tuning on task-specific data, or (c) RL-based policy optimization requiring hundreds to thousands of environment interactions. Reflexion introduced a fourth paradigm: **verbal reinforcement learning** — using the LLM's own language generation capability to analyze failures, produce corrective guidance in natural language, and inject that guidance into future attempts via in-context learning.

The paper's influence on the agent engineering landscape is difficult to overstate. The three-role decomposition (Actor / Evaluator / Self-Reflection) is now standard architectural vocabulary. The idea that "reflection" — explicit, language-mediated analysis of past failures — can substitute for weight updates has spawned an entire subfield: ReasoningBank, claude-mem, Meta TTS's PDR refinement, Hermes Agent, and virtually every "self-improving agent" system published since 2023 traces its conceptual lineage to this paper.

Reflexion is also notable for its **honesty about negative results.** The paper explicitly reports that Reflexion provides no benefit on WebShop (a complex e-commerce search task) and on Starchat-beta (a weaker open-source model). These negative results are as informative as the positive ones: they define the boundary conditions under which verbal reinforcement works (strong base models, reliable evaluation, tasks where error attribution is feasible) and where it does not (exploration-heavy tasks with ambiguous feedback, weak models incapable of self-diagnosis).

## Problem It Solves

**Three interconnected problems in LLM agent learning:**

1. **Classical RL is sample-inefficient for LLM agents.** Policy gradient methods require hundreds to thousands of trajectory rollouts to converge. When each rollout involves multiple LLM API calls, this is economically infeasible. Moreover, the action space of LLM agents (natural language) is vast and unstructured, making credit assignment — determining which specific token or reasoning step caused a failure — far harder than in traditional RL with discrete or continuous action spaces.

2. **Fine-tuning is often unavailable or undesirable.** Frontier models are accessed via API (no weight access). Even when weights are available, fine-tuning on a small number of task-specific trajectories risks catastrophic forgetting of general capabilities. And fine-tuning turns a general-purpose model into a task-specific one, sacrificing the flexibility that makes LLM agents valuable.

3. **Sparse binary feedback (pass/fail, correct/incorrect) is the most common and cheapest evaluation signal, but it provides no gradient about what to change.** Knowing you got a wrong answer on HotpotQA tells you nothing about which reasoning step was wrong or what you should have done instead. Reflexion's core bet is that an LLM can perform this **error attribution and corrective planning** from natural language — converting a binary "wrong" into a detailed "you made mistake X at step Y; next time, try Z instead."

## Core Idea: Verbal Reinforcement Learning

Traditional RL updates model weights via a scalar reward signal: θ ← θ + α * ∇_θ J(θ). Reflexion updates the agent's **effective policy** — which is the tuple {LLM, memory} — by appending natural-language reflections to memory:

```
Traditional RL:    scalar reward → weight gradient → updated model
Reflexion (VRL):   scalar reward → verbal reflection → updated memory → changed behavior via in-context learning
```

The key theoretical move is treating the memory buffer as part of the policy. The effective policy is π(a_t | s_t, mem) — the LLM conditioned on both the current state and the accumulated memory of past reflections. When a new reflection is appended to memory, the effective policy changes without any weight update. This is **learning through context manipulation rather than parameter manipulation.**

The paper explicitly positions this as a **policy iteration** analogue: the Actor rollouts a trajectory (policy evaluation), the Self-Reflection model analyzes the trajectory and reward (policy improvement — producing a "verbal gradient" that points toward better behavior), and the updated memory changes future trajectories (policy update). The iteration is outer-loop (across trials) rather than inner-loop (within a trial), matching the structure of episodic RL.

## Mechanism (Step by Step)

### (a) The Three-Role Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    REFLEXION FRAMEWORK                        │
│                                                             │
│  ┌──────────┐    ┌──────────┐    ┌──────────────────┐      │
│  │  ACTOR   │───▶│EVALUATOR │───▶│ SELF-REFLECTION  │      │
│  │   (Mₐ)   │    │   (Mₑ)   │    │     (Mₛᵣ)         │      │
│  │ ReAct/   │    │ Binary,  │    │ Verbal diagnosis  │      │
│  │ CoT loop │    │ heuristic│    │ of what went wrong│      │
│  └────┬─────┘    │ or LLM    │    └────────┬─────────┘      │
│       │          └──────────┘             │                 │
│       │                                   │                 │
│       │    ┌──────────────────────────────┘                 │
│       ▼    ▼                                                │
│  ┌────────────────────────────────────────────┐             │
│  │           EPISODIC MEMORY                   │             │
│  │  Short-term: current trajectory τ           │             │
│  │  Long-term:  last Ω reflections [sr₀...srₖ] │             │
│  └────────────────────────────────────────────┘             │
│                                                             │
│  ◀─────────── Outer loop (trial 0, 1, ..., max_trials) ───▶│
└─────────────────────────────────────────────────────────────┘
```

**Actor (Mₐ):** An LLM that generates trajectories (thought + action sequences) conditioned on the current environment observation AND the accumulated memory buffer. The paper uses ReAct for AlfWorld and HotpotQA, and direct code generation (with self-generated unit tests) for HumanEval/MBPP. The key difference from standard ReAct: the Actor's prompt includes historical self-reflections that prime it to avoid past mistakes.

**Evaluator (Mₑ):** Produces a scalar reward r_t for trajectory τ_t. Three implementations:
- **Binary exact match (EM):** For HotpotQA — compare generated answer to gold answer string. Simple, objective, and cheap.
- **Heuristic functions:** For AlfWorld — detect failure patterns programmatically (repeating the same action+response > 3 times, exceeding 30 steps without task completion). These heuristics encode domain knowledge about what failure looks like in AlfWorld's specific environment.
- **LLM-as-judge:** For coding tasks — generate unit tests from the problem description, run them against the generated code, return pass/fail per test. An additional LLM call can classify the nature of the failure.

**Self-Reflection model (Mₛᵣ):** The core innovation. Takes {trajectory τ_t, reward r_t, prior memory mem} and outputs a first-person, task-specific natural-language reflection sr_t. Example output format: "I took action a_i which led to error a_{i+1}. I should have taken a_i' instead, which would have resulted in a_{i+1}' because...". The reflection must be **actionable** — it must identify a specific mistake and propose a specific alternative, not just say "try harder" or "be more careful."

### (b) Episodic Memory Management

Memory has two layers:

**Short-term memory:** The current trajectory — all observations, thoughts, and actions within a single trial. This is the standard ReAct context and is reset at the start of each new trial.

**Long-term memory (episodic buffer):** A sliding window of up to Ω most recent self-reflections. Ω is typically 1–3, determined by context window constraints:
- **AlfWorld:** Ω = 3 (last 3 reflections stored)
- **HotpotQA:** Ω = 1–3 depending on the experiment
- **HumanEval/MBPP:** Ω = 1 (only the most recent reflection)

The small Ω is not laziness — it is a necessary design constraint. Each reflection is 50–200 tokens, and the Actor's context window is shared between the current trajectory, the task specification, few-shot examples, and the memory buffer. With Ω > 3, reflections would crowd out essential task context or trajectory history.

Memory is **append-only with FIFO eviction** — new reflections push out the oldest when Ω is exceeded. There is no editing, merging, or prioritization of stored reflections. The paper acknowledges this as a limitation and suggests vector DBs or SQL-backed stores as future extensions for long-running agents.

### (c) The Iterative Loop (Algorithm 1 from the Paper)

```
Initialize Mₐ, Mₑ, Mₛᵣ; mem ← []
t ← 0

# Trial 0: no prior reflections
τ₀ ← roll_out(Mₐ, task, mem=[])
r₀ ← Mₑ(τ₀)
sr₀ ← Mₛᵣ(τ₀, r₀, mem=[])
mem ← [sr₀]                    # trim to Ω if needed

# Subsequent trials: memory-aware
while Mₑ(τ_t) ≠ success and t < max_trials:
    t ← t + 1
    τ_t ← roll_out(Mₐ, task, mem)    # Actor sees prior reflections
    r_t ← Mₑ(τ_t)
    sr_t ← Mₛᵣ(τ_t, r_t, mem)        # Reflection sees prior reflections too
    mem ← append_and_trim(mem, sr_t, Ω)

return τ_t
```

Key properties of the loop:
- **Environment resets each trial.** The Actor starts fresh — it does not continue from where the previous trial left off. This is a crucial design choice: Reflexion is about learning **what to do differently on the next attempt**, not about recovering within a single attempt. It mirrors human behavior: when you fail at a task, you restart with a better strategy, you don't continue from the failure point.
- **Reflections condition on prior reflections.** Mₛᵣ sees the full memory buffer, so reflection sr_t can reference sr_{t-1} (e.g., "I tried the suggestion from the previous reflection but it didn't work because..."). This enables cumulative learning across trials.
- **Maximum trials is a hard cap.** The agent does not loop indefinitely. If it cannot succeed within max_trials, it returns the last trajectory. This bounds cost and prevents infinite loops on impossible tasks.

### (d) Task-Specific Instantiations

**AlfWorld (decision-making, 134 environments):** Actor uses ReAct. Evaluator uses heuristic functions (stuck detection, step limit). Self-Reflection analyzes the trajectory and reward to identify which specific action was wrong and why. Heuristic evaluation achieves 130/134 tasks; GPT-based evaluation also works but is more expensive and not more effective in this domain.

**HotpotQA (multi-hop reasoning, 100 questions):** Actor uses ReAct or CoT. Evaluator uses exact match against gold answers. Self-Reflection identifies reasoning gaps — e.g., "I retrieved document A which answered sub-question 1 but failed to retrieve document B needed for sub-question 2; I should search for [specific query] next time."

**HumanEval / MBPP (code generation):** Actor generates code directly (zero-shot, no ReAct loop). Evaluator generates unit tests, runs them, returns pass/fail. Self-Reflection analyzes which tests failed and why, suggesting code fixes. This is the most impactful instantiation — HumanEval pass@1 goes from 80.1% (GPT-4 one-shot) to 91.0% (Reflexion + GPT-4).

**LeetcodeHardGym (40 hard problems, post–Oct 2022, 19 languages):** A stress test for OOD generalization. Problems were released after GPT-4's training cutoff, ensuring the model cannot have memorized solutions. Baseline GPT-4 achieves 7.5% pass@1; Reflexion + GPT-4 reaches 15.0%. The doubling is impressive, but the low absolute numbers underscore the difficulty.

## Empirical Results

### Coding Benchmarks

| Benchmark | GPT-4 Baseline | Reflexion + GPT-4 | Absolute Gain |
|-----------|---------------|-------------------|---------------|
| HumanEval (Python) pass@1 | 80.1% | **91.0%** | +10.9 pp |
| MBPP (Python) pass@1 | 80.1% | **77.1%** | −3.0 pp |
| HumanEval (Rust, 50 hardest) | 60.0% | **68.0%** | +8.0 pp |
| MBPP (Rust) | 70.9% | **75.4%** | +4.5 pp |
| LeetcodeHardGym (Python) | 7.5% | **15.0%** | +7.5 pp |

**The MBPP anomaly.** MBPP Python is the only benchmark where Reflexion **underperforms** the baseline. The paper's analysis: MBPP problems have a higher rate of **false-positive self-tests** (16% vs. 1.4% on HumanEval). A false-positive test passes on incorrect code, causing the evaluator to report success when the code is actually wrong. Reflexion then stores a reflection that says "the code passed all tests, no changes needed" — actively harmful, because it prevents the agent from discovering and fixing the real bug. This is a critical finding: **self-reflection cannot fix confidently wrong evaluators.** The evaluator must be more reliable than the actor, or the feedback loop degrades rather than improves performance.

### AlfWorld and HotpotQA

| Setting | Baseline | Reflexion | Notes |
|---------|----------|-----------|-------|
| AlfWorld | ReAct (plateau at ~108/134) | **130/134** (12 trials) | Heuristic evaluation |
| HotpotQA (N=100) | ReAct + GPT-4: 0.39 EM | **0.51** | CoT variants higher in ablation |
| HotpotQA (CoT + GT reasoning) | Baseline CoT gets 39% wrong even with gold reasoning traces | Reflexion +14% without gold | Verbal reflection adds value beyond "more context" |

### Key Ablation: EPM vs. Reflexion

**EPM (Episodic Memory only)** stores the raw prior trajectory without verbal reflection. **Reflexion** stores the verbal reflection. On HotpotQA, Reflexion outperforms EPM by **~8% absolute** — the verbal abstraction adds significant value beyond simply re-presenting the prior attempt. This is evidence that the Self-Reflection model's summarization and diagnosis step is doing real cognitive work, not just acting as a context-stuffing mechanism.

### The Starchat-beta Negative Result

On HumanEval Python, Starchat-beta (a 15B open-source model):
- **Baseline: 26% pass@1**
- **Reflexion: 26% pass@1** (no improvement, average over 8 trials)

The paper's interpretation: **self-correction via verbal reflection is an emergent capability of sufficiently strong models.** Weaker models cannot reliably diagnose their own errors — their self-reflections are vacuous, off-target, or actively misleading. This finding has aged well: even in 2025–2026, self-reflection and self-improvement techniques consistently show larger gains on frontier models than on smaller open-source ones.

### The WebShop Negative Result

WebShop is a complex e-commerce search task requiring exploration across many product pages with ambiguous queries. Reflexion provides **no improvement** after a few trials and the reflections are judged as unhelpful. The paper's analysis: WebShop requires **diverse, precise search behavior** across a large state space. Verbal reflections that say "search for X instead of Y" are insufficient — the agent needs a fundamentally different exploration strategy, not a corrected search query. This defines a boundary condition: Reflexion works when failures are attributable to specific, correctable mistakes in reasoning or action selection; it fails when the task requires broad exploration or when the space of possible corrections is too large for natural language to capture.

## Failure Modes and Limitations

**1. Binary/sparse eval dependency.** If Mₑ is uninformative (only says "wrong" without indicating where or why), Mₛᵣ must infer the error location from the trajectory alone. This inference can be wrong — the reflection model may attribute failure to the wrong step, propose an irrelevant fix, or hallucinate a causal relationship. The paper's solution is to make evaluators as informative as possible (unit test results, not just pass/fail; heuristic failure detection, not just task timeout), but this is domain engineering, not a general solution.

**2. Local minima and exploration.** Reflexion can plateau in non-convex policy spaces. If the reflection model consistently proposes the same type of fix (e.g., "search with different keywords"), and that fix category is insufficient, the agent cycles through minor variations without discovering a qualitatively different approach. The WebShop negative result is the canonical example — the agent needs to explore entirely different product categories or search strategies, but the reflection model only knows how to tweak the current strategy.

**3. False-positive evaluations (MBPP).** Self-generated unit tests are a double-edged sword. On HumanEval, they work well (1.4% false positive rate). On MBPP, they fail often (16%). The difference: HumanEval problems tend to have clear input-output specifications that map cleanly to test cases; MBPP problems have more ambiguous specifications where multiple interpretations are valid, making automated test generation unreliable. The broader lesson: **automated evaluation is only as good as the test-generation mechanism.** For Reflexion to work, the evaluator must have a false-positive rate near zero.

**4. Sliding-window memory is crude.** Ω = 1–3 is a hard cap driven by context window limits, not by optimal learning dynamics. In long campaigns (hundreds of trials), useful reflections from early trials are evicted and forgotten. The paper points to vector databases and SQL-backed stores with semantic retrieval as future work — storing all reflections and retrieving the most relevant ones per query rather than the most recent ones.

**5. Context window competition.** Reflections compete with task context, few-shot examples, and trajectory history for limited context window space. When the trajectory is long (complex multi-step tasks), there may be no room for reflections at all. This is a fundamental tension in the architecture: more context for the current task means less room for learning from past tasks, and vice versa.

**6. TDD limitations (explicitly named in Section 5).** Non-deterministic code (randomness, timing-dependent behavior), impure functions (database queries, network calls), hardware-dependent code (GPU-specific operations), and parallel/concurrent code cannot be reliably tested with self-generated unit tests. Reflexion's code improvement loop is limited to deterministic, pure, single-threaded functions — a significant subset of real-world programming, but not all of it.

**7. Safety and misuse.** The paper's Section 6 notes that Reflexion amplifies agent autonomy — an agent that learns from its mistakes can attempt more ambitious tasks and persist longer. This is a dual-use concern: the same mechanism that helps an agent debug code can help an agent circumvent safety restrictions through iterative refinement. The paper frames interpretability (reflections are human-readable) as a partial mitigation.

## Variants and Ablations

**Evaluator types:** Heuristic (AlfWorld) vs. GPT-based (AlfWorld, coding). Heuristic evaluation reaches 130/134 on AlfWorld, slightly better than GPT-based. The lesson: when domain knowledge can be encoded as deterministic rules, use rules. LLM evaluators are for domains where rules are infeasible.

**Memory size Ω:** Ω = 1 for code (HumanEval, MBPP, LeetcodeHardGym), Ω = 3 for AlfWorld, Ω = 1–3 for HotpotQA. Larger Ω does not consistently help because (a) older reflections become less relevant as the agent's strategy evolves, and (b) they consume context window space needed for the current trajectory.

**Reflection types (code setting, Table 3 — Rust 50 hardest):**
- Full Reflexion: **68%**
- No test generation (reflection only, no execution feedback): **52%** (below 60% baseline — reflection without execution feedback is worse than no reflection at all)
- No self-reflection (tests but no NL lesson): **60%** (matches baseline — tests alone don't help without verbal diagnosis)

This ablation is decisive: **both test execution AND verbal reflection are necessary.** Neither alone provides gains on hard code tasks. Tests tell you something is wrong; reflection tells you what to change.

## When to Use, When Not

**Use Reflexion when:**
1. The environment returns reliable, cheap, and informative feedback (unit tests, exact match, heuristic failure detection). The evaluator's false-positive rate must be near zero.
2. Multiple attempts per task are allowed and the cost of additional attempts is acceptable.
3. The base model is strong enough to generate corrective language from sparse feedback. GPT-4 class models show large gains; Starchat-beta class models show none.
4. Failures are attributable to specific, correctable mistakes in reasoning or action selection — not to insufficient exploration or fundamental capability gaps.

**Avoid (or temper expectations) when:**
- One-shot, no-eval scenarios where there is no feedback loop to drive reflection.
- Noisy judges where false positives are common — reflection amplifies evaluator errors.
- Exploration-heavy tasks (WebShop evidence) where the space of possible corrections is too large for natural language to enumerate.
- Weak base models for which self-diagnosis is unreliable.
- Non-deterministic, impure, or parallel code where self-generated unit tests are unreliable.

## Implications for Harness Engineering

Reflexion is the ancestral paper for **agent self-improvement without training.** In this corpus, later systems keep the same move — **persist what you learned in language** — while engineering better storage, retrieval, and selection:

- **[14-reflexion](14-reflexion.md):** Operator pattern (evaluator + reflector + last k); the paper backs the specific k and delta values.
- **[13-react](13-react.md):** The Actor scaffold for two of three task families. Reflexion's "policy = LLM + mem" is ReAct-compatible out of the box.
- **[09-memory-files](09-memory-files.md):** The out-of-session analogue. The paper's in-context memory is the intra-task version; persistent reflection logs across runs are the inter-task version. Both store verbal lessons; they differ in storage medium (context window vs. file system) and retrieval mechanism (FIFO vs. file read).
- **[81-reasoningbank](81-reasoningbank.md):** Structured experience banks are an evolution — verbalized failures → reusable priors with richer indexing (embedding-based retrieval) than Reflexion's sliding list. ReasoningBank generalizes Reflexion's memory from "last 3 reflections" to "all reflections, retrieved by relevance."
- **[77-meta-tts-agentic-coding](77-meta-tts-agentic-coding.md) (PDR):** Parallel-Distill-Refine conditions fresh rollouts on compressed prior outcomes. Reflexion conditions the next trial on distilled text. Both are "summarize or reflect, then re-attempt" without weight updates. The difference: PDR's summaries are multi-rollout, tournament-scaled (many rollouts summarized into one); Reflexion is lighter, trial-local (one trial → one reflection → one next trial).
- **[90-reflexion-deep](90-reflexion-deep.md):** This file — paper-grounded mechanism and numbers.

**Positioning sentence:** In this corpus, Reflexion is the ancestral paper for agent self-improvement without training. Later systems (ReasoningBank, claude-mem–style file memory, PDR-style reuse) keep the same fundamental move — persist what you learned in language — while engineering better storage, retrieval, and selection mechanisms on top of the basic verbal RL loop.

## Connections to Other Work

- **[13-react](13-react.md):** Supplies the trajectory scaffold (Thought → Action → Observation). Reflexion wraps an outer improvement loop around ReAct's inner execution loop.
- **Self-Refine (Madaan et al., 2023):** Contrasted in the paper's related work. Self-Refine has no memory and no long-horizon decision-making — it refines within a single response. Reflexion adds episodic memory and multi-trial improvement.
- **CodeT / AlphaCode / Self-Debugging / CodeRL:** Test execution without the error → NL → next trial bridge. Reflexion's contribution is converting execution feedback into natural-language corrective guidance that persists across trials.
- **In-context policy iteration (Brooks et al.):** Memory-augmented actors cited as motivation. Reflexion implements a specific form: verbal reflections as the memory content, appended to the actor's context.

## Key Takeaways

1. **Three-role decomposition** (Actor, Evaluator, Self-Reflection) is the portable blueprint. Harness designers swap Mₑ per domain (judge, heuristic, EM, pytest) and keep the architecture.
2. **Verbal RL = no gradients.** Gains on HumanEval hit 91% pass@1 vs. ~80% one-shot GPT-4 — large on strong models, zero on Starchat-beta in the paper's own table. Model strength is a prerequisite.
3. **Last-k memory (Ω = 1–3) is not laziness.** It is a necessary cap under context window limits, documented to 1 for code and 3 for AlfWorld.
4. **Self-tests can lie.** MBPP shows higher false-positive rates (16%) than HumanEval (1.4%). Reflection cannot fix confidently wrong evaluators — it amplifies their errors.
5. **Reflexion is not universal.** WebShop is a negative result; exploration-bound tasks need different machinery. Starchat-beta is a negative result; weak models cannot self-diagnose. Both define the boundary conditions for the technique.

## References

- Shinn, N., Cassano, F., Berman, E., Gopinath, A., Narasimhan, K., Yao, S. (2023). *Reflexion: Language Agents with Verbal Reinforcement Learning.* NeurIPS 2023. arXiv:2303.11366. <https://arxiv.org/abs/2303.11366>
- Code: <https://github.com/noahshinn024/reflexion>
- Yao, S. et al. (2023). *ReAct: Synergizing Reasoning and Acting in Language Models.* ICLR 2023.
- Wei, J. et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models.* NeurIPS 2022.
- Shridhar et al. (2021). *ALFWorld*; Yang et al. (2018). *HotpotQA*; Chen et al. (2021). *HumanEval*; Austin et al. (2021). *MBPP*; Cassano et al. (2022). *MultiPL-E* (Rust translation).
- Madaan et al. (2023). *Self-Refine: Iterative Refinement with Self-Feedback.* NeurIPS 2023.
