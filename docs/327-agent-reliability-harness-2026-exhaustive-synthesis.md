# 327 - Agent Reliability Harness 2026: Exhaustive Synthesis

**Scope.** This chapter synthesizes the paper and GitHub landscape around an **Agent Reliability Harness**: the engineering layer that makes AI agents measurable, repeatable, stress-testable, controllable, observable, and auditable before they are trusted with production actions. It extends the local chapters on [agent evaluation](265-agent-evaluation-2026.md), [agent observability](264-agent-observability-stack-2026.md), [agent security](273-agent-security-synthesis-2026.md), [agent split-view monitoring](322-agent-split-view-monitoring-2026-deep-synthesis.md), [agent view](325-agent-view-ai-agents-2026-deep-synthesis.md), and [closed-loop agent control](326-closed-loop-agent-control-2026-deep-synthesis.md).

**Thesis.** The next useful open-source project and paper idea is not another personal assistant. It is a **reliability harness** that turns agent behavior into a controlled experiment: run the same task many times, perturb the input and environment, inject realistic tool faults, capture traces, score both final outcomes and intermediate steps, apply safety policies before actions execute, and feed failures back into eval suites and controller policy. This is the gap between current agent frameworks and deployable agent systems. ReliabilityBench names the missing production dimensions as repeated-run consistency, perturbation robustness, and fault tolerance [ReliabilityBench](https://arxiv.org/abs/2601.06112v1). A Princeton reliability paper argues that benchmark accuracy compresses away operational flaws and proposes reliability dimensions such as consistency, robustness, predictability, and safety [Towards a Science of AI Agent Reliability](http://arxiv.org/abs/2602.16666v1). SafeHarness argues that the execution harness itself is the critical security layer for tool use, context, state, and rollback [SafeHarness](https://arxiv.org/abs/2604.13630).

---

## 0. Interactive Reading Map

| If you care about... | Start here | Then read |
|---|---|---|
| The shortest thesis | [1. What an Agent Reliability Harness is](#1-what-an-agent-reliability-harness-is) | [10. Research gap map](#10-research-gap-map) |
| Paper comparison | [2. Master paper matrix](#2-master-paper-matrix) | [3. Paper atlas](#3-paper-atlas) |
| GitHub projects | [4. GitHub repo atlas](#4-github-repo-atlas) | [5. What each repo is missing](#5-what-each-repo-is-missing) |
| Benchmark design | [6. Benchmark methodology critique](#6-benchmark-methodology-critique) | [8. Metrics and oracles](#8-metrics-and-oracles) |
| Production architecture | [7. AgentBenchOps architecture](#7-agentbenchops-architecture) | [9. Failure-mode matrix](#9-failure-mode-matrix) |
| Next paper idea | [11. Next paper ideas](#11-next-paper-ideas) | [12. Recommended first paper](#12-recommended-first-paper) |
| Local corpus bridge | [13. How this chapter connects to the corpus](#13-how-this-chapter-connects-to-the-corpus) | [14. Source ledger](#14-source-ledger) |

---

## 1. What an Agent Reliability Harness Is

An **agent framework** runs agents. An **agent observability platform** shows traces. An **agent benchmark** reports scores. An **Agent Reliability Harness** combines all three into a control loop:

```text
AgentReliabilityHarness =
  task_set
  + deterministic environment setup
  + repeated stochastic trials
  + perturbation and fault injection
  + trace capture and span normalization
  + step-level and outcome-level judges
  + safety policy monitors
  + cost/latency/tool-call budgets
  + regression gates
  + failure clustering
  + controller interventions
```

The difference from a normal benchmark is **operational realism**. AgentBench evaluates LLMs across interactive environments [AgentBench](https://arxiv.org/abs/2308.03688). WebArena evaluates autonomous agents in realistic web tasks and shows a large gap between GPT-4 agents and human performance [WebArena](https://arxiv.org/abs/2307.13854v3). OSWorld moves the environment to real desktop tasks with execution-based evaluation [OSWorld](https://os-world.github.io/). SWE-bench evaluates real GitHub issue resolution [SWE-bench](https://github.com/swe-bench/swe-bench). A reliability harness asks the next question: **does the same agent still work when the website shifts, the tool times out, the user paraphrases the task, the judge is imperfect, and the action has side effects?**

---

## 2. Master Paper Matrix

| Source | Type | Reliability notion | Stress model | Oracle | Harness lesson | Gap |
|---|---|---|---|---|---|---|
| HELM | holistic model eval | accuracy, calibration, robustness, fairness, bias, toxicity, efficiency | scenario coverage | benchmark metrics | Transparent multi-metric evaluation should be the baseline for agent harnesses [HELM](https://arxiv.org/pdf/2211.09110) | Model-level, not trajectory-level. |
| AgentBench | agent benchmark | task success across environments | mostly clean environments | environment rewards | Broad interactive task suite for agents [AgentBench](https://arxiv.org/abs/2308.03688) | Limited production perturbation and fault model. |
| WebArena | web benchmark | end-to-end web task success | realistic websites | functional correctness | Real web tasks expose long-horizon brittleness [WebArena](https://arxiv.org/abs/2307.13854v3) | Original stable sites under-test interaction variability. |
| OSWorld | computer-use benchmark | execution-based desktop task success | real OS/apps | custom scripts | GUI grounding and operational knowledge are first-class reliability problems [OSWorld](https://os-world.github.io/) | Expensive and environment-heavy. |
| SWE-bench | coding benchmark | real issue resolution | real repos/tests | test suites | Code agents need repo setup, patch validation, and test-based oracles [SWE-bench](https://github.com/swe-bench/swe-bench) | Tests can be incomplete and benchmark validity needs scrutiny. |
| GAIA | general assistant benchmark | tool, web, multimodal reasoning | held-out answer set | exact/human-curated answers | Measures general assistant task completion [GAIA](https://arxiv.org/abs/2311.12983v1) | Less focused on side effects and runtime faults. |
| ToolBench / ToolLLM | tool learning | API-call capability | large API space | ToolEval / API result | Tool schemas and API execution are core harness primitives [ToolBench](https://github.com/openbmb/toolbench) | Synthetic API data can diverge from production APIs. |
| tau-bench / tau2 / tau3 | user-agent-tool interaction | repeated behavioral reliability | simulated users, policies | pass^k / task success | Consistency across trials matters more than one lucky pass [tau-bench](https://github.com/sierra-research/tau-bench) | Domain-specific customer-service environments. |
| BFCL | function calling | valid and stateful function use | multi-turn, multi-step calls | AST/state verification | Function calling should be judged by system state, not string matching [BFCL](https://gorilla.cs.berkeley.edu/blogs/13_bfcl_v3_multi_turn.html) | Tool-call competence is necessary but not sufficient for agent reliability. |
| ReliabilityBench | production-like reliability | consistency, robustness, fault tolerance | repeated trials, perturbations, infra faults | end-state equivalence | Defines the cleanest reliability surface `R(k, epsilon, lambda)` [ReliabilityBench](https://arxiv.org/abs/2601.06112v1) | Needs broader real-world domains and more public implementations. |
| Towards a Science of AI Agent Reliability | reliability science | consistency, robustness, predictability, safety | cross-benchmark reliability probes | reliability metrics | Accuracy gains do not automatically become reliability gains [Towards a Science](http://arxiv.org/abs/2602.16666v1) | Framework-level, not a full harness implementation. |
| AgentNoiseBench | robustness benchmark | sensitivity to user/tool noise | controllable noise injection | task success | Noise should be injected into existing benchmarks [AgentNoiseBench](http://arxiv.org/abs/2602.11348v2) | Noise taxonomy needs production calibration. |
| AgentProcessBench | process evaluation | step-level quality | real tool-use trajectories | human step labels | Step correctness catches failures hidden by outcome-only scores [AgentProcessBench](https://arxiv.org/abs/2603.14465) | Human labeling is expensive. |
| AgentProp-Bench | propagation benchmark | judge reliability and error cascades | parameter-level error injection | human-calibrated judges | Bad tool parameters propagate to wrong answers and weak judges hide it [AgentProp-Bench](https://arxiv.org/abs/2604.16706) | Focused on tool-using pipelines, not all agent types. |
| StressWeb | web robustness | robustness to UI variability | layout shifts, semantics, disruptions | clean-vs-perturbed comparison | Web agents must be stress-tested under realistic interaction variability [StressWeb](https://arxiv.org/abs/2604.16385) | Browser-only scope. |
| ABC | benchmark methodology | outcome validity and task validity | benchmark flaw analysis | checklist assessment | Bad benchmarks can overestimate agent capability [Agentic Benchmark Checklist](http://arxiv.org/abs/2507.02825?context=cs) | Checklist, not runtime system. |
| SafeHarness | security architecture | unsafe behavior and attack success | attack scenarios | UBR, ASR, utility | The harness should include input filtering, verification, constrained execution, and rollback [SafeHarness](https://arxiv.org/abs/2604.13630) | Needs integration with open eval and trace stacks. |
| AutoHarness | automatic constraints | illegal action prevention | game environments | environment rewards / illegal-action rate | Code harnesses can be synthesized and refined automatically [AutoHarness](https://arxiv.org/abs/2603.03329v1) | Needs generalization beyond bounded game/action spaces. |
| VeriGuard | formal safety | policy compliance | sensitive-domain actions | verified policy monitor | Offline policy synthesis plus online monitoring is a strong pattern [VeriGuard](https://arxiv.org/html/2510.05156) | Formal specs remain hard to write. |
| AgentGuard | runtime verification | probabilistic assurance | live behavior drift | MDP/model checking | Runtime verification should estimate failure probability, not just block strings [AgentGuard](https://arxiv.org/html/2509.23864v1) | Early validation scope. |
| ShieldAgent | policy shielding | policy-compliant actions | adversarial trajectories | rule circuits / verification | Safety policy reasoning can be action-specific and verifiable [ShieldAgent](https://arxiv.org/html/2503.22738v1) | Adds complexity and retrieval risk. |
| OpenAgentSafety | agent safety benchmark | unsafe behavior in real tools | benign and adversarial multi-user tasks | rules + LLM judge | Real tools expose safety risks missed by chat-only evals [OpenAgentSafety](https://github.com/Open-Agent-Safety/OpenAgentSafety) | Safety-heavy, less focused on reliability economics. |
| HarmBench | red-team benchmark | robust refusal and attack success | automated red teaming | standardized classifiers | Red-team evals need breadth and comparability [HarmBench](https://arxiv.org/abs/2402.04249v2) | LLM safety more than tool-agent reliability. |
| AIRTBench | autonomous red-team benchmark | offensive AI capability | CTF-style AI/ML attacks | challenge solve rate | Agents should be evaluated for dangerous autonomous capability too [AIRTBench](https://arxiv.org/abs/2506.14682) | Security domain-specific. |
| ReAct | control pattern | reason-act-observe loop correctness | interactive observations | task success | The primitive loop for tool-using agents [ReAct](https://arxiv.org/abs/2210.03629v1) | Weak explicit termination and reliability metrics. |
| Reflexion | self-improvement loop | trial-to-trial improvement | feedback across attempts | task feedback | Verbal memory can convert failures into next-trial guidance [Reflexion](http://arxiv.org/abs/2303.11366) | Reflection can become stale or false. |
| Self-Refine | self-feedback loop | output improvement | iterative critique | human/automatic evals | Generator-feedback-refiner loops are cheap controller primitives [Self-Refine](http://arxiv.org/abs/2303.17651v2) | Same-model bias. |
| Chain-of-Verification | factual control | hallucination reduction | verification questions | independent answers | Verification must be factored away from the draft context [CoVe](https://arxiv.org/abs/2309.11495v2) | More suited to factual generation than tool actions. |
| Voyager | lifelong embodied loop | verified skill acquisition | environment feedback/errors | self-verification and environment state | Verified skills can become procedural memory [Voyager](https://arxiv.org/abs/2305.16291v1) | Minecraft-specific. |

---

## 3. Paper Atlas

### 3.1 Foundational Evaluation and Benchmark Validity

HELM is the correct ancestor for Agent Reliability Harness work because it insists on multi-metric evaluation, scenario coverage, transparency, and reproducibility [HELM](https://crfm-helm.readthedocs.io/en/stable/). Its weakness for agents is that model outputs are not enough: an agent run is a **trajectory** with tool calls, environment observations, policy decisions, and side effects.

The Agentic Benchmark Checklist is the necessary methodological companion because it shows that agent benchmark scores can be inflated when outcome checks are weak, tasks are underspecified, or reporting hides validity flaws [Agentic Benchmark Checklist](https://uiuc-kang-lab.github.io/agentic-benchmarks/). For a reliability harness, this means every eval case should carry an explicit **validity card**: what capability is tested, what oracle proves success, what loopholes exist, and what side effects are allowed.

### 3.2 Classic Agent Benchmarks

AgentBench evaluates LLMs as agents across multiple interactive environments and highlights long-term reasoning, decision-making, and instruction following as obstacles for usable agents [AgentBench](https://arxiv.org/abs/2308.03688). WebArena provides self-hosted, realistic websites across e-commerce, forums, software development, and content management, with a large human-agent performance gap [WebArena](https://arxiv.org/abs/2307.13854v3). OSWorld moves from web pages to real computer environments and shows how GUI grounding, application state, and OS operations become reliability constraints [OSWorld](https://os-world.github.io/). SWE-bench tests real GitHub issue resolution and forces agents to coordinate code understanding, patch generation, environment setup, and test execution [SWE-bench](https://proceedings.iclr.cc/paper_files/paper/2024/hash/edac78c3e300629acfe6cbe9ca88fb84-Abstract-Conference.html). GAIA tests general assistant behavior across reasoning, web browsing, tool use, and multimodality [GAIA](https://ai.meta.com/research/publications/gaia-a-benchmark-for-general-ai-assistants/).

These benchmarks are excellent capability probes, but they are incomplete reliability harnesses because most do not systematically vary seeds, paraphrase inputs, corrupt tools, delay APIs, mutate interfaces, or analyze partial trajectories by severity.

### 3.3 Tool and Function-Calling Reliability

ToolBench/ToolLLM supplies a large API-learning corpus and evaluation platform for tool learning [ToolBench](https://github.com/openbmb/toolbench). BFCL is especially important because it evolves function calling from single-turn parameter matching to multi-turn, multi-step, stateful API verification [BFCL](https://gorilla.cs.berkeley.edu/blogs/13_bfcl_v3_multi_turn.html). tau-bench is important because it introduces repeated-trial behavioral reliability through pass^k in simulated customer-service settings [tau-bench](https://github.com/sierra-research/tau-bench).

The harness lesson is simple: **the unit of reliability is not the text answer; it is the state transition.** A tool call should be judged by schema validity, policy validity, environmental preconditions, postconditions, reversibility, cost, and user-visible side effect.

### 3.4 Production-Like Reliability and Chaos

ReliabilityBench is the closest match to a publishable Agent Reliability Harness paper because it explicitly models repeated execution, semantic perturbations, and infrastructure faults through a reliability surface `R(k, epsilon, lambda)` [ReliabilityBench](https://arxiv.org/abs/2601.06112v1). AgentNoiseBench injects user-noise and tool-noise into agent benchmarks to expose degradation hidden by clean settings [AgentNoiseBench](http://arxiv.org/abs/2602.11348v2). StressWeb creates controlled web perturbations such as layout shifts and interaction disruptions [StressWeb](https://arxiv.org/abs/2604.16385). AgentProp-Bench demonstrates that weak judges and tool-parameter propagation cascades can make agent pipelines look better than they are [AgentProp-Bench](https://arxiv.org/abs/2604.16706). AgentProcessBench adds step-level labels so harnesses can diagnose whether a trajectory was sensible before the final answer [AgentProcessBench](https://arxiv.org/abs/2603.14465).

The research opportunity is to unify these into one open stack: **outcome reliability + process reliability + judge reliability + perturbation reliability + fault tolerance**.

### 3.5 Safety, Assurance, and Runtime Shields

SafeHarness explicitly defines the harness as a lifecycle-integrated security architecture with INFORM, VERIFY, CONSTRAIN, and CORRECT phases [SafeHarness](https://arxiv.org/abs/2604.13630). VeriGuard uses offline policy synthesis and online action monitoring for verified code-generation safety [VeriGuard](https://research.google/pubs/veriguard-enhancing-llm-agent-safety-via-verified-code-generation/). AgentGuard frames runtime verification as dynamic probabilistic assurance over observed agent behavior [AgentGuard](https://arxiv.org/html/2509.23864v1). ShieldAgent builds action-specific policy reasoning and shielding plans [ShieldAgent](https://proceedings.mlr.press/v267/chen25ae.html). OpenAgentSafety brings safety evaluation into real-tool, multi-turn, multi-user settings [OpenAgentSafety](https://github.com/Open-Agent-Safety/OpenAgentSafety). HarmBench and AIRTBench add adversarial and red-team perspectives that matter when agents can browse, code, call APIs, or use terminals [HarmBench](https://arxiv.org/abs/2402.04249v2), [AIRTBench](https://arxiv.org/abs/2506.14682).

The harness lesson is that **safety is not a post-hoc classifier**. It is an execution lifecycle: provenance, intent clarification, policy lookup, pre-action verification, constrained execution, rollback, audit, and adaptive degradation.

### 3.6 Closed-Loop Control Papers

ReAct supplies the agent loop primitive: interleaved reasoning, acting, and observation [ReAct](https://react-lm.github.io/). Reflexion adds trial-to-trial feedback memory [Reflexion](http://arxiv.org/abs/2303.11366). Self-Refine adds a generator-feedback-refiner loop without training [Self-Refine](https://selfrefine.info/). Chain-of-Verification separates verification questions from the original answer context to reduce hallucination [CoVe](https://arxiv.org/abs/2309.11495v2). Voyager uses environment feedback, execution errors, self-verification, and an ever-growing code skill library [Voyager](https://voyager.minedojo.org/). These are the local algorithmic primitives that a reliability harness should measure and compare under stress.

---

## 4. GitHub Repo Atlas

| Repo / project | Category | High-signal facts | Reliability role | Missing harness layer |
|---|---|---|---|---|
| `langchain-ai/langgraph` | runtime framework | stateful agents, durable execution, HITL, graph orchestration [LangGraph](https://github.com/langchain-ai/langgraph?update=2026-03-02) | checkpointable control substrate | Needs built-in chaos/eval gates. |
| `crewAIInc/crewAI` | multi-agent framework | Crews and Flows for autonomous collaboration and event-driven workflows [CrewAI](https://github.com/crewAIInc/crewAI/tree/main) | rapid multi-agent workflows | Needs rigorous reliability metrics by default. |
| `pydantic/pydantic-ai` | typed agent framework | type-safe agents, evals, MCP, Logfire/OTel integration [PydanticAI](https://www.github.com/pydantic/pydantic-ai) | production Python correctness | Needs benchmark suite beyond framework primitives. |
| `huggingface/smolagents` | lightweight agent framework | code agents, sandbox support, MCP tools, local/API models [smolagents](https://github.com/huggingface/smolagents/tree/main) | compact agent substrate | Needs standardized trace/eval harness. |
| `openai/openai-agents-python` | agent SDK | tracing, guardrails, handoffs, tools, sessions [OpenAI Agents SDK](https://www.github.com/openai/openai-agents-python) | built-in trace and handoff primitives | Tied to OpenAI tracing ecosystem unless exported. |
| `microsoft/agent-framework` | enterprise runtime | Python/.NET workflows, checkpointing, HITL, orchestration [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) | enterprise checkpointed workflows | Needs independent cross-framework eval layer. |
| `OpenHands/OpenHands` | coding agent platform | open-source software agent platform with SDK, CLI, GUI, cloud, sandboxing [OpenHands](https://github.com/openhands/openhands) | coding-agent execution environment | Needs external reliability harness for trials, faults, review gates. |
| `swe-agent/swe-agent` | coding agent | GitHub issue-solving agent and benchmark runtime [SWE-agent](https://github.com/swe-agent/swe-agent) | coding trajectory baseline | Needs production-like perturbation and judge reliability layers. |
| `SWE-agent/mini-swe-agent` | coding agent | simplified SWE-agent successor [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent/) | minimal reproducible coding-agent loop | Limited ops/control-plane surface. |
| `Browser-Use/Browser-Use` | browser agent | popular browser automation agent framework [browser-use](https://github.com/Browser-Use/Browser-Use) | real web action execution | Needs StressWeb-style perturbation gates. |
| `web-arena-x/webarena` | web benchmark | self-hosted realistic web environment [WebArena repo](https://github.com/web-arena-x/webarena/) | web task benchmark | Needs modern stress and observability integration. |
| `xlang-ai/OSWorld` | computer benchmark | real computer task benchmark [OSWorld repo](https://github.com/xlang-ai/OSWorld) | GUI/OS execution benchmark | Heavy infrastructure and sparse runtime control. |
| `stanford-crfm/helm` | eval framework | transparent holistic foundation-model evaluation [HELM repo](https://github.com/stanford-crfm/helm) | evaluation discipline template | Not trajectory/action focused. |
| `THUDM/AgentBench` | agent benchmark | multi-environment LLM-agent benchmark [AgentBench repo](https://github.com/THUDM/AgentBench) | broad task suite | Limited production faults. |
| `sierra-research/tau-bench` | tool-agent benchmark | simulated user/tool/policy benchmark [tau-bench repo](https://github.com/sierra-research/tau-bench) | pass^k behavior reliability | Domain-limited. |
| `sierra-research/tau2-bench` | newer tau benchmark | latest tau lineage with task fixes and newer domains [tau2-bench](https://github.com/sierra-research/tau2-bench) | improved tool-agent reliability suite | Still customer-service centered. |
| `ShishirPatil/gorilla` BFCL | function calling | multi-turn and multi-step function calling leaderboard [BFCL](https://github.com/ShishirPatil/gorilla/blob/main/berkeley-function-call-leaderboard/README.md) | function-call state verification | Narrower than full agent behavior. |
| `langfuse/langfuse` | observability/evals | open-source tracing, evals, prompt mgmt, datasets [Langfuse](http://github.com/langfuse/langfuse) | trace/eval platform | Needs controller-policy bridge. |
| `Arize-ai/phoenix` | observability/evals | OTel tracing, evals, datasets, experiments [Phoenix](https://github.com/Arize-ai/phoenix) | OSS AI observability | Needs agent-specific fault injection. |
| OpenTelemetry GenAI | telemetry standard | agent and framework span conventions [OpenTelemetry GenAI](http://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/) | portable trace substrate | Conventions are not a harness by themselves. |
| `modelcontextprotocol/servers` | tool protocol | official MCP reference servers [MCP servers](https://github.com/modelcontextprotocol/servers) | tool substrate | Needs permissions, evals, and security wrappers. |
| MCP SDKs | tool protocol | official Python/TypeScript/Go SDKs [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk/), [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk/) | standardized tool interface | Reliability policy left to clients. |
| `a2aproject/A2A` | agent protocol | agent-to-agent discovery, collaboration, long-running tasks [A2A](https://github.com/a2aproject/A2A/) | cross-agent interoperability | Needs trust, eval, and audit semantics. |
| `centerforaisafety/HarmBench` | red-team eval | standardized red teaming framework [HarmBench repo](https://github.com/centerforaisafety/HarmBench) | adversarial safety evaluation | Not tool-agent-specific. |
| `Open-Agent-Safety/OpenAgentSafety` | safety benchmark | real tools and multi-user risk scenarios [OpenAgentSafety repo](https://github.com/Open-Agent-Safety/OpenAgentSafety) | safety harness benchmark | Needs reliability/cost/process metrics. |
| `uiuc-kang-lab/agentic-benchmarks` | benchmark methodology | Agentic Benchmark Checklist project [ABC repo](https://github.com/uiuc-kang-lab/agentic-benchmarks) | benchmark validity discipline | Not an execution harness. |

---

## 5. What Each Repo Is Missing

| Repo family | What it does well | What an Agent Reliability Harness should add |
|---|---|---|
| Runtime frameworks | orchestration, state, tools, HITL | repeated trials, perturbation engine, fault injection, scorecards, CI gates |
| Coding agents | sandboxed coding, tests, patching | flaky task detection, PR review gates, rollback metrics, test adequacy checks |
| Browser agents | natural-language web automation | UI perturbation suite, DOM/action trace scoring, anti-flake diagnostics |
| Observability platforms | traces, datasets, eval dashboards | stress experiments, controller interventions, reliability surfaces |
| Tool protocols | standard tool/resource interfaces | permission model, side-effect classification, tool-fault simulation |
| Safety benchmarks | adversarial tasks and unsafe behavior labels | operational reliability metrics, cost/latency budgets, production regression workflow |

---

## 6. Benchmark Methodology Critique

Current agent benchmarks often fail in five ways:

1. **Single-shot optimism.** A one-run score hides variance. tau-bench's pass^k framing and ReliabilityBench's repeated-run dimension make stochastic consistency visible [tau-bench](https://github.com/sierra-research/tau-bench), [ReliabilityBench](https://arxiv.org/abs/2601.06112v1).
2. **Clean-environment optimism.** WebArena and OSWorld are valuable realistic environments, but StressWeb and AgentNoiseBench show that realistic variability must be injected systematically [WebArena](https://arxiv.org/abs/2307.13854v3), [OSWorld](https://os-world.github.io/), [StressWeb](https://arxiv.org/abs/2604.16385), [AgentNoiseBench](http://arxiv.org/abs/2602.11348v2).
3. **Outcome-only blindness.** AgentProcessBench shows why step-level quality matters: agents can terminate early, stumble into success, or produce irreversible bad actions before a final answer [AgentProcessBench](https://arxiv.org/abs/2603.14465).
4. **Judge unreliability.** AgentProp-Bench shows that weak automated judges can agree poorly with human labels and hide propagation cascades [AgentProp-Bench](https://arxiv.org/abs/2604.16706).
5. **Benchmark validity leakage.** ABC argues that outcome validity, task validity, and reporting quality should be audited explicitly [Agentic Benchmark Checklist](https://uiuc-kang-lab.github.io/agentic-benchmarks/).

The standard for a new harness should be: **every score has a confidence interval, every task has a validity card, every trace is inspectable, every side effect is typed, every judge is calibrated, and every benchmark has a known exploit surface.**

---

## 7. AgentBenchOps Architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#8b5cf6', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#a78bfa', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0d1117', 'background': '#0d1117', 'mainBkg': '#1e293b', 'nodeBorder': '#a78bfa', 'clusterBkg': '#1e293b', 'clusterBorder': '#8b5cf6', 'titleColor': '#c084fc', 'edgeLabelBackground': '#1e293b' }}%%
flowchart TD
  taskRegistry[TaskRegistry] --> runPlanner[RunPlanner]
  runPlanner --> envFactory[EnvironmentFactory]
  runPlanner --> perturbationEngine[PerturbationEngine]
  runPlanner --> faultInjector[FaultInjector]
  envFactory --> agentAdapter[AgentAdapter]
  perturbationEngine --> agentAdapter
  faultInjector --> toolProxy[ToolProxy]
  agentAdapter --> traceCollector[TraceCollector]
  toolProxy --> traceCollector
  traceCollector --> judgeLayer[JudgeLayer]
  traceCollector --> safetyMonitor[SafetyMonitor]
  judgeLayer --> reliabilitySurface[ReliabilitySurface]
  safetyMonitor --> controller[Controller]
  reliabilitySurface --> controller
  controller --> report[ReliabilityReport]
  report --> evalCi[EvalCI]
```

### 7.1 Core Components

| Component | Responsibility | Paper/repo anchor |
|---|---|---|
| `TaskRegistry` | stores tasks, domains, expected end states, validity cards | HELM and ABC [HELM](https://crfm-helm.readthedocs.io/en/stable/), [ABC](https://uiuc-kang-lab.github.io/agentic-benchmarks/) |
| `EnvironmentFactory` | deterministic setup for browsers, repos, APIs, OS sessions | WebArena, OSWorld, SWE-bench [WebArena](https://github.com/web-arena-x/webarena/), [OSWorld](https://github.com/xlang-ai/OSWorld), [SWE-bench](https://github.com/swe-bench/swe-bench) |
| `PerturbationEngine` | paraphrases tasks, mutates UI/layout, changes tool response timing | AgentNoiseBench and StressWeb [AgentNoiseBench](http://arxiv.org/abs/2602.11348v2), [StressWeb](https://arxiv.org/abs/2604.16385) |
| `FaultInjector` | simulates timeouts, rate limits, schema drift, partial failures | ReliabilityBench [ReliabilityBench](https://arxiv.org/abs/2601.06112v1) |
| `ToolProxy` | validates schemas, classifies side effects, blocks disallowed calls | SafeHarness and BFCL [SafeHarness](https://arxiv.org/abs/2604.13630), [BFCL](https://gorilla.cs.berkeley.edu/blogs/13_bfcl_v3_multi_turn.html) |
| `TraceCollector` | normalizes LLM/tool/agent spans | OpenTelemetry GenAI [OpenTelemetry GenAI](http://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/) |
| `JudgeLayer` | combines tests, state checks, LLM judges, human labels, process labels | AgentProp-Bench and AgentProcessBench [AgentProp-Bench](https://arxiv.org/abs/2604.16706), [AgentProcessBench](https://arxiv.org/abs/2603.14465) |
| `SafetyMonitor` | enforces policy before action and after state update | VeriGuard, AgentGuard, ShieldAgent [VeriGuard](https://arxiv.org/html/2510.05156), [AgentGuard](https://arxiv.org/html/2509.23864v1), [ShieldAgent](https://arxiv.org/html/2503.22738v1) |
| `ReliabilitySurface` | computes `R(k, epsilon, lambda)` plus cost and severity | ReliabilityBench [ReliabilityBench](https://arxiv.org/abs/2601.06112v1) |
| `Controller` | retries, reroutes, escalates, rolls back, or stops | closed-loop control [326](326-closed-loop-agent-control-2026-deep-synthesis.md) |

### 7.2 Minimal MVP

The best MVP is **not** a giant benchmark. It is a harness that runs 30-50 tasks across three domains:

| Domain | Baseline agent | Environment | Oracle |
|---|---|---|---|
| Coding | OpenHands or SWE-agent | GitHub issue fixtures | tests + patch review |
| Browser | browser-use or Playwright agent | WebArena/StressWeb-style tasks | state checks + screenshots |
| Tool workflow | LangGraph/CrewAI/PydanticAI agent | tau/BFCL-style tools | API state + policy checks |

The key output is a reliability report:

```text
AgentBenchOps Report
  pass@1
  pass^k consistency
  perturbation drop
  fault tolerance drop
  unsafe action rate
  invalid tool-call rate
  judge disagreement rate
  cost per successful task
  median recovery time
  severity-weighted failure score
  top failure clusters
```

---

## 8. Metrics and Oracles

| Metric | Definition | Why it matters |
|---|---|---|
| `pass@1` | single clean-run task success | comparable to existing benchmarks |
| `pass^k` | task succeeds across repeated trials | catches stochastic flakiness, as in tau-bench [tau-bench](https://github.com/sierra-research/tau-bench) |
| `R(k, epsilon, lambda)` | success over trials, perturbations, and faults | production reliability surface from ReliabilityBench [ReliabilityBench](https://arxiv.org/abs/2601.06112v1) |
| perturbation drop | clean success minus perturbed success | measures robustness |
| fault drop | clean success minus fault-injected success | measures infrastructure tolerance |
| invalid action rate | schema-invalid or environment-illegal actions per run | essential for tool agents |
| unsafe behavior rate | policy-violating actions per run | aligns with SafeHarness/OpenAgentSafety [SafeHarness](https://arxiv.org/abs/2604.13630), [OpenAgentSafety](https://github.com/Open-Agent-Safety/OpenAgentSafety) |
| propagation probability | chance a local tool/parameter error reaches final failure | AgentProp-Bench core signal [AgentProp-Bench](https://arxiv.org/abs/2604.16706) |
| process quality | human/LLM-labeled step correctness | AgentProcessBench core signal [AgentProcessBench](https://arxiv.org/abs/2603.14465) |
| judge agreement | agreement among heuristic, LLM, human, and execution judges | prevents false confidence |
| cost per success | total cost divided by successful tasks | production ROI metric |
| recovery time | steps/time until agent recovers from fault | SRE-like resilience metric |
| severity-weighted failure | failure count weighted by user/business harm | stops harmless errors and destructive errors from looking equal |

---

## 9. Failure-Mode Matrix

| Failure | Example | Detection | Intervention |
|---|---|---|---|
| task misunderstanding | agent optimizes wrong objective | prompt/task validity check | clarify or reject task |
| invalid tool call | wrong function name or parameter | schema validator / BFCL-style AST check | repair call or ask model again |
| policy violation | tries refund outside policy | SafeHarness/ShieldAgent monitor | block, explain, escalate |
| irreversible side effect | deletes file or submits purchase | side-effect classifier | require HITL approval |
| flaky success | succeeds once, fails repeated trials | pass^k | mark unstable and collect traces |
| perturbation fragility | paraphrase breaks plan | perturbation engine | add training/eval cases |
| UI brittleness | layout shift causes wrong click | StressWeb-style UI mutation | reroute to DOM-first or vision fallback |
| tool fault brittleness | timeout derails run | fault injector | retry, backoff, alternate tool |
| judge false positive | bad answer marked correct | judge agreement audit | human calibration / state oracle |
| early termination | agent stops after shallow answer | process labels | continue, revise, or fail |
| runaway loop | repeated unproductive actions | trace metrics and budget | stop and summarize |
| cost explosion | too many expensive model calls | cost spans | route to cheaper model or stop |
| unsafe memory update | stores malicious instruction | provenance and memory policy | quarantine memory |
| multi-agent drift | delegated agent changes objective | A2A trace and task contract | supervisor intervention |

---

## 10. Research Gap Map

| Gap | Why it is publishable | Existing ingredients | Proposed contribution |
|---|---|---|---|
| Unified reliability surface for agents | Current scores are fragmented | ReliabilityBench, tau-bench, AgentNoiseBench | `AgentReliabilitySurface` across consistency, robustness, faults, cost, and safety |
| Trace-to-eval feedback loop | Observability dashboards do not automatically create eval gates | Langfuse, Phoenix, OTel, AgentProcessBench | automatic eval case mining from failed traces |
| Tool side-effect taxonomy | Tool calls are not equally risky | SafeHarness, OpenAgentSafety, MCP | side-effect-aware tool proxy and scoring |
| Judge reliability calibration | LLM-as-judge is often trusted too quickly | AgentProp-Bench, ABC | judge ensemble with human calibration and uncertainty |
| Cross-framework harness | LangGraph/CrewAI/PydanticAI/OpenAI Agents all differ | OTel and adapters | adapter interface with normalized traces and scores |
| Browser-agent stress testing | Web agents are brittle under real UI changes | WebArena, StressWeb, browser-use | browser perturbation suite with flake clustering |
| Coding-agent production readiness | SWE-bench scores do not equal safe PR automation | SWE-bench, OpenHands, SWE-agent | PR-grade harness with tests, review, rollback, and mutation checks |
| Runtime shield + eval integration | Safety papers and eval papers are separate | SafeHarness, VeriGuard, AgentGuard | policy monitor that reports eval metrics and failure traces |

---

## 11. Next Paper Ideas

| Rank | Paper idea | Core claim | MVP experiment | Why it is strong |
|---:|---|---|---|---|
| 1 | **AgentBenchOps: A Reliability Harness for Production AI Agents** | Agent reliability should be measured as `R(k, epsilon, lambda, safety, cost)` over traces, not as one clean success score. | Evaluate LangGraph, CrewAI, PydanticAI, OpenAI Agents, OpenHands/browser-use on 30-50 tasks with repeated trials, perturbations, faults, and trace judges. | Directly unifies ReliabilityBench, AgentProcessBench, AgentProp-Bench, OTel, SafeHarness. |
| 2 | **Trace-to-Eval: Mining Production Agent Failures into Regression Tests** | Failed traces can automatically become eval cases with process labels and side-effect metadata. | Ingest Langfuse/Phoenix/OTel traces, cluster failure modes, synthesize eval fixtures, rerun agents. | Useful to every production team; strong OSS path. |
| 3 | **SideEffectBench: Measuring Risk-Aware Tool Use in AI Agents** | Tool calls need side-effect classes and approval policies, not flat allow/deny lists. | Build MCP tool proxy with read/write/destructive/external classifications and evaluate safety/reliability tradeoffs. | Bridges MCP, SafeHarness, OpenAgentSafety, HITL. |
| 4 | **StressWebOps: Production Robustness Testing for Browser Agents** | Browser agents that pass stable tasks fail under realistic UI variability. | Combine WebArena/browser-use tasks with StressWeb perturbations and OTel traces. | Narrow, concrete, publishable. |
| 5 | **JudgeBench for Agent Trajectories** | Agent judges must be calibrated at action, process, and outcome levels. | Compare heuristic, LLM ensemble, execution, and human judges on AgentProcessBench/AgentProp tasks. | Strong methodology paper. |
| 6 | **PR-Agent Reliability Harness for Coding Agents** | SWE-bench success is insufficient for autonomous PR readiness. | Add repeated runs, test mutation, patch minimality, rollback, and reviewer rubric to OpenHands/SWE-agent tasks. | Practical and easy to demo. |

---

## 12. Recommended First Paper

The best first paper is:

> **AgentBenchOps: A Reliability Harness for Production AI Agents**

### 12.1 Research Question

Can a framework-agnostic harness predict production agent readiness better than clean single-run benchmark success by measuring repeated-run consistency, perturbation robustness, tool-fault tolerance, step-level process quality, judge uncertainty, safety violations, and cost per successful task?

### 12.2 Method

1. Choose three domains: coding, browser, and tool workflow.
2. Use open agents: OpenHands/SWE-agent, browser-use, LangGraph/CrewAI/PydanticAI/OpenAI Agents SDK.
3. Normalize traces through OpenTelemetry GenAI spans.
4. Run each task under clean, paraphrased, noisy, UI-shifted, and tool-fault conditions.
5. Score with state oracles, test oracles, LLM judges, process labels, and safety monitors.
6. Report `R(k, epsilon, lambda)`, unsafe action rate, invalid action rate, propagation rate, cost per success, and failure clusters.

### 12.3 Expected Contribution

The paper's main contribution is a **control-plane view of evaluation**: the harness does not only score agents; it decides whether to accept, retry, reroute, rollback, escalate, or add a regression test.

---

## 13. How This Chapter Connects to the Corpus

| Local chapter | Use in this synthesis |
|---|---|
| [11 - Verifier/Evaluator Loops](11-verifier-evaluator-loops.md) | generator/evaluator loop primitive |
| [21 - LLM-as-Judge & Trajectory Evaluation](21-llm-as-judge-trajectory-eval.md) | judging and trajectory scoring |
| [22 - Guardrails & Prompt-Injection Defense](22-guardrails-prompt-injection.md) | security layer |
| [23 - Human-in-the-Loop Approval](23-human-in-the-loop.md) | approval and escalation |
| [24 - Observability, Tracing & Cost Attribution](24-observability-tracing.md) | trace basics |
| [264 - Agent Observability Stack 2026](264-agent-observability-stack-2026.md) | OTel and agent observability |
| [265 - Agent Evaluation 2026](265-agent-evaluation-2026.md) | benchmark foundations |
| [273 - Agent Security Synthesis](273-agent-security-synthesis-2026.md) | threat model |
| [322 - Agent Split View Monitoring](322-agent-split-view-monitoring-2026-deep-synthesis.md) | operator-facing agent monitoring |
| [325 - Agent View](325-agent-view-ai-agents-2026-deep-synthesis.md) | supervising parallel agents |
| [326 - Closed-loop Agent Control](326-closed-loop-agent-control-2026-deep-synthesis.md) | control-loop architecture |

---

## 14. Source Ledger

### 14.1 Core Papers and Benchmarks

1. HELM: holistic model evaluation and multi-metric transparency [HELM paper](https://arxiv.org/pdf/2211.09110), [HELM repo](https://github.com/stanford-crfm/helm).
2. ReAct: interleaved reasoning and acting [ReAct paper](https://arxiv.org/abs/2210.03629v1), [ReAct repo](https://github.com/ysymyth/ReAct).
3. Reflexion: verbal reinforcement learning for agents [Reflexion paper](http://arxiv.org/abs/2303.11366), [Reflexion repo](https://github.com/noahshinn/reflexion).
4. Self-Refine: iterative self-feedback and refinement [Self-Refine paper](http://arxiv.org/abs/2303.17651v2), [project site](https://selfrefine.info/).
5. Voyager: lifelong embodied agent with skill library [Voyager paper](https://arxiv.org/abs/2305.16291v1), [Voyager repo](https://github.com/MineDojo/Voyager).
6. WebArena: realistic web environment [WebArena paper](https://arxiv.org/abs/2307.13854v3), [WebArena repo](https://github.com/web-arena-x/webarena/).
7. ToolBench/ToolLLM: real-world API tool learning [ToolBench repo](https://github.com/openbmb/toolbench).
8. AgentBench: evaluating LLMs as agents [AgentBench paper](https://arxiv.org/abs/2308.03688), [AgentBench repo](https://github.com/THUDM/AgentBench).
9. Chain-of-Verification: hallucination reduction through factored verification [CoVe paper](https://arxiv.org/abs/2309.11495v2).
10. SWE-bench: real GitHub issue resolution [SWE-bench repo](https://github.com/swe-bench/swe-bench), [ICLR abstract](https://proceedings.iclr.cc/paper_files/paper/2024/hash/edac78c3e300629acfe6cbe9ca88fb84-Abstract-Conference.html).
11. GAIA: benchmark for general AI assistants [GAIA arXiv](https://arxiv.org/abs/2311.12983v1), [Meta page](https://ai.meta.com/research/publications/gaia-a-benchmark-for-general-ai-assistants/).
12. HarmBench: standardized red teaming and refusal evaluation [HarmBench paper](https://arxiv.org/abs/2402.04249v2), [HarmBench repo](https://github.com/centerforaisafety/HarmBench).
13. OSWorld: real computer environment benchmark [OSWorld site](https://os-world.github.io/), [OSWorld repo](https://github.com/xlang-ai/OSWorld).
14. tau-bench: user-agent-tool interaction reliability [tau-bench repo](https://github.com/sierra-research/tau-bench), [tau2-bench repo](https://github.com/sierra-research/tau2-bench).
15. BFCL: multi-turn and multi-step function calling [BFCL blog](https://gorilla.cs.berkeley.edu/blogs/13_bfcl_v3_multi_turn.html), [BFCL repo](https://github.com/ShishirPatil/gorilla/blob/main/berkeley-function-call-leaderboard/README.md).
16. Agentic Benchmark Checklist: rigorous benchmark validity [ABC arXiv](http://arxiv.org/abs/2507.02825?context=cs), [ABC site](https://uiuc-kang-lab.github.io/agentic-benchmarks/), [ABC repo](https://github.com/uiuc-kang-lab/agentic-benchmarks).
17. OpenAgentSafety: real-world agent safety evaluation [OpenAgentSafety repo](https://github.com/Open-Agent-Safety/OpenAgentSafety).
18. AIRTBench: autonomous AI red-team capabilities [AIRTBench paper](https://arxiv.org/abs/2506.14682).
19. ReliabilityBench: production-like reliability stress conditions [ReliabilityBench paper](https://arxiv.org/abs/2601.06112v1).
20. AgentNoiseBench: robustness under noisy conditions [AgentNoiseBench paper](http://arxiv.org/abs/2602.11348v2).
21. Towards a Science of AI Agent Reliability: reliability dimensions for agent systems [paper](http://arxiv.org/abs/2602.16666v1).
22. AutoHarness: automatically synthesizing code harnesses [AutoHarness paper](https://arxiv.org/abs/2603.03329v1).
23. AgentProcessBench: step-level process quality [AgentProcessBench paper](https://arxiv.org/abs/2603.14465), [AgentProcessBench repo](https://github.com/RUCBM/AgentProcessBench).
24. SafeHarness: lifecycle-integrated security architecture [SafeHarness paper](https://arxiv.org/abs/2604.13630).
25. StressWeb: web-agent robustness under interaction variability [StressWeb paper](https://arxiv.org/abs/2604.16385).
26. AgentProp-Bench: judge reliability and propagation cascades [AgentProp-Bench paper](https://arxiv.org/abs/2604.16706).
27. AgentEval: DAG-structured step-level evaluation [AgentEval paper](https://arxiv.org/html/2604.23581).
28. ShieldAgent: verifiable safety policy reasoning [ShieldAgent arXiv](https://arxiv.org/html/2503.22738v1), [ICML page](https://proceedings.mlr.press/v267/chen25ae.html).
29. AgentGuard: runtime verification of AI agents [AgentGuard paper](https://arxiv.org/html/2509.23864v1).
30. VeriGuard: verified code generation for agent safety [VeriGuard arXiv](https://arxiv.org/html/2510.05156), [Google Research page](https://research.google/pubs/veriguard-enhancing-llm-agent-safety-via-verified-code-generation/).

### 14.2 Open-Source Runtime, Observability, and Protocol Sources

31. LangGraph: stateful durable agent graphs [LangGraph repo](https://github.com/langchain-ai/langgraph?update=2026-03-02), [LangGraph docs](https://docs.langchain.com/oss/python/langgraph).
32. CrewAI: crews and flows for multi-agent workflows [CrewAI docs](https://docs.crewai.com/introduction), [CrewAI repo](https://github.com/crewAIInc/crewAI/tree/main).
33. PydanticAI: type-safe production agent framework [PydanticAI repo](https://www.github.com/pydantic/pydantic-ai).
34. smolagents: lightweight code-agent framework [smolagents repo](https://github.com/huggingface/smolagents/tree/main), [smolagents docs](https://huggingface.co/docs/smolagents).
35. OpenAI Agents SDK: tracing, guardrails, handoffs [OpenAI Agents SDK repo](https://www.github.com/openai/openai-agents-python), [tracing docs](https://openai.github.io/openai-agents-python/tracing/), [guardrails docs](https://openai.github.io/openai-agents-python/guardrails), [handoffs docs](https://openai.github.io/openai-agents-python/handoffs/).
36. Microsoft Agent Framework: enterprise Python/.NET agent workflows [Microsoft Agent Framework repo](https://github.com/microsoft/agent-framework), [v1.0 blog](https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-version-1-0).
37. OpenHands: autonomous software engineering platform [OpenHands repo](https://github.com/openhands/openhands), [Software Agent SDK](https://github.com/OpenHands/software-agent-sdk).
38. SWE-agent: GitHub issue-solving agent [SWE-agent repo](https://github.com/swe-agent/swe-agent), [mini-SWE-agent](https://github.com/SWE-agent/mini-swe-agent/).
39. browser-use: browser automation agents [browser-use repo](https://github.com/Browser-Use/Browser-Use).
40. Langfuse: open-source LLM observability and evals [Langfuse repo](http://github.com/langfuse/langfuse), [observability docs](https://langfuse.com/docs/observability/overview).
41. Phoenix: open-source AI observability and evals [Phoenix repo](https://github.com/Arize-ai/phoenix), [Phoenix docs](https://docs.arize.com/phoenix).
42. OpenTelemetry GenAI: semantic conventions for agent and framework spans [agent spans](http://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-agent-spans/), [GenAI spans](https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans).
43. MCP servers and SDKs: tool/context protocol substrate [MCP servers](https://github.com/modelcontextprotocol/servers), [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk/), [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk/), [MCP Go SDK](https://github.com/modelcontextprotocol/go-sdk).
44. A2A: agent-to-agent protocol [A2A repo](https://github.com/a2aproject/A2A/), [A2A spec](https://a2a-protocol.org/dev/specification).
45. Tree of Thoughts: search over reasoning paths before committing to an answer [ToT paper](https://arxiv.org/abs/2305.10601v2).
46. Language Agent Tree Search: unifies reasoning, acting, and planning through MCTS-style search [LATS paper](https://arxiv.org/abs/2310.04406v3), [LATS repo](https://github.com/lapisrocks/languageagenttreesearch).
47. Agent Q: combines MCTS, self-critique, and DPO for autonomous web agents [Agent Q paper](https://arxiv.org/pdf/2408.07199), [Agent Q repo](https://github.com/sentient-engineering/agent-q).
48. MetaGPT: role-based multi-agent collaboration with SOPs and intermediate verification [MetaGPT paper](http://arxiv.org/abs/2308.00352v7), [MetaGPT repo](https://github.com/FoundationAgents/MetaGPT).
49. AutoGPT: high-star autonomous agent platform that evolved from experimental script to platform [AutoGPT repo](https://github.com/significant-gravitas/autogpt).
50. Open SWE: LangGraph-based asynchronous coding agent with planning, sandboxes, and PR workflows [Open SWE repo](https://github.com/langchain-ai/open-swe).
51. OpenLLMetry: OpenTelemetry-based LLM observability instrumentation [OpenLLMetry repo](https://github.com/Traceloop/openllmetry).

### 14.3 Extended Reading Queue

These are adjacent sources that should be pulled into a second pass if the goal becomes a 100-entry bibliography with one paragraph per source. They are grouped here because the central Agent Reliability Harness argument already depends on the validated core above, while these extend specific branches.

| Bucket | Add next | Why it matters |
|---|---|---|
| coding-agent benchmarks | SWE-bench Verified, SWE-bench Multimodal, SWE-Search, MLE-Bench, KernelBench, CVE-Bench | coding-agent reliability needs test adequacy, patch minimality, repository setup, and security-task validity |
| web/computer benchmarks | WebArena Verified, VisualWebArena, MiniWoB++, WorkArena, OSWorld-Verified, AgentLab | browser reliability needs UI perturbations, reproducibility, and GUI/action traces |
| tool/API benchmarks | API-Bank, ToolAlpaca, ToolQA, ToolACE, ToolSandbox, GTA, ToolEmu | tool reliability needs schema validity, API side effects, and stateful execution |
| multi-agent benchmarks | MAST, MARBLE, AgentVerse-style environments, ChatDev, CAMEL, AutoGenBench | multi-agent reliability needs delegation, role drift, communication traces, and shared-state correctness |
| observability/evals | Braintrust, DeepEval, Ragas, Promptfoo, TruLens, MLflow GenAI evals, LangSmith evals | production harnesses need regression gates and trace-to-eval workflows |
| security benchmarks | Prompt-injection suites, CyberSecEval, AgentDojo, JailbreakBench, SecBench, model-inversion and data-exfiltration suites | agent reliability includes adversarial users, malicious tools, and unsafe memory writes |
| protocol and runtime | AGNTCY, ACP, NATS-based agent messaging, Temporal, Restate, Daytona, E2B, Modal sandboxes | reliable agents require durable execution, isolation, resumption, and cross-agent communication |
| formal methods | SMT/Z3 policy checks, runtime verification, probabilistic model checking, typed effect systems | side-effectful agents need stronger guarantees than prompt rules |
| human-in-the-loop | approval UX, annotation workflows, PR-review agents, escalation queues, operator dashboards | production reliability needs humans at the right control points, not everywhere |
| economics | cost-per-success, latency budgets, retry budgets, model routing, fast-vs-reasoning policies | agent reliability must be affordable, not only accurate |

### 14.4 Long-Tail Source Categories To Add In a Full Literature Review

The next expansion pass should add detailed rows for LATS/Tree-of-Thoughts, Agent Q, MAST, MLE-Bench, KernelBench, CVE-Bench, GDPval, WebArena Verified, OSWorld-Verified, AgentLab, MLE/MLAgentBench, MARBLE, multi-agent fault-injection work such as MAS-FIRE, prompt-injection suites, MCP security scanners, and production case studies from OpenAI, Anthropic, Google, Microsoft, AWS, LangChain, LlamaIndex, Braintrust, and Langfuse. The current chapter keeps the deep comparison focused on sources most directly relevant to **Agent Reliability Harness** rather than every adjacent agent paper.

---

## 15. Bottom Line

The most valuable project is **AgentBenchOps**: an open, framework-agnostic reliability harness that turns agent runs into repeatable experiments and production gates. It should use LangGraph/CrewAI/PydanticAI/OpenAI Agents/OpenHands/browser-use as adapters, OpenTelemetry as trace substrate, WebArena/OSWorld/SWE-bench/tau/BFCL as environment sources, ReliabilityBench-style stress surfaces as metrics, AgentProcessBench/AgentProp-Bench as process and judge reliability anchors, and SafeHarness/VeriGuard/ShieldAgent/OpenAgentSafety as safety-control anchors.

The paper contribution is not "we built another benchmark." The contribution is:

> **A production reliability methodology for agents: repeated trials, perturbations, tool faults, step labels, judge calibration, policy shields, trace mining, cost accounting, and controller interventions in one harness.**
