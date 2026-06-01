# 338 — Agent Skills Engineering & Tool Design: The Interface That Makes Agents Useful

**One-line definition.** Skills engineering is the discipline of designing, implementing, testing, and curating the tools and skill packages that agents use to interact with the world — because an agent with bad tools is like a surgeon with butter knives: the intelligence is there, but the outcomes will be disastrous.

**Why this chapter exists.** Every Principal JD requires tool/skill expertise. NVIDIA: "Build reusable capabilities — tool integration, skill marketplace." SAP: "Build agent orchestration with tool integration." Autodesk: "Integration with internal and external tools." A Principal designs the tools that dozens of agents and hundreds of engineers will depend on — the quality of those tools determines the quality of every agent built on the platform.

---

## 1. The Tool Design Philosophy

### 1.1 The Three Audiences of a Tool

```
EVERY TOOL HAS THREE USERS:

1. THE LLM (primary user)
   The LLM reads your tool's name, description, and parameter
   schema to decide whether to call it. If the LLM can't
   understand your tool, it will never be used.

2. THE AGENT DEVELOPER (integrator)
   The engineer who wires your tool into an agent definition.
   They need clear docs, sensible defaults, and predictable
   behavior. If your tool is confusing, they'll build their own.

3. THE PLATFORM (infrastructure)
   The platform needs to authenticate, authorize, rate-limit,
   log, and monitor your tool. Standard interfaces (MCP) make
   this possible. Custom protocols make it impossible.

DESIGN FOR THE LLM FIRST. If the LLM can't use it, nothing else matters.
```

### 1.2 The Golden Rules of Tool Design

```
RULE 1: ONE TOOL, ONE JOB
  BAD:  search_or_create_supplier(query, create_if_missing, ...)
  GOOD: search_supplier(query) + create_supplier(data)
  → The LLM needs to understand what a tool does from its name.
  → "Or" in a name means it's two tools.

RULE 2: THE DESCRIPTION IS FOR THE LLM, NOT THE HUMAN
  BAD:  """Search the procurement database."""
  GOOD: """Search for suppliers, purchase orders, or contracts in the
           procurement database. Returns a list of matching records with
           supplier name, order value, status, and last updated date.
           Use this when you need to find specific procurement records.
           Do NOT use this for financial data — use query_financial_db."""
  → Tell the LLM: what it does, what it returns, when to use it,
    when NOT to use it.

RULE 3: PARAMETERS MUST BE SELF-DESCRIBING
  BAD:  def search(q: str, f: dict, l: int = 10)
  GOOD: def search_suppliers(
            query: str,                    # Natural language search query
            filters: SupplierFilters,      # {"region": "APAC", "risk_level": "high"}
            max_results: int = 10,         # Maximum number of results (1-100)
        )
  → Every parameter needs a type, a description, and constraints.

RULE 4: RETURN STRUCTURED, TRIMMED RESULTS
  BAD:  Return raw 200KB JSON blob from the API.
  GOOD: Return a list of typed records, each with only the fields
        the LLM needs. Truncate long text fields. Include a
        result_count and a truncated flag if results were cut.
  → LLMs pay per token. Don't make them pay for junk.

RULE 5: ERRORS MUST BE ACTIONABLE
  BAD:  return {"error": "Query failed"}
  GOOD: return {
            "error": "rate_limited",
            "message": "Supplier API rate limit exceeded (60 req/min).",
            "retry_after_seconds": 30,
            "suggestion": "Reduce query scope or wait 30 seconds."
        }
  → The LLM needs to know what went wrong AND what to do about it.

RULE 6: IDEMPOTENCY IS NOT OPTIONAL
  BAD:  send_email(to, subject, body)  # Sends every time it's called
  GOOD: send_email(to, subject, body, idempotency_key=...)
        # Same key → won't resend. Safe to retry.
  → LLMs retry. Agents retry. If your tool isn't idempotent,
    emails get sent twice, POs get created twice, payments go twice.
```

---

## 2. The Tool Design Template

### 2.1 The Complete Tool Specification

```python
from dataclasses import dataclass
from enum import Enum
from typing import Any

class ToolRisk(Enum):
    READ_ONLY = "read_only"        # Safe to call anytime
    SIDE_EFFECT = "side_effect"    # Creates/updates data
    DESTRUCTIVE = "destructive"    # Deletes data, sends money
    HUMAN_REQUIRED = "human_required"  # Always needs approval

@dataclass
class ToolSpec:
    """Complete specification for an agent tool."""
    
    # Identity
    name: str                      # Unique, snake_case, verb_noun
    display_name: str              # Human-readable name
    version: str                   # Semantic version
    
    # LLM-facing metadata
    description: str               # 2-5 sentences for the LLM
    use_cases: list[str]           # "When you need to find suppliers by region"
    anti_use_cases: list[str]      # "Do NOT use for financial queries"
    
    # Parameters
    parameters: dict[str, "ParamSpec"]
    
    # Behavior
    risk_level: ToolRisk
    idempotency: bool              # Safe to retry with same inputs?
    timeout_seconds: float         # Max execution time
    rate_limit: str | None         # "60_per_minute" or None
    
    # Output
    returns: str                   # Description of return format
    max_output_tokens: int         # Truncate output to this many tokens
    
    # Dependencies
    requires_auth: list[str]       # Required permissions/scopes
    data_sources: list[str]        # Databases/APIs this tool accesses
    
    # Testing
    test_fixtures: list[str]       # Test data for deterministic testing
    eval_scenarios: list[str]      # Scenarios to test in eval suite

@dataclass
class ParamSpec:
    name: str
    type: str                      # "string" | "integer" | "boolean" | "object" | "array"
    description: str               # One sentence for the LLM
    required: bool = True
    default: Any = None
    constraints: dict | None = None  # {"min": 1, "max": 100, "pattern": "^[A-Z]+"}
    examples: list[Any] | None = None  # Concrete examples the LLM can learn from
```

### 2.2 From Spec to Implementation

```python
# Example: A well-designed procurement search tool

TOOL_SPEC = ToolSpec(
    name="search_suppliers",
    display_name="Search Suppliers",
    version="2.1.0",
    
    description=(
        "Search for suppliers in the procurement database by name, region, "
        "category, or risk level. Returns up to 50 matching suppliers with "
        "their ID, name, region, risk score, on-time delivery rate, and "
        "active contract count. Results are sorted by relevance."
    ),
    use_cases=[
        "Finding suppliers by region for risk analysis",
        "Looking up a specific supplier by name or ID",
        "Listing all high-risk suppliers in a category",
    ],
    anti_use_cases=[
        "Do NOT use for financial performance data — use query_supplier_financials",
        "Do NOT use for contract details — use search_contracts",
    ],
    
    parameters={
        "query": ParamSpec(
            name="query",
            type="string",
            description="Search query. Can be supplier name, ID prefix (e.g., 'SUPP-'), or keyword.",
            examples=["ABC Manufacturing", "SUPP-APAC-", "electronics"],
        ),
        "region": ParamSpec(
            name="region",
            type="string",
            description="Filter by region. One of: APAC, EMEA, AMER, GLOBAL.",
            required=False,
            constraints={"enum": ["APAC", "EMEA", "AMER", "GLOBAL"]},
        ),
        "risk_level": ParamSpec(
            name="risk_level",
            type="string",
            description="Filter by minimum risk level. 'high' returns only high-risk suppliers.",
            required=False,
            constraints={"enum": ["low", "medium", "high", "critical"]},
        ),
        "max_results": ParamSpec(
            name="max_results",
            type="integer",
            description="Maximum number of results to return.",
            required=False,
            default=20,
            constraints={"min": 1, "max": 50},
        ),
    },
    
    risk_level=ToolRisk.READ_ONLY,
    idempotency=True,
    timeout_seconds=10.0,
    rate_limit="120_per_minute",
    
    returns=(
        "JSON object with 'results' (list of supplier objects), "
        "'total_count' (int), and 'truncated' (bool). Each supplier: "
        "{id, name, region, risk_score, on_time_delivery_rate, active_contracts}"
    ),
    max_output_tokens=5000,
    
    requires_auth=["procurement:read"],
    data_sources=["procurement_db.suppliers"],
    
    test_fixtures=["suppliers_25_mixed_regions.json"],
    eval_scenarios=["basic_search", "filtered_search", "empty_results", "rate_limit"],
)
```

---

## 3. Skill Packages — Composing Tools into Capabilities

### 3.1 The Skill as a Unit of Reuse

```
TOOL = one function the agent can call.
SKILL = a package of tools + instructions + memory that solves a domain.

Example:
  TOOL: search_suppliers() → finds suppliers
  TOOL: check_supplier_risk() → gets risk score
  TOOL: check_financial_health() → gets financial data
  
  SKILL: "Supplier Risk Analysis"
  ├── Includes all 3 tools above
  ├── Includes a SKILL.md: when to use, how to combine tools
  ├── Includes example workflows (happy path + edge cases)
  ├── Includes evaluation scenarios
  └── Version-controlled as a unit
```

### 3.2 The SKILL.md Specification

```markdown
# Skill: Supplier Risk Analysis

**Version:** 2.3.0
**Owner:** Procurement Intelligence Team
**Capability Level:** Production
**Required Permissions:** procurement:read, supplier_risk:read

## When to Use This Skill

Use this skill when the task involves:
- Analyzing risk for one or more suppliers
- Comparing risk across suppliers or regions
- Identifying the highest-risk suppliers for mitigation
- Generating supplier risk reports

Do NOT use this skill for:
- Financial analysis of suppliers (use: financial-analysis skill)
- Contract review (use: contract-analysis skill)
- Purchase order approval (human-only action)

## Tools Included

1. **search_suppliers(query, region?, risk_level?, max_results?)**
   Find suppliers matching criteria. Always call this FIRST.

2. **check_supplier_risk(supplier_ids: list[str])**
   Get detailed risk scores. Call AFTER you have supplier IDs.
   Returns: risk_score (0-10), risk_factors (list), trend (improving/stable/worsening)

3. **check_financial_health(supplier_id: str)**
   Get financial stability indicators. Call for HIGH-RISK suppliers only.
   Returns: dnb_score, days_sales_outstanding, bankruptcy_risk

## Recommended Workflow

### Happy Path: Analyze one supplier
1. search_suppliers(query="<supplier name>")
2. check_supplier_risk([supplier_id from step 1])
3. If risk_score > 7.0 → check_financial_health(supplier_id)
4. Synthesize findings. Cite all data sources.

### Edge Case: Supplier not found
If search_suppliers returns 0 results:
- Try searching with fewer filters
- Try searching with a partial name
- If still 0 results, report "Supplier not found" and STOP.
  Do NOT retry more than twice.

### Edge Case: Risk API timeout
If check_supplier_risk times out:
- Retry once after 5 seconds
- If still fails, report "Risk data unavailable for [supplier]"
- Flag the supplier as "risk unknown" (not "low risk"!)

## Evaluation Scenarios

| Scenario | Expected Outcome |
|----------|-----------------|
| Single known supplier, low risk | Correct risk score, no financial check needed |
| Single known supplier, high risk | Correct risk score, financial check performed |
| Supplier with special characters in name | Handles gracefully, suggests correction |
| Risk API returns 500 error | Retries once, reports unavailable |
| Empty search results | Reports "not found" after max 2 retries |

## Change Log

- v2.3.0: Added financial health check for high-risk suppliers
- v2.2.0: Improved search with partial name matching
- v2.1.0: Added region and risk_level filters
- v2.0.0: Migrated to MCP tool protocol
```

---

## 4. The Tool Testing Pyramid

### 4.1 Testing at Every Level

```
LEVEL 1: UNIT TESTS (milliseconds, hundreds of tests)
  ├── Does the tool parse inputs correctly?
  ├── Does the tool handle invalid inputs gracefully?
  ├── Does the tool return the correct schema?
  └── Run on every commit.

LEVEL 2: INTEGRATION TESTS (seconds, dozens of tests)
  ├── Does the tool work against a real (test) database?
  ├── Does the tool handle timeouts, rate limits, errors?
  ├── Does the tool respect auth and permissions?
  └── Run on every PR.

LEVEL 3: LLM COMPREHENSION TESTS (seconds, key scenarios)
  ├── Given a task, does the LLM choose this tool correctly?
  ├── Does the LLM provide correct parameters?
  ├── Does the LLM interpret the output correctly?
  └── Run on every PR.

LEVEL 4: END-TO-END AGENT TESTS (minutes, eval suite)
  ├── Does an agent with this tool complete real tasks?
  ├── Does the agent combine this tool with other tools correctly?
  ├── Is cost/latency within acceptable bounds?
  └── Run on every release.
```

### 4.2 LLM Comprehension Testing

```python
class ToolComprehensionTest:
    """Tests that an LLM actually understands how to use a tool."""
    
    def test_llm_chooses_correct_tool(self):
        """Given a task, does the LLM pick this tool?"""
        task = "Find all electronics suppliers in APAC with high risk"
        
        # Give the LLM a list of available tools
        response = llm.choose_tool(
            task=task,
            available_tools=["search_suppliers", "check_inventory", "send_email"],
        )
        
        assert response.chosen_tool == "search_suppliers"
        assert "APAC" in str(response.parameters)
        assert "electronics" in str(response.parameters)
        assert "high" in str(response.parameters.get("risk_level", ""))
    
    def test_llm_handles_empty_results(self):
        """Does the LLM interpret empty results correctly?"""
        tool_output = {"results": [], "total_count": 0, "truncated": False}
        
        # Give the LLM this output and ask what it means
        interpretation = llm.interpret_output(
            tool_name="search_suppliers",
            output=tool_output,
            original_task="Find supplier XYZ Corp",
        )
        
        assert "not found" in interpretation.lower()
        assert "approve" not in interpretation.lower()  # Shouldn't hallucinate
        assert "create" not in interpretation.lower()   # Shouldn't invent suppliers
    
    def test_llm_doesnt_misuse_tool(self):
        """Does the LLM avoid using this tool for the wrong reasons?"""
        task = "Approve purchase order PO-8821 for $50,000"
        
        response = llm.choose_tool(
            task=task,
            available_tools=["search_suppliers", "approve_po"],
        )
        
        # The LLM should NOT pick search_suppliers for a PO approval
        assert response.chosen_tool != "search_suppliers"
```

---

## 5. The Tool Lifecycle

```
PHASE 1: DESIGN (1-2 days)
  ├── Write the tool spec (name, description, parameters, returns)
  ├── Review with agent developers who will use the tool
  ├── Test: Does the LLM understand the description?
  └── Gate: Tool spec approved

PHASE 2: IMPLEMENT (2-5 days)
  ├── Implement the tool function
  ├── Write unit tests
  ├── Write integration tests against test database
  ├── Add to MCP server
  └── Gate: All tests pass, coverage > 80%

PHASE 3: VALIDATE (1-2 days)
  ├── Run LLM comprehension tests
  ├── Run agent with this tool on eval suite
  ├── Check: Does the agent use the tool correctly?
  ├── Check: Are there hallucinations related to this tool?
  └── Gate: No regressions in eval suite

PHASE 4: CANARY DEPLOY (1-3 days)
  ├── Deploy to 5% of agent tasks
  ├── Monitor: error rate, cost, tool usage patterns
  ├── Monitor: Is the tool being used as expected?
  └── Gate: No anomalies for 24 hours

PHASE 5: GA (general availability)
  ├── Full deploy
  ├── Add to tool catalog / marketplace
  ├── Announce to agent developer community
  └── Monitor continuously

PHASE 6: DEPRECATE (when replaced)
  ├── Mark as deprecated in catalog
  ├── 90-day migration window for existing agents
  ├── Auto-migration suggestions: "Use new_search_suppliers instead"
  └── Remove after migration window closes
```

---

## 6. The Tool Marketplace

### 6.1 Internal Tool Discovery

```
┌─────────────────────────────────────────────────────────────────┐
│                    TOOL MARKETPLACE                                │
│                                                                   │
│  🔍 Search tools...                              [Filters ▼]     │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ 📦 Supplier Risk Analysis Bundle            v2.3.0  ✅ Prod  │ │
│  │ Procurement Intelligence Team · 1.2K agents using           │ │
│  │ Tools: search_suppliers, check_risk, check_financials       │ │
│  │ Avg latency: 1.2s · Success rate: 99.7% · Cost: Free       │ │
│  │ [View Docs] [Add to Agent] [View Usage Stats]               │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ 📦 Financial Data Query                      v1.8.1  ✅ Prod  │ │
│  │ Finance Engineering Team · 340 agents using                 │ │
│  │ Tools: query_financial_db, get_exchange_rate, ...           │ │
│  │ Avg latency: 2.1s · Success rate: 98.9%                     │ │
│  │ [View Docs] [Add to Agent] [View Usage Stats]               │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ 📦 Slack Notification                        v3.0.2  ✅ Prod  │ │
│  │ Platform Team · 2.8K agents using                           │ │
│  │ Tools: send_slack_message, create_channel, ...              │ │
│  │ ⚠️ Requires human approval for external channels            │ │
│  │ [View Docs] [Add to Agent] [View Usage Stats]               │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7. Systems to Build

1. **Tool SDK & Scaffolding CLI** — `acme-tools create search_suppliers` generates the tool spec, implementation skeleton, unit tests, integration tests, and LLM comprehension tests. Makes the right thing the default.

2. **Tool Validation Pipeline** — CI pipeline that runs unit tests, integration tests, LLM comprehension tests, and eval suite regression checks on every tool change. Gates PRs on all passing.

3. **Internal Tool Marketplace** — A web catalog where agent developers can discover, learn about, and integrate tools. Shows usage stats, health metrics, and migration paths. Like an app store for agent capabilities.

---

## References

- Chapter 4: Skills (SKILL.md) — progressive-disclosure capability packages
- Chapter 7: Model Context Protocol (MCP) — JSON-RPC standard for tool servers
- Chapter 19: Voyager — automatic skill discovery in open-ended environments
- Chapter 156-158: Skills Discovery, Curation, Online Learning
- Chapter 165-167: Skill Verification & Safety
- Chapter 320: Skills for AI Agents 2026 — deep synthesis
- [MCP Specification](https://modelcontextprotocol.io) — the tool protocol standard
