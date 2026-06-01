# 17 — ReWOO: Reasoning Without Observation

**Definition.** ReWOO (Reasoning WithOut Observation, Xu et al., 2023) decouples reasoning from observation completely. The Planner emits a full plan with symbolic placeholders for tool outputs. The Worker executes every tool call — independent ones in parallel — and binds results to placeholders. The Solver synthesizes the final answer from the plan and all observed evidence. Total LLM cost: exactly 2 calls (Planner + Solver), regardless of how many tool calls the task requires. This is the pattern for production systems where token cost and latency dominate.

## The Problem: ReAct's Linear Cost Penalty

In ReAct, every tool call is followed by a full LLM re-prompt with the entire growing conversation history. For an N-step task:

- LLM calls: N
- Token cost per call: grows linearly as history accumulates
- Total tokens: O(N^2) in the worst case (each call re-processes all prior observations)

A 10-step task with ~5K tokens of history per step costs roughly 10 separate LLM calls totaling ~275K tokens processed. ReWOO does the same task in 2 calls consuming maybe 40K tokens total. The paper reports ~5x token reduction while maintaining or improving accuracy on HotpotQA.

The deeper issue is parallelism. Many tool calls are independent. Searching for "capital of France" and "capital of Germany" don't need to happen sequentially — but ReAct serializes them because the model's thought process is inherently sequential. ReWOO's plan-format makes independencies explicit, enabling parallel execution.

## Paper Origins

ReWOO was introduced in May 2023 by Binfeng Xu, Zhiyuan Peng, Bowen Lei, Subhabrata Mukherjee, Yuchen Liu, and Dongkuan Xu (arXiv:2305.18323). The paper tested ReWOO across six benchmarks: HotpotQA, TriviaQA, Natural Questions, SQuAD, WebQuestions, and Curated. Key findings:

- **+4% accuracy** over ReAct on HotpotQA
- **~5x token reduction** vs. ReAct across all benchmarks
- **Robust to tool failure** — the Planner's global view means a single failed tool call doesn't derail a trajectory as easily as in ReAct
- **Successfully distilled** from GPT-3.5 (175B) Planner to Alpaca 7B via instruction fine-tuning, with only 2% accuracy drop

The fine-tuning result is particularly notable: because the Planner's output doesn't depend on actual tool results (it only depends on the task description), training data can be generated entirely offline without executing any tools. This means the expensive Planning step can be distilled to a small, fast model without ever running the full pipeline at scale.

## Architecture: Three Modules, Two LLM Calls

```
User Task
    │
    ▼
┌──────────────────────────────────────────────┐
│  PLANNER (1 LLM call)                         │
│  Input: task description + tool signatures    │
│  Output: numbered plan with #E placeholders   │
│  Plan:                                        │
│    #E1 = Search[capital of France]            │
│    #E2 = Search[capital of Germany]           │
│    #E3 = Calculator[population(#E1)           │
│           + population(#E2)]                  │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│  WORKER (0 LLM calls)                         │
│  Input: plan with placeholders                │
│  Build dependency DAG from #E references      │
│  Execute independent calls in parallel        │
│  Bind results to placeholders                 │
│  Output: plan with all #E resolved            │
└──────────────────┬───────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────┐
│  SOLVER (1 LLM call)                          │
│  Input: original task + plan + all evidence   │
│  Output: final answer                         │
└──────────────────────────────────────────────┘
```

### The Dependency Graph

The Worker's core operation is building a directed acyclic graph (DAG) from placeholder references:

```python
def build_dag(plan: str) -> dict[str, set[str]]:
    """Parse #E references to determine execution order."""
    steps = parse_placeholders(plan)  # → ["#E1", "#E2", "#E3"]
    deps = {}
    for step_id, step_text in steps.items():
        # Find all #E references within this step's query
        refs = re.findall(r"#E\d+", step_text)
        deps[step_id] = set(refs) - {step_id}  # remove self-reference
    return deps

# Example: {"#E1": set(), "#E2": set(), "#E3": {"#E1", "#E2"}}
# #E1 and #E2 have no dependencies → execute in parallel
# #E3 depends on both → execute after #E1 and #E2 complete
```

This is classic topological sort. The Worker executes level by level: all nodes with satisfied dependencies fire in parallel, their results are bound to the placeholder variables, and the next level unlocks.

## Mermaid Flow Diagram

```mermaid
flowchart TD
    Task["User Task"] --> Planner["PLANNER<br/>1 LLM call"]
    Planner --> Plan["Plan with placeholders:<br/>#E1 = Search[...]<br/>#E2 = Search[...]<br/>#E3 = Compose[#E1, #E2]"]

    Plan --> W1["Worker: Parse DAG"]
    W1 --> W2A["Execute #E1 (parallel)"]
    W1 --> W2B["Execute #E2 (parallel)"]
    W2A --> W3["Bind results: #E1=67M, #E2=4T"]
    W2B --> W3
    W3 --> W4["Execute #E3 (depends on E1,E2)"]
    W4 --> Evidence["All evidence bound:<br/>#E1=67.97M, #E2=4.07T, #E3=1.657e25"]

    Evidence --> Solver["SOLVER<br/>1 LLM call"]
    Solver --> Answer["Final Answer"]
```

## Concrete Code: ReWOO Implementation

```python
import re
import asyncio
from collections import defaultdict

class ReWOOAgent:
    """Minimal ReWOO agent: 2 LLM calls, parallel tool execution."""

    def __init__(self, planner_llm, solver_llm, tools: dict):
        self.planner = planner_llm
        self.solver = solver_llm
        self.tools = tools

    async def run(self, task: str) -> str:
        # Phase 1: Plan (1 LLM call)
        plan = self.planner.generate(
            system="You are a planner. Given a task and tool descriptions, "
                   "produce a numbered plan using #E1, #E2... placeholders "
                   "for tool results. Mark dependencies explicitly.",
            prompt=f"Task: {task}\n\nAvailable tools: {self._describe_tools()}",
        )

        # Phase 2: Execute (0 LLM calls, parallel where possible)
        dag = self._parse_dag(plan)
        evidence = {}
        executed = set()

        while len(executed) < len(dag):
            # Find steps whose dependencies are all resolved
            ready = [
                step_id for step_id, deps in dag.items()
                if step_id not in executed and deps.issubset(executed)
            ]
            if not ready:
                raise RuntimeError("Circular dependency or unreachable step")

            # Execute ready steps in parallel
            tasks = []
            for step_id in ready:
                task_query = self._resolve_placeholders(dag[step_id]["query"],
                                                         evidence)
                tasks.append(self._execute_step(step_id, task_query))

            results = await asyncio.gather(*tasks)
            for step_id, result in results:
                evidence[step_id] = result
                executed.add(step_id)

        # Phase 3: Solve (1 LLM call)
        return self.solver.generate(
            system="You are a solver. Given the original task, the plan, "
                   "and all evidence gathered, produce the final answer.",
            prompt=f"Task: {task}\n\nPlan:\n{plan}\n\n"
                   f"Evidence:\n{self._format_evidence(evidence)}",
        )

    def _parse_dag(self, plan: str) -> dict:
        """Extract steps and dependencies from the plan text."""
        dag = {}
        for match in re.finditer(r"(#E\d+)\s*=\s*(\w+)\[(.+?)\]", plan):
            step_id, tool, query = match.groups()
            # Find placeholder references in the query
            deps = set(re.findall(r"#E\d+", query))
            dag[step_id] = {"tool": tool, "query": query, "deps": deps}
        return dag

    async def _execute_step(self, step_id: str, query: str) -> tuple:
        """Execute a single tool call and return the result."""
        return step_id, "result of executing: " + query
```

## Comparison: ReWOO vs. Plan-and-Solve (Chapter 16)

ReWOO and Plan-and-Solve both front-load planning, but they diverge on execution:

| Dimension | Plan-and-Solve | ReWOO |
|-----------|---------------|-------|
| Planning granularity | High-level subtask descriptions | Tool calls with exact queries |
| Variable binding | Implicit — executor must track state between steps | Explicit — #E placeholders are a binding contract |
| Parallelism | Sequential by default | DAG-driven, parallel by default |
| Plan revision | Executor can re-prompt planner mid-execution | Single-pass plan; no revision mid-execution |
| Model dependency | Planner and Executor can be different models | Planner and Solver can be different models |
| Best for | Open-ended tasks where plan will change | Predictable tasks where all tool calls are known up-front |

ReWOO is essentially Plan-and-Execute with an explicit variable-binding contract and DAG-based parallelism. The variable binding is the key innovation: it forces the Planner to think in terms of inputs and outputs, which makes the plan machine-verifiable and parallelizeable.

## Trade-offs and When ReWOO Wins

### ReWOO's advantages:
- **Token efficiency:** 2 LLM calls regardless of task complexity. For batch processing (100 questions/hour), this is the difference between a $3/hour and a $15/hour LLM bill.
- **Latency:** Independent tool calls execute in parallel. A 6-tool task with 3 independent pairs takes wall-clock time of the longest path (2 sequential calls), not 6.
- **Plan verifiability:** The placeholder syntax lets a linter check that every #E reference resolves, every tool exists, and the dependency graph has no cycles. ReAct trajectories can't be checked before execution.
- **Fine-tuning friendliness:** Planner data can be generated without running tools. A team can annotate 1,000 plans offline, fine-tune a small model, and get strong planning behavior for pennies.

### ReWOO's limitations:
- **Brittle plans.** If a search returns unexpected results (e.g., a disambiguation page instead of the target article), ReWOO's Plan is already committed. ReAct would notice "that observation doesn't answer my question" and adapt; ReWOO marches forward with garbage in the #E variables. Mitigations: the Planner can output "Plan B" branches; the Worker can trigger a re-plan on critical tool failures; the Solver can flag when evidence contradicts the plan.
- **No observation-driven re-planning.** ReWOO assumes the Planner's initial model of the world is correct. In exploratory tasks (e.g., "investigate why this bug occurs"), the initial plan is often wrong because the Planner doesn't know what it doesn't know. Hybrid approaches — ReWOO for known steps, ReAct for exploration steps — are emerging.
- **Planner quality bottleneck.** ReWOO only works if the Planner is strong enough to produce a complete, correct plan from the task description alone. Weak Planners (small models, poorly prompted) produce vague queries that return useless results, and the Solver inherits an evidence pile of garbage.

### Hybrid: ReWOO + ReAct

The production state of the art is hybrid: run ReWOO for the predictable portions, fall back to ReAct when observations invalidate the plan. In Lyra:

```python
def run_hybrid(task):
    plan = planner.plan(task)
    evidence = {}
    for step in plan.execute_parallel_where_possible():
        result = execute_tool(step)
        evidence[step.id] = result
        # If result is surprising, switch to ReAct for remaining steps
        if is_surprising(result, step.expected_output):
            remaining = plan.remaining_steps(step.id)
            react_result = react_agent.run(task, evidence, remaining)
            return react_result
    return solver.solve(task, plan, evidence)
```

## Lyra's ReWOO Adoption

Lyra uses ReWOO in three specific contexts:

1. **Documentation Q&A.** When a user asks a question that can be answered by searching the Lyra documentation, the Planner emits search queries against the doc index, the Worker runs them in parallel, and the Solver synthesizes. This path serves ~70% of doc-related queries at 2 LLM calls instead of 5+.

2. **Pre-flight checks.** Before every deploy, Lyra runs a ReWOO plan: check staging status, check production schema, check recent migration status, verify CI status. All four are independent → run in parallel → Solver emits a go/no-go. This replaces what used to be a sequential 4-step ReAct loop.

3. **Research data gathering.** The deep-research pipeline uses ReWOO for the "gather phase": the Planner identifies N independent information needs (e.g., "What is the GDP of France?", "What is the population of France?", "What is the area of France?"), the Worker fetches them in parallel, and the Solver integrates the evidence into the research draft. The exploratory analysis phase then switches to ReAct because the findings reshape the research direction.

## Nested Research: LLMCompiler

LLMCompiler (Kim et al., 2024, arXiv:2312.04511) extends ReWOO with a more sophisticated DAG compiler. Key additions:

- **Estimated cost annotations** per step: the Planner estimates tokens/cost for each call, allowing the compiler to optimize for parallelism vs. cost tradeoff.
- **Re-plan triggers based on observation quality:** the compiler inserts "check" nodes that pause parallel execution to verify intermediate results, unlike ReWOO's fire-and-forget.
- **Streaming output:** the Solver can begin generating the answer while later parallel tool calls are still in-flight, improving perceived latency.

LLMCompiler reports ~1.8x speedup over ReWOO on multi-step tasks where intermediate checks prevent wasted parallel work.

## References

- Xu et al., "ReWOO: Decoupling Reasoning from Observations for Efficient Augmented Language Models", arXiv:2305.18323 — https://arxiv.org/abs/2305.18323
- Kim et al., "An LLM Compiler for Parallel Function Calling", ICML 2024 — https://arxiv.org/abs/2312.04511
- LangGraph ReWOO tutorial — https://langchain-ai.github.io/langgraph/tutorials/rewoo/rewoo/
- OpenAI, parallel function calling documentation — https://platform.openai.com/docs/guides/function-calling
- Anthropic, parallel tool use — https://docs.claude.com/en/docs/build-with-claude/tool-use
- Wang et al., "Plan-and-Solve Prompting", arXiv:2305.04091 — https://arxiv.org/abs/2305.04091 (the sequential predecessor)
