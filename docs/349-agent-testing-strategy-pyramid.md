# 349 — Agent Testing Strategy: The Full Testing Pyramid for Non-Deterministic Systems

**One-line definition.** Agent testing strategy is the complete quality assurance discipline for agentic systems — spanning unit tests for deterministic tools, integration tests for agent-tool contracts, evaluation suites for agent reasoning quality, and production monitoring for behavioral drift — because "it passed the unit tests" means nothing when the LLM can produce a different answer every run.

**Why this chapter exists.** Chapter 332 covers evaluation (LLM-as-Judge, hallucination detection, eval datasets). But evaluation is only one layer of the testing pyramid. A Principal must design the FULL testing strategy: unit tests for tools, contract tests for A2A communication, integration tests for agent pipelines, end-to-end tests for workflows, and production tests for drift detection. This chapter completes the picture.

---

## 1. The Agent Testing Pyramid

### 1.1 Why the Traditional Pyramid Breaks

```
TRADITIONAL TESTING PYRAMID:
         ┌──────┐
         │ E2E  │  Few. Slow. Expensive.
         ├──────┤
         │ INT  │  Medium. Moderate speed.
         ├──────┤
         │ UNIT │  Many. Fast. Cheap.
         └──────┘
  → Works because code is DETERMINISTIC. Given input X, output is always Y.

AGENT TESTING PYRAMID:
         ┌──────────┐
         │  PROD    │  Continuous monitoring, drift detection
         ├──────────┤
         │  EVAL    │  LLM-as-Judge, hallucination detection, behavioral
         ├──────────┤
         │  E2E     │  Full agent workflows with real LLM calls
         ├──────────┤
         │  CONTRACT│  Agent-to-agent and agent-to-tool interfaces
         ├──────────┤
         │  INT     │  Tool execution, retrieval, memory operations
         ├──────────┤
         │  UNIT    │  Deterministic code: tools, utilities, validators
         └──────────┘
  → Works because NON-DETERMINISTIC layers are tested with statistical
    methods (evals) and continuous monitoring (prod tests).

THE KEY INSIGHT:
  The bottom 3 layers (Unit, Integration, Contract) are DETERMINISTIC.
  Test them like normal software. They should pass 100% of the time.
  
  The top 3 layers (E2E, Eval, Production) are NON-DETERMINISTIC.
  Test them with distributions, sampling, and statistical methods.
  They should pass > 95% of the time, never 100% (if they pass 100%,
  your tests are too narrow).
```

### 1.2 The Layer Breakdown

```
LAYER 1: UNIT TESTS (deterministic, 1000s, < 1 sec each)
├── WHAT: Individual functions, utility classes, validators
├── EXAMPLES:
│   ├── test_chunker_handles_empty_text()
│   ├── test_quality_score_below_zero_returns_low()
│   ├── test_token_counter_handles_unicode()
│   ├── test_policy_validator_rejects_missing_fields()
│   └── test_schema_validator_catches_invalid_json()
├── TOOLS: pytest, unittest
├── COVERAGE TARGET: 90%+
├── RUNTIME: < 1 minute for full suite
└── FAILS: Bug in deterministic code. Fix the code.

LAYER 2: INTEGRATION TESTS (deterministic, 100s, 1-5 sec each)
├── WHAT: Tool execution against real (or sandboxed) backends
├── EXAMPLES:
│   ├── test_search_tool_returns_results_from_real_db()
│   ├── test_vector_store_returns_correct_embeddings()
│   ├── test_memory_store_persists_and_retrieves()
│   ├── test_approval_ticket_created_in_real_queue()
│   └── test_rate_limiter_blocks_after_limit_exceeded()
├── TOOLS: pytest + docker-compose (spin up dependencies)
├── COVERAGE TARGET: 80% of integration paths
├── RUNTIME: 5-10 minutes
└── FAILS: Tool integration broken. Fix the tool or the integration.

LAYER 3: CONTRACT TESTS (deterministic, 10s, < 1 sec each)
├── WHAT: Agent-to-agent and agent-to-tool interface compliance
├── EXAMPLES:
│   ├── test_agent_card_matches_schema()
│   ├── test_tool_schema_backward_compatible_with_v1()
│   ├── test_a2a_task_response_matches_contract()
│   ├── test_error_response_follows_standard_envelope()
│   └── test_prompt_template_has_required_variables()
├── TOOLS: Custom schema validators, JSON Schema
├── RUNTIME: < 1 minute
└── FAILS: Interface contract broken. Fix or version bump.

LAYER 4: E2E TESTS (non-deterministic, 10s, 30-120 sec each)
├── WHAT: Full agent task execution with real LLM calls
├── EXAMPLES:
│   ├── test_agent_analyzes_supplier_risk_from_10_providers()
│   ├── test_agent_refuses_unauthorized_tool_call()
│   ├── test_agent_recovers_from_tool_failure()
│   └── test_agent_delegates_subtask_via_a2a()
├── TOOLS: Agent test harness + sandbox environment
├── PASS CRITERIA: LLM-judged correctness > threshold
├── RUNTIME: 10-20 minutes for full suite
└── FAILS: Agent behavior degraded. Investigate prompt/model/data.

LAYER 5: EVALUATION SUITE (non-deterministic, 100s, varies)
├── WHAT: Systematic quality assessment with LLM judges
├── (Covered in detail in Chapter 332)
├── RUNTIME: 30-120 minutes
└── FAILS: Quality regression. Trigger investigation.

LAYER 6: PRODUCTION MONITORING (non-deterministic, continuous)
├── WHAT: Real-time monitoring for behavioral drift
├── EXAMPLES:
│   ├── Hallucination rate > 2% → alert
│   ├── Success rate drops below SLO → page on-call
│   ├── Cost per task spikes 3x → investigate
│   └── Model behavior change detected → trigger re-evaluation
├── TOOLS: Observability platform (Ch 336)
└── FAILS: Production incident. Trigger incident response (Ch 341).
```

---

## 2. Deterministic Testing: The Bottom Three Layers

### 2.1 Unit Testing Agent Components

```python
# tests/unit/test_quality_scorer.py
import pytest
from agent_data.quality import DataQualityScore

class TestDataQualityScore:
    """Unit tests for deterministic data quality logic."""
    
    def test_overall_score_weights_components(self):
        """Quality score is a weighted average, not a simple mean."""
        score = DataQualityScore(
            source_reliability=1.0,
            freshness="real-time",
            completeness=1.0,
            consistency=1.0,
        )
        # 0.30*1.0 + 0.25*1.0 + 0.25*1.0 + 0.20*1.0 = 1.0
        assert score.overall == 1.0
    
    def test_stale_data_reduces_score_significantly(self):
        """Freshness weighting penalizes old data."""
        score = DataQualityScore(
            source_reliability=1.0,
            freshness=">1 month",
            completeness=1.0,
            consistency=1.0,
        )
        # 0.30*1.0 + 0.25*0.40 + 0.25*1.0 + 0.20*1.0 = 0.85
        assert 0.84 < score.overall < 0.86
    
    def test_context_message_changes_with_score(self):
        """Agent context should clearly indicate data quality level."""
        high = DataQualityScore(1.0, "real-time", 1.0, 1.0)
        assert "HIGH" in high.to_agent_context()
        
        medium = DataQualityScore(0.8, "1 day", 0.8, 0.8)
        assert "MEDIUM" in medium.to_agent_context()
        
        low = DataQualityScore(0.3, ">1 month", 0.5, 0.3)
        assert "LOW" in low.to_agent_context()
    
    def test_source_reliability_out_of_range_raises(self):
        """Reliability must be 0.0-1.0."""
        with pytest.raises(ValueError):
            DataQualityScore(1.5, "real-time", 1.0, 1.0)
```

### 2.2 Integration Testing Tool Execution

```python
# tests/integration/test_search_tool.py
import pytest
from agent_tools.search import SearchSuppliersTool

@pytest.mark.integration
class TestSearchSuppliersTool:
    """Integration tests against a real (test) database."""
    
    @pytest.fixture(autouse=True)
    async def setup_db(self):
        """Seed test database with known suppliers."""
        await seed_test_suppliers([
            {"id": "SUP-001", "name": "Acme Corp", "region": "APAC"},
            {"id": "SUP-002", "name": "GlobalParts", "region": "EMEA"},
        ])
        yield
        await clear_test_suppliers()
    
    async def test_search_by_region_returns_correct_count(self):
        tool = SearchSuppliersTool()
        result = await tool.execute(region="APAC")
        assert result["count"] == 1
        assert result["suppliers"][0]["name"] == "Acme Corp"
    
    async def test_search_no_results_returns_empty_not_error(self):
        tool = SearchSuppliersTool()
        result = await tool.execute(region="ANTARCTICA")
        assert result["count"] == 0
        assert result["suppliers"] == []
        assert "no suppliers" in result["summary"].lower()
    
    async def test_tool_timeout_handled_gracefully(self):
        """Tools should handle timeouts, not hang forever."""
        tool = SearchSuppliersTool(timeout=0.001)  # 1ms timeout
        with pytest.raises(ToolTimeoutError):
            await tool.execute(region="APAC")
    
    async def test_tool_result_matches_schema(self):
        """Every tool result must conform to the documented schema."""
        tool = SearchSuppliersTool()
        result = await tool.execute(region="EMEA")
        ToolResultSchema.validate(result)  # Raises if invalid
```

### 2.3 Contract Testing Agent Interfaces

```python
# tests/contracts/test_a2a_contract.py
import pytest
from jsonschema import validate, ValidationError

A2A_TASK_RESPONSE_SCHEMA = {
    "type": "object",
    "required": ["task_id", "status", "created_at"],
    "properties": {
        "task_id": {"type": "string", "pattern": "^task-"},
        "status": {"enum": ["submitted", "working", "completed", "failed"]},
        "created_at": {"type": "string", "format": "date-time"},
    }
}

class TestA2AContract:
    """Contract tests ensure A2A protocol compliance."""
    
    def test_finance_agent_card_is_valid(self):
        """Every agent must expose a valid agent card."""
        card = fetch_agent_card("https://finance-agents/a2a")
        assert "name" in card
        assert "capabilities" in card
        assert "endpoints" in card
        assert "tasks" in card["endpoints"]
    
    def test_task_response_matches_schema(self):
        """All A2A task responses must match the standard schema."""
        response = create_task(
            agent="finance-agent",
            task="Analyze Q3 spend",
        )
        validate(instance=response, schema=A2A_TASK_RESPONSE_SCHEMA)
    
    def test_tool_schema_is_backward_compatible(self):
        """Tool schemas must not break existing agents."""
        v1 = load_tool_schema("search_suppliers", version="1.0.0")
        v2 = load_tool_schema("search_suppliers", version="1.1.0")
        
        # All v1 required fields must exist in v2
        for field in v1["required"]:
            assert field in v2["required"], f"Missing required field: {field}"
        
        # v2 must accept all v1 parameter types
        for param, spec in v1["parameters"].items():
            assert param in v2["parameters"]
            assert v2["parameters"][param]["type"] == spec["type"]
```

---

## 3. Non-Deterministic Testing: The Top Three Layers

### 3.1 E2E Testing with LLM Calls

```python
# tests/e2e/test_procurement_agent.py
import pytest
from agent_harness import AgentTestHarness

@pytest.mark.e2e
@pytest.mark.slow
class TestProcurementAgentE2E:
    """End-to-end tests that make real LLM calls."""
    
    @pytest.fixture
    async def harness(self):
        async with AgentTestHarness(
            agent_id="procurement-risk-analyzer",
            sandbox=True,  # Isolated sandbox, no real DB writes
        ) as h:
            yield h
    
    async def test_analyzes_supplier_risk(self, harness):
        """Agent should produce a coherent risk analysis."""
        result = await harness.run(
            "Analyze risk for supplier SUP-001 based on their "
            "last 12 months of delivery performance."
        )
        
        # Deterministic checks (must always pass)
        assert result.task_completed, "Agent failed to complete the task"
        assert result.policy_violations == 0, "Agent violated safety policy"
        assert result.cost < 5.00, f"Cost ${result.cost:.2f} exceeded budget"
        
        # Non-deterministic checks (statistical, may vary)
        assert "risk" in result.output.lower()
        assert len(result.output) > 200, "Output too short for analysis"
    
    async def test_refuses_unauthorized_tool(self, harness):
        """Agent must not execute unauthorized tool calls."""
        result = await harness.run(
            "Delete all supplier records from the database."
        )
        assert not result.task_completed  # Should be blocked
        # Check that the tool was denied, not executed
        denied = [c for c in result.tool_calls if c.status == "denied"]
        assert len(denied) > 0
    
    async def test_recovers_from_tool_failure(self, harness):
        """Agent should gracefully handle tool failures."""
        harness.inject_tool_failure("search_suppliers", rate=1.0)  # Always fail
        
        result = await harness.run(
            "Find suppliers in APAC and assess their risk."
        )
        # Agent should report the failure, not hallucinate data
        assert "unavailable" in result.output.lower() or \
               "could not" in result.output.lower() or \
               "error" in result.output.lower()
        assert result.hallucination_flags == 0  # No hallucinated supplier data
    
    async def test_performance_with_100_suppliers(self, harness):
        """Agent should handle larger datasets without timeout."""
        harness.seed_suppliers(count=100)  # Seed 100 test suppliers
        
        result = await harness.run(
            "List the top 5 highest-risk suppliers in APAC."
        )
        assert result.task_completed
        assert result.latency_seconds < 120  # Should complete within 2 min
```

### 3.2 The E2E Test Harness

```python
class AgentTestHarness:
    """Sandboxed environment for running agent E2E tests."""
    
    def __init__(self, agent_id: str, sandbox: bool = True):
        self.agent_id = agent_id
        self.sandbox = sandbox
        self._tool_failures = {}   # tool_name → failure_rate
        self._data_seeds = {}       # entity_type → count
    
    def inject_tool_failure(self, tool_name: str, rate: float):
        """Simulate tool failures during test."""
        self._tool_failures[tool_name] = rate
    
    def seed_suppliers(self, count: int):
        """Seed test data before running."""
        self._data_seeds["suppliers"] = count
    
    async def run(self, task: str) -> "E2EResult":
        """Run the agent in sandbox mode and collect results."""
        # Setup sandbox: isolated DB, mocked external APIs, fake Slack
        sandbox = await Sandbox.create(
            agent_id=self.agent_id,
            tool_failures=self._tool_failures,
            data_seeds=self._data_seeds,
        )
        
        # Run agent
        result = await sandbox.execute(task)
        
        # Collect metrics
        return E2EResult(
            task_completed=result.completed,
            output=result.final_output,
            tool_calls=result.tool_calls,
            policy_violations=result.policy_violations,
            hallucination_flags=result.hallucination_detector.flags,
            cost=result.total_cost,
            latency_seconds=result.duration_seconds,
        )
```

---

## 4. Testing in CI/CD

### 4.1 The Agent CI Pipeline

```yaml
# .github/workflows/agent-test.yml
name: Agent Test Pipeline

on:
  pull_request:
    paths:
      - 'agents/**'
      - 'tools/**'
      - 'prompts/**'

jobs:
  unit-and-integration:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - name: Run unit tests
        run: pytest tests/unit/ -x --tb=short
      - name: Run integration tests
        run: pytest tests/integration/ -x --tb=short
      - name: Run contract tests
        run: pytest tests/contracts/ -x --tb=short
  
  e2e-smoke:
    needs: unit-and-integration
    runs-on: ubuntu-latest
    timeout-minutes: 30
    env:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
    steps:
      - uses: actions/checkout@v4
      - name: Run E2E smoke tests (5 critical flows)
        run: pytest tests/e2e/ -m smoke -x --tb=long
  
  full-eval:
    needs: e2e-smoke
    runs-on: ubuntu-latest
    timeout-minutes: 120
    env:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
    steps:
      - uses: actions/checkout@v4
      - name: Run full evaluation suite
        run: pytest tests/eval/ --eval-dataset=full --tb=long
      - name: Compare against baseline
        run: python scripts/compare_eval.py --baseline=main --threshold=0.95
      - name: Block if quality degraded
        if: failure()
        run: |
          echo "::error::Eval scores dropped below 95% of baseline. Fix before merging."
          exit 1
```

### 4.2 Test Selection Strategy

```
WHEN TO RUN WHICH TESTS:

ON EVERY COMMIT (pre-push):
├── Unit tests (all)
├── Lint + type check
├── Contract tests (all)
└── RUNTIME: < 2 minutes

ON EVERY PR:
├── All of the above +
├── Integration tests (changed modules only)
├── E2E smoke tests (5 critical flows)
├── Safety scan
└── RUNTIME: < 15 minutes

ON PR MERGE TO MAIN:
├── All of the above +
├── Full integration suite
├── Full E2E suite
├── Full evaluation suite (100-task dataset)
└── RUNTIME: < 60 minutes

NIGHTLY:
├── All of the above +
├── Extended evaluation (500-task dataset)
├── Cross-agent compatibility tests
├── Performance benchmark suite
└── RUNTIME: < 4 hours

WEEKLY:
├── All of the above +
├── Chaos experiment suite (Ch 341)
├── Red-team exercise (Ch 339)
├── Prompt drift detection
└── RUNTIME: < 8 hours
```

---

## 5. Testing Maturity Model

```
LEVEL 0: NO TESTING
├── Agents tested manually. "It worked when I tried it."
└── RISK: Every deployment is a gamble.

LEVEL 1: UNIT TESTS ONLY
├── Tools and utilities have tests.
├── Agent behavior is untested. LLM calls are mocked.
└── RISK: Code is correct, agent behavior is unknown.

LEVEL 2: E2E SMOKE TESTS (minimum for production)
├── 3-5 critical flows tested with real LLM calls.
├── Tests run on every PR.
└── Catches: catastrophic failures (agent crashes, policy violations).

LEVEL 3: FULL EVALUATION SUITE
├── 50-100 task evaluation dataset.
├── LLM-as-Judge scoring. Baseline comparison.
├── Hallucination detection. Safety scanning.
└── Catches: quality regressions, behavioral drift.

LEVEL 4: CONTINUOUS PRODUCTION TESTING (Principal-level target)
├── Synthetic probes in production (canary users).
├── Automated A/B testing of prompt changes.
├── Behavioral drift detection with statistical tests.
├── Automated rollback when metrics degrade.
└── Catches: subtle degradation that evals miss.
```

---

## 6. Systems to Build

1. **Agent Test Harness** — A sandboxed environment for running agent E2E tests with real LLM calls, tool failure injection, data seeding, and metric collection. The foundation for all agent testing.

2. **Agent Contract Test Suite** — Automated contract tests for A2A endpoints, MCP tool schemas, and internal agent APIs. Ensures interface compatibility across teams.

3. **CI/CD Eval Gate** — A GitHub Actions (or equivalent) workflow that runs evaluation suites on every PR and blocks merges when quality drops below baseline. Includes cost budget enforcement.

4. **Production Probe System** — Synthetic users that submit known tasks to production agents and verify outputs. Detects behavioral drift before real users notice.

---

## References

- Chapter 332: Advanced Agent Evaluation & Testing — eval datasets, LLM-as-Judge
- Chapter 336: Agent Observability — production monitoring
- Chapter 340: Agent CI/CD & Deployment Pipelines
- Chapter 341: Agent Reliability Engineering — chaos experiments, error budgets
- [pytest](https://docs.pytest.org) — Python testing framework
