# 329 — Agent Economics & Cost Engineering: The Principal's P&L Mindset

**One-line definition.** Agent economics is the discipline of designing, measuring, and optimizing the unit cost of autonomous AI work — treating every agent invocation as a financial transaction with revenue, cost, margin, and ROI. A Principal Engineer who cannot discuss the P&L of their agent platform cannot get it funded.

**Why this chapter exists.** By 2026, every Principal AI Engineer JD includes cost optimization — implicitly or explicitly. NVIDIA's asks for "cost/token telemetry." Wells Fargo's asks for "cost-per-task" analysis. SAP's asks for "efficiency." The engineer who can say "this agent architecture costs $0.03 per task at p99 latency of 2.1s and generates $0.47 in procurement savings" gets promoted. The one who says "it uses GPT-4o" does not.

---

## 1. The Agent Economics Model

An agent is not a chat completion. An agent is a **multi-step decision process** where each step consumes tokens, time, and tool-call resources. The economics are fundamentally different:

```
Traditional SaaS Economics:
  Revenue = Users × Monthly Price
  Cost = Infrastructure + People
  Margin = Revenue - Cost

Agent Economics:
  Revenue = Value of completed tasks - Cost of failed tasks
  Cost = Σ(step_tokens × token_price) + Σ(tool_calls × tool_cost) + Σ(human_reviews × labor_cost)
  Margin = Revenue - Cost
  RISK = Variance in cost per task (can be 100× between simple and complex tasks)
```

### 1.1 The Agent Cost Stack

```
TOTAL COST PER TASK = 

  LLM COSTS
  ├── Input tokens × $/1M input tokens (prompt, context, retrieved docs, memory, history)
  ├── Output tokens × $/1M output tokens (reasoning, tool call JSON, final answer)
  ├── Cache hits × $/1M cached tokens (prompt caching, context caching)
  └── Thinking tokens × $/1M (extended thinking, reasoning traces — Claude/OpenAI o-series)

+ TOOL COSTS
  ├── API calls × $/call (search APIs, database queries, external services)
  ├── Compute × $/second (code execution sandbox, GPU for inference)
  ├── Storage × $/GB-month (vector DB, knowledge graph, memory stores)
  └── Bandwidth × $/GB (data transfer between services)

+ OPERATIONAL COSTS
  ├── Human review × $/review (HITL interventions for high-risk actions)
  ├── Observability × $/trace (LangFuse/LangSmith trace storage and processing)
  ├── Evaluation × $/eval-run (automated eval suite execution)
  └── Platform overhead × $/agent-hour (orchestration, scheduling, routing)

+ FAILURE COSTS
  ├── Retry cost = failed attempts × cost per attempt
  ├── Recovery cost = human time to fix agent mistakes
  ├── Reputation cost = user trust lost from bad outputs
  └── Compliance cost = audit, reporting, incident response
```

### 1.2 The Token Economics Table (May 2026)

| Model | Input $/1M tokens | Output $/1M tokens | Cached Input $/1M | Notes |
|-------|-------------------|--------------------|--------------------|-------|
| GPT-4o | $2.50 | $10.00 | $1.25 | General purpose, fast |
| GPT-4o-mini | $0.15 | $0.60 | $0.075 | Cheap, good for simple steps |
| Claude Opus 4 | $15.00 | $75.00 | $1.50 | Reasoning-heavy, planning |
| Claude Sonnet 4 | $3.00 | $15.00 | $0.30 | Best coding, primary agent model |
| Claude Haiku 4.5 | $0.80 | $4.00 | $0.08 | Fast extraction, classification |
| Gemini 2.5 Pro | $2.50 | $10.00 | $0.625 | Long context, multimodal |
| Gemini 2.5 Flash | $0.15 | $0.60 | $0.0375 | Cheapest capable, high throughput |
| Llama 4 (self-hosted) | ~$0.10* | ~$0.40* | N/A | *GPU compute cost, not API price |
| DeepSeek-V3 | $0.27 | $1.10 | $0.07 | Strong open-weight alternative |

### 1.3 Real Task Cost Examples

```
TASK: "Summarize this 50-page PDF"
├── Cheap approach (GPT-4o-mini, single pass): $0.003
├── Standard approach (Claude Sonnet, chunk + summarize): $0.08
├── Premium approach (Opus planning + Sonnet execution): $0.35
└── Overkill (Opus everything, full processing): $2.10

TASK: "Research competitors in X market and write a report"
├── Naive agent (GPT-4o, 25 web searches, 15 LLM calls): $1.80
├── Optimized agent (Sonnet planning, Haiku extraction, model routing): $0.47
└── With caching (prompt cache hits on research template): $0.31

TASK: "Fix this bug across 5 files" (SWE-bench style)
├── Naive agent (Opus for everything, 50 steps): $12.40
├── Routed agent (Sonnet for edits, Opus for planning only): $4.20
└── Optimized with worktree parallelism: $2.80

TASK: "Multi-agent procurement risk analysis" (SAP-style)
├── Single agent doing everything: $3.50
├── Fan-out (5 subagents parallel, merge): $6.20 (more tokens, less time)
└── Squad pipeline (sequential specialists, shared context): $2.90
```

---

## 2. Cost Optimization Strategies (The Principal's Toolkit)

### 2.1 Model Routing — The #1 Cost Lever

Model routing (Chapter 323) is the single highest-ROI optimization for agent systems. The principle:

> Use the cheapest model that can reliably do this step. Escalate only when necessary.

```
Routing Decision Matrix:

Step Type              | Default Model    | Escalate To      | Escalation Trigger
-----------------------|------------------|------------------|------------------------
File search/grep       | Haiku            | Sonnet           | >50 results, ambiguous match
Document chunking      | Haiku            | Sonnet           | Complex tables, multi-column
Entity extraction      | Haiku            | Sonnet           | Confidence < 0.8
Code generation        | Sonnet           | Opus             | Multi-file, architecture change
Test writing           | Sonnet           | Opus             | Complex mocking, integration
Planning/decomposition | Opus             | —                | (Always use best model)
Verification/review    | Sonnet           | Opus             | Security-sensitive, financial
User-facing response   | Sonnet           | —                | Quality floor
Data analysis          | Sonnet           | Opus             | Statistical inference needed
Summarization          | Haiku            | Sonnet           | >10K words, technical content

Savings from routing (measured): 40-65% reduction in total LLM cost
with <3% degradation in task success rate.
```

### 2.2 Prompt Caching — Free Money If You Structure Right

```
CACHEABLE PATTERNS (hit rate → savings):
├── System prompt + tool schemas: 95%+ hit rate (same every call)
│   └── Savings: ~90% on input tokens for the system message portion
├── Retrieved documents: 30-60% hit rate (depends on query similarity)
├── Few-shot examples: 70%+ hit rate (static examples)
├── Memory/context files: 50%+ hit rate (CLAUDE.md, project memory)
└── Conversation prefix: variable (depends on session length)

ANTI-PATTERNS THAT BREAK CACHING:
├── Dynamic system prompts (changing instructions per user)
├── Timestamps or request IDs in messages
├── Randomly ordered few-shot examples
├── User-specific data in cacheable prefix
└── Non-deterministic tool descriptions
```

### 2.3 Observation Truncation

Tool outputs routinely exceed what the model needs. A `grep` might return 50KB; the agent needed 3 lines. Every byte in context costs money.

```
Strategy:
├── Hard truncation: keep first N characters (simple, risky)
├── Smart truncation: keep lines matching the query (grep -A/-B context)
├── LLM summarization: use a cheap model to summarize tool output before feeding to main model
└── Structured extraction: parse tool output into typed records, discard raw

Example: A web search returns 200KB of HTML
├── Naive: put all 200KB in context → $0.50 in input tokens
├── Extract text: strip HTML → 15KB → $0.038
├── LLM-summarize (Haiku): extract relevant paragraphs → 3KB → $0.008 + $0.001 = $0.009
└── Savings: 98% reduction
```

### 2.4 Batching & Parallelism

```
STRATEGIES:
├── Parallel tool calls: call N tools in one turn (most models support this)
│   └── Saves: N-1 round-trips of context re-sending
├── Batch API: for offline/background tasks, use batch endpoints (50% discount)
├── Fan-out with merge: N subagents work in parallel, results merged once
└── Precomputation: pre-compute embeddings, summaries, indexes offline
```

### 2.5 Caching at Every Layer

```
CACHE HIERARCHY:
├── L1: Prompt cache (Anthropic/OpenAI built-in, automatic, ephemeral)
├── L2: Semantic cache (cache LLM responses by embedding similarity of query)
│   └── Tool: GPTCache, Redis + embeddings
├── L3: Result cache (cache tool outputs by hash of inputs)
│   └── "search for X" → cache results for 1 hour
├── L4: Computation cache (pre-computed embeddings, summaries, indexes)
└── L5: Model cache (fine-tuned small model that replaces LLM for common queries)
```

---

## 3. Pricing Your Agents — The Business Model

A Principal Engineer must answer: "How do we charge for this agent?"

### 3.1 Pricing Models

```
MODEL 1: PER-TASK PRICING
├── Fixed fee per completed task ("$5 per procurement risk report")
├── Tiered by complexity ("$2 simple, $10 complex")
├── Risk: cost variance eats margin on complex tasks
└── Best for: well-understood task distributions

MODEL 2: SUBSCRIPTION + USAGE
├── Base monthly fee + per-task fee above threshold
├── Example: "$500/month includes 200 tasks, $2/additional task"
├── Aligns incentives: customer pays for value, you cover costs
└── Best for: enterprise deployments with predictable base load

MODEL 3: OUTCOME-BASED PRICING
├── Pay for results, not actions ("$50 per successfully resolved support ticket")
├── Highest upside, highest risk
├── Requires trustworthy evaluation to prevent disputes
└── Best for: high-value, verifiable outcomes

MODEL 4: PLATFORM PRICING (Principal-level concern)
├── Charge internal teams for platform usage (cost allocation, not profit)
├── Per-agent-hour, per-tool-call, per-GB-memory
├── Enables chargeback, incentivizes efficiency
└── Required by: any enterprise with 10+ teams building agents
```

### 3.2 The Unit Economics Dashboard

Every Principal should build this dashboard:

```
┌─────────────────────────────────────────────────────────┐
│                  AGENT UNIT ECONOMICS                      │
│                                                           │
│  Cost per Task (P50):  $0.47    Tasks Today:     1,247   │
│  Cost per Task (P95):  $2.31    Daily Cost:      $892    │
│  Cost per Task (P99):  $8.40    Monthly Run Rate: $26,760│
│                                                           │
│  Cost Breakdown:               Efficiency Metrics:        │
│  ████████████ LLM    62%       Cache Hit Rate:   47%     │
│  ██████ Tools         18%      Avg Steps/Task:   8.3     │
│  ████ Ops             12%      Route Efficiency: 72%     │
│  ██ Human Review       8%      Retry Rate:        6%     │
│                                                           │
│  Top Cost Drivers:               Optimization Levers:     │
│  1. Opus calls in planning       → Route to Sonnet       │
│  2. Unbounded web searches       → Cap at 10 searches    │
│  3. Full PDF in context          → Page-level chunking   │
└─────────────────────────────────────────────────────────┘
```

---

## 4. Budget Enforcement Architecture

Production agents need hard budget constraints. Without them, a single runaway agent can generate a $10,000 bill.

```python
class AgentBudget:
    """Enforces cost, step, and time budgets during agent execution."""

    def __init__(
        self,
        max_steps: int = 50,
        max_tokens: int = 200_000,
        max_cost_usd: float = 5.00,
        max_wall_seconds: float = 300.0,
        max_tool_calls: int = 100,
    ):
        self.max_steps = max_steps
        self.max_tokens = max_tokens
        self.max_cost = max_cost_usd
        self.max_seconds = max_wall_seconds
        self.max_tool_calls = max_tool_calls

        self.steps_taken = 0
        self.tokens_used = 0
        self.cost_accrued = 0.0
        self.tool_calls_made = 0
        self.start_time = time.time()

    def check(self) -> bool:
        """Returns True if budget is still available. Raises if exceeded."""
        if self.steps_taken >= self.max_steps:
            raise StepBudgetExceeded(f"{self.steps_taken}/{self.max_steps}")
        if self.tokens_used >= self.max_tokens:
            raise TokenBudgetExceeded(f"{self.tokens_used}/{self.max_tokens}")
        if self.cost_accrued >= self.max_cost:
            raise CostBudgetExceeded(f"${self.cost_accrued:.2f}/${self.max_cost}")
        if time.time() - self.start_time >= self.max_seconds:
            raise TimeBudgetExceeded(f"{elapsed:.0f}s/{self.max_seconds}s")
        if self.tool_calls_made >= self.max_tool_calls:
            raise ToolCallBudgetExceeded(f"{self.tool_calls_made}")
        return True

    def record_llm_call(self, input_tokens: int, output_tokens: int,
                         model: str, cache_hit_tokens: int = 0):
        cost = compute_cost(model, input_tokens, output_tokens, cache_hit_tokens)
        self.tokens_used += input_tokens + output_tokens
        self.cost_accrued += cost

    def record_tool_call(self, tool_name: str, cost: float = 0.0):
        self.tool_calls_made += 1
        self.cost_accrued += cost

    def record_step(self):
        self.steps_taken += 1
```

### 4.1 Graceful Degradation Under Budget Pressure

```
When budget is at 80%:
├── Route all future calls to cheaper models
├── Truncate observations more aggressively
├── Skip optional verification steps
└── Warn the user: "I'm approaching my budget limit"

When budget is at 95%:
├── Switch to best-effort mode: return partial results, not complete failure
├── Save state for resumption with fresh budget
└── Return: "Here's what I found with the remaining budget. To continue..."

When budget is exceeded:
├── Save checkpoint
├── Return partial results with explanation
└── NEVER: silently fail, return hallucinated results, or exceed budget
```

---

## 5. The Principal's Cost Conversation

When you present your agent platform to leadership, the first question is not "how accurate is it?" — it's "how much does it cost, and what value does it create?"

```
THE 60-SECOND COST BRIEF:

"Last month, our agent platform completed 31,247 tasks.
 Average cost: $0.47 per task. Total LLM spend: $14,686.
 
 Compared to the human baseline of $8.50 per task (15 minutes
 of analyst time at $34/hr), we saved approximately $251,000
 in labor costs — a 17:1 ROI on LLM spend.
 
 Our top cost driver is Opus model calls during planning,
 accounting for 34% of spend on only 8% of calls. We're
 testing a Sonnet-based planner that would reduce this by
 60% with no measured accuracy loss.
 
 The platform's unit cost has decreased 23% quarter-over-quarter
 through routing optimization and prompt caching."
```

---

## 6. Systems to Build

1. **Agent Cost Telemetry Pipeline** — Instrument every agent step with token counts, model used, cache hits, tool costs, and latency. Feed into a time-series database. Build the unit economics dashboard above.

2. **Dynamic Model Router** — A service that selects the cheapest capable model for each agent step based on step type, task complexity, and budget remaining. Implements the routing decision matrix from Section 2.1.

3. **Budget Enforcement Gateway** — A pre-execution and mid-execution budget enforcer that caps spending per task, per user, per day, and per month. Returns partial results gracefully when budget is exhausted.

4. **Cost Attribution System** — Track costs per user, per team, per agent type, per task category. Generate monthly cost reports. Enable chargeback for internal platform users.

---

## References

- Chapter 27: Cost & Latency Budgeting
- Chapter 86: FrugalGPT — cascading model selection for cost savings
- Chapter 87: RouteLLM — learned model routing from preference data
- Chapter 88: Confidence-Driven Router — routing on calibration
- Chapter 323: Agent Model Routing 2026 Deep Synthesis
- Chapter 278: Agent Unit Economics 2026
- [Anthropic Prompt Caching Documentation](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [OpenAI Batch API](https://platform.openai.com/docs/guides/batch)
