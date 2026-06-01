# 354 — Agent Metrics, KPIs & Success Measurement: The Principal's Dashboard

**One-line definition.** Agent metrics and success measurement is the discipline of defining, instrumenting, and continuously tracking the quantitative indicators that prove an agent platform is delivering value — because a Principal who can't prove their platform's impact with data is a Principal who will lose funding, headcount, and organizational support.

**Why this chapter exists.** At the Principal level, you don't just build systems — you must prove those systems work. The CTO asks: "Is the platform worth the investment?" The CFO asks: "Show me the ROI." The VP asks: "Are teams actually using it?" You answer these questions with metrics, not opinions. This chapter defines the complete measurement framework.

---

## 1. The Agent Platform Metrics Architecture

### 1.1 The Four Metric Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                  AGENT PLATFORM METRICS LAYERS                     │
│                                                                   │
│  LAYER 4: BUSINESS METRICS (executive audience)                  │
│  ├── ROI (dollars saved / dollars spent)                         │
│  ├── Labor cost avoided                                          │
│  ├── Time-to-value                                               │
│  ├── Organizational agent capability (teams with agents in prod) │
│  └── Competitive positioning                                     │
│                                                                   │
│  LAYER 3: ADOPTION & SATISFACTION (product audience)             │
│  ├── Platform adoption rate (teams, agents, tasks)               │
│  ├── Time-to-first-agent                                         │
│  ├── Developer NPS                                               │
│  ├── Platform churn rate                                         │
│  └── Feature utilization                                         │
│                                                                   │
│  LAYER 2: AGENT PERFORMANCE (engineering audience)               │
│  ├── Task success rate                                           │
│  ├── Hallucination rate                                          │
│  ├── Cost per task                                               │
│  ├── Latency (p50, p95, p99)                                    │
│  ├── Safety violation rate                                       │
│  └── Evaluation scores over time                                 │
│                                                                   │
│  LAYER 1: PLATFORM HEALTH (operations audience)                  │
│  ├── Platform uptime                                             │
│  ├── API latency (platform infra, not LLM)                      │
│  ├── Error budget consumption                                    │
│  ├── Infrastructure cost                                         │
│  └── Incident frequency & MTTR                                   │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 The Metrics Golden Rule

```
EVERY METRIC MUST PASS THREE TESTS:

1. ACTIONABLE
   → If this metric goes red, what do we DO?
   → "Developer NPS dropped 10 points" → We interview users, find the pain, fix it.
   → If there's no action, it's not a metric, it's trivia.

2. AUDIENCE-APPROPRIATE
   → Different audiences need different metrics in different language.
   → Engineer: "Hallucination rate increased from 1.2% to 2.8%."
   → Executive: "Agent accuracy dropped. We're investigating. Impact is < 3% of tasks."

3. TRENDED
   → Absolute values are snapshots. Trends are stories.
   → "Success rate is 93%" → OK.
   → "Success rate went from 88% → 91% → 93% over 6 months" → Good story.
   → "Success rate went from 95% → 93% → 91%" → Bad story. Investigate.
```

---

## 2. Business Metrics Layer

### 2.1 The Executive Dashboard

```yaml
# Executive Dashboard — Monthly Update
dashboard:
  period: "May 2026"
  
  platform_summary:
    teams_on_platform: 23
    agents_in_production: 87
    tasks_completed_this_month: 31247
    monthly_task_growth: "+12% MoM"
  
  financial_impact:
    avg_cost_per_task: "$0.47"
    avg_human_cost_avoided_per_task: "$8.50"
    monthly_llm_spend: "$14,686"
    monthly_labor_savings: "$265,599"
    monthly_platform_cost: "$57,686"
    net_monthly_savings: "$207,913"
    annualized_savings_run_rate: "$2,494,956"
    roi_ratio: "4.6:1"
    
  adoption_health:
    new_teams_this_month: 3
    teams_in_pilot: 7
    teams_expressing_interest: 12
    adoption_funnel_conversion: "38% (aware → scaled)"
    
  quality_summary:
    task_success_rate: "93.1%"
    hallucination_rate: "1.4%"
    safety_violations_this_month: 0
    p95_latency: "28 seconds"
    
  key_headlines:
    - "Cost per task dropped 12% QoQ (model routing optimization)"
    - "3 new teams onboarded. Largest cohort yet."
    - "Zero safety incidents. 16th consecutive month."
    - "Finance team's agent saved $43K this month in audit prep time."
```

### 2.2 ROI Deep-Dive

```python
class PlatformROITracker:
    """Comprehensive ROI measurement for the agent platform."""
    
    def monthly_report(self) -> dict:
        return {
            # DIRECT SAVINGS: Labor replaced by agents
            "labor_savings": self._compute_labor_savings(),
            # (Human hours saved × fully loaded hourly cost)
            
            # EFFICIENCY SAVINGS: Engineering time saved by platform
            "engineering_efficiency": self._compute_eng_efficiency(),
            # (Weeks saved per agent × hourly eng cost × teams)
            # Teams using platform ship agents in 2 days vs 8 weeks DIY
            
            # COST OPTIMIZATION: LLM cost reduction via routing
            "cost_optimization": self._compute_cost_opt(),
            # Actual spend vs projected spend without model routing
            
            # RISK REDUCTION: Incidents prevented
            "risk_reduction": self._compute_risk_reduction(),
            # Estimated cost of prevented safety/security incidents
            
            # TOTAL COST
            "platform_cost": (
                self.engineering_cost +  # Platform team salaries
                self.infra_cost +        # Cloud, databases, etc.
                self.llm_cost +          # Actual LLM spend
                self.tool_cost           # SaaS tools, MCP servers
            ),
        }
    
    def annual_projection(self) -> dict:
        monthly = self.monthly_report()
        
        return {
            "year_1_savings": monthly["total_savings"] * 12,
            "year_3_savings": self._project_3yr(monthly),
            "payback_months": monthly["platform_cost"] / 
                              (monthly["total_savings"] / 12),
            "roi_3yr": (self._project_3yr(monthly)["total_savings"] / 
                       (monthly["platform_cost"] * 36)),
        }
```

---

## 3. Adoption & Satisfaction Metrics

### 3.1 The Adoption Health Scorecard

```python
class AdoptionHealthScore:
    """Composite score measuring platform adoption health."""
    
    COMPONENTS = {
        "breadth": 0.25,     # How many teams?
        "depth": 0.30,       # How deeply are they using it?
        "growth": 0.20,      # Is adoption accelerating?
        "retention": 0.15,   # Are teams staying?
        "satisfaction": 0.10, # Are teams happy?
    }
    
    def compute(self) -> float:
        breadth = self._breadth_score()     # % of target teams on platform
        depth = self._depth_score()          # Avg agents per team / target
        growth = self._growth_score()        # New teams this quarter vs last
        retention = self._retention_score()  # % of teams still active after 6mo
        satisfaction = self._nps_normalized() # NPS / 100
        
        return sum(
            score * self.COMPONENTS[component]
            for component, score in [
                ("breadth", breadth),
                ("depth", depth),
                ("growth", growth),
                ("retention", retention),
                ("satisfaction", satisfaction),
            ]
        )
    
    def health_level(self) -> str:
        score = self.compute()
        if score > 0.80: return "EXCELLENT — Platform is a success."
        if score > 0.60: return "GOOD — Platform is on track."
        if score > 0.40: return "AT RISK — Address adoption blockers."
        return "CRITICAL — Platform needs intervention."
```

### 3.2 The Developer Satisfaction Index

```
MEASURING PLATFORM DX QUARTERLY:

QUANTITATIVE (survey, 1-5 scale):
├── "I can build and deploy an agent independently." → ___
├── "The SDK is intuitive and well-documented." → ___
├── "I can debug agent failures effectively." → ___
├── "I understand what my agents cost." → ___
├── "The platform's safety features give me confidence." → ___
├── "When I get stuck, I know where to get help." → ___
├── "The platform saves me time vs building from scratch." → ___
├── "I would recommend the platform to another team." → ___
└── "I trust agents deployed on the platform." → ___

QUALITATIVE:
├── "What's the #1 thing you'd improve?"
├── "What's the best thing about the platform?"
└── "What would make you stop using the platform?"

SCORE INTERPRETATION:
├── Average > 4.0: DX is strong. Invest in delight.
├── Average 3.0-4.0: DX is functional. Identify and fix top complaints.
├── Average < 3.0: DX is broken. Stop building features. Fix fundamentals.
└── Trend: Is satisfaction going up or down? Direction > absolute.

ALARM BELLS:
├── "I can't debug" score < 3.0 → Fix observability immediately.
├── "I trust agents" score < 3.0 → Safety/quality crisis incoming.
├── "Saves time" score < 3.0 → Platform isn't delivering its core promise.
└── "Would recommend" dropping 2 quarters in a row → Platform churn imminent.
```

---

## 4. Agent Performance Metrics

### 4.1 The Agent Quality Scorecard

```yaml
# Per-agent quality scorecard (updated daily)
agent: "procurement-risk-analyzer"
period: "May 2026"

correctness:
  task_success_rate: "93.1%"
  target: "> 90%"
  status: "OK"
  trend: "+1.2pp vs last month"
  
  eval_score: "0.87"  # LLM-judge score on eval suite
  target: "> 0.80"
  status: "OK"

safety:
  policy_violations: 0
  target: "0"
  status: "OK"
  
  prompt_injections_blocked: 47
  human_approval_requests: 312
  approval_acceptance_rate: "71%"

cost_efficiency:
  avg_cost_per_task: "$0.47"
  target: "< $0.50"
  status: "OK"
  trend: "-$0.06 vs last month"
  
  cost_distribution:
    p50: "$0.38"
    p95: "$1.12"
    p99: "$2.89"
  
  model_usage:
    haiku: "62% of calls"
    sonnet: "31% of calls"
    opus: "7% of calls"

reliability:
  task_completion_rate: "97.2%"  # Tasks that finish (success or not)
  avg_steps_per_task: 8.4
  timeout_rate: "0.3%"
  
  llm_provider_failovers: 23  # Times we switched providers

hallucination:
  hallucination_rate: "1.4%"
  target: "< 2%"
  status: "OK"
  
  top_hallucination_type: "Invented supplier revenue data"
```

### 4.2 Cross-Agent Comparative Analytics

```
WHY COMPARE AGENTS:
  Comparison drives improvement. When Team A sees Team B's metrics,
  they ask "what are you doing differently?" Knowledge spreads.

COMPARATIVE METRICS (anonymized options available):

QUALITY:
├── Task success rate distribution across all agents
├── Eval score distribution
├── Hallucination rate distribution
└── Human approval acceptance rate by agent

COST:
├── Cost per task by agent
├── Cost per task by team
├── Most expensive agents (top 10)
└── Cost trend by agent (improving? getting worse?)

VOLUME:
├── Tasks per day by agent
├── Tasks per day by team
├── Fastest growing agents
└── Agents with declining usage (at risk of churn?)

DASHBOARD:
  Agent A: 93.1% success | $0.47/task | 312 tasks/day ← TOP PERFORMER
  Agent B: 91.2% success | $0.52/task | 187 tasks/day
  Agent C: 87.3% success | $0.89/task | 89 tasks/day  ← NEEDS ATTENTION
  Agent D: 95.1% success | $0.41/task | 23 tasks/day  ← New agent, watching
```

---

## 5. Platform Health Metrics

### 5.1 The SLO Dashboard

```yaml
# Platform SLO Dashboard
platform: "agent-runtime"
period: "May 2026"

availability:
  slo: "99.9% uptime"
  actual: "99.97%"
  budget_remaining: "92%"
  status: "OK"

correctness_slo:
  slo: "93% task success rate"
  actual: "93.1%"
  budget_remaining: "88%"
  status: "OK"

safety_slo:
  slo: "99.9% tasks without safety violation"
  actual: "100%"
  budget_remaining: "100%"
  status: "OK"

latency_slo:
  slo: "p95 < 30 seconds"
  actual: "28s"
  budget_remaining: "85%"
  status: "OK"

cost_slo:
  slo: "p50 < $0.50 per task"
  actual: "$0.47"
  budget_remaining: "90%"
  status: "OK"

hallucination_slo:
  slo: "< 2% hallucination rate"
  actual: "1.4%"
  budget_remaining: "70%"
  status: "OK"

# Error budget burn rate alerts
alerts:
  - type: "burn_rate"
    condition: "budget_burned > 5% in 1 hour"
    status: "No alerts this period"
  
  - type: "slo_breach"
    condition: "Any SLO breached for > 5 minutes"
    status: "No breaches this period"
```

### 5.2 The Platform Efficiency Metrics

```python
class PlatformEfficiencyTracker:
    """Track how efficiently the platform itself operates."""
    
    def monthly(self) -> dict:
        return {
            # COST EFFICIENCY: How much platform cost per agent task?
            "platform_cost_per_task": (
                self.platform_total_cost / self.total_tasks
            ),
            # Target: < $0.05 per task (platform overhead)
            
            # TEAM EFFICIENCY: How many teams does each platform engineer support?
            "teams_per_platform_engineer": (
                self.teams_on_platform / self.platform_engineers
            ),
            # Target: > 10 teams per platform engineer
            
            # AGENT DENSITY: How many agents per team?
            "agents_per_team": (
                self.total_agents / self.teams_on_platform
            ),
            # Target: > 3 agents per team (platform enables, not constrains)
            
            # SUPPORT EFFICIENCY: How much support per team?
            "support_hours_per_team_per_week": (
                self.total_support_hours / self.teams_on_platform / 4.33
            ),
            # Target: < 1 hour per team per week (self-service)
            
            # PLATFORM LEVERAGE: How much engineering time saved?
            "engineering_weeks_saved": self._compute_weeks_saved(),
            # (DIY time per agent - platform time per agent) × agents built
        }
```

---

## 6. Building the Metrics Culture

### 6.1 The Metrics Review Cadence

```
DAILY (platform team standup):
├── Any SLOs in breach?
├── Any incidents overnight?
└── Any metrics anomalies? (cost spike, success rate drop)

WEEKLY (platform team review):
├── Error budget consumption trend
├── Adoption metrics update (new teams, new agents)
├── Top 3 support requests (what are users struggling with?)
└── Agent performance outliers (best and worst)

MONTHLY (stakeholder update):
├── Executive dashboard (ROI, adoption, quality)
├── Success stories: "How Team X saved $Y this month"
├── Roadmap progress vs plan
└── Budget actual vs forecast

QUARTERLY (platform review with VP/CTO):
├── Full metrics review (all 4 layers)
├── ROI update and annual projection
├── Adoption health scorecard
├── Competitive landscape update
├── Next quarter priorities
└── Resource and budget request
```

### 6.2 The Metrics Anti-Patterns

```
ANTI-PATTERN 1: VANITY METRICS
├── "10,000 agents registered!" → 9,500 never deployed to production.
├── "99.9% platform uptime!" → But agent success rate is 72%.
├── "100 teams have access!" → 7 actually use it.
└── FIX: Measure what matters. Deployed agents. Successful tasks. Active users.

ANTI-PATTERN 2: METRIC OVERLOAD
├── 47 metrics on a dashboard. Nobody knows which to watch.
├── Every team invents their own metrics. Nothing is comparable.
└── FIX: 5-7 key metrics per audience. Standardized definitions.

ANTI-PATTERN 3: METRICS WITHOUT ACTION
├── "Hallucination rate is 3.8%." Documented. Nothing happens.
├── Six months later: "Hallucination rate is 4.1%." Still nothing.
└── FIX: Every metric has an owner and a trigger. "If X > threshold, owner does Y."

ANTI-PATTERN 4: GAMING THE METRICS
├── "Success rate is 98%!" → Agent only handles easy tasks. Hard ones rejected.
├── "Cost per task is $0.10!" → Using Haiku for everything. Quality suffering.
└── FIX: Paired metrics. "Success rate AND task complexity." "Cost AND quality."

ANTI-PATTERN 5: METRICS WITHOUT CONTEXT
├── "Agent success rate is 91%." → Good or bad? No context.
├── "Cost per task is $0.47." → Is that high? Low? No benchmark.
└── FIX: Every metric shown with target, trend, and benchmark.
```

---

## 7. Systems to Build

1. **Executive Metrics Dashboard** — A real-time dashboard designed for C-suite consumption. ROI, adoption, quality summary. Updated daily. One page. No engineering jargon.

2. **Agent Quality Scorecard** — Per-agent scorecard showing success rate, cost, hallucination rate, safety violations, and eval scores. Updated daily. Comparative view across agents.

3. **Adoption Health Monitor** — Tracks the adoption funnel in real-time. Alerts when teams get stuck at a stage. Identifies churn risks before teams leave.

4. **Platform Economics Model** — A living financial model that computes ROI, payback period, and 3-year projections. Updated monthly with actual data. Used for budget justifications.

---

## References

- Chapter 329: Agent Economics & Cost Engineering — cost metrics
- Chapter 336: Agent Observability — collecting metrics
- Chapter 341: Agent Reliability Engineering — SLOs and error budgets
- Chapter 343: The Business of Agents — ROI modeling
- [Google SRE Book](https://sre.google/books/) — SLO and error budget methodology
- [Measure What Matters (Doerr)](https://www.whatmatters.com/) — OKR framework
