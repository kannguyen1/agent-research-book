# 323 - Agent Model Routing 2026: Deep Synthesis

**Scope.** A next-paper-oriented synthesis of **automated model switching inside AI agents**: how a harness chooses fast, cheap, local, mid-tier, frontier, and reasoning models for search, extraction, planning, tool execution, verification, synthesis, and advisor-style interventions. The goal is not just to summarize LLM routing papers; it is to design a runtime policy for agents that can use a fast model for routine work and escalate to a stronger reasoning model when task ambiguity, tool risk, evidence conflict, or verification failure justifies the spend.

**Thesis.** Model routing is moving from **query dispatch** to **agent runtime control**. FrugalGPT made cheap-to-expensive cascades explicit; RouteLLM learned strong-vs-weak routing from preference data; uncertainty routers route on calibration; AutoMix routes after a cheap draft and self-verification; LLMRouterBench turns routing into a benchmarked field; and Anthropic's advisor strategy inverts the usual hierarchy by letting a fast executor consult a stronger model only at hard decision points [FrugalGPT](https://arxiv.org/abs/2305.05176v1), [RouteLLM](https://arxiv.org/abs/2406.18665v1), [AutoMix](https://arxiv.org/pdf/2310.12963), [LLMRouterBench](https://arxiv.org/abs/2601.07206v1), [Claude advisor strategy](https://claude.com/blog/the-advisor-strategy). The open problem is to make these decisions **sequential, observable, benchmarked, and agent-native**.

**Local companions.** This document extends the local routing canon: [`86-frugalgpt.md`](86-frugalgpt.md), [`87-routellm.md`](87-routellm.md), [`88-confidence-driven-router.md`](88-confidence-driven-router.md), [`99-papers-deep-dive-synthesis.md`](99-papers-deep-dive-synthesis.md), [`278-agent-unit-economics-2026.md`](278-agent-unit-economics-2026.md), [`11-verifier-evaluator-loops.md`](11-verifier-evaluator-loops.md), [`25-agentic-rag.md`](25-agentic-rag.md), [`263-production-agent-runtime-synthesis-2026.md`](263-production-agent-runtime-synthesis-2026.md), [`318-context-engineering-for-ai-agents-2026-deep-synthesis.md`](318-context-engineering-for-ai-agents-2026-deep-synthesis.md), [`319-ai-agents-capstone-2026-deep-synthesis.md`](319-ai-agents-capstone-2026-deep-synthesis.md), and [`322-agent-split-view-monitoring-2026-deep-synthesis.md`](322-agent-split-view-monitoring-2026-deep-synthesis.md).

---

## 0. Interactive Reading Map

| If you care about... | Start here | Then read |
|---|---|---|
| Cheapest capable model | [Routing grammar](#2-routing-grammar) | [Deep comparison matrix](#4-deep-comparison-matrix) |
| Fast executor plus strong advisor | [Advisor routing](#24-advisor-in-the-loop) | [Agent runtime design](#5-agent-runtime-design) |
| Local-doc search vs synthesis | [Task-slot routing](#51-task-slots) | [`25-agentic-rag.md`](25-agentic-rag.md) |
| Confidence and escalation | [Signals](#52-routing-signals) | [`88-confidence-driven-router.md`](88-confidence-driven-router.md) |
| Benchmarks | [Benchmark landscape](#6-benchmark-landscape) | [`AgentRouterBench`](#81-agentrouterbench) |
| Next paper idea | [Research gaps](#8-next-paper-ideas) | [Roadmap](#9-recommended-research-roadmap) |

---

## 1. Why Agent Routing Is Different From Query Routing

Classic model routing answers one question: **which model should answer this prompt?** Agent routing answers a richer question: **which model should own this step of a changing trajectory?**

In a local-document research task, a fast model may be enough for file search, chunk extraction, deduplication, table cleanup, and citation formatting. A stronger reasoning model is more useful for framing the thesis, detecting contradictions, choosing what evidence matters, designing an experiment, and deciding when the answer is not yet grounded. In coding agents, the fast model can run commands, apply small edits, and summarize logs; the stronger model should inspect architecture, debug ambiguous failures, review dangerous diffs, or advise on rollback decisions.

That shift changes the routing unit:

| Routing level | Unit | Example decision | Main risk |
|---|---|---|---|
| Query router | Whole prompt | `weak` vs `strong` model for one answer | One-shot misclassification |
| Cascade router | Draft and confidence | Accept cheap answer or escalate | Latency from serial calls |
| Step router | Agent step | Fast for search, reasoning model for synthesis | Bad state handoff |
| Slot router | Role in harness | Planner, executor, verifier, advisor | Wrong model for role |
| Trajectory router | Whole episode | Spend budget across a multi-step task | Early cheap mistake compounds |
| Portfolio router | Model ensemble | Choose, combine, or debate models | Cost explosion and diversity collapse |

**Design implication.** The correct primitive is not `route(prompt) -> model`; it is:

```text
route(task_state, step_type, evidence_state, risk_state, budget_state) -> model_policy
```

The policy may return a model, a cascade, an advisor call, a verifier call, or a refusal to spend more without user approval.

---

## 2. Routing Grammar

### 2.1 Router before call

This is the RouteLLM-style decision: inspect the query, estimate whether the strong model will add enough value, and call exactly one backend. RouteLLM trains routers on preference data and applies a threshold that routes to the strong or weak model [RouteLLM](https://arxiv.org/abs/2406.18665v1). This pattern is low-latency because it avoids serial generation, and it fits chat APIs, gateways, and high-QPS production traffic.

**Best for:** simple vs hard request triage, stateless chat, support bots, extraction tasks, or routing between local and cloud models.

**Weakness:** it makes the decision before observing the cheap model's actual answer.

### 2.2 Cascade after draft

FrugalGPT and AutoMix inspect a cheap output before deciding whether to escalate. FrugalGPT uses ordered LLM cascades with reliability scores and thresholds under a cost budget [FrugalGPT](https://arxiv.org/abs/2305.05176v1). AutoMix drafts with a small model, uses few-shot self-verification and meta-verification, then escalates when the cheap answer is unreliable [AutoMix](https://arxiv.org/pdf/2310.12963).

**Best for:** factual QA, extraction, citation checking, customer-support answers, and tasks where a cheap model can produce a checkable draft.

**Weakness:** serial calls add latency, and overconfident cheap models can pass their own checks.

### 2.3 Confidence and uncertainty routing

Confidence-driven routing uses uncertainty signals rather than human preferences. The local [`88-confidence-driven-router.md`](88-confidence-driven-router.md) chapter emphasizes semantic entropy: if samples from a model disagree in meaning space, the harness has evidence that the model is uncertain. The paper *Leveraging Uncertainty Estimation for Efficient LLM Routing* routes by estimating uncertainty for efficient edge-cloud offloading [Confidence-Driven LLM Router](https://arxiv.org/pdf/2502.11021).

**Best for:** domains where labeled preferences are sparse but multi-sample uncertainty can be estimated offline or in probes.

**Weakness:** low uncertainty is not truth. A model can be confidently wrong.

### 2.4 Advisor in the loop

Anthropic's advisor strategy makes a fast executor ask a stronger model for short guidance only when needed; Anthropic reports that Sonnet with an Opus advisor improved SWE-bench Multilingual by 2.7 percentage points while reducing cost per task by 11.9%, and Haiku with an Opus advisor reached 41.2% on BrowseComp at 85% lower cost than Sonnet alone [Claude advisor strategy](https://claude.com/blog/the-advisor-strategy). The Claude Platform advisor tool exposes this pattern as a server-side tool where the executor retains tool control and the advisor provides a concise plan [Advisor tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool).

**Best for:** long-horizon agents where the executor can keep state and tools, but hard decisions need stronger reasoning.

**Weakness:** the executor must know when to ask, and advisor advice needs observability so teams can audit whether the spend mattered.

### 2.5 Sequential agentic routing

Agentic routing treats model selection as a sequential decision problem. EvoRoute proposes self-routing agent systems that dynamically select Pareto-optimal LLM backbones at each step and reports large cost and latency reductions on agent benchmarks [EvoRoute](https://arxiv.org/abs/2601.02695v1). Budget-Aware Agentic Routing frames routing as sequential decision-making under per-task spending limits rather than one-off query selection [Budget-Aware Agentic Routing](https://www.arxiv.org/pdf/2602.21227). This is closest to the target problem for fast-vs-reasoning agent systems.

**Best for:** research agents, coding agents, browser agents, and multi-tool workflows where early route choices alter later state.

**Weakness:** the benchmark and credit-assignment problem is harder because quality depends on the whole trajectory.

### 2.6 Mixture, portfolio, and collaboration

Mixture-of-Agents uses multiple LLM agents in layers where later agents consume previous agents' outputs; Together's implementation reports 65.1% on AlpacaEval with OSS models [Together MoA repo](https://github.com/togethercomputer/MoA), and the paper studies layered collaboration among models [Mixture-of-Agents paper](https://arxiv.org/pdf/2406.04692). This is not routing in the cheapest-single-model sense; it is **spend more compute to improve answer quality**.

**Best for:** high-value synthesis, brainstorming, red-team review, and tasks where diversity matters.

**Weakness:** it can be expensive, and multi-agent systems can collapse into correlated outputs if all agents share the same context or leader.

---

## 3. Source Landscape

### 3.1 Foundational routers

| Source | Core mechanism | Signal | Cost story | Agent lesson |
|---|---|---|---|---|
| FrugalGPT | Prompt adaptation, LLM approximation, LLM cascade | Reliability score and thresholds | Reports up to 98% cost reduction at quality parity on selected tasks [FrugalGPT](https://arxiv.org/abs/2305.05176v1) | Cheap-first escalation is a harness primitive. |
| RouteLLM | Learned binary router | Preference data from model comparisons | Routes between strong and weak models with lower cost at matched quality [RouteLLM](https://arxiv.org/abs/2406.18665v1) | Query difficulty can be learned, not only hand-coded. |
| AutoMix | Small-model draft plus self-verification | Few-shot self-verification and POMDP-style meta-verification | Reduces computation while maintaining comparable quality [AutoMix](https://arxiv.org/pdf/2310.12963) | Draft quality is evidence for escalation. |
| Confidence-driven router | Uncertainty-based labels | Semantic uncertainty / confidence estimation | Optimizes edge-cloud offload trade-offs [Confidence-Driven LLM Router](https://arxiv.org/pdf/2502.11021) | Expose uncertainty as a routing telemetry field. |
| Cascade routing | Unified routing/cascading | Quality estimator | Identifies quality estimation as central to cascade success [Cascade routing](https://files.sri.inf.ethz.ch/website/papers/dekoninck2024cascaderouting.pdf) | Router quality is mostly estimator quality. |

### 3.2 Agentic and generalized routers

| Source | What changes vs classic routing | Why it matters |
|---|---|---|
| EvoRoute | Routes LLM backbones step-by-step in agent systems [EvoRoute](https://arxiv.org/abs/2601.02695v1) | Treats model choice as part of the trajectory, not a wrapper around a single call. |
| BAAR | Budget-aware sequential routing for agents [Budget-Aware Agentic Routing](https://www.arxiv.org/pdf/2602.21227) | Optimizes under a task budget where early mistakes compound. |
| MoMA / generalized routing | Unifies model and agent orchestration for adaptive inference [Towards Generalized Routing](https://arxiv.org/pdf/2509.07571) | Routes not only models but also agentic strategies and orchestration patterns. |
| R2-Router | Selects model and output-length budget jointly [R2-Router](https://arxiv.org/pdf/2602.02823) | A strong model with constrained reasoning budget can beat a weak model at similar cost. |
| Causal LLM routing | Learns routing from observational data with regret-minimization framing [Causal LLM Routing](https://arxiv.org/pdf/2505.16037) | Important when production logs are biased by historical routing policies. |
| Hybrid AI Routers | Combines intent routing, planning, model routing, and edge-cloud execution [Hybrid AI Routers](https://arxiv.org/pdf/2504.10519) | Shows routing as a whole-agent architecture layer. |

### 3.3 Benchmarks and frameworks

LLMRouterBench is the clearest benchmark spine: it covers over 400K instances, 21 datasets, and 33 models, and evaluates 10 representative routing baselines across performance and performance-cost trade-offs [LLMRouterBench](https://arxiv.org/abs/2601.07206v1). Its GitHub repository describes the project as an ACL 2026 Findings benchmark and framework [LLMRouterBench GitHub API](https://api.github.com/repos/ynulihao/LLMRouterBench).

| Benchmark / framework | Scope | Use in this synthesis |
|---|---|---|
| LLMRouterBench | Large-scale model routing benchmark [LLMRouterBench](https://arxiv.org/abs/2601.07206v1) | Baseline for non-agent query routing. |
| RouteLLM serving | Open framework for serving/evaluating routers; GitHub reports 4,889 stars and Apache-2.0 license [RouteLLM GitHub API](https://api.github.com/repos/lm-sys/RouteLLM) | Production-serving baseline. |
| LiteLLM | AI gateway for 100+ providers with cost tracking, guardrails, load balancing, and logging; GitHub reports 46,923 stars [LiteLLM GitHub API](https://api.github.com/repos/BerriAI/litellm) | Practical gateway where routing policies can live. |
| vLLM Semantic Router | System-level router for mixture-of-models across cloud, data center, and edge; GitHub reports 4,166 stars and Apache-2.0 license [vLLM Semantic Router GitHub API](https://api.github.com/repos/vllm-project/semantic-router) | Rich signal-driven router with safety and modality signals. |
| MoA | Layered multi-model collaboration; GitHub reports 2,895 stars and Apache-2.0 license [MoA GitHub API](https://api.github.com/repos/togethercomputer/MoA) | Portfolio/collaboration baseline, not cheap-single-route baseline. |

---

## 4. Deep Comparison Matrix

| Method / system | Decision timing | Signal used | Output action | Latency profile | Agent suitability | Failure mode |
|---|---|---|---|---|---|---|
| FrugalGPT | After each cheap candidate | Reliability score | Accept or escalate in cascade | Serial | Medium | Slow chains; scorer drift |
| RouteLLM | Before generation | Preference-trained router | Strong or weak model | Low | Medium | OOD prompts; binary-only framing |
| Confidence router | Before or probe-time | Semantic uncertainty | Strong or weak model | Low to medium | Medium | Confident falsehoods |
| AutoMix | After cheap draft | Self-verification | Accept, escalate, or classify unsolvable | Medium | High | Self-verifier shares model blind spots |
| LLMRouterBench routers | Before generation | Benchmark-specific routing features | Model from ensemble | Low | Low to medium | Query benchmark does not capture trajectory effects |
| EvoRoute | During agent trajectory | Experience and step state | LLM backbone per step | Medium | High | Needs agent-specific logs and feedback |
| BAAR | During trajectory | Budget and sequential state | Policy under spend limit | Medium | High | Hard reward attribution |
| R2-Router | Before generation | Model plus length-budget trade-off | Model and reasoning budget | Low to medium | High | Wrong budget can truncate reasoning |
| Claude advisor | During execution | Executor judgment / hard-decision trigger | Ask strong model for guidance | Medium | Very high | Advisor overuse or advice ignored |
| LiteLLM gateway | Request boundary | Rules, budgets, fallbacks, provider health | Provider/model route | Low | Medium | Policy may be request-level, not trajectory-aware |
| vLLM Semantic Router | Request/system boundary | Semantic, safety, modality, latency signals | Model / policy route | Low to medium | High | Rich policy surface needs calibration |
| MoA | Before high-value synthesis | Model collaboration design | Multiple agents/layers | High | Medium | Cost and correlated outputs |

**Key distinction.** The best production design is usually not a single row. A high-quality agent uses:

1. **Pre-call router** for easy classification and budget gating.
2. **Fast executor** for tool loops and local search.
3. **Verifier** after cheap outputs.
4. **Advisor** for hard planning or repair decisions.
5. **Escalation ledger** so cost and quality can be audited later.

---

## 5. Agent Runtime Design

### 5.1 Task slots

| Slot | Default model tier | Escalate when | Example |
|---|---|---|---|
| Intent classification | Fast / small | User stakes high or ambiguous | Decide whether request is coding, research, security, or planning. |
| Local search | Fast / small | Query rewrite repeatedly fails | Search docs, filenames, transcripts, code symbols. |
| Evidence extraction | Fast / mid | Evidence conflicts or citation binding fails | Extract paper claims and URLs. |
| Planning | Reasoning / advisor | Multi-system change or high reversibility risk | Decide architecture or research structure. |
| Tool execution | Fast / mid | Tool failure is unexplained or destructive | Run tests, commands, API calls. |
| Synthesis | Reasoning | Multi-source contradiction, novelty, or next-paper design | Compare papers and propose benchmark. |
| Verification | Mid / reasoning | Output affects user-visible artifact or safety boundary | Check citations, lints, tests, data claims. |
| Final review | Reasoning / advisor | Large blast radius or publishable artifact | Identify missing sources and unsupported claims. |

For the user's example, **local-doc search** should often run on a fast model because the hard work is retrieval mechanics. **Synthesis across retrieved documents** should route to a stronger reasoning model when the question asks for deep comparison, novelty, benchmark design, or research direction.

### 5.2 Routing signals

| Signal | How to measure | Escalation meaning |
|---|---|---|
| Task ambiguity | Intent entropy, multiple plausible plans, clarifying-question need | Strong planner or advisor |
| Evidence conflict | Retrieved sources disagree or citation checker fails | Strong synthesis / verifier |
| Tool risk | File mutation, credentials, deployment, irreversible command | Strong review or human approval |
| Context pressure | Window percentage, number of sources, compaction risk | Strong context planner |
| Cheap-model uncertainty | Self-consistency, semantic entropy, low verifier score | Strong model or cascade |
| Repeated failure | Same tool/test/search fails more than threshold | Strong debugger |
| Budget pressure | Per-task spend near cap | Stop, summarize, or ask approval |
| Latency SLO | User interaction needs fast response | Fast model unless high risk |
| User stakes | Legal, medical, security, money, production data | Strong model plus verifier |
| Novelty demand | “Deep research,” “next paper idea,” “architecture decision” | Strong synthesis path |

### 5.3 Reference architecture

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#8b5cf6', 'primaryTextColor': '#e2e8f0', 'primaryBorderColor': '#a78bfa', 'lineColor': '#94a3b8', 'secondaryColor': '#1e293b', 'tertiaryColor': '#0d1117', 'background': '#0d1117', 'mainBkg': '#1e293b', 'nodeBorder': '#a78bfa', 'clusterBkg': '#1e293b', 'clusterBorder': '#8b5cf6', 'titleColor': '#c084fc', 'edgeLabelBackground': '#1e293b' }}%%
flowchart TD
    UserTask["User task"] --> TaskAnalyzer["Task analyzer"]
    TaskAnalyzer --> Policy["Routing policy"]
    Policy --> FastExecutor["Fast executor model"]
    Policy --> ReasoningPlanner["Reasoning planner model"]
    Policy --> AdvisorTool["Strong advisor model"]
    FastExecutor --> ToolLoop["Tool and retrieval loop"]
    ReasoningPlanner --> PlanArtifact["Plan or synthesis frame"]
    AdvisorTool --> Guidance["Short guidance"]
    ToolLoop --> Verifier["Verifier and confidence checks"]
    PlanArtifact --> Verifier
    Guidance --> Verifier
    Verifier -->|"pass"| Output["User-visible output"]
    Verifier -->|"fail or uncertain"| Policy
    Output --> Trace["Router trace: cost, latency, route, outcome"]
    Trace --> Policy
```

### 5.4 Policy sketch

```python
def route_step(state):
    if state.user_stakes in {"security", "production", "money"}:
        return "reasoning_model_with_verifier"

    if state.step_type in {"local_search", "formatting", "simple_extraction"}:
        return "fast_model"

    if state.step_type in {"planning", "deep_synthesis", "architecture", "novel_idea"}:
        return "reasoning_model"

    if state.repeated_failures >= 2 or state.evidence_conflict:
        return "fast_executor_plus_strong_advisor"

    if state.cheap_model_uncertainty > state.uncertainty_threshold:
        return "cascade_to_reasoning_model"

    if state.budget_remaining < state.minimum_reasoning_budget:
        return "fast_model_then_stop_with_uncertainty"

    return "fast_model_with_verifier"
```

The policy should be **inspectable**. A production agent must log why it chose the fast path, why it escalated, what the stronger model changed, and whether the escalation improved the final outcome. This connects directly to the split-view monitoring chapter [`322-agent-split-view-monitoring-2026-deep-synthesis.md`](322-agent-split-view-monitoring-2026-deep-synthesis.md).

---

## 6. Benchmark Landscape

Existing routing benchmarks mostly evaluate one-shot query routing. Agent routing needs trajectory-level tasks:

| Benchmark family | What it tests | Missing for model routing |
|---|---|---|
| LLMRouterBench | Large-scale prompt-to-model assignment [LLMRouterBench](https://arxiv.org/abs/2601.07206v1) | No multi-step state or tool consequences. |
| MT-Bench / Arena-style prefs | Chat response preference | Weak for tool-use and trajectory repair. |
| SWE-bench | Coding issue resolution | Needs route attribution per search/edit/test step. |
| Terminal-Bench | Terminal task completion | Needs command-risk and debugger escalation signals. |
| BrowseComp / GAIA | Research and browsing | Needs search-vs-synthesis slot labels. |
| OSWorld / WebArena | GUI/browser tasks | Needs multimodal uncertainty and local side-effect routing. |
| AgentDojo | Tool-use security and prompt injection | Needs safety-triggered routing policies. |

**Benchmark gap.** There is no standard benchmark that asks: *given the same agent harness and task budget, which routing policy achieves the best success, latency, cost, and recoverability?*

---

## 7. Practical Deployment Patterns

### 7.1 Three-tier policy

| Tier | Model role | Typical tasks | Guardrail |
|---|---|---|---|
| Fast | Search, extraction, formatting, deterministic tool loops | Read local docs, parse logs, apply obvious edits | Must cite evidence or pass verifier |
| Strong | Planning, synthesis, debugging, high-risk review | Design architecture, compare papers, diagnose failures | Must produce route rationale |
| Advisor | Short intervention from strongest model | “Am I missing a better plan?” “Why did tests fail?” | Bounded token budget and trace record |

### 7.2 Economic rule of thumb

Use the cheap model when the **answer is mechanically checkable**. Use the reasoning model when the **choice of what matters** is the hard part. Use the advisor when the fast executor has the state and tools, but a single decision could change the trajectory.

This aligns with [`278-agent-unit-economics-2026.md`](278-agent-unit-economics-2026.md): model choice, prompt caching, routing by difficulty, and distillation multiply together. It also aligns with [`25-agentic-rag.md`](25-agentic-rag.md): retrieval can be cheap and iterative, but citation-grounded synthesis and contradiction resolution need stronger verification.

### 7.3 Observability fields

Every routed step should emit:

| Field | Example |
|---|---|
| `route.reason` | `local_search`, `evidence_conflict`, `tool_failure`, `high_stakes`, `deep_synthesis` |
| `route.policy_version` | `agent-router-v0.3` |
| `model.selected` | `fast`, `reasoning`, `advisor` |
| `model.candidates` | `fast`, `mid`, `reasoning` |
| `budget.before` / `budget.after` | token and dollar budget |
| `uncertainty.features` | self-consistency, verifier score, retrieval confidence |
| `escalation.trigger` | failed citation check, repeated test failure, ambiguous plan |
| `advisor.delta` | what changed after advisor call |
| `outcome` | pass, fail, partial, user-approved, refused |

Without this trace, teams cannot tell whether routing is saving money or silently lowering quality.

---

## 8. Next-Paper Ideas

### 8.1 `AgentRouterBench`

**Claim.** The field needs a trajectory-level benchmark for model switching in agents.

| Component | Design |
|---|---|
| Tasks | Local-doc research, code repair, browser research, tool-use debugging, citation-grounded synthesis |
| Policies | Always-fast, always-strong, pre-call router, cascade, advisor, sequential budget router |
| Metrics | Success, cost, latency, number of escalations, avoidable escalations, recovery after failure |
| Trace labels | Step type, route decision, uncertainty, verifier result, advisor delta |
| Baselines | FrugalGPT-style cascade, RouteLLM-style pre-router, AutoMix-style verifier, Claude advisor-style intervention |
| Publishability | Extends LLMRouterBench from query routing to agent trajectories. |

### 8.2 Advisor-mode ablation suite

**Question.** When should a fast executor ask a strong advisor?

| Ablation | Expected insight |
|---|---|
| Ask advisor only at planning | Measures up-front reasoning value. |
| Ask advisor after failures | Measures repair value. |
| Ask advisor before destructive tools | Measures risk reduction. |
| Ask advisor every N steps | Measures over-consultation cost. |
| Let advisor call tools | Tests whether advisor should remain advisory or become executor. |

This would turn Anthropic's product pattern into a reproducible research object [Claude advisor strategy](https://claude.com/blog/the-advisor-strategy), [Advisor tool docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool).

### 8.3 Multimodal routing signals

Computer-use agents need routing signals beyond text: screenshot ambiguity, UI-state mismatch, OCR uncertainty, DOM conflicts, terminal errors, port/process anomalies, and cursor/action reversibility. This connects model routing to the multimodal execution-record idea in [`322-agent-split-view-monitoring-2026-deep-synthesis.md`](322-agent-split-view-monitoring-2026-deep-synthesis.md).

### 8.4 Causal routing from production logs

Historical logs are biased: if the old policy sent hard tasks to Opus, then logged Sonnet failures underrepresent the tasks Sonnet never saw. Causal LLM routing explicitly points toward learning from observational data under biased treatment assignment [Causal LLM Routing](https://arxiv.org/pdf/2505.16037). A strong next paper would combine inverse propensity weighting, randomized exploration buckets, and task-level counterfactual evaluation.

### 8.5 Router observability and SLOs

A router should have service-level objectives:

| SLO | Why |
|---|---|
| Strong-call precision | Avoid wasting expensive calls. |
| Strong-call recall | Avoid cheap-model failures on hard tasks. |
| Escalation latency | Keep interactive agents usable. |
| Budget adherence | Prevent runaway trajectories. |
| Advisor usefulness | Measure whether advisor calls change outcomes. |
| Failure recoverability | Route to stronger models before loops collapse. |

---

## 9. Recommended Research Roadmap

1. **Build a route-labeled trace schema.** Extend agent traces with step type, model candidates, selected model, routing reason, uncertainty, cost, latency, verifier result, and outcome.
2. **Replay existing agent trajectories.** Label where a strong model would likely have helped and where a fast model was sufficient.
3. **Implement five baseline policies.** Always-fast, always-strong, rule-based slot router, confidence cascade, advisor-on-failure.
4. **Evaluate on mixed tasks.** Include local-doc research, code debugging, citation synthesis, browser tasks, and tool-risk tasks.
5. **Train a sequential router.** Use trajectory outcomes rather than one-shot answer preferences.
6. **Publish `AgentRouterBench`.** Report cost-success-latency Pareto curves and route-level failure analysis.

---

## 10. Final Takeaways

1. **Fast vs reasoning is not a model preference; it is a runtime policy.** The harness should route by step type, evidence state, risk, uncertainty, budget, and user stakes.
2. **Pre-call routers, cascades, verifiers, and advisors solve different parts of the problem.** A production agent should compose them rather than choose one.
3. **The next frontier is sequential routing.** Query routers are useful, but agents need policies that spend reasoning budget across a trajectory.
4. **Advisor mode is a high-signal bridge.** It preserves a fast executor while injecting stronger reasoning at decision points.
5. **Without observability, routing is just hidden cost cutting.** Every escalation and non-escalation should be traceable and evaluable.

---

## 11. Sources

- [FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance](https://arxiv.org/abs/2305.05176v1)
- [RouteLLM: Learning to Route LLMs with Preference Data](https://arxiv.org/abs/2406.18665v1)
- [AutoMix: Automatically Mixing Language Models](https://arxiv.org/pdf/2310.12963)
- [Leveraging Uncertainty Estimation for Efficient LLM Routing](https://arxiv.org/pdf/2502.11021)
- [Cascade Routing: Quality Estimators for Cost-Aware Cascades](https://files.sri.inf.ethz.ch/website/papers/dekoninck2024cascaderouting.pdf)
- [LLMRouterBench: A Massive Benchmark and Unified Framework for LLM Routing](https://arxiv.org/abs/2601.07206v1)
- [EvoRoute: Experience-Driven Self-Routing LLM Agent Systems](https://arxiv.org/abs/2601.02695v1)
- [Budget-Aware Agentic Routing](https://www.arxiv.org/pdf/2602.21227)
- [Towards Generalized Routing: Model and Agent Orchestration for Adaptive and Efficient Inference](https://arxiv.org/pdf/2509.07571)
- [R2-Router](https://arxiv.org/pdf/2602.02823)
- [Causal LLM Routing](https://arxiv.org/pdf/2505.16037)
- [Toward Super Agent System with Hybrid AI Routers](https://arxiv.org/pdf/2504.10519)
- [Mixture-of-Agents Enhances Large Language Model Capabilities](https://arxiv.org/pdf/2406.04692)
- [The advisor strategy: Give Sonnet an intelligence boost with Opus](https://claude.com/blog/the-advisor-strategy)
- [Advisor tool - Claude API Docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool)
- [LiteLLM GitHub API](https://api.github.com/repos/BerriAI/litellm)
- [RouteLLM GitHub API](https://api.github.com/repos/lm-sys/RouteLLM)
- [vLLM Semantic Router GitHub API](https://api.github.com/repos/vllm-project/semantic-router)
- [AutoMix GitHub API](https://api.github.com/repos/automix-llm/automix)
- [Together MoA GitHub API](https://api.github.com/repos/togethercomputer/MoA)
- [LLMRouterBench GitHub API](https://api.github.com/repos/ynulihao/LLMRouterBench)
