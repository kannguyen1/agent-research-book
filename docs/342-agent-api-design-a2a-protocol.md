# 342 — Agent API Design & A2A Protocol: The Interoperability Layer

**One-line definition.** Agent API design is the discipline of creating the interfaces through which agents communicate with each other, with external systems, and with human-operated clients — using standards like the Agent-to-Agent (A2A) protocol and MCP to create an ecosystem where agents from different vendors, teams, and organizations can collaborate without custom integration code.

**Why this chapter exists.** SAP's JD: "Build agent orchestration frameworks where multiple agents collaborate." NVIDIA's JD: "Multi-agent collaboration patterns." Google's A2A protocol (April 2025) and Anthropic's MCP (November 2024) are converging into an agent interoperability standard. A Principal who understands these protocols can design platforms that compose with the broader ecosystem rather than being an isolated island.

---

## 1. The Agent Protocol Landscape (2026)

### 1.1 Two Protocols, Two Purposes

```
MCP (Model Context Protocol) — Anthropic, Nov 2024:
  Purpose: Agent ↔ Tool communication
  Model: Client-Server (agent is client, tool is server)
  Transport: JSON-RPC over stdio or HTTP+SSE
  Scope: One agent using one tool/server
  Status: Broad adoption. 1000+ MCP servers exist.

A2A (Agent-to-Agent Protocol) — Google, Apr 2025:
  Purpose: Agent ↔ Agent communication
  Model: Peer-to-Peer (agents are equals)
  Transport: JSON-RPC over HTTP
  Scope: Multiple agents collaborating on a task
  Status: Emerging. Early adoption by major platforms.

HOW THEY COMPLEMENT:
  Agent uses MCP to call a tool (search database, send email).
  Agent uses A2A to delegate work to another agent (analyze this data).
  
  MCP is the nervous system (agent to world).
  A2A is the social system (agent to agent).
```

### 1.2 The Interoperability Vision

```
┌─────────────────────────────────────────────────────────────────────┐
│                     AGENT INTEROPERABILITY LAYER                       │
│                                                                       │
│   ┌──────────┐    A2A     ┌──────────┐    A2A     ┌──────────┐     │
│   │  SAP     │◄──────────►│  NVIDIA  │◄──────────►│ Wells    │     │
│   │  Agent   │            │  Agent   │            │ Fargo    │     │
│   │ Platform │            │ Platform │            │ Agent    │     │
│   └────┬─────┘            └────┬─────┘            └────┬─────┘     │
│        │ MCP                   │ MCP                   │ MCP        │
│   ┌────▼─────┐            ┌────▼─────┐            ┌────▼─────┐     │
│   │  Tools   │            │  Tools   │            │  Tools   │     │
│   │  (DB,    │            │  (GPU,   │            │  (Bank,  │     │
│   │   ERP)   │            │   CUDA)  │            │   Core)  │     │
│   └──────────┘            └──────────┘            └──────────┘     │
│                                                                       │
│   THE VISION: An agent on any platform can discover, communicate     │
│   with, and delegate to any other agent, using any tool —            │
│   regardless of vendor. Like HTTP for the web, A2A+MCP for agents.   │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. A2A Protocol Deep Dive

### 2.1 A2A Core Concepts

```
A2A PRIMITIVES:

1. AGENT CARD (discovery)
   GET /.well-known/agent.json
   → Returns agent metadata: name, capabilities, supported modes,
     authentication requirements, endpoint URLs.
   Like a website's robots.txt — any agent can discover any other.

2. TASK (unit of work)
   POST /tasks
   → Create a new task. Returns task ID for polling.
   A task is the A2A primitive for "do something for me."

3. MESSAGE (communication during task)
   Within a task, agents exchange messages. Messages can be:
   - Text (natural language)
   - Data (structured JSON)
   - Artifacts (files, images, structured outputs)
   - Instructions (meta-communication about the task)

4. TASK LIFECYCLE
   submitted → working → input-required → working → completed
                    ↓                       ↓
                 failed                  canceled

5. STREAMING
   Server-Sent Events (SSE) for real-time updates:
   - Status changes (working → completed)
   - Streaming artifacts (token-by-token output)
   - Input requests (agent needs human or other agent to provide info)
```

### 2.2 A2A in Practice

```python
# Example: Procurement agent delegates to Finance agent via A2A

# Step 1: Discover the Finance agent
async def discover_agent(agent_url: str) -> AgentCard:
    """Fetch another agent's card to learn its capabilities."""
    async with httpx.AsyncClient() as client:
        resp = await client.get(f"{agent_url}/.well-known/agent.json")
        return AgentCard(**resp.json())

# The Finance agent's card:
# {
#   "name": "Finance Intelligence Agent",
#   "capabilities": {
#     "skills": ["budget_analysis", "spend_forecasting", "compliance_check"],
#     "streaming": true,
#     "input_required": true
#   },
#   "endpoints": {
#     "tasks": "https://finance-agents.company.com/a2a/tasks"
#   },
#   "auth": {
#     "type": "oauth2",
#     "scopes": ["finance:read", "finance:analyze"]
#   }
# }

# Step 2: Create a task on the Finance agent
async def delegate_to_finance(
    finance_agent: AgentCard,
    task_description: str,
    context: dict,
) -> str:
    """Delegate a subtask to the Finance agent."""
    async with httpx.AsyncClient() as client:
        resp = await client.post(
            f"{finance_agent.endpoints['tasks']}",
            json={
                "task": {
                    "description": task_description,
                    "context": context,
                    "callback_url": "https://procurement-agents.company.com/a2a/callbacks",
                }
            },
            headers={"Authorization": f"Bearer {get_token(['finance:analyze'])}"},
        )
        task = resp.json()
        return task["id"]  # Poll or stream for results

# Step 3: Stream results as they arrive
async def stream_results(task_id: str, finance_agent: AgentCard):
    async with httpx.AsyncClient() as client:
        async with client.stream(
            "GET",
            f"{finance_agent.endpoints['tasks']}/{task_id}/stream",
            headers={"Accept": "text/event-stream"},
        ) as stream:
            async for line in stream.aiter_lines():
                if line.startswith("data: "):
                    event = json.loads(line[6:])
                    if event["kind"] == "status-update":
                        print(f"Status: {event['status']}")
                    elif event["kind"] == "artifact":
                        print(f"Artifact: {event['artifact'][:100]}...")
                    elif event["kind"] == "input-required":
                        # Finance agent needs more information
                        yield event  # Procurement agent provides the input
```

### 2.3 A2A Authentication & Trust

```
A2A TRUST MODEL:

BETWEEN INTERNAL AGENTS (same organization):
├── mTLS (mutual TLS): both agents present certificates
├── OAuth2 client credentials: agent identity → scoped access
├── Service mesh (Istio/Linkerd): automatic mTLS + policy
└── Audit: all A2A calls logged with both agent identities

BETWEEN ORGANIZATIONAL AGENTS (different companies):
├── OAuth2 authorization code: user grants agent-to-agent access
├── API keys + IP allowlisting: for trusted partners
├── Signed agent cards: verifiable agent identity (like SSL certs)
└── Liability: "If my agent makes a mistake based on your agent's
    data, who is responsible?" → Agent contracts (see Ch 145)

TRUST BUT VERIFY:
├── Every A2A response includes a confidence score
├── Every data artifact includes provenance (source agent, data origin)
├── Cross-agent audit trail: who asked whom, what was provided
└── Rate limiting: agents can't flood other agents
```

---

## 3. Agent API Design Patterns

### 3.1 External APIs for Agent Consumption

When designing APIs that agents will call (not humans), different rules apply:

```
HUMAN-FACING API:
  GET /api/suppliers?region=APAC&page=1&limit=20
  Response: {
    "data": [...],
    "pagination": {"page": 1, "total_pages": 47, "total_count": 932}
  }
  → Human reads docs, understands pagination, iterates.

AGENT-FACING API:
  POST /a2a/tasks
  Body: {
    "description": "Find all high-risk suppliers in APAC",
    "max_results": 50
  }
  Response: {
    "suppliers": [...],
    "summary": "Found 12 high-risk suppliers in APAC",
    "truncated": false,
    "suggested_next_steps": ["Check financials for top 3 suppliers"]
  }
  → Agent reads natural language description, gets summarized results,
    receives suggestions for what to do next.

AGENT API DESIGN PRINCIPLES:
├── Natural language interfaces: agents understand prose, not just JSON schemas
├── Self-describing responses: every field includes a human+LLM-readable description
├── Suggested next actions: the API tells the agent what it can do next
├── Confidence metadata: "confidence": 0.94, "data_quality": "complete"
├── Graceful degradation: partial results + explanation > error code
└── Rate limit headers: clear retry-after, not cryptic 429s
```

### 3.2 The Agent-Facing API Template

```python
@dataclass
class AgentAPIResponse:
    """Standard envelope for agent-facing API responses."""
    
    # The actual data
    result: Any
    
    # Metadata for the agent to understand the response
    summary: str              # One-sentence natural language summary
    confidence: float         # 0.0-1.0, how reliable is this data?
    data_quality: str         # "complete" | "partial" | "stale" | "estimated"
    
    # Actionability
    truncated: bool           # Were results cut off?
    total_available: int      # How many total results exist?
    suggested_actions: list[str]  # "View supplier details", "Export to report"
    
    # Provenance
    data_sources: list[str]   # Which systems produced this data?
    freshness: str            # "real-time" | "5 minutes ago" | "updated daily"
    
    # Navigation
    related_resources: list[dict]  # Links to related data the agent might need
    
    # Errors (when things go wrong)
    error: dict | None = None  # {"type": "partial_data", "message": "...",
                               #  "retry_possible": true, "retry_after": 30}
```

---

## 4. Building an Agent API Gateway

### 4.1 The API Gateway Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                     AGENT API GATEWAY                               │
│                                                                    │
│  ┌────────────────────────────────────────────────────────────┐  │
│  │                    AUTHENTICATION LAYER                      │  │
│  │  OAuth2 · mTLS · API Keys · Agent Identity Verification    │  │
│  └───────────────────────────┬────────────────────────────────┘  │
│                              │                                     │
│  ┌───────────────────────────▼────────────────────────────────┐  │
│  │                    ROUTING LAYER                             │  │
│  │  Agent Card Registry · Capability-Based Routing             │  │
│  │  "I need budget analysis" → route to Finance Agent          │  │
│  └───────────────────────────┬────────────────────────────────┘  │
│                              │                                     │
│  ┌───────────────────────────▼────────────────────────────────┐  │
│  │                    POLICY LAYER                              │  │
│  │  Rate Limiting · Content Filtering · Cost Enforcement       │  │
│  │  Cross-Agent Authorization · Data Residency                 │  │
│  └───────────────────────────┬────────────────────────────────┘  │
│                              │                                     │
│  ┌───────────────────────────▼────────────────────────────────┐  │
│  │                    OBSERVABILITY LAYER                       │  │
│  │  Cross-Agent Tracing · Cost Attribution · Usage Analytics   │  │
│  │  SLA Monitoring · Anomaly Detection                         │  │
│  └─────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────┘
```

### 4.2 Agent Card Registry

```python
class AgentCardRegistry:
    """Service discovery for agents: who can do what?"""
    
    def __init__(self):
        self.agents: dict[str, AgentCard] = {}
    
    def register(self, card: AgentCard):
        """An agent announces itself and its capabilities."""
        self.agents[card.name] = card
        logger.info(f"Agent registered: {card.name} ({card.capabilities})")
    
    def find_by_capability(self, skill: str) -> list[AgentCard]:
        """Find all agents that have a specific capability."""
        return [
            agent for agent in self.agents.values()
            if skill in agent.capabilities.get("skills", [])
        ]
    
    def find_by_task(self, task_description: str) -> list[AgentCard]:
        """Semantic search: which agent is best for this task?"""
        # In production: use embeddings to match task to agent capabilities
        # For now: keyword matching
        matches = []
        for agent in self.agents.values():
            score = self._semantic_match(task_description, agent)
            if score > 0.5:
                matches.append((agent, score))
        
        return [agent for agent, _ in sorted(matches, key=lambda x: x[1], reverse=True)]
    
    def health_check(self) -> dict:
        """Are all registered agents healthy?"""
        status = {}
        for name, card in self.agents.items():
            try:
                # Ping the agent's health endpoint
                resp = httpx.get(f"{card.endpoints.get('health', card.base_url + '/health')}")
                status[name] = "healthy" if resp.status_code == 200 else "degraded"
            except Exception:
                status[name] = "unreachable"
        return status
```

---

## 5. The Agent API Maturity Model

```
LEVEL 0: NO STANDARD API
├── Each agent has a custom integration.
├── Point-to-point wiring. Brittle. Unscalable.
└── Adding a new agent = writing custom glue code.

LEVEL 1: RESTful APIs (ad-hoc)
├── Agents expose REST endpoints. No standard format.
├── Each agent's API is different. Docs are inconsistent.
└── Integration is possible but slow.

LEVEL 2: A2A/MCP ADOPTION (current target)
├── Tools speak MCP. Agents speak A2A.
├── Standard discovery (Agent Cards). Standard task model.
├── Any MCP-compatible tool works with any agent.
└── Cross-team agent collaboration is practical.

LEVEL 3: AGENT ECOSYSTEM (Principal-level target)
├── Internal Agent Marketplace with standardized APIs.
├── Automatic capability discovery and routing.
├── Cross-organizational agent collaboration.
├── Agent contracts (legal/financial agreements between agents).
└── "My SAP procurement agent just asked your bank's compliance
    agent to verify a supplier. All automatic, all audited."
```

---

## 6. Systems to Build

1. **A2A Gateway** — An API gateway that handles agent discovery (Agent Card Registry), authentication, routing, rate limiting, and cross-agent tracing for A2A protocol communication.

2. **Agent API Design Toolkit** — A framework for building agent-facing APIs with the standard response envelope, confidence metadata, suggested actions, and self-describing schemas. Makes it easy to build APIs that agents can use effectively.

3. **Agent Card Registry** — A service discovery system where all agents in the organization register their capabilities. Supports both keyword and semantic search. Powers automatic routing of tasks to the right agent.

4. **Cross-Agent Observability Platform** — Extends tracing to span multiple agents communicating via A2A. Shows end-to-end latency, cost, and data provenance when Agent A delegates to Agent B who calls Agent C.

---

## References

- Chapter 7: Model Context Protocol (MCP) — tool integration standard
- Chapter 145: Agent Contracts & Resource Bounds
- Chapter 187: Multi-Agent Shared Memory
- Chapter 240-259: A2A Protocol, MCP Evolution
- Chapter 337: Multi-Agent Coordination Patterns
- [Google A2A Protocol](https://developers.google.com/agent-to-agent) — agent interoperability standard
- [MCP Specification](https://modelcontextprotocol.io) — tool protocol standard
- [OpenAPI](https://www.openapis.org) — REST API specification standard
