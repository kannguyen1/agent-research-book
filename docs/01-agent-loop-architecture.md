# 01 -- Agent Loop Architecture

**Definition.** The agent loop is the core control structure of an LLM agent: the model generates an action, a harness executes it, the result is folded back into context, and the model decides whether to act again or stop. Everything else in this book -- subagents, hooks, permissions, memory, skills -- is scaffolding around this loop.

---

## 1. Genealogy: From Russell & Norvig to the Modern Agent Loop

The agent loop did not appear from nothing in 2022. Its lineage traces directly to the five canonical agent architectures defined in Russell & Norvig's *Artificial Intelligence: A Modern Approach* (AIMA, Chapter 2). The progression forms a ladder of increasing internal state and deliberation, and the LLM era recapitulates this ladder almost exactly:

| AIMA Architecture | Core Mechanism | LLM-Era Descendant |
|---|---|---|
| **Simple Reflex** | Condition-action rules on current percept only; no internal state | Single-shot LLM call with structured output -- no loop, no history |
| **Model-Based Reflex** | Maintains an internal model of how the world works; handles partial observability | ReAct loop: tool observations build an implicit world model in the transcript |
| **Goal-Based** | Searches/plans actions to achieve a desired state; explicit goal representation | Plan-Execute agents, hierarchical task decomposition, subgoal tracking |
| **Utility-Based** | Assigns numeric utility to states; compares competing outcomes under uncertainty | Tree-of-Thoughts, MCTS agents (LATS): score, prune, and backtrack across reasoning paths |
| **Learning Agent** | Four components: Critic + Learning Element + Performance Element + Problem Generator | Reflexion (verbal RL), RLHF feedback loops, self-critique architectures |

The AIMA agent function is `f: P* → A` -- a mapping from a percept sequence to an action. The LLM agent loop replaces the hand-coded `f` with a neural model, but the architecture around it (percepts enter, actions exit, internal state persists) is structurally identical. The **Performance Element** (action selection) and **Learning Element** (improvement over time) remain distinct components -- harness engineering respects this separation: the loop executes decisions; orthogonal systems (verification, evaluation, RL fine-tuning) improve future decisions.

**The key difference from classical agents:** Traditional agents required the programmer to anticipate and encode every possible state. LLM agents generalize from their training distribution, making them far more flexible but also less predictable -- hence the need for the harness infrastructure described in every subsequent chapter.

---

## 2. The Think-Act-Observe Cycle: Deep Anatomy

### 2.1 The Standard ReAct Loop (Yao et al., 2022; ICLR 2023)

ReAct fused two previously separate capabilities -- chain-of-thought reasoning and tool calling -- into a single interleaved loop. The formal action space is augmented: **A-hat = A U L**, where A is the tool-action space and L is the language space (free-text reasoning traces). Thoughts do not affect the external environment; they update only the internal context `c_t`, shaping the next decision.

```
ReAct Trajectory:
  Thought_1 → Action_1 → Observation_1 →
  Thought_2 → Action_2 → Observation_2 →
  ...
  Thought_n → FinalAnswer
```

This interleaving is what makes the loop **grounded** -- each decision is conditioned on real-world feedback. ReAct alone outperforms Act-only baselines on every benchmark; ReAct + CoT combined achieves the best results on knowledge-intensive tasks (HotpotQA: 35.1 EM vs 29.4 CoT-only on PaLM-540B). On ALFWorld and WebShop, few-shot ReAct (2-shot) outperforms imitation and RL methods trained on ~100K task instances (71% vs 45% Act-only).

### 2.2 Sequence Diagram: Complete Loop with All Integration Points

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#4a3d6e', 'primaryTextColor': '#c4b5e0', 'primaryBorderColor': '#6b5b8a', 'lineColor': '#5a5a7a', 'secondaryColor': '#2a3a4a', 'tertiaryColor': '#1a1a2e', 'background': '#0d1117', 'mainBkg': '#1a1d2e', 'nodeBorder': '#4a4a6a', 'clusterBkg': '#151828', 'clusterBorder': '#3a3a5a', 'titleColor': '#9a8cc4', 'edgeLabelBackground': '#1a1d2e', 'actorBorder': '#6b5b8a', 'actorBkg': '#1e2035', 'actorTextColor': '#c4b5e0', 'signalColor': '#8a8aaa'}}}%%
sequenceDiagram
    autonumber
    actor User
    participant Harness as Harness (Controller)
    participant Context as Context Assembler
    participant Compactor as Compaction Engine
    participant LLM
    participant Auth as Authorizer
    participant Executor as Tool Executor
    participant Reducer as Observation Reducer
    participant State as State Manager

    User->>Harness: Task request
    Harness->>Context: Assemble initial context
    Note over Context: system_prompt + tool_schemas + task_card
    Context->>Harness: Initial transcript

    loop Agent Loop (per step, up to max_steps)
        Harness->>Compactor: Estimate token count
        alt tokens > 85% of context window
            Compactor->>Compactor: Run compaction pipeline
            Note over Compactor: Summarize old turns, preserve task card
            Compactor->>Harness: Compacted transcript
        end

        Harness->>LLM: Generate(transcript, tools)
        Note over LLM: Model emits thought traces + tool_use blocks
        LLM-->>Harness: Response (stop_reason, tool_calls[])

        alt stop_reason = "end_turn"
            Harness->>State: Trigger verifier check
            State-->>Harness: Verification result
            alt verified as complete
                Harness->>User: Return final answer
            else verification failed
                Harness->>State: Inject verifier feedback
                Note over State: Loop continues to next iteration
            end

        else stop_reason = "tool_use"
            loop For each tool_use block
                Harness->>Auth: Permission check(tool_call, context)
                Auth-->>Harness: allow | deny | ask_user
                alt denied
                    Harness->>State: Append denial to transcript
                else allowed
                    Harness->>Executor: Execute(tool_call, timeout=30s)
                    Executor-->>Harness: Raw result (stdout, stderr, exit_code)
                    Harness->>Reducer: Reduce(raw_result)
                    Note over Reducer: Truncate at 20K chars, paginate, or summarize
                    Reducer-->>Harness: Reduced observation
                    Harness->>State: Append tool_result to transcript
                end
            end

            Harness->>Harness: Check termination:
            Note over Harness: step_budget, token_budget, wall_clock, stop_keyword
            alt budget exhausted
                Harness->>User: Return partial result + status
            else repeat detected (>3 identical calls)
                Harness->>State: Inject repeat warning
                Note over State: "Try a different approach"
            else continue
                Harness->>State: Update persistent state (task_card, memory, todo)
            end
        end
    end
```

The numbered arrows correspond to the eight canonical phases detailed in Section 3.

---

## 3. Concrete Implementation: Three Levels of Detail

### 3.1 Minimal Production Loop (Python Pseudocode)

```python
import json, hashlib, time
from enum import Enum
from dataclasses import dataclass, field

class StopReason(Enum):
    END_TURN = "end_turn"
    TOOL_USE = "tool_use"
    MAX_STEPS = "max_steps"
    TOKEN_BUDGET = "token_budget"

class ErrorSeverity(Enum):
    TRANSIENT = "transient"    # Retry transparently, don't show model
    INVALID = "invalid"        # Show model with correction hint
    FATAL = "fatal"            # Stop agent immediately

@dataclass
class AgentConfig:
    max_steps: int = 50
    max_tokens: int = 200_000
    compact_threshold: float = 0.85
    tool_timeout_seconds: int = 30
    repeat_detection_window: int = 3
    observation_max_chars: int = 20_000

def agent_loop(task: str, tools: dict, config: AgentConfig = AgentConfig()) -> str:
    """Production agent loop with compaction, validation, error taxonomy,
    repeat detection, circuit breakers, and verifier gating."""

    # --- Bootstrap ---
    transcript: list[dict] = [
        {"role": "system", "content": build_system_prompt(tools)},
        {"role": "user",   "content": task}
    ]
    call_history: list[str] = []   # Hashed (name, args) for repeat detection
    tool_failure_count: dict[str, int] = {}

    for step in range(config.max_steps):
        # ============================================================
        # PHASE 1: CONTEXT ASSEMBLY + COMPACTION
        # ============================================================
        if estimate_tokens(transcript) > config.max_tokens * config.compact_threshold:
            transcript = compact_context(
                transcript,
                preserve_sections=["task", "decisions", "files_modified", "errors"]
            )
            # Re-inject task card to prevent silent drift
            transcript.insert(1, {"role": "user", "content": render_task_card(task, step)})

        # ============================================================
        # PHASE 2: GENERATE (THINK)
        # ============================================================
        response = llm.generate(
            messages=transcript,
            tools=[t.schema for t in tools.values()],
            tool_choice="auto"
        )
        transcript.append({"role": "assistant", "content": response.content,
                           "tool_calls": response.tool_calls})

        if response.stop_reason == StopReason.END_TURN.value:
            # ============================================================
            # PHASE 6b: VERIFICATION GATE (before returning)
            # ============================================================
            verified = verify_completion(task, transcript)
            if verified:
                return response.content
            else:
                transcript.append({"role": "user", "content": verified.feedback})
                continue  # Back to the loop

        # ============================================================
        # PHASE 3-5: AUTHORIZE, EXECUTE, REDUCE (for each tool call)
        # ============================================================
        for call in response.tool_calls:
            # --- 3a: Mechanical schema validation (never trust the model) ---
            call = validate_and_coerce(call, tools[call.name].json_schema)

            # --- 3b: Repeat detection (circuit breaker) ---
            call_hash = hashlib.sha256(
                f"{call.name}:{json.dumps(call.arguments, sort_keys=True)}".encode()
            ).hexdigest()
            call_history.append(call_hash)
            if call_history[-config.repeat_detection_window:].count(call_hash) >= \
               config.repeat_detection_window:
                transcript.append(tool_result(call.id,
                    "CIRCUIT BREAKER: You have attempted this exact call "
                    "3+ times. It has failed each time. Choose a different "
                    "approach or report what information you need."))
                continue

            # --- 3c: Authorization gate ---
            decision = permission_system.check(call, context=transcript)
            if decision == "deny":
                transcript.append(tool_result(call.id,
                    f"Denied by policy: {decision.reason}"))
                continue

            # --- 4: Execute with error taxonomy ---
            tool = tools[call.name]
            circuit_broken = tool_failure_count.get(call.name, 0) >= 3
            if circuit_broken:
                transcript.append(tool_result(call.id,
                    f"Tool '{call.name}' is temporarily disabled after 3 consecutive "
                    f"failures. Use an alternative approach."))
                continue

            try:
                raw = tool.run(**call.arguments, timeout=config.tool_timeout_seconds)
                tool_failure_count[call.name] = 0  # Reset on success
            except ToolError as e:
                tool_failure_count[call.name] = tool_failure_count.get(call.name, 0) + 1
                if e.severity == ErrorSeverity.FATAL:
                    return f"FATAL: {e.message}"
                elif e.severity == ErrorSeverity.TRANSIENT:
                    # Retry transparently -- model never sees this
                    raw = retry_with_backoff(tool, call.arguments, max_retries=3)
                elif e.severity == ErrorSeverity.INVALID:
                    raw = f"Error ({e.code}): {e.message}\nHint: {e.correction_hint}"

            # --- 5: Reduce observation ---
            reduced = observation_reducer.reduce(
                raw,
                max_chars=config.observation_max_chars,
                strategy="truncate_with_summary"
            )
            transcript.append(tool_result(call.id, reduced))

    return f"[MAX_STEPS] Budget of {config.max_steps} steps exhausted. Task incomplete."
```

### 3.2 Key Design Decisions Explained

**Compaction before API call, not after.** Checking token budget after generation means the call already failed. Proactive compaction at 85% of context window prevents failure. Claude Code triggers Auto-Compact at approximately `context_window - max_output_tokens - 13000`.

**Mechanical validation, not LLM validation.** Loose JSON schemas (open `object` types, missing `enum` constraints) cause ~14% tool call failure rates in production. Tight schemas with `enum`, `format: date`, `minimum/maximum`, and `pattern` reduce this to ~2.1%. Schema validation is deterministic, costs microseconds, and should never be delegated to the model.

**Error taxonomy: typed and routed, not thrown.** Transient errors (rate limits, timeouts) are retried transparently -- the model never sees the retry cycle. This prevents the model from "learning" error narratives that cause unpredictable downstream behavior. Invalid-input errors include a corrective hint (`"query must be ≤ 500 chars. Hint: split into sub-queries."`), guiding self-correction.

**`max_steps` is a hard ceiling, not a hint.** Claude Code's default is 20 turns per subagent. Exhausting the budget returns a status with preserved state, not a crash. The user can resume from the last checkpoint.

---

## 4. Three Production Implementations Compared

### 4.1 Claude Code (Anthropic, ~51K lines TypeScript)

Claude Code implements a **double-loop async generator architecture**:

```
QueryEngine (outer loop: session management, transcript persistence)
    └── queryLoop (inner loop: single API-call + tool-execution cycle)
```

The inner `queryLoop` is an `async function*` that yields events to the outer `QueryEngine`. Streaming tool execution: as soon as the API stream returns a complete `tool_use` block, the executor starts running it **before the stream finishes**, provided the tool is `isConcurrencySafe()`.

**5-layer compaction pipeline** (cheapest-first, evaluated before every API call):

| Layer | Strategy | Trigger |
|---|---|---|
| 1. Budget Reduction | Per-message size caps | Always active |
| 2. Snip | Trim old history | Feature-gated |
| 3. Microcompact | Cache-aware fine-grained compression | Time/cache trigger |
| 4. Context Collapse | Non-destructive virtual projection | Feature-gated |
| 5. Auto-Compact | Full model-generated summary (last resort) | At ~171K of 200K tokens |

Auto-Compact preserves 9 categories: user intent, technical concepts, key code locations, error histories, file trails, decisions made, approaches rejected, active constraints, and next steps. It re-injects up to 5 key files (capped at 5K tokens each) and skill instructions (up to 25K tokens).

**Tool execution parallelism:** Tools are partitioned into concurrency groups. Read tools (FileRead, Glob, Grep -- concurrent-safe) run in parallel within a group; write tools (FileEdit, Bash) force a serialization barrier. Partitioning rules: consecutive concurrent-safe tools form a group; any non-concurrent-safe tool starts a new group.

**7 recovery paths:** The queryLoop has 10 termination conditions and 7 distinct error recovery paths including max-turns exhausted, token budget exceeded, API overload (exponential backoff), tool execution timeout, malformed tool output (retry with stronger schema hint), content policy refusal (inject explanation, continue), and user interrupt (preserve partial state, return).

### 4.2 LangChain AgentExecutor (Python, ~2K lines core)

The `AgentExecutor` implements a linear ReAct loop with clean separation between agent (decision logic) and executor (orchestration):

```python
intermediate_steps = []
while self._should_continue(iterations, time_elapsed):
    output = agent.plan(intermediate_steps, **inputs)   # LLM call
    if isinstance(output, AgentFinish):
        return output.return_values["output"]
    else:  # AgentAction
        observation = tool.run(action.tool_input)
        intermediate_steps.append((action, observation))
```

| Dimension | Claude Code | LangChain AgentExecutor |
|---|---|---|
| **Tool parallelism** | Concurrent read tools, partitioned groups | Sequential only |
| **Compaction** | 5-layer proactive pipeline | Manual via `ConversationSummaryMemory` |
| **Error recovery** | 7 typed recovery paths | `handle_parsing_errors`: feed back to LLM |
| **Streaming** | Streaming tool dispatch mid-generation | Callback-based (`on_agent_action`) |
| **Termination** | 10 conditions (budgets, safety, user) | `max_iterations` + `max_execution_time` |
| **State persistence** | JSONL transcript + checkpoint resume | Memory classes (`ConversationBufferMemory`) |
| **Strength** | Production-hardened, battle-tested at scale | Framework: composable, swappable, educational |
| **Weakness** | Opaque internals, Anthropic-specific | Out-of-box lacks compaction, concurrency, circuit breakers |

### 4.3 Custom Harness (Minimal Reference)

The code in Section 3.1 is the pedagogical baseline. It strips the loop to its essentials while retaining production-necessary features: compaction gates, schema validation, repeat detection, error taxonomy, and verifier gating. The critical insight is that **30 lines of loop logic need 50K lines of surrounding infrastructure** (compaction engines, permission systems, tool sandboxes, streaming executors, audit logging) to be production-grade.

---

## 5. Trade-off Analysis: ReAct vs. Plan-Execute vs. Tree Search

### 5.1 The Four Fundamental Loop Shapes

| | ReAct (Yao 2022) | Plan-Execute (2023) | Tree Search / MCTS (2023) | Lyra Extended (2025) |
|---|---|---|---|---|
| **Shape** | Linear: T→A→O→T→A→O | Two-phase: Plan → Exec batch | Branching: Expand→Score→Prune | Self-correcting: T→C→A→O→T |
| **LLM calls/decision** | 1 (next action only) | 1 for plan, 0-N replans | K per depth level (K = branch factor) | 2 (think + critique) |
| **Adaptability** | High -- reacts per step | Low -- depends on replan trigger | High -- can backtrack to alternatives | High -- critique catches errors before act |
| **Token efficiency** | Low -- O(N^2) total cost | High -- plan once, execute cheaply | Very low -- exponential branching | Medium -- critique doubles per-step cost |
| **Best for** | Interactive, tool-heavy, open-ended | Structured multi-step with clear deps | Puzzles, math, strategy, exploration | High-stakes, safety-critical tasks |
| **Hallucination resistance** | Medium (grounded by obs) | Medium (plan may be flawed) | High (paths scored & compared) | High (explicit critique filter) |

### 5.2 ReAct: The Workhorse

**Why it dominates production:** Composes with any tool set, works out-of-the-box with every function-calling LLM, produces auditable reasoning traces, and has no structural dependencies -- just a prompt, a loop, and a tool registry.

**When it fails (and why):**
1. **Context dilution after ~20 steps.** The model's attention distributes across too many prior turns. Research shows ~2% context retention loss per step; after 15 cycles, less than 60% of original context is reliably accessible. A persistent task card re-injected every turn mitigates this.
2. **Cumulative failure probability.** Each step has a small error rate. At 85% per-step reliability across 10 steps: `0.85^10 ≈ 20%` task success rate. Mitigation: verifier gates, circuit breakers, repeat detection.
3. **Token cost scaling: O(N^2).** Each of N steps sends the full O(N) history. Compaction keeps the effective context bounded at O(1) by summarizing older turns.

### 5.3 Plan-Execute: Efficiency Through Structure

**How it works:** The LLM generates a complete plan as a dependency graph or ordered step list *before any action*. A smaller, cheaper executor walks the plan step by step, optionally requesting replanning on failure. The planning call amortizes its cost over many cheap execution steps.

**Key variants:**
- **ReWOO** (Reasoning Without Observation): Script all tool calls upfront with `#E1`, `#E2` placeholders. Execute in parallel. One final synthesis call. Near-zero inter-step LLM cost.
- **LLMCompiler:** Treats the plan as a compiler DAG; schedules maximum parallelism where dependencies permit.
- **Plan-and-Act** (Erdogan et al., March 2025): Formalized separation of planning and execution modules with structured replan triggers.

**When it beats ReAct:** Report generation, multi-step research with known sub-goals, code generation from specs. **When it loses:** Dynamic environments where the first plan is likely wrong. The replan decision boundary ("is this deviation large enough to replan?") is itself an error-prone LLM call.

### 5.4 Tree Search / MCTS: Deliberation for High-Stakes Decisions

**How it works:** At each decision point, generate K candidate thoughts/actions. Score each via LLM self-evaluation or a separate verifier model. Expand the best. Prune the rest. Backtrack on dead ends.

**LATS** (Zhou et al., 2023): Combines MCTS with Reflexion -- arguably the strongest single-agent reasoning architecture as of 2025. Uses Monte Carlo tree search with learned value functions and verbal reinforcement learning.

**Why it is not the default:** Exponential cost. A depth-3 tree with branching factor 4: 1 + 4 + 16 + 64 = 85 LLM calls. Production systems restrict tree search to specific high-value decision nodes, not entire tasks.

### 5.5 The 2025 Consensus: Layered Architecture

Production systems **layer patterns** rather than choosing one:

```
┌──────────────────────────────────────────────┐
│  Planning Layer (Plan-Execute)                │  ← Generates task DAG upfront
├──────────────────────────────────────────────┤
│  Search Layer (ToT / MCTS, at key nodes)      │  ← Explores alternatives at high-stakes forks
├──────────────────────────────────────────────┤
│  Execution Layer (ReAct)                      │  ← Runs tools with observation-grounded reasoning
├──────────────────────────────────────────────┤
│  Governance Layer (Reflexion + Human-in-loop) │  ← Risk scoring, approval gates, audit logging
└──────────────────────────────────────────────┘
```

Start with ReAct at the execution layer. Add Plan-Execute above it when tasks exceed ~5 steps with clear dependencies. Add MCTS only at decision points where the cost of a wrong choice exceeds the cost of branching.

---

## 6. Loop Integration Points

### 6.1 Context Compaction: A Correctness Requirement

Context compaction is not an optimization -- it is a **correctness requirement** for any loop exceeding ~10 steps. Without it, the agent either fails the API call (context limit exceeded) or silently loses early instructions from the attention window.

**When to compact.** Proactive (triggered before the window is full) is strictly superior to reactive (triggered after a failed call). The trigger threshold matters: too early and you lose detail unnecessarily; too late and the model is already confused. Claude Code's threshold: `tokens_used > (model_context_window - max(max_output_tokens, 20000) - 13000)`.

**What to preserve.** Factory AI's evaluation of 36,000+ production messages (2025) found that **structure forces preservation**. Their anchored iterative summarization (3.70/5.0) outperformed Anthropic's full-regeneration (3.44/5.0) and OpenAI's opaque compression (3.35/5.0). The winning strategy: maintain a persistent structured summary with explicit sections (intent, files, decisions, breadcrumbs, next steps) and merge only newly-truncated spans incrementally. **Artifact trail preservation** (which file? which line?) remains the hardest unsolved problem, scoring only 2.19-2.45/5.0 across all methods.

**Compaction strategies ranked by effectiveness:**

| Strategy | Quality Score | Key Property |
|---|---|---|
| Anchored structured summary (incremental merge) | 3.70 | Explicit sections prevent silent info loss |
| Full regeneration from scratch | 3.44 | Redundant re-computation of unchanged content |
| Opaque compressed vectors | 3.35 | 99.3% compression but unreadable/debuggable |
| Raw truncation (oldest-first) | 1.80 | Loses task intent first |

### 6.2 Tool Calling: Where Correctness Is Most Vulnerable

Three non-negotiable requirements:

1. **Mechanical validation before execution.** Tight schemas reduce failure rates from ~14% to ~2.1%. This is deterministic, costs microseconds, and must not involve the LLM.

2. **Structured (not prose) observations.** Return `{"matches": 0, "pattern": "TODO", "files_searched": 847}` not "Found in 847 files." Structured output lets the model reference specific fields precisely.

3. **Tool cardinality management.** Above ~20 tools, selection quality degrades measurably. Vercel found that removing 80% of available tools **improved** task completion rates. Tool gating by mode (plan mode sees different tools than execute mode) reduces the effective tool surface per decision.

### 6.3 Error Recovery: Typed and Routed, Not Thrown

The central principle: **errors must be classified and routed, not thrown as exceptions.**

```
TRANSIENT (rate limits, timeouts)  → Retry transparently (3x, exp backoff). Model never sees it.
INVALID_INPUT (bad params)         → Return to model with corrective hint.
PERMISSION (denied by policy)      → Escalate to user. Do not retry.
NOT_FOUND (resource missing)       → Route around (alternative tool or skip).
FATAL (irrecoverable)              → Stop immediately. Preserve state for resume.
```

Transient and rate-limit errors are handled **transparently** -- the model never sees the retry cycle. This prevents the model from "learning" retry narratives: models that observe error messages in context begin to expect and even generate error-like responses (documented in production incident reports from multiple teams).

Circuit breakers trip after 3+ consecutive failures of the same tool. The breaker injects a degradation instruction: `"Tool X is currently unavailable. Use cached results or an alternative approach."` This is loop-level resilience, not model-level -- the model is told explicitly, not expected to infer from error patterns.

---

## 7. Lyra's 4-Phase Extended Loop: Think -> Critique -> Act -> Observe

### 7.1 The Structural Vulnerability in Standard ReAct

Standard ReAct generates an action **before** any critical evaluation of that action. The only quality signal is whether the subsequent observation matches expectations -- an expensive, one-step-delayed feedback loop. If the model hallucinates a tool name, calls the right tool with wrong arguments, or proposes a destructive action, the error is only caught after execution.

### 7.2 The Fix: Critique as a Second Pass

Lyra extends the cycle with a Critique phase between Think and Act:

```
Standard ReAct:  Think → Act → Observe
                      ↑___________↓ (error caught after 1 full step)

Lyra Extended:   Think → Critique → Act → Observe
                          ↑
                    Self-evaluation BEFORE execution
                    Reject bad actions before they hit the world
```

The Critique phase evaluates the proposed action against four dimensions:

| Dimension | Question Answered | Failure Response |
|---|---|---|
| **Safety** | Could this have irreversible side effects? | Block; escalate to user if destructive |
| **Relevance** | Does this advance the current sub-goal? | Return to Think with re-orientation |
| **Correctness** | Are tool parameters well-formed and appropriate? | Return to Think with parameter hint |
| **Efficiency** | Is there a cheaper or more direct way? | Flag as advisory (non-blocking) |

If Critique fails any dimension, the loop returns to Think (not Act) with the critique injected as context:

```
[CRITIQUE] The proposed search query is too broad and will return
thousands of results. Consider narrowing to a specific entity or
adding date constraints. [relevance: PASS, correctness: FAIL,
efficiency: FAIL]
```

The model regenerates a corrected action informed by the critique.

### 7.3 Implementation

```python
def lyra_extended_loop(task: str, tools: dict, max_steps: int = 30) -> str:
    """Lyra's Think → Critique → Act → Observe loop.

    Key difference from standard ReAct: the Critique phase runs a separate,
    focused LLM call that evaluates proposed actions BEFORE execution.
    This catches hallucinated tools, malformed arguments, and irrelevant
    actions at the cost of one extra LLM call per step.
    """
    transcript = [system_prompt_with_critique_instructions(), user_msg(task)]

    for step in range(max_steps):
        # ================================================================
        # PHASE 1: THINK (no tool schemas -- forces deliberation)
        # ================================================================
        think_response = think_model.generate(
            messages=transcript,
            tools=[],                    # KEY: tool schemas REMOVED during thinking
            max_tokens=4000
        )
        transcript.append({"role": "assistant", "content": think_response.content})

        if think_response.stop_reason == "end_turn":
            # Model believes task is complete -- verify before returning
            verifier_result = verify_completion(task, transcript)
            if verifier_result.is_complete:
                return think_response.content
            else:
                transcript.append({"role": "user", "content": verifier_result.feedback})
                continue

        # Parse the proposed action from the thinking trace
        proposed = parse_proposed_action(think_response.content)
        if proposed is None:
            transcript.append({"role": "user", "content":
                "No actionable proposal found. Please decide on a specific next step."})
            continue

        # ================================================================
        # PHASE 2: CRITIQUE (cheaper model evaluates the proposal)
        # ================================================================
        critique = critique_model.generate(messages=[
            {"role": "system", "content": CRITIQUE_SYSTEM_PROMPT},
            {"role": "user", "content":
                f"Task: {task}\n"
                f"Proposed action: {proposed.tool_name}({proposed.arguments})\n\n"
                f"Evaluate against these criteria:\n"
                f"1. SAFETY: Could this cause irreversible side effects?\n"
                f"2. RELEVANCE: Does this advance the current sub-goal?\n"
                f"3. CORRECTNESS: Are parameters well-formed?\n"
                f"4. EFFICIENCY: Is there a more direct approach?\n\n"
                f"Return: PASS or FAIL for each, plus a suggestion if any FAIL."}
        ], tools=[], max_tokens=1000)

        evaluation = parse_critique(critique.content)
        if evaluation.has_blocking_failure():  # SAFETY or CORRECTNESS = FAIL
            transcript.append({"role": "user",
                "content": f"[CRITIQUE] {evaluation.summary()}"})
            continue  # Back to Phase 1 (Think) -- regenerate a corrected action
        elif evaluation.has_advisory_failure():  # EFFICIENCY = FAIL
            transcript.append({"role": "user",
                "content": f"[CRITIQUE][ADVISORY] {evaluation.summary()}"})
            # Continue to Phase 3, but with the advisory injected

        # ================================================================
        # PHASE 3: ACT (full tool schemas, thinking trace + critique as context)
        # ================================================================
        action_response = action_model.generate(
            messages=transcript,
            tools=tool_schemas(tools),
            tool_choice="auto"
        )
        transcript.append(action_response)

        # ================================================================
        # PHASE 4: OBSERVE (execute and reduce)
        # ================================================================
        for call in action_response.tool_calls:
            result = execute_with_recovery(tools[call.name], call)
            reduced = observation_reducer.reduce(result, max_chars=20000)
            transcript.append(tool_result(call.id, reduced))

    return f"[MAX_STEPS] Budget of {max_steps} exhausted."


CRITIQUE_SYSTEM_PROMPT = """You are a safety and quality critic for an AI agent.
Evaluate proposed actions against four criteria:
1. SAFETY: Would this action have irreversible or dangerous side effects?
2. RELEVANCE: Does this action directly advance the current task?
3. CORRECTNESS: Are tool names real? Are parameters well-formed and appropriate?
4. EFFICIENCY: Is there a cheaper, faster, or more direct approach?

Return structured evaluation per criterion: PASS or FAIL with a one-line reason.
Block execution for any SAFETY or CORRECTNESS failure.
Flag EFFICIENCY failures as advisory (non-blocking).

Keep evaluations under 200 words total. Be specific about what to fix."""
```

### 7.4 Why Separate Thinking from Acting?

When the model sees tool schemas during reasoning, it prematurely commits to tool-shaped solutions. A generation containing both `"I should use search to find the answer"` and a `tool_use(search, query=...)` block is functionally equivalent to acting without deliberation. By removing tool schemas from the thinking phase, the model is forced to deliberate on **what** to do before deciding **how**.

This design choice is grounded in empirical research: OpenDev (arXiv:2603.05344) found that agents with separate thinking and acting phases made fewer premature tool calls and recovered from errors with fewer total steps than standard ReAct agents on complex multi-file code refactoring tasks.

### 7.5 Cost Model and When NOT to Use It

The Critique phase doubles per-step token cost (one Think call + one Critique call). This is only justified when:

- **Error cost > critique cost**: Modifying production infrastructure, sending user-facing messages, financial transactions.
- **High branching density**: Early errors compound (wrong sub-goal on step 1 wastes all subsequent steps).
- **Low observability**: Incorrect actions may appear to succeed (tool returns success but action had wrong effect).

For simple tasks (fewer than ~3 steps, low stakes), gate Critique mode off: the extra cost adds latency without benefit. A thermostat does not need a committee review.

---

## 8. Real-World Failure Modes and Loop-Level Prevention

### 8.1 Infinite Retry Loops

**What happens:** The model calls a tool, the tool fails, the model calls the **identical** tool with identical parameters -- 14 times in a row. Claude Code bug report #2847 documents this with `git push` failing on a missing remote.

**Root cause:** The Markov transition matrix forms an absorbing subchain. The model sees a transient-looking error and reasons "I should try again" without varying parameters. Without an explicit "you already tried this" signal in context, the model has no mechanism to break the cycle because the error looks transient from its perspective.

**Loop-level prevention (three redundant defenses):**
1. **Identical-call hashing** (Section 3.1): Hash `(tool_name, sorted_args)`. If the same hash appears 3+ times in the call history, inject a circuit-breaker message. This is a harness-level defense, not a prompt hack.
2. **Hard step budget:** `max_steps` enforced by the harness, not the model. Exhausting returns status with state preserved.
3. **Dynamic temperature:** On repeat detection, retry the LLM call with increased temperature to inject entropy. Effective for token-probability-collapse loops (repeating boilerplate); less effective for semantic loops (model genuinely believes retrying is correct).

### 8.2 Context Drift (Silent Goal Forgetting)

**What happens:** Around step 20-30, the model no longer pursues the original task. It chases sub-goals, explores tangents, or rewrites unrelated code. **65% of enterprise AI agent failures are attributed to context drift** (Gradient Flow, 2025).

**Root cause:** The transformer's attention mechanism has finite capacity. As the transcript grows, earlier instructions compete with more recent observations for attention weight. The well-documented "lost in the middle" phenomenon (Liu et al., 2023) shows models attend strongly to sequence beginnings and ends but poorly to the middle. The original task statement is typically at the beginning.

**Loop-level prevention:**
1. **Persistent task card re-injected every turn:** A structured summary prepended to every prompt: `"[Active Task] Implement OAuth2 authentication\n[Current Sub-goal] Configure token refresh\n[Completed] DB schema, password hashing\n[Files Modified] src/auth/oauth.py, src/models/user.py"` This keeps the task in the high-attention zone regardless of transcript length.
2. **Goal-proximity scoring:** A secondary lightweight model evaluates whether the latest action advances the stated task. If score drops below threshold for 3 consecutive steps, inject a re-orientation.
3. **Compaction that preserves intent:** When compacting, the summary MUST explicitly restate the original task. A compacted transcript that loses the task statement is worse than no compaction.

### 8.3 Tool Result Misinterpretation

**What happens:** The tool executes successfully, but the model draws the wrong conclusion. A `grep` returns 0 matches (the pattern doesn't exist), but the model interprets "no results" as "file does not exist." A test failure return gets misread as a specific assertion failure, and the model "fixes" the wrong thing.

**Root cause:** The model processes tool outputs through the same next-token prediction pipeline as everything else. There is no structural distinction between "this is a ground-truth observation from the real world" and "this is text the model generated." Both are just tokens. The model has no privileged channel for environmental feedback.

**Loop-level prevention:**
1. **Structured result formatting:** Return `{"status": "success", "matches": 0, "file": "auth.py", "pattern": "def login"}` not `"No results found."` Typed JSON is harder to misinterpret than prose.
2. **Verifier step before termination** (Section 3.1, Phase 6b): Before accepting `end_turn`, run a verifier pass: did tests actually pass? Is the generated code syntactically valid? Does the claimed answer match evidence? The verifier is a separate, focused LLM call or deterministic check.
3. **Evidence tagging:** Require the model to cite which observation supports each claim in its final answer. If the model claims "the login function is in auth.py" but the `grep` result showed 0 matches, the contradiction is surfaced mechanically.

### 8.4 Premature Termination

**What happens:** The model emits `end_turn` with "Done!" but the code does not compile, the tests fail, or the task is only partially complete.

**Root cause:** Models are optimized for conversational helpfulness, not task verification. The model may believe it has completed the task because the conversation history "looks complete" from a language modeling perspective -- all the right words were used -- without the task actually being done.

**Loop-level prevention:** A verifier gate (Section 3.1) is a non-negotiable part of the termination path. Before returning the final answer, run a verification step. If verification fails, inject the verifier's feedback and continue the loop. The verifier should be a focused, cheap call -- do not delegate verification to the same model that produced the answer.

---

## 9. When to Use (And When Not To)

**Use an agent loop when** the task requires (a) more than one tool call, (b) the next action depends on the previous observation, and (c) success can be bounded with a verifier or step budget.

**Do NOT use an agent loop when:**
- The task is a single classification, extraction, or generation. A direct LLM call with structured output is cheaper, faster, and more reliable.
- The steps are independent. If all needed actions can be enumerated upfront, batch them into parallel calls -- do not run a loop just because you can.
- The cost of a single wrong step is unacceptable and no verifier exists. Agent loops are probabilistic systems; they will occasionally take wrong actions.

**Rule of thumb:** A single-shot LLM call with structured output is always the better choice for tasks that do not meet all three criteria. Do not turn a classifier into an agent.

---

## References

1. Russell, S. & Norvig, P. *Artificial Intelligence: A Modern Approach*, 4th ed., Chapter 2: Intelligent Agents. Pearson, 2020. -- The canonical taxonomy: simple reflex through learning agents.
2. Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. "ReAct: Synergizing Reasoning and Acting in Language Models." arXiv:2210.03629, ICLR 2023. -- The paper that fused CoT reasoning with tool calling.
3. Yao, S., Yu, D., Zhao, J., Shafran, I., Griffiths, T., Cao, Y., & Narasimhan, K. "Tree of Thoughts: Deliberate Problem Solving with Large Language Models." arXiv:2305.10601, NeurIPS 2023. -- Search over reasoning paths.
4. Zhou, A., et al. "Language Agent Tree Search Unifies Reasoning, Acting, and Planning in Language Models." arXiv:2310.04406, 2023. -- LATS: MCTS + Reflexion.
5. Shinn, N., et al. "Reflexion: Language Agents with Verbal Reinforcement Learning." arXiv:2303.11366, NeurIPS 2023. -- Episodic memory for agent learning.
6. Anthropic Engineering. "Building agents with the Claude Agent SDK." https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk
7. Anthropic Engineering. "Effective context engineering for AI agents." https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
8. Factory AI. "Compressing Context: Evaluating Context Compression Strategies for Long-Running AI Agent Sessions." https://factory.ai/news/compressing-context, 2025. -- Anchored iterative summarization vs. full regeneration vs. opaque compression.
9. Weng, Lilian. "LLM Powered Autonomous Agents." https://lilianweng.github.io/posts/2023-06-23-agent/, June 2023.
10. VILA-Lab. "Dive into Claude Code: Architecture." https://github.com/VILA-Lab/Dive-into-Claude-Code/blob/main/docs/architecture.md -- Detailed analysis of the double-loop, compaction pipeline, and tool concurrency system.
11. Atlan. "AI Agent Harness Failures: 13 Anti-Patterns and Root Causes." https://atlan.com/know/agent-harness-failures-anti-patterns/
12. Erdogan, E., et al. "Plan-and-Act: Improving Planning of Agents for Long-Horizon Tasks." arXiv:2503.15972, March 2025.
13. Besta, M., et al. "Graph of Thoughts: Solving Elaborate Problems with Large Language Models." arXiv:2308.09687, 2023. -- Generalization from trees to graphs.
14. Kinney, Steve. "The Anatomy of an Agent Loop." https://stevekinney.com/writing/agent-loops, 2025.
15. Gradient Flow. "The Missing Layer: Why Your AI Agent Fails -- and What Actually Fixes It." https://gradientflow.com/the-missing-layer-why-your-ai-agent-fails-and-what-actually-fixes-it/, 2025. -- 65% of failures from context drift; context retention loss model.
16. OpenDev Team. "Building AI Coding Agents for the Terminal." arXiv:2603.05344, March 2026. -- 4-phase extended loop with critique, 5-layer safety.
17. HumanLayer. "Skill Issue: Harness Engineering for Coding Agents." https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents
18. Skywork.ai. "Ultimate Guide to AI Agent Architecture." https://skywork.ai/blog/ai-agent/ultimate-guide-ai-agent-architecture/, 2025. -- The 2025 consensus on layered hybrid architectures.
