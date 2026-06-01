# 36 -- Autogenesis: A Self-Evolving Agent Protocol

**Definition.** Autogenesis (NTU / Stanford / Princeton / CityU HK, arXiv:2604.15034, April 2026) is a protocol-level framework enabling AI agents to evolve their own resources -- prompts, agents, tools, environments, memory -- with formal state management, versioned interfaces, lifecycle tracking, and auditable lineage. It achieves this through two layers: RSPL (Resource Substrate Protocol Layer), which models five entity types as protocol-registered resources, and SEPL (Self Evolution Protocol Layer), which implements a closed-loop operator interface (Reflect -> Select -> Improve -> Evaluate -> Commit) with atomic rollback. On GAIA Test, Autogenesis achieves 89.04% accuracy, and on HLE, 59.6% (second only to Claude Mythos Preview).

## Core Innovation

Autogenesis reframes self-improvement from an implicit, fragile process into an **explicit, governed, protocol-level operation.** Prior work -- Voyager, Reflexion, Hyperagents -- improves agent behavior inside an otherwise fixed substrate. Autogenesis treats every agent component as a first-class, typed, versioned resource with a formal lifecycle.

**The key architectural insight:** decouple *what evolves* (resources: prompts, tools, memory) from *how it evolves* (the SEPL protocol). This separation means the evolution mechanism can be swapped (TextGrad, GRPO, Reinforce++) while the resource substrate remains stable -- and resources can be evolved independently without a monolithic retraining event.

**Dual-layer protocol design:**

### RSPL (Resource Substrate Protocol Layer) -- "What can evolve"

| Resource Type | Description | Example URI |
|---|---|---|
| **Prompt** | System prompts, role prompts, few-shot templates | `prompt://researcher@v5` |
| **Agent** | Subagent definitions, tool allowlists, posture | `agent://code-reviewer@v3` |
| **Tool** | Schemas, executors, permission metadata | `tool://arxiv-search@v2` |
| **Environment** | Sandboxes, worktrees, credential scopes | `env://research-sandbox@v1` |
| **Memory** | Episodic, semantic, scratchpad stores | `mem://session-log@v12` |

Each resource has:
- A **URI** (globally unique identifier)
- A **version** (monotonically increasing)
- A **schema** (typed interface)
- A **lifecycle state** (draft -> active -> deprecated -> retired)

Resources are **passive** -- they cannot modify themselves. All state changes must go through the SEPL protocol.

### SEPL (Self Evolution Protocol Layer) -- "How to evolve safely"

A closed-loop operator interface with five atomic operations:

```
                    +============================+
                    |  1. Reflect (rho)          |
                    |  Map execution trajectory  |
                    |  to causal failure         |
                    |  hypothesis               |
                    |  ("semantic gradient")     |
                    +============+===============+
                                 |
                    +============v===============+
                    |  2. Select (sigma)         |
                    |  Generate concrete         |
                    |  modification proposal     |
                    |  (prompt edit, code        |
                    |   rewrite, schema change)  |
                    +============+===============+
                                 |
                    +============v===============+
                    |  3. Improve (iota)         |
                    |  Apply proposal via RSPL   |
                    |  interface; produce        |
                    |  candidate state           |
                    +============+===============+
                                 |
                    +============v===============+
                    |  4. Evaluate (epsilon)     |
                    |  Score candidate state     |
                    |  against performance       |
                    |  metrics + safety          |
                    |  invariants                |
                    +============+===============+
                                 |
                    +============v===============+
                    |  5. Commit (kappa)         |
                    |  Accept update only if     |
                    |  success criteria met;     |
                    |  enforce monotonic         |
                    |  improvement               |
                    +============================+
```

### AGS (Autogenesis System) -- the runtime

A multi-agent system built on the Autogenesis protocol:
- **Bus architecture:** Loose coupling via message passing; agents communicate through the bus, not direct calls.
- **Workflow:** Plan -> parallel sub-agent execution -> trajectory recording -> failure-triggered self-evolution -> new capability registered -> reused in subsequent tasks.
- **Sub-agents:** Planning Agent, Deep Researcher, Browser-use Agent, Deep Analyzer, Vibe Coding Agent.

## Architecture (AGS System)

```
+============================================================+
|                     Agent Bus (Message Router)               |
+==+==========+===========+===========+===========+===========+
   |          |           |           |           |
+--v----+ +--v----+ +----v--+ +-----v-+ +------v-+
|Planning| |Deep   | |Browser| |Deep   | |Vibe    |
|Agent   | |Resear-| |-use   | |Analy- | |Coding  |
|        | |cher   | |Agent  | |zer    | |Agent   |
+--+-----+ +--+----+ +---+---+ +---+---+ +---+----+
   |          |           |         |          |
   +----------+-----------+---------+----------+
              |
   +----------v------------------------------------+
   |              RSPL Resource Store              |
   |  prompt:// | agent:// | tool:// | env:// | mem:|
   +----------+------------------------------------+
              |
   +----------v------------------------------------+
   |              SEPL Evolution Engine            |
   |  Reflect -> Select -> Improve -> Eval -> Commit|
   +-----------------------------------------------+
```

## Key Results -- with Numbers

| Benchmark | Autogenesis Score | Comparison | Notes |
|---|---|---|---|
| **GAIA Test** | **89.04%** | Prior SOTA: 87.38% | +1.66 pp |
| **GAIA Validation** | **93.33%** | Agent-Evo variant | Highest reported |
| **GAIA Level 3** | **81.63%** | Baseline: 61.22% | +33.3% relative improvement |
| **HLE** | **59.6%** | Claude Mythos Preview: 1st; Autogenesis: 2nd | Second overall |
| **AIME** (gpt-4.1 base) | Up to **+71.4%** | Over base gpt-4.1 | Largest relative gain |
| **LeetCode** (5 languages) | Near-perfect (C++, Java) | Pass rate +10.1% to +26.7% across languages | Multi-language improvement |

**Protocol comparison -- Autogenesis vs. existing standards:**

| Capability | AGP (Autogenesis) | Google A2A | Anthropic MCP |
|---|---|---|---|
| **Lifecycle management** | Full (draft->active->deprecated->retired) | Partial | Partial |
| **Version tracking** | Full, with lineage | No | No |
| **Safe update interface** | Yes (SEPL atomic operations) | No | No |
| **Self-evolution closed loop** | Yes (Reflect->Select->Improve->Evaluate->Commit) | No | No |
| **Audit and rollback** | Yes (atomic version swap, lineage preserved) | No | No |

Autogenesis is not competing with A2A (agent-to-agent communication) or MCP (tool integration) -- it operates at a different layer: the *lifecycle and evolution* of the resources those protocols expose.

## Methodology Critique

**Strengths:**
- The separation of RSPL (what) from SEPL (how) is clean and principled. It means the protocol doesn't prescribe an optimization method -- TextGrad, GRPO, or a human operator can all drive the SEPL loop.
- Formal lifecycle states (draft -> active -> deprecated -> retired) with versioned interfaces bring software engineering discipline to agent self-modification.
- GAIA Level 3 improvement (+33.3% relative) demonstrates the protocol's value on the hardest reasoning tasks.
- HLE second place (behind Claude Mythos Preview) is competitive positioning for an academic project.
- Open-source release (github.com/DVampire/Autogenesis) enables independent verification.

**Weaknesses:**
- The protocol is described but implementation details are sparse -- how is "Reflect" implemented concretely? What does the causal failure hypothesis format look like?
- GAIA and HLE are the primary evals; no evaluation on coding benchmarks (SWE-bench), web tasks (ClawBench), or production safety (LinuxArena). The protocol's generality is asserted across domains but not demonstrated.
- "Monotonic improvement" enforced by the Commit step assumes the evaluation metric is correct and cannot be gamed -- a strong assumption given reward hacking in any optimization loop (see [21-llm-as-judge-trajectory-eval.md](21-llm-as-judge-trajectory-eval.md)).
- The AGS multi-agent system is a specific implementation; the claimed protocol generality would be strengthened by showing SEPL driving evolution in a non-AGS agent system.
- Version explosion (thousands of resource versions) could make the operator interface unreadable. Periodic squashing is mentioned but not specified.

## Lyra Adoption Plan

**Phase 1 -- Resource cataloging.**
Catalog all of Lyra's agent resources using the RSPL taxonomy: list every prompt, every tool, every memory store, every subagent definition. Assign URIs, versions, and lifecycle states. This alone is valuable even without the SEPL evolution loop -- it makes Lyra's configuration auditable and rollback-able.

**Phase 2 -- SEPL-inspired evaluation gates.**
For any resource change (prompt edit, tool schema update, skill modification), implement the SEPL Evaluate-before-Commit pattern: run a golden eval suite before accepting the change. Gate on non-regression. This is git + CI applied to agent config, not just code.

**Phase 3 -- Lifecycle management.**
Track each Lyra resource through formal lifecycle states. Deprecate old versions rather than silently replacing them. Provide lineage messages ("prompt/researcher@v5: added edge-case instructions for paper-year verification").

**Phase 4 -- Controlled self-evolution (aspirational).**
If Lyra reaches a maturity level where self-modification is desired, implement SEPL-compatible evolution with strict eval gating, atomic rollback, and human oversight on high-risk resources. Start with low-risk resources (scratchpad format, skill descriptions) before evolving core prompts or tool schemas.

**Phase 5 -- Protocol contribution.**
Consider implementing AGP-compatible resource URIs for any Lyra components that could interoperate with other Autogenesis-based systems.

## Trade-offs

| Trade-off | Autogenesis's resolution | Lyra implication |
|---|---|---|
| **Self-evolution vs. stability** | SEPL eval gating enforces non-regression | Apply to Lyra's configuration; human review for high-risk resources |
| **Version granularity vs. version explosion** | Periodic squashing recommended | Version major changes; squash minor tweaks monthly |
| **Autonomy vs. human oversight** | Protocol supports both; policy determines who drives SEPL | Human-in-the-loop for core prompts/tools; automated for low-risk resources |
| **Resource abstraction vs. implementation complexity** | RSPL adds a layer of indirection | Implement incrementally; start with cataloging, add evolution later |
| **Protocol generality vs. domain-specific optimization** | SEPL is policy-agnostic | Plug in Lyra-specific eval suites and gating criteria |

## Nested References to Foundational Work

- **Hyperagents / DGM-H** ([45-hyperagents-self-modification.md](45-hyperagents-self-modification.md)): Meta's approach; more focused on the meta-level editing procedure being self-editable. Autogenesis is more protocol-operational.
- **Reflexion** ([14-reflexion.md](14-reflexion.md)): narrow self-improvement via verbal reflections; a subset of SEPL's Reflect step.
- **Voyager** ([19-voyager-skill-libraries.md](19-voyager-skill-libraries.md)): skill-library accumulation; could be framed as Memory + Tool resources under RSPL.
- **Memory files** ([09-memory-files.md](09-memory-files.md)): a simple static analogue -- versioned memory as files.
- **Skills** ([04-skills.md](04-skills.md)): the mechanism that would be managed by Autogenesis' Tool resource type.
- **MCP** ([07-model-context-protocol.md](07-model-context-protocol.md)): tool protocol Autogenesis' Tool resource type would wrap.
- **LLM-as-Judge** ([21-llm-as-judge-trajectory-eval.md](21-llm-as-judge-trajectory-eval.md)): the evaluation infrastructure SEPL's Evaluate step depends on.
- **Hooks** ([05-hooks.md](05-hooks.md)): the interception mechanism that could trigger SEPL evolution on failure.
- **GLM-5** ([31-glm-5-agentic-engineering.md](31-glm-5-agentic-engineering.md)): weight-level self-improvement via RL; Autogenesis is protocol-level.

## When to Use (and When Not To)

**Use** an Autogenesis-like protocol when:
- Your agent system has many evolving parts (prompts, tools, skills, memory schemas) that need versioning and audit trails.
- You want controlled self-improvement with software engineering discipline (versioning, rollback, eval gating).
- You have the evaluation infrastructure to gate changes reliably -- evolution without eval is worse than stasis.
- Multiple teams or agents contribute to the same resource pool and need coordination.

**Do NOT** when:
- The system is small -- a git repo with manual config management and code review suffices.
- You cannot afford the evaluation budget -- the SEPL Evaluate step requires running evals on every proposed change.
- You need strict human sign-off on every resource change -- the protocol supports this but adds overhead relative to a simple approval workflow.
- Your agent's resources change infrequently (quarterly rather than weekly) -- the protocol overhead exceeds the benefit.

## References

- arXiv:2604.15034 -- "Autogenesis: A Self-Evolving Agent Protocol" (NTU, April 2026). https://arxiv.org/abs/2604.15034
- GitHub: DVampire/Autogenesis. https://github.com/DVampire/Autogenesis
- Google A2A (Agent-to-Agent) protocol -- comparison point for agent communication.
- Model Context Protocol specification. https://modelcontextprotocol.io/
- DGM-H / Hyperagents (arXiv:2603.19461). https://arxiv.org/abs/2603.19461
- Reflexion (arXiv:2303.11366). https://arxiv.org/abs/2303.11366
- Voyager (arXiv:2305.16291). https://arxiv.org/abs/2305.16291
- "Agentic Context Engineering" (arXiv:2510.04618). https://arxiv.org/abs/2510.04618
