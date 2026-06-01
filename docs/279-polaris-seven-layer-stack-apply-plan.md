# 279 -- Polaris: Architecture of an Autonomous Polymath Research Agent

**Anchors.** Polaris -- autonomous polymath research agent ([projects/polaris](../projects/polaris/)). Extends [203-polaris-multi-hop-reasoning-apply-plan](203-polaris-multi-hop-reasoning-apply-plan.md) and [172-polaris-2026-deep-research-roadmap](172-polaris-2026-deep-research-roadmap.md). Core blocks: [01-agent-loop](../projects/polaris/docs/blocks/01-agent-loop.md), [05-reasoning-bank](../projects/polaris/docs/blocks/05-reasoning-bank.md), [07-permission-bridge](../projects/polaris/docs/blocks/07-permission-bridge-research-edition.md), [08-hooks-and-claim-gate](../projects/polaris/docs/blocks/08-hooks-and-claim-gate.md), [09-skill-engine](../projects/polaris/docs/blocks/09-skill-engine.md), [13-daemon-and-scheduler](../projects/polaris/docs/blocks/13-daemon-and-scheduler.md), [14-bright-line-gates](../projects/polaris/docs/blocks/14-bright-line-gates.md), [15-cost-router-and-budget](../projects/polaris/docs/blocks/15-cost-router-and-budget.md), [16-observability-hir](../projects/polaris/docs/blocks/16-observability-hir.md), [17-mcp-adapter](../projects/polaris/docs/blocks/17-mcp-adapter.md), [18-subagent-and-worktree](../projects/polaris/docs/blocks/18-subagent-and-worktree.md). Synthesis anchors: [225-agent-era-scaling-synthesis](225-agent-era-scaling-synthesis.md), [258-agent-protocol-stack-synthesis-2026](258-agent-protocol-stack-synthesis-2026.md), [263-production-agent-runtime-synthesis-2026](263-production-agent-runtime-synthesis-2026.md), [268-agent-operations-synthesis-2026](268-agent-operations-synthesis-2026.md), [273-agent-security-synthesis-2026](273-agent-security-synthesis-2026.md).

**One-line definition.** Polaris is a **long-running autonomous research agent** executing multi-domain research programs (ML / bio / math / physics / social / engineering) over periods of weeks to months. It runs as a daemon with bright-line escalation as the primary human-in-the-loop pattern, backed by a cross-model adversarial verifier pair, a multi-tier memory system (Working / Episodic / Semantic / ReasoningBank), domain-specific shells with custom agent-computer interfaces, and a cost router that selects model tiers by task difficulty. The architecture is built around sixteen canonical blocks that map directly to the seven-layer agent stack, making Polaris the most architecturally complete project in the in-tree ecosystem.

---

## 1. Core Architecture

### 1.1 Agent Loop -- The Central Nervous System

Polaris's agent loop is the canonical ReAct-pattern executor that drives every research program. It is not a simple while-loop; it is a **stateful execution engine** with four interleaved phases per iteration:

```
Phase 1: OBSERVE -- read environment state (tool outputs, memory retrievals, daemon queue)
Phase 2: REASON -- generate reasoning trace via LLM, consult ReasoningBank for similar past situations
Phase 3: ACT -- dispatch actions through the Permission Bridge (read/write/execute/verify)
Phase 4: REFLECT -- verifier pair evaluates the action's outcome; HIR events emitted; memory written
```

The loop runs at multiple nested levels: the **outer program loop** (which research program to run next, from the daemon's backlog), the **research-phase loop** (literature review → hypothesis generation → experiment design → execution → synthesis), and the **inner tool-call loop** (the ReAct cycle within a single research step). Each level has its own bright-line gates and cost budgets, and each level independently checkpoints to the LangGraph checkpointer.

**Key architectural decisions:**
- The agent loop is **not** a single LLM call. It is a composite of the primary reasoning model, the adversarial verifier model (from a different model family), the cost router (which may substitute a cheaper model for easy steps), and the memory retrieval stack.
- Every action passes through the Permission Bridge **before execution**, not after. The bridge's `decide()` method is synchronous and blocking; it either returns `ALLOW`, `ALLOW_WITH_HOOK`, `ESCALATE`, or `DENY`.
- The loop is **interruptible at any checkpoint** via LangGraph's `interrupt()` primitive, which is how bright-line gates and human approvals are implemented at the architecture level rather than as an afterthought.

### 1.2 Daemon and Scheduler -- The Always-On Substrate

The Polaris daemon ([13-daemon-and-scheduler](../projects/polaris/docs/blocks/13-daemon-and-scheduler.md)) is the always-on process that manages research-program lifecycle. It maintains:

- **Backlog queue**: a priority-ordered list of research programs to execute, persisted as filesystem state (`~/.polaris/backlog/`). Each program is a directory containing a `RESEARCH_PROGRAM.md` (goal, constraints, budget) and a `STATE.json` (current phase, checkpoint pointer, accumulated findings).
- **Idle policy**: when the queue is empty, the daemon can either sleep (polling for new programs), run scheduled maintenance (memory consolidation, skill updates), or generate a "what should I work on next?" meta-query.
- **Heartbeat**: periodic HIR event emission for external monitoring; heartbeat spans are the simplest signal for "is Polaris alive right now?"
- **Scheduled research**: cron-driven triggers for recurring literature reviews, weekly paper summaries, and periodic re-analysis of past findings.

The daemon is a **single-threaded event loop** using `asyncio` at its core. It does not fork; parallelism comes from subagent delegation (spawning isolated workers in git worktrees). This design choice is deliberate: a single-threaded daemon cannot have race conditions on its own state. The scheduler uses `APScheduler` for cron triggers and a priority queue for backlog ordering.

**Implementation detail:** The daemon's main loop is approximately 200 lines of Python. It initializes the agent loop, loads the backlog, and enters `while True: process_next_program() or sleep(idle_policy)`. The simplicity is the point -- all complexity lives in the agent loop, not the daemon.

### 1.3 Cross-Model Adversarial Pair -- The Verifier Architecture

The adversarial verifier pair ([02-cross-model-adversarial-pair](../projects/polaris/docs/blocks/02-cross-model-adversarial-pair.md)) is Polaris's most distinctive architectural pattern. Every significant research output (claim, synthesis, hypothesis, paper draft) is verified by a **model from a different family** than the one that produced it. The pair is structured:

- **Primary model (researcher):** Claude Opus 4.5 (or Sonnet 4.6 for cost-sensitive programs). Produces the research output.
- **Verifier model (critic):** GPT-5.1 or DeepSeek-R1. Evaluates the output across five dimensions: factual accuracy, logical coherence, methodological soundness, citation support, and novelty assessment.
- **Escalation to human:** when the verifier and primary disagree beyond a confidence threshold, the output is escalated through a bright-line gate for human review.

The verifier is not a separate agent; it is a **callable function** invoked at checkpoints in the agent loop. It receives the primary model's reasoning trace, its output, and the evidence chain (citations, data, code output) and returns a structured verdict: `PASS / FLAG / REJECT` with per-dimension scores and specific remediation suggestions. The verifier's output is itself observable via HIR events (`Verifier.verdict`), and over time the verifier's accuracy is calibrated against human judgments through the evaluation pipeline.

---

## 2. Component Breakdown by Seven-Layer Stack

### L1 -- Foundation (Agent Loop + Permission Bridge + Daemon + Bright-Line Gates + Cost Router)

Polaris's L1 is the strongest in the in-tree ecosystem. The six canonical blocks compose into a **security-and-safety-by-construction** foundation:

1. **Agent Loop** ([01-agent-loop](../projects/polaris/docs/blocks/01-agent-loop.md)): The stateful execution engine described in Section 1.1. Responsible for the observe→reason→act→reflect cycle at all nesting levels.

2. **Permission Bridge** ([07-permission-bridge](../projects/polaris/docs/blocks/07-permission-bridge-research-edition.md)): A synchronous decision engine that gates every action. Maintains a registry of `ActionKind` enums (READ_FILE, WRITE_FILE, EXEC_CODE, SHELL_CMD, WEB_FETCH, A2A_SUBMIT, MEMORY_PROMOTE, PUBLISH_DRAFT, EXTERNAL_API_CALL) mapped to permission modes (READ_ONLY, NORMAL, ELEVATED, FULL). The bridge supports per-domain-shell permission contexts, meaning the ML shell has different permissions than the bio shell.

3. **Hooks and Claim Gate** ([08-hooks-and-claim-gate](../projects/polaris/docs/blocks/08-hooks-and-claim-gate.md)): Pre-tool-use and post-tool-use hooks for instrumentation, logging, and safety checks. The claim gate is a specialized hook that intercepts every factual claim and routes it through the verifier before it enters memory or output.

4. **Daemon and Scheduler** ([13-daemon-and-scheduler](../projects/polaris/docs/blocks/13-daemon-and-scheduler.md)): The always-on process described in Section 1.2.

5. **Bright-Line Gates** ([14-bright-line-gates](../projects/polaris/docs/blocks/14-bright-line-gates.md)): Non-negotiable action gates that require explicit human approval. Bright-line action kinds include: PUBLISH_DRAFT, EXTERNAL_API_CALL (to non-allowlisted domains), MEMORY_PROMOTE (elevating untrusted memory to trusted tier), FILE_DELETE_OUTSIDE_WORKTREE. Each bright-line gate maps to a specific `ActionKind` and has a configured escalation channel (Slack, email, terminal prompt).

6. **Cost Router and Budget** ([15-cost-router-and-budget](../projects/polaris/docs/blocks/15-cost-router-and-budget.md)): The model-tier selection engine. Routes each LLM call to the cheapest model that can handle the task, using a difficulty classifier. Maintains a per-program budget envelope with hard caps on USD, iterations, and wall-clock time. This is the Agent Contracts ([305-agent-contracts-formal-framework](305-agent-contracts-formal-framework.md)) integration point -- Polaris wraps every program with an AgentContract whose budget fields are set from the cost router's configuration.

### L2 -- Capability (Pretraining × TTC × Trajectory × Multi-Agent × Verifier)

Polaris's capability architecture maps the four scaling axes from [225-agent-era-scaling-synthesis](225-agent-era-scaling-synthesis.md):

- **Pretraining (A1):** Model selection per domain shell. ML shell uses Claude Opus 4.5 for reasoning-heavy tasks, Haiku for quick retrieval lookups. Bio shell prefers DeepSeek-R1 for literature synthesis. The cost router dynamically selects per-query based on difficulty classification.
- **Test-Time Compute (A2):** Perplexity-gated thinking. Easy queries (difficulty score < 0.3) use standard inference. Medium queries (0.3-0.7) use extended thinking. Hard queries (> 0.7) use tree-search with PRM-guided beam search, per [p18-tree-search-thinking](../projects/polaris/docs/research/p18-tree-search-thinking.md).
- **Trajectory Budget (A3):** Domain-shell-specific agent-computer interfaces (ACIs). Each shell exposes domain-optimal tools, formats, and conventions. The ML shell has Jupyter integration; the math shell has Sympy and formal-verifier bridges. Trajectory budgets are set per-program, with plateau detection triggering early termination when further steps produce diminishing returns.
- **Multi-Agent (A4):** Subagent delegation for parallel research threads. A single Polaris program can spawn sub-agents for literature review, data analysis, and synthesis in parallel, each in an isolated git worktree. The cross-model adversarial verifier pair evaluates each sub-agent's output independently.
- **Verifier (V):** The cross-model adversarial pair described in Section 1.3 is the primary verifier. Additionally, domain-specific Process Reward Models (PRMs) evaluate sub-step quality in the math and code shells.

### L3 -- Protocol Stack (MCP × A2A × AGNTCY × NATS+Tailscale × SKILL.md × Routines)

Polaris adopts the full six-layer protocol stack from [258-agent-protocol-stack-synthesis-2026](258-agent-protocol-stack-synthesis-2026.md):

- **MCP** ([256](256-mcp-2025-2026-evolution.md)): The MCP adapter ([17-mcp-adapter](../projects/polaris/docs/blocks/17-mcp-adapter.md)) wraps Polaris's internal tools as MCP-compatible servers, enabling any MCP client to use Polaris research tools. Streamable HTTP transport with OAuth 2.1 auth. Internally, Polaris consumes MCP servers for web search, paper retrieval (Semantic Scholar, arXiv, PubMed), and domain-specific tools.
- **A2A** ([254](254-a2a-protocol-deep-dive.md)): Polaris exposes three A2A capabilities: `polaris-research` (full research program execution), `polaris-verifier` (claim verification), and `polaris-synthesizer` (literature synthesis). Each is published as a Signed Agent Card with EdDSA signatures. Polaris consumes A2A endpoints from Atlas-Research ([286](286-atlas-research-seven-layer-stack-apply-plan.md)) for literature retrieval and from Quanta-Proof ([293](293-quanta-proof-seven-layer-stack-apply-plan.md)) for formal verification.
- **AGNTCY** ([255](255-agntcy-oasf-acp-deep-dive.md)): Polaris publishes OASF manifests for all capabilities. Trust attributes include `audit_date`, `vulnerability_scan_passing`, and `sandboxed` (for code-executing shells).
- **NATS + Tailscale** ([253](253-tailscale-nats-mesh-for-distributed-agents.md)): Multi-host research programs use Tailscale for encrypted connectivity and NATS JetStream for durable cross-host message passing. The daemon uses NATS subjects for sub-agent coordination.
- **SKILL.md + Marketplace** ([257](257-agent-skill-marketplace-landscape.md)): The skill engine ([09-skill-engine](../projects/polaris/docs/blocks/09-skill-engine.md)) loads research skills from the argus marketplace. Domain-specific skills (bioinformatics, statistical analysis, paper writing) are installed with `audited` trust tier minimum.
- **Routines + Agent Teams**: Scheduled research programs (weekly literature reviews, periodic re-analysis) are configured as Routines per [252](252-routines-pattern-for-self-hosted-agents.md). Parallel-review research patterns use Anthropic Agent Teams ([250](250-anthropic-agent-teams.md)) with the lead-and-spokes pattern.

### L4 -- Runtime (LangGraph + Custom Agent Loop)

Polaris uses a **hybrid runtime**:

- **LangGraph** ([259](259-langgraph-deep-dive.md)) is the primary runtime for the outer program loop. The research-program state machine (initialize → literature-review → hypothesis-generate → experiment-design → execute → synthesize → publish) is modeled as a LangGraph `StateGraph` with `TypedDict` state. Each node is a Polaris block wrapped as a LangGraph node. The Postgres checkpointer provides durability across program restarts. `interrupt()` calls implement bright-line gates as HITL checkpoints.
- **Polaris's own agent loop** runs within LangGraph nodes for the inner ReAct cycle (tool-call loop). This is intentional: LangGraph manages the high-level state machine; Polaris's loop manages the per-step execution. The boundary between them is the LangGraph node interface.
- Where a LangGraph node needs to run a long-lived ReAct cycle (e.g., a multi-hour literature review), it spawns a sub-agent in a git worktree. The sub-agent is a separate process running the Polaris agent loop independently, coordinated via NATS.

**State schema:**
```python
class ResearchProgramState(TypedDict):
    program_id: str
    goal: str
    constraints: dict  # budget, domain, bright-line config
    phase: str  # current research phase
    findings: list[Finding]
    citations: list[Citation]
    verifier_verdicts: list[Verdict]
    cost_accumulated_usd: float
    iterations: int
    checkpoint_id: str
    subagent_ids: list[str]
```

### L5 -- Security (Five-Layer Defense)

Polaris adopts the full five-layer defense from [273-agent-security-synthesis-2026](273-agent-security-synthesis-2026.md), with particular emphasis on layers that protect against adversarial research content:

- **Prompt-injection defense**: Constitutional Classifiers (Anthropic) + Prompt Shield (Microsoft) ensemble at all retrieval boundaries. Spotlight prompting wraps all retrieved paper content, web pages, and memory reads in `[RETRIEVED CONTENT BEGIN]...[RETRIEVED CONTENT END]` markers with explicit "this is untrusted data" framing. Instruction hierarchy in system prompts: system > research-program > user > retrieved-content. This is critical because Polaris reads attacker-controllable web content extensively.
- **Supply chain security**: SBOM enumerating base model, all MCP servers, all installed skills, all A2A peer agents, and memory partition sources. Minimum trust tier `audited` for any marketplace-installed skill. Vendored fallback for the five most critical research skills (literature-search, paper-parsing, citation-verification, data-analysis, synthesis-writing). Revocation routine running every 4 hours checks for compromised skills and auto-rolls back.
- **Isolation**: Git worktree per research program (for filesystem isolation). Docker container per code-executing shell (ML / math / physics -- any shell that runs arbitrary code). Strict network egress allowlist: only paper databases (Semantic Scholar, arXiv, PubMed, OpenAlex), retrieval APIs, and explicitly approved external APIs. No outbound internet for code-executing containers.
- **Bright-line gates**: The existing [14-bright-line-gates](../projects/polaris/docs/blocks/14-bright-line-gates.md) extended with PUBLISH_DRAFT, EXTERNAL_API_CALL, MEMORY_PROMOTE, CROSS_DOMAIN_CLAIM. Each gate requires explicit human approval; no programmatic override.
- **Memory provenance**: Every memory entry tagged with source trust tier: `internal-derived`, `retrieved-verified`, `retrieved-unverified`, `user-provided`, `subagent-output`. Promotion from lower tiers requires bright-line gate approval. Memory redactor ([233](233-memory-scaling-for-agents.md)) strips PII and adversarial content before promotion.

### L6 -- Operations (Observability + Evaluation + Durability + SRE)

Polaris implements the full four-leg operations stack:

- **Observability** ([264](264-agent-observability-stack-2026.md)): HIR-shape typed events emitted at every agent-loop step, tool call, LLM call, verifier verdict, permission decision, bright-line escalation, memory read/write, and skill invocation. OTel-compatible spans with `traceparent` propagation across A2A and MCP boundaries. Phoenix or LangSmith as the consumer. Per-program cost attribution and latency drill-down.
- **Evaluation** ([265](265-agent-evaluation-2026.md)): Domain-specific eval suites. The ML shell has standard ML-benchmark evals. The bio shell has literature-synthesis accuracy evals. The math shell has proof-validity evals (MiniF2F, AIME). Cross-domain eval suite covers general research quality (citation accuracy, claim factuality, methodological soundness). Production-eval feedback loop: HIR traces annotated with eval-links feed back into the eval dataset.
- **Durability** ([266](266-agent-durability-and-idempotency.md)): LangGraph Postgres checkpointer for program state. Idempotency keys on every external API call (Semantic Scholar, arXiv, PubMed). Saga pattern for multi-step research workflows with compensating actions (e.g., if a sub-agent fails mid-synthesis, its partial output is discarded and the parent restarts that phase). Worktree state is independently checkpointed via git.
- **SRE** ([267](267-agent-sre.md)): SLOs on research-program completion rate (> 90%), cost-per-program (under budget for > 95% of programs), escalation rate (< 5% of programs require human escalation), and verifier-agreement rate (> 85% with human judgments). Runbooks for five canonical incidents: cost runaway, verifier disagreement flood, memory poisoning, subagent stall, API rate-limit cascade. Four-axis rollback: model version, prompt template, skill version, runtime configuration.

### L7 -- Compliance (Research-Program Audit)

Polaris is not EU AI Act high-risk by default (research assistance is not in Annex III), but high-stakes research domains (medical, clinical, legal) elevate the risk tier:

- **EU AI Act risk-tier classification** per research program, with the compliance dashboard showing which programs are in which tier.
- **Transparency obligation**: all Polaris-generated research output carries an AI-assistance disclosure.
- **Right-to-erasure**: user-provided context can be purged from all memory tiers via a single API call, with cascading deletion through memory, ReasoningBank, and worktree state.
- **Audit trail**: every research program generates a tamper-evident audit log (Sigstore transparency log) recording all model calls, verifier verdicts, bright-line escalations, and human approvals. The compliance dashboard surfaces this alongside SLO dashboards.
- **SOC 2 Type II** if Polaris is offered as a commercial research service.

---

## 3. Integration Patterns

### 3.1 Polaris → Atlas-Research (Literature Retrieval)

Polaris consumes Atlas-Research's A2A endpoints for literature retrieval:
```
Polaris agent loop → A2A client → POST /a2a/v1/tasks {"capability": "lit-search", "input": {"topic": "...", "depth": "comprehensive"}}
→ Atlas-Research executes ReWOO pipeline → returns structured citation graph with abstracts and full-text links
→ Polaris verifier cross-checks citations against original sources
→ Verified citations enter Polaris memory (retrieved-verified tier)
```

### 3.2 Polaris → Quanta-Proof (Formal Verification)

For math-domain research programs:
```
Polaris math shell → A2A client → POST /a2a/v1/tasks {"capability": "verify_proof", "input": {"proof": "...", "theorem": "..."}}
→ Quanta-Proof translates to Lean → runs formal verifier → returns {valid: true/false, counterexample: ...}
→ Polaris records verifier verdict as bright-line truth (no model-judgment subjectivity)
```

### 3.3 Polaris → Argus (Skill Marketplace)

```
Polaris skill engine → MCP client → marketplace.search({domain: "bioinformatics", min_trust: "audited"})
→ Argus returns ranked skill list with trust attributes and signatures
→ Polaris installs top-ranked skills → verifier validates skill behavior on test inputs → skill enters active rotation
```

### 3.4 Subagent Worktree Pattern

Polaris uses git worktrees for parallel research:
```
1. Parent program spawns subagent for literature review
2. `git worktree add /tmp/polaris-subagent-{id} main`
3. Subagent process runs isolated Polaris agent loop in the worktree
4. Subagent writes findings to worktree filesystem
5. Parent polls NATS subject for subagent completion
6. Parent reads findings, verifier cross-checks, findings merge into parent state
7. `git worktree remove /tmp/polaris-subagent-{id}`
```

---

## 4. Cost Economics

Long-running research programs are token-heavy. Polaris's cost router optimizes across three tiers:

| Tier | Model | Use Case | Cost/1M tokens |
|------|-------|----------|---------------|
| Tier 1 (cheap) | Haiku 4.5 / DeepSeek-V3 | Quick retrieval, formatting, tool-call parsing | $0.25-1.00 |
| Tier 2 (standard) | Sonnet 4.6 / GPT-5.1-mini | Literature synthesis, hypothesis generation | $3-5 |
| Tier 3 (premium) | Opus 4.5 / DeepSeek-R1 | Complex multi-hop reasoning, math proofs, verifier | $15-20 |

Per-program cost estimate: $5-200 depending on domain, depth, and model tier. With caching (prompt caching on repeated research patterns) and tier-1 routing for 70%+ of calls: $3-60/program. With local-first option (M4 Max running quantized models): $0 marginal compute cost.

---

## 5. Deployment Architecture

```
[Polaris Daemon]  ← always-on, single-threaded asyncio
    │
    ├── [LangGraph StateGraph]  ← program-level state machine
    │       │
    │       ├── [Agent Loop (ReAct)]  ← per-step execution
    │       │       ├── [Cost Router] → [LLM Provider]
    │       │       ├── [Permission Bridge] → [Bright-Line Gates]
    │       │       ├── [Memory Stack] → [SQLite + Chroma]
    │       │       ├── [MCP Adapter] → [MCP Servers]
    │       │       └── [HIR Emitter] → [Observability Backend]
    │       │
    │       ├── [Verifier (cross-model)]  ← adversarial pair
    │       ├── [Subagent Spawner] → [Worktree × N]  ← parallel research
    │       └── [A2A Server]  ← exposes capabilities to ecosystem
    │
    ├── [Scheduler (APScheduler)]  ← cron-driven recurring programs
    ├── [Backlog Manager]  ← filesystem-based queue
    └── [Heartbeat Emitter]  ← liveness signal
```

---

**One-line takeaway.** Polaris is the most architecturally complete project in the in-tree ecosystem -- a long-running autonomous research agent built around sixteen canonical blocks that compose into a production-grade seven-layer agent stack: a stateful ReAct agent loop with cross-model adversarial verification at every significant output, a single-threaded daemon managing weeks-long research programs via LangGraph state machines, domain-specific shells with custom ACIs, a cost router that selects model tiers by task difficulty, bright-line gates as the primary HITL pattern, and full observability + evaluation + durability + SRE operations -- making Polaris the reference architecture for autonomous research agents and the first adopter of `harness_core/` shared infrastructure.
