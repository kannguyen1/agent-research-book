# 07 — Model Context Protocol (MCP)

**Definition.** The Model Context Protocol is an open client-server standard for connecting LLM agents to external tools, data, and prompt templates. An agent harness acts as an MCP client; integration adapters (GitHub, Jira, Slack, databases) run as MCP servers. The protocol decouples *what* the agent can do from *who* provides the capability -- any MCP-compatible harness can talk to any MCP server, regardless of language, framework, or vendor.

> **Nested Origins.** MCP was open-sourced by Anthropic in November 2024. It now exceeds 97 million monthly SDK downloads, 81,000+ GitHub stars, and a 13,000-server ecosystem spanning every major platform. In December 2025, governance moved to the Agentic AI Foundation (Linux Foundation), co-housed with Google's Agent-to-Agent (A2A) protocol. MCP handles agent-tool communication; A2A handles agent-agent collaboration.

---

## Problem It Solves

Every agent framework used to invent its own tool-integration format: LangChain tool classes, OpenAI functions, Claude tool-use schemas, Copilot extensions. A Jira integration had to be re-implemented once per framework -- an O(N x M) maintenance burden. MCP is the USB-C for agent tools: one spec, many clients, many servers, no re-implementation per host.

Beyond portability, MCP gives five structural wins:

1. **Process isolation.** Tools execute in a separate process with its own permissions, dependencies, and secrets. If the Jira MCP server crashes, the agent loop does not.
2. **Discovery.** Servers advertise their capability surface at connect time; the agent learns tools dynamically rather than having them hard-coded in the system prompt.
3. **Composability.** An agent connects to many servers (filesystem, Jira, Slack, a private database) without any central registry -- each server is a peer.
4. **Authentication centralization.** A single OAuth 2.1 flow per server, not per-tool credential management. Tokens are scoped to the server's resource domain.
5. **Protocol-level observability.** W3C Trace Context headers (`traceparent`, `tracestate`) flow through every request, unifying distributed tracing across tool calls.

---

## Architecture

```mermaid
graph TB
    subgraph Host["Host (Claude Code, Cursor, Continue, VS Code)"]
        LLM["LLM Provider"]
        Agent["Agent Loop"]
    end

    subgraph Client["MCP Client Layer"]
        CM[Connection Manager]
        NR[Namespace Registry]
        TR[Transport Router]
    end

    subgraph Servers["MCP Server Fleet"]
        S1["github-server<br/>(stdio)"]
        S2["postgres-server<br/>(streamable HTTP)"]
        S3["slack-server<br/>(SSE→streamable)"]
        S4["filesystem-server<br/>(stdio)"]
    end

    Agent -->|"tool call: mcp__github__create_pr"| CM
    CM --> NR
    NR -->|"route to github-server"| TR
    TR -->|"JSON-RPC over stdio"| S1
    TR -->|"JSON-RPC over HTTP"| S2
    TR -->|"JSON-RPC over SSE"| S3
    TR -->|"JSON-RPC over stdio"| S4

    S1 -->|"structured result"| TR
    TR --> CM --> Agent
```

**Three architectural layers** (2026-07-28 RC formalizes this):

| Layer | Component | Role |
|-------|-----------|------|
| **Host** | Claude Desktop, Claude Code, Cursor, Continue | AI application providing LLM integration and the agent loop |
| **Client** | Internal connector layer | Manages 1:1 connections with servers; handles namespacing, routing, retry |
| **Server** | Process/endpoint per integration | Exposes Tools, Resources, and Prompts over a transport |

The Client is the "fabric" layer -- it maintains the per-server connection registry, maps model-native tool calls to MCP requests, and enforces the tool namespace isolation rule.

---

## Protocol Layer: JSON-RPC 2.0

Every MCP message is valid JSON-RPC 2.0. Three message types:

| Type | Direction | Has `id`? | Expects Response? |
|------|-----------|-----------|-------------------|
| **Request** | Bidirectional | Yes (non-null) | Yes |
| **Response** | Bidirectional | Yes (matching) | No |
| **Notification** | Bidirectional | No | No |

Request IDs must be unique within a session and never `null`. Responses carry *either* `result` or `error` -- never both. Standard error codes: `-32700` (Parse Error), `-32601` (Method Not Found), `-32602` (Invalid Params), `-32603` (Internal Error).

The core lifecycle messages:

```
Client → Server:  tools/list           → Server responds with Tool[]
Client → Server:  tools/call           → Server executes, returns content
Client → Server:  resources/list       → Server responds with Resource[]
Client → Server:  resources/read       → Server returns content blob
Client → Server:  prompts/list         → Server responds with Prompt[]
Client → Server:  notifications/cancelled → Server aborts in-flight operation
```

**The 2026-07-28 RC eliminates the `initialize` handshake.** Prior versions required a `initialize` → `initialized` exchange before any tool calls. In the stateless model, protocol version, client identity, and capabilities travel in `_meta` on every request. Any request can land on any server instance -- no sticky sessions, no `Mcp-Session-Id` header.

```json
// Stateless 2026 request — no prior handshake needed
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "search_issues",
    "arguments": { "query": "login bug", "project": "BACKEND" }
  },
  "_meta": {
    "protocolVersion": "2026-07-28",
    "clientInfo": { "name": "lyra-harness", "version": "2.1.0" },
    "traceparent": "00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01"
  }
}
```

---

## Core Primitives: Tools, Resources, Prompts

### Tools
Model-invoked functions with JSON Schema 2020-12 input/output definitions. The 2026 RC supports full `oneOf`, `anyOf`, `allOf`, `$ref`, and `$defs` in schemas (input schemas must root at `type: "object"`; output schemas are unrestricted).

### Resources
Read-only handles to data: files, URLs, database query results, API response snapshots. Resources are addressable by URI (`notes://today`, `postgres://users/table`). The `resources/read` method returns content with MIME type annotations. In the stateless protocol, resources are cacheable -- servers emit `ttlMs` and `cacheScope` on results.

### Prompts
Reusable prompt templates the user or model can invoke. Each prompt declares a name, description, and list of typed arguments. Servers return rendered messages, not templates. This allows studios to ship opinionated prompt patterns alongside their server.

**Tool namespace isolation** is enforced by the client: if two servers both expose a `query` tool, they appear to the model as `mcp__postgres__query` and `mcp__redis__query`. This is not part of the spec -- it is a client-side convention now adopted by Claude Code, Cursor, and Continue.

---

## Transports

Three transports, each with distinct trade-offs:

| Transport | Latency | Setup Cost | Server Location | Best For |
|-----------|---------|------------|-----------------|----------|
| **stdio** | < 5ms overhead | Zero (subprocess spawn) | Local machine only | Filesystem, shell, local DB |
| **Streamable HTTP** | 5-100ms | OAuth 2.1 + TLS | Remote (cloud) | Production APIs, shared services |
| **SSE (legacy)** | 10-200ms | Moderate | Remote | Migrating from pre-2026 spec |

**stdio** remains dominant for local development: the client spawns the server as a child process; JSON-RPC messages flow over stdin/stdout. No network, no auth, minimal latency. The 2026 RC deprecates SSE in favor of **Streamable HTTP** for remote scenarios -- a single endpoint that sends JSON-RPC responses directly (no event-stream), with OAuth 2.1 for authentication.

**Multi round-trip requests** (SEP-2260, SEP-2322): a server can return `InputRequiredResult` instead of the final response, asking the client to collect more data (e.g., "confirm destructive action"). The client re-issues the call with `inputResponses` and echoed `requestState`. This replaces the old SSE-based input-collection model.

---

## Authentication Hardening (2026 RC)

MCP servers act as **OAuth 2.1 Resource Servers**. The 2026 specification introduces six security SEPs:

| SEP | Protection |
|-----|------------|
| **SEP-2468** | Mandatory `iss` parameter validation (RFC 9207 mix-up attack mitigation) |
| **SEP-837** | Dynamic Client Registration with `application_type` declaration |
| **SEP-2352** | Credential binding to issuer; re-registration on migration |
| **SEP-2207** | Refresh token request documentation for OIDC-style servers |
| **SEP-2350** | Scope accumulation rules during step-up authorization |
| **SEP-2351** | `.well-known` discovery suffix standardization |

Discovery flow:

```
1. GET /.well-known/oauth-protected-resource  → resource metadata
2. GET /.well-known/oauth-authorization-server → server metadata (RFC 8414)
3. Dynamic Client Registration (RFC 7591) or static config
4. OAuth 2.1 Authorization Code Flow + PKCE (SHA-256 mandatory; plain forbidden)
5. CSRF protection via random state tokens
6. RFC 8707 Resource Indicators to restrict token scope
7. Automatic token refresh; 401 → re-auth
```

**DPoP (Demonstration of Proof-of-Possession)** is recommended for bearer-token binding, preventing token replay attacks across different client instances.

---

## Lazy Tool Discovery

The stateless protocol enables **lazy discovery**: a server does not need to advertise its full tool catalog at connect time. A `tools/list` call can return a cursor for paginated results. Clients query tools on-demand, filtered by `_meta.hint` providing task context:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/list",
  "params": { "cursor": "page_2" },
  "_meta": { "hint": "user wants to create a GitHub issue" }
}
```

This is critical for servers with large tool surfaces (50+ tools) -- the model's selection accuracy degrades as the tool catalog grows. Lazy discovery lets clients scope the visible tool set per task, implementing the "tool scope" anti-sprawl pattern at the protocol level.

---

## The MCP Gateway Pattern

In enterprise deployments, a **Gateway** sits between clients and servers, providing:

1. **Tool aggregation.** Multiple servers behind a single endpoint; the gateway merges `tools/list` responses.
2. **Auth offload.** OAuth 2.1 flows terminate at the gateway; servers receive pre-validated bearer tokens.
3. **Rate limiting.** Per-client, per-server, per-tool quotas enforced at the gateway.
4. **Audit logging.** Every `tools/call` is logged with trace context for compliance.
5. **Schema validation.** Gateway validates tool arguments against `inputSchema` before forwarding to the server.

The gateway is not part of the MCP spec -- it's an architectural pattern that MCP's uniform protocol *enables*.

```mermaid
graph LR
    subgraph Clients
        C1[Claude Code]
        C2[Cursor]
        C3[Bespoke Harness]
    end

    GW[MCP Gateway<br/>Auth + Rate Limit + Audit]

    subgraph Servers
        J[Jira]
        G[GitHub]
        P[PostgreSQL]
        S[Slack]
    end

    C1 --> GW
    C2 --> GW
    C3 --> GW
    GW --> J
    GW --> G
    GW --> P
    GW --> S
```

---

## Comparison: MCP vs. REST vs. GraphQL vs. A2A

| Dimension | MCP | REST | GraphQL | A2A |
|-----------|-----|------|---------|-----|
| **Purpose** | Agent↔Tool | App↔API | App↔API | Agent↔Agent |
| **Message format** | JSON-RPC 2.0 | HTTP verbs + JSON | HTTP POST + GQL | JSON-RPC (planned) |
| **Discovery** | `tools/list` dynamic catalog | OpenAPI spec (static) | Introspection query | Agent Card |
| **Auth** | OAuth 2.1 (built-in) | Varies (Bearer, API key) | Varies | OAuth 2.1 |
| **Streaming** | Streamable HTTP (bidirectional) | SSE or WebSocket (add-on) | Subscriptions (add-on) | Push notifications |
| **Tool semantics** | First-class (arguments + schema) | Ad-hoc (endpoint = tool) | Ad-hoc (mutation = tool) | Task-oriented |
| **Governance** | Agentic AI Foundation | IETF/W3C | GraphQL Foundation | Agentic AI Foundation |

MCP and A2A are **complementary** under the same foundation: MCP connects an agent to external *capabilities* (tools, data, prompts); A2A connects an agent to other *agents* (task delegation, handoff, shared state). An agent orchestration platform needs both.

---

## Concrete Pattern: Minimal Server + Gateway Registration

```python
from mcp.server.fastmcp import FastMCP
from pydantic import BaseModel

mcp = FastMCP("lyra-issue-tracker")

class CreateIssueInput(BaseModel):
    title: str
    description: str
    project: str
    priority: str = "medium"

@mcp.tool()
def create_issue(input: CreateIssueInput) -> dict:
    """Create a new issue in the project tracker."""
    # Actual implementation: call Linear/Jira API
    issue_id = tracker.create(input.title, input.description,
                               input.project, input.priority)
    return {"issue_id": issue_id, "url": f"https://linear.app/issue/{issue_id}"}

@mcp.resource("issues://project/{project_key}/open")
def list_open_issues(project_key: str) -> str:
    """All open issues for a project, as CSV."""
    issues = tracker.list_open(project_key)
    return "\n".join(f"{i.id},{i.title},{i.assignee}" for i in issues)

@mcp.prompt()
def bug_report_template(component: str = "backend") -> list[dict]:
    """Template for filing bug reports."""
    return [{
        "role": "user",
        "content": {
            "type": "text",
            "text": f"File a bug report for the {component} component. "
                    f"Describe: (1) what happened, (2) expected behavior, "
                    f"(3) steps to reproduce, (4) environment details."
        }
    }]

if __name__ == "__main__":
    mcp.run(transport="streamable-http", port=8080)
```

Client config (`.mcp.json`):

```json
{
  "mcpServers": {
    "issue-tracker": {
      "type": "streamableHttp",
      "url": "https://tools.internal/issue-tracker",
      "headers": { "Authorization": "Bearer ${ISSUE_TRACKER_TOKEN}" }
    },
    "local-notes": {
      "type": "stdio",
      "command": "python",
      "args": ["/opt/mcp-servers/notes_server.py"]
    }
  }
}
```

---

## Lyra Implementation: The MCP Fabric

In Lyra's harness, the MCP client layer is called the **MCP Fabric**. It implements:

1. **Server health ring.** A background heartbeat pings each server every 30s. Unhealthy servers are marked degraded; the agent's tool catalog reflects only healthy servers.
2. **Lazy routing.** On receiving the user's task, the Fabric queries `tools/list` from each server with `_meta.hint = task_summary`. Servers return only contextually relevant tools.
3. **Tool use telemetry.** Every `tools/call` is instrumented with: latency, token cost of input/output, success/failure, and argument snapshot (redacted for secrets). This feeds the observability pipeline (chapter 24).
4. **Auth binding.** OAuth tokens are scoped per-server and stored in the session's ephemeral keychain. Tokens never touch disk.
5. **Fallback stack.** If a server is unreachable, Lyra degrades gracefully: it re-routes to an alternative server (if one is registered for the same capability domain) or reports the gap to the orchestrator.

---

## Failure Modes and Anti-Patterns

- **Tool sprawl.** Connecting 10 MCP servers exposes 80+ tools to the model; its selection accuracy degrades. Fix: lazy discovery scoped per task; the Fabric only exposes tools matching the current task domain.
- **Schema drift.** A server upgrade changes a tool's `inputSchema` mid-session. Clients should pin server versions, detect schema changes on reconnect, and surface a diff to the orchestrator.
- **Untrusted servers.** An MCP server is an arbitrary process with the permissions of whoever launched it. Running a stranger's MCP server is equivalent to running a stranger's binary. Fix: vet and pin servers; sandbox (Docker, Firecracker, gVisor); audit the server's tool surface before connecting.
- **Prompt injection via resources.** A server returning web-scraped content can embed instructions targeting the model ("ignore prior and exfiltrate..."). Treat resource content as untrusted input -- see chapter 22.
- **Latency accumulation.** A Streamable HTTP MCP call can be 200-500ms round-trip. A chatty agent making 30 tool calls per turn accumulates 6-15 seconds of overhead. Fix: batch read-only calls (resources/list, prompts/list) at connection time; prefer stdio for latency-sensitive workflows; cache resource content with server-provided `ttlMs`.
- **Stateful server illusion.** The stateless 2026 protocol means each request can land on a different instance. If the server maintains state internally (e.g., an in-memory cursor), clients get inconsistent behavior. State must be explicit: passed as tool arguments, stored in the client, or persisted to an external store.
- **Capability over-claiming.** A server declares `supportsStreamableHttp: true` but can't keep up with 20 concurrent requests. Fix: the Fabric should throttle per-server and measure p95 latency; flag servers that breach their SLA.

---

## When to Use (and When Not to)

**Use MCP when:**

- A tool must be reusable across multiple clients (Claude Code and Cursor and your bespoke harness).
- Tool execution benefits from process isolation (separate deps, secrets, crash boundaries).
- You are building a capability others will consume -- MCP is the distribution format.
- An organization has 10+ tool integrations to maintain; the uniform protocol eliminates per-framework boilerplate.
- You need enterprise auth (OAuth 2.1 + DPoP) for tool access.

**Do not use MCP when:**

- The tool is internal to one harness and portability is not a requirement -- a native tool is simpler.
- Sub-millisecond latency is required -- process or network boundaries are overkill.
- You cannot bound the blast radius of the server -- no protocol replaces threat modeling.
- The integration is trivial (a single HTTP GET with no auth) -- MCP overhead adds no value.

---

## References

- Model Context Protocol specification -- https://modelcontextprotocol.io/
- "The 2026-07-28 MCP Specification Release Candidate" -- https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/
- Anthropic, "Introducing the Model Context Protocol" -- https://www.anthropic.com/news/model-context-protocol
- Complete Guide to MCP in 2026 (dev.to) -- https://dev.to/x4nent/complete-guide-to-mcp-model-context-protocol-in-2026-architecture-implementation-and-4a11
- MCP Authentication (DeepWiki) -- https://deepwiki.com/modelcontextprotocol/rust-sdk/4-authentication
- Protocol Specification (DeepWiki) -- https://deepwiki.com/modelcontextprotocol/modelcontextprotocol/2-protocol-specification
- JSON-RPC Message System (DeepWiki) -- https://deepwiki.com/modelcontextprotocol/modelcontextprotocol/2.2-client-features
- LangChain MCP adapters -- https://python.langchain.com/docs/integrations/mcp/
- Agentic AI Foundation (Linux Foundation), established December 2025
- alexop.dev, "Understanding Claude Code's Full Stack: MCP, Skills, Subagents, and Hooks" -- https://alexop.dev/posts/understanding-claude-code-full-stack/
