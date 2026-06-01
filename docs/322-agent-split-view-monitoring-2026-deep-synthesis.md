# 322 - Agent Split View Monitoring 2026: Deep Synthesis

**Scope.** A next-paper-oriented synthesis of **Agent Split View Monitoring**: multi-panel interfaces for monitoring AI-agent sessions, reasoning traces, tool calls, context windows, memory state, child processes, ports, multimodal observations, and production failure signals. The seed case is [`graykode/abtop`](https://github.com/graykode/abtop), but the goal is a broader research atlas that connects local TUI monitors, trace visualizers, LLM observability platforms, OpenTelemetry GenAI conventions, trajectory visualization papers, multimodal agent operations, and next-paper ideas.

**Thesis.** Agent observability is moving from "trace after the fact" to **operator cockpit during the run**. `abtop` shows the local-machine version: a read-only btop-like TUI for Claude Code, Codex CLI, and OpenCode sessions that surfaces token usage, context window percentage, rate limits, child processes, ports, git status, subagents, and memory status from local process/file state [abtop README](https://raw.githubusercontent.com/graykode/abtop/main/README.md). The research opportunity is to generalize that idea into a split-view monitoring stack that aligns **process telemetry**, **semantic traces**, **reasoning provenance**, **multimodal observations**, and **evaluation/SLO signals** into one queryable execution record.

**Local companions.** This document extends the existing operations and UX corpus: [`264-agent-observability-stack-2026.md`](264-agent-observability-stack-2026.md), [`265-agent-evaluation-2026.md`](265-agent-evaluation-2026.md), [`268-agent-operations-synthesis-2026.md`](268-agent-operations-synthesis-2026.md), [`277-agent-ux-patterns-2026.md`](277-agent-ux-patterns-2026.md), [`302-multimodal-agents-2026.md`](302-multimodal-agents-2026.md), and [`319-ai-agents-capstone-2026-deep-synthesis.md`](319-ai-agents-capstone-2026-deep-synthesis.md).

---

## 0. Interactive Reading Map

| If you care about... | Start here | Then read |
|---|---|---|
| Local coding-agent cockpit | [`abtop`](#11-abtop-as-the-seed-case) | [`Agent Flow`](#12-local-session-and-trace-visualization-repos), [`AgenticLens`](#12-local-session-and-trace-visualization-repos) |
| Trace visualization | [`ReTrace`](#43-reasoning-trace-visualization) | Agent Trajectory Explorer, AgentGraph, AgentSeer |
| Production observability | [OpenTelemetry GenAI](#31-wire-format-opentelemetry-genai) | LangSmith, Langfuse, Phoenix, Helicone, OpenLLMetry |
| Multimodal monitoring | [Multimodal execution record](#52-reasoning-from-all-multimodal-data) | OSWorld, WebArena, screenshots, DOM, terminal output |
| Next paper idea | [`AgentSplitViewBench`](#81-agentsplitviewbench) | [`Multimodal Agent Execution Record`](#82-multimodal-agent-execution-record) |

---

## 1. Seed Case and Local Visualization Repos

### 1.1 `abtop` as the seed case

`abtop` is a Rust terminal UI described as "like btop, but for your AI coding agents" and supports Claude Code, Codex CLI, and OpenCode session discovery [abtop README](https://raw.githubusercontent.com/graykode/abtop/main/README.md). GitHub metadata reports `graykode/abtop` was created on 2026-03-29, is written in Rust, has 2,190 stars and 194 forks, and uses the MIT license [GitHub API: graykode/abtop](https://api.github.com/repos/graykode/abtop).

| Surface | What `abtop` watches | Why it matters for agent monitoring |
|---|---|---|
| Session inventory | Claude Code, Codex CLI, OpenCode sessions [abtop README](https://raw.githubusercontent.com/graykode/abtop/main/README.md) | The operator sees parallel agents as a fleet, not isolated terminals. |
| Token/context state | Token tracking and context window percentage for supported runtimes [abtop README](https://raw.githubusercontent.com/graykode/abtop/main/README.md) | Context saturation becomes visible before compaction or failure. |
| Rate limits | Claude Code and Codex rate-limit surfaces [abtop README](https://raw.githubusercontent.com/graykode/abtop/main/README.md) | Prevents invisible quota exhaustion during multi-agent work. |
| OS side effects | Child processes and open ports [abtop README](https://raw.githubusercontent.com/graykode/abtop/main/README.md) | Catches orphan servers, leaked local services, and runaway subprocesses. |
| Git state | Git status for supported agents [abtop README](https://raw.githubusercontent.com/graykode/abtop/main/README.md) | Links agent activity to workspace mutation risk. |
| Team structure | Claude Code subagents and memory status [abtop README](https://raw.githubusercontent.com/graykode/abtop/main/README.md) | Makes delegation and persistent state visible. |
| Privacy model | Reads local files and local process/open-file metadata; no API keys or auth [abtop README](https://raw.githubusercontent.com/graykode/abtop/main/README.md) | Establishes a local-first monitoring pattern for developer trust. |

**Interpretation.** `abtop` is not a full LangSmith/Langfuse replacement. It is a **local agent process monitor**: closer to `htop` than to a trace warehouse. Its most research-relevant contribution is the operator mental model: an agent session has process health, context pressure, quota pressure, side effects, and subagent topology that should be visible in one screen.

### 1.2 Local session and trace visualization repos

| Repo | Stars / license | Data source | UI pattern | Best use | Gap |
|---|---:|---|---|---|---|
| [`graykode/abtop`](https://github.com/graykode/abtop) | 2,190 / MIT [GitHub API](https://api.github.com/repos/graykode/abtop) | local process/file state; Claude/Codex/OpenCode sessions [abtop README](https://raw.githubusercontent.com/graykode/abtop/main/README.md) | terminal process dashboard | live local fleet monitoring | no semantic trace graph or replay benchmark |
| [`patoles/agent-flow`](https://github.com/patoles/agent-flow) | 911 / Apache-2.0 [GitHub API](https://api.github.com/repos/patoles/agent-flow) | Claude Code hooks, Codex JSONL rollout files, JSONL logs [Agent Flow README](https://raw.githubusercontent.com/patoles/agent-flow/main/README.md) | interactive node graph, timeline, transcript, file attention heatmap [Agent Flow README](https://raw.githubusercontent.com/patoles/agent-flow/main/README.md) | real-time orchestration visualization | focused on coding-agent event streams |
| [`jayparikh/agentviz`](https://github.com/jayparikh/agentviz) | 84 / MIT [GitHub API](https://api.github.com/repos/jayparikh/agentviz) | Claude/Copilot/Codex-style sessions per search result [AgentViz search result](https://github.com/jayparikh/agentviz) | replay, waterfall, graph, tracks, stats per search result [AgentViz search result](https://github.com/jayparikh/agentviz) | session replay and multi-view analysis | smaller ecosystem; source schema standardization open |
| [`icip-cas/ReasoningLens`](https://github.com/icip-cas/ReasoningLens) | 21 / other license metadata [GitHub API](https://api.github.com/repos/icip-cas/ReasoningLens) | long CoT/reasoning traces [ReasoningLens README](https://raw.githubusercontent.com/icip-cas/ReasoningLens/main/README.md) | macro/micro hierarchical reasoning visualization and diagnosis [ReasoningLens README](https://raw.githubusercontent.com/icip-cas/ReasoningLens/main/README.md) | debugging long reasoning chains | less focused on tool/process side effects |
| [`amitmishrg/agenticlens`](https://github.com/amitmishrg/agenticlens) | 1 / no license metadata [GitHub API](https://api.github.com/repos/amitmishrg/agenticlens) | Claude Agent SDK JSONL logs [AgenticLens README](https://raw.githubusercontent.com/amitmishrg/agenticlens/main/README.md) | flow graph, event tree, timeline, replay, inspector [AgenticLens README](https://raw.githubusercontent.com/amitmishrg/agenticlens/main/README.md) | visual debugging from raw JSONL | early beta and narrow log support |
| [`eholt723/traceagent`](https://github.com/eholt723/traceagent) | 0 / no license metadata [GitHub API](https://api.github.com/repos/eholt723/traceagent) | observable agentic research platform [GitHub API](https://api.github.com/repos/eholt723/traceagent) | research trace platform | seed for research tooling | too early to treat as reference system |

**Pattern.** These tools share a split-view grammar: graph/canvas for topology, timeline for order, inspector for payload, process table for local side effects, and summary/stat panels for operator triage. None yet unifies **local process health**, **semantic spans**, **reasoning provenance**, and **multimodal evidence** into one standard record.

---

## 2. The Four Layers of Agent Split View Monitoring

```text
L4  Operator UX
    Split panes, dashboards, replay, anomaly panels, SLO cards, approval gates

L3  Semantic execution record
    Agent step, tool call, memory event, reasoning provenance, evidence chain

L2  Telemetry wire format
    OpenTelemetry spans/events/metrics, traceparent, GenAI/MCP conventions

L1  Local runtime substrate
    processes, ports, files, terminals, git state, browser/GUI state, screenshots

L0  Agent workload
    coding agents, browser agents, GUI agents, research agents, multimodal agents
```

The gap in 2026 is that different products occupy different layers. `abtop` is strong at L1/L4; Langfuse/Phoenix/LangSmith are strong at L2/L3 for application traces; ReTrace/ReasoningLens are strong at reasoning visualization; OSWorld/WebArena-style agents add multimodal observations but rarely expose local process/port/git state.

---

## 3. Observability Platforms and Standards

### 3.1 Wire format: OpenTelemetry GenAI

OpenTelemetry's GenAI semantic conventions define signals for events, exceptions, metrics, model spans, agent spans, and MCP conventions [OpenTelemetry GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/). The GenAI spec is in Development status and includes agent/framework spans, Anthropic/Azure/AWS/OpenAI provider conventions, GenAI metrics, GenAI events, and MCP-specific conventions [OpenTelemetry GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/). The GitHub repository `open-telemetry/semantic-conventions` describes itself as defining standards for consistent telemetry and has 579 stars with Apache-2.0 licensing [GitHub API: semantic-conventions](https://api.github.com/repos/open-telemetry/semantic-conventions).

| Standard surface | Monitoring relevance |
|---|---|
| GenAI model spans | Model call latency, token usage, provider/model identifiers [OpenTelemetry GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) |
| GenAI agent spans | Agent creation, invocation, and tool execution semantics [OpenTelemetry agent spans search result](http://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/) |
| GenAI metrics | Operation duration and token usage are the monitoring backbone [OpenTelemetry search result](https://opentelemetry.io/docs/specs/semconv/gen-ai/) |
| MCP conventions | Tool-protocol spans and trace context propagation for MCP calls [OpenTelemetry MCP search result](https://opentelemetry.io/docs/specs/semconv/gen-ai/mcp) |
| Stability opt-in | Instrumentations need version-aware handling because GenAI conventions are still evolving [OpenTelemetry GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) |

### 3.2 Platform comparison

| Platform / repo | Stars | Primary role | Strength | Weakness for split-view monitoring |
|---|---:|---|---|---|
| [LangSmith](https://docs.smith.langchain.com/observability) / [`langsmith-sdk`](https://github.com/langchain-ai/langsmith-sdk) | 884 SDK stars [GitHub API](https://api.github.com/repos/langchain-ai/langsmith-sdk) | tracing, evaluation, deployment, prompt workflow [LangSmith docs](https://docs.smith.langchain.com/observability) | integrated build/debug/eval workflow | not local process/port/session monitor |
| [Langfuse](https://langfuse.com/docs/observability/overview) | 27,173 [GitHub API](https://api.github.com/repos/langfuse/langfuse) | open-source LLM observability, metrics, evals, prompt management [GitHub API](https://api.github.com/repos/langfuse/langfuse) | traces, sessions, observations, token/cost tracking, self-hosting [Langfuse docs](https://langfuse.com/docs/observability/overview) | application-level traces rather than OS/session cockpit |
| [Arize Phoenix](https://arize.com/docs/phoenix/tracing/llm-traces-1) | 9,667 [GitHub API](https://api.github.com/repos/Arize-ai/phoenix) | open-source AI observability and evaluation [GitHub API](https://api.github.com/repos/Arize-ai/phoenix) | spans show agents, tasks, tools, timing, and trace flow [Phoenix docs](https://arize.com/docs/phoenix/tracing/llm-traces-1) | split-view is trace-centric, not local TUI/process-centric |
| [Helicone](https://github.com/Helicone/helicone) | 5,658 [GitHub API](https://api.github.com/repos/Helicone/helicone) | open-source LLM observability, monitoring, evaluation, experiments [GitHub API](https://api.github.com/repos/Helicone/helicone) | cost, request analytics, LLM monitoring | less focused on agent topology/replay |
| [OpenLLMetry](https://github.com/traceloop/openllmetry) | 7,101 [GitHub API](https://api.github.com/repos/traceloop/openllmetry) | OpenTelemetry extensions for LLM apps [OpenLLMetry README](https://raw.githubusercontent.com/traceloop/openllmetry/main/README.md) | exports standard OTel data to Datadog, Honeycomb, Grafana, New Relic, Sentry, etc. [OpenLLMetry README](https://raw.githubusercontent.com/traceloop/openllmetry/main/README.md) | instrumentation layer, not a specialized split-view UI |
| [Weave](https://github.com/wandb/weave) | 1,092 [GitHub API](https://api.github.com/repos/wandb/weave) | GenAI tracing and evaluations [Weave README](https://raw.githubusercontent.com/wandb/weave/master/README.md) | trace arbitrary functions and organize eval workflow [Weave README](https://raw.githubusercontent.com/wandb/weave/master/README.md) | not designed around live multi-agent fleet TUI |
| [Braintrust AutoEvals](https://github.com/braintrustdata/autoevals) | 889 [GitHub API](https://api.github.com/repos/braintrustdata/autoevals) | model output evaluation library [AutoEvals README](https://raw.githubusercontent.com/braintrustdata/autoevals/main/README.md) | LLM-as-judge, heuristic, statistical, RAG evals [AutoEvals README](https://raw.githubusercontent.com/braintrustdata/autoevals/main/README.md) | evaluation layer rather than observability cockpit |

**Synthesis.** The platform side has a mature answer to "what happened in this application trace?" Langfuse says tracing captures prompts, responses, token usage, latency, tools, and retrieval steps [Langfuse docs](https://langfuse.com/docs/observability/overview). Phoenix defines a trace as a run broken into spans showing agents, tasks, and tools [Phoenix docs](https://arize.com/docs/phoenix/tracing/llm-traces-1). LangSmith frames observability as visibility into every step an application takes, paired with evaluation and deployment [LangSmith docs](https://docs.smith.langchain.com/observability). What remains under-built is "what are all my local agents doing right now, what evidence did they see, what state did they mutate, and which traces are becoming operational risk?"

---

## 4. Papers and Research Systems

### 4.1 Reasoning provenance

The key paper for this topic is **Reasoning Provenance for Autonomous AI Agents: Structured Behavioral Analytics Beyond State Checkpoints and Execution Traces** [arXiv:2603.21692](https://arxiv.org/abs/2603.21692v1). It introduces the **Agent Execution Record (AER)**, which captures intent, observation, inference, versioned plans, revision rationale, evidence chains, structured verdicts, confidence scores, and delegation authority chains as first-class queryable fields [AER paper text](https://www.arxiv.org/pdf/2603.21692). The paper argues that state checkpoints and execution traces cover mechanical execution but do not natively capture why the agent chose an action or what evidence supported its verdict [AER paper text](https://www.arxiv.org/pdf/2603.21692).

| Primitive | Captures | Split-view implication |
|---|---|---|
| Trace span | operation timing, input/output, status | waterfall and latency/cost panels |
| State checkpoint | resumable runtime state | time-travel and crash recovery panels |
| AER | intent, observation, inference, evidence, confidence | reasoning-provenance pane and cross-run behavioral analytics |
| Local process state | PID, children, ports, files, git | abtop-like fleet health pane |
| Multimodal evidence | screenshots, DOM, audio/video, terminal output | synchronized evidence viewer |

### 4.2 Trajectory and agent visualization papers

| Work | Contribution | Monitoring lesson |
|---|---|---|
| [Agent Trajectory Explorer](https://ojs.aaai.org/index.php/AAAI/article/view/35350) | Visualizes and supports feedback on agent trajectories [AAAI page](https://ojs.aaai.org/index.php/AAAI/article/view/35350) | Human feedback needs navigable trajectories, not raw logs. |
| [ReTrace](https://arxiv.org/pdf/2511.11187) | Structures raw reasoning traces and renders Space-Filling Nodes and Sequential Timeline views [ReTrace paper text](https://arxiv.org/pdf/2511.11187) | Reasoning traces need hierarchy plus chronological access. |
| [AgentGraph](https://ojs.aaai.org/index.php/AAAI/article/view/42393) | Trace-to-graph platform for interactive analysis and robustness testing [AAAI page](https://ojs.aaai.org/index.php/AAAI/article/view/42393) | Agent traces can become graph objects for robustness analysis. |
| [AgentSeer](https://ojs.aaai.org/index.php/AAAI/article/view/42392) | Visualizes and evaluates temporal actions in agentic systems [AAAI page](https://ojs.aaai.org/index.php/AAAI/article/view/42392) | Temporal action graphs are a natural split-view complement to span waterfalls. |
| [InconLens](https://arxiv.org/pdf/2603.28106) | Cross-run behavior analysis using information nodes per search result [arXiv PDF](https://arxiv.org/pdf/2603.28106) | Monitoring should compare runs, not only inspect one run. |

### 4.3 Reasoning trace visualization

ReTrace identifies a real UX problem: raw reasoning traces can be verbose and cognitively demanding, with LRMs generating very long text sequences [ReTrace paper text](https://arxiv.org/pdf/2511.11187). It proposes a pipeline that structures raw reasoning text using a reasoning taxonomy and renders two interactive visualizations: a hierarchical space-filling layout and a sequential timeline [ReTrace paper text](https://arxiv.org/pdf/2511.11187). ReasoningLens makes the same point at product level: long-form CoT is useful but debugging a 10,000-token trace is painful, so it separates macro planning from micro execution and adds agentic diagnosis with rolling summary memory and tool-augmented verification [ReasoningLens README](https://raw.githubusercontent.com/icip-cas/ReasoningLens/main/README.md).

**Design rule.** A split-view monitor should not dump chain-of-thought text. It should expose **structured reasoning summaries, evidence pointers, verification events, and user-visible deltas**. Full raw reasoning may be unavailable, unsafe, or unfaithful; AER-style intent/observation/inference fields are a cleaner abstraction [AER paper text](https://www.arxiv.org/pdf/2603.21692).

---

## 5. What To Monitor

| Signal family | Concrete signals | Source layer | Failure detected |
|---|---|---|---|
| Session fleet | active sessions, runtime, project, current task | local files/processes | abandoned or duplicated agents |
| Token/context | input/output tokens, context window %, compaction events | runtime logs, OTel spans | context cliff and memory loss |
| Quota/rate limits | per-provider quota, wait time, retry backoff | runtime/provider metadata | stalled multi-agent work |
| Tool execution | tool name, args hash, duration, result, error | spans/events | tool-loop failures and bad actions |
| Cost/latency | per-span cost, p50/p95/p99 latency | trace store | runaway expense or slow bottlenecks |
| Memory | read/write/evict events, memory tier, hit count | agent memory layer | stale or poisoned memory |
| Subagents | spawn, delegation, authority, message flow | team runtime | orphaned or conflicting agents |
| OS side effects | child processes, open ports, file handles | local OS | orphan servers and leaked resources |
| Workspace state | git diff/status, file attention heatmap | VCS and editor state | silent mutation risk |
| Browser/GUI | DOM, screenshot, click target, window state | browser/OS harness | visual grounding errors |
| Multimodal evidence | image/audio/video frames, OCR, transcript | modality tools | modality drift or injection |
| Safety | policy gates, permission decisions, escalation | guardrail layer | harmful or unauthorized actions |
| Eval/SLO | eval link, judge verdict, SLO breach | eval pipeline | production quality regression |

This table extends the local ops stack: `264` defines OTel-shape tracing and typed events; `265` turns traces into eval feedback; `268` closes the observability/evaluation/SRE loop; `302` adds multimodal overlays; `277` supplies the UX split-pane pattern.

### 5.1 Views that matter

| View | Primary question | Best source systems |
|---|---|---|
| Process table | Which agents are alive and what are they consuming? | `abtop`, local process state |
| Session tabs | Which agent sessions are active across projects? | `abtop`, Agent Flow |
| Trace waterfall | Where did time/cost go? | Langfuse, Phoenix, LangSmith, OTel backends |
| Graph/DAG | How did agents, tools, and subagents branch? | Agent Flow, AgentGraph, AgentViz |
| Replay timeline | What happened in chronological order? | AgenticLens, ReTrace, Phoenix |
| Tool I/O inspector | What did a tool receive and return? | LangSmith, Langfuse, Phoenix, AgenticLens |
| Context/memory diff | What changed in memory or working state? | AER-like record, memory store |
| Multimodal evidence pane | What did the agent see/hear/read at that step? | screenshots, DOM, OCR, audio transcript, video frame index |
| Anomaly panel | What is unusual across runs? | InconLens-style cross-run analysis, SLO monitor |
| SLO dashboard | Is production quality within budget? | `268` operations loop, eval pipelines |

### 5.2 Reasoning from all multimodal data

A **Multimodal Agent Execution Record** should align heterogeneous evidence into a single timeline:

```text
step_id
  time_range
  agent_id / subagent_id
  local_state: pid, cwd, git_ref, child_pids, open_ports
  text_state: prompt_summary, response_summary, tool_call_summary
  reasoning_state: intent, observation, inference, confidence, evidence_refs
  tool_state: tool_name, args_hash, result_hash, duration, cost
  visual_state: screenshot_ref, DOM_ref, OCR_text, clicked_element
  audio_state: transcript_ref, speaker, confidence, timestamp
  video_state: clip_ref, frame_range, sampled_frames, temporal_summary
  memory_state: reads, writes, evictions, retrieved_ids
  safety_state: permission_decision, policy_gate, escalation_code
  eval_state: judge_verdict, rubric_id, SLO_link
```

The core research move is **late-bound synchronization**: keep raw artifacts in modality-specific stores, but use stable refs inside a compact execution record. That preserves privacy and storage efficiency while still enabling split-view replay.

---

## 6. Benchmark Landscape For Monitoring

| Benchmark / domain | Why it matters for monitoring | Missing monitoring layer |
|---|---|---|
| SWE-bench / coding agents | real code mutation and terminal/tool loops | local process, git diff, test/eval linkage |
| OSWorld | real computer tasks with screenshots and OS state | screenshot/action/process synchronized replay |
| WebArena / BrowserGym | web task trajectories | DOM/screenshot/tool-call alignment |
| GAIA / deep research | tool-rich long-horizon reasoning | evidence chain and citation provenance |
| tau-bench / support agents | policy plus tool reliability | SLO and policy-violation panels |
| AgentDojo / prompt injection | indirect prompt injection under tools | safety events tied to memory/tool provenance |
| MultiAgentBench / MAST | multi-agent coordination failures | delegation graph and failure taxonomy overlay |
| Production traces | real incidents, cost, latency, user intervention | benchmarkable anonymized execution record |

The monitoring benchmark gap is not another task benchmark. It is a **debuggability benchmark**: given a failed agent run, can a human operator using a split-view tool diagnose root cause faster and more accurately than with raw logs or a conventional trace waterfall?

---

## 7. Deep Comparison: Tool Types

| Type | Example | Unit of observation | Best operator question | Research limitation |
|---|---|---|---|---|
| Local TUI monitor | `abtop` | process/session | "What is alive and risky right now?" | low semantic depth |
| Live event visualizer | Agent Flow | session event stream | "How is this agent branching?" | runtime-specific schemas |
| Log replay debugger | AgenticLens | JSONL events | "What happened step by step?" | offline or semi-live |
| Reasoning visualizer | ReTrace, ReasoningLens | reasoning trace | "What strategy did the model follow?" | raw reasoning may be unavailable/unfaithful |
| Observability platform | Langfuse, Phoenix, LangSmith | spans/traces | "Where did cost/time/error happen?" | less local process context |
| Evaluation platform | Braintrust, Weave, LangSmith/Phoenix evals | datasets/scores | "Did quality improve?" | not live cockpit by itself |
| OTel instrumentation | OpenLLMetry, OTel GenAI | standard spans/events/metrics | "Can I export this anywhere?" | UI left to consumers |
| Multimodal record | proposed MAER | refs to text/tool/visual/audio/video/local state | "What did the agent perceive, infer, and mutate?" | requires new schema and benchmark |

---

## 8. Next-Paper Ideas

### 8.1 `AgentSplitViewBench`

**Claim.** Agent monitoring tools should be evaluated by diagnostic performance, not only by feature lists.

| Component | Design |
|---|---|
| Task | Given failed agent runs, identify root cause, responsible step, and likely repair. |
| Domains | coding agents, browser agents, OSWorld-style GUI agents, research agents, multi-agent workflows. |
| Conditions | raw logs, conventional trace waterfall, split-view monitor, split-view plus AER. |
| Metrics | diagnosis accuracy, time-to-root-cause, false blame rate, repair quality, cognitive load, confidence calibration. |
| Baselines | `abtop`-style process view, Langfuse/Phoenix trace view, AgenticLens/Agent Flow replay, raw JSONL logs. |
| First experiment | 30 curated failed coding-agent sessions with injected failures: context overflow, wrong tool, orphan server, poisoned memory, bad git mutation, rate-limit stall. |
| Publishability | Strong because it turns UI/observability into a measurable agent-engineering benchmark. |

### 8.2 `Multimodal Agent Execution Record`

**Claim.** AER should be extended from text/tool reasoning provenance into multimodal agent operations.

| Component | Design |
|---|---|
| Schema | Step-level records with refs to text, tool, screenshot, DOM, terminal, audio, video, memory, safety, eval, and local process state. |
| Key abstraction | `evidence_ref` points to modality artifacts; the core record stays compact. |
| Experiments | OSWorld + BrowserGym + coding-agent runs with synchronized screenshots, DOM, terminal output, and file diffs. |
| Metrics | reconstruction fidelity, storage overhead, cross-run query accuracy, human debugging improvement. |
| Baselines | OTel spans only, screenshots only, JSONL logs only, AER text-only. |
| Risk | Privacy and prompt leakage if raw modalities are stored without redaction. |

### 8.3 `Agent Cockpit SLOs`

**Claim.** Agent cockpit design should be driven by SLO breach detection.

| SLO | Split-view signal |
|---|---|
| Cost budget | per-agent token and dollar gauges |
| Context safety | context window %, compaction, memory write/read alerts |
| Latency | span waterfall and slow tool panels |
| Quality | eval verdict and judge drift panel |
| Safety | policy gate, permission, injection, escalation panel |
| Resource hygiene | orphan process/port/file handle panel |
| Human control | pending approvals and intervention history |

---

## 9. Recommended Research Roadmap

1. **Build a corpus.** Collect 100-300 failed agent sessions from coding, browser, and GUI tasks. Store raw logs, traces, screenshots/DOM where available, local process data, and human root-cause labels.
2. **Define MAER.** Implement a compact execution record with `intent`, `observation`, `inference`, `evidence_refs`, `tool_refs`, `local_refs`, `memory_refs`, `safety_refs`, and `eval_refs`.
3. **Build three UIs.** Raw log baseline, conventional trace waterfall, and split-view cockpit with graph/timeline/process/evidence panels.
4. **Run human study.** Measure diagnosis accuracy, time, confidence calibration, and cognitive load.
5. **Ablate views.** Remove process table, remove evidence pane, remove graph, remove AER, remove SLO panel. Measure which panes matter.
6. **Publish benchmark and schema.** The paper contribution is not just a tool; it is the benchmark and data model that make monitoring measurable.

---

## 10. Final Takeaways

1. **`abtop` is the seed, not the destination.** Its local read-only monitoring model is important because production agent operators need a cockpit, not only a trace database [abtop README](https://raw.githubusercontent.com/graykode/abtop/main/README.md).
2. **Observability platforms solved traces, not full operator cognition.** Langfuse, Phoenix, LangSmith, Helicone, Weave, Braintrust, and OpenLLMetry provide strong trace/eval/instrumentation layers, but the split-view problem spans process state, semantic spans, reasoning provenance, and multimodal evidence [Langfuse docs](https://langfuse.com/docs/observability/overview) [Phoenix docs](https://arize.com/docs/phoenix/tracing/llm-traces-1) [OpenLLMetry README](https://raw.githubusercontent.com/traceloop/openllmetry/main/README.md).
3. **The missing primitive is a multimodal execution record.** AER gives the text/reasoning core; the next step is adding refs to screenshots, DOM, terminal output, audio/video, file diffs, memory events, safety events, and local process state [AER paper](https://arxiv.org/abs/2603.21692v1).
4. **The missing benchmark is diagnosability.** Agent monitoring should be judged by whether humans can diagnose failed runs faster and more accurately, not by whether a UI looks rich.
5. **Best next paper:** `AgentSplitViewBench: Measuring Human Debugging Performance for Multimodal AI Agent Execution Records`.

---

## 11. Sources

- [graykode/abtop](https://github.com/graykode/abtop)
- [abtop README](https://raw.githubusercontent.com/graykode/abtop/main/README.md)
- [GitHub API: graykode/abtop](https://api.github.com/repos/graykode/abtop)
- [patoles/agent-flow](https://github.com/patoles/agent-flow)
- [Agent Flow README](https://raw.githubusercontent.com/patoles/agent-flow/main/README.md)
- [GitHub API: patoles/agent-flow](https://api.github.com/repos/patoles/agent-flow)
- [jayparikh/agentviz](https://github.com/jayparikh/agentviz)
- [GitHub API: jayparikh/agentviz](https://api.github.com/repos/jayparikh/agentviz)
- [amitmishrg/agenticlens](https://github.com/amitmishrg/agenticlens)
- [AgenticLens README](https://raw.githubusercontent.com/amitmishrg/agenticlens/main/README.md)
- [icip-cas/ReasoningLens](https://github.com/icip-cas/ReasoningLens)
- [ReasoningLens README](https://raw.githubusercontent.com/icip-cas/ReasoningLens/main/README.md)
- [eholt723/traceagent](https://github.com/eholt723/traceagent)
- [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [OpenTelemetry GenAI agent spans](http://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/)
- [OpenTelemetry MCP semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/mcp)
- [LangSmith observability docs](https://docs.smith.langchain.com/observability)
- [Langfuse observability docs](https://langfuse.com/docs/observability/overview)
- [Arize Phoenix tracing docs](https://arize.com/docs/phoenix/tracing/llm-traces-1)
- [Helicone GitHub](https://github.com/Helicone/helicone)
- [OpenLLMetry README](https://raw.githubusercontent.com/traceloop/openllmetry/main/README.md)
- [Weave README](https://raw.githubusercontent.com/wandb/weave/master/README.md)
- [Braintrust AutoEvals README](https://raw.githubusercontent.com/braintrustdata/autoevals/main/README.md)
- [Reasoning Provenance for Autonomous AI Agents](https://arxiv.org/abs/2603.21692v1)
- [ReTrace: Interactive Visualizations for Reasoning Traces of Large Reasoning Models](https://arxiv.org/pdf/2511.11187)
- [InconLens](https://arxiv.org/pdf/2603.28106)
- [Agent Trajectory Explorer](https://ojs.aaai.org/index.php/AAAI/article/view/35350)
- [AgentGraph](https://ojs.aaai.org/index.php/AAAI/article/view/42393)
- [AgentSeer](https://ojs.aaai.org/index.php/AAAI/article/view/42392)
