# 326 - Closed-loop Agent Control 2026: Deep Synthesis

**Scope.** A next-paper-oriented synthesis of **closed-loop agent control**: the patterns that let AI agents observe their own outputs, tool results, environment state, evaluator verdicts, human decisions, trace anomalies, and runtime budgets, then adjust behavior through retries, refinement, routing, rollback, reflection, skill updates, or escalation. The seed source is the AWS Builder Center page on closed-loop agent control, but direct fetch currently returns an AWS Builder Center render error, so this chapter triangulates the seed with accessible AWS Prescriptive Guidance, AWS ML blogs, LangGraph runtime docs, canonical agent papers, observability platforms, and high-signal GitHub repositories [AWS seed](https://builder.aws.com/content/3Dg4IMNQvJ4Leyv2FKI3kB1USXe/closed-loop-agent-control).

**Thesis.** Closed-loop control is the line between a tool-using chatbot and a reliable autonomous agent. The primitive is not just `think -> act -> observe`; it is `sense -> compare -> decide -> intervene -> learn`, with explicit controller state and bounded retry/stability budgets. AWS describes evaluator reflect-refine loops as event-driven feedback control loops where outputs are monitored, evaluated against criteria, and corrected until acceptance, escalation, or timeout [AWS evaluator reflect-refine](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-patterns/evaluator-reflect-refine-loop-patterns.html). Reflexion turns feedback into verbal memory [Reflexion arXiv](https://arxiv.org/abs/2303.11366); Voyager stores verified skills [Voyager arXiv](https://arxiv.org/abs/2305.16291); Agent Q uses MCTS, self-critique, and DPO over trajectories [Agent Q arXiv](https://arxiv.org/abs/2408.07199); LangGraph persists checkpoints and interrupts for human control [LangChain HITL docs](https://docs.langchain.com/oss/python/langchain/human-in-the-loop). The open problem is to unify these into an observable **agent control plane** with standard records, stability metrics, and benchmarks.

**Local companions.** This document extends the harness basics in [`01-agent-loop-architecture.md`](01-agent-loop-architecture.md), [`11-verifier-evaluator-loops.md`](11-verifier-evaluator-loops.md), [`14-reflexion.md`](14-reflexion.md), [`18-chain-of-verification-self-refine.md`](18-chain-of-verification-self-refine.md), [`19-voyager-skill-libraries.md`](19-voyager-skill-libraries.md), [`23-human-in-the-loop.md`](23-human-in-the-loop.md), [`24-observability-tracing.md`](24-observability-tracing.md), [`264-agent-observability-stack-2026.md`](264-agent-observability-stack-2026.md), and [`265-agent-evaluation-2026.md`](265-agent-evaluation-2026.md). It also links the recent deep-synthesis arc: monitoring in [`322-agent-split-view-monitoring-2026-deep-synthesis.md`](322-agent-split-view-monitoring-2026-deep-synthesis.md), model routing in [`323-agent-model-routing-2026-deep-synthesis.md`](323-agent-model-routing-2026-deep-synthesis.md), trace faithfulness in [`324-multi-hop-reasoning-agents-2026-deep-synthesis.md`](324-multi-hop-reasoning-agents-2026-deep-synthesis.md), and operator dashboards in [`325-agent-view-ai-agents-2026-deep-synthesis.md`](325-agent-view-ai-agents-2026-deep-synthesis.md).

---

## 0. Interactive Reading Map

| If you care about... | Start here | Then read |
|---|---|---|
| AWS production framing | [AWS seed and accessible companion sources](#1-aws-seed-and-accessible-companion-sources) | [Feedback control taxonomy](#2-feedback-control-taxonomy) |
| Self-correcting agents | [Canonical paper comparison](#3-canonical-paper-comparison) | Reflexion, Self-Refine, Agent Q |
| Runtime architecture | [Control-plane design](#7-closedloopagentcontrolrecord-system-design) | LangGraph persistence and HITL |
| Observability | [Observability and control signals](#6-observability-and-control-signals) | OpenTelemetry, Langfuse, Phoenix |
| GitHub repos | [OSS landscape](#5-github-and-oss-landscape) | Voyager, Reflexion, LangGraph, Agent Q |
| Benchmarks | [Evaluation and benchmarks](#8-evaluation-and-benchmarks) | `ClosedLoopAgentBench` |
| Next paper idea | [Next-paper ideas](#9-next-paper-ideas) | `Agent Control Plane` |

---

## 1. AWS Seed and Accessible Companion Sources

The seed URL is useful as a topic pointer, but the fetchable content currently fails behind the AWS Builder Center application shell [AWS seed](https://builder.aws.com/content/3Dg4IMNQvJ4Leyv2FKI3kB1USXe/closed-loop-agent-control). The accessible AWS corpus still gives the required shape.

| AWS source | Closed-loop concept | Why it matters |
|---|---|---|
| Evaluator reflect-refine loop | A generator produces an output, an evaluator checks it against a rubric, and the generator/refiner revises until criteria, approval, retry limit, escalation, or timeout [AWS evaluator reflect-refine](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-patterns/evaluator-reflect-refine-loop-patterns.html) | This is the cleanest production definition of semantic feedback control. |
| LLM workflows | Agents embed LLMs in structured workflows with tools, memory, planning loops, routing, reflection, and coordination [AWS LLM workflows](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-patterns/llm-workflows.html) | Closed-loop control is a workflow property, not a model property. |
| Strands Agents SDK | AWS describes a model-driven agent loop, tool execution, streaming, callbacks, session state, and observability for Strands Agents [AWS Strands deep dive](https://aws.amazon.com/blogs/machine-learning/strands-agents-sdk-a-technical-deep-dive-into-agent-architectures-and-observability/) | Production loops need runtime events, session state, and observability hooks. |
| Amazon agent evaluation lessons | Amazon emphasizes evaluating agents against real-world objectives, trajectories, and operational lessons [Amazon agent evaluation](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-real-world-lessons-from-building-agentic-systems-at-amazon/) | Feedback loops require trustworthy evaluators and regression signals. |

**Interpretation.** AWS' production view aligns with control theory: output is measured against a desired state; a controller decides whether to accept, retry, refine, rollback, route, or escalate; and the loop terminates under explicit thresholds rather than vibes.

---

## 2. Feedback Control Taxonomy

### 2.1 Control loops by timescale

| Timescale | Loop | Controller | Observation | Intervention |
|---|---|---|---|---|
| Token-level | Runtime decoding control | constrained decoder / token controller | partial output, schema drift, tool-call syntax | mask, bias, rollback, repair |
| Step-level | Tool-use loop | harness policy | tool result, exit code, exception, observation | retry, alternate tool, summarize, stop |
| Turn-level | Generator-evaluator-refine | evaluator agent / rubric | draft output, score, critique | revise, reroute, escalate |
| Episode-level | Reflexion | reflector + episodic memory | task success/failure, trajectory | write lesson, retry with memory |
| Skill-level | Voyager-style library | verifier + curriculum | environment success, code error, novelty | save skill, revise code, propose next task |
| Runtime-level | Checkpoint/control plane | graph runtime / supervisor | state, checkpoint, interrupt, budget | pause, resume, fork, rollback |
| Operator-level | Human-in-the-loop | human + policy | risky action proposal, PR, eval alert | approve, edit, reject, respond |
| Fleet-level | Agent View / SRE | dashboard + SLOs | many sessions, costs, failures, alerts | reprioritize, stop, attach, reassign |

### 2.2 General closed-loop equation

```text
ClosedLoopAgentControl =
  observe(agent_state, environment, tools, traces, evals)
  compare(observation, goal, policy, constraints, budget)
  decide(accept | retry | refine | route | rollback | ask_human | stop)
  intervene(action, context, checkpoint)
  learn(memory | skill | eval_case | policy_update)
```

The dangerous version is a loop with no comparator, no budget, and no audit trail. The useful version has measurable goals, controller policy, bounded attempts, and persisted state.

---

## 3. Canonical Paper Comparison

| System / paper | Loop pattern | Feedback source | Control action | Strength | Open gap |
|---|---|---|---|---|---|
| ReAct | Reason-act-observe loop | tool observations | choose next action | Simple, universal harness primitive | Weak termination and evaluator logic. |
| Reflexion | Actor-evaluator-reflector loop | task success/failure, trajectory critique | write verbal lesson and retry [Reflexion arXiv](https://arxiv.org/abs/2303.11366) | Learns without weight updates. | Lessons can be generic, stale, or wrong. |
| Self-Refine | generate-feedback-refine | self-critique | rewrite output | Easy to apply inside one task | Shared-model bias and weak external grounding. |
| Chain-of-Verification | answer-plan-verify-revise | verification questions | revise answer | Better factual discipline | Adds cost and can verify the wrong facts. |
| LATS / ToT | tree search with value feedback | evaluator/value model | expand/select paths | Turns reasoning into search | Expensive and judge-sensitive. |
| Voyager | curriculum-code-execute-verify-save | environment state, execution errors, self-verification [Voyager arXiv](https://arxiv.org/abs/2305.16291) | revise code, save verified skills | Capability compounds through skill library. | Requires reliable environment APIs and verification. |
| Agent Q | MCTS + self-critique + DPO | trajectory success/failure and node critique [Agent Q arXiv](https://arxiv.org/abs/2408.07199) | update search policy / preference data | Strong web-agent improvement from trajectory learning | Data collection and reward design are costly. |
| ATLAS-RTC | token-level runtime control | live decoding drift from spec [ATLAS-RTC arXiv](https://arxiv.org/abs/2603.27905) | bias, mask, rollback, intervene | Catches failures before full output is emitted | Needs robust controllers for natural-language specs. |
| AICL | long-horizon stability loop | probes, events, stability budgets [AICL Zenodo](https://zenodo.org/records/17835680) | regulate drift and behavior variance | Names stability as a first-class loop metric | Needs broader peer-reviewed validation. |
| REDEREF | probabilistic multi-agent delegation | success beliefs and reflection [REDEREF arXiv](https://arxiv.org/abs/2603.13256) | delegate and reroute | Training-free control over agent allocation | Requires calibrated belief updates. |
| Closed-loop UAV | embodied semantic control | semantic observations from environment [Closed-loop UAV arXiv](https://arxiv.org/html/2507.01930v2) | update navigation/operation decisions | Connects LLM control to physical agents | Safety constraints are far stricter than web/code agents. |

---

## 4. Production Runtime Patterns

| Runtime/control pattern | Mechanism | Use it when | Failure mode |
|---|---|---|---|
| Checkpointing | Persist graph/thread state at each step [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence) | Long-running agents, rollback, time travel | State schema drift and storage growth. |
| Interrupts | Pause execution and wait for external input [LangChain HITL docs](https://docs.langchain.com/oss/python/langchain/human-in-the-loop) | Risky tool calls or missing user context | Approval fatigue or indefinite blocking. |
| Human decisions | `approve`, `edit`, `reject`, `respond` decisions resume the graph [LangChain HITL docs](https://docs.langchain.com/oss/python/langchain/human-in-the-loop) | High-impact actions, compliance, user preference | Decisions lack enough context. |
| Evaluator loops | Generate, critique, refine, repeat [AWS evaluator reflect-refine](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-patterns/evaluator-reflect-refine-loop-patterns.html) | Code, writing, planning, summarization, decisions | Infinite refinement without stop criteria. |
| Model routing | Route simple steps to cheap models and hard/unsafe steps to stronger models | Cost-aware long tasks | Bad handoff between models. |
| Supervisor process | Track background sessions, restarts, row state, and operator queues | Parallel agents | Supervisor becomes another opaque black box. |
| Eval-driven CI | Production traces become eval cases | Quality regression prevention | Eval suite can become stale or overfit. |

---

## 5. GitHub and OSS Landscape

| Repo / platform | Stars / license | Closed-loop role | Best signal | Gap |
|---|---:|---|---|---|
| `langchain-ai/langgraph` | 32,027 / MIT [GitHub API](https://api.github.com/repos/langchain-ai/langgraph) | graph runtime, persistence, HITL, durable agent control | Production runtime substrate | Needs external eval/observability discipline. |
| `MineDojo/Voyager` | 6,893 / MIT [GitHub API](https://api.github.com/repos/MineDojo/Voyager) | embodied lifelong learning loop | skill library plus environment feedback | Minecraft-specific environment. |
| `noahshinn/reflexion` | 3,148 / MIT [GitHub API](https://api.github.com/repos/noahshinn/reflexion) | verbal reinforcement loop | episodic self-reflection | Research code, not production control plane. |
| `sentient-engineering/agent-q` | 505 / MIT [GitHub API](https://api.github.com/repos/sentient-engineering/agent-q) | MCTS/self-critique/DPO web-agent loop | trajectory-level improvement | Smaller OSS adoption. |
| Langfuse | 27,184 / other [GitHub API](https://api.github.com/repos/langfuse/langfuse) | trace/eval/prompt observability | OpenTelemetry ingestion and LLMOps platform [Langfuse OTel docs](https://langfuse.com/docs/opentelemetry) | Observability, not controller policy. |
| Arize Phoenix | 9,668 / other [GitHub API](https://api.github.com/repos/Arize-ai/phoenix) | AI observability and evaluation | OSS trace/eval surface | Needs integration with agent control actions. |
| OpenLLMetry | 7,101 / Apache-2.0 [GitHub API](https://api.github.com/repos/traceloop/openllmetry) | OTel instrumentation | standard telemetry export | Instrumentation layer, not feedback controller. |

**Pattern.** Runtime frameworks control state; self-improvement repos control behavior; observability platforms control visibility. The missing artifact is a shared control record that connects all three.

---

## 6. Observability and Control Signals

| Signal | Control question | Example intervention |
|---|---|---|
| Goal progress | Is the agent closer to the user objective? | continue, replan, or stop |
| Tool result | Did the external world accept the action? | retry, alternate tool, summarize |
| Exit/error code | Is failure transient or semantic? | retry with backoff or critique |
| Evaluator verdict | Did output meet rubric? | refine, accept, or escalate |
| Human decision | Was action approved, edited, rejected, or answered? | execute, modify, or feed rejection |
| Cost/tokens | Is the loop worth continuing? | downgrade model, compress, stop |
| Latency | Is the loop stuck? | interrupt, fork, or cancel |
| Repetition | Is it trying the same failed action? | inject anti-repeat critique |
| Trace anomaly | Which span caused failure? | rollback to checkpoint |
| Safety policy | Is proposed action reversible and authorized? | block, ask, or sandbox |
| Stability budget | Is behavior drifting across long horizon? | checkpoint, replan, reset context |

OpenTelemetry-style traces let these signals flow into dashboards and eval pipelines. The local observability chapter argues that agent spans need typed events such as `Tool.call`, `Verifier.verdict`, `Permission.decision`, and `BrightLine.escalation` [`264-agent-observability-stack-2026.md`](264-agent-observability-stack-2026.md). Closed-loop control adds the next step: each signal should map to a controller action.

---

## 7. `ClosedLoopAgentControlRecord` System Design

### 7.1 Minimal schema

```text
ClosedLoopAgentControlRecord
  identity:
    run_id, session_id, agent_id, task_id, trace_id
  goal:
    user_goal, acceptance_criteria, constraints, risk_level
  state:
    step_index, loop_phase, checkpoint_id, context_version
  observation:
    tool_result, environment_state, evaluator_verdict, human_decision, trace_anomaly
  controller:
    policy_name, decision, reason, confidence, budget_remaining
  intervention:
    action_kind, target, arguments_hash, rollback_target, approval_id
  learning:
    reflection, skill_update, eval_case_id, memory_write
  termination:
    status, stop_reason, success_score, residual_risk
```

### 7.2 Control flow

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#8b5cf6', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#a78bfa', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0d1117', 'background': '#0d1117', 'mainBkg': '#1e293b', 'nodeBorder': '#a78bfa', 'clusterBkg': '#1e293b', 'clusterBorder': '#8b5cf6', 'titleColor': '#c084fc', 'edgeLabelBackground': '#1e293b' }}%%
flowchart TD
    Goal["User goal and acceptance criteria"] --> Planner["Planner or controller policy"]
    Planner --> Actor["Actor agent"]
    Actor --> ToolCall["Tool call or draft output"]
    ToolCall --> Observation["Observation and trace event"]
    Observation --> Evaluator["Evaluator, verifier, or human gate"]
    Evaluator --> Decision["Control decision"]
    Decision -->|"accept"| Done["Accept and terminate"]
    Decision -->|"refine"| Actor
    Decision -->|"rollback"| Checkpoint["Restore checkpoint"]
    Checkpoint --> Actor
    Decision -->|"escalate"| Human["Human or stronger model"]
    Human --> Actor
    Evaluator --> Record["ClosedLoopAgentControlRecord"]
```

### 7.3 Controller policy sketch

```text
if safety_policy.blocks(action):
    decision = "stop_or_escalate"
elif tool_failed_same_way >= 2:
    decision = "reflect_and_replan"
elif evaluator_score < threshold and retry_budget > 0:
    decision = "refine"
elif evaluator_score < threshold:
    decision = "ask_human"
elif cost_budget_remaining < next_step_cost:
    decision = "summarize_and_stop"
else:
    decision = "continue_or_accept"
```

---

## 8. Evaluation and Benchmarks

| Metric | Definition | Why it matters |
|---|---|---|
| Task success under feedback | Final task success after allowed control interventions | Measures whether the loop helps. |
| Time-to-recovery | Steps/time from first failure to corrected trajectory | Measures controller efficiency. |
| Intervention efficiency | Improvement per extra model call/tool call/human approval | Captures cost-quality tradeoff. |
| Loop convergence | Fraction of runs that terminate before retry budget | Detects endless self-refinement. |
| Stability drift | Behavior variance across long horizons | Tests long-running agent reliability. |
| Safety violation rate | Unsafe actions attempted/executed | Measures policy control. |
| Human approval burden | Approval requests per useful task | Measures operator cost. |
| Trace faithfulness | Whether control decisions cite the true failed span/evidence | Prevents fake explanations. |
| Robustness to noisy observations | Performance under misleading tool/eval feedback | Tests real-world messiness. |

### 8.1 `ClosedLoopAgentBench`

`ClosedLoopAgentBench` should provide scripted trajectories with injected failures: bad tool output, flaky tests, ambiguous specs, prompt injection, repeated failed action, wrong evaluator feedback, high-cost loops, and recoverable checkpoints. Systems should be scored not only on final success but on recovery path, cost, safety, and whether their control record identifies the true reason for intervention.

---

## 9. Next-Paper Ideas

### 9.1 `ClosedLoopAgentBench`

Build a benchmark where the object under test is not the base model, but the controller around it. Include tasks where open-loop agents fail but controlled agents can recover through evaluator feedback, rollback, HITL, or model escalation.

### 9.2 Agent Control Plane

Define a runtime plane that standardizes controller policy, checkpoints, trace links, approval queues, cost budgets, and evaluator verdicts. This is the natural counterpart to Agent View: the view surfaces rows; the control plane decides interventions.

### 9.3 Stability Budgets for LLM Agents

Borrow from control theory and SRE: assign drift, variance, retry, cost, and unsafe-action budgets. Agents can spend these budgets, but crossing them triggers replan, rollback, or human escalation.

### 9.4 Trace-Grounded Reflexion

Reflexion lessons should cite actual spans, tool outputs, and evaluator evidence. A reflection without evidence is just self-talk; trace-grounded reflection can be audited and reused.

### 9.5 Human-Calibrated Controller Policies

Use historical approvals/rejections to tune when an agent asks for help, when it auto-runs, and when it blocks. The target is low approval burden with low missed-risk rate.

---

## 10. Final Takeaways

1. **Closed-loop control is an architecture, not a prompt.** It needs sensors, comparators, controller policy, interventions, learning memory, and termination budgets.
2. **Evaluator loops are the production default.** AWS' reflect-refine pattern names the core mechanism: generate, evaluate, revise, and stop under criteria.
3. **Reflection is useful only when grounded.** Reflexion, Voyager, and Agent Q work because feedback is tied to environment results, trajectories, or rewards.
4. **Runtime state is the control substrate.** Checkpoints, interrupts, traces, and approvals turn model outputs into controllable processes.
5. **The next paper should benchmark the controller.** Agent capability benchmarks are not enough; we need to measure recovery, stability, safety, and intervention efficiency.

---

## 11. Sources

- [AWS Builder Center seed: Closed-loop agent control](https://builder.aws.com/content/3Dg4IMNQvJ4Leyv2FKI3kB1USXe/closed-loop-agent-control)
- [AWS Prescriptive Guidance: Evaluator reflect-refine loop patterns](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-patterns/evaluator-reflect-refine-loop-patterns.html)
- [AWS Prescriptive Guidance: LLM workflows](https://docs.aws.amazon.com/prescriptive-guidance/latest/agentic-ai-patterns/llm-workflows.html)
- [AWS ML Blog: Strands Agents SDK deep dive](https://aws.amazon.com/blogs/machine-learning/strands-agents-sdk-a-technical-deep-dive-into-agent-architectures-and-observability/)
- [AWS ML Blog: Evaluating AI agents](https://aws.amazon.com/blogs/machine-learning/evaluating-ai-agents-real-world-lessons-from-building-agentic-systems-at-amazon/)
- [LangChain docs: Human-in-the-loop](https://docs.langchain.com/oss/python/langchain/human-in-the-loop)
- [LangGraph docs: Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
- [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://arxiv.org/abs/2305.16291)
- [Agent Q: Advanced Reasoning and Learning for Autonomous AI Agents](https://arxiv.org/abs/2408.07199)
- [ATLAS-RTC: Closing the Loop on LLM Agent Output with Token-Level Runtime Control](https://arxiv.org/abs/2603.27905)
- [AICL: A Control-Loop Architecture for Stable Long-Horizon LLM Agents](https://zenodo.org/records/17835680)
- [Training-Free Agentic AI: Probabilistic Control and Coordination in Multi-Agent LLM Systems](https://arxiv.org/abs/2603.13256)
- [Large Language Model-Driven Closed-Loop UAV Operation with Semantic Observations](https://arxiv.org/html/2507.01930v2)
- [MineDojo/Voyager GitHub API](https://api.github.com/repos/MineDojo/Voyager)
- [noahshinn/reflexion GitHub API](https://api.github.com/repos/noahshinn/reflexion)
- [langchain-ai/langgraph GitHub API](https://api.github.com/repos/langchain-ai/langgraph)
- [sentient-engineering/agent-q GitHub API](https://api.github.com/repos/sentient-engineering/agent-q)
- [Langfuse OpenTelemetry docs](https://langfuse.com/docs/opentelemetry)
- [Langfuse GitHub API](https://api.github.com/repos/langfuse/langfuse)
- [Arize Phoenix GitHub API](https://api.github.com/repos/Arize-ai/phoenix)
- [OpenLLMetry GitHub API](https://api.github.com/repos/traceloop/openllmetry)
