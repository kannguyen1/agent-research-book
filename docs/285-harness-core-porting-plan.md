# 285 -- `harness_core/`: Architecture of the Shared Agent Infrastructure Library

**Anchors.** All seven layers across [225](225-agent-era-scaling-synthesis.md), [258](258-agent-protocol-stack-synthesis-2026.md), [263](263-production-agent-runtime-synthesis-2026.md), [268](268-agent-operations-synthesis-2026.md), [273](273-agent-security-synthesis-2026.md). Per-project plans: [279](279-polaris-seven-layer-stack-apply-plan.md), [280](280-lyra-seven-layer-stack-apply-plan.md), [281](281-mentat-learn-seven-layer-stack-apply-plan.md), [282](282-argus-seven-layer-stack-apply-plan.md), [283](283-aegis-ops-seven-layer-stack-apply-plan.md), [284](284-cipher-sec-seven-layer-stack-apply-plan.md). Existing canonical implementations: polaris-core (Permission Bridge, Hooks, Daemon, Bright-Line Gates, Cost Router, HIR Observability, MCP Adapter, Subagent + Worktree), lyra-core (13-module memory stack: auto_memory, auto_capture, consolidator, contradictions, decay, distillers, fusion, memory_tools, procedural, progressive, reasoning_bank, reasoning_bank_store, redactor), lyra-mcp, lyra-skills.

**One-line definition.** `harness_core/` is the **shared Python library** that consolidates the lessons of 65+ deep-dive design documents into a single importable package -- eleven sub-packages (`foundation/`, `capability/`, `protocols/`, `runtime/`, `security/`, `operations/`, `compliance/`, `routines/`, `memory/`, `skills/`, `ux/`) promoted from canonical implementations in polaris-core and lyra-core, built as a standard Python package (pyproject.toml, semver, PyPI distribution), and adopted by all 15 in-tree projects as their shared infrastructure layer. Without `harness_core/`, each project independently implements the same primitives -- 15 Permission Bridges, 15 HIR emitters, 15 A2A servers, 15 memory stacks, 15 cost routers -- a waste of engineering effort that the shared library eliminates.

---

## 1. The Case for Consolidation

By May 2026, fifteen projects in the in-tree ecosystem all need the same primitives:

| Primitive | Projects that need it |
|-----------|----------------------|
| Permission Bridge | All 15 |
| HIR Observability | All 15 |
| Bright-Line Gates | All 15 |
| Daemon + Scheduler | Polaris, Lyra, Mentat-Learn, Argus, Aegis-Ops, Gnomon, Vertex-Eval |
| Cost Router | Polaris, Mentat-Learn, Orion-Code, Harmony-Voice |
| MCP Client/Server | All 15 |
| A2A Client/Server | All 15 |
| Memory Stack (3-tier) | Polaris, Lyra, Mentat-Learn, Atlas-Research, Open-Fang |
| Skill Engine | Polaris, Mentat-Learn, Argus, Orion-Code, Atlas-Research |
| Routine Engine | Polaris, Lyra, Mentat-Learn, Atlas-Research, Vertex-Eval |
| Eval Framework | All 15 |
| SLO Framework | All 15 |
| Compliance Checks | Aegis-Ops, Cipher-Sec, Argus, Helix-Bio, Vertex-Eval |
| Security Classifiers | All 15 that read external content |
| Isolation Primitives | All 15 that execute code or touch production |

The canonical implementations already exist in polaris-core and lyra-core. The strategic move is **promotion**: lift the implementation, generalize the interfaces, add tests and documentation, and redistribute as a shared library. The alternative -- each project implementing its own -- produces 15 divergent implementations, 15 different bug surfaces, 15 different security postures, and a maintenance burden that scales with the number of projects.

### 1.1 What Gets Promoted vs. What Gets Built New

| Sub-package | Source | Strategy |
|-------------|--------|----------|
| `foundation/` (permissions, hooks, bright_lines, daemon, cost_router) | polaris-core | Promote + generalize + document |
| `memory/` (13 modules) | lyra-core | Promote + generalize + document |
| `skills/` (skill_md, skill_engine, skill_auto_creator) | lyra-skills + polaris-core skill-engine | Merge + promote |
| `operations/observability/` (hir_events, otel, trace_propagation) | polaris-core observability | Promote + add OTel compatibility |
| `protocols/mcp/` (server, client, registry) | polaris-core mcp_adapter | Refactor to match MCP spec update + promote |
| `protocols/a2a/` (server, client, agent_card, task) | New | Build from A2A spec, informed by polaris patterns |
| `protocols/agntcy/` (oasf, acp, registry) | New | Build from AGNTCY spec |
| `protocols/nats_transport/` (leaf, jetstream) | New | Build from NATS docs |
| `runtime/*_adapter.py` (langgraph, agents_sdk, autogen, adk, crewai) | New | Thin wrappers around each runtime's API |
| `security/` (classifiers, spotlight, isolation, supply_chain) | New | Build from [273](273-agent-security-synthesis-2026.md) patterns |
| `operations/evaluation/` (eval_runner, llm_judge, benchmarks) | New | Build from [265](265-agent-evaluation-2026.md) patterns |
| `operations/durability/` (checkpointer, idempotency, saga) | New | Build from [266](266-agent-durability-and-idempotency.md) patterns |
| `operations/sre/` (slo, runbooks, rollback, postmortem) | New | Build from [267](267-agent-sre.md) patterns |
| `compliance/` (eu_ai_act, soc2, gdpr, hipaa, audit_trail) | New | Build from [272](272-agent-compliance-and-audit.md) patterns |
| `routines/` (config_store, triggers, executor) | New | Build from [252](252-routines-pattern-for-self-hosted-agents.md) patterns |
| `ux/` (plan_mode, streaming, permission_review, team_panel) | New | Build from [277](277-agent-ux-patterns-2026.md) patterns |
| `capability/` (ttc_router, trajectory, verifier) | New | Build from [225](225-agent-era-scaling-synthesis.md) patterns |

### 1.2 Promotion Methodology

For each module being promoted from an existing project (polaris-core or lyra-core):

1. **Extract:** Copy the module's source into `harness_core/src/harness_core/<subpackage>/`.
2. **Generalize:** Remove project-specific assumptions. Replace `polaris_core` references with `harness_core` references. Extract project-specific configuration into constructor parameters or configuration objects.
3. **Interface freeze:** Define the public API (functions, classes, type hints) and document it. Mark internal implementation details with underscore prefixes.
4. **Test:** Port existing tests. Add tests for the generalized interface. Achieve > 90% line coverage.
5. **Document:** Module-level docstring, class-level docstrings, function-level docstrings. Add an example in the docstring showing the most common use case.
6. **Benchmark:** For performance-sensitive modules (memory stack, cost router, HIR emitter), establish baseline benchmarks and include them in CI.

---

## 2. Skeleton Tree and Package Architecture

```
harness_core/
├── pyproject.toml                    # build config, dependencies, metadata
├── README.md                         # quickstart, architecture overview, contributing
├── CHANGELOG.md                      # per-version changes
├── LICENSE                           # Apache-2.0
├── src/harness_core/
│   ├── __init__.py                   # version, top-level re-exports
│   ├── foundation/                   # L1
│   │   ├── __init__.py
│   │   ├── permissions.py            # PermissionBridge, ActionKind, ResearchAction
│   │   ├── hooks.py                  # PreToolUseHook, PostToolUseHook, HookChain
│   │   ├── bright_lines.py           # BrightLineGate, BrightLineCode, BrightLineVerdict
│   │   ├── daemon.py                 # Daemon, IdlePolicy, Heartbeat, BacklogManager
│   │   └── cost_router.py            # CostRouter, ModelTier, BudgetGate, DifficultyClassifier
│   ├── capability/                   # L2
│   │   ├── __init__.py
│   │   ├── ttc_router.py             # TestTimeComputeRouter, DifficultyBucket, RoutingDecision
│   │   ├── trajectory.py             # TrajectoryBudget, PlateauDetector, TrajectoryMonitor
│   │   └── verifier.py               # CrossChannelVerifier, Verdict, VerdictAggregator, PRMInterface
│   ├── protocols/                    # L3
│   │   ├── __init__.py
│   │   ├── mcp/
│   │   │   ├── __init__.py
│   │   │   ├── server.py             # FastMCP server (Streamable HTTP)
│   │   │   ├── client.py             # MCP client with OAuth 2.1
│   │   │   └── registry.py           # MCP server discovery and health checking
│   │   ├── a2a/
│   │   │   ├── __init__.py
│   │   │   ├── server.py             # A2A server (FastAPI-based, Signed Agent Cards)
│   │   │   ├── client.py             # A2A client with OAuth 2.1 + signature verification
│   │   │   ├── agent_card.py         # AgentCard model, sign, verify (EdDSA)
│   │   │   └── task.py               # Task, Message, Artifact lifecycle models
│   │   ├── agntcy/
│   │   │   ├── __init__.py
│   │   │   ├── oasf.py               # OASF schema models and validation
│   │   │   ├── acp.py                # ACP REST client and server stubs
│   │   │   └── registry.py           # AGNTCY discovery layer client
│   │   ├── nats_transport/
│   │   │   ├── __init__.py
│   │   │   ├── leaf.py               # NATS leaf node configuration and helpers
│   │   │   └── jetstream.py          # JetStream durable stream publisher/subscriber
│   │   └── tailscale.py              # Tailscale ACL helpers, device management
│   ├── runtime/                      # L4 -- thin adapters
│   │   ├── __init__.py
│   │   ├── langgraph_adapter.py      # HarnessLangGraph: wraps StateGraph with harness primitives
│   │   ├── agents_sdk_adapter.py     # HarnessAgentsSDK: wraps OpenAI Agents SDK with guards
│   │   ├── autogen_adapter.py        # HarnessAutoGen: wraps AutoGen v0.4 with structured channels
│   │   ├── adk_adapter.py            # HarnessADK: wraps Google ADK with A2A integration
│   │   ├── crewai_adapter.py         # HarnessCrewAI: wraps CrewAI with harness patterns
│   │   └── claude_code_teams.py      # HarnessAgentTeams: Anthropic Agent Teams wrapper
│   ├── security/                     # L5
│   │   ├── __init__.py
│   │   ├── classifiers/
│   │   │   ├── __init__.py
│   │   │   ├── prompt_shield.py      # Microsoft Prompt Shield client
│   │   │   ├── constitutional.py     # Anthropic Constitutional Classifier client
│   │   │   └── ensemble.py           # Multi-classifier voting with configurable threshold
│   │   ├── instruction_hierarchy.py  # System prompt structure helpers + hierarchy enforcement
│   │   ├── spotlight.py              # Spotlight prompting: wrap untrusted content
│   │   ├── isolation/
│   │   │   ├── __init__.py
│   │   │   ├── worktree.py           # Git worktree per agent run (promoted from polaris-core)
│   │   │   ├── container.py          # Docker/Podman container runner
│   │   │   ├── microvm.py            # Firecracker / gVisor micro-VM runner
│   │   │   └── network_policy.py     # Egress allowlist with policy-as-code
│   │   ├── supply_chain/
│   │   │   ├── __init__.py
│   │   │   ├── sbom.py               # SBOM generation and audit (CycloneDX/SPDX)
│   │   │   ├── signing.py            # Cosign / Sigstore wrappers for artifact signing
│   │   │   ├── trust_tier.py         # Trust tier model + enforcement logic
│   │   │   └── revocation.py         # Revocation feed subscriber + auto-rollback
│   │   └── memory_redactor.py        # PII and credential redaction (promoted from lyra-core)
│   ├── operations/                   # L6
│   │   ├── __init__.py
│   │   ├── observability/
│   │   │   ├── __init__.py
│   │   │   ├── otel.py               # OTel SDK setup helper
│   │   │   ├── hir_events.py         # HIR event taxonomy + typed event emitter
│   │   │   └── trace_propagation.py  # traceparent generation and propagation
│   │   ├── evaluation/
│   │   │   ├── __init__.py
│   │   │   ├── eval_runner.py        # Eval suite framework (load, run, report)
│   │   │   ├── llm_judge.py          # LLM-as-judge with calibration and debiasing
│   │   │   ├── benchmarks.py         # GAIA, OSWorld, SWE-bench, AgentBench wrappers
│   │   │   └── statistical.py        # Sample sizing, confidence intervals, significance tests
│   │   ├── durability/
│   │   │   ├── __init__.py
│   │   │   ├── checkpointer.py       # Postgres/SQLite checkpoint helpers for LangGraph
│   │   │   ├── temporal_adapter.py   # Temporal workflow adapter
│   │   │   ├── idempotency.py        # Idempotency key generation + dedup store
│   │   │   └── saga.py               # Saga orchestration + outbox pattern
│   │   └── sre/
│   │       ├── __init__.py
│   │       ├── slo.py                # SLO/SLI definitions, breach detection, error budgets
│   │       ├── runbooks.py           # Runbook base class + execution framework
│   │       ├── rollback.py           # Four-axis rollback (model, prompt, skill, runtime)
│   │       └── postmortem.py         # MAST-classified postmortem template + generator
│   ├── compliance/                   # L7
│   │   ├── __init__.py
│   │   ├── eu_ai_act.py              # Risk tier classification, obligation mapping
│   │   ├── soc2.py                   # SOC 2 controls mapping + evidence collection
│   │   ├── gdpr.py                   # Right-to-erasure cascade, data processing records
│   │   ├── hipaa.py                  # PHI handling, BAA template, audit requirements
│   │   └── audit_trail.py            # Tamper-evident log (S3 Object Lock / Sigstore)
│   ├── routines/                     # Invocation surface
│   │   ├── __init__.py
│   │   ├── config_store.py           # Routine config CRUD (SQLite-backed)
│   │   ├── triggers/
│   │   │   ├── __init__.py
│   │   │   ├── cron.py               # Cron trigger engine (APScheduler or daemon-driven)
│   │   │   ├── api.py                # HTTPS POST /routines/{id}/fire handler
│   │   │   └── webhook.py            # GitHub/Slack/generic webhook handlers
│   │   └── executor.py               # Isolated execution per routine fire
│   ├── memory/                       # Promoted from lyra-core
│   │   ├── __init__.py
│   │   ├── auto_memory.py
│   │   ├── auto_capture.py
│   │   ├── consolidator.py
│   │   ├── contradictions.py
│   │   ├── decay.py
│   │   ├── distillers.py
│   │   ├── fusion.py
│   │   ├── memory_tools.py
│   │   ├── procedural.py
│   │   ├── progressive.py
│   │   ├── reasoning_bank.py
│   │   ├── reasoning_bank_store.py
│   │   └── redactor.py
│   ├── skills/                       # SKILL.md primitives
│   │   ├── __init__.py
│   │   ├── skill_md.py               # Parse, serialize, sign, verify SKILL.md
│   │   ├── skill_engine.py           # Load, execute, and manage skills
│   │   ├── skill_auto_creator.py     # Pattern extraction → SKILL.md draft
│   │   ├── marketplace_client.py     # Smithery / subagents.cc / LobeHub clients
│   │   └── vendored/                 # Vendored fallback critical skills
│   │       └── (bundled .md files)
│   └── ux/                           # User-facing patterns
│       ├── __init__.py
│       ├── plan_mode.py              # Plan emit → review → execute pattern
│       ├── streaming.py              # Stage-delineated streaming helpers
│       ├── permission_review.py      # Three-tier review UI helpers
│       └── team_panel.py             # Multi-agent team status panel
└── tests/
    ├── conftest.py
    ├── foundation/
    ├── capability/
    ├── protocols/
    ├── runtime/
    ├── security/
    ├── operations/
    ├── compliance/
    ├── routines/
    ├── memory/
    ├── skills/
    └── ux/
```

---

## 3. Core API Signatures

### 3.1 Permission Bridge (foundation/permissions.py)

```python
from enum import Enum
from dataclasses import dataclass, field
from typing import Callable, Optional

class ActionKind(str, Enum):
    READ_FILE = "read_file"
    WRITE_FILE = "write_file"
    EXEC_CODE = "exec_code"
    SHELL_CMD = "shell_cmd"
    WEB_FETCH = "web_fetch"
    A2A_SUBMIT = "a2a_submit"
    A2A_RECEIVE = "a2a_receive"
    ROUTINE_FIRE = "routine_fire"
    DAEMON_START = "daemon_start"
    TEAM_SPAWN = "team_spawn"
    MEMORY_PROMOTE = "memory_promote"
    SKILL_INSTALL = "skill_install"
    BRIGHT_LINE = "bright_line"

class Verdict(Enum):
    ALLOW = "allow"
    ALLOW_WITH_HOOK = "allow_with_hook"
    ESCALATE = "escalate"
    DENY = "deny"

@dataclass
class Decision:
    verdict: Verdict
    reason: str
    requires_approval: bool = False
    approval_message: str | None = None

@dataclass
class ResearchAction:
    kind: ActionKind
    summary: str
    target: str | None = None
    metadata: dict = field(default_factory=dict)
    idempotency_key: str | None = None

class PermissionBridge:
    def __init__(self, mode: str = "normal", bright_lines: list[BrightLineCode] | None = None): ...
    def decide(self, action: ResearchAction) -> Decision: ...
    def register_hook(self, before: Callable | None = None, after: Callable | None = None): ...
    def add_bright_line(self, code: BrightLineCode): ...
```

### 3.2 HIR Emitter (operations/observability/hir_events.py)

```python
class HIREventKind(str, Enum):
    AGENT_LOOP_START = "AgentLoop.start"
    AGENT_LOOP_STEP = "AgentLoop.step"
    AGENT_LOOP_END = "AgentLoop.end"
    TOOL_CALL = "Tool.call"
    TOOL_RESULT = "Tool.result"
    LLM_CALL = "LLM.call"
    VERIFIER_VERDICT = "Verifier.verdict"
    PERMISSION_DECISION = "Permission.decision"
    BRIGHT_LINE_ESCALATION = "BrightLine.escalation"
    MEMORY_WRITE = "Memory.write"
    MEMORY_READ = "Memory.read"
    SKILL_INVOKE = "Skill.invoke"
    ROUTINE_FIRE_START = "Routine.fire_start"
    ROUTINE_FIRE_END = "Routine.fire_end"
    TEAM_SPAWN = "Team.spawn"
    TEAM_MESSAGE = "Team.message"
    COST_ATTRIBUTION = "Cost.attribution"

class HIREmitter:
    def __init__(self, events_dir: Path | None = None, otel_exporter=None): ...
    def emit(self, kind: HIREventKind, payload: dict, traceparent: str | None = None) -> None: ...
    def child_emitter(self, traceparent: str) -> "HIREmitter": ...
    def flush(self) -> None: ...
```

### 3.3 A2A Server (protocols/a2a/server.py)

```python
class A2AServer:
    def __init__(self, agent_card: AgentCard, signer: Signer, oauth_provider: OAuthProvider | None = None): ...
    def expose_capability(self, capability_id: str, handler: Callable[[Task], Task]) -> None: ...
    def app(self) -> FastAPI: ...
    def well_known_json(self) -> dict: ...
```

### 3.4 Routine Engine (routines/executor.py)

```python
@dataclass
class RoutineConfig:
    routine_id: str
    owner_user_id: str
    name: str
    prompt: str
    workspace: WorkspaceSpec
    connectors: list[ConnectorSpec]
    triggers: list[TriggerSpec]
    bearer_token_hash: bytes
    permission_mode: str
    cost_cap_per_run: int

class RoutineExecutor:
    def __init__(self, store: RoutineConfigStore, bridge: PermissionBridge, emitter: HIREmitter): ...
    async def fire(self, routine: RoutineConfig, trigger_kind: str, payload: dict) -> str: ...
    async def fire_by_id(self, routine_id: str, trigger_kind: str, payload: dict) -> str: ...
    async def status(self, session_id: str) -> RoutineStatus: ...
```

---

## 4. Migration Strategy

### 4.1 Phased Migration (8 phases, ~12 months)

| Phase | Duration | Scope |
|-------|----------|-------|
| **M1** | 30 days | Bootstrap: repo, pyproject.toml, CI/CD, documentation site, package skeleton |
| **M2** | 45 days | Promote `foundation/` from polaris-core + `memory/` from lyra-core |
| **M3** | 45 days | Build `protocols/` (MCP refactor, A2A, AGNTCY, NATS transport) |
| **M4** | 45 days | Build `security/` (classifiers, isolation, supply-chain) |
| **M5** | 45 days | Build `operations/` (observability, eval, durability, SRE) |
| **M6** | 45 days | Build `routines/`, `compliance/`, `ux/`, `runtime/` adapters, `capability/` |
| **M7** | 60 days | Adopter migration: Polaris first, Lyra second, Argus third, then parallel |
| **M8** | 30 days | Documentation polish, external publish, public PyPI release (v1.0.0) |

### 4.2 Per-Project Migration Pattern

For each adopter project, the migration follows the same pattern:

1. **Re-export phase (Week 1-2):** Add `harness_core` as a dependency. Replace the project's own implementation with a re-export from `harness_core`. Existing imports continue to work; new code imports from `harness_core` directly.
   ```python
   # Before: projects/polaris/packages/polaris-core/src/polaris_core/permissions/__init__.py
   class PermissionBridge: ...
   
   # After: same file, re-export
   from harness_core.foundation.permissions import (
       ActionKind, Decision, PermissionBridge, ResearchAction, Verdict,
   )
   __all__ = ["ActionKind", "Decision", "PermissionBridge", "ResearchAction", "Verdict"]
   ```

2. **Refactor phase (Week 2-3):** Update internal usage to import from `harness_core` directly. Remove the project's old implementation. Add project-specific configuration (permission contexts, bright-line gates, domain-specific hooks).

3. **Test phase (Week 3-4):** Run the project's full test suite against the migrated code. Verify that all existing behavior is preserved. Run the `harness_core` test suite as part of the project's CI.

### 4.3 Backwards Compatibility Guarantees

- **Semver:** `harness_core` follows semantic versioning. 0.x during M1-M7 (breaking changes allowed with deprecation warnings). 1.0 at first stable cross-project deployment (no breaking changes without major version bump).
- **Deprecation policy:** Deprecated APIs are marked with `warnings.warn(DeprecationWarning)` for two minor versions before removal. Migration guides are published in the changelog.
- **Vendored fallback:** Projects that cannot take a dependency on `harness_core` (e.g., Lyra's local-first deployment) can vendor the library as a copy. The vendored copy is a snapshot; updates require re-vendoring.

---

## 5. Testing Strategy

### 5.1 Test Coverage Requirements

- Minimum 90% line coverage across the entire package.
- 100% coverage on security-critical modules (`foundation/permissions.py`, `foundation/bright_lines.py`, `security/classifiers/`, `security/isolation/`).
- Integration tests for protocol modules: spin up real MCP servers, A2A endpoints, and NATS instances in test fixtures.
- Performance benchmarks for `memory/` (fusion, distillers, reasoning_bank) with regression thresholds in CI.

### 5.2 CI/CD Pipeline

```
PR opened → lint (ruff, mypy) → unit tests (pytest, 90% coverage gate) → integration tests
         → security scan (bandit, safety) → benchmark regression check → coverage report
         → review required for security/ and compliance/ modules
```

### 5.3 Documentation Requirements

- Every public class and function has a docstring with: description, parameters, return value, and a usage example.
- Every sub-package has a README with: purpose, architecture overview, API reference, and a getting-started example.
- The top-level README has: quickstart (5-minute install + first Permission Bridge), architecture overview (diagram of sub-packages and their relationships), and links to detailed guides.

---

**One-line takeaway.** `harness_core/` is the shared Python library that makes the entire in-tree ecosystem internally consistent -- it consolidates 65+ chapters of design corpus into eleven sub-packages (foundation + capability + protocols + runtime + security + operations + compliance + routines + memory + skills + ux), promoted from canonical implementations in polaris-core and lyra-core, built as a standard Python package with semver, 90%+ test coverage, and a phased 8-stage migration plan that gets all 15 projects onto the shared library in ~12 months -- turning the theory of the seven-layer agent stack into importable, tested, documented Python code that every project can consume as a dependency.
