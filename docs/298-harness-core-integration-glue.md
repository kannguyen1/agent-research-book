# 298 -- `harness_core/` Integration Glue: Per-Project Adoption Patterns and Migration Recipes

**Anchor.** [`projects/harness_core/`](../projects/harness_core/) v0.0.1 + architecture in [285-harness-core-porting-plan](285-harness-core-porting-plan.md).

**One-line definition.** Concrete integration patterns showing each of the fifteen in-tree projects how to import and adopt `harness_core/` -- including a per-package adoption matrix (which projects need which sub-packages), canonical before/after migration code samples for the most common patterns (Polaris's PermissionBridge → `harness_core.foundation.permissions.PermissionBridge`, Lyra's memory → `harness_core.memory`), three import patterns (PyPI dependency, git submodule, vendored copy), a per-project bootstrap recipe, and a phased per-project rollout sequence that gets all projects onto the shared library in approximately two months of migration effort spread across the ecosystem.

---

## 1. Per-Package Adoption Matrix

Not every project needs every sub-package. The matrix shows which packages each project imports:

| Project | foundation | capability | protocols | runtime | security | operations | compliance | routines | memory | skills | ux |
|---------|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Polaris | existing | extend | adopt | LangGraph wrap | adopt | extend | per-program | daemon | reference | adopt | optional |
| Lyra | adapt | local-tier | adopt | LangGraph + OpenAI SDK | adopt | Phoenix-local | GDPR | adopt | **source** | adopt | adopt |
| Mentat-Learn | adapt | small-tier | adopt | OpenAI SDK + LangGraph | adopt | Phoenix-VPS | GDPR | adopt | adopt | adopt | adopt |
| Argus | provider | provider | AGNTCY backbone | LangGraph | provider | HA | SOC 2 | central | adopt | provider | minimal |
| Aegis-Ops | strict | runbook | ops MCPs | LangGraph | strict | recursive | SOC 2 + EU | central | adopt | ops | adopt |
| Cipher-Sec | strict | STRIDE | secure | LangGraph | max | strict | SOC 2 + 27001 | adopt | adopt | adopt | minimal |
| Atlas-Research | adopt | retrieval | adopt | LangGraph | adopt | adopt | minimal | adopt | adopt | adopt | minimal |
| Helix-Bio | strict | bio | bio MCPs | LangGraph | strict | adopt | HIPAA + FDA | adopt | adopt | adopt | minimal |
| Harmony-Voice | adopt | small | voice MCPs | OpenAI SDK | adopt | latency | GDPR | adopt | adopt | adopt | voice |
| Vertex-Eval | adopt | judge | provider | LangGraph | adopt | provider | SOC 2 | adopt | adopt | adopt | minimal |
| Gnomon | adopt | obs | provider | LangGraph | adopt | source | SOC 2 + audit | adopt | minimal | adopt | minimal |
| Orion-Code | strict | code | git/code MCPs | LangGraph + Teams | strict | adopt | SOC 2 | adopt | adopt | adopt | adopt |
| Syndicate | adopt | orchestration | multi-runtime | hybrid | MAST | MAST-aware | SOC 2 | adopt | adopt | adopt | minimal |
| Quanta-Proof | adopt | math | proof MCPs | LangGraph | adopt | adopt | minimal | adopt | adopt | adopt | minimal |
| Open-Fang | harmonize | reference | harmonize | own + A2A | reference | reference | minimal | harmonize | reference | reference | minimal |

**Key:** `existing` = already implemented, needs interface alignment. `adopt` = import directly. `provider` = must satisfy provider-grade requirements. `source` = this project is the source of the canonical implementation. `harmonize` = keep custom but expose `harness_core`-compatible interfaces. `strict` = strictest configuration of this layer. `reference` = this project's implementation is a reference for others.

---

## 2. Three Import Patterns

### Pattern 1: PyPI Dependency (Recommended for Stable v1.0+)

For projects that can take a pip dependency:

```toml
# pyproject.toml
[project]
dependencies = ["harness-core>=1.0.0"]
```

```python
from harness_core.foundation.permissions import PermissionBridge, ActionKind
from harness_core.protocols.a2a import AgentCard, A2AServer
from harness_core.routines import RoutineConfig, RoutineConfigStore
from harness_core.operations.observability import HIREmitter, HIREventKind
```

**Use when:** The project is deployed in a standard Python environment with network access to PyPI. Best for server-side projects (Argus, Aegis-Ops, Cipher-Sec, Vertex-Eval, Gnomon).

### Pattern 2: Git Submodule (During v0.x Development)

For projects that need to track `harness_core/` development closely during the v0.x phase:

```bash
git submodule add https://github.com/harness-engineering/harness-core projects/harness_core
pip install -e projects/harness_core
```

**Use when:** The project is under active co-development with `harness_core/` and needs immediate access to unreleased changes. Best during the M1-M7 migration phases.

### Pattern 3: Vendored Copy (Full Control, Local-First)

For projects that deploy without network access or need complete control over their dependency closure:

```bash
cp -r ../harness_core/src/harness_core projects/your-project/vendored/harness_core/
```

```python
# In the project's source root, add vendored path
import sys; sys.path.insert(0, str(Path(__file__).parent / "vendored"))
from harness_core.foundation.permissions import PermissionBridge
```

**Use when:** The project deploys on consumer hardware (Lyra), on a $5 VPS (Mentat-Learn), or in an air-gapped environment. Updates require re-vendoring.

**Version pinning for vendored copies:** Each vendored copy includes a `VERSION` file recording the exact git commit hash from which it was copied. The project's CI checks that the vendored version matches the expected version and fails if there is a mismatch.

---

## 3. Canonical Migration Patterns

### 3.1 Polaris: Existing PermissionBridge → `harness_core`

**Before (polaris-core):**
```python
# projects/polaris/packages/polaris-core/src/polaris_core/permissions/__init__.py
class PermissionBridge:
    def __init__(self, mode: str = "normal"): ...
    def decide(self, action) -> Decision: ...
```

**After (re-export for backwards compatibility):**
```python
# Same file — re-export from harness_core
from harness_core.foundation.permissions import (
    ActionKind,
    BrightLineCode,
    Decision,
    PermissionBridge,
    PermissionMode,
    ResearchAction,
    Verdict,
)

# Re-export with same names for backward compatibility
__all__ = [
    "ActionKind", "BrightLineCode", "Decision",
    "PermissionBridge", "PermissionMode", "ResearchAction", "Verdict",
]
```

**Migration window:** 30 days. Existing `polaris_core.permissions` imports continue to work during the window. After the window, internal code imports from `harness_core.foundation.permissions` directly.

### 3.2 Lyra: Source Memory → `harness_core.memory`

Lyra is the source for `harness_core.memory` -- the migration is a promotion, not a replacement:

**Before (lyra-core is the only consumer):**
```python
from lyra_core.memory import AutoMemory, ReasoningBank, MemoryToolset
```

**After (lyra-core re-exports from harness_core, which now owns the canonical implementation):**
```python
# projects/lyra/packages/lyra-core/src/lyra_core/memory/__init__.py
from harness_core.memory import (
    AutoMemory,
    ReasoningBank,
    MemoryToolset,
    SqliteReasoningBank,
    # ... all 13 modules
)
```

Other consumers (Mentat-Learn, Polaris, Atlas-Research) import directly from `harness_core.memory`.

### 3.3 Open-Fang: Harmonization (Keep Internal, Expose Interface)

Open-Fang has mature custom implementations of many primitives. The strategy is to expose `harness_core`-compatible interfaces while keeping internal implementations:

```python
# projects/open-fang/src/open_fang/permissions.py (kept as-is internally)
class FangPermissionSystem:  # Open-Fang's own permission system
    def check(self, action) -> bool: ...

# projects/open-fang/src/open_fang/harness_adapters.py (new file)
"""Adapters that expose Open-Fang internals through harness_core interfaces."""
from harness_core.foundation.permissions import PermissionBridge, ActionKind, Decision
from open_fang.permissions import FangPermissionSystem

class FangPermissionBridge(PermissionBridge):
    """Wraps FangPermissionSystem as a harness_core PermissionBridge."""
    def __init__(self, fang_system: FangPermissionSystem):
        self._fang = fang_system
    
    def decide(self, action) -> Decision:
        result = self._fang.check(action)
        return Decision(
            verdict=Verdict.ALLOW if result else Verdict.DENY,
            reason="fang internal check" if result else "fang internal block",
        )
```

---

## 4. Per-Project Bootstrap Recipe

Every project initializes with the same core pattern:

```python
from pathlib import Path
from harness_core.foundation.permissions import PermissionBridge, PermissionMode, BrightLineCode
from harness_core.operations.observability import HIREmitter, HIREventKind
from harness_core.protocols.a2a import AgentCard, AuthSpec, Capability, EndpointSpec
from harness_core.routines import RoutineConfigStore

def bootstrap_project(project_name: str, data_dir: Path):
    """Initialize the harness_core primitives for a project."""
    
    # 1. Permission Bridge with project-specific bright-line gates
    bridge = PermissionBridge(mode=PermissionMode.NORMAL)
    bridge.add_bright_line(BrightLineCode(
        code="PROJECT_PROD_CHANGE",
        description="modify production configuration",
        requires_approval=True,
    ))
    
    # 2. HIR emitter for observability
    emitter = HIREmitter(events_dir=data_dir / "hir")
    
    # 3. Routine config store (SQLite-backed)
    routine_store = RoutineConfigStore(data_dir / "routines.db")
    
    # 4. A2A agent card published at /.well-known/agent.json
    card = AgentCard(
        agent_id=project_name,
        version="0.1.0",
        vendor="harness-engineering",
        capabilities=[],
        endpoints=EndpointSpec(
            submit_task=f"https://{project_name}.tailnet/a2a/v1/tasks"
        ),
        auth=AuthSpec(schemes=["oauth2.1"]),
    )
    
    # 5. Sign the agent card (EdDSA)
    from harness_core.protocols.a2a.agent_card import sign_agent_card
    signed_card = sign_agent_card(card, private_key_path=data_dir / "agent_key.pem")
    
    return {
        "bridge": bridge,
        "emitter": emitter,
        "routine_store": routine_store,
        "card": signed_card,
    }
```

---

## 5. Per-Package Import Cheat Sheet

```python
# L1 — Foundation
from harness_core.foundation.permissions import (
    PermissionBridge, ActionKind, ResearchAction, Verdict, Decision,
    PermissionMode, BrightLineCode,
)

# L3 — Protocol (A2A)
from harness_core.protocols.a2a import (
    AgentCard, Capability, EndpointSpec, AuthSpec, SignatureSpec,
)
from harness_core.protocols.a2a.server import A2AServer, TaskHandle, Artifact, TaskStatus
from harness_core.protocols.a2a.client import A2AClient

# L3 — Protocol (MCP)
from harness_core.protocols.mcp.server import FastMCPServer
from harness_core.protocols.mcp.client import MCPClient

# L3 — Protocol (NATS)
from harness_core.protocols.nats_transport.jetstream import JetStreamPublisher, JetStreamConsumer

# L6 — Operations (Observability)
from harness_core.operations.observability import HIREmitter, HIREventKind, SpanContext

# L6 — Operations (SRE)
from harness_core.operations.sre.slo import SLO, SLOMonitor
from harness_core.operations.sre.runbooks import CostRunawayRunbook

# L6 — Operations (Durability)
from harness_core.operations.durability.idempotency import IdempotencyStore

# L6 — Operations (Evaluation)
from harness_core.operations.evaluation.eval_runner import EvalSuite, EvalResult

# L5 — Security
from harness_core.security.classifiers.ensemble import ClassifierEnsemble
from harness_core.security.isolation.worktree import WorktreeIsolation

# Routines
from harness_core.routines import (
    RoutineConfig, RoutineConfigStore, TriggerSpec, TriggerKind, RoutineStatus,
)
from harness_core.routines.triggers.cron import CronTrigger

# Compliance
from harness_core.compliance.eu_ai_act import EUAIActComplianceCheck, RiskTier
from harness_core.compliance.audit_trail import AuditTrail, AuditRecord
```

---

## 6. Cross-Project A2A Discovery and Invocation

```python
# Project A discovers and invokes Project B's A2A capability
from harness_core.protocols.a2a.client import A2AClient
from harness_core.protocols.a2a.agent_card import verify_agent_card

# 1. Fetch the well-known agent card
client = A2AClient(agent_endpoint="https://atlas-research.tailnet")
card = client.fetch_agent_card()  # GET /.well-known/agent.json

# 2. Verify the agent card signature (EdDSA, JWKS from OAuth metadata URL)
verify_agent_card(card, jwks_url=card.auth.oauth2_metadata_url + "/jwks.json")

# 3. Obtain an OAuth 2.1 token
token = client.obtain_token(
    client_id="polaris-research",
    client_secret="...",
    scope="a2a:task:submit",
)

# 4. Submit a task
task = client.submit_task(
    capability_id="lit-search",
    input={"topic": "scaling laws for agent trajectories", "depth": 2},
)
print(f"Task submitted: {task.task_id}")

# 5. Poll for task completion or stream results via SSE
result = client.wait_for_completion(task.task_id, timeout=300)
print(f"Task result: {result.artifacts}")
```

---

## 7. Phased Per-Project Rollout

| Wave | Projects | When | Effort per Project | Notes |
|------|----------|------|--------------------|-------|
| Wave 1 | Polaris, Lyra | M7 (months 7-8) | 2-4 weeks | Validate promotion; most existing code |
| Wave 2 | Argus | M7 (month 8) | 3-4 weeks | Provider role; needs full protocol stack |
| Wave 3 | Mentat-Learn, Atlas-Research, Vertex-Eval | M8 (month 9) | 1-2 weeks each | Standard adopters |
| Wave 4 | Aegis-Ops, Cipher-Sec, Orion-Code | M8 (month 10) | 2-3 weeks each | Strict security/ops configurations |
| Wave 5 | Helix-Bio, Harmony-Voice, Syndicate, Quanta-Proof | M8 (month 10) | 1-2 weeks each | Domain-specific configurations |
| Wave 6 | Gnomon, Open-Fang | M8 (month 11) | 2 weeks each | Provider-role and harmonization |

**Total migration duration:** ~2 months per project wave, spread over approximately 4 months total.

---

## 8. Migration Testing and Validation

Each project's migration is validated through:

1. **Import compatibility test:** Every existing import path continues to work (re-export verification).
2. **Behavioral regression test:** The project's existing test suite passes with the migrated code.
3. **Integration test:** The project can communicate with other migrated projects via A2A (cross-project interop verification).
4. **Observability test:** HIR events are emitted with the new `HIREventKind` taxonomy and appear in Gnomon.
5. **Security test:** The project's security posture (classifier deployment, isolation configuration, bright-line gates) is at least as strong post-migration.

---

**One-line takeaway.** Integration with `harness_core/` is a structured per-project migration that takes 1-4 weeks per project -- existing implementations are re-exported from `harness_core` for backward compatibility, then refactored to import directly; the per-package adoption matrix tells each project which sub-packages it needs (Polaris uses everything, Harmony-Voice skips heavy memory/skills parts, Open-Fang harmonizes rather than rebuilds); three import patterns (PyPI for stable, git submodule for v0.x co-development, vendored for local-first deployment) cover all deployment scenarios; and the phased rollout in six waves over approximately 4 months gets all fifteen projects onto the shared library while maintaining production stability throughout.
