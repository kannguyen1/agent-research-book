# 14 — Reflexion: Verbal Reinforcement Learning

**Definition.** Reflexion (Shinn et al., 2023, NeurIPS) is an agent architecture that learns across episodes without weight updates. After each episode, a self-reflection step converts environment feedback — a test failure, a binary reward, a reviewer's comment — into a short verbal lesson stored in episodic memory. On the next attempt, the agent reads its accumulated lessons and adjusts its behavior. The model improves not through gradient descent but through better self-instructions. It is verbal reinforcement learning: the critique is the "semantic gradient" that steers future behavior.

## Paper Origins

Reflexion was introduced by Noah Shinn, Federico Cassano, Ashwin Gopinath, Karthik Narasimhan, and Shunyu Yao at NeurIPS 2023 ("Reflexion: Language Agents with Verbal Reinforcement Learning", arXiv:2303.11366). The paper tested Reflexion across three domains:

- **ALFWorld** (embodied decision-making): Absolute improvement of 22% over ReAct baselines in just 12 iterative learning steps. The agent learned to avoid common dead-ends (e.g., picking up an object before verifying it's the correct one).
- **HotPotQA** (knowledge-intensive reasoning): 20% improvement over baseline. Reflections captured lessons like "When Wikipedia returns a disambiguation page, search for the specific entity name rather than the ambiguous term."
- **HumanEval** (code generation): 91% pass@1 with GPT-4 vs. 80% baseline — an 11% absolute gain. The paper introduced LeetcodeHardGym, a new benchmark of 40 hard-level LeetCode problems across 19 programming languages.

The conceptual breakthrough: Reinforcement learning requires reward signals, training infrastructure, and gradient updates — all unavailable when using hosted frontier models as black-box APIs. Reflexion showed you can substitute all three with a single LLM call that writes a paragraph. The "semantic gradient" is richer than a scalar reward: it carries specific, actionable feedback ("You used case-sensitive matching, but the tests expected case-insensitive behavior") rather than a number (-0.3).

## Comparison: Reflexion vs. RAP vs. Self-Refine

These three approaches all involve self-critique but at different levels:

| Dimension | Reflexion | RAP (Reasoning via Planning) | Self-Refine |
|-----------|-----------|------------------------------|-------------|
| Scope | Across episodes | Within one episode (tree search) | Within one episode (linear refine) |
| Feedback source | External environment + LLM | Internal LLM evaluation + simulated rollouts | Internal LLM self-critique |
| Learning signal | Episodic memory (persistent across runs) | No persistent memory | No persistent memory |
| Search structure | Linear retry with memory | MCTS over reasoning steps | Iterative refine (single path) |
| Best for | Repeated task families with ground-truth feedback | Single-episode reasoning with branching | Single-pass output quality improvement |
| Overhead | 1 extra LLM call per episode | 50-500× LLM calls | 2-5× LLM calls per refinement |

Reflexion is unique in being *the only one that learns across episodes*. RAP and Self-Refine apply more compute to a single task; Reflexion applies lessons learned from past tasks to future tasks. This makes Reflexion the closest analogue to "experience" in LLM agents.

## Architectur e

The Reflexion architecture has three cooperating components:

### 1. Actor
A standard ReAct agent (chapter 13) that performs the task. The Actor operates identically to a plain ReAct agent except for one difference: at the start of each episode, its system prompt includes the episodic memory of reflections from prior attempts. The Actor does not write reflections; it only reads them.

### 2. Evaluator
Grades the Actor's trajectory. In the simplest case, this is the environment itself: a test runner returns pass/fail; a game returns a score; an API returns a success code. In more complex cases, the Evaluator is a separate LLM call (or a heuristic) that produces structured feedback: "The agent correctly identified the bug location but the fix introduced a new edge case."

The paper found that *heuristic evaluators* (e.g., exact match against expected output) work best when available. LLM-based evaluators add noise but are necessary for open-ended tasks. A hybrid approach — heuristic first, fall back to LLM if no clear signal — balances reliability and coverage.

### 3. Self-Reflection Model
Given the full trajectory and the evaluator's verdict, the Self-Reflection model produces a compact lesson. The prompt template is carefully designed:

```
You are an advanced reasoning agent analyzing a failed trajectory.
Given the task, the full action/observation history, and the failure
signal, write a lesson for future attempts. Your lesson must:
1. Name the specific observation that was misinterpreted or the specific
   action that was wrong.
2. State the correct interpretation or action.
3. Propose a general rule for similar situations.
Keep the lesson under 3 sentences.
```

The "under 3 sentences" constraint is critical and empirically validated. Longer reflections contain more words but not more signal; they add context-bloat without improving the next episode's behavior.

## Mermaid Flow Diagram

```mermaid
flowchart TD
    subgraph Episode["Single Episode"]
        A["Task + Episodic Memory<br/>in System Prompt"] --> B["Actor (ReAct)<br/>runs task"]
        B --> C["Trajectory<br/>Thought/Action/Observation*"]
        C --> D["Evaluator<br/>scores trajectory"]
        D --> E{"Success?"}
        E -->|Yes| F["Return answer.<br/>Done."]
        E -->|No| G["Self-Reflection Model<br/>analyzes trajectory"]
        G --> H["Verbal lesson<br/>(≤ 3 sentences)"]
        H --> I["Append to episodic memory.<br/>Prune to last K=3 entries."]
    end

    I -.->|"Next episode reads memory"| A

    J["Episodic Memory<br/>(persistent across episodes)"] -.-> A
```

## Concrete Code: A Minimal Reflexion Loop

```python
from dataclasses import dataclass, field

@dataclass
class ReflexionAgent:
    actor: callable          # ReAct agent that takes (task, memory) → trajectory
    evaluator: callable      # (trajectory, environment) → Verdict
    reflector: callable      # (task, trajectory, verdict, prior) → str
    max_episodes: int = 5
    memory_size: int = 3

    def run(self, task: str, environment) -> str:
        episodic_memory: list[str] = []

        for episode in range(self.max_episodes):
            # Actor runs with accumulated reflections in its system prompt
            trajectory = self.actor(
                task=task,
                memory=episodic_memory,
                max_steps=20,
            )

            # Evaluator grades the run
            verdict = self.evaluator(trajectory, environment)

            if verdict.success:
                return verdict.answer

            # Reflect on failure
            lesson = self.reflector(
                task=task,
                trajectory=trajectory,
                verdict=verdict,
                prior_reflections=episodic_memory,
            )

            # A lesson that adds no signal is wasteful
            if self._is_generic(lesson):
                print(f"  Skipping generic lesson: {lesson[:80]}...")
                continue

            episodic_memory.append(lesson)
            episodic_memory = episodic_memory[-self.memory_size:]

        return "Failed after max episodes."

    def _is_generic(self, lesson: str) -> bool:
        """Filter out non-actionable reflections."""
        generic_markers = [
            "be more careful", "think step by step",
            "try harder", "pay attention",
        ]
        return any(m in lesson.lower() for m in generic_markers)
```

### Example of a Good vs. Bad Reflection

**Good reflection (actionable signal):**
> "I failed because `requests.get(url, timeout=5)` timed out on the third API call. The API documentation states a rate limit of 60 requests/minute. I should either batch requests or add a 1-second delay between calls. Rule: before calling any external API, check for documented rate limits in the tool description."

**Bad reflection (generic noise):**
> "I should try harder and be more careful about calling APIs. Next time I will think more before acting."

The difference: the good reflection names the *specific observation* (timeout on third call), the *specific cause* (rate limit), and the *specific fix* (check tool description for rate limits). The bad reflection is an internal monologue that gives the next episode no usable signal.

## When Self-Critique Helps vs. Hurts

The NeurIPS paper and follow-up work identified conditions where Reflection helps, hurts, or is neutral:

### Helps when:
- The environment provides **objective, non-noisy feedback** (tests pass/fail, compiler errors, game scores). The reflector adds interpretation on top of ground truth.
- Failures follow **systematic patterns** the model can name (e.g., "I keep forgetting to handle empty-list edge cases").
- The task requires **multiple attempts** and the cost of one reflection call is small compared to the cost of a wrong answer.

### Hurts when:
- The **evaluator is noisy**. If the verdict is wrong 30% of the time, reflections encode bad lessons that degrade future episodes. The paper showed this on HotpotQA with a weak evaluator: Reflexion *reduced* performance by 4%.
- The **actor and reflector share blind spots**. When both are the same model, the reflection often rationalizes failure rather than correcting it. The model writes "I failed because the problem was hard" rather than "I misread line 4 of the test output." Solution: use a different model family for the reflector, or ground the evaluation in tool-based checks.
- The **failure is unlearnable** — an environment bug, an ambiguous specification, or a genuinely novel edge case with no transferable pattern. Detecting this requires tracking "same failure, new lesson, same failure" cycles and escalating.

### Neutral / not worth the cost when:
- The **base agent already solves the task** reliably — the overhead of the reflection call is pure waste.
- Failures are **truly random** (network flakiness, race conditions) and no lesson will change the next outcome.

## Episodic Memory Design for Reflection Storage

The original paper used a simple last-K buffer. Production systems need more:

### 1. Semantic Retrieval Instead of last-K
Keep all reflections in a vector store. When starting a new episode, retrieve the K most similar reflections based on embedding similarity to the current task description. This means the agent gets lessons relevant to "deploying database migrations" when it's about to deploy, not lessons from an unrelated code-review task it did yesterday.

### 2. Reflection Lifecycle
Reflections should have metadata:
```python
@dataclass
class Reflection:
    text: str
    task_family: str           # e.g., "coding", "research", "deploy"
    created_episode: int
    times_retrieved: int = 0   # how often it was in context
    times_helpful: int = 0     # episodes where retrieval preceded success
    last_retrieved: str = ""   # timestamp
```

This enables automatic retirement: if a reflection has been retrieved 20 times and preceded success 0 times, it is likely noise and should be archived.

### 3. Reflection Consolidation
After N episodes within the same task family, a periodic consolidator merges related reflections:
```
Before consolidation (3 separate reflections):
- "Function params with default mutable args cause test pollution."
- "List default argument `def f(x=[])` shares state across calls."
- "Use `None` as default and initialize inside function."

After consolidation (1 compact lesson):
- "Mutable default arguments (e.g., `def f(x=[])`) cause state sharing
  across calls. Pattern: use `def f(x=None)` and `if x is None: x = []`."
```

This prevents the episodic memory from accumulating N near-identical lessons about the same pattern.

## Lyra's Reflexion Adoption

Lyra implements Reflexion across three agent tiers:

1. **Code-review agent** — After each review pass, if the verifier rejects the output, a reflection is stored. Over time, the code-reviewer accumulates lessons like "When reviewing TypeScript, always check for `as any` casts" or "PR descriptions longer than 500 words should be flagged for summarization."

2. **Research agent** — The research pipeline uses Reflexion to capture patterns like "multiple independent sources needed for high-stakes claims" and "when arXiv search returns 0 results, rephrase the query without year constraints."

3. **Deploy agent** — Each rejected deployment produces a reflection like "Database migration X was blocked because the staging environment wasn't in sync with production schema." Future deployments automatically check staging/prod schema parity before proceeding.

Lyra's implementation adds one key feature beyond the original paper: **cross-agent reflection sharing**. When the code-reviewer learns "check for hardcoded credentials," that lesson is surfaced (via relevance score) to the deploy agent and the research agent. The episodic memory becomes a shared organizational knowledge base, not a per-agent silo.

## Nested Research: Deeper Dimensions

### RLAIF Bridge
Reflexion's verbal lessons can be converted into preference data for RL fine-tuning (RLAIF — RL from AI Feedback). The pipeline: collect reflection-quality trajectories → have a stronger model rank which reflection led to an improvement → convert to preference pairs → fine-tune with DPO. Shinn et al.'s follow-up work explored this but found that fine-tuning on reflection data produced only marginal gains over pure in-context Reflexion for models at the GPT-4 level. For weaker models (GPT-3.5-turbo), the fine-tuned Reflexion variant consistently outperformed the in-context version.

### The "Maximum Reflection Depth" Problem
How many layers of reflection are useful? Reflexion is a one-layer meta-cognitive loop: the actor acts, the reflector reflects. What if the reflector could also reflect on its own reflections? Experiments at Anthropic and independent labs have tested "Reflexion-squared": a meta-reflector that critiques the reflector's lessons. Results are mixed: on coding tasks with clear test feedback, meta-reflection adds <1% gain. On open-ended creative tasks with ambiguous criteria, meta-reflection reduces overfitting to the specific evaluator's quirks. The practical takeaway: one layer is the sweet spot for most production systems.

### Reflexion with Different Actor/Reflector Models
The original paper used GPT-4 for both Actor and Reflector. Follow-up work by independent researchers found that using a stronger model for reflection (e.g., Opus as reflector, Sonnet as actor) improved lesson quality by 18% on HumanEval. Conversely, using a weaker model for reflection degraded results — the reflector needs to be at least as capable as the actor to produce useful critiques. Lyra's routing system (chapter 323) automatically assigns the strongest available model to the reflection step while economizing on actor calls.

### Reflexion in Multi-Turn Environments

The original Reflexion paper operated in single-task episodes: the agent attempts a task, reflects, retries the same task. Production agents face a different challenge: they move between tasks within a session, and reflections must transfer across task boundaries. A reflection about "always check API rate limits before making requests" is relevant when the agent moves from a web-scraping task to an API-integration task. But a reflection about "the `requests` library needs explicit timeout parameters" is noise when the agent switches to a task that doesn't use HTTP.

The multi-turn extension requires **reflection scoping.** Each reflection carries a task-family tag (e.g., "api-calls", "database-migrations", "code-review"). When a new task begins, the agent retrieves only reflections from the matching task family, plus any explicitly marked as "cross-cutting." This prevents the "reflection context-bloat" problem where a 20-episode session accumulates 60 reflections, 50 of which are irrelevant to the current task, and the agent's effective context window is 40% reflections and only 60% task-relevant data.

A further extension is **cross-task pattern discovery:** after N episodes across M task families, a meta-reflector scans all reflections and identifies cross-cutting patterns. "I notice that 7 of your 12 reflections across 4 task families involve premature termination — you stop investigating too early. Consider adding a verification step before submitting your final answer." This is the reflection equivalent of a senior engineer giving career advice based on patterns across projects, not just feedback on the most recent sprint.

### The Evaluator Is the Bottleneck

Every Reflexion practitioner discovers this: the reflection quality is bounded by the evaluator quality. If the evaluator cannot reliably distinguish "the agent was right but the test case was wrong" from "the agent made a mistake," the reflection encodes noise. Worse, if the evaluator is an LLM (as in the HotpotQA experiments in the original paper), the reflection inherits the evaluator's blind spots double-layered: the evaluator misjudges the trajectory, and the reflector reasons about that misjudgment as if it were ground truth.

The practical mitigation is a **multi-signal evaluator.** Instead of one LLM call producing a verdict, combine:
- Environment signals (test pass/fail, compiler errors, runtime exceptions, game state changes)
- Heuristic signals (did the agent's output match expected format? did it cite sources? was a tool called?)

The LLM evaluator then acts as a *synthesizer* of these signals, not as a primary judge. When the environment signal is unambiguous (test failed at line 42 with "expected 'hello' but got 'world'"), the LLM evaluator's role is to explain the failure, not to decide whether it occurred. When the environment signal is ambiguous (task "write a good essay" with no test), the LLM evaluator's judgment carries proportionally less weight in the final verdict.

### The "Goldfish Problem" — When Reflections Overfit to Recent History

A subtle failure mode: if the agent fails on episode 1 because of edge-case X, writes a reflection about X, then on episode 2 encounters a completely different task where X is irrelevant but the reflection biases the agent to over-check for X, the reflection has *degraded* performance. The agent becomes paranoid about X, examining every action for X-relevance, while missing the actual failure mode Y in the new task.

The paper did not study this because its experiments used repeated attempts at the same task. In multi-task production settings, a reflection should carry an **expiration condition:** "This rule applies when checking string matching functions. If the current task does not involve string matching, skip this reflection." Lyra implements this by storing reflections with a relevance classifier score — before loading a reflection into context, the system computes its relevance to the current task. Reflections below a threshold are not loaded.

## Trade-off Summary

| Property | Reflexion | No memory (plain ReAct) | Fine-tuning |
|----------|-----------|------------------------|-------------|
| Cost per improvement | 1 LLM call per reflection | 0 (but no learning) | $K in training compute |
| Improvement ceiling | Moderate (limited by context) | None (each attempt fresh) | High (weight update) |
| Interpretability | Very high (human-readable lessons) | N/A | Low (opaque weights) |
| Speed to deploy | Instant (no training) | Instant | Hours to days |
| Transfer across tasks | Good (within task family) | None | Variable |
| Risk of degradation | Low (lessons can be retired) | None | Higher (catastrophic forgetting) |

## References

- Shinn et al., "Reflexion: Language Agents with Verbal Reinforcement Learning", NeurIPS 2023 — https://arxiv.org/abs/2303.11366
- Reflexion official GitHub — https://github.com/noahshinn/reflexion
- Hao et al., "Reasoning with Language Model is Planning with World Model" (RAP), EMNLP 2023 — https://arxiv.org/abs/2305.14992
- Madaan et al., "Self-Refine: Iterative Refinement with Self-Feedback", NeurIPS 2023 — https://arxiv.org/abs/2303.17651
- Park et al., "Generative Agents: Interactive Simulacra of Human Behavior" (memory architecture), UIST 2023 — https://arxiv.org/abs/2304.03442
- Singer et al., "Memory Gym: Towards Endless Tasks to Benchmark Memory Capabilities of Agents", 2024 — https://arxiv.org/abs/2403.07815
- Bai et al., "Constitutional AI: Harmlessness from AI Feedback", 2022 — https://arxiv.org/abs/2212.08073
