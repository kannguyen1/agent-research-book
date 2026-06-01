# 351 — Agent Build-vs-Buy & Vendor Strategy: The Principal's Procurement Playbook

**One-line definition.** Agent build-vs-buy strategy is the discipline of deciding what to build, what to compose, and what to buy in the agentic AI ecosystem — evaluating LLM providers, agent frameworks, vector databases, observability platforms, and safety tools — because a Principal who builds everything from scratch wastes millions, and one who buys everything locks the organization into vendor dependency.

**Why this chapter exists.** The agent ecosystem in 2026 is vast: 5+ major LLM providers, 10+ agent frameworks, 15+ vector databases, 8+ observability platforms. Every choice has switching costs, lock-in risks, and cost implications. A Principal must make these decisions with a structured framework, not gut feeling — and must know when to build the differentiating layer and when to compose the commodity.

---

## 1. The Build-Compose-Buy Framework

### 1.1 The Three Strategies

```
BUILD (your differentiating advantage):
├── WHAT: Custom code your team writes and maintains.
├── WHEN: This capability is your competitive advantage.
│         Off-the-shelf would make you the same as competitors.
├── EXAMPLES:
│   ├── Domain-specific tools (your company's proprietary data)
│   ├── Safety policies (your industry's compliance rules)
│   ├── Agent orchestration for your unique workflows
│   └── Internal tool marketplace (your tools, your ecosystem)
├── COST: Highest engineering cost. Highest flexibility.
└── RISK: Building what should have been bought (wasted effort).

COMPOSE (integrate existing building blocks):
├── WHAT: OSS projects, protocols, and standards integrated together.
├── WHEN: The building blocks exist and are good enough.
│         You add value in the INTEGRATION, not the components.
├── EXAMPLES:
│   ├── LangGraph for orchestration (don't build an agent loop)
│   ├── MCP for tool integration (don't invent a tool protocol)
│   ├── pgvector for vector storage (don't build a vector DB)
│   ├── OpenTelemetry for tracing (don't build a tracing system)
│   └── PostgreSQL for session storage (don't build a session store)
├── COST: Medium engineering cost (integration). Medium flexibility.
└── RISK: Composing incompatible pieces. "Duct-tape architecture."

BUY (pay for managed services):
├── WHAT: SaaS products and managed cloud services.
├── WHEN: The problem is well-solved. Building it would distract
│         from your differentiating work.
├── EXAMPLES:
│   ├── LLM APIs (Anthropic, OpenAI, Google) — don't host models
│   ├── Auth (Auth0, WorkOS) — don't build authentication
│   ├── Secrets management (Vault, AWS Secrets Manager)
│   ├── Monitoring (Datadog, Grafana Cloud) — compose with OTel
│   └── Error tracking (Sentry) — don't build an error tracker
├── COST: Lowest engineering cost. Monthly SaaS spend. Lowest flexibility.
└── RISK: Vendor lock-in. Cost at scale. Feature gaps you can't fill.
```

### 1.2 The Decision Matrix

```
BUILD vs COMPOSE vs BUY: THE DECISION ALGORITHM

QUESTION 1: IS THIS OUR DIFFERENTIATING CAPABILITY?
  YES → BUILD.
  NO  → Go to Question 2.

QUESTION 2: DOES AN OSS PROJECT SOLVE 80%+ OF THIS?
  YES → COMPOSE.
  NO  → Go to Question 3.

QUESTION 3: DOES A MANAGED SERVICE SOLVE THIS AT ACCEPTABLE COST?
  YES → BUY.
  NO  → BUILD (with reluctance — you're doing undifferentiated work).

EXAMPLES APPLIED:

"Should we build our own agent loop?"
  Q1: Differentiating? No. Every agent has a loop.
  Q2: OSS solve 80%+? Yes. LangGraph, AutoGen, CrewAI.
  → COMPOSE. Use LangGraph.

"Should we build our own procurement risk analysis tools?"
  Q1: Differentiating? Yes. Our risk methodology is proprietary.
  → BUILD. This is the differentiating layer.

"Should we build our own vector database?"
  Q1: Differentiating? No. Vector storage is commodity.
  Q2: OSS solve 80%+? Yes. pgvector, Milvus, Qdrant.
  → COMPOSE. Use pgvector (already have PostgreSQL).

"Should we build our own observability platform?"
  Q1: Differentiating? No. Tracing is the same for everyone.
  Q2: OSS solve 80%+? Yes. OpenTelemetry + Grafana.
  Q3: Managed available? Yes. Grafana Cloud, Datadog.
  → BUY or COMPOSE. Don't build an observability platform.
```

---

## 2. LLM Provider Evaluation

### 2.1 The 2026 Provider Landscape

```
MAJOR LLM PROVIDERS (2026):

ANTHROPIC (Claude):
├── Models: Haiku 4.5, Sonnet 4.6, Opus 4.7
├── Strengths: Safety, long-context (200K), tool use, coding
├── Weaknesses: Higher cost at scale, no self-hosted option
├── Best for: Safety-critical agents, coding agents, long reasoning
└── Pricing: Opus $15/$75 per M tokens in/out

OPENAI (GPT):
├── Models: GPT-4o, GPT-4.1, o4-mini
├── Strengths: Broad ecosystem, multimodal, fast inference
├── Weaknesses: Safety tooling less mature than Anthropic
├── Best for: General-purpose agents, multimodal tasks
└── Pricing: GPT-4o $2.50/$10 per M tokens in/out

GOOGLE (Gemini):
├── Models: Gemini 2.5 Pro, Gemini 2.5 Flash
├── Strengths: Massive context (1M+ tokens), competitive pricing
├── Weaknesses: Tool use less polished than Anthropic/OpenAI
├── Best for: Long-document analysis, research agents
└── Pricing: Flash $0.15/$0.60 per M tokens in/out

SELF-HOSTED (Llama, Qwen, DeepSeek):
├── Models: Llama 4, Qwen 3, DeepSeek-V3
├── Strengths: Privacy, no per-token cost, fine-tuning
├── Weaknesses: Hosting complexity, GPU costs, quality gap
├── Best for: Privacy-critical, high-volume, fine-tuned agents
└── Pricing: GPU hosting ~$2-5/hour for inference node
```

### 2.2 The Provider Selection Framework

```python
class LLMProviderEvaluator:
    """Evaluate LLM providers against organizational requirements."""
    
    CRITERIA = {
        "quality": 0.30,       # Task success rate on representative evals
        "cost": 0.25,           # Per-token and per-task cost
        "safety": 0.20,         # Safety features, red-team results
        "reliability": 0.10,    # Uptime, latency p95, rate limits
        "ecosystem": 0.10,      # Tool support, SDK quality, docs
        "compliance": 0.05,     # Data residency, SOC 2, HIPAA, EU AI Act
    }
    
    def evaluate(self, provider: str) -> "ProviderScore":
        scores = {}
        
        # Quality: Run 100-task eval suite on this provider
        scores["quality"] = self._benchmark_quality(provider)
        
        # Cost: Model cost at projected volume
        scores["cost"] = self._project_cost(
            provider,
            monthly_tokens_in=50_000_000,   # Your projected volume
            monthly_tokens_out=15_000_000,
        )
        
        # Safety: Run safety eval suite
        scores["safety"] = self._benchmark_safety(provider)
        
        # Reliability: Historical uptime + latency
        scores["reliability"] = self._reliability_score(provider)
        
        # Ecosystem: SDK quality, MCP support, docs
        scores["ecosystem"] = self._ecosystem_score(provider)
        
        # Compliance: Data processing agreements, certifications
        scores["compliance"] = self._compliance_score(provider)
        
        # Weighted total
        total = sum(
            scores[criterion] * weight
            for criterion, weight in self.CRITERIA.items()
        )
        
        return ProviderScore(provider=provider, scores=scores, total=total)
    
    def recommendation(self) -> str:
        """Multi-provider is almost always the right answer."""
        scores = {p: self.evaluate(p) for p in self.providers}
        
        # Primary: best overall
        primary = max(scores.values(), key=lambda s: s.total)
        
        # Secondary: best cost (for routing)
        secondary = max(scores.values(), key=lambda s: s.scores["cost"])
        
        # Fallback: different infrastructure from primary
        fallback = self._best_fallback(primary)
        
        return f"""
        RECOMMENDED PROVIDER STRATEGY:
        
        Primary: {primary.provider} (score: {primary.total:.2f})
        → Used for: Complex reasoning, safety-critical tasks.
        
        Cost-optimized: {secondary.provider} (cost score: {secondary.scores['cost']:.2f})
        → Used for: Simple extraction, summarization, routing targets.
        
        Fallback: {fallback.provider} (different cloud from primary)
        → Used for: Automatic failover during provider outages.
        
        ESTIMATED COST SAVINGS: 40-55% vs single-provider.
        """
```

### 2.3 The Multi-Provider Mandate

```
WHY YOU NEED MULTIPLE PROVIDERS (even if you have a favorite):

1. AVAILABILITY
   → Every major LLM provider has had multi-hour outages.
   → Single provider = single point of failure.
   → Multi-provider = automatic failover.

2. COST OPTIMIZATION
   → No single provider is cheapest for everything.
   → Haiku is best for extraction. Flash is best for summarization.
   → Route by task type. Save 40-55%.

3. NEGOTIATING LEVERAGE
   → "We spend $50K/month with you. OpenAI quoted us 15% less."
   → Enterprise discounts require credible alternatives.

4. MODEL DIVERSITY
   → Different models have different strengths.
   → Claude for safety, GPT-4o for multimodal, Gemini for long context.
   → No single model is best at everything.

5. REGULATORY COMPLIANCE
   → Some jurisdictions require data to stay in specific clouds.
   → Multi-provider = multi-cloud = compliance flexibility.

THE 3-PROVIDER MINIMUM:
├── Primary: Best quality for your most common task type.
├── Cost: Cheapest for simple tasks (routing target).
├── Fallback: Different cloud provider. For outages.
└── Optional 4th: Self-hosted (Llama/Qwen) for privacy-critical tasks.
```

---

## 3. Agent Framework Selection

### 3.1 Framework Evaluation Matrix

```
AGENT FRAMEWORKS (2026):

LANGGRAPH (LangChain):
├── Type: Graph-based orchestration
├── Strengths: Explicit control flow, great debugging, large community
├── Weaknesses: Verbosity, abstraction overhead
├── Best for: Complex multi-step agents with conditional branching
├── Build/Compose/Buy: COMPOSE (OSS, Apache 2.0)
└── When to avoid: Simple linear agents (overkill)

AUTOGEN (Microsoft):
├── Type: Conversational multi-agent
├── Strengths: Natural multi-agent conversations, role-based
├── Weaknesses: Less control over exact execution order
├── Best for: Collaborative multi-agent workflows, debate patterns
├── Build/Compose/Buy: COMPOSE (OSS, MIT)
└── When to avoid: Single-agent tasks, strict execution order needed

CREWAI:
├── Type: Role-based agent teams
├── Strengths: Simple API, fast to prototype, good for demos
├── Weaknesses: Less production-hardened, smaller community
├── Best for: Quick multi-agent prototypes, hackathons
├── Build/Compose/Buy: COMPOSE (OSS, MIT)
└── When to avoid: Production-critical systems (maturing)

DEEP AGENTS (LangChain):
├── Type: Supervisor + specialized subagents
├── Strengths: Built-in filesystem, todo, subagent delegation
├── Weaknesses: Opinionated, tied to LangChain ecosystem
├── Best for: Complex coding/research agents with subtask delegation
├── Build/Compose/Buy: COMPOSE (OSS, Apache 2.0)
└── When to avoid: Simple agents, non-Python stacks

NO FRAMEWORK (direct API):
├── Type: Custom agent loop with direct LLM API calls
├── Strengths: Maximum control, no abstraction overhead, no dependency risk
├── Weaknesses: Build everything yourself, more code to maintain
├── Best for: Simple agents, teams with strong agent expertise
└── Build/Compose/Buy: BUILD (or rather, don't over-build)

RECOMMENDATION (Principal-level):
├── Start with NO framework. Build one agent with direct API calls.
│   → You need to understand the agent loop before abstracting it.
├── When you need complex orchestration → LangGraph.
├── When you need multi-agent conversation → AutoGen.
├── When you need supervisor-worker → Deep Agents.
└── NEVER: Build your own agent framework. It's not differentiating.
```

### 3.2 Framework Risk Assessment

```
RISKS OF FRAMEWORK DEPENDENCY:

1. VERSION CHURN
   → LangGraph went from 0.0.x to 0.3.x in 6 months. Breaking changes.
   → MITIGATION: Pin versions. Abstract framework behind your own interface.
     Your agent code imports from `your_platform.orchestration`, not
     `langgraph`. If you switch frameworks, change one adapter, not 50 agents.

2. ABSTRACTION LEAK
   → Framework hides LLM calls. You can't see cost per step.
   → MITIGATION: Always pass your own LLM client to the framework.
     Wrap with telemetry. Framework should orchestrate, not own the LLM.

3. OPINIONATED CONSTRAINT
   → Framework forces a specific way of doing memory, tools, state.
   → MITIGATION: Evaluate if the framework's opinions match your needs.
     If they don't, the framework will fight you every step.

4. ABANDONMENT RISK
   → OSS projects get abandoned. It happens.
   → MITIGATION: Prefer frameworks with 5K+ GitHub stars, active
     maintainers, and a commercial backer (LangChain, Microsoft).
     Have an escape plan: could you migrate in 2 weeks if needed?

5. DEBUGGING COMPLEXITY
   → "Why did the agent do that?" → Trace through framework internals.
   → MITIGATION: Framework must support OpenTelemetry export.
     If you can't trace it, you can't debug it.
```

---

## 4. Infrastructure Vendor Selection

### 4.1 Vector Database Comparison

```
VECTOR DATABASES (2026):

PGVECTOR (PostgreSQL extension):
├── Best for: Teams already on PostgreSQL. Simple needs. < 10M vectors.
├── Pros: No new database. Existing backups, replication, auth.
├── Cons: Slower at scale. Limited ANN algorithm options.
├── Verdict: COMPOSE. Default choice unless you have specific needs.

Pinecone:
├── Best for: Turnkey vector search. No ops. > 10M vectors.
├── Pros: Fast, managed, good filtering, serverless option.
├── Cons: Vendor lock-in. Data egress costs. Can't self-host.
├── Verdict: BUY if you need managed. Higher cost, lower ops burden.

Qdrant:
├── Best for: High-performance, self-hosted or cloud. Advanced filtering.
├── Pros: Fast, great filtering, OSS core + cloud option.
├── Cons: Smaller ecosystem than Pinecone.
├── Verdict: COMPOSE (OSS) or BUY (cloud). Best middle ground.

Milvus:
├── Best for: Massive scale. > 100M vectors. GPU acceleration.
├── Pros: Cloud-native, scalable, rich index types.
├── Cons: Complex to operate. Kubernetes required. Overkill for < 10M.
├── Verdict: COMPOSE for massive scale. Overkill otherwise.

Weaviate:
├── Best for: Hybrid search (vector + keyword). Built-in modules.
├── Pros: Hybrid search, GraphQL API, generative search modules.
├── Cons: Smaller community than Pinecone/pgvector.
├── Verdict: COMPOSE if hybrid search is core to your use case.
```

### 4.2 Observability Platform Comparison

```
AGENT OBSERVABILITY (2026):

LANGSNITH (LangChain):
├── Best for: LangChain/LangGraph users. Agent-specific tracing.
├── Pros: Purpose-built for LLM apps. Traces agent decisions.
├── Cons: Tied to LangChain ecosystem.
├── Verdict: BUY if LangChain shop. Otherwise, consider alternatives.

ARIZE PHOENIX:
├── Best for: OSS-first, OpenTelemetry-native. LLM evaluation built in.
├── Pros: OSS (can self-host). OTel native. Eval capabilities.
├── Cons: Newer product. Smaller community than Datadog.
├── Verdict: COMPOSE (OSS) or BUY (cloud). Strong OSS option.

DATADOG / GRAFANA CLOUD:
├── Best for: Organizations already using them for infrastructure.
├── Pros: Unified infra + LLM observability. Existing knowledge.
├── Cons: Not LLM-native. Agent tracing requires custom setup.
├── Verdict: BUY if already in use. Add OTel export for LLM spans.

SELF-BUILT (OpenTelemetry + Grafana):
├── Best for: Teams with observability expertise. Custom needs.
├── Pros: Full control. No vendor lock-in. OSS.
├── Cons: Build and maintain dashboards yourself.
├── Verdict: COMPOSE. Good option for platform teams.
```

---

## 5. The Build-vs-Buy Decision Process

### 5.1 The Decision Framework

```
STEP 1: CAPABILITY AUDIT
  List every capability your agent platform needs:
  ├── LLM access
  ├── Agent orchestration
  ├── Tool integration protocol
  ├── Memory storage (vector, relational, graph)
  ├── Session management
  ├── Authentication & authorization
  ├── Safety & policy enforcement
  ├── Evaluation pipeline
  ├── Observability (traces, metrics, logs)
  ├── Cost tracking & budgeting
  ├── CI/CD pipeline
  ├── Developer SDK
  ├── Developer console / UI
  └── Documentation & tutorials

STEP 2: BUILD-COMPOSE-BUY CLASSIFICATION
  For each capability, apply the decision algorithm:
  
  BUILD:
  ├── Safety & policy enforcement (your policies are differentiating)
  ├── Developer SDK (your DX is your platform's face)
  ├── Internal tool marketplace (your tools, your ecosystem)
  └── Domain-specific agent evaluation suites
  
  COMPOSE:
  ├── Agent orchestration (LangGraph, AutoGen)
  ├── Tool integration (MCP protocol, MCP servers)
  ├── Memory storage (pgvector, Neo4j)
  ├── Session management (PostgreSQL)
  ├── Observability (OpenTelemetry + Grafana/Phoenix)
  └── CI/CD pipeline (GitHub Actions + your eval gates)
  
  BUY:
  ├── LLM access (Anthropic, OpenAI, Google APIs)
  ├── Authentication (Auth0, WorkOS)
  ├── Secrets management (Vault, AWS Secrets Manager)
  ├── Infrastructure (AWS/GCP/Azure)
  └── Error tracking (Sentry)

STEP 3: INTEGRATION COST ESTIMATION
  For each COMPOSE or BUY decision, estimate:
  ├── Integration effort (engineering weeks)
  ├── Ongoing maintenance (engineering hours/month)
  ├── Monthly cost (SaaS/LaaS fees)
  ├── Migration cost if we switch (engineering weeks)
  └── Risk of vendor abandonment/discontinuation

STEP 4: MAKE THE DECISIONS
  Document each decision in an ADR.
  Review every 6 months (the ecosystem changes fast).
```

### 5.2 The Total Cost of Ownership Model

```python
class BuildVsBuyTCO:
    """Total cost of ownership comparison."""
    
    def __init__(self, capability: str, time_horizon_years: int = 3):
        self.capability = capability
        self.time_horizon = time_horizon_years
    
    def build_cost(self) -> dict:
        """Cost of building this capability in-house."""
        eng_weeks = self._estimate_eng_weeks()
        eng_hourly = 150  # Fully loaded cost per engineering hour
        
        return {
            "initial_build": eng_weeks * 40 * eng_hourly,
            "annual_maintenance": eng_weeks * 0.2 * 40 * eng_hourly * self.time_horizon,
            "opportunity_cost": eng_weeks * 40 * eng_hourly * 0.5,  # Could've built something else
            "infra_cost": self._estimate_infra_cost() * 12 * self.time_horizon,
            "total": 0,  # Computed below
        }
    
    def buy_cost(self) -> dict:
        """Cost of buying this capability as SaaS."""
        return {
            "monthly_fee": self._estimate_monthly_fee(),
            "annual_total": self._estimate_monthly_fee() * 12 * self.time_horizon,
            "integration_cost": self._estimate_integration_weeks() * 40 * 150,
            "migration_cost_risk": self._estimate_migration_weeks() * 40 * 150 * 0.3,
            "total": 0,  # Computed below
        }
    
    def recommend(self) -> str:
        build = self.build_cost()
        build["total"] = (
            build["initial_build"] +
            build["annual_maintenance"] +
            build["opportunity_cost"] +
            build["infra_cost"]
        )
        
        buy = self.buy_cost()
        buy["total"] = (
            buy["integration_cost"] +
            buy["annual_total"] +
            buy["migration_cost_risk"]
        )
        
        if build["total"] < buy["total"] * 0.7:
            return "BUILD — significantly cheaper and/or differentiating."
        elif buy["total"] < build["total"] * 0.7:
            return "BUY — significantly cheaper and well-solved."
        else:
            return "COMPOSE — costs are comparable. Prefer OSS for flexibility."

# Example: Vector Database
tco = BuildVsBuyTCO("Vector Database", time_horizon_years=3)

# Build: Custom vector DB
# → 40 eng weeks initial. 8 weeks/year maintenance.
# → Total: ~$420K (3 years)

# Buy: Pinecone
# → $2K/month. 2 weeks integration.
# → Total: ~$85K (3 years)

# Compose: pgvector
# → 3 weeks integration. $0/month (already have PostgreSQL).
# → Total: ~$18K (3 years)

# RECOMMENDATION: COMPOSE pgvector.
```

---

## 6. Systems to Build

1. **Vendor Evaluation Scorecard** — A standardized evaluation template for LLM providers, frameworks, and infrastructure vendors. Includes weighted criteria, benchmark results, and cost projections. Updated quarterly as the ecosystem evolves.

2. **Build-vs-Buy Decision Log** — An ADR-based log of every build-vs-buy decision with rationale, TCO analysis, and review dates. Prevents re-litigating decisions and tracks when it's time to re-evaluate.

3. **Provider Health Dashboard** — A dashboard monitoring the health of critical vendors: uptime, latency, cost trends, API deprecation notices, and security incidents. Alerts when a vendor relationship needs attention.

---

## References

- Chapter 329: Agent Economics & Cost Engineering — cost modeling
- Chapter 330: Agent Platform Engineering — what to build in the platform
- Chapter 342: Agent API Design & A2A Protocol — protocol standards
- Chapter 344: Agent Data Engineering — infrastructure choices
- Chapter 350: The Principal's Technical Writing — ADR format for decisions
- [MCP Registry](https://modelcontextprotocol.io) — MCP server ecosystem
- [LangGraph](https://langchain-ai.github.io/langgraph/) — orchestration framework
