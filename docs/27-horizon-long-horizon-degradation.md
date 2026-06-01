# 27 -- HORIZON: Diagnosing Long-Horizon Agent Failure

**Definition.** HORIZON (Holistic Observations for Reasoning and faIlure analyZis in lOng-horizoN agents, UW-Madison / UC Berkeley / Georgia Tech, arXiv:2604.11978, April 2026) is a cross-domain diagnostic benchmark and methodology for understanding *why* LLM agents fail as tasks get longer -- not just *that* they do. It introduces agent-independent horizon metrics, a 7-category failure taxonomy grounded in FMEA (Failure Mode and Effects Analysis) principles, and a trajectory-grounded LLM-as-Judge pipeline calibrated against human annotators (human-judge agreement: kappa = 0.84).

## Core Innovation

HORIZON makes three methodological contributions that advance agent engineering beyond aggregate pass-rate reporting:

**1. Agent-independent horizon definition.** Prior benchmarks conflate task difficulty with agent inefficiency. HORIZON defines three orthogonal metrics that characterize a task *independent of the agent attempting it*:

| Metric | Definition | Why it matters |
|---|---|---|
| **Intrinsic Horizon (H*)** | Minimum effective actions an optimal policy requires | Captures irreducible task complexity |
| **Compositional Depth (s)** | Number of nested sub-goals or conditional branches | Captures planning complexity beyond linear execution |
| **Coordination Overhead (epsilon)** | Extra actions for multi-goal management and task switching | Captures real-world parallelism and context-switching cost |

These are established via expert demonstrations and oracle solvers, not by measuring a particular model's behavior.

**2. Structured horizon extension.** Two complementary strategies scale tasks predictably:
- **Depth Extension**: Insert intermediate sub-tasks between existing actions. Monotonically increases H*. Suited for fixed-initial-state domains (OS, Database).
- **Breadth Extension**: Combine independent tasks into composite workflows with coordination overhead. Suited for variable-initial-state domains (Web, Embodied).

**3. Process-level failure attribution, not aggregate scoring.** The 7-category taxonomy distinguishes process-level failures (72.5% of all failures: planning errors, missed environment changes, misunderstood instructions, history compounding) from design-level failures (27.5%: memory limitation, catastrophic forgetting, false assumptions). Crucially, categories are non-mutually-exclusive -- multiple failures compound per trajectory.

## Architecture

```
        Task Suite (3,100+ trajectories, 4 domains)
        Web | OS | Embodied | Database
                     |
        +------------v------------+
        | Horizon Extension Engine |
        | - Depth: insert sub-tasks|
        | - Breadth: combine tasks |
        +------------+------------+
                     |
        +------------v------------+
        |   Agent Execution       |
        |   Model + Tools + Env   |
        |   Capture full trajectory|
        +------------+------------+
                     |
        +------------v------------+
        |  LLM-as-Judge Pipeline  |
        |  Reads trajectory       |
        |  Assigns failure labels |
        |  Cites step evidence    |
        +------------+------------+
                     |
        +------------v------------+
        |  7-Category Taxonomy    |
        |  Process-level (72.5%): |
        |  1. Environment Disturb.|
        |  2. Ill-defined Instr.  |
        |  4. Planning Error      |
        |  6. History Error Accum.|
        |  Design-level (27.5%):  |
        |  3. False Assumption    |
        |  5. Catastrophic Forget.|
        |  7. Memory Limitation   |
        +-------------------------+
```

## Key Results

| Finding | Detail | Implication |
|---|---|---|
| **Non-linear degradation** | Agents maintain near-optimal success at short/mid horizons, then collapse abruptly at domain-specific thresholds | Aggregate pass rates hide a qualitative regime shift |
| **Post-collapse model parity** | After the collapse, no performance differential between models -- even SOTA models fail identically | Base-model scaling alone won't restore reliability |
| **Embodied collapses earliest** | Minimal compositional depth triggers failure (precise, dependent action demands) | Physical-world agents need the most architectural support |
| **Web breaks at low-to-mid depth** | Dynamic UIs, compounding context loss | DOM-awareness and state-tracking more important than model scale |
| **OS/Database partially robust** | Procedural and symbolic resilience defers collapse to higher depth | Structured environments provide natural guardrails |
| **Planning + memory dominate** | As horizon increases, planning and memory failures become overwhelming bottlenecks | Where to invest harness effort: planning verification and memory augmentation |
| **Process failures: 72.5%** | Planning errors, missed environment changes, misunderstood instructions | Fixable via harness improvements (verification loops, state tracking) |
| **Design failures: 27.5%** | Memory limitation, catastrophic forgetting, false assumptions | Require architectural changes (longer context, better memory systems) |

**Inter-annotator agreement:** kappa = 0.61. **Human-Judge agreement:** kappa = 0.84. The judge pipeline is calibrated well enough for at-scale reproducible labeling.

## Methodology Critique

**Strengths:**
- Agent-independent horizon metrics are a genuine breakthrough. Most prior work measures "task difficulty" as "how often models fail," which is circular. HORIZON's oracle-based H*, s, and epsilon are independently measurable.
- The FMEA-grounded taxonomy with non-mutually-exclusive categories reflects real failure complexity better than single-cause attribution.
- 3,100+ trajectories across 4 domains is substantial.
- Open leaderboard (xwang2775.github.io/horizon-leaderboard) provides community calibration.

**Weaknesses:**
- The four domains (Web, OS, Embodied, Database) don't include coding harnesses, the most commercially important agent domain. Extending HORIZON to coding tasks with nested tool calls is left as future work.
- Oracle solvers for H* estimation require expert demonstrations, which don't exist for novel tasks. The methodology is strong for curated benchmarks but doesn't auto-scale.
- The judge pipeline was calibrated on only 40 pilot trajectories. kappa = 0.84 against humans is strong but the calibration set is small.
- Breadth Extension risks creating composite tasks with artificial coordination patterns unlike real user workflows.
- Non-mutually-exclusive categories add richness but complicate quantitative comparison between systems (if multiple failures occur, which "caused" the final failure?).

## Lyra Adoption Plan

**Phase 1 -- HORIZON dashboard.**
Implement a HORIZON-style failure attribution dashboard in Lyra's observability stack. For every agent run that fails, the Lyra verifier ([11-verifier-evaluator-loops.md](11-verifier-evaluator-loops.md)) already produces a trajectory. Route this trajectory through an LLM judge calibrated on the HORIZON taxonomy, producing an attribution label with cited step evidence. Store results in the trace infrastructure ([24-observability-tracing.md](24-observability-tracing.md)).

**Phase 2 -- Class-specific mitigations.**
Map each failure class to a harness intervention:
- **Planning Error (category 4):** activate plan-mode verification before tool calls with high blast radius. ([03-plan-mode.md](03-plan-mode.md))
- **Catastrophic Forgetting (category 5):** increase compaction aggressiveness or inject mid-trajectory context summaries. ([08-context-compaction.md](08-context-compaction.md))
- **Environment Disturbance (category 1):** add pre-action state checks as hook-enforced invariants. ([05-hooks.md](05-hooks.md))
- **Memory Limitation (category 7):** extend the agent with multi-session continuity. ([10-multi-session-continuity.md](10-multi-session-continuity.md))

**Phase 3 -- Structured horizon extension for Lyra's own eval.**
Define Lyra-specific H* metrics for common task categories (code review, PR generation, dependency upgrade). Use depth/breadth extension to generate increasingly complex eval suites from simple seeds.

**Phase 4 -- Judge recalibration.**
Periodically recalibrate Lyra's judge against human annotators (monthly cadence). Version the rubric. Track judge drift as a metric.

## Trade-offs

| Trade-off | HORIZON's resolution | Lyra consequence |
|---|---|---|
| **Diagnosis depth vs. eval throughput** | Judge pipeline enables scale but adds per-run cost | Accept one extra LLM call per failed trajectory |
| **Taxonomy granularity vs. annotator agreement** | 7 non-exclusive categories; kappa = 0.84 human-judge | Use coarser roll-up (process vs. design) for automated alerts |
| **Horizon extension vs. ecological validity** | Depth/breadth extension is controlled but synthetic | Complement with real-user trajectory analysis |
| **Judge cost vs. human review** | Judge is cheaper but drifts over time | Monthly human recalibration; flag high-stakes failures for human review |

## Nested References to Foundational Work

- **LLM-as-Judge & trajectory eval** ([21-llm-as-judge-trajectory-eval.md](21-llm-as-judge-trajectory-eval.md)): the parent methodology HORIZON's judge pipeline inherits from.
- **Context compaction** ([08-context-compaction.md](08-context-compaction.md)): direct mitigation for catastrophic forgetting and memory limitation failure classes.
- **Plan mode** ([03-plan-mode.md](03-plan-mode.md)): mitigation for planning error failures.
- **Verifier/evaluator loops** ([11-verifier-evaluator-loops.md](11-verifier-evaluator-loops.md)): detection mechanism for history error accumulation.
- **Multi-session continuity** ([10-multi-session-continuity.md](10-multi-session-continuity.md)): architectural attack on the horizon problem itself (split work across sessions).
- **Claw-Eval** ([38-claw-eval.md](38-claw-eval.md)): trajectory-aware evaluation with evidence channels -- complementary to HORIZON's attribution-first approach.
- **ReAct** ([13-react.md](13-react.md)): the agent loop pattern whose failure modes HORIZON catalogs.
- **Reflexion** ([14-reflexion.md](14-reflexion.md)): self-correction mechanism that can mitigate some HORIZON failure classes.

## When to Use (and When Not To)

**Use** HORIZON-style diagnostics when:
- You run enough agent traffic (hundreds of trajectories/week) that aggregate pass rates are no longer informative.
- You suspect horizon-dependent failures (if your tasks span >5 tool calls, you almost certainly have them).
- You have engineering capacity to address failures class-by-class rather than blanket "make the prompt better."
- Your agent operates in domains where process-level failures dominate (most real agents do -- 72.5% in HORIZON's sample).

**Do NOT** use when:
- You have very few runs (<50/week) -- stick to human trajectory review.
- Your agent's failures are overwhelmingly environmental (network timeouts, API quota exhaustion) -- attribution is unhelpful.
- You lack the engineering capacity to act on attribution labels -- diagnosis without treatment is measurement theater.
- Tasks are consistently short-horizon (<3 tool calls) -- horizon-dependent failures haven't kicked in yet.

## Deeper Analysis: Horizon-Dependent Failure as a Regime Shift

The paper's most important conceptual contribution is reframing long-horizon failure as a qualitative regime shift, not gradual degradation. Consider the evidence:

- **Pre-collapse regime:** Agents maintain near-optimal success rates. Additional steps don't degrade performance. The harness's context management and the model's reasoning capacity are sufficient.
- **Collapse threshold:** At a domain-specific horizon, performance drops sharply. This threshold is predictable from the domain's structural properties (dynamic UIs for Web, precise action demands for Embodied, procedural structure for OS/Database).
- **Post-collapse regime:** After the threshold, model quality ceases to matter. Claude Opus 4.6, GPT-5.4, and smaller models fail at approximately the same rate. This is the regime shift: the bottleneck is no longer model capability but architectural limitation.

The policy implication: **investing in better models without improving the agent architecture moves the collapse threshold slightly but does not eliminate the regime shift.** The harness, not the model, determines post-collapse performance.

### Domain-Specific Collapse Mechanisms

| Domain | Collapse Trigger | Why it matters for Lyra |
|---|---|---|
| **Embodied** | Minimal compositional depth (precise, dependent action chains) | If Lyra controls physical systems, this is the first failure mode |
| **Web** | Low-to-mid compositional depth (dynamic DOM, compounding context loss) | If Lyra does web research, DOM-tracking robustness is critical |
| **OS** | Higher depth threshold (procedural resilience from command-line structure) | Lyra's coding tasks inherit OS resilience |
| **Database** | Higher depth threshold (symbolic operations are naturally composable) | Structured queries provide natural horizon resilience |

### The Planning-Memory Double Bind

As horizon increases, planning failures and memory failures form a reinforcing cycle: planning errors create state that memory systems must track; memory limitations cause forgetting of plan context, leading to further planning errors. Breaking this cycle requires attacking both sides simultaneously: stronger plan verification (see [03-plan-mode.md](03-plan-mode.md)) and better memory management (see [08-context-compaction.md](08-context-compaction.md), [10-multi-session-continuity.md](10-multi-session-continuity.md)).

## The FMEA Heritage

HORIZON's taxonomy adapts Failure Mode and Effects Analysis (FMEA), a methodology developed in aerospace and automotive engineering for systematically cataloging how systems fail. The adaptation to agent trajectories is novel:

- **Traditional FMEA:** Identify failure modes, assess severity/occurrence/detectability, prioritize mitigations.
- **HORIZON's FMEA adaptation:** Identify failure modes per trajectory, classify by process vs. design level, attribute with step evidence, aggregate across trajectories to prioritize harness improvements.

The paper's innovation is making FMEA operational for agent systems at scale via the LLM-judge pipeline. Without the judge, FMEA requires human annotation that doesn't scale to production agent fleets. The kappa=0.84 human-judge agreement validates that the judge is good enough for this purpose.

## References

- arXiv:2604.11978 -- "HORIZON: The Long-Horizon Task Mirage? Diagnosing Where and Why Agentic Systems Break". https://arxiv.org/abs/2604.11978
## Harness-Aware Evaluation: What HORIZON Would Measure in Lyra

If HORIZON's methodology were applied directly to Lyra's agent runs, what would the dashboard show? Hypothetical but instructive:

**Horizon buckets for Lyra's typical tasks:**
- Short (1-3 tool calls): Code snippet generation, simple file reads, single-paper summarization
- Medium (4-10 tool calls): Multi-file refactoring, dependency upgrades, test generation
- Long (11-30+ tool calls): Deep research synthesis, multi-repo analysis, security audit across codebase

**Predicted failure class distribution:**
- Short-horizon failures: dominated by False Assumption (category 3) -- the agent assumes file structure or API behavior incorrectly.
- Medium-horizon failures: Planning Error (category 4) and Environment Disturbance (category 1) become dominant.
- Long-horizon failures: Catastrophic Forgetting (category 5) and Memory Limitation (category 7) are the binding constraints.

**Highest-ROI mitigations for Lyra:**
1. For Planning Error: strengthen plan-mode verification ([03-plan-mode.md](03-plan-mode.md)) with explicit pre-action state checks
2. For Catastrophic Forgetting: inject mid-trajectory milestone summaries via hooks ([05-hooks.md](05-hooks.md))
3. For Memory Limitation: extend effective context via multi-session continuity ([10-multi-session-continuity.md](10-multi-session-continuity.md))

## Relationship to Agentic Engineering Training

HORIZON's findings have direct implications for GLM-5-style agentic RL training ([31-glm-5-agentic-engineering.md](31-glm-5-agentic-engineering.md)). If the dominant failure modes at long horizons are memory limitation and catastrophic forgetting, then:
- Training trajectories should be sampled at the long-horizon tail, not uniformly across horizon lengths.
- Rewards should penalize forgetting (losing track of earlier constraints) as heavily as task failure.
- Async RL infrastructure must handle trajectories that fail for architectural reasons (not model reasons) -- filtering out environment-noise-corrupted samples without filtering out informative failure trajectories.

This is the bridge between HORIZON's diagnostic methodology and GLM-5's training infrastructure: diagnose what fails at long horizons, then design training to address those specific failure modes.

- HORIZON Leaderboard. https://xwang2775.github.io/horizon-leaderboard
- LangSmith evaluation docs. https://docs.smith.langchain.com/evaluation
- "Evaluation and Benchmarking of LLM Agents: A Survey", arXiv:2507.21504. https://arxiv.org/html/2507.21504v1
- Chip Huyen, "AI Engineering" (O'Reilly) -- evaluation chapter.
- FMEA (Failure Mode and Effects Analysis) -- the industrial methodology HORIZON's taxonomy adapts.
