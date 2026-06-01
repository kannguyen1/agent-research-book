# 42 -- LangChain Deep Agents: Planning, Virtual Filesystem, Async Subagents

**Definition.** LangChain Deep Agents (March-April 2026) is an MIT-licensed, model-agnostic agent harness built on LangChain and LangGraph that ships a built-in **planning tool**, a **virtual filesystem**, **subagent delegation** via a `task` tool, auto-summarization, and (since v0.5, April 2026) **asynchronous subagents** that run on separate servers without blocking the parent. With ~12,900+ GitHub stars and ~2,000+ forks, it is the clearest open-source distillation of the patterns pioneered in Claude Code and Devin, with a particular emphasis on composability and framework integration.

## Problem it solves

Building a competent agent used to require assembling many primitives yourself: a plan-write-todos tool, a filesystem abstraction, a subagent dispatch mechanism, context compaction. Each team reinvented subtly-different versions and hit the same gotchas. Deep Agents packages these primitives into one runtime with opinionated defaults, so teams can build sophisticated multi-step agents in hours rather than weeks.

The async subagent addition (v0.5) addresses a real production pain: long-running subtasks (2-hour research jobs, multi-service deploys, batch data processing) shouldn't block the supervisor agent's main loop. Prior to v0.5, inline subagents were synchronous -- the supervisor waited for the subagent to complete before continuing. For Lyra-like research workflows, this is a non-starter: a deep-research fan-out across 10 sources must not serialize across 10 subagent calls.

## Architecture -- middleware stack

Deep Agents uses a middleware architecture where each concern is a pluggable layer. The stack (in order) is:

```
┌─────────────────────────────────────────────────────────────┐
│              DEEP AGENTS MIDDLEWARE STACK                    │
│                                                              │
│  1. TodoListMiddleware        ── task planning & tracking   │
│  2. MemoryMiddleware          ── memory injection            │
│  3. SkillsMiddleware          ── SKILL.md loading            │
│  4. FilesystemMiddleware      ── file system tools           │
│  5. SubAgentMiddleware        ── synchronous subagents       │
│  6. AsyncSubAgentMiddleware   ── asynchronous subagents (v0.5)
│  7. SummarizationMiddleware   ── auto-summarization          │
│  8. AnthropicPromptCachingMid ── prompt cache optimization   │
│  9. PatchToolCallsMiddleware  ── fix malformed tool calls    │
│ 10. HumanInTheLoopMiddleware  ── human approval gates        │
└─────────────────────────────────────────────────────────────┘
```

Each middleware layer can be enabled, disabled, configured, or replaced independently. This is a cleaner separation of concerns than monolithic agent loops and makes Deep Agents a productive substrate for experimentation.

### Core primitives in detail

**1. Planning tool -- `write_todos`.** The agent decomposes the task into a structured todo list and maintains it as work progresses. The same pattern as [12-todo-scratchpad-state.md](12-todo-scratchpad-state.md). Todos are tracked with status (pending, in_progress, completed) and can carry metadata.

**2. Virtual filesystem.** A filesystem abstraction backed by one of several pluggable implementations:

| Backend | Description | Use Case |
|---------|-------------|----------|
| **StateBackend** (default) | Ephemeral, scoped to a LangGraph thread | Single-session, no persistence needed |
| **FilesystemBackend** | Real disk I/O | Persistent file operations |
| **StoreBackend** | Cross-thread persistent storage via LangGraph Store | Multi-session, shared memory |
| **CompositeBackend** | Route by path prefix to different backends | Hybrid: temp files in memory, docs on disk |
| **SandboxBackend** | Remote isolated environment (Daytona, Modal) | Secure code execution |

The agent uses familiar tools (`read_file`, `write_file`, `edit_file`, `ls`, `glob`, `grep`) without caring about the backing store. This is the same abstraction pattern as plan-mode + tool polymorphism.

**3. Synchronous subagent spawn -- `task` tool.** Delegate work to a specialized subagent with its own system prompt, tool allowlist, and context. Context isolation protects the parent from observation floods. Each subagent runs in its own LangGraph thread, so state is scoped.

**4. Shell -- `execute`.** Sandboxed shell access when real execution is needed. Configurable sandbox policies.

**5. Built-in context management.** Auto-summarization of old turns; spilling of large tool outputs (>N lines) to the virtual filesystem so they don't pollute the LLM context.

### Async subagents (v0.5, April 2026)

This is the v0.5 headline feature. The supervisor spawns a subagent on a separate server; receives a **task ID** immediately; continues working while the subagent runs independently.

```
┌─────────────────────────────────────────────────────────────┐
│              ASYNC SUBAGENT LIFECYCLE                        │
│                                                              │
│  Supervisor                     Async Subagent Server        │
│  ──────────                     ─────────────────────        │
│                                                              │
│  start_async_task(prompt) ──>   Spawns agent thread          │
│  ← returns task_id              Agent begins work            │
│                                                              │
│  (continues other work...)      (agent executes              │
│                                   independently)             │
│                                                              │
│  check_async_task(id) ────>     Returns status + partial     │
│  ← status: running/output                                │
│                                                              │
│  update_async_task(id, msg) ──> Sends mid-course correction  │
│                                                              │
│  (eventually...)               Agent completes               │
│  check_async_task(id) ────>     ← status: complete + result  │
│                                                              │
│  cancel_async_task(id) ───>     Terminates agent             │
│                                                              │
│  list_async_tasks() ──────>     Returns all task statuses    │
└─────────────────────────────────────────────────────────────┘
```

Five management tools are provided:
- `start_async_task` -- launch a background task
- `check_async_task` -- query task status and partial results
- `update_async_task` -- send mid-course instruction to a running task
- `cancel_async_task` -- terminate a background task
- `list_async_tasks` -- list all active background tasks

Subagents are **stateful**: each maintains its own conversation thread, so follow-up interactions retain context. The supervisor can send multiple updates to a running subagent -- this enables interactive research refinement without blocking.

### Agent Protocol (not ACP or A2A)

LangChain evaluated three inter-agent protocols and chose their own **Agent Protocol**:

| Protocol | Issue |
|----------|-------|
| **ACP** (Agent Client Protocol) | stdio-only transport; no remote deployment |
| **A2A** (Agent-to-Agent, Linux Foundation) | Feature-complete but heavy iteration cycle; future support planned |
| **Agent Protocol** (LangChain) | Native async task model, ASGI in-process, thread/run semantics match LangGraph natively |

Any server implementing Agent Protocol can serve as an async subagent target -- LangSmith-deployed agents, custom FastAPI services, or other LangGraph graphs.

### Multimodal virtual filesystem (v0.5)

The virtual filesystem now handles PDF, audio, and video files through the standard `read_file` tool. File extensions are auto-detected and content is passed as native content blocks with correct MIME types. Multimodal support depends on the underlying model (Claude models support images and PDFs natively; audio/video require model-specific support).

## Concrete pattern -- building a Lyra-style research agent

```python
from deepagents import create_deep_agent, AsyncSubAgent

# Define specialized subagent types
researcher_subagent = {
    "name": "researcher",
    "description": "Deep research: search, fetch, analyze sources",
    "prompt": "You are a research specialist. Search broadly, cite sources, note contradictions.",
    "tools": ["web_search", "web_fetch", "read_file", "write_file"],
}

verifier_subagent = {
    "name": "verifier",
    "description": "Verify claims against sources and check logical consistency",
    "prompt": "You verify factual claims. Cross-reference every claim against sources. Flag contradictions and unsupported assertions.",
    "tools": ["read_file", "web_search"],
}

synthesizer_subagent = {
    "name": "synthesizer",
    "description": "Synthesize research findings into coherent reports",
    "prompt": "You synthesize research into clear, cited reports. Prioritize well-supported claims. Note uncertainty where evidence is thin.",
    "tools": ["read_file", "write_file"],
}

# Build agent with async subagents for parallel research
agent = create_deep_agent(
    model="anthropic:claude-sonnet-4-6",
    tools=["read_file", "write_file", "edit_file", "web_search", "web_fetch"],
    system_prompt="You are a senior research agent. Delegate research, verify findings, synthesize results.",
    subagents=[researcher_subagent, verifier_subagent, synthesizer_subagent],
    async_subagents=[
        AsyncSubAgent(
            name="deep_researcher",
            description="Deep, multi-source research on a topic. Use for fan-out research tasks.",
            url="https://my-agent-server.dev",
            graph_id="research_agent",
        ),
    ],
)

# Fan-out research: launch parallel research tasks
topics = ["harness engineering", "context compaction", "subagent delegation"]
task_ids = []
for topic in topics:
    tid = agent.invoke({
        "messages": [{"role": "user", "content": f"Research topic: {topic}. Write findings to {topic}.md"}]
    })
    # In practice, use start_async_task for non-blocking fan-out

# Synthesize after research completes
result = agent.invoke({
    "messages": [{"role": "user", "content": "Synthesize all three research files into a unified report."}]
})
```

## Architecture diagram

```
┌─────────────────────────────────────────────────────────────┐
│                  DEEP AGENTS RUNTIME                         │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                   User Request                        │   │
│  └──────────────────────┬───────────────────────────────┘   │
│                         │                                   │
│                         ▼                                   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │           LangGraph StateGraph (Agent Loop)           │   │
│  │                                                       │   │
│  │  ┌─────────┐  ┌──────────┐  ┌──────────────┐        │   │
│  │  │ Planner │  │Executor  │  │  SubAgent    │        │   │
│  │  │(todos)  │─>│(tools)   │─>│  Spawner     │        │   │
│  │  └─────────┘  └──────────┘  └──────┬───────┘        │   │
│  │                                     │                │   │
│  │                          ┌──────────┴──────────┐     │   │
│  │                          │                     │     │   │
│  │                    ┌─────▼─────┐        ┌──────▼──┐  │   │
│  │                    │  Inline   │        │  Async   │  │   │
│  │                    │ SubAgents │        │ SubAgents│  │   │
│  │                    │(sync)     │        │(parallel)│  │   │
│  │                    └───────────┘        └──────────┘  │   │
│  └──────────────────────────────────────────────────────┘   │
│                         │                                   │
│              ┌──────────┼──────────┐                        │
│              ▼          ▼          ▼                        │
│        ┌─────────┐ ┌─────────┐ ┌─────────┐                 │
│        │ Virtual │ │ Memory  │ │Context  │                 │
│        │   FS    │ │  Store  │ │Compactor│                 │
│        └─────────┘ └─────────┘ └─────────┘                 │
│                                                              │
│  Supported Backends: State, Disk, Store, Composite, Sandbox  │
│  Supported Models: Any LangChain-compatible LLM              │
└─────────────────────────────────────────────────────────────┘
```

## Lyra relevance

Deep Agents is the most directly applicable open-source framework for Lyra's research agent infrastructure:

1. **Async subagents for research fan-out.** Lyra's core workflow -- "research N topics in parallel, then synthesize" -- maps directly onto Deep Agents' async subagent model. Without async subagents, Lyra's research latency scales linearly with the number of sources.
2. **Virtual filesystem as research workspace.** Lyra's research outputs (source notes, draft findings, contradiction logs) live naturally in the virtual filesystem. The CompositeBackend lets ephemeral notes stay in memory while final reports persist to disk.
3. **Middleware composability.** Lyra can plug in custom middleware (e.g., a "cite-checking middleware" that validates every claim against provided sources) without forking the framework.
4. **Planning + subagent decomposition.** Complex research tasks ("survey the field of X") can be decomposed via the planning tool into subtopics, each delegated to a specialized subagent.
5. **Model agnosticism.** Lyra can route different subtasks to different models (Haiku for simple search, Sonnet for analysis, Opus for synthesis) through the model-agnostic architecture.
6. **Prompt caching.** The AnthropicPromptCachingMiddleware automatically structures prompts for cache reuse, cutting Lyra's API costs 40-60% for long research sessions.

## Trade-offs and design tensions

- **LangChain dependency.** Deep Agents is tightly coupled to LangChain/LangGraph. Teams outside that ecosystem face adoption cost. However, for teams already using LangChain (including Lyra's likely stack), the integration is zero-friction.
- **StateBackend surprise.** The default backend is ephemeral. Users expecting disk persistence must explicitly configure FilesystemBackend or StoreBackend. Document the choice per deployment.
- **Async complexity.** Async subagents introduce eventual-consistency problems: what if the supervisor moves on before a subagent result arrives? The task-ID model is clean but requires careful workflow design.
- **Agent Protocol over A2A.** Choosing a proprietary protocol over the industry-standard A2A limits interoperability with non-LangChain agents. LangChain has committed to future A2A support.
- **Middleware ordering sensitivity.** The middleware stack is order-dependent. Putting SummarizationMiddleware before FilesystemMiddleware changes behavior in subtle ways. The default order is well-tested; custom orders require validation.

## Failure modes and anti-patterns

- **Default StateBackend surprise.** StateBackend is ephemeral per thread; users expect disk. Fix: pick a backend deliberately per deployment; document it.
- **Subagent sprawl.** Defining ten specialized subagents for each task is overhead. Start with one or two; add only when a clean subtask justifies the isolation.
- **Async misuse.** Awaiting the task ID immediately defeats async. Use async only when the supervisor has genuine work to do in parallel.
- **Filesystem as free-form memory.** Writing unbounded artifacts clutters the context that eventually reads them. Put structure on filenames and paths.
- **Over-reliance on auto-summarization.** Automated compaction makes mistakes; pair with explicit memory files for durable facts.
- **Poor boundary between `execute` and tools.** Defaulting to shell instead of typed tools reintroduces the risks harnesses exist to mitigate.
- **Agent Protocol lock-in.** Building interop on a proprietary protocol limits future flexibility. Plan for A2A migration.

## When to use (and when not to)

**Use** Deep Agents when:
- You're building an agent in the LangChain/LangGraph ecosystem (including Lyra).
- The task is multi-step with potential for parallel subtasks (research fan-out, batch processing).
- You want the planning + filesystem + subagent + compaction primitives without reinventing them.
- Async subagents unlock workflows (research, batch, long pipelines) you couldn't build before.

**Don't** use it when:
- You're outside the LangChain ecosystem and the adoption cost is high.
- The task is a single-shot LLM call or simple Q&A -- overhead outweighs benefit.
- You need features not yet in Deep Agents (specific MCP integrations, vendor SDK features) and can't wait.
- You need production-hardened multi-tenancy and security isolation -- Deep Agents is a framework, not a platform.

## References

- LangChain, "Deep Agents" blog post. https://blog.langchain.com/deep-agents/
- Deep Agents v0.5 release notes (async subagents, April 2026). https://www.langchain.com/blog/deep-agents-v0-5
- Deep Agents docs. https://docs.langchain.com/oss/python/deepagents/overview
- GitHub langchain-ai/deepagents. https://github.com/langchain-ai/deepagents (~12,900 stars)
- Deep Agents SDK Core Architecture (DeepWiki). https://deepwiki.com/langchain-ai/docs/2.3.1-agent-builder-system
- A B Vijay Kumar, "Building Deep Agents + SKILL.md with LangChain". https://abvijaykumar.medium.com/building-deep-agents-skill-md-with-langchain-074176c66dec
- Related files: [02-subagent-delegation.md](02-subagent-delegation.md), [04-skills.md](04-skills.md), [08-context-compaction.md](08-context-compaction.md), [09-memory-files.md](09-memory-files.md), [12-todo-scratchpad-state.md](12-todo-scratchpad-state.md).
