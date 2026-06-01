# 02 -- Subagent Delegation

**Definition.** Subagent delegation is the pattern where a lead ("orchestrator") agent spawns short-lived worker agents, each with its own isolated context window and tool posture, and merges their distilled outputs back into its own reasoning stream. It is the most consequential architectural choice in modern harnesses -- and the most contested.

## Problem it solves

A single-context agent must carry every file it touched, every search result, every test output, through the entire session. By step 40 the model is attending to 150k tokens of noise and missing the instruction from step 3. This manifests as three distinct pathologies:

1. **Attention dilution.** The model spreads its finite attention budget across 60k+ tokens of mixed concerns -- discarded approaches, stale file contents, error messages, intermediate reasoning. Signal-to-noise ratio decays monotonically with step count.
2. **Context pollution.** Early dead-ends and false starts linger in the transcript, influencing later decisions. An agent that explored a wrong module at step 7 is more likely to return there at step 35 because those tokens are still in context.
3. **Requirement drift.** The user's original intent is at step 2. By step 50, the model is attending to step 48's latest observation and the original goal has been compacted into a single summary line.

Subagents solve this by letting the orchestrator say *"go find how authentication is wired up"* and get back a 300-token summary instead of 30,000 tokens of raw `grep` output. Each subagent gets a fresh context window containing only what is relevant to its narrow task. Parallelism becomes possible; context stays tight.

## Architecture

```
                    ┌──────────────────────────────────┐
                    │       ORCHESTRATOR (Parent)       │
                    │  - Strategic oversight            │
                    │  - Task decomposition             │
                    │  - Full context history           │
                    │  - Own compaction at 92% threshold│
                    └──────┬──────────┬─────────────────┘
                           │          │
              ┌────────────┘          └────────────┐
              ▼                                    ▼
    ┌──────────────────┐                ┌──────────────────┐
    │  Subagent: Explore│                │ Subagent: Coder  │
    │  - Clean 8k ctx   │                │ - Clean 12k ctx  │
    │  - Tools: Read,   │                │ - Tools: Read,   │
    │    Grep, Glob,    │                │   Write, Edit,   │
    │    WebFetch       │                │   Bash           │
    │  - Model: haiku   │                │ - Model: sonnet  │
    │  - Max steps: 20  │                │ - Max steps: 50  │
    │  - MAX 5 min      │                │ - MAX 5 min      │
    └────────┬──────────┘                └────────┬─────────┘
             │                                    │
             │  Returns: 300-token summary        │ Returns: structured result
             │  (not 30k tokens of raw reads)     │
             └────────────────┬───────────────────┘
                              ▼
                    ┌──────────────────┐
                    │  Orchestrator    │
                    │  merges results  │
                    │  into reasoning  │
                    └──────────────────┘
```

**Figure 1.** Orchestrator-worker architecture with independent context windows and asymmetric tool postures. The orchestrator sees only the final return value.

## Mechanism: the four-phase delegation cycle

### Phase 1: Decomposition

The orchestrator identifies a sub-task that is *self-contained* (does not require mid-task interaction with the orchestrator) and *context-isolatable* (the worker does not need to know everything the orchestrator knows). Good candidates: "find all call sites of `authenticate()` and trace the call graph"; "write unit tests for the three uncovered branches in `parser.ts`"; "audit the `/api/users` endpoint for OWASP Top 10 vulnerabilities." Bad candidates: "design the UI for the new dashboard" (requires coordination with other design decisions being made in parallel).

### Phase 2: Dispatch

The orchestrator calls the `Task` tool with a prompt, a subagent type (`Explore`, `Plan`, `code-reviewer`, or a custom type), and a scope. The harness spins up a fresh agent loop with:

- **A new session ID** -- independent from the parent's session, ensuring no shared transcript state.
- **A fresh system prompt** -- the subagent's own system prompt, not the parent's. Custom subagents define their own prompt via `~/.claude/agents/*.md` or `.claude/agents/*.md`.
- **A filtered tool schema** -- only the tools declared in the subagent's `tools` field are exposed to the model. Crucially, the `Task` tool itself is excluded, preventing recursive subagent spawning and infinite nesting.
- **A step budget** -- typically ~50 tool calls, with a ~5-minute wall-clock timeout. When limits are exceeded, the harness performs emergency context compaction, may downgrade to a larger-context model, and ultimately force-terminates.

### Phase 3: Execution

The subagent runs its own agent loop -- identical in structure to the main loop (call model, execute tool, observe result, repeat) but with a narrower aperture. It cannot see the orchestrator's transcript. It cannot read files the orchestrator has read (it reads fresh from disk, not from the parent's cache). It cannot spawn its own subagents. Communication with the parent is strictly one-directional: the subagent's only output channel is its final return value.

### Phase 4: Return

When the subagent emits a final answer, the harness sends that answer -- and only that answer -- back to the orchestrator as a tool result. The subagent's entire context window is deallocated. The orchestrator sees `result.text`: a string, typically 200-500 words. None of the subagent's intermediate reads, searches, errors, or retries pollute the orchestrator's context.

## Process isolation: the "all or nothing" trade-off

The central architectural decision in Claude Code's subagent model is **zero context inheritance**: subagents start with a completely clean slate. This is the "all or nothing" isolation model, documented in GitHub Issue [#4908](https://github.com/anthropics/claude-code/issues/4908).

| Isolation Dimension | Implementation |
|---|---|
| Session ID | Unique `agentSessionId` per subagent |
| Message history | Clean slate -- no access to parent's transcript |
| Context compression | Independent from parent; parent's 92% threshold does not apply |
| File access state | Independent `readFileState`; subagent reads fresh from disk |
| Error handling | Isolated -- one subagent's failure does not affect siblings |
| Communication | One-way final report only -- no bidirectional chat with parent |
| Tool schema | Whitelisted subset; `Task` tool excluded (no recursive spawning) |

**Gain.** Zero context pollution. The subagent's context is pristine and focused. Each specialist operates at peak attention for its narrow domain.

**Cost.** Redundant work. The subagent must re-discover information the parent already has: re-reading files, re-parsing git diffs, re-understanding the high-level goal. In the worst case, a subagent spends its first 10 tool calls rebuilding knowledge the orchestrator already had at dispatch time.

**The middle ground (proposed, not yet implemented):** Scoped context inheritance via frontmatter declaration:

```yaml
name: code-reviewer
description: Reviews code changes
tools: Read, Grep, Glob
inherit_context: [summary, git_diff, user_prompt]
```

This would allow the parent to pass a concise summary, a diff of relevant changes, and the user's original prompt -- without passing the entire 60k-token transcript. The community has converged on this as the desired design but, as of early 2026, it remains unimplemented in Claude Code.

**Workarounds that work today:**

1. **SubagentStop hook + block.** The subagent's stop hook returns `{"decision": "block", "reason": "..."}` with a summary. This is injected into the parent's context as the next message. Counter-intuitive (using "block" to mean "pass context") but effective.
2. **State file decoupling.** SubagentStop writes results to `~/.claude/shared_context.txt`; UserPromptSubmit hook reads and injects it before the next user prompt. Robust and decoupled, but adds latency.
3. **Git side-effects.** PostToolUse hook auto-commits subagent changes; parent discovers new state via `git status`. Uses existing dev workflow but indirect.

## Tool gating: least-privilege by design

Each subagent explicitly declares its allowed tools in YAML frontmatter. This is not a soft prompt-level constraint ("please don't write files") -- it is a hard schema gate. Tools not in the allowlist are removed from the model's tool schema entirely. The model cannot call them because it does not know they exist.

```markdown
---
name: security-auditor
description: Reviews code for security vulnerabilities. Use PROACTIVELY for auth code.
tools: Read, Grep, Glob, WebFetch
model: sonnet
---

You are a senior security engineer specializing in web application security.
You audit code for OWASP Top 10 vulnerabilities. You have read-only access.
Return findings as: { "severity": "CRITICAL|HIGH|MEDIUM|LOW", "file": "...", "line": N, "finding": "...", "recommendation": "..." }
```

This subagent *physically cannot* write to disk, execute commands, or access the network beyond WebFetch. The tool set *is* the security boundary. This is fundamentally different from prompt-based "please don't do X" guardrails, which are soft constraints the model can override under conflicting instructions.

The orchestrator can also dispatch subagents with different model assignments:

```python
# Use expensive reasoning for architecture analysis
result = call_tool("Task", {
    "subagent_type": "architect",
    "model": "opus",
    "description": "Design database migration strategy",
    "prompt": "Propose a migration plan for splitting the users table..."
})

# Use cheap fast model for linting
result = call_tool("Task", {
    "subagent_type": "linter",
    "model": "haiku",
    "description": "Lint all changed files",
    "prompt": "Check all modified TypeScript files for ESLint violations..."
})
```

## Claude Code model vs. LangGraph subgraph vs. DeepAgents

Three dominant sub-delegation models coexist in 2025-2026:

### Claude Code: single-process, multi-context

Subagents run within the same Claude Code process. Context isolation is by clean session separation within the process, not by spawning separate processes. Communication is one-way: the subagent's final text return. This model prioritizes simplicity and safety over flexibility.

### LangGraph: compiled subgraphs with shared state

LangGraph models delegation as graph composition: a subgraph is a compiled `StateGraph` that can be added as a node in a parent graph. Parent and child share configurable state keys. Communication is bidirectional through shared state channels. LangGraph's `Send` API enables dynamic parallel fan-out (Map-Reduce style) where the graph runtime automatically executes independent branches concurrently within the same super-step.

```python
# LangGraph fan-out: dispatch N parallel interview subgraphs
def fanout(state):
    return [Send("interview", {"topic": t}) for t in state["topics"]]

graph.add_conditional_edges("dispatcher", fanout, ["interview"])
```

### DeepAgents (LangChain, 2025): hierarchical planning + persistence

DeepAgents adds explicit planning, persistent memory, and hierarchical delegation atop the LangGraph substrate. Subagents are spawned via `createSubAgentMiddleware` and communicate through file-system artifacts and vector stores rather than raw context stuffing. This is the most ambitious model -- full "context engineering" -- but also the most complex.

### Comparison matrix

| Dimension | Claude Code | LangGraph Subgraphs | DeepAgents |
|---|---|---|---|
| Process model | Single-process, isolated contexts | Graph composition, shared state | Middleware-based subagent spawning |
| Communication | One-way final return | Bidirectional via state keys | File artifacts + vector stores |
| Context isolation | Absolute (clean slate) | Partial (configurable state sharing) | Partial (file-mediated) |
| Parallelism | Concurrent Task dispatch | Pregel super-step parallelism | Concurrent subagent spawning |
| Complexity | Low (YAML config) | Medium (Python graph code) | High (middleware + memory stack) |
| Safety primitive | Tool allowlists | Graph topology constraints | Tool + storage guardrails |
| Best for | Interactive pair-programming | Deterministic multi-step pipelines | Long-running autonomous research |

## Trade-off analysis

| Trade-off | Pro-subagent | Anti-subagent |
|---|---|---|
| **Token cost** | Per-step context ~6-12k tokens (focused) | Each subagent invocation carries full system prompt overhead; many subagents can exceed monolithic cost |
| **Attention quality** | Narrow focus = fewer mistakes = less rework | Subagent cannot benefit from parent's broader understanding |
| **Parallelism** | Wall-clock speedup from concurrent execution | Setup cost per subagent (fresh context, new model call) can exceed savings for small tasks |
| **Safety** | Least-privilege tool sets are hard boundaries | Federated safety is harder to audit than centralized |
| **Debugging** | Subagent transcript is self-contained and inspectable | Cross-agent interactions create debugging surface area |
| **Reusability** | Subagent definitions are portable across projects | Subagent must be designed for its specific decomposition point |

## Lyra-specific implementation

In Lyra's architecture, subagent delegation is implemented through the `AgentRegistry` and `TaskDispatcher` components:

**Subagent registry.** Lyra maintains a registry of subagent types -- each a `.md` file with YAML frontmatter (matching the Claude Code format for portability) plus optional companion scripts. The registry is scanned at session start. Lyra extends the format with `routing_keywords` for improved auto-invocation:

```yaml
---
name: deep-research
description: Conducts multi-source, fact-checked research with citations
routing_keywords: [research, investigate, paper, survey, "what is", literature]
tools: Read, Grep, Glob, WebSearch, WebFetch
model: opus
max_steps: 40
---
```

**Multi-model routing.** Lyra's dispatcher selects the subagent model based on task characteristics: Opus for architectural analysis and deep research, Sonnet for implementation and review, Haiku for fast scanning and formatting. This is a cost-performance optimization layer above Claude Code's single-model-per-session default.

**Context bridging.** Lyra implements the state-file decoupling pattern natively: every subagent writes a structured `_summary.json` artifact to a shared scratch directory on completion. The orchestrator's `UserPromptSubmit` hook auto-injects pending summaries. This solves the "all or nothing" context inheritance problem without waiting for upstream changes.

**Parallel fan-out.** Lyra's `TaskDispatcher.dispatch_parallel(subtasks: List[Subtask])` method spawns N subagents concurrently, collects results, and merges them into a composite answer. The merge step includes a lightweight deduplication pass (removing overlapping file references) and a contradiction flag (alerting the orchestrator when two subagents drew opposite conclusions about the same code).

## Failure modes and anti-patterns

**Implicit design work in parallel.** Cognition's widely-cited 2025 post "Don't Build Multi-Agents" identifies the core failure: when subagents do implicit design work in parallel, they make conflicting decisions (one builds a Mario background, one builds a bird that belongs in Flappy Bird) and the orchestrator cannot reconcile them. Rule of thumb: decompose only where subtasks are genuinely independent. Research is. UI design is not.

**Opaque returns.** Subagent summarizes away the information the orchestrator needed. Fix: structured return schemas ("return a JSON with `files`, `patterns`, `open_questions`") and cite-or-die policies (every claim backed by a `file:line` reference).

**Unbounded subagent loops.** Subagent's own step budget must be smaller than the orchestrator's remaining budget. If the orchestrator has 30 steps left and spawns a subagent with a 50-step budget, the subagent can consume resources faster than the orchestrator can make progress.

**Subagent amnesia.** The orchestrator spawns a subagent, gets a result, then 20 steps later needs the same information again and re-spawns. Fix: the orchestrator should cache subagent results in its own context (a dedicated "Subagent Returns" section of the system prompt) rather than treating each result as fire-and-forget.

**Trust erosion.** Orchestrator treats subagent output as ground truth. LLMs hallucinate confidently. A subagent that claims "no security vulnerabilities found" without citing a single file:line should be treated as having returned "I did not look thoroughly enough."

**The "just spawn more agents" reflex.** Every extra agent adds latency and a failure mode. If a single agent with better prompts can do the job, prefer that. Subagents are a scaling mechanism, not a correctness mechanism.

## When to use (and when not to)

**Use** subagents when:

- The subtask would otherwise dump >5k tokens of observations into the main context.
- The subtask is read-only or has a well-scoped write surface.
- You have multiple independent subtasks that can run in parallel.
- You want a different model/permission/tool posture for the subtask (e.g., cheap model for search, powerful model for synthesis).
- The subtask benefits from a specialized system prompt the main agent should not carry.

**Don't use** subagents when:

- The subtask is a series of tightly-coupled edits to the same file. Fan-out creates merge conflicts the orchestrator cannot resolve.
- The orchestrator needs to see every detail of the subtask. Delegation is summarization; if you don't want summarization, don't delegate.
- The task is short enough that the subagent's setup cost (fresh context, new model call, system prompt overhead) exceeds its savings.
- The subtask requires awareness of the full conversation history (isolation actively hurts here).

## Origins and lineage

Subagent delegation in LLM agent systems draws from multiple lineages:

- **HCI delegation theory (1990s-2000s).** The idea of a "delegation interface" where a human describes *what* to do but not *how* -- Miles & Snow, "Fit, Failure and the Hall of Fame" (1984) on organizational delegation; Norman's "gulfs of execution and evaluation" (1986) on the costs of translating intent into action.
- **Multi-agent systems (MAS, 1980s-2000s).** The academic MAS community studied agent coordination for decades before LLMs. Key concepts: contract net protocol (Smith, 1980), blackboard architectures (Hayes-Roth, 1985), coalition formation (Shehory & Kraus, 1998). LLM-based subagents are a pragmatic reincarnation rather than a direct lineage.
- **MapReduce (2004).** Dean & Ghemawat's MapReduce influenced the fan-out/fan-in pattern: map a problem across workers, reduce their outputs. The LangGraph `Send` API is a direct descendant.
- **AutoGen (Microsoft, 2023).** arXiv:2308.08155. Introduced tool-wrapped agents: an agent exposed to another agent as if it were a tool call. Demonstrated the efficacy of LLM-to-LLM delegation, though the implementation was chatty and expensive.
- **Claude Code subagents (2024-2025).** The first production system to make subagent delegation a default capability rather than a research prototype. Added process-level context isolation, YAML-based subagent definition, and permission gating -- the features that turned delegation from a demo into a daily workflow.
- **LangGraph DeepAgents (2025).** Pushed delegation further with persistent memory, explicit planning, and file-mediated inter-agent communication, addressing the "all or nothing" isolation limitation.

## References

- Anthropic Engineering, "How we built our multi-agent research system" -- <https://www.anthropic.com/engineering/multi-agent-research-system>
- Anthropic Engineering, "Effective harnesses for long-running agents" -- <https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents>
- Claude Code docs, Subagents -- <https://docs.claude.com/en/docs/claude-code/sub-agents>
- Claude Code Issue #4908, "Scoped Context Passing for Subagents" -- <https://github.com/anthropics/claude-code/issues/4908>
- Claude Code Issue #5812, "Allow Hooks to Bridge Context Between Sub-Agents and Parent" -- <https://github.com/anthropics/claude-code/issues/5812>
- Cognition AI, "Don't Build Multi-Agents" -- <https://cognition.ai/blog/dont-build-multi-agents>
- AutoGen (Microsoft), arXiv:2308.08155 -- <https://arxiv.org/abs/2308.08155>
- LangGraph Supervisor docs -- <https://langchain-ai.github.io/langgraph/concepts/multi_agent/>
- LangChain, "DeepAgents" -- <https://blog.langchain.com/deepagents/>
- Smith, R.G. "The Contract Net Protocol: High-Level Communication and Control in a Distributed Problem Solver" (1980), IEEE Transactions on Computers.
