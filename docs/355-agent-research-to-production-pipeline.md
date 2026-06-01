# 355 — Agent Research-to-Production Pipeline: From Paper to Platform

**One-line definition.** The research-to-production pipeline is the systematic process for identifying, evaluating, and productionizing new agent techniques — because the field moves at breakneck speed and a Principal must ensure their platform absorbs valuable innovations while rejecting hype that would destabilize production systems.

**Why this chapter exists.** In 2025-2026, the agent research community produces dozens of meaningful papers per month. Some (like model routing advances) save 40% on costs. Others (like speculative multi-agent topologies) look promising but collapse under production load. The Principal's job is to build the filter, evaluation, and adoption machinery that lets the organization absorb the good while rejecting the bad — at scale.

---

## 1. The Research Intake Pipeline

### 1.1 The Pipeline Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│               RESEARCH-TO-PRODUCTION PIPELINE                          │
│                                                                       │
│  STAGE 0: INTAKE (continuous)                                        │
│  ├── Paper feeds (arXiv, OpenReview, Twitter/X, RSS)                  │
│  ├── GitHub trending (agent repos)                                    │
│  ├── Conference proceedings (NeurIPS, ICML, AAAI, ICLR)               │
│  ├── Industry blogs (Anthropic, OpenAI, Google DeepMind, Meta)        │
│  └── Internal signals (support tickets, feature requests, pain)       │
│       ↓                                                               │
│  STAGE 1: TRIAGE (weekly)                                             │
│  ├── Initial relevance scoring (LLM-assisted)                        │
│  ├── Categorization: Architecture | Memory | Safety | Eval | Cost     │
│  ├── Impact estimation: "If this works, what changes?"                │
│  └── Output: "Watch list" (30-50 papers) vs "Archive" (rest)          │
│       ↓                                                               │
│  STAGE 2: DEEP EVALUATION (biweekly)                                  │
│  ├── Detailed paper review by domain expert                           │
│  ├── Reproduce key results (if code available)                        │
│  ├── Architecture fit analysis: "Does this work with our stack?"      │
│  └── Output: "Strong candidate" (3-5 papers) vs "Watch" vs "Reject"   │
│       ↓                                                               │
│  STAGE 3: PROTOTYPE (2-4 weeks)                                       │
│  ├── Build minimal integration into platform sandbox                  │
│  ├── Run against internal benchmarks (not paper benchmarks)           │
│  ├── Measure: quality improvement, cost delta, latency delta          │
│  └── Output: "Promote to experiment" or "Shelve with findings"         │
│       ↓                                                               │
│  STAGE 4: EXPERIMENT (4-8 weeks)                                      │
│  ├── A/B test on 5-10% of production traffic                          │
│  ├── Monitor: success rate, cost, latency, safety, hallucinations     │
│  ├── Gather user feedback from pilot teams                            │
│  └── Output: "Promote to platform" or "Roll back with learnings"      │
│       ↓                                                               │
│  STAGE 5: PLATFORMIZE (ongoing)                                       │
│  ├── Production-grade implementation                                  │
│  ├── Documentation, SDK support, migration guides                     │
│  ├── Roll out via feature flags (gradual, reversible)                 │
│  └── Output: GA feature available to all teams                        │
└──────────────────────────────────────────────────────────────────────┘
```

### 1.2 The Triage Criteria

```python
class ResearchTriage:
    """Score incoming research for platform relevance."""
    
    CRITERIA = {
        "relevance": 0.30,       # Does this solve a problem our teams have?
        "maturity": 0.25,        # Is this proven or speculative?
        "compatibility": 0.20,   # Does it work with our stack?
        "impact_potential": 0.15, # If it works, how much does it improve things?
        "implementation_cost": 0.10, # How hard is it to adopt?
    }
    
    def score(self, paper: dict) -> float:
        relevance = self._score_relevance(paper)
        maturity = self._score_maturity(paper)
        compatibility = self._score_compatibility(paper)
        impact = self._score_impact(paper)
        cost = self._score_implementation_cost(paper)
        
        return (
            relevance * 0.30 +
            maturity * 0.25 +
            compatibility * 0.20 +
            impact * 0.15 +
            cost * 0.10
        )
    
    def _score_maturity(self, paper: dict) -> float:
        """Score from 0-10 how proven this technique is."""
        signals = []
        
        # Positive signals
        if paper.get("peer_reviewed"): signals.append(3)
        if paper.get("code_available"): signals.append(2)
        if paper.get("reproduced_by_others"): signals.append(2)
        if paper.get("production_deployments"): signals.append(3)
        if paper.get("benchmark_results_strong"): signals.append(1)
        
        # Negative signals
        if paper.get("only_simulated"): signals.append(-3)
        if paper.get("contradicted_by_other_work"): signals.append(-2)
        if paper.get("requires_unreleased_model"): signals.append(-2)
        
        return max(0, min(10, sum(signals) + 5))
    
    def triage(self, papers: list[dict]) -> dict:
        """Bucket papers into: strong, watch, archive."""
        buckets = {"strong": [], "watch": [], "archive": []}
        
        for paper in papers:
            s = self.score(paper)
            if s >= 7.5:
                buckets["strong"].append(paper)
            elif s >= 5.0:
                buckets["watch"].append(paper)
            else:
                buckets["archive"].append(paper)
        
        return buckets
```

---

## 2. The Research Radar

### 2.1 What to Track

```
RESEARCH RADAR — CATEGORIES TO MONITOR:

TIER 1: CORE PLATFORM (track everything, evaluate deeply):
├── Model routing & cost optimization
├── Agent evaluation methodology
├── Memory architectures
├── Safety & alignment techniques
├── Tool calling & MCP evolution
└── Context window management

TIER 2: PLATFORM EXTENSIONS (track highlights, evaluate selectively):
├── Multi-agent coordination patterns
├── Skill discovery & self-evolution
├── Domain-specific agents (code, research, ops)
├── Human-agent collaboration UX
└── Agent observability & debugging

TIER 3: EMERGING (track milestones, evaluate when mature):
├── Agentic world models
├── Recursive self-improvement
├── Multi-modal agent foundations
├── Agent operating systems
└── Swarm intelligence

TIER 4: ADJACENT (awareness, no active evaluation):
├── Robotics agents
├── Game-playing agents
├── Creative/artistic agents
└── Scientific discovery agents
```

### 2.2 The Weekly Research Digest

```python
class WeeklyResearchDigest:
    """Automated weekly summary of relevant research."""
    
    def generate(self, week: str) -> str:
        papers = self._fetch_this_week()
        triaged = ResearchTriage().triage(papers)
        
        return self._format_digest(triaged, week)
    
    def _format_digest(self, triaged: dict, week: str) -> str:
        digest = f"""# Agent Research Digest — Week of {week}

## Strong Candidates (Action Required)
{self._format_papers(triaged["strong"])}

## Watch List (Monitor)
{self._format_papers(triaged["watch"][:10])}

## Key Themes This Week
{self._extract_themes(triaged)}

## Papers We're Rejecting (and Why)
{self._format_rejections(triaged["archive"], reason=True)[:5]}

## Reading Recommendations
- **Platform team**: {self._pick_for("platform")}
- **Safety team**: {self._pick_for("safety")}
- **Eval team**: {self._pick_for("eval")}
"""
        return digest

# DISTRIBUTION:
# - Posted in #agent-research every Monday
# - Strong candidates get a 24-hour discussion thread
# - Platform team reviews strong candidates at weekly sync
```

---

## 3. Deep Evaluation Protocol

### 3.1 The Paper Review Template

```markdown
# Paper Review: [Title]
**Reviewer:** [Name]  
**Date:** [Date]  
**Recommendation:** Promote to Prototype | Watch | Reject

## Summary (3 sentences)
What problem does this solve? How does it solve it? What's the key result?

## Claims vs. Evidence
| Claim | Evidence Strength | Our Confidence |
|-------|------------------|----------------|
| "Reduces cost by 40%" | Strong (multiple benchmarks) | Medium (our workloads differ) |
| "No quality degradation" | Weak (only tested on 2 models) | Low |

## Architecture Fit
- **Stack compatibility:** Does this work with our LLM providers? Our framework? Our MCP servers?
- **Scale compatibility:** Tested on 1K tasks/day. We run 30K. Unknown at scale.
- **Latency budget:** Adds 200ms per call. Acceptable for async, not for sync.
- **Dependency risk:** Requires a custom model fine-tune. Maintenance burden.

## Reproduction Notes
- [ ] Code available? [Link]
- [ ] We reproduced results? [Yes/No/Partial]
- [ ] Results match paper? [Yes/No/Partial]

## Platform Impact Estimate
- **Teams affected:** [N] teams could benefit
- **Cost impact:** Estimated [$X]/month savings
- **Quality impact:** Estimated ±[Y]% success rate change
- **Risk level:** Low | Medium | High

## Recommendation
[Promote/Reject] — [One paragraph justification]
```

### 3.2 The Internal Benchmark Suite

```
WHY INTERNAL BENCHMARKS:
  Paper benchmarks (GAIA, SWE-bench, WebArena) measure general capability.
  They do NOT measure performance on YOUR tasks, YOUR data, YOUR constraints.
  
  You need an internal benchmark suite that represents real production workloads.

INTERNAL BENCHMARK DESIGN:
├── 50-100 real tasks sampled from production (anonymized, approved)
├── Covers: top 5 agent types, top 5 teams, top 3 difficulty levels
├── Ground truth: human-verified expected outputs
├── Metrics: success rate, cost, latency, hallucination rate
├── Run weekly to establish baselines
└── Run on every prototype to measure delta from baseline

BENCHMARK GOVERNANCE:
├── Updated quarterly (add new task types, retire obsolete ones)
├── Reviewed for bias (is it representative of all teams?)
├── Versioned (baseline shifts as platform improves)
└── Results shared transparently (no cherry-picking)
```

---

## 4. The Experimentation Framework

### 4.1 A/B Testing for Agent Techniques

```python
class AgentExperiment:
    """Run a controlled experiment on a new agent technique."""
    
    def __init__(
        self,
        name: str,
        hypothesis: str,
        control_config: dict,
        treatment_config: dict,
        traffic_split: float = 0.10,  # 10% to treatment
        min_sample_size: int = 500,
        max_duration_days: int = 14,
    ):
        self.name = name
        self.hypothesis = hypothesis
        self.control = control_config
        self.treatment = treatment_config
        self.traffic_split = traffic_split
        self.min_sample = min_sample_size
        self.max_days = max_duration_days
    
    def metrics(self) -> dict:
        """Primary and guardrail metrics."""
        return {
            "primary": [
                "task_success_rate",       # Must improve or stay flat
            ],
            "secondary": [
                "cost_per_task",           # Want to decrease
                "p95_latency",             # Want to decrease or stay flat
            ],
            "guardrails": [
                "hallucination_rate",      # Must NOT increase
                "safety_violation_rate",   # Must NOT increase
                "task_completion_rate",    # Must NOT decrease
            ],
        }
    
    def decide(self, results: dict) -> str:
        """Ship, iterate, or kill?"""
        primary = results["task_success_rate"]
        guardrails = results["guardrails"]
        
        # Guardrail violations → auto-kill
        for metric, (control_val, treatment_val) in guardrails.items():
            if self._is_significantly_worse(treatment_val, control_val):
                return "KILL — Guardrail violation: {}".format(metric)
        
        # Primary metric must improve (or be non-inferior)
        if self._is_significantly_better(primary["treatment"], primary["control"]):
            return "SHIP — Primary metric improved significantly"
        
        if self._is_equivalent(primary["treatment"], primary["control"]):
            # Check secondary metrics for tiebreaker
            if results["cost_per_task"]["treatment"] < results["cost_per_task"]["control"]:
                return "SHIP — Quality equivalent, cost improved"
            return "ITERATE — No quality improvement, no cost savings"
        
        return "KILL — Primary metric degraded"
```

### 4.2 The Experiment Register

```
EXPERIMENT REGISTER (living document):

ACTIVE EXPERIMENTS:
├── EXP-042: 3-tier model router (started May 15, ends May 29)
│   Hypothesis: "3-tier routing reduces cost 30% vs 2-tier without quality loss"
│   Traffic: 10% treatment | Status: Day 12/14 | Early signal: PROMISING
│
├── EXP-043: Episodic memory for long-running agents (started May 20, ends Jun 3)
│   Hypothesis: "Episodic memory improves success rate on 50+ step tasks by 15%"
│   Traffic: 5% treatment | Status: Day 7/14 | Early signal: INCONCLUSIVE
│
└── EXP-044: LLM-as-Judge for automated eval (started May 22, ends Jun 5)
    Hypothesis: "LLM-judge correlates with human eval at r > 0.85"
    Traffic: 0% production (offline eval) | Status: Day 5/14 | Early signal: PROMISING

COMPLETED EXPERIMENTS (last 90 days):
├── EXP-041: Haiku-first routing → SHIPPED (May 10). Cost -22%, quality flat.
├── EXP-040: Self-critique loop → KILLED (Apr 28). Quality +3% but latency +45%.
├── EXP-039: Streaming tool results → SHIPPED (Apr 15). Perceived latency -60%.
└── EXP-038: 10-step max budget → SHIPPED (Apr 2). Timeout rate -70%.

EXPERIMENT CADENCE:
├── Target: 2-4 concurrent experiments
├── Max: 6 concurrent (beyond this, interactions confound results)
├── Min: 1 (zero experiments = platform stagnation)
└── Pipeline: 3-5 queued experiments at all times
```

---

## 5. Productionization

### 5.1 The Feature Flag Architecture

```python
class PlatformFeatureFlags:
    """Gradual rollout of new agent capabilities."""
    
    FLAGS = {
        # Feature flag → rollout stage
        "three_tier_routing": "experiment",      # 10% traffic
        "episodic_memory": "experiment",          # 5% traffic
        "streaming_tool_results": "ga",           # 100% traffic
        "self_critique_loop": "disabled",          # Killed
    }
    
    STAGES = [
        "internal",      # Platform team only (0.1% traffic)
        "design_partners", # 2-3 trusted teams (1% traffic)
        "experiment",    # Controlled A/B test (5-10% traffic)
        "early_access",  # Opt-in for any team (up to 25% traffic)
        "ga",            # Default on for everyone (100% traffic)
    ]
    
    def rollout(self, feature: str, to_stage: str):
        """Advance a feature to the next adoption stage."""
        assert to_stage in self.STAGES
        
        # Each transition requires:
        # 1. Metrics review (no guardrail violations)
        # 2. Stakeholder sign-off (platform lead)
        # 3. Rollback plan documented
        # 4. On-call team briefed
        
        self.FLAGS[feature] = to_stage
        self._log_rollout(feature, to_stage)
    
    def emergency_kill(self, feature: str, reason: str):
        """Immediately disable a feature. Pages on-call."""
        self.FLAGS[feature] = "disabled"
        self._page_oncall(f"Feature kill: {feature} — {reason}")
```

### 5.2 The Adoption Lifecycle

```
FROM EXPERIMENT TO PLATFORM:

WEEK 1-2: INTERNAL
├── Platform team uses it on their own agents
├── Fix obvious bugs, rough edges
├── Write minimal docs (enough for design partners)
└── Gate: "Would we recommend this to a design partner?"

WEEK 3-4: DESIGN PARTNERS
├── 2-3 trusted teams get access
├── Direct support from platform team (Slack, pairing)
├── Gather qualitative feedback: what's confusing? what's missing?
└── Gate: "Are design partners successful without hand-holding?"

WEEK 5-8: EXPERIMENT (A/B test)
├── Controlled rollout to 5-10% of traffic
├── Statistical analysis of primary + guardrail metrics
├── Gather support tickets, feedback, edge cases
└── Gate: "Primary metric improved? No guardrail violations?"

WEEK 9-12: EARLY ACCESS
├── Available to all teams as opt-in
├── Documentation, tutorials, office hours
├── Monitor adoption rate, support load
└── Gate: "Adoption rate > 20% of eligible teams? Support load sustainable?"

WEEK 13+: GENERAL AVAILABILITY
├── Default on for all new agents
├── Migration path for existing agents
├── Deprecation plan for replaced technique (if applicable)
└── Ongoing: monitor metrics, gather feedback, iterate

SUNSET CRITERIA (when to kill a GA feature):
├── Adoption < 5% of eligible teams after 6 months
├── Maintenance cost > Value delivered
├── Superseded by better technique
├── Causes more incidents than it prevents
└── Each sunset includes: 3-month notice, migration guide, support window
```

---

## 6. Systems to Build

1. **Research Radar Dashboard** — An automated dashboard tracking new papers, GitHub repos, and industry developments. Triaged by relevance. Weekly digest auto-generated. Links to internal evaluation status.

2. **Internal Agent Benchmark Suite** — A curated set of 50-100 production-representative tasks with human-verified ground truth. Run automatically on every prototype. Results compared to baseline with statistical rigor.

3. **Agent Experimentation Platform** — A/B testing infrastructure for agent techniques. Feature flag system. Automatic metrics collection (primary, secondary, guardrails). Statistical decision support (ship/iterate/kill). Experiment register with full history.

4. **Research Knowledge Base** — A living repository of paper reviews, reproduction notes, architectural fit analyses, and "why we rejected this" writeups. Prevents re-evaluating the same techniques. Onboards new team members to the research landscape.

---

## References

- Chapter 323: Agent Model Routing 2026 — evaluating routing research
- Chapter 327: Agent Reliability Harness 2026 — production quality standards
- Chapter 332: Advanced Agent Evaluation & Testing — internal benchmarks
- Chapter 340: Agent CI/CD & Deployment Pipelines — feature flags, rollout
- Chapter 343: The Business of Agents — ROI model for research investments
- [The ML Test Score (Google)](https://research.google/pubs/the-ml-test-score/) — production ML readiness
- [Accelerating Science with AI (DeepMind)](https://deepmind.google/discover/blog/) — research-to-production patterns
