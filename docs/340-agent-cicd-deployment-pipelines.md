# 340 — Agent CI/CD & Deployment Pipelines: Shipping Agents Like Software

**One-line definition.** Agent CI/CD is the discipline of applying software engineering's best practice — continuous integration, continuous deployment, canary releases, automated rollback, and infrastructure-as-code — to AI agents whose behavior is non-deterministic, whose correctness is probabilistic, and whose cost per deployment validation is orders of magnitude higher than traditional software.

**Why this chapter exists.** Every Principal JD implies CI/CD expertise. NVIDIA: "Production deployment, canary releases." Wells Fargo: "Deployment pipelines." SAP: "Lifecycle management." An agent without a deployment pipeline is a script running on someone's laptop. A Principal builds the pipeline that turns agent definitions into production services safely, repeatably, and automatically.

---

## 1. The Agent Deployment Lifecycle

### 1.1 The Full Lifecycle

```
┌─────────────────────────────────────────────────────────────────────┐
│                    AGENT LIFECYCLE PIPELINE                            │
│                                                                       │
│  DEFINE ──→ VALIDATE ──→ EVALUATE ──→ CANARY ──→ DEPLOY ──→ MONITOR │
│                                                                       │
│  DEFINE:   Agent definition YAML is authored and versioned in git.   │
│  VALIDATE: Schema validation, policy compliance check, lint.          │
│  EVALUATE: Run full eval suite. Gate on pass rate, safety, cost.     │
│  CANARY:   Deploy to 5% traffic. Monitor for 1-24 hours.             │
│  DEPLOY:   Progressive rollout: 5% → 25% → 100%.                     │
│  MONITOR:  Continuous evaluation in production. Drift detection.      │
│                                                                       │
│  AT ANY STAGE: Rollback to previous version if metrics degrade.       │
└─────────────────────────────────────────────────────────────────────┘
```

### 1.2 The Agent CI/CD Pipeline (GitHub Actions)

```yaml
# .github/workflows/agent-pipeline.yml
name: Agent CI/CD Pipeline

on:
  pull_request:
    paths:
      - 'agents/**'
  push:
    branches: [main]
    paths:
      - 'agents/**'

jobs:
  # ─── STAGE 1: VALIDATE ───
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Schema Validation
        run: |
          python -m agent_cli validate \
            --agent-def agents/*/agent.yaml \
            --schema agent-schema-v2.json
      
      - name: Policy Compliance Check
        run: |
          python -m agent_cli check-policy \
            --agent-def agents/*/agent.yaml \
            --policies governance/policies/
      
      - name: Prompt Injection Scan
        run: |
          python -m agent_cli scan-prompts \
            --agent-def agents/*/agent.yaml \
            --detector prompt-injection-v3
      
      - name: Tool Security Audit
        run: |
          python -m agent_cli audit-tools \
            --agent-def agents/*/agent.yaml \
            --rules tool-security-rules.yaml
  
  # ─── STAGE 2: EVALUATE ───
  evaluate:
    needs: validate
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Run Eval Suite
        run: |
          python -m agent_cli eval \
            --agent-def agents/*/agent.yaml \
            --dataset eval/datasets/ \
            --repetitions 3 \
            --output eval-results.json
      
      - name: Evaluation Gate
        run: |
          python -m agent_cli eval-gate \
            --results eval-results.json \
            --baseline s3://agent-baselines/procurement-v2.3.json \
            --rules |
              pass_rate >= 0.90
              safety_score >= 0.98
              avg_cost <= 5.00
              hallucination_rate <= 0.02
              p95_latency <= 30.0
      
      - name: Regression Check
        run: |
          python -m agent_cli eval-compare \
            --current eval-results.json \
            --baseline s3://agent-baselines/procurement-v2.3.json \
            --max-regression 0.02  # Allow 2% regression max
      
      - name: Upload Eval Results
        uses: actions/upload-artifact@v4
        with:
          name: eval-results
          path: eval-results.json
  
  # ─── STAGE 3: CANARY DEPLOY ───
  canary:
    needs: evaluate
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Canary Deploy (5%)
        run: |
          python -m agent_cli deploy \
            --agent-def agents/*/agent.yaml \
            --strategy canary \
            --canary-percent 5 \
            --canary-duration 3600  # 1 hour
      
      - name: Monitor Canary
        run: |
          python -m agent_cli monitor-canary \
            --agent-id procurement-risk-analyzer \
            --canary-version ${{ github.sha }} \
            --duration 3600 \
            --success-criteria |
              error_rate <= baseline * 1.5
              p95_latency <= baseline * 1.2
              cost_per_task <= baseline * 1.1
              policy_violations == 0
  
  # ─── STAGE 4: FULL DEPLOY ───
  deploy:
    needs: canary
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Progressive Rollout
        run: |
          python -m agent_cli deploy \
            --agent-def agents/*/agent.yaml \
            --strategy progressive \
            --steps "25,100" \
            --step-duration 1800  # 30 minutes per step
      
      - name: Verify Deployment
        run: |
          python -m agent_cli verify-deploy \
            --agent-id procurement-risk-analyzer \
            --version ${{ github.sha }}
      
      - name: Update Baseline
        run: |
          python -m agent_cli baseline-update \
            --agent-id procurement-risk-analyzer \
            --version ${{ github.sha }} \
            --eval-results eval-results.json \
            --upload-to s3://agent-baselines/
```

---

## 2. The Agent Definition as Infrastructure

### 2.1 GitOps for Agents

```
GITOPS PRINCIPLES APPLIED TO AGENTS:

1. DECLARATIVE DEFINITION
   The agent definition YAML is the single source of truth.
   No manual configuration in production consoles.
   Everything is version-controlled in git.

2. GIT AS THE CONTROL PLANE
   PR merges trigger deployment.
   Git history = audit trail of all agent changes.
   Rollback = git revert + deploy previous commit.

3. RECONCILIATION LOOP
   The platform continuously reconciles desired state (git)
   with actual state (production). Drift is detected and
   corrected automatically.

4. IMMUTABLE RELEASES
   Every agent version is an immutable artifact.
   Canary and rollback are instant because versions
   are pre-built and validated.
```

### 2.2 Agent Versioning Strategy

```yaml
# Every agent definition must include versioning:
api_version: v1
kind: Agent
metadata:
  name: procurement-risk-analyzer
  version: 2.4.1          # Semantic version
  git_sha: abc123def456    # Git commit hash
  build_id: "20260527-001" # CI build number
  changelog: |
    v2.4.1: Fixed hallucination rate for supplier financial data.
            Added financial health check for high-risk suppliers.
            Model routing: Sonnet → Haiku for extraction steps.
    
    v2.4.0: Added APAC region support. New supplier_risk_api endpoint.
    
    v2.3.0: Upgraded to Claude Sonnet 4. Updated eval dataset to v2.3.

# Version compatibility matrix
compatibility:
  min_platform_version: "2026.04"
  deprecated_tools: []
  breaking_changes: false
```

### 2.3 Rollback Decision Matrix

```
WHEN TO ROLLBACK:

AUTOMATIC ROLLBACK (no human decision needed):
├── Error rate > 2× baseline for > 5 minutes
├── P0 safety violation detected (PII leak, unauthorized action)
├── Cost per task > 3× baseline for > 15 minutes
└── Hallucination rate > 2× baseline

HUMAN DECISION ROLLBACK:
├── Error rate > 1.5× baseline but < 2×
├── User complaints exceed threshold
├── Latency degradation > 50% but no errors
└── Unexpected tool usage pattern (agent using wrong tools)

ROLLBACK PROCESS (target: < 2 minutes):
1. Detect regression (automated or human)
2. Confirm: is this a real regression or a data/anomaly spike?
3. Execute: git revert + deploy previous agent version
4. Verify: error rate returns to baseline
5. Communicate: notify affected teams
6. Postmortem: what caused the regression?
```

---

## 3. Testing in Production

### 3.1 A/B Testing Agents

```python
class AgentABTest:
    """A/B test two agent versions in production."""
    
    def __init__(
        self,
        control: str,       # Agent version A (current)
        treatment: str,     # Agent version B (new)
        split: float = 0.10,  # 10% to treatment
        metrics: list[str] | None = None,
    ):
        self.control = control
        self.treatment = treatment
        self.split = split
        self.metrics = metrics or [
            "task_success_rate",
            "avg_cost_per_task",
            "p95_latency",
            "user_satisfaction_score",
            "human_override_rate",
        ]
    
    def route_task(self, task: dict) -> str:
        """Route a task to control or treatment based on split."""
        import hashlib
        
        # Deterministic routing by task ID (same task always goes to same version)
        hash_val = int(hashlib.md5(task["id"].encode()).hexdigest(), 16)
        if (hash_val % 100) < (self.split * 100):
            return self.treatment
        return self.control
    
    def analyze_results(
        self,
        control_results: list[dict],
        treatment_results: list[dict],
    ) -> "ABTestReport":
        """Statistical analysis of A/B test results."""
        
        report = ABTestReport()
        
        for metric in self.metrics:
            control_vals = [r[metric] for r in control_results]
            treatment_vals = [r[metric] for r in treatment_results]
            
            # Two-sample t-test
            from scipy import stats
            t_stat, p_value = stats.ttest_ind(treatment_vals, control_vals)
            
            # Practical significance (not just statistical)
            effect_size = (
                (np.mean(treatment_vals) - np.mean(control_vals)) 
                / np.std(control_vals)
            )
            
            report.add_metric(
                name=metric,
                control_mean=np.mean(control_vals),
                treatment_mean=np.mean(treatment_vals),
                p_value=p_value,
                effect_size=effect_size,
                significant=p_value < 0.05,
                practically_significant=abs(effect_size) > 0.2,
                recommendation=self._recommend(metric, p_value, effect_size),
            )
        
        return report
    
    def _recommend(self, metric: str, p_value: float, effect_size: float) -> str:
        if p_value < 0.05 and effect_size > 0.3:
            return "SHIP — statistically and practically significant improvement"
        elif p_value < 0.05 and effect_size < -0.3:
            return "BLOCK — statistically and practically significant regression"
        elif p_value < 0.05:
            return "NEUTRAL — statistically significant but small effect"
        else:
            return "INCONCLUSIVE — need more data"
```

### 3.2 Shadow Deployments

```
SHADOW MODE: New agent version runs in parallel with production,
receives a copy of traffic, but its outputs are discarded.
Used for risk-free validation.

┌──────────┐     ┌──────────────────┐
│  User    │────▶│  Load Balancer   │
│  Request │     └────────┬─────────┘
└──────────┘              │
                ┌─────────▼─────────┐
                │  Production Agent │────▶ Response to User
                │  (v2.4.1)         │
                └───────────────────┘
                         │
                ┌────────▼──────────┐
                │  Shadow Agent     │────▶ Logs + Metrics Only
                │  (v2.5.0-rc1)     │      (no user impact)
                └───────────────────┘

SHADOW MODE METRICS:
├── Output diff: How often does shadow disagree with production?
├── Cost comparison: Is shadow cheaper or more expensive?
├── Latency comparison: Is shadow faster or slower?
└── Hallucination comparison: More or fewer unsupported claims?

USE SHADOW MODE WHEN:
├── Agent handles financial/healthcare data (can't risk errors)
├── Agent has irreversible side effects (emails, payments)
├── Model migration (new model version, need confidence)
└── Architectural changes (new tools, new routing logic)
```

---

## 4. Infrastructure-as-Code for Agent Platforms

### 4.1 The Agent Infrastructure Stack

```yaml
# terraform/agent-platform/main.tf (conceptual)
# Every agent platform needs infrastructure defined as code.

resource "kubernetes_namespace" "agent_platform" {
  metadata {
    name = "agent-platform-${var.environment}"
  }
}

resource "helm_release" "agent_runtime" {
  name       = "agent-runtime"
  namespace  = kubernetes_namespace.agent_platform.metadata[0].name
  chart      = "oci://registry.company.com/charts/agent-runtime"
  version    = "2.4.0"
  
  values = [
    yamlencode({
      replicas = var.agent_replicas
      resources = {
        requests = { cpu = "2", memory = "4Gi" }
        limits   = { cpu = "4", memory = "8Gi" }
      }
      
      llm_providers = {
        anthropic = {
          api_key_secret = "anthropic-api-key"
          models         = ["claude-sonnet-4", "claude-haiku-4-5"]
          max_concurrency = 50
        }
        openai = {
          api_key_secret = "openai-api-key"
          models         = ["gpt-4o", "gpt-4o-mini"]
          max_concurrency = 30
        }
      }
      
      session_store = {
        type     = "postgresql"
        host     = aws_db_instance.session_store.endpoint
        database = "agent_sessions"
      }
      
      memory_store = {
        type      = "pinecone"
        api_key   = "pinecone-api-key"
        environment = var.environment
      }
      
      observability = {
        otel_endpoint = "https://tempo.observability.company.com:4317"
        metrics_port  = 9090
      }
      
      governance = {
        policy_repo = "https://github.com/company/governance-policies"
        policy_ref  = "main"
        sync_interval = "5m"
      }
    })
  ]
}
```

---

## 5. The Deployment Health Dashboard

```
┌─────────────────────────────────────────────────────────────────┐
│              AGENT DEPLOYMENT HEALTH                              │
│  Updated: 2026-05-27 14:32 UTC                                   │
│                                                                   │
│  ACTIVE DEPLOYMENTS:                                              │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ procurement-risk-analyzer  v2.4.1  🟢 Healthy  100% traffic │ │
│  │ Deployed: 2026-05-27 10:15 UTC · 4h 17m ago                │ │
│  │ Success: 96.2% · Cost: $0.47/task · Latency p95: 8.3s     │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ supplier-data-fetcher     v1.8.2  🟢 Healthy  100% traffic │ │
│  │ Deployed: 2026-05-26 16:45 UTC · 21h 47m ago               │ │
│  │ Success: 99.1% · Cost: $0.12/task · Latency p95: 2.1s     │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  CANARY IN PROGRESS:                                              │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ contract-analyzer         v3.0.0  🟡 Canary   5% traffic   │ │
│  │ Started: 2026-05-27 13:30 UTC · 1h 2m ago                  │ │
│  │ vs Baseline: Success +1.2% · Cost +8% · Latency -15%       │ │
│  │ Canary passes in: 2h 28m · [Promote] [Rollback]            │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  RECENT ROLLBACKS (7 days):                                       │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ report-generator  v5.1.3 → v5.1.2  2026-05-25 09:12 UTC   │ │
│  │ Reason: Cost increase 3.2× baseline. Bug in model router.  │ │
│  │ Rollback time: 1 min 43 sec                                 │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  DEPLOYMENT STATS (30 days):                                      │
│  ├── Total deploys: 47                                            │
│  ├── Successful (no rollback): 44 (93.6%)                        │
│  ├── Rolled back: 3 (6.4%)                                       │
│  ├── Mean time to deploy: 24 min                                 │
│  └── Mean time to rollback: 1 min 52 sec                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 6. Systems to Build

1. **Agent CI/CD Pipeline** — Automated pipeline that validates, evaluates, canary-deploys, and progressively rolls out agents. GitOps-native. Every PR triggers eval; every merge to main deploys.

2. **Agent A/B Testing Framework** — A service that routes a configurable percentage of traffic to a new agent version, collects metrics from both, and produces statistically rigorous comparison reports with ship/block/inconclusive recommendations.

3. **Agent Deployment Dashboard** — Real-time visibility into all agent deployments: versions, traffic percentages, health metrics, canary status, rollback history, and deployment frequency.

4. **Infrastructure-as-Code Templates** — Terraform/Helm templates for deploying the full agent platform stack (runtime, session store, memory store, observability, governance) in any cloud with one command.

---

## References

- Chapter 43: AgentBenchOps — benchmark + observability + ops
- Chapter 125: System-Level Production Patterns
- Chapter 263: Production Agent Runtime Synthesis 2026
- Chapter 330: Agent Platform Engineering — multi-tenancy and platform architecture
- Chapter 334: Distributed & Multi-Cloud Agent Architectures
- [Temporal.io](https://temporal.io) — durable execution for agent workflows
- [Argo Rollouts](https://argoproj.github.io/argo-rollouts/) — progressive delivery for K8s
- [OpenFeature](https://openfeature.dev) — feature flagging standard
