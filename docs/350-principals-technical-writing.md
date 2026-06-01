# 350 — The Principal's Technical Writing: Influence Through Written Artifacts

**One-line definition.** Technical writing at the Principal level is the craft of influencing organizational direction through written artifacts — RFCs, design docs, Architecture Decision Records (ADRs), strategy memos, postmortems, and internal publications — because a Principal who can't write clearly is a Principal whose ideas will never ship.

**Why this chapter exists.** Writing is the Principal's highest-leverage activity. A well-written RFC influences 50+ engineers for years. A poorly written one is ignored. A strategy memo that lands with the CTO can unlock $500K in funding. One that doesn't lands in the trash. Technical writing is not a "soft skill" — it is the mechanism through which Principal-level influence operates.

---

## 1. The Principal's Writing Portfolio

### 1.1 The Six Artifacts Every Principal Must Master

```
1. THE ARCHITECTURE DECISION RECORD (ADR)
   Purpose: Document a specific architectural choice and its rationale.
   Audience: Current and future engineers on the team.
   Length: 1-2 pages.
   Frequency: 1-3 per month.
   Impact: Prevents re-litigating decisions. Builds organizational memory.

2. THE RFC (REQUEST FOR COMMENTS)
   Purpose: Propose a significant change and gather organization-wide feedback.
   Audience: Senior+ engineers across multiple teams.
   Length: 3-8 pages.
   Frequency: 1-2 per quarter.
   Impact: Socializes major decisions. Builds consensus before execution.

3. THE DESIGN DOC
   Purpose: Detailed technical specification for a system to be built.
   Audience: Engineers who will implement and maintain the system.
   Length: 5-15 pages.
   Frequency: 1 per major system.
   Impact: Aligns implementers. Identifies risks before coding starts.

4. THE STRATEGY MEMO
   Purpose: Propose a direction, investment, or organizational change.
   Audience: VP, CTO, and executive leadership.
   Length: 1-3 pages.
   Frequency: 1-2 per year.
   Impact: Unlocks budget, headcount, and organizational support.

5. THE POSTMORTEM
   Purpose: Analyze a production incident and drive systemic improvements.
   Audience: Engineering organization.
   Length: 2-4 pages.
   Frequency: After every significant incident.
   Impact: Prevents recurrence. Builds reliability culture.

6. THE TECH TALK / INTERNAL BLOG
   Purpose: Share knowledge, patterns, and lessons learned.
   Audience: Engineering organization (all levels).
   Length: 5-10 min read.
   Frequency: 1 per quarter.
   Impact: Establishes thought leadership. Multiplies knowledge.
```

### 1.2 The Writing-Power Law

```
THE PRINCIPAL'S WRITING ROI:

Write an ADR once → Read by 50 engineers over 3 years.
  2 hours writing → 50+ hours of meetings avoided.

Write an RFC once → Feedback from 20 engineers → Better decision.
  8 hours writing → Prevents 6 months of wrong-direction work.

Write a strategy memo once → CTO approves $500K budget.
  4 hours writing → Platform gets funded.

Write a postmortem once → Prevention system implemented.
  3 hours writing → Incident class never recurs.

Write a blog post once → 200 engineers learn the pattern.
  2 hours writing → Pattern spreads without 1:1 teaching.

THE PRINCIPAL'S WRITING MATH:
  19 hours of writing per quarter → Thousands of hours of impact.
  That's ~2.5 days per quarter. The highest-leverage 2.5 days you'll spend.
```

---

## 2. The Architecture Decision Record (ADR)

### 2.1 ADR Format

```markdown
# ADR-0042: Model Routing Strategy

**Status:** Accepted  
**Date:** 2026-05-15  
**Author:** Principal Agentic AI Engineer  
**Stakeholders:** Platform Team, Cost Engineering, Agent Teams

## Context

We need to decide how agents select which LLM to use for each
inference call. Currently, each agent hardcodes a model (usually
Claude Sonnet). This results in:
- Overpaying: 60% of calls are simple (extraction, summarization)
  that Haiku handles fine at 1/3 the cost.
- No fallback: If Anthropic is down, agents fail.
- No optimization: Agents can't learn which model works best.

## Decision

We will implement a 3-tier model router with automatic fallback:

```
Request → Haiku (attempt 1, $0.001/Ktok)
        → If low confidence → Sonnet (attempt, $0.003/Ktok)
        → If timeout/5xx → OpenAI GPT-4o (fallback)
        → If Opus-level reasoning needed → Opus (explicit opt-in)
```

The router is a library, not a service (in-process, no network hop).

## Alternatives Considered

### A. Centralized routing service
- Pros: Single point of optimization, easy to update.
- Cons: Adds 50-200ms latency per call. SPOF. Overkill for v1.
- Rejected: Latency cost > optimization benefit at current scale.

### B. Per-agent hardcoded model (status quo)
- Pros: No engineering work.
- Cons: No cost optimization. No fallback. No learning.
- Rejected: Cost is too high. $14K/month on avoidable premium calls.

### C. In-process router library (SELECTED)
- Pros: Zero added latency. No SPOF. Easy to deploy (just import).
- Cons: Harder to update globally. Requires agent redeployment.
- Mitigation: Router config is a separate artifact, deployed independently.
  Agents fetch latest config on startup.

## Consequences

**Positive:**
- Estimated 40-55% reduction in LLM costs ($5.6K-$7.7K/month saved).
- Automatic provider failover improves reliability.
- Confidence-based routing improves quality on hard tasks.

**Negative:**
- Agents must be redeployed to get router updates (mitigated by
  config separation).
- Added complexity to the agent initialization path.
- Router heuristics need tuning over time.

**Follow-up Actions:**
- [ ] Implement router library (2 weeks, Platform Team)
- [ ] Run A/B test: router vs hardcoded Sonnet (1 week)
- [ ] Publish cost savings dashboard
- [ ] Review router configuration monthly
```

### 2.2 ADR Writing Rules

```
1. ADRs are IMMUTABLE. Once accepted, don't edit. Supersede with a new ADR.
   → ADR-0056: "Supersedes ADR-0042. We now use a centralized routing
      service because latency concerns proved unfounded (measured < 5ms)."

2. ADRs state the DECISION, not just the options.
   → Bad: "We discussed three options for model routing."
   → Good: "We will implement an in-process router library."

3. ADRs explain WHY, not just WHAT.
   → Bad: "We chose option C."
   → Good: "We chose option C because it eliminates the latency concern
      while preserving the cost savings. At our scale (1.2M calls/month),
      even 50ms of added latency per call accumulates to 16.7 hours of
      user waiting per month."

4. ADRs acknowledge CONSEQUENCES, not just benefits.
   → Every decision has downsides. Naming them builds trust.
   → "This will make X harder. We accept that because Y is more important."

5. ADRs are SHORT. 1-2 pages.
   → If an ADR needs 5 pages, it should be an RFC instead.
```

---

## 3. The RFC (Request for Comments)

### 3.1 RFC Structure

```markdown
# RFC-0012: Agent Platform — Centralized Agent Definition & Deployment

**Status:** In Review (comments due 2026-06-01)  
**Author:** Principal Agentic AI Engineer  
**Reviewers:** Platform Team, Security, Agent Teams (wide)

## TL;DR (for executives)

Currently, 12 teams build agents in 5 different ways with inconsistent
safety and cost practices. We propose a shared platform that standardizes
agent creation (5-line SDK), deployment (one command), and operation
(unified observability). Five design-partner teams are committed.
Platform pays for itself in 4 months through duplicate-engineering
elimination alone.

## Problem Statement

[1-2 paragraphs on what's broken and why it matters now.]

## Proposed Solution

[2-3 paragraphs on what we'll build. Include a simple architecture diagram.]

## Design Details

### Agent Definition Model
[How agents are defined. YAML schema. Examples.]

### SDK Design
[The 5-line developer experience. Code snippet.]

### Deployment Pipeline
[How agents go from definition → eval → canary → production.]

### Safety Integration
[How safety policies are enforced. Policy-as-code model.]

## Migration Plan

[How existing teams migrate. Strangler fig approach. Timeline.]

## Rollout Strategy

Phase 1 (Month 1-2): 3 design partner teams.
Phase 2 (Month 3-4): 10 teams. Self-service onboarding.
Phase 3 (Month 5-6): All teams. Mandate with sunset.

## Alternatives Considered

[2-3 alternatives with trade-off analysis.]

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Low adoption | Medium | High | Design partners, paved path, exec support |
| Platform becomes bottleneck | Low | High | Self-service design, enabling team |
| LLM cost overrun | Medium | Medium | Budget caps, cost visibility, auto-routing |

## Open Questions

1. Should the SDK be Python-only or also TypeScript?
   → Leaning Python-only for v1. TS teams can use REST API.

2. Should we mandate migration or incentivize it?
   → Incentivize first (paved path). Mandate only if needed.

3. Who pays for LLM costs — platform team or agent teams?
   → Agent teams pay (cost center ownership). Platform provides
     cost optimization (shared savings model).

## Requested Feedback

- Security: Are there safety concerns with the centralized definition model?
- Agent Teams: Does the SDK design work for your use cases?
- Infrastructure: Does the deployment model fit our K8s strategy?
```

### 3.2 RFC Best Practices

```
BEFORE WRITING THE RFC:
├── Socialize the idea with key stakeholders 1:1 first.
│   → If the CTO hears about your RFC for the first time when
│     reading it, you've already failed.
├── Recruit 2-3 design partners who are excited about the idea.
│   → RFCs with named supporters are 10x more likely to succeed.
└── Time the RFC for when the organization is ready.
    → Don't propose a major platform investment during a hiring freeze.

WHILE WRITING THE RFC:
├── Write the TL;DR LAST, after you've crystallized your thinking.
├── Every claim needs evidence. "Teams are duplicating work" →
│   "We found 5 teams independently building safety layers, each
│    taking 3-6 weeks. Combined cost: ~$95K in engineering time."
├── Use simple diagrams. ASCII art > no diagram. Boxes and arrows > prose.
├── Address the elephant: name the biggest objection and refute it.
└── Keep it SHORT. Nobody reads 20-page RFCs. 5 pages max.

AFTER PUBLISHING THE RFC:
├── Set a clear comment deadline (1-2 weeks).
├── Respond to every substantive comment within 24 hours.
├── Host an RFC discussion meeting (30 min, optional attendance).
├── Revise based on feedback. Publish v2 with a change summary.
└── After acceptance: Publish implementation plan with dates and owners.
```

---

## 4. The Strategy Memo

### 4.1 The Memo That Gets Funded

```markdown
# MEMO: Agent Platform Investment Proposal

**To:** CTO, VP Engineering  
**From:** Principal Agentic AI Engineer  
**Date:** 2026-05-27  

## The Situation

12 teams are building AI agents. Each is independently solving safety,
cost management, and monitoring — an estimated $1.2M/year in duplicated
effort. More critically, inconsistent safety practices create regulatory
risk as we expand into healthcare and finance.

## The Proposal

A 3-person platform engineering team building a shared agent platform:
- Standardized agent creation (5-line SDK)
- Built-in safety (policy-as-code, automated enforcement)
- Automatic cost optimization (model routing, 40-55% savings)
- Unified observability (every team sees what every other team learned)

## The Numbers

| | Year 1 | Year 2 | Year 3 |
|---|--------|--------|--------|
| Platform team cost | $420K | $350K | $300K |
| Infrastructure | $96K | $144K | $216K |
| LLM spend (net new) | $176K | $528K | $1.2M |
| Duplicate-eng eliminated | ($1.2M) | ($1.5M) | ($1.8M) |
| Labor savings (agent tasks) | ($2.5M) | ($5.6M) | ($8.2M) |
| **Net** | **($3.0M)** | **($6.1M)** | **($8.5M)** |

Payback: 4 months. 3-year ROI: 8.4:1.

## The Ask

- $500K annual budget (3 FTEs + infrastructure)
- Executive sponsorship for adoption mandate (Month 6+)
- Security and compliance review prioritized (4-week SLA)

## The Risk of NOT Doing This

- Competitors (3 of our top 5) have agent platforms. They're shipping
  agents 10x faster than we are.
- Regulator scrutiny of AI increases every quarter. Inconsistent safety
  practices across teams are a compliance liability.
- Our best agent engineers are frustrated by the lack of shared
  infrastructure. Retention risk is real.

## Next Steps

1. Approve budget by June 15 for Q3 start.
2. I'll return in 90 days with: 3 design-partner teams live, cost
   savings data, and a 12-month rollout plan.
```

### 4.2 Strategy Memo Rules

```
1. LEAD WITH THE NUMBERS.
   → Executives read the financial section first.
   → If the numbers don't work, nothing else matters.
   → If the numbers DO work, put them on page 1.

2. NAME THE RISK OF INACTION.
   → "We could save $3M" is good.
   → "Competitors are shipping 10x faster and we're losing talent"
     is better.
   → Fear of loss > hope of gain (psychologically). Use both.

3. MAKE A SPECIFIC ASK.
   → Bad: "We need to invest in agent infrastructure."
   → Good: "$500K, 3 FTEs, decision by June 15."

4. PROMISE A CHECKPOINT.
   → "I'll return in 90 days with data."
   → Reduces risk for the approver. They can say yes knowing
     there's a checkpoint to course-correct.

5. ONE PAGE IF POSSIBLE. THREE MAX.
   → If your strategy memo is 10 pages, you haven't thought
     about it enough. The best thinking is concise.
```

---

## 5. The Postmortem

### 5.1 Blameless Postmortem Template

```markdown
# Postmortem: Agent Cost Spike — May 24, 2026

**Severity:** P1 (cost anomaly, no user impact)  
**Date of Incident:** 2026-05-24 14:32-15:47 UTC (75 minutes)  
**Postmortem Author:** Principal Agentic AI Engineer  
**Status:** Final

## Summary

The model router configuration was accidentally deployed with an empty
fallback chain, causing all agent calls to route directly to Claude Opus
(instead of the normal Haiku→Sonnet→Opus cascade). This caused LLM costs
to spike 12x (from $47/minute to $564/minute) for 75 minutes.
No user impact. $38,700 in unexpected LLM costs.

## Timeline (UTC)

- **14:28** — Engineer merges router config PR #1247 ("add Gemini fallback")
- **14:29** — CI/CD deploys config to production
- **14:32** — Router starts routing 100% of traffic to Opus
- **14:38** — Cost monitoring detects anomaly (6 minutes to detect)
- **14:41** — On-call acknowledges page (3 minutes to respond)
- **14:45** — On-call identifies cause: empty fallback chain in config
- **14:52** — Rollback PR #1248 created and merged
- **14:55** — Config rolled back. Costs return to normal.
- **15:47** — Post-incident: verify all agent costs normal, no backlog.

## Root Cause

The router config YAML had a validation rule: "if primary provider is set,
fallback chain must contain at least 1 entry." The merged PR set primary
provider to "anthropic" but accidentally deleted the fallback chain
entries (merge conflict resolved incorrectly). The validation DID catch
this, but the validation step was skipped in CI due to a misconfigured
workflow condition (`if: github.event_name == 'push'` instead of
`if: always()`).

## What Went Well

- Cost anomaly detection caught the spike within 6 minutes.
- On-call responded within 3 minutes.
- Rollback was clean and took 8 minutes.
- No user impact (agents were still functioning, just expensive).

## What Went Poorly

- Router config validation was silently skipped in CI.
- Merge conflict resolution wasn't reviewed by a second engineer.
- The cost spike was $38,700 — a per-task cost cap would have
  limited damage to ~$2,000.

## Action Items

| # | Action | Owner | Due |
|---|--------|-------|-----|
| 1 | Fix CI workflow condition so validation never skips | Platform | May 26 |
| 2 | Add per-task cost cap ($10 hard limit) | Platform | May 28 |
| 3 | Require 2 reviewers for router config changes | Platform | May 26 |
| 4 | Add merge-conflict detection to CI (block if unresolved) | DevEx | Jun 1 |
| 5 | Run postmortem review with all agent teams | Author | May 30 |
```

### 5.2 Postmortem Rules

```
1. BLAMELESS.
   → "The engineer made a mistake" → WRONG.
   → "The system allowed a mistake to reach production" → CORRECT.
   → Every action item should be a SYSTEM improvement, not a person fix.

2. TIMELINE IS REQUIRED.
   → Minute-by-minute. Shows detection time, response time, recovery time.
   → These become your reliability metrics.

3. "WHAT WENT WELL" IS AS IMPORTANT AS "WHAT WENT POORLY."
   → If every postmortem is negative, people dread writing them.
   → Celebrate what worked. It reinforces good practices.

4. ACTION ITEMS MUST BE SPECIFIC.
   → Bad: "Improve router safety."
   → Good: "Add per-task cost cap ($10 hard limit). Owner: Platform. Due: May 28."

5. BROADLY SHARED.
   → Postmortems are organizational learning, not team secrets.
   → Every team should read every postmortem.
```

---

## 6. The Principal's Writing Toolkit

### 6.1 Writing Rules

```
1. WRITE THE CONCLUSION FIRST.
   → If the reader stops after paragraph 1, they should know your
     recommendation, the key evidence, and the ask.
   → Everything after paragraph 1 is support for readers who want detail.

2. USE SPECIFIC NUMBERS, NOT ADJECTIVES.
   → "Significant cost savings" → "47% cost reduction ($143K/year)."
   → "Fast deployment" → "Time-to-first-agent: 1.8 days (from 8 weeks)."
   → "High adoption" → "23 teams, 87 agents in production."
   → Numbers are trust. Adjectives are hand-waving.

3. EVERY CLAIM NEEDS EVIDENCE.
   → "Teams are duplicating work." → "We found 5 teams building safety
     layers independently. Direct observation, May 2026."
   → "The platform is faster." → "Benchmark: platform agent shipped in
     4.2 hours vs 8.6 days DIY. 10-trial average, p < 0.01."

4. ADDRESS THE STRONGEST OBJECTION.
   → If there's an obvious argument against your proposal, name it
     and refute it. If you don't, readers will think you missed it.
   → "The obvious concern is lock-in. We address this by..."

5. DELETE 30% OF YOUR FIRST DRAFT.
   → Write the draft. Then delete every sentence that doesn't
     earn its place. Most first drafts are 30% longer than needed.
   → Hemingway: "If I had more time, I would have written a shorter letter."

6. USE SIMPLE WORDS.
   → "Utilize" → "use." "Facilitate" → "help." "Implement" → "build."
   → Write at a 9th-grade reading level. Smart people appreciate clarity.
   → Complex ideas deserve simple language. Complex language hides weak ideas.

7. ONE IDEA PER PARAGRAPH.
   → First sentence states the idea. Rest of paragraph supports it.
   → If a paragraph has 3 ideas, it should be 3 paragraphs.

8. DIAGRAMS, NOT PARAGRAPHS FOR STRUCTURE.
   → ASCII architecture diagram > 3 paragraphs describing architecture.
   → Table > comma-separated list in prose.
   → Code snippet > English description of code.
```

### 6.2 The Review Process

```
BEFORE YOU PUBLISH ANYTHING:

1. Write the first draft. Don't edit while writing.
2. Wait at least 2 hours (ideally overnight). Come back fresh.
3. Self-edit: delete 30%. Strengthen numbers. Clarify ideas.
   Read it out loud. If you stumble, rewrite.
4. Ask ONE trusted reviewer to read it.
   → Question: "If you disagreed with this, what would your
     strongest argument be?" (strengthen that section)
   → Question: "What question do you still have after reading?"
     (fill the gap)
5. Revise based on feedback.
6. Publish.

THE REVIEWER YOU NEED BY ARTIFACT:
├── ADR: Senior engineer who will inherit the system.
├── RFC: Staff+ engineer from a DIFFERENT team (no bias).
├── Strategy Memo: Product manager or engineering manager
│   (they speak "executive" better than you do).
├── Postmortem: On-call engineer who wasn't involved (fresh eyes).
└── Blog Post: Junior engineer (if they understand it, anyone can).
```

---

## 7. The Principal's Writing Cadence

```
QUARTERLY WRITING PLAN:

MONTH 1:
├── Week 1: Review and update stale ADRs.
├── Week 2: Write 1 ADR (current architectural decision).
├── Week 3: Start RFC draft (major proposal for the quarter).
└── Week 4: Publish RFC. Begin collecting feedback.

MONTH 2:
├── Week 1: Respond to RFC feedback. Revise.
├── Week 2: Publish RFC v2. Host discussion.
├── Week 3: Write internal blog post (pattern, lesson, or case study).
└── Week 4: Strategy memo draft (if seeking funding this quarter).

MONTH 3:
├── Week 1: Finalize strategy memo. Submit.
├── Week 2: Postmortem (if incident occurred) or ADR.
├── Week 3: Quarterly "State of Agents" update (for leadership).
└── Week 4: Plan next quarter's writing. Review writing impact.

ANNUAL WRITING OUTPUT (Principal target):
├── 12-20 ADRs
├── 2-4 RFCs
├── 1-2 Strategy Memos
├── 3-6 Postmortems
├── 4 Tech Talks / Blog Posts
└── 1 Annual "State of Agent Platform" Report
```

---

## 8. Systems to Build

1. **ADR Repository** — A Git repository (or docs folder) with a standard ADR template, numbering scheme, and status tracking. Integrated into the engineering workflow so teams naturally write ADRs for significant decisions.

2. **RFC Process** — A documented process with templates, review timelines, discussion forums (Slack channel + meeting), and a decision log. Makes RFCs the default way to propose cross-team changes.

3. **Writing Review Circle** — A group of 3-5 senior engineers who review each other's significant written artifacts before publication. Rotating membership. Builds writing skills across the organization.

---

## References

- Chapter 335: The Principal's System Design Interview — writing architecture under time pressure
- Chapter 343: The Business of Agents — the strategy memo and business case
- [On Writing Well (Zinsser)](https://www.harpercollins.com/products/on-writing-well-william-zinsser) — the classic
- [The Elements of Style (Strunk & White)](https://www.bartleby.com/141/) — brevity and clarity
- [Staff Engineer (Larson)](https://staffeng.com) — writing as a leadership skill
- [Writing for Engineers (Heinemeier Hansson)](https://world.hey.com/dhh/writing-for-engineers-7e5e7a3b) — concise technical writing
