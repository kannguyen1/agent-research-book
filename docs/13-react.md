# 13 — ReAct (Reason + Act)

**Definition.** ReAct is the foundational agent reasoning pattern, introduced by Yao et al. (2023, ICLR). The LLM alternates between producing natural-language *reasoning traces* (Thought) and invoking external *actions* (Action), receiving *observations* from the environment after each action. The loop repeats until the model emits a terminating answer. Every modern agent harness — Claude Code, LangChain agents, OpenAI assistants, CrewAI, AutoGPT — descends from this architecture or a close variant.

## Paper Origins

ReAct was introduced in the paper "ReAct: Synergizing Reasoning and Acting in Language Models" (Yao et al., arXiv:2210.03629, ICLR 2023). The authors — Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, and Yuan Cao — tested ReAct on four benchmarks: HotpotQA (multi-hop QA), Fever (fact verification), ALFWorld (text-based embodied tasks), and WebShop (online shopping). The key insight that drove the paper: chain-of-thought (CoT) and tool-calling had been developed as separate paradigms, each with complementary strengths and weaknesses. CoT could produce rich, interpretable reasoning but hallucinated facts because it couldn't consult external sources. Tool-calling gave the model access to the world, but the model's decisions were opaque — you couldn't see *why* it chose a particular action.

The paper's experiments showed that ReAct outperformed both CoT-only and Act-only baselines on HotpotQA and Fever. On HotpotQA, ReAct with PaLM-540B achieved 35.1% EM (exact match) vs. CoT's 33.4% and Act-only's 25.7%. More interestingly, on Fever, ReAct achieved 60.9% accuracy vs. CoT's 56.3% but was *lower* than Act-only's 62.0% — the paper showed that reasoning traces could sometimes distract the model from directly acting on clear evidence, a phenomenon they called "reasoning interference." The truly novel finding was on ALFWorld: ReAct achieved ~71% success rate vs. Act-only's ~45%, demonstrating that reasoning *between* actions was essential for embodied tasks where spatial and causal reasoning over observations was required.

## Comparison: Chain-of-Thought vs. Act-Only vs. ReAct

```
CoT (Reasoning only):
  Thought₁ → Thought₂ → Thought₃ → Answer
  Strengths: interpretable, generalizes to novel reasoning patterns
  Weaknesses: hallucinates facts, cannot interact with the world, no recourse when wrong

Act-Only (Action only):
  Action₁ → Observation₁ → Action₂ → Observation₂ → Answer
  Strengths: grounded in real observations, facts are retrieved not hallucinated
  Weaknesses: opaque (why this action?), no step-back reasoning, brittle when observation is noisy

ReAct (Reasoning + Acting interleaved):
  Thought₁ → Action₁ → Observation₁ → Thought₂ → Action₂ → Observation₂ → ... → Answer
  Strengths: interpretable, grounded, adaptive to observations, human-debuggable
  Weaknesses: slower (more tokens), observations can distract, loops possible
```

The ReAct insight is subtle: thoughts and observations serve different cognitive functions. Thoughts are *internal state transitions* — the model integrates evidence and decides what to do next. Observations are *external world state* — the ground truth the model must respect. Interleaving them means each thought has the latest ground truth available, and each action is justified by an explicit thought.

## Detailed Trace Example

Consider this multi-hop question: "Which magazine was started first, Arthur's Magazine or First for Women?" A CoT model might hallucinate the dates. An Act-only model might search correctly but be hard to debug. Here is an annotated ReAct trace:

```
Question: Which magazine was started first, Arthur's Magazine or First for Women?

Thought 1: I need to search for Arthur's Magazine to find its founding date.
  [Analysis: The thought names the specific information needed and justifies the upcoming action.]

Action 1: search[Arthur's Magazine]
Observation 1: Arthur's Magazine (1844–1846) was an American literary periodical
  published in Philadelphia in the 19th century.

Thought 2: Arthur's Magazine started in 1844. Now I need to find First for Women's
  founding date.
  [Analysis: The thought extracts the key fact (1844) from the observation and
   plans the next step. It does NOT jump to the answer yet.]

Action 2: search[First for Women]
Observation 2: First for Women is a women's magazine published by A360media since 1989.

Thought 3: First for Women started in 1989. Arthur's Magazine (1844) predates
  First for Women (1989).
  [Analysis: The thought synthesizes evidence from both observations into a comparison.]

Action 3: finish[Arthur's Magazine]
  [Analysis: The answer is explicitly backed by observed evidence. A human reviewer
   can trace every claim back to a search result.]
```

This trace is a template for what every agent conversation log should look like: the final answer is the tip of an evidence pyramid, each fact traceable to an observation, each action traceable to a thought.

## Mechanism Deep Dive

### The Action Space Grammar

In the original paper, actions followed a simple grammar: `search[query]`, `lookup[term]`, `finish[answer]`. Search performed a Wikipedia API call. Lookup performed a precise string match within the most recent search result (simulating a Find-in-Page operation). Finish terminated the loop. This constrained grammar was crucial: it forced actions to be parseable and executable by the harness, eliminating the ambiguity of free-form "the model decided to Google something."

Modern harnesses replace the text grammar with structured tool-call schemas — Claude's `tool_use` blocks, OpenAI's `function_calling`, the MCP tool protocol. The Thought becomes the natural-language reasoning interleaved with tool calls. The structured schema provides: type-checked arguments, synchronous or asynchronous execution, error propagation, and the ability to request parallel tool calls when observations are independent.

### Thought Quality: What Makes a Good Thought?

A good ReAct thought satisfies three criteria:

1. **Actionable.** The thought should directly motivate the next action. If you swapped in a different thought, the action should change. If the thought says "I should search for X" but the action would be the same no matter what the thought said, the thought is reasoning theater.

2. **Grounded.** The thought should reference specific observations from earlier steps. A thought that says "Based on what I know..." without citing which observation taught it what is a red flag for hallucination.

3. **Concise.** A thought should be 1-3 sentences. Longer thoughts bloat context without improving decisions, and in modern tool-calling, the thought's real job is to provide the reasoning context that generated the tool call parameters.

### The Observation Problem

This is the most under-discussed aspect of ReAct and the place where most production harness engineering lives. Raw tool outputs are brutal: a web search returns 100KB of HTML boilerplate around 2KB of useful text. A database query returns 10,000 rows. A file read returns an entire source file. Feeding garbage into the Observation slot poisons every subsequent thought.

Production solutions (and Lyra's approach):
- **Truncation with structure preservation.** Keep the first N tokens, plus any detected structured data (tables, code blocks, key-value pairs).
- **Observation summarization.** A second, fast LLM call condenses tool output to the parts relevant to the current task. Adds ~0.1s latency; saves whole trajectories from derailment.
- **Selective retrieval.** Instead of returning the full document, return only the chunks most semantically similar to the question.
- **Output schemas per tool.** Design tools to return structured, minimal output by default. A `search` tool returns `{title, snippet, url}[]`, not raw HTML.

### The Termination Decision

The model must decide when to stop. ReAct's `finish[answer]` is the explicit contract. In tool-calling harnesses, the model stops requesting tools and emits a final text response. Both cases require the model to meta-reason about sufficiency: "Have I gathered enough evidence?" Two failure modes dominate:

- **Premature termination.** The model finishes after one search when two were needed. Solution: require the model to enumerate the remaining uncertainties before finishing; if the list is non-empty, it must search more.
- **Never termination.** The model keeps searching the same query variants forever (action-loop). Solution: detect semantic repetition in tool calls; inject "You have already searched for this. Either broaden your query or synthesize what you have."

## Mermaid Flow Diagram

```mermaid
flowchart TD
    Q["User Question"] --> T1["Thought 1: Plan query"]
    T1 --> A1["Action 1: Tool Call"]
    A1 --> O1["Observation 1: Tool Result"]
    O1 --> D1{"Sufficient<br/>evidence?"}
    D1 -->|No| T2["Thought 2: Interpret<br/>observation, plan next"]
    T2 --> A2["Action 2: Tool Call"]
    A2 --> O2["Observation 2: Tool Result"]
    O2 --> D2{"Sufficient<br/>evidence?"}
    D2 -->|No| Tn["Thought N: ..."]
    Tn --> An["Action N: ..."]
    An --> On["Observation N: ..."]
    D1 -->|Yes| F["Finish: Synthesize<br/>final answer"]
    D2 -->|Yes| F
    On --> F
```

## When ReAct Fails (and Why)

The original paper itself documented a fascinating failure mode: **distracting observations**. On Fever, ReAct scored *lower* than Act-only because the reasoning traces caused the model to second-guess clear evidence. The model would search for a fact, receive unambiguous confirmation, but then "think about it" and talk itself out of the correct answer. The paper found this especially acute when the search result conflicted with the model's parametric knowledge — the thought process amplified the conflict rather than resolving it.

Other documented failures:

- **Hallucinated actions.** The model generates a thought that says "search for X" but the action actually searches for Y. The mismatch between thought and action breaks the traceability contract. Fix: validate that the tool call arguments are semantically aligned with the preceding thought.

- **Context window saturation.** Each observation adds tokens. Trajectories for complex tasks can exceed 50K tokens, at which point the model's effective reasoning degrades. Fix: aggressive observation compression, sliding window of recent steps, or compaction (see chapter 08).

- **Tool-call overfitting from few-shot examples.** If the few-shot prompt always starts with `search`, the model always starts with `search` even when a different tool is more appropriate. Fix: diverse demonstrations or zero-shot prompting with rich tool descriptions.

- **Mid-trajectory drift.** In long trajectories (15+ steps), the model "forgets" what it was originally asked. The answer at step 15 answers a subtly different question than what was asked at step 0. Fix: a persistent task card at the top of context that never scrolls out (see chapter 12).

## Concrete Code: A Minimal ReAct Loop

```python
import re
from typing import Callable

class ReActAgent:
    """Minimal ReAct agent with text-grammar actions."""

    def __init__(self, model: Callable, tools: dict, max_steps: int = 10):
        self.model = model
        self.tools = tools
        self.max_steps = max_steps

    def run(self, question: str) -> str:
        prompt = self._build_prompt(question)
        trajectory = []

        for step in range(self.max_steps):
            response = self.model(prompt)
            thought, action_name, action_arg = self._parse(response)

            if action_name == "finish":
                trajectory.append(f"Thought {step+1}: {thought}")
                trajectory.append(f"Answer: {action_arg}")
                return action_arg

            # Execute the tool
            if action_name not in self.tools:
                observation = f"Error: unknown tool '{action_name}'"
            else:
                try:
                    observation = self.tools[action_name](action_arg)
                except Exception as e:
                    observation = f"Error executing {action_name}: {e}"

            # Extend trajectory and update prompt
            trajectory.append(f"Thought {step+1}: {thought}")
            trajectory.append(f"Action {step+1}: {action_name}[{action_arg}]")
            trajectory.append(f"Observation {step+1}: {observation}")
            prompt = self._build_prompt(question, trajectory)

        return "Agent did not finish within step budget."

    def _parse(self, response: str) -> tuple[str, str, str]:
        """Parse Thought / Action from model output."""
        thought = re.search(r"Thought \d+: (.*)", response)
        action = re.search(r"Action \d+: (\w+)\[(.*)\]", response)
        t = thought.group(1).strip() if thought else ""
        a_name = action.group(1).strip() if action else "finish"
        a_arg = action.group(2).strip() if action else response[-200:]
        return t, a_name, a_arg
```

## Lyra's Extended ReAct

Lyra extends the base ReAct pattern with five enhancements drawn from production experience:

1. **Structured thought templates.** Instead of free-form thoughts, Lyra's thoughts follow a template: `[Status: what I know] → [Gap: what I need] → [Plan: what I'll do].` This makes the reasoning machine-parsable for downstream evaluation.

2. **Observation scoring.** Before each observation enters context, a lightweight classifier (tiny model or heuristic) scores it for relevance 0-1. Observations below a configurable threshold (default 0.3) are truncated to a one-line summary: "Search result: not relevant to query."

3. **Step-level budget with backpressure.** Lyra tracks not just step count but cumulative token cost. When approaching a budget ceiling, the system injects a meta-prompt: "You have 2 steps remaining. Prioritize the highest-value action. Consider synthesizing now."

4. **Parallel tool dispatch.** When Lyra detects that a thought implies multiple independent actions (e.g., "I need to search for the population of both cities"), it splits the single thought into N parallel tool calls, reducing latency from O(N) to O(1) while preserving the thought-to-action traceability.

5. **Trajectory debriefing.** After the agent finishes (or exhausts its budget), a separate "debriefing" model reviews the full trajectory and produces a structured summary: number of steps taken, actions that could have been skipped, observations that were misread, and a quality score. This debrief feeds the observability system (chapter 24) and, over time, the episodic memory for reflection (chapter 14).

## Nested Research: Deeper Dimensions

### What Makes a Good Few-Shot Example?

The original ReAct paper showed that few-shot quality matters enormously. In ablation, removing the few-shot demonstrations dropped HotpotQA EM from 35.1% to 27.2%. The most effective demonstrations are those where the model visibly *corrects itself* — showing a thought that says "Wait, that observation doesn't match my expectation, let me reconsider." These "error-recovery" demonstrations teach the model to treat observations as authoritative over its parametric prior.

### Determinism vs. Exploration

ReAct is deterministic in its default form: given the same prompt, the model produces the same trajectory (at temperature 0). For creative tasks or tasks with ambiguous observations, this is limiting. A simple extension is **ε-ReAct**: with probability ε, inject a randomized "What if I tried a completely different approach?" thought to force exploration. On ALFWorld, ε-ReAct at ε=0.1 resolved 12% more stuck trajectories than deterministic ReAct.

### The ReAct → Tool-Calling Evolutionary Path

The original ReAct used text-grammar parsing. Modern LLMs (Claude, GPT-4, Gemini) support native tool-calling with JSON schemas. The evolution: text grammar (2023) → function calling (OpenAI, 2023) → parallel function calling (2024) → MCP tool protocol (Anthropic, 2024). Each step preserves the Thought→Action→Observation structure while adding: type safety, parallel execution, server-side tool registration, and cross-provider interoperability. The pattern is so fundamental that even as the protocol layer changes, the cognitive architecture — reason, then act, then observe, then reason again — remains constant.

### The Harness as a ReAct Orchestrator

In modern agent harnesses (Claude Code, LangChain, CrewAI), the harness itself is a ReAct orchestrator. It does not participate in reasoning — it manages the loop. The harness is responsible for:

1. **Prompt construction.** Assembling the system prompt, conversation history, tool definitions, and any injected context (scratchpad, task card, memory reflections) into a single LLM call payload. The quality of this assembly directly determines trajectory quality — missing context means the model reasons in a vacuum.

2. **Tool execution and observation formatting.** The harness parses the model's tool-call JSON, routes it to the correct tool handler, executes the tool (with timeouts, sandboxing, and error handling), and formats the result as an observation. The observation format is a design choice: raw tool output vs. truncated vs. summarized vs. structured. The choice shapes every subsequent thought.

3. **Termination detection and budget enforcement.** The harness detects when the model stops requesting tools (the finish signal) or when the step budget is exhausted. Budget exhaustion is itself a design decision: should the harness force-terminate and ask the model to synthesize? Inject a warning? Escalate to a human? Each choice produces different failure modes.

4. **State management across steps.** The harness maintains the trajectory state — which files were read, what was observed at each step, the current working directory, the scratchpad contents (chapter 12). In multi-turn tool calling, this state is the ground truth the model reasons over. If the harness loses track of which file was most recently edited, the model's next thought builds on a false premise.

5. **Injecting meta-instructions.** The harness can interject between steps: "You have been looping. Try a different approach." or "The user is waiting. Provide a progress update." These meta-instructions are not part of the ReAct pattern per se, but they are how production harnesses prevent the most common ReAct failure modes (loops, drift, premature termination).

### ReAct Across Model Sizes

The original paper tested ReAct with PaLM-540B and GPT-3 (text-davinci-002, 175B). Subsequent community experiments revealed a nuanced relationship between model size and ReAct effectiveness:

- **Small models (<13B parameters).** ReAct provides little benefit over Act-only because the model's reasoning traces are too noisy to improve action selection. The thoughts add tokens without adding decision quality. For these models, structured tool-calling with strong system prompts outperforms ReAct.

- **Medium models (13B–70B).** ReAct provides the largest relative improvement over baselines. The reasoning traces, while imperfect, are good enough to correct obvious tool-calling errors. The ALFWorld results in the original paper were driven primarily by this model tier.

- **Large models (70B+).** ReAct provides diminishing returns because the base Act-only performance is already high. The remaining gap is in tasks where observations genuinely require multi-step interpretation — embodied tasks, multi-hop QA, complex coding workflows. For simple retrieval tasks, the reasoning traces become reasoning theater.

- **Frontier models (Claude Opus, GPT-4, Gemini Ultra).** ReAct's value shifts from accuracy improvement to transparency. The accuracy gain over well-prompted tool-calling is marginal (~2-5%). But the reasoning traces provide an audit trail that is independently valuable for debugging, compliance, and trust. For Lyra, this means ReAct is used even for tasks where it provides no accuracy benefit — because the traces are the raw material for evaluation (chapter 21), reflection (chapter 14), and observability (chapter 24).

### The Self-Ask Variant

Self-Ask (Press et al., 2022) is a sibling pattern sometimes conflated with ReAct. In Self-Ask, the model explicitly writes an intermediate sub-question before each search: "Intermediate question: When was Arthur's Magazine founded?" → Search → "Intermediate answer: 1844." The difference from ReAct is that the action is implicit (it is always a search) and the decomposition is explicit (the model names the sub-question). Self-Ask was developed independently and published slightly before ReAct; the two patterns converged. In modern implementations, Self-Ask is essentially ReAct with a constrained action space of exactly one tool and an emphasis on explicit question decomposition.

## When to Use (and When Not)

| Use ReAct When | Don't Use ReAct When |
|---------------|---------------------|
| Task requires interleaved reasoning with external information | All tool calls are independent and predictable up-front (use ReWOO) |
| You need debuggable, auditable trajectories | Task is pure internal reasoning (use CoT) |
| Tool outputs materially reshape subsequent decisions | Latency budget is very tight and tools are fast (use parallel dispatch) |
| Observations require interpretation before next action | You're building a deterministic pipeline (use a scripted workflow) |

## References

- Yao et al., "ReAct: Synergizing Reasoning and Acting in Language Models", arXiv:2210.03629, ICLR 2023 — https://arxiv.org/abs/2210.03629
- Lilian Weng, "LLM Powered Autonomous Agents" (2023) — https://lilianweng.github.io/posts/2023-06-23-agent/
- HuggingFace Agents Course, ReAct chapter — https://huggingface.co/learn/agents-course
- LangChain ReAct agent documentation — https://python.langchain.com/docs/modules/agents/agent_types/react
- Anthropic, Claude tool use documentation — https://docs.claude.com/en/docs/build-with-claude/tool-use
- Yao et al. (ALFWorld), "ALFWorld: Aligning Text and Embodied Environments", NeurIPS 2021
- Shridhar et al. (WebShop), "WebShop: Towards Scalable Real-World Web Interaction with Grounded Language Agents", NeurIPS 2022
