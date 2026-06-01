# 348 — Agent Team Topologies & Organizational Design: Structuring for Agentic Flow

**One-line definition.** Agent team topologies is the discipline of designing engineering organizations specifically for building and operating AI agent platforms — applying Conway's Law, Team Topologies patterns, and platform engineering principles to the unique constraints of agentic systems where the "team" includes both human engineers and AI agents.

**Why this chapter exists.** Every Principal JD references cross-functional collaboration and organizational impact. NVIDIA: "cross-functional." SAP: "work with teams." Wells Fargo: "collaboration across the enterprise." At the Principal level, you're not just building a platform — you're designing the organization that builds and adopts it. The team structure IS the architecture.

---

## 1. Conway's Law for Agent Platforms

### 1.1 The Law, Updated for Agents

```
CONWAY'S ORIGINAL LAW (1968):
  "Organizations which design systems are constrained to produce
   designs which are copies of the communication structures of
   these organizations."
   
CONWAY'S LAW FOR AGENT PLATFORMS (2026):
  "Organizations which build agent platforms will produce platforms
   that mirror their human-agent collaboration structure."
   
   If teams build agents in isolation → agents can't collaborate.
   If platform team is separate from agent teams → platform doesn't fit.
   If safety is a separate team → safety is a bolt-on, not built-in.

THE REVERSE CONWAY MANEUVER (for agents):
  Want agents that collaborate across teams? → Structure teams
  to collaborate on agent development first.
  
  Want a platform that teams actually adopt? → Embed platform
  engineers WITHIN agent teams, not in a separate ivory tower.
  
  Want safety built into every agent? → Make safety engineers
  part of every agent team's daily workflow, not a gate at the end.
```

### 1.2 The Four Fundamental Agent Team Types

```
┌─────────────────────────────────────────────────────────────────┐
│              AGENT ORGANIZATION FUNDAMENTAL TYPES                  │
│                                                                   │
│  STREAM-ALIGNED AGENT TEAM (80% of teams)                        │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ Owns: One business domain's agents (Procurement, Compliance, │ │
│  │        Customer Support, etc.)                                │ │
│  │ Composition: 4-8 engineers + domain experts                  │ │
│  │ Skills: Agent architecture + domain knowledge                │ │
│  │ Delivers: Working agents that solve domain problems          │ │
│  │ Uses: Platform provided by the Agent Platform Team           │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  AGENT PLATFORM TEAM (1 team per 20-30 stream-aligned teams)     │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ Owns: Agent SDK, deployment pipeline, observability,         │ │
│  │        cost infrastructure, shared memory, A2A gateway       │ │
│  │ Composition: 3-5 platform engineers                          │ │
│  │ Skills: Distributed systems + API design + DX                │ │
│  │ Delivers: Self-service platform that stream teams use        │ │
│  │ Measures: Adoption, NPS, time-to-first-agent                 │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  AGENT ENABLING TEAM (1 team per 10-15 stream-aligned teams)     │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ Owns: Helping stream teams succeed with agents               │ │
│  │ Composition: 2-4 senior agent engineers                      │ │
│  │ Skills: Agent architecture + teaching + debugging            │ │
│  │ Delivers: Office hours, pairing sessions, agent reviews,     │ │
│  │           migration tools, best-practice documentation       │ │
│  │ Measures: Stream team success rate, time-to-proficiency      │ │
│  └─────────────────────────────────────────────────────────────┘ │
│                                                                   │
│  AGENT SAFETY & GOVERNANCE TEAM (1 team, organization-wide)      │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │ Owns: Safety policies, prompt injection defense, audit       │ │
│  │        infrastructure, regulatory compliance, red-teaming    │ │
│  │ Composition: 2 security engineers + 1 compliance specialist  │ │
│  │ Skills: AI security + regulatory compliance + policy design  │ │
│  │ Delivers: Safety-as-a-service (APIs, policies, scanning)     │ │
│  │ Measures: Safety incident rate, audit coverage, review time  │ │
│  └─────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. The Agent Platform Team

### 2.1 Platform as a Product

```
TRADITIONAL INFRASTRUCTURE TEAM (anti-pattern):
  "We built the platform. Teams should use it because we said so."
  → Low adoption. Teams build their own. Platform team frustrated.

AGENT PLATFORM AS A PRODUCT:
  "Our customers are the stream-aligned agent teams. We succeed
   when they succeed. We measure adoption, satisfaction, and
   time-to-value. We treat our platform like a product with
   a roadmap, user research, and marketing."

PLATFORM TEAM OPERATING MODEL:

MONTH 1-3: DESIGN PARTNERSHIP
├── Work embedded within 2-3 early-adopter teams
├── Build what they need, not what you think they need
├── Ship working agents on the platform alongside them
└── OUTPUT: Platform MVP + 3 case studies + trust

MONTH 4-6: SELF-SERVICE
├── Teams can onboard without your help
├── Documentation: tutorials, API reference, troubleshooting
├── Office hours: 2x/week, open to all teams
└── OUTPUT: 10+ teams on platform, < 1 day time-to-first-agent

MONTH 7-12: ECOSYSTEM
├── Teams contribute tools to the shared marketplace
├── Teams build agents that call other teams' agents via A2A
├── Platform team focuses on reliability, scale, and cost
└── OUTPUT: 30+ teams, network effects between agents

PLATFORM TEAM ANTI-PATTERNS:
├── Building for hypothetical users instead of design partners
├── Perfecting the platform before anyone uses it
├── Adding features because "it would be cool"
├── Ignoring developer experience complaints
└── Measuring success by platform features shipped, not agent outcomes
```

### 2.2 The Agent Platform Team's Dashboard

```
PLATFORM HEALTH METRICS:

ADOPTION:
├── Teams on platform: 23 (target: 50 by Q4)
├── Agents in production: 87
├── Monthly active agents: 64
├── New agents this month: 12
└── Adoption funnel: Aware(45) → Evaluating(12) → Piloting(5) → Live(23)

DEVELOPER EXPERIENCE:
├── Time-to-first-agent (p50): 1.8 days (target: < 2 days)
├── Time-to-first-agent (p90): 4.2 days
├── SDK NPS: 42 (target: > 40)
├── Docs satisfaction: 4.1/5.0
├── Office hours attendance: 8-12 engineers/week
└── Top complaint: "Debugging agent failures is still too manual"

RELIABILITY:
├── Platform uptime: 99.97%
├── Agent task success rate: 93.1%
├── Mean time to detect failure: 4.2 min
├── Mean time to resolve: 18 min
└── P0 incidents this quarter: 2

COST EFFICIENCY:
├── Avg cost per agent task: $0.43 (target: < $0.50)
├── Platform infrastructure cost: $8,200/month
├── Cost per team on platform: $356/team/month
└── ROI: $14.30 saved per $1.00 spent on platform
```

---

## 3. The Agent Enabling Team

### 3.1 The Enabling Team Model

```
WHAT AN AGENT ENABLING TEAM DOES:

EMBEDDING (40% of time):
├── Join stream-aligned teams for 2-4 weeks at a time
├── Pair with their engineers on agent development
├── Transfer skills: agent debugging, prompt engineering, evaluation
├── Identify patterns to extract into the platform
└── GOAL: Team is self-sufficient after the embedding period.

TEACHING (25% of time):
├── Run "Build Your First Agent" workshop (monthly)
├── Create and maintain agent development tutorials
├── Write "Agent Patterns" internal blog (weekly)
├── Host office hours (2x/week)
└── GOAL: Every engineer can ship a basic agent independently.

TOOLING (20% of time):
├── Build migration tools (existing agent → platform agent)
├── Create agent templates for common patterns
├── Build evaluation harnesses for specific domains
├── Contribute to the shared tool marketplace
└── GOAL: Paved path is 10x easier than DIY.

GOVERNANCE SUPPORT (15% of time):
├── Review agent definitions from stream teams
├── Ensure safety policies are being followed
├── Help teams prepare for compliance audits
├── Flag anti-patterns before they become incidents
└── GOAL: No agent in production without safety review.
```

### 3.2 When Teams Need Enabling

```
SIGNALS THAT A TEAM NEEDS ENABLING:

TECHNICAL SIGNALS:
├── Agent success rate < 80%
├── Agent cost per task > $2.00
├── Time-to-first-agent > 2 weeks
├── Repeated prompt injection incidents
├── Agent is calling wrong tools or hallucinating frequently
└── Team is building their own framework instead of using the platform

ORGANIZATIONAL SIGNALS:
├── Team has asked the same question 3+ times
├── Team is frustrated with platform documentation
├── Team's agent was rejected by safety review 2+ times
├── Team lead says "we'll figure it out ourselves"
└── Team hasn't shipped a new agent in 2+ months

ENABLING RESPONSE:
├── Low severity: Send link to relevant tutorial
├── Medium severity: 1-hour pairing session
├── High severity: 2-week embedding engagement
└── Critical: Full-time embedding until team is self-sufficient
```

---

## 4. Agent Safety & Governance Team

### 4.1 The Safety Team's Operating Model

```
SAFETY-AS-A-SERVICE (NOT SAFETY-AS-A-GATE):

TRADITIONAL SECURITY (anti-pattern):
  "Submit your agent for security review. We'll get back to you
   in 2-4 weeks with a list of things to fix."
  → Teams ship without review. Security is seen as a blocker.

SAFETY-AS-A-SERVICE:
  "Run `agent-safety-check` in your CI pipeline. It catches 90%
   of issues automatically. For the 10% it can't catch, request
   a review — we respond within 24 hours."
  → Teams self-serve. Security is seen as an enabler.

SAFETY TEAM SERVICES:
├── Automated safety scanning (integrated into CI/CD)
├── Prompt safety review (24-hour SLA for HIGH-risk)
├── Red-team exercises (scheduled quarterly per agent)
├── Safety incident response (P0: 15-min response)
├── Compliance evidence collection (automated)
├── Safety training (required quarterly for all agent engineers)
└── Safety policy authoring (version-controlled, collaboratively)
```

### 4.2 The Safety Review SLA

```
SAFETY REVIEW SERVICE LEVELS:

LEVEL 1: AUTOMATED (0 minutes)
├── 90% of safety checks
├── Run by CI/CD pipeline on every PR
├── Catches: hardcoded secrets, known injection patterns,
│           missing safety preamble, PII exposure vectors
└── Blocks merge if violations found.

LEVEL 2: STANDARD REVIEW (24 hours)
├── 8% of safety checks
├── New agent definitions, new tools, prompt changes
├── Human safety engineer reviews
└── Can be fast-tracked with VP approval.

LEVEL 3: DEEP REVIEW (5 business days)
├── 2% of safety checks
├── Agents handling financial transactions, healthcare data,
│   personally identifiable information, or external-facing APIs
├── Full threat model, penetration testing, compliance audit
└── Required before first production deployment.

LEVEL 4: CONTINUOUS (ongoing)
├── All agents in production
├── Automated monitoring for safety violations
├── Quarterly red-team exercises
├── Drift detection (has the agent's behavior changed?)
└── Automated incident response for violations.
```

---

## 5. Organizational Patterns & Anti-Patterns

### 5.1 Patterns That Work

```
PATTERN 1: PLATFORM TEAM FIRST
├── Before teams build agents, build the platform
├── Minimum viable platform: SDK + deploy pipeline + safety
├── Then onboard teams one at a time (design partners)
└── Works when: Organization is just starting with agents.

PATTERN 2: FEDERATION
├── Each business unit has its own platform team
├── Central team provides: safety, A2A gateway, shared tools
├── BU teams provide: domain-specific platforms, tools, agents
└── Works when: Organization is large (500+ engineers).

PATTERN 3: PLATFORM EVOLUTION
├── Start with an enabling team (help teams build agents)
├── Extract common patterns into a platform
├── Transition enabling team to platform team
└── Works when: Teams are already building agents independently.

PATTERN 4: SAFETY-EMBEDDED
├── Safety engineer rotates through agent teams (2 weeks each)
├── Safety is built into the agent during development
├── No separate "security review" phase — it's continuous
└── Works when: Safety is a high organizational priority.

PATTERN 5: AGENT GUILD
├── Cross-team community of agent engineers
├── Meets biweekly: demos, patterns, problems
├── Maintains agent engineering best-practices wiki
├── Reviews major agent architecture decisions
└── Works when: Organization has 10+ teams building agents.
```

### 5.2 Anti-Patterns That Fail

```
ANTI-PATTERN 1: THE IVORY TOWER PLATFORM
├── Platform team builds for 12 months without users
├── Releases "perfect" platform that fits nobody's needs
├── Teams have already built their own solutions
└── FIX: Design partners from Day 1. Ship in weeks, not months.

ANTI-PATTERN 2: THE WILD WEST
├── Every team builds agents however they want
├── 12 different frameworks, 0 shared safety
├── Duplicated effort, inconsistent quality, regulatory risk
└── FIX: Paved path that's 10x easier. Executive mandate if needed.

ANTI-PATTERN 3: SAFETY AS THE LAST STEP
├── Teams build agents, THEN submit for safety review
├── Review finds fundamental issues that require rewrites
├── Teams resent safety team. Safety team resents teams.
└── FIX: Safety embedded from Day 1. Automated checks in CI.

ANTI-PATTERN 4: THE SUPER-TEAM
├── One "Agent Center of Excellence" builds all agents
├── Becomes bottleneck. 50 teams waiting for 1 team.
├── Loses domain expertise (CoE doesn't know procurement)
└── FIX: Platform + enabling team. Stream teams build their own.

ANTI-PATTERN 5: PLATFORM NIH (Not Invented Here)
├── Platform team builds everything from scratch
├── Custom agent loop, custom memory stores, custom everything
├── 80% of effort on undifferentiated heavy lifting
└── FIX: Compose OSS. MCP for tools. LangGraph for orchestration.
    Build only the differentiating layer.
```

---

## 6. The Principal's Role in Organizational Design

```
WHAT A PRINCIPAL DOES DIFFERENTLY:

SENIOR ENGINEER:
├── Focus: "How do I build this agent well?"
└── Scope: One agent, one team.

PRINCIPAL ENGINEER:
├── Focus: "How do I structure the organization so 50 teams
│           build agents well?"
└── Scope: Organization design, platform strategy, adoption.

PRINCIPAL'S ORGANIZATIONAL RESPONSIBILITIES:
├── 1. Propose team structures that maximize agent development flow
├── 2. Advocate for platform team before agent sprawl begins
├── 3. Design the interaction model between platform and stream teams
├── 4. Establish the Agent Guild and drive its agenda
├── 5. Mentor enabling team engineers on effective embedding
├── 6. Bridge between engineering, product, and executive priorities
├── 7. Write the organizational design RFC that leadership approves
└── 8. Course-correct when the org drifts toward anti-patterns

THE PRINCIPAL'S ORGANIZATIONAL TOOLS:
├── Architecture Decision Records (ADRs) for team structures
├── RFCs for organizational changes
├── Team health surveys (quarterly)
├── Adoption dashboards (real-time)
├── Quarterly org reviews with VP Engineering
└── "State of Agents" annual report
```

---

## 7. Systems to Build

1. **Agent Team Maturity Assessment** — A framework for evaluating where each team is on their agent journey (Aware → Evaluating → Piloting → Production → Champion). Used to target enabling team resources and identify teams at risk of churning.

2. **Agent Guild Platform** — Internal wiki + meeting cadence + Slack channel for the cross-team agent engineering community. Includes best-practice registry, architecture decision log, and demo schedule.

3. **Platform Adoption Dashboard** — Real-time dashboard showing adoption funnel, team satisfaction, time-to-first-agent, and platform health. Used by platform team and leadership to track organizational capability.

---

## References

- Chapter 330: Agent Platform Engineering — platform team operating model
- Chapter 343: The Business of Agents — adoption strategy
- [Team Topologies (Skelton & Pais)](https://teamtopologies.com) — the foundational book
- [Conway's Law](https://www.melconway.com/Home/Conways_Law.html) — original paper
- [Staff Engineer (Larson)](https://staffeng.com) — organizational leadership patterns
