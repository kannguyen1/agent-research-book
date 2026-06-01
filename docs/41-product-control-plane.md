# 41 -- The Product Control Plane for Multi-Agent Systems

**Definition.** Adaline Labs' "Missing Product Layer for Multi-Agent Systems" (April 2026) argues that the reason most agentic AI pilots die before production is not model capability but the absence of a **product control plane** -- the governance layer *above* the models that handles authority distribution, task handoffs, user visibility, and failure recovery. The piece proposes four essential primitives -- **Permissions, Handoffs, Visibility, Recovery** -- and the PM/engineering discipline around them.

## Problem it solves

The article's blunt observation: roughly 1 in 10 agentic AI use cases reach production, not because the models can't do the work, but because teams over-invest in agent capability and under-invest in the governance surface. Gartner named multi-agent systems a top-10 strategic technology trend for 2026, predicting 40% of enterprise apps will include task-specific agents by year's end. The gap between this prediction and the 10% production rate is the product control plane.

Without an explicit product control plane, multi-agent systems fail predictably:

- An agent performs an action it shouldn't have authority for (Permissions gap).
- Context is lost when work transfers between agents (Handoffs gap).
- The user can't see what the system is doing or intervene (Visibility gap).
- When things go wrong, there is no recovery path -- just an error message (Recovery gap).

Each gap is a PM-shaped problem disguised as engineering, or an engineering-shaped problem disguised as product. The control plane makes the interface between the two explicit.

### 2026 evidence of the gap

The timing of the article is not coincidental. Several data points from early 2026 illustrate why the control plane is the binding constraint:

- **Anthropic's agent behavior analysis (2026):** The 99.9th percentile session length grew from 10 to 40 minutes; human interventions dropped from 5.4 to 3.3 per session. Agents are operating more autonomously, for longer -- making visibility and recovery proportionally more important.
- **March 2026 trace-based assurance framework:** Identified five failure classes in multi-agent systems; three manifest specifically at handoff boundaries (loops, deadlocks, role drift).
- **Linux Foundation's Agent-to-Agent Protocol (A2A):** Crossed 150 supporting organizations in its first year -- signaling that the industry recognizes inter-agent communication needs standards, and the control plane is where those standards are enforced.

## Mechanism -- the four primitives

### 1. Permissions (semantic, not just access-level)

Go beyond RBAC. Each agent's authority is defined not just by "can access tool X" but "can perform operation O on data D under condition C."

```
┌─────────────────────────────────────────────────────────────┐
│              SEMANTIC PERMISSION MODEL                       │
│                                                              │
│  RBAC (coarse):                  Semantic (fine):            │
│  ┌──────────────────┐            ┌──────────────────────┐    │
│  │ Role: support    │            │ Operation: refund     │    │
│  │ Access: orders   │            │ Data: order.amount    │    │
│  │ Tools: read,     │            │ Condition: ≤$50       │    │
│  │        write     │            │         AND           │    │
│  └──────────────────┘            │  order.age ≤ 30 days  │    │
│                                  │ Require: explicit OK  │    │
│  Can access all orders           └──────────────────────┘    │
│  Can write anywhere               Can only refund ≤$50,     │
│  No per-operation constraints     ≤30-day-old orders         │
└─────────────────────────────────────────────────────────────┘
```

The semantic model prevents the most common production failure: "the agent was technically allowed to do it, but it shouldn't have." Example: a customer-support agent can read order details but can issue refunds only under $50 and only for orders in the last 30 days.

Key design principles:
- Permissions are dynamic and per-agent, not flat/inherited.
- Deny-lists exist alongside allow-lists -- sometimes what an agent must NOT do is as important as what it may do.
- Conditions can reference temporal windows, dollar amounts, user trust tiers, and multi-factor signals.
- A February 2026 research paper on AI delegation mechanics emphasized dynamic permissions tied to trust metrics -- an agent's authority expands as its reliability is demonstrated.

### 2. Handoffs (the highest-risk moments)

A handoff is when agent A's work becomes agent B's responsibility. Handoffs carry three risks:

1. **Incomplete context:** Agent B starts with less information than Agent A had. The transfer schema must specify exactly what context transfers.
2. **Ambiguous authority:** After the handoff, who owns the task? Can Agent A still act on it? Can the user override?
3. **Invisible failures:** Neither agent may recognize the handoff went wrong. There is no built-in "handoff failed" signal unless you design one.

```
┌──────────────────────────────────────────────────────────────┐
│                 HANDOFF SPECIFICATION                         │
│                                                               │
│  Agent A (Support Triage) ─────handoff────> Agent B (Refunds) │
│                                                               │
│  TRANSFER SCHEMA:                                             │
│    - order_id: string (required)                              │
│    - customer_context: {name, tier, history}                  │
│    - reason_for_handoff: enum (required)                      │
│    - urgency: low | medium | high                             │
│                                                               │
│  AUTHORITY TRANSITION:                                        │
│    - Agent A: retains read-only access                        │
│    - Agent B: receives full execution authority               │
│    - Override: user can reassign at any time                  │
│                                                               │
│  FAILURE DETECTION:                                           │
│    - Timeout: 120s without Agent B acknowledgment             │
│    - State check: Agent B reports task state ≠ claimed        │
│    - Attribution: failure logged against both agents          │
└──────────────────────────────────────────────────────────────┘
```

The March 2026 trace-based assurance framework identified five failure classes at handoff boundaries: loops (A→B→A→B...), deadlocks (each waiting for the other), role drift (Agent B acts outside its scope), context loss (B starts with insufficient info), and error propagation (A's mistake poisons B's work). Each class has an engineering mitigation; the control plane must explicitly address each.

### 3. Visibility (for users and operators)

Users need to understand what the multi-agent system is doing *while it's doing it*, not just in postmortem. The control plane defines:

- **User-visible states:** "I'm gathering information from 3 sources", "Agent B is drafting the reply", "Waiting for your approval on a refund". These are designed by product, not emergent from engineering logs.
- **Operator-facing telemetry:** Trajectory traces (every tool call, every handoff), handoff logs (with context diffs), permission-denial logs (what was blocked and why), latency attribution (which agent caused delays).
- **Auditability:** Any session must be fully reconstructable from traces -- for debugging, compliance, and trust-building.

The visibility surface is the product differentiator: two multi-agent systems with identical agent quality differ dramatically in user trust based on what the user can see and understand.

### 4. Recovery (explicit fallback paths)

Plan for failure, not hope against it. The control plane specifies:

```
┌──────────────────────────────────────────────────────────────┐
│                   RECOVERY PATHS                              │
│                                                               │
│  Primary path fails                                           │
│       │                                                      │
│       ├──> [Path 1] RETRY with modified parameters            │
│       │         (simpler prompt, narrower scope, higher k)    │
│       │                                                      │
│       ├──> [Path 2] FALLBACK to simpler workflow              │
│       │         (delegate to single agent, use template)      │
│       │                                                      │
│       ├──> [Path 3] DEGRADE gracefully                       │
│       │         (return partial result with caveat)           │
│       │                                                      │
│       └──> [Path 4] ESCALATE to human                        │
│                (with context package: what was tried,         │
│                 what failed, what the human should decide)    │
│                                                               │
│  Each path: named, tested, monitored, time-boxed.             │
│  "Return an error message" is abandonment, not recovery.      │
└──────────────────────────────────────────────────────────────┘
```

The four recovery paths must be tested regularly -- ideally in production via chaos engineering ([53-chaos-engineering-next-era.md](53-chaos-engineering-next-era.md)). A recovery path that exists on paper but has never been exercised will fail when you need it.

## Concrete pattern -- PRD discipline for multi-agent systems

The piece argues PRDs should specify, before a line of agent code is written:

```
PRD Requirements for Multi-Agent Workflow:

Agents:
  - name, role, scope, tool access, explicit prohibitions

Permissions:
  - operations x data x conditions
  - prohibited operations (explicit deny list)
  - authority-expansion criteria (when does trust increase?)

Delegation conditions:
  - when agent A hands off to B (signals, triggers)
  - criteria for agent selection (why B, not C?)

Handoff specification:
  - transferred context schema (required and optional fields)
  - authority transition: who owns the task after handoff
  - failure attribution rules: who is accountable for what

User-visible states:
  - enum of visible states + display text + estimated duration
  - user actions available at each state (approve, redirect, cancel)

Escalation triggers:
  - when to involve a human
  - who is paged (on-call rotation)
  - what context the human receives

Success definition:
  - what "done" means in a multi-step, multi-agent task
  - verification: how do we know it actually succeeded?
```

Engineering side, before production launch:

```
- Agent-step tracing with full execution graph reconstruction
- Handoff logging with failure flagging for incomplete context transfers
- Permission denial telemetry as diagnostic signal
- Trajectory-level evaluation (not just endpoint scoring)
- Per-path recovery tests (exercise every fallback)
- Audit trail: reconstructable session for any past interaction
- Hard launch gate on trajectory eval scores, fallback rate, and denial rate
```

## Lyra relevance

Lyra is inherently a multi-agent system (researcher, verifier, planner, synthesizer). The product control plane maps directly onto Lyra's architecture:

1. **Permissions for Lyra subagents.** Each Lyra research subagent needs semantic permissions: which sources can it fetch? Which files can it write? Under what conditions can it claim a finding is "verified"? The control plane formalizes what is currently implicit.
2. **Handoffs between research phases.** When the planner hands off to the researcher, and the researcher to the verifier, the handoff schema (research question, gathered sources, confidence scores) is the control plane's transfer context.
3. **Visibility for Lyra's users.** Lyra's research sessions need user-visible states ("Searching 15 sources", "Cross-verifying claims", "Drafting synthesis") -- not just a spinner and a final report.
4. **Recovery for research dead-ends.** When Lyra hits a dead end (no sources found, contradictory claims, insufficient data), the recovery path should be designed: retry with broader search, fall back to a narrower claim, escalate to human with a "this is what I tried" package.
5. **Trajectory-level evaluation.** Lyra's output should be evaluated not just on final report quality but on the trajectory: did it explore diverse sources? Did it notice contradictions? Did it recover gracefully from dead ends?

## Variants and related techniques

- **Permission modes** ([06-permission-modes.md](06-permission-modes.md)) -- the coarse dial; Adaline's semantic permissions are the fine-grained extension.
- **Hooks** ([05-hooks.md](05-hooks.md)) -- deterministic enforcement of permissions and handoff invariants. Every handoff can trigger a PreToolUse hook that validates the transfer schema.
- **Human-in-the-loop** ([23-human-in-the-loop.md](23-human-in-the-loop.md)) -- Recovery's ultimate path; the control plane specifies when and how.
- **Observability / tracing** ([24-observability-tracing.md](24-observability-tracing.md)) -- the Visibility substrate; without traces, the control plane is blind.
- **Verifier/evaluator loops** ([11-verifier-evaluator-loops.md](11-verifier-evaluator-loops.md)) -- automated handoff-quality checks.
- **Chaos engineering for agents** ([53-chaos-engineering-next-era.md](53-chaos-engineering-next-era.md)) -- exercising recovery paths in production.
- **A2A Protocol** -- the Linux Foundation standard for inter-agent communication; the control plane is where A2A messages are validated and routed.

## Trade-offs and design tensions

- **Permission granularity vs. complexity.** Semantic permissions with fine-grained conditions are more powerful but harder to configure, audit, and debug. Start coarse, refine as failures surface.
- **Visibility vs. cognitive load.** Showing users every agent step builds trust but overwhelms. Surface the right granularity: enough to understand, not enough to drown.
- **Recovery thoroughness vs. latency.** Four recovery paths with full retries add latency. Time-box each path; the user's patience is finite.
- **Control plane as overhead.** For a single-agent system with tightly-scoped tools, the full four-primitive control plane is over-engineered. Scale the control plane to the problem.

## Failure modes and anti-patterns

- **"We'll figure out handoffs later."** Handoffs are where most agentic systems fail; deferring design of the transfer schema is deferring the hardest problem. Every handoff you add without a schema introduces a failure mode.
- **Permissions as RBAC.** Access control alone doesn't prevent "allowed but inappropriate" actions. Semantic constraints are load-bearing.
- **Visibility as logs.** Backend logs aren't visibility *to users*. Surface agent state in the product, designed by PM, not emergent from `console.log`.
- **Recovery as error-handling.** Catching exceptions is not recovery; named fallback paths, each tested in production, are.
- **Engineering-only framing.** The product control plane is a PM artifact as much as engineering. Treat it as product scope, not a backend implementation detail.
- **Copy-paste from single-agent patterns.** Single-agent permission models transfer poorly to multi-agent; the emergent authority conflicts only appear with multiple agents.
- **Trust transitivity assumption.** Agent A trusting Agent B does not mean the system should trust what Agent B produces without verification. Trust is not transitive in multi-agent systems.

## When to use (and when not to)

**Use** product-control-plane thinking when:
- You're building any multi-agent system (including one-user-one-agent-plus-subagents like Lyra).
- You want the system to reach production, not just demo.
- You have multiple stakeholders (end users, operators, auditors).
- Your agents have real-world side effects (email, payments, file deletion).

**Scope down** when:
- The "system" is a single agent with tightly-scoped tools; single-agent primitives (permission modes + hooks + HITL) suffice.
- No meaningful handoffs exist; you're building a monolithic tool, not a system.
- The cost of a control plane exceeds the risk it mitigates (trivial apps, internal-only demos).

## References

- Adaline Labs, "The Missing Product Layer for Multi-Agent Systems" (April 2026). https://labs.adaline.ai/p/multi-agent-systems-product-control-plane
- Anthropic Engineering, "Building agents with the Claude Agent SDK". https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk
- Cognition AI, "Don't Build Multi-Agents". https://cognition.ai/blog/dont-build-multi-agents
- LangChain Deep Agents. https://blog.langchain.com/deep-agents/
- Claw-Eval (arXiv:2604.06132). https://arxiv.org/abs/2604.06132
- Linux Foundation A2A Protocol. https://a2a-protocol.org
- Gartner, "Top 10 Strategic Technology Trends 2026".
- Related files: [05-hooks.md](05-hooks.md), [06-permission-modes.md](06-permission-modes.md), [11-verifier-evaluator-loops.md](11-verifier-evaluator-loops.md), [23-human-in-the-loop.md](23-human-in-the-loop.md), [24-observability-tracing.md](24-observability-tracing.md), [53-chaos-engineering-next-era.md](53-chaos-engineering-next-era.md).
