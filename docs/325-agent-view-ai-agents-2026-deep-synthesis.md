# 325 - Agent View for AI Agents 2026: Deep Synthesis

**Scope.** A next-paper-oriented synthesis of **Agent View**: interfaces for supervising many AI-agent sessions from one screen, dispatching background work, detecting blocked sessions, peeking/replying without full context switches, attaching for full conversations, tracking pull-request status, and connecting session rows to trace, replay, evaluation, and local-machine state. The seed case is Claude Code Agent View, opened with `claude agents`, but the research target is broader: the operator cockpit for parallel, long-running, tool-using agents.

**Thesis.** Agent View is the missing UX layer between **agent autonomy** and **agent observability**. Observability platforms answer "what happened in this trace?"; local monitors answer "what processes and quotas are active?"; trace visualizers answer "why did this trajectory fail?"; Agent View answers "which agent needs me right now, what did it produce, and what action should I take next?" Claude Code's Agent View makes this explicit by listing background sessions, grouping the ones that need input or review, exposing peek/reply and attach/detach workflows, showing pull request state, and keeping sessions alive via a supervisor process [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view). The next research opportunity is to standardize the underlying **AgentViewRecord** so fleet rows, trace spans, worktree state, evidence chains, PR status, and approval queues can be queried together.

**Local companions.** This document extends [`322-agent-split-view-monitoring-2026-deep-synthesis.md`](322-agent-split-view-monitoring-2026-deep-synthesis.md), but narrows from "all agent monitoring" to the **session operator view**. It also connects to [`264-agent-observability-stack-2026.md`](264-agent-observability-stack-2026.md), [`265-agent-evaluation-2026.md`](265-agent-evaluation-2026.md), [`277-agent-ux-patterns-2026.md`](277-agent-ux-patterns-2026.md), [`302-multimodal-agents-2026.md`](302-multimodal-agents-2026.md), [`319-ai-agents-capstone-2026-deep-synthesis.md`](319-ai-agents-capstone-2026-deep-synthesis.md), [`323-agent-model-routing-2026-deep-synthesis.md`](323-agent-model-routing-2026-deep-synthesis.md), and [`324-multi-hop-reasoning-agents-2026-deep-synthesis.md`](324-multi-hop-reasoning-agents-2026-deep-synthesis.md).

---

## 0. Interactive Reading Map

| If you care about... | Start here | Then read |
|---|---|---|
| Claude Code Agent View | [Seed case](#1-seed-case-claude-code-agent-view) | [Agent View state machine](#22-session-state-machine) |
| Session dashboards | [Product and repo landscape](#4-product-and-oss-landscape) | agent-flow, agentviz, agent-sessions, abtop |
| Research visualization | [Research systems](#5-research-systems) | AgentLens, AgentGraph, ReTrace, AER |
| Telemetry standards | [Telemetry and observability](#6-telemetry-and-observability-standards) | OpenTelemetry GenAI, Langfuse, Phoenix |
| System design | [`AgentViewRecord`](#7-agentviewrecord-system-design) | [Signals to surface](#3-what-agent-view-should-surface) |
| Evaluation | [How to evaluate Agent View](#8-how-to-evaluate-agent-view) | `AgentViewBench` |
| Next paper idea | [Next-paper ideas](#9-next-paper-ideas) | `Trace-to-Action UX` |

---

## 1. Seed Case: Claude Code Agent View

Claude Code Agent View is a terminal dashboard for dispatching and supervising multiple background Claude Code sessions from one screen [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view). It is opened with:

```bash
claude agents
```

The core loop is:

1. Dispatch a prompt as a new background session.
2. Watch the row state update as the session works.
3. Peek at recent output or a blocking question.
4. Reply inline or attach to the full conversation.
5. Review the result, pull request, or failure state.

### 1.1 What the seed product proves

| Feature | Claude Code behavior | Research meaning |
|---|---|---|
| Background sessions | Each dispatched prompt starts a separate full Claude Code conversation that keeps running without a terminal attached [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view) | Agent sessions become durable work units, not terminal tabs. |
| State groups | Rows are grouped with "Ready for review", "Needs input", "Working", and "Completed" categories [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view) | The UI optimizes for operator attention, not transcript chronology. |
| State icons | Working, Needs input, Idle, Completed, Failed, and Stopped have distinct visual state meanings [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view) | Agent state machines need compact, glanceable encodings. |
| Peek and reply | `Space` opens a peek panel for the latest output/question; replies can be sent without leaving Agent View [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view) | Most supervision should be lightweight and in-place. |
| Attach/detach | `Enter` or right arrow attaches to the full session; left arrow detaches back to the table [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view) | The UI supports progressive disclosure: row -> peek -> full transcript. |
| PR status | Pull request state appears as a row indicator when a session opens a PR [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view) | Agent work needs external artifact status, not only conversation status. |
| Row summaries | A Haiku-class model generates one-line summaries, refreshed at most every 15 seconds while active [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view) | Small/fast models can compress session state for the operator. |
| Supervisor process | A separate supervisor runs background sessions, and sessions persist on disk through auto-updates and supervisor restarts [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view) | Agent View needs a runtime substrate, not just a UI. |
| Safety note | Deleting a session removes it from Agent View and cleans up its worktree, including uncommitted changes [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view) | Agent lifecycle controls can be destructive and need explicit UX. |

### 1.2 Product interpretation

Agent View is not only "multi-tab management." It is a **triage queue for autonomous work**. The most important design move is placing `Needs input` and `Ready for review` above `Working` and `Completed`. That means the primary operator question is not "what are all agents doing?" but "where is human judgment currently on the critical path?"

This is the same trust contract described in [`277-agent-ux-patterns-2026.md`](277-agent-ux-patterns-2026.md): plan, observe, approve, intervene, and review. Agent View adds the missing multi-session layer.

---

## 2. Agent View Taxonomy

### 2.1 View layers

| Layer | Purpose | Example UI |
|---|---|---|
| Fleet/session view | Show all sessions and prioritize attention | Claude Agent View table, agent-sessions browser |
| Peek view | Inspect latest output or blocking question | Space-to-peek panel |
| Attach view | Enter the full conversation | Claude session takeover |
| Replay/trace view | Analyze history, tool calls, reasoning, failures | agentviz, AgentGraph, ReTrace |
| Local runtime view | Show processes, ports, tokens, context, limits | abtop |
| Artifact/review view | Show PR, diff, checks, evals, approval state | Ready-for-review rows |
| Observability view | Query traces, spans, costs, latency, evals | Langfuse, Phoenix, LangSmith |

The design problem is not choosing one layer. A mature Agent View links them. A row should open a peek panel, attach to the conversation, jump to a trace, inspect a worktree diff, and show artifact/eval status.

### 2.2 Session state machine

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#8b5cf6', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#a78bfa', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0d1117', 'background': '#0d1117', 'mainBkg': '#1e293b', 'nodeBorder': '#a78bfa', 'clusterBkg': '#1e293b', 'clusterBorder': '#8b5cf6', 'titleColor': '#c084fc', 'edgeLabelBackground': '#1e293b' }}%%
flowchart TD
    Created["Created"] --> Working["Working"]
    Working --> NeedsInput["Needs input"]
    Working --> ReadyForReview["Ready for review"]
    Working --> Completed["Completed"]
    Working --> Failed["Failed"]
    Working --> Stopped["Stopped"]
    NeedsInput --> Working
    ReadyForReview --> Completed
    Failed --> Working
    Stopped --> Deleted["Deleted or archived"]
    Completed --> Archived["Archived"]
```

### 2.3 UX primitives

| Primitive | Operator action | Why it matters |
|---|---|---|
| Dispatch | Start a background task | Makes parallelism cheap. |
| Peek | Read a small state summary | Avoids transcript context switching. |
| Reply | Unblock without attaching | Keeps the operator in the fleet view. |
| Attach | Enter full session | Enables detailed intervention. |
| Detach | Return to fleet table | Preserves flow across sessions. |
| Pin/reorder | Curate attention | Prevents important work from being buried. |
| Filter | Search by agent/state/directory | Essential once sessions scale. |
| Stop/delete | End work and clean state | Needs destructive-action safeguards. |
| Review/merge | Act on PR/artifact | Converts agent output into shipped work. |

---

## 3. What Agent View Should Surface

### 3.1 Signal table

| Signal family | Concrete fields | Why it belongs in Agent View |
|---|---|---|
| Session identity | session id, name, directory, worktree, agent kind | Lets users distinguish similar background tasks. |
| State | working, idle, needs input, ready for review, completed, failed, stopped | Drives prioritization. |
| Current activity | tool name, file path, command, summary, last changed | Shows forward progress without full transcript. |
| User-blocking request | question, permission decision, multiple-choice options | Makes the human bottleneck visible. |
| Artifact status | PR url, checks, review, merge state, generated files | Moves from conversation to deliverable. |
| Model/effort | model, effort level, advisor calls, summary model | Links UX to routing and cost. |
| Cost/tokens | token burn, context percentage, rate limit, quota | Prevents invisible runaway spend. |
| Tool/process state | child processes, ports, shell jobs, browser sessions | Catches operational risk. |
| Worktree/git state | diff summary, uncommitted changes, branch, conflicts | Makes mutation risk visible. |
| Trace/provenance | trace id, span count, failed span, evidence chain | Connects row-level view to debugging. |
| Evaluation/safety | verifier status, eval regression, prompt-injection alerts | Promotes risk to the attention queue. |

### 3.2 Row summaries as model routing

Claude Agent View uses a Haiku-class model to generate one-line row summaries and refreshes them with a rate limit while a session is active [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view). This is a concrete example of the pattern in [`323-agent-model-routing-2026-deep-synthesis.md`](323-agent-model-routing-2026-deep-synthesis.md): use a small/fast model for cheap summarization, reserve stronger models for planning, synthesis, debugging, and high-risk review.

---

## 4. Product and OSS Landscape

| Tool / platform | Stars / license | Primary view | Data source | Best use | Gap |
|---|---:|---|---|---|---|
| Claude Code Agent View | Product docs | fleet table, peek/reply, attach, PR status | Claude Code background sessions and supervisor [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view) | Managing parallel Claude Code sessions | Product-specific; research schema not public. |
| Claude Code VS Code extension | Product docs | IDE graphical interface | Claude Code extension state [Claude Code VS Code docs](https://code.claude.com/docs/en/vs-code.md) | Graphical coding-agent workflow | IDE-centric rather than fleet/session TUI. |
| `graykode/abtop` | 2,191 / MIT [GitHub API](https://api.github.com/repos/graykode/abtop) | htop-like local monitor | local sessions, tokens, ports, rate limits | Local runtime cockpit | Not a semantic trace/review view. |
| `patoles/agent-flow` | 911 / Apache-2.0 [GitHub API](https://api.github.com/repos/patoles/agent-flow) | interactive graph and timeline | Claude Code orchestration/session events | Real-time visualization | Less focused on operator queue semantics. |
| `jazzyalex/agent-sessions` | 546 / MIT [GitHub API](https://api.github.com/repos/jazzyalex/agent-sessions) | native macOS session browser / cockpit | Codex, Claude Code, OpenCode, Gemini, Copilot, OpenClaw sessions | Cross-agent session management and limits tracking | Platform-specific native app. |
| `jayparikh/agentviz` | 84 / MIT [GitHub API](https://api.github.com/repos/jayparikh/agentviz) | replay, waterfall, graph, stats | JSONL/JSON/live sessions | Trace replay and post-hoc analysis | Not primarily a live attention queue. |
| `anaypaul/claude-session-visualizer` | 0 / MIT [GitHub API](https://api.github.com/repos/anaypaul/claude-session-visualizer) | execution trees, token charts, thinking explorer | Claude Code sessions | Experimental session visualization | Early and low adoption. |
| `agentkitai/agentlens` | 5 / MIT [GitHub API](https://api.github.com/repos/agentkitai/agentlens) | observability and audit dashboard | MCP-native event logs | Tamper-evident audit trail | Early ecosystem. |
| Langfuse | 27,184 / other [GitHub API](https://api.github.com/repos/langfuse/langfuse) | traces, metrics, evals, prompt mgmt | instrumented LLM apps and OpenTelemetry | Production LLM observability | Trace-centric, not local session fleet UX. |
| Arize Phoenix | 9,668 / other [GitHub API](https://api.github.com/repos/Arize-ai/phoenix) | AI observability and eval | spans, traces, datasets | OSS tracing/evaluation | Less focused on terminal background-session control. |
| OpenLLMetry | 7,101 / Apache-2.0 [GitHub API](https://api.github.com/repos/traceloop/openllmetry) | OTel instrumentation | SDK instrumentation | Standardized export layer | Instrumentation, not the operator UI. |

**Pattern.** The OSS ecosystem splits into three buckets: **fleet/session browsers** (`agent-sessions`, Agent View), **local runtime monitors** (`abtop`), and **trace/replay visualizers** (`agent-flow`, `agentviz`, AgentLens). The next system should combine all three.

---

## 5. Research Systems

| System / paper | Core idea | Relevance to Agent View |
|---|---|---|
| AgentLens | Visual analysis for LLM-based autonomous-system behaviors with outline, agent, and monitor views [AgentLens paper](https://arxiv.org/html/2402.08995) | Gives a research vocabulary for hierarchical behavior summaries and causal event mining. |
| AgentGraph | Converts agent execution logs into interactive knowledge graphs with agents, tasks, tools, data, and humans as nodes [AgentGraph AAAI](https://ojs.aaai.org/index.php/AAAI/article/view/42393) | Suggests trace-to-graph panes linked from Agent View rows. |
| ReTrace | Interactive visualizations for reasoning traces from large reasoning models [ReTrace arXiv](https://arxiv.org/abs/2511.11187) | Useful for drilling from a session row into reasoning trace comprehension. |
| Reasoning provenance / AER | Agent Execution Record captures intent, observation, inference, evidence, confidence, and delegation authority [Reasoning Provenance arXiv](https://arxiv.org/abs/2603.21692v1) | Provides the missing semantic record under the UI row. |
| AgentLens OSS | Open-source audit trail and real-time dashboard for AI agents [AgentLens GitHub API](https://api.github.com/repos/agentkitai/agentlens) | Shows auditability and tamper-evident logging as Agent View requirements. |

**Synthesis.** Research visual analytics usually begins from logs and asks "what happened?" Product Agent View begins from the operator queue and asks "what needs attention?" The best research direction is to join them: every attention item should be trace-grounded, and every trace anomaly should promote a row into an attention queue.

---

## 6. Telemetry and Observability Standards

OpenTelemetry GenAI semantic conventions are the natural wire layer for model, agent, tool, metric, and event telemetry [OpenTelemetry GenAI search result](https://agentmarketcap.ai/blog/2026/04/10/opentelemetry-genai-semantic-conventions-agent-observability-2026). Langfuse supports OpenTelemetry ingestion and maps OTel traces to its data model [Langfuse OpenTelemetry docs](https://langfuse.com/docs/opentelemetry). OpenLLMetry provides OpenTelemetry-based observability for GenAI/LLM applications [OpenLLMetry GitHub API](https://api.github.com/repos/traceloop/openllmetry).

Agent View should not invent a separate telemetry world. It should store UI-specific state while linking to standard trace context:

```text
session_id
agent_id
trace_id
worktree_id
artifact_id
state
attention_reason
last_summary
needs_input
created_at
updated_at
```

Then Langfuse/Phoenix/LangSmith answer trace questions, while Agent View answers attention and control questions.

---

## 7. `AgentViewRecord` System Design

### 7.1 Minimal schema

```text
AgentViewRecord
  session:
    id, name, agent_kind, directory, worktree, created_at, updated_at
  runtime:
    supervisor_id, process_alive, restartable, loop_state, run_count
  state:
    status, group, attention_reason, blocked_since, failure_reason
  summary:
    last_summary, summary_model, summary_refreshed_at, summary_cost
  interaction:
    peek_text, pending_question, choices, suggested_reply, attach_command
  artifacts:
    pull_requests[], files_changed, branch, checks_state, review_state
  telemetry:
    trace_id, span_count, failed_span, token_usage, cost, rate_limit_state
  safety:
    permission_requests[], destructive_actions[], verifier_state, eval_state
```

### 7.2 Data flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#8b5cf6', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#a78bfa', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0d1117', 'background': '#0d1117', 'mainBkg': '#1e293b', 'nodeBorder': '#a78bfa', 'clusterBkg': '#1e293b', 'clusterBorder': '#8b5cf6', 'titleColor': '#c084fc', 'edgeLabelBackground': '#1e293b' }}%%
flowchart TD
    SessionEvents["Agent session events"] --> Supervisor["Background supervisor"]
    Supervisor --> AgentViewRecord["AgentViewRecord"]
    AgentViewRecord --> FleetTable["Fleet table"]
    AgentViewRecord --> PeekPanel["Peek and reply panel"]
    AgentViewRecord --> TracePanel["Trace and replay panel"]
    AgentViewRecord --> RiskQueue["Needs input and review queue"]
    TracePanel --> OperatorDecision["Operator decision"]
    RiskQueue --> OperatorDecision
    OperatorDecision --> AttachOrReply["Attach, reply, approve, stop, or merge"]
```

### 7.3 Attention priority

| Priority | Row condition | Operator action |
|---|---|---|
| P0 | destructive pending action, failing eval, security alert | attach or stop |
| P1 | needs input, permission decision, failed run | peek/reply or attach |
| P2 | ready for review, PR checks failed, merge blocked | review artifact |
| P3 | active and expensive, high token burn, long-running loop | inspect summary/trace |
| P4 | completed cleanly | archive or review later |

---

## 8. How To Evaluate Agent View

| Metric | Definition | Why it matters |
|---|---|---|
| Time-to-detect blocked agent | Time between session blocking and operator noticing | Measures attention routing. |
| Time-to-unblock | Time from blocker to useful reply/approval | Measures peek/reply efficiency. |
| Session-switching cost | Seconds/clicks/keystrokes to inspect and return | Measures UX friction. |
| Missed-risk rate | Dangerous or failed sessions not surfaced prominently | Measures safety. |
| Review latency | Time from ready-for-review to human review | Measures artifact handoff. |
| Trace-finding latency | Time to locate failed span/evidence from row | Measures observability integration. |
| Cognitive load | NASA-TLX or similar operator rating | Measures whether the cockpit helps or overwhelms. |
| Multi-agent throughput | Useful completed tasks per operator hour | Measures the product goal. |

### 8.1 `AgentViewBench`

`AgentViewBench` would simulate 5-50 concurrent agent sessions with mixed states: working, blocked, failed, ready for review, hallucinated, expensive loop, and security-sensitive. Participants would use different UIs to triage sessions. The benchmark would measure time-to-detect, missed-risk rate, review throughput, and trace-finding latency.

---

## 9. Next-Paper Ideas

### 9.1 `AgentViewBench`

**Claim.** Agent interfaces should be benchmarked like agent models. A high-quality benchmark would provide scripted session traces, PR artifacts, blocked questions, tool failures, and trace anomalies, then measure operator performance under different dashboard designs.

### 9.2 `AgentViewRecord`

**Claim.** The field needs a standard record that links session state, supervisor state, trace ids, worktree state, artifact status, and human attention needs. This is the UI-level counterpart to OTel spans and AER.

### 9.3 Trace-to-Action UX

**Claim.** Trace visualization should not end at diagnosis. It should promote actionable rows: "approve this safe action", "reply to this clarifying question", "stop this runaway loop", "review this PR", "inspect this failed span."

### 9.4 Multimodal Agent View

Multimodal agents need rows that summarize screenshots, browser DOM, video observations, tool outputs, and transcript state. This connects Agent View to [`302-multimodal-agents-2026.md`](302-multimodal-agents-2026.md) and the multimodal execution record in [`322-agent-split-view-monitoring-2026-deep-synthesis.md`](322-agent-split-view-monitoring-2026-deep-synthesis.md).

---

## 10. Final Takeaways

1. **Agent View is an attention router.** Its core job is to surface which autonomous sessions need human judgment now.
2. **Rows need trace grounding.** A session row without a trace link is convenient but shallow.
3. **Peek/reply is the key UX primitive.** Most interventions should not require entering a full transcript.
4. **The next frontier is standards.** AgentViewRecord plus OTel/AER links can make dashboards portable across runtimes.
5. **Benchmark the operator, not only the agent.** The best Agent View is the one that improves human-agent throughput while lowering missed-risk rate.

---

## 11. Sources

- [Claude Code Agent View docs](https://code.claude.com/docs/en/agent-view)
- [Agent view in Claude Code](https://claude.com/blog/agent-view-in-claude-code)
- [Claude Code VS Code docs](https://code.claude.com/docs/en/vs-code.md)
- [Code Review - Claude Code Docs](https://code.claude.com/docs/en/code-review)
- [AgentLens: Visual Analysis for Agent Behaviors in LLM-based Autonomous Systems](https://arxiv.org/html/2402.08995)
- [AgentGraph: Trace-to-Graph Platform](https://ojs.aaai.org/index.php/AAAI/article/view/42393)
- [ReTrace: Interactive Visualizations for Reasoning Traces](https://arxiv.org/abs/2511.11187)
- [Reasoning Provenance for Autonomous AI Agents](https://arxiv.org/abs/2603.21692v1)
- [agent-flow GitHub API](https://api.github.com/repos/patoles/agent-flow)
- [agentviz GitHub API](https://api.github.com/repos/jayparikh/agentviz)
- [agent-sessions GitHub API](https://api.github.com/repos/jazzyalex/agent-sessions)
- [claude-session-visualizer GitHub API](https://api.github.com/repos/anaypaul/claude-session-visualizer)
- [AgentLens GitHub API](https://api.github.com/repos/agentkitai/agentlens)
- [abtop GitHub API](https://api.github.com/repos/graykode/abtop)
- [Langfuse GitHub API](https://api.github.com/repos/langfuse/langfuse)
- [Langfuse OpenTelemetry docs](https://langfuse.com/docs/opentelemetry)
- [Arize Phoenix GitHub API](https://api.github.com/repos/Arize-ai/phoenix)
- [OpenLLMetry GitHub API](https://api.github.com/repos/traceloop/openllmetry)
- [OpenTelemetry GenAI semantic conventions overview](https://agentmarketcap.ai/blog/2026/04/10/opentelemetry-genai-semantic-conventions-agent-observability-2026)
