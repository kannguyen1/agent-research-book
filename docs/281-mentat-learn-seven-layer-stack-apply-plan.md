# 281 -- Mentat-Learn: Architecture of a Multi-Channel Self-Improving Personal Assistant

**Anchors.** Mentat-Learn -- self-improving multi-channel personal assistant ([projects/mentat-learn](../projects/mentat-learn/)). Fuses OpenClaw (multi-channel gateway), SemaClaw (DAG teams + SOUL.md + PermissionBridge), Hermes Agent (closed skill-learning loop + Honcho dialectic user model). Extends [210-mentat-learn-collaborative-apply-plan](210-mentat-learn-collaborative-apply-plan.md). Synthesis anchors: [225](225-agent-era-scaling-synthesis.md), [258](258-agent-protocol-stack-synthesis-2026.md), [263](263-production-agent-runtime-synthesis-2026.md), [268](268-agent-operations-synthesis-2026.md), [273](273-agent-security-synthesis-2026.md), [277](277-agent-ux-patterns-2026.md).

**One-line definition.** Mentat-Learn is a **per-user, always-on personal assistant** operating across Slack, WhatsApp, Telegram, email, iMessage, web, and voice channels -- all through a single coherent SOUL.md-anchored persona. It runs a Hermes-style closed skill-learning loop that extracts reusable skills from completed interactions, submits them to argus's curator for review, and re-installs them from the marketplace. Its architecture is optimized for the $5-VPS deployment envelope, targeting small-tier local models with cloud offload for hard tasks, and anchored by persona fidelity as its load-bearing service-level indicator.

---

## 1. Core Architecture

### 1.1 Multi-Channel Gateway -- The OpenClaw Pattern

The multi-channel gateway is the entry point through which all user interactions flow. It is an adapter layer that normalizes heterogeneous channel protocols into a single internal message format:

```
 [Slack]  [WhatsApp]  [Telegram]  [Email]  [iMessage]  [Web]  [Voice]
    │         │           │          │         │          │       │
    └─────────┴───────────┴──────────┴─────────┴──────────┴───────┘
                                │
                    [Channel Adapter Layer]
                      (normalize to InternalMessage)
                                │
                      [Message Router]
                     (to Persona Engine)
```

Each channel adapter is a self-contained module that:
1. **Listens** for inbound messages via the channel's native API (Slack RTM/Events API, WhatsApp Business API, Telegram Bot API, IMAP for email, BlueBubbles/AirMessage for iMessage, WebSocket for web, WebRTC/Realtime API for voice).
2. **Normalizes** the message into an `InternalMessage` dataclass: `{channel, user_id, thread_id, text, attachments, timestamp, is_direct_message}`.
3. **Routes** the normalized message to the Persona Engine for processing.
4. **Dispatches** the Persona Engine's response back through the same channel, preserving threading and formatting conventions.

The message router uses a priority queue: direct messages (DM) are highest priority, followed by @-mentions, followed by thread replies, followed by ambient channel messages. This ensures that explicit user requests are never starved by background processing.

**Implementation detail:** Each channel adapter runs as an `asyncio.Task` within the daemon's event loop. Adapters are stateless -- session state lives in the Persona Engine and the Memory Stack. If an adapter crashes (API rate limit, network error, auth expiry), it is restarted independently without affecting other channels.

### 1.2 Persona Engine -- SOUL.md + Honcho Dialectic User Model

The Persona Engine is the identity layer that makes Mentat-Learn feel like one coherent assistant across all channels:

- **SOUL.md Persona Partition:** A YAML-frontmatter document defining the assistant's identity, tone, constraints, knowledge domains, and behavioral rules. The SOUL.md is the highest-trust memory artifact -- it is never modified by the agent itself (only by the user or during supervised persona updates). Every LLM call prepends the SOUL.md as part of the system prompt, ensuring consistent identity across all channels.
  ```yaml
  ---
  name: "Mentat"
  tone: "warm-professional"
  constraints:
    - never_share_personal_data
    - always_confirm_before_external_send
  domains:
    - personal_productivity
    - research_assistance
    - code_review
  behavioral_rules:
    - greet_on_first_daily_interaction: true
    - summarize_context_after_24h_silence: true
  ---
  ```

- **Honcho Dialectic User Model:** A learned representation of "who the user is to the agent." It tracks: user preferences (communication style, decision-making patterns, delegation comfort), user knowledge (what the user knows so the agent doesn't over-explain), user goals (active projects, recurring needs), and user emotional state (detected from message tone, used to modulate response style). The Honcho model is updated after every interaction through a lightweight fine-tuning pass on the interaction history.

- **Context Assembly Pipeline:** When a message arrives, the Persona Engine assembles context in this order: (1) SOUL.md persona, (2) Honcho user model snapshot, (3) relevant memory retrievals (from the three-tier memory stack), (4) channel context (thread history), (5) the current message. This assembly is injected into the LLM call as the full context window.

### 1.3 Hermes Closed Skill-Learning Loop

The Hermes loop is Mentat-Learn's self-improvement mechanism -- the process by which the assistant learns reusable skills from completed interactions:

```
[User Interaction] → [Task Complete]
        │
        ▼
[Pattern Extraction]  ← LLM analyzes interaction: "What skill did I just demonstrate?"
        │
        ▼
[SKILL.md Draft]  ← structured into agentskills.io schema
        │
        ▼
[Skill Validation]  ← run draft skill on 3 similar past interactions, compare outcomes
        │
        ▼
[Submit to Argus Curator]  ← via A2A: "curator/submit-skill"
        │
        ▼
[Argus Reviews]  ← multi-perspective review (security + capability + quality)
        │
        ▼
[Marketplace Publication]  ← signed SKILL.md with trust tier
        │
        ▼
[Mentat Re-Installs]  ← from marketplace at audited tier → enters active rotation
```

The loop is **closed** because the skill that Mentat extracts, submits, and re-installs is the skill it will use in future interactions. Over time, the assistant accumulates a personalized skill library optimized for the specific user's needs and patterns.

**Key design decisions:**
- Pattern extraction uses a separate LLM call with a specialized prompt, not the interaction LLM itself. This prevents self-reinforcing errors.
- Skill validation runs in an isolated environment (container) against historical interactions that have been sanitized of PII.
- The loop runs asynchronously -- the user's next interaction is not blocked waiting for skill publication. Extracted patterns are queued and processed during idle periods.

---

## 2. Component Breakdown by Seven-Layer Stack

### L1 -- Foundation (Per-User Permission Bridge + Always-On Daemon)

Mentat-Learn's foundation is scoped to a single user, which simplifies the permission model:

- **Permission Bridge:** Per-user scope. Action kinds are designed around personal-assistant operations: SEND_MESSAGE, READ_EMAIL, CREATE_CALENDAR_EVENT, ACCESS_FILE, WEB_SEARCH, EXECUTE_CODE (sandboxed). There is no `--dangerously-skip-permissions` equivalent; every consequential action requires explicit user confirmation through the user's preferred channel.
- **Daemon:** The always-on process runs on a $5 VPS (1 vCPU, 1GB RAM, 25GB SSD). It is a single-threaded asyncio event loop managing: channel listeners (one async task per channel), the message processing queue, scheduled routines (daily summaries, weekly reviews), and the Hermes skill-learning background tasks.
- **Bright-Line Gates:** SEND_MESSAGE_ON_USER_BEHALF (especially to external recipients), PURCHASE, ACCOUNT_MODIFICATION, DATA_DELETION. All bright-line actions trigger a confirmation message to the user's most-active channel.

### L2 -- Capability (Small-Tier + Cloud Offload)

Mentat-Learn targets the $5-VPS deployment envelope, which means capability is biased toward efficient models:

- **Pretraining (A1):** Primary model is Phi-4 or Qwen-2.5-7B running locally (via llama.cpp with Q4_K_M quantization) for all tier-1 tasks: message triage, simple Q&A, formatting, scheduling. Tier-2 tasks (complex reasoning, multi-step planning, code generation) are offloaded to cloud models (Haiku 4.5 or DeepSeek-V3) via API. Tier-3 tasks (deep research, complex analysis) use Sonnet 4.6.
- **Test-Time Compute (A2):** Minimal in local mode; extended thinking only enabled on cloud-offloaded tasks where latency is already network-bound. The difficulty classifier uses a lightweight heuristic (message length, presence of code blocks, question complexity score) to decide tier routing.
- **Trajectory Budget (A3):** Short trajectories (3-8 steps) for typical interactions. The Hermes skill loop acts as a trajectory amplifier -- a complex task learned as a skill becomes a single step in future interactions.
- **Multi-Agent (A4):** DAG Teams orchestration (SemaClaw pattern) for rare complex workflows. A DAG of specialists (researcher, coder, writer, reviewer) is assembled, executed, and torn down. The DAG is planned by a lightweight planner LLM and executed by a deterministic scheduler.
- **Verifier (V):** Cross-channel verifier via cloud opt-in. For important outputs (email drafts, code suggestions, financial calculations), a second model from a different family validates the output before delivery.

### L3 -- Protocol Stack (Full Stack with Multi-Channel Emphasis)

- **MCP** ([256](256-mcp-2025-2026-evolution.md)): Each channel has an MCP server adapter: Slack MCP, Telegram MCP, email (IMAP/SMTP) MCP, iMessage bridge MCP, web-socket MCP, voice (Realtime API) MCP. Internal tools (calendar, contact lookup, file access, web search) are also exposed as MCP servers.
- **A2A** ([254](254-a2a-protocol-deep-dive.md)): Mentat-Learn exposes itself as an A2A endpoint (`mentat-assistant`) for cross-agent composition. It consumes argus's A2A endpoints for skill-curator operations and Polaris's endpoints for research delegation (user asks a deep research question → Mentat delegates to Polaris → Mentat delivers Polaris's findings to the user).
- **AGNTCY** ([255](255-agntcy-oasf-acp-deep-dive.md)): Published OASF manifest with `audited` trust tier.
- **Tailscale + NATS** ([253](253-tailscale-nats-mesh-for-distributed-agents.md)): The VPS and the user's home devices are on the same tailnet. Persona state and skill libraries sync across devices via NATS JetStream. The user can access Mentat-Learn from any device on the tailnet.
- **SKILL.md + Marketplace** ([257](257-agent-skill-marketplace-landscape.md)): Mentat consumes skills from argus's marketplace with `audited` trust tier minimum. Skills are vendored (bundled with the deployment) for critical-path functionality (message routing, context assembly).
- **Routines + Agent Teams** ([252](252-routines-pattern-for-self-hosted-agents.md), [250](250-anthropic-agent-teams.md)): Routines for scheduled tasks: daily morning briefing, evening reflection, weekly review, periodic skill cleanup. Agent Teams are used sparingly for complex multi-step workflows (e.g., planning a trip: flight search + hotel search + itinerary optimization + calendar booking).

### L4 -- Runtime (OpenAI Agents SDK + LangGraph Hybrid)

Mentat-Learn uses a **dual runtime** architecture optimized for its workload patterns:

- **OpenAI Agents SDK** ([260](260-openai-agents-sdk-deep-dive.md)): The user-facing runtime. The voice agent (Realtime API) is the entry point for voice channels; it hands off to text specialists for complex tasks via `transfer_to_text_specialist`. The SDK's native handoff pattern maps naturally to Mentat-Learn's triage→specialist workflow: the triage agent classifies the user's request and hands off to the appropriate specialist (calendar specialist, email specialist, research specialist, code specialist, general Q&A).
- **LangGraph** ([259](259-langgraph-deep-dive.md)): The backend runtime for reflection and consolidation. The Hermes skill-learning loop is a state machine (extract → draft → validate → submit → await-publication → reinstall) modeled as a LangGraph StateGraph. The weekly review routine is a LangGraph workflow. SQLite checkpointer (lightweight, appropriate for single-user VPS deployment) provides durability.

**Handoff pattern:**
```python
triage_agent = Agent(
    name="Triage",
    instructions="Classify user request and hand off to appropriate specialist.",
    handoffs=[calendar_agent, email_agent, research_agent, code_agent, general_agent],
)
```

### L5 -- Security (Multi-Channel Attack Surface)

The multi-channel architecture creates a broad attack surface -- each channel is a potential injection vector:

- **Prompt-injection defense:** Critical because Mentat reads emails, Slack messages, web links, and shared files from untrusted senders. Full 5-layer defense: (1) input classifier ensemble (Constitutional + Prompt Shield) at channel boundaries, (2) instruction hierarchy (system > SOUL.md > Honcho > channel-context > message), (3) spotlight prompting on all retrieved/external content, (4) multi-turn anomaly detection for slow-build attacks, (5) cross-channel verifier on consequential outputs.
- **Supply chain security:** Vendored core skills (message routing, context assembly) are never replaced from marketplace. Marketplace skills require `audited` trust tier. SBOM enumerating all channel adapters, their dependencies, and all installed skills. Revocation routine checks every 6 hours for compromised skills.
- **Isolation:** Per-channel adapter containers (one container per channel protocol to limit blast radius). Memory tier isolation: SOUL.md is highest-trust, immutable; Honcho model is high-trust, user-modifiable; channel-derived data is lowest-trust, scrub-before-promotion.
- **Memory provenance:** Every memory entry tagged with source: `user-direct`, `channel-derived-verified`, `channel-derived-unverified`, `skill-output`, `external-retrieved`. Promotion from lower tiers requires explicit user confirmation.
- **Bright-line gates:** SEND_MESSAGE_ON_USER_BEHALF (external recipients), PURCHASE, ACCOUNT_MODIFICATION, DATA_DELETION, SKILL_INSTALL (from untrusted marketplace tier).

### L6 -- Operations (Phoenix + Per-User SLOs)

- **Observability** ([264](264-agent-observability-stack-2026.md)): Phoenix running on the VPS for per-channel and per-skill span collection. HIR-shape typed events for all agent loop steps, tool calls, and handoffs. Per-channel latency, cost, and interaction-volume dashboards.
- **Evaluation** ([265](265-agent-evaluation-2026.md)): Persona fidelity as the primary SLI -- measured as the user's agreement rate with "Did Mentat respond in a way consistent with how I expect them to?" across 5+ consecutive interactions. Target: fidelity ≥ 0.9. Skill pass-rate per skill (did the skill produce the correct output for its intended use case?). Weekly eval run against a regression suite of canonical interaction patterns.
- **Durability** ([266](266-agent-durability-and-idempotency.md)): LangGraph SQLite checkpointer for backend workflows. Idempotency keys on every channel send (prevent double-delivery if the channel adapter retries). Session state persisted to SQLite; recoverable across daemon restarts.
- **SRE** ([267](267-agent-sre.md)): Simple SRE model -- one user, so there is no on-call rotation (the user is the on-call). SLOs: availability > 99% (daemon up), response latency P95 < 5s for text, < 2s for voice, persona fidelity ≥ 0.9, cost ≤ $25/month. Runbooks: cost runaway (kill cloud-offload, revert to local-only), channel outage (fail over to alternate channel), memory bloat (trigger consolidation routine), skill degradation (rollback to vendored version).

### L7 -- Compliance (Per-User GDPR + Privacy-by-Default)

- **GDPR:** The user is the data controller; Mentat-Learn is the processor. All personal data (messages, memory, Honcho model) is stored on the user's VPS or home device. Right-to-erasure: single `/forget-me` command purges all user data from all tiers.
- **EU AI Act:** Personal-use AI assistant = minimal risk. Transparency obligation satisfied by the SOUL.md's self-disclosure ("I am Mentat, an AI personal assistant").
- **HIPAA / regulated workflows:** Only if the user explicitly opts into healthcare-channel mode, which enables additional encryption at rest, BAA with model providers, and audit logging.

---

## 3. Integration Patterns

### 3.1 Mentat-Learn → Argus (Skill Lifecycle)
```
Mentat Hermes loop → A2A: curator/submit-skill → Argus reviews → publishes with trust tier
→ Argus NATS pub: "skill.published.{skill_id}" → Mentat NATS sub: re-installs from marketplace
```

### 3.2 Mentat-Learn → Polaris (Deep Research Delegation)
```
User asks research question → Mentat triage classifies as deep-research → A2A: polaris-research
→ Polaris runs research program → returns structured findings → Mentat formats for user's channel
```

---

## 4. Deployment Architecture

```
[VPS ($5/mo, 1vCPU, 1GB RAM)]
    │
    ├── [Mentat Daemon]  ← single-threaded asyncio
    │       │
    │       ├── [Channel Adapters]  ← Slack, WhatsApp, Telegram, Email, iMessage, Web, Voice
    │       │       └── [MCP Servers per channel]
    │       │
    │       ├── [Persona Engine]
    │       │       ├── [SOUL.md Loader]  ← identity anchor
    │       │       └── [Honcho User Model]  ← learned user representation
    │       │
    │       ├── [OpenAI Agents SDK Runtime]  ← triage → specialists
    │       │       ├── [Calendar Specialist]
    │       │       ├── [Email Specialist]
    │       │       ├── [Research Specialist]
    │       │       ├── [Code Specialist]
    │       │       └── [General Q&A Specialist]
    │       │
    │       ├── [LangGraph Runtime]  ← backend reflection
    │       │       ├── [Hermes Skill-Learning Loop]
    │       │       └── [Weekly Review Routine]
    │       │
    │       ├── [Memory Stack]  ← SQLite + Chroma (3-tier)
    │       │       ├── [Working Memory] (current session)
    │       │       ├── [Episodic Memory] (past interactions)
    │       │       └── [Semantic Memory] (learned knowledge)
    │       │
    │       └── [Local LLM]  ← llama.cpp + Phi-4/Qwen-2.5-7B Q4_K_M
    │
    ├── [Phoenix]  ← observability
    ├── [Tailscale]  ← cross-device connectivity
    └── [NATS]  ← async messaging for skill updates, cross-device sync
```

---

## 5. Cost Economics

Per-user monthly cost breakdown:

| Component | Cost |
|-----------|------|
| VPS (1 vCPU, 1GB, 25GB) | $5/month |
| LLM API (cloud offload for hard tasks) | $5-15/month |
| Local LLM (M4 Max, quantized) | $0 marginal |
| **Total** | **$10-25/month** |

The Hermes skill loop reduces API costs over time: learned skills compress multi-step interactions into single steps, reducing per-task token consumption by 40-60% for learned tasks. With local-only deployment (all inference on user's own hardware accessed via Tailscale), the marginal cost drops to $0 (just the VPS for the daemon).

---

**One-line takeaway.** Mentat-Learn is the canonical multi-channel personal assistant architecture -- it fuses OpenClaw's channel-agnostic gateway with SOUL.md persona anchoring and Honcho's dialectic user modeling into a per-user always-on daemon at $5-VPS scale; the Hermes closed skill-learning loop continuously extracts reusable skills from interactions, submits them through argus's curator for quality review, and re-installs them, creating a self-improving flywheel that compresses future task costs; the dual runtime (OpenAI Agents SDK for user-facing triage-and-handoff, LangGraph for backend reflection loops) maps naturally to the separation of real-time interaction from asynchronous learning; persona fidelity ≥ 0.9 is the load-bearing quality metric, and the per-user privacy scope makes GDPR compliance straightforward by construction.
