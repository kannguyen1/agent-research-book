# 356 — Agent Incident Communication & Crisis Leadership: The Principal Under Fire

**One-line definition.** Agent incident communication and crisis leadership is the discipline of leading through agent platform incidents — detecting, responding, communicating, and learning — because when an agent causes a $50K billing error or leaks PII to the wrong customer, the organization doesn't look to the LLM provider; they look to the Principal who built the platform.

**Why this chapter exists.** Agent incidents are different from traditional software incidents. A traditional outage means the system is down. An agent incident means the system is running — confidently doing the wrong thing at scale. The blast radius is measured in bad decisions, not downtime minutes. This chapter defines how a Principal leads through the unique crisis profile of agent failures, from the first alert through the postmortem read by the board.

---

## 1. The Anatomy of an Agent Incident

### 1.1 How Agent Incidents Differ

```
TRADITIONAL INCIDENT:
├── System is DOWN → Users can't do things → Obvious. Alerts fire.
├── Root cause: Bad deploy, infrastructure failure, dependency outage.
├── Fix: Roll back, restart, scale up. System returns to known-good state.
├── Blast radius: Downtime minutes. Revenue lost during outage.
└── Communication: "Service is degraded. We're working on it. ETA 30 min."

AGENT INCIDENT:
├── System is RUNNING → Agent is doing wrong things → Subtle. Alerts may NOT fire.
├── Root cause: Prompt drift, model behavior change, data poisoning, emergent behavior.
├── Fix: No "rollback." Kill switch. Then investigate. Fix may take days.
├── Blast radius: Bad decisions × time undetected. Could be hours, could be weeks.
└── Communication: "Agent made incorrect decisions affecting N customers. We've
    disabled the agent. We're assessing impact. Legal has been notified."

KEY DIFFERENCES:
├── Detection lag: Traditional incidents detected in minutes. Agent incidents
│   can go undetected for days. The agent is "working" — just wrongly.
├── Blast radius growth: Traditional incidents have a bounded blast radius.
│   Agent incidents grow linearly with time-undetected. Every minute the
│   agent runs, it makes more wrong decisions.
├── Root cause ambiguity: Traditional root cause is deterministic. Agent root
│   cause is probabilistic. "The model started hallucinating supplier revenue
│   data on 3% of calls." Why? Model update? Prompt shift? Data change?
└── Stakeholder complexity: Traditional incidents involve engineering + ops.
    Agent incidents may involve legal, compliance, PR, customer success,
    and in regulated industries, regulators.
```

### 1.2 The Agent Incident Taxonomy

```yaml
# Agent Incident Taxonomy
incident_types:
  safety:
    severity: "SEV0 — Immediate kill required"
    examples:
      - "Agent sent PII to wrong customer"
      - "Agent executed destructive action without approval"
      - "Agent bypassed safety guardrail (prompt injection)"
    response: "Kill switch → Legal → Customer notification → Regulator if required"
    
  correctness:
    severity: "SEV1 — Kill or constrain"
    examples:
      - "Agent generating incorrect financial data in reports"
      - "Agent hallucinating supplier information in procurement"
      - "Agent making systematically wrong decisions (accuracy < 80%)"
    response: "Constrain or kill → Impact assessment → Customer notification if material"
    
  cost:
    severity: "SEV2 — Investigate and fix"
    examples:
      - "Agent cost per task spiked 5x (model routing failure)"
      - "Agent stuck in infinite loop consuming tokens"
      - "Agent making unnecessarily expensive model calls"
    response: "Constrain → Root cause → Fix → No customer notification (internal)"
    
  reliability:
    severity: "SEV2 — Investigate and fix"
    examples:
      - "Agent timeout rate jumped from 0.3% to 8%"
      - "Agent task completion rate dropped below SLA"
      - "Agent provider failover loop causing degraded performance"
    response: "Investigate → Fix or rollback → Monitor"
    
  emergent_behavior:
    severity: "SEV1 or SEV2 depending on impact"
    examples:
      - "Agent developed unexpected negotiation strategy (too aggressive)"
      - "Agent started refusing certain valid tasks (learned avoidance)"
      - "Agent's tone shifted from professional to casual (prompt drift)"
    response: "Constrain → Analyze → Retrain or adjust prompts → Monitor"
```

---

## 2. The Incident Response Protocol

### 2.1 The Agent Kill Switch

```python
class AgentKillSwitch:
    """Immediate agent containment. Must work in < 30 seconds."""
    
    LEVELS = {
        "agent": "Kill one agent instance. Others unaffected.",
        "agent_type": "Kill all agents of this type. (e.g., all procurement agents)",
        "team": "Kill all agents for a team.",
        "capability": "Kill a capability across all agents. (e.g., disable 'send_email' tool)",
        "platform": "Kill ALL agents. Platform-wide emergency stop.",
    }
    
    def execute(self, level: str, target: str, reason: str) -> dict:
        """
        Execute a kill at the specified level.
        
        Platform-wide kill must work even if:
        - The control plane is degraded
        - The database is slow
        - The message queue is backed up
        
        Kill switches must be:
        - Independent of the agent runtime (separate process, separate infra)
        - Tested monthly (yes, actually kill a test agent in production)
        - Accessible to on-call without code changes (CLI, dashboard, Slack command)
        - Audited (every kill is logged with who, what, why, when)
        """
        if level not in self.LEVELS:
            raise ValueError(f"Invalid kill level: {level}")
        
        self._log_kill(level, target, reason)
        self._execute_kill(level, target)
        self._notify_oncall(level, target, reason)
        
        return {
            "status": "executed",
            "level": level,
            "target": target,
            "timestamp": self._now(),
            "incident_id": self._create_incident(),
        }
    
    def monthly_kill_test(self) -> bool:
        """Verify all kill switches work. Production test on a canary agent."""
        test_agent = "canary-kill-test-agent"
        
        for level in self.LEVELS:
            self.execute(level, test_agent, "Monthly kill switch test")
            
            # Verify agent actually stopped
            assert not self._is_agent_running(test_agent), \
                f"Kill switch FAILED at level: {level}"
            
            # Restore test agent
            self._restore(test_agent)
        
        return True
```

### 2.2 The Incident Commander Role

```
INCIDENT COMMANDER CHECKLIST (first 15 minutes):

MINUTE 0-5: DETECT & ACKNOWLEDGE
├── [ ] Acknowledge the alert. "I'm on it. I'm the IC."
├── [ ] Assess severity: SEV0 (safety/legal), SEV1 (correctness), SEV2 (cost/reliability)
├── [ ] If SEV0: Execute kill switch IMMEDIATELY. Don't wait for confirmation.
│       "An agent might be sending PII to the wrong customer."
│       → Kill first. Ask questions later.
├── [ ] Open incident channel (#incident-YYYY-MM-DD)
└── [ ] Page additional responders if needed (safety, legal, PR)

MINUTE 5-15: CONTAIN
├── [ ] Confirm kill/constrain action completed successfully
├── [ ] Verify: is the agent actually stopped? Don't trust the dashboard.
│       Check agent logs. Check tool execution logs. Check downstream systems.
├── [ ] Estimate blast radius:
│       - How long was the agent running in degraded state?
│       - How many tasks were affected?
│       - How many customers/users impacted?
│       - What data was involved? (PII? Financial? Regulatory?)
├── [ ] If PII/Financial/Regulatory data exposed → Notify Legal immediately.
└── [ ] Draft initial status update (internal). Be honest about what you know
        and what you don't.

MINUTE 15-30: COMMUNICATE
├── [ ] Internal status post: what happened, what we're doing, ETA for next update
├── [ ] If customer-impacting: Notify Customer Success. They handle customer comms.
├── [ ] If SEV0: Escalate to VP Engineering. "This is a SEV0. Here's what we know."
└── [ ] Set 30-minute update cadence. "Next update at [time]."

MINUTE 30-60: INVESTIGATE
├── [ ] Start timeline: what changed recently? (deploys, model updates, data changes)
├── [ ] Gather evidence: agent traces, LLM responses, tool execution logs
├── [ ] Form initial hypothesis. "Model behavior changed after provider update at 14:00."
└── [ ] Assign investigation streams: one person on root cause, one on impact assessment
```

### 2.3 The Communication Templates

```
INITIAL INCIDENT POST (internal, first 15 minutes):

"""
🚨 INCIDENT: Agent platform — [Brief description]

SEVERITY: SEV[0/1/2]
INCIDENT COMMANDER: [Name]
STARTED: [Time]

WHAT WE KNOW:
- [Fact 1]
- [Fact 2]
- [What we DON'T know yet]

WHAT WE'VE DONE:
- [Action 1: Kill switch executed for X agents]
- [Action 2: Legal notified]
- [Action 3: Impact assessment in progress]

NEXT UPDATE: [Time] (30 minutes from now)

#incident-active
"""

STATUS UPDATE (every 30 minutes):

"""
📊 INCIDENT UPDATE #[N] — [Time]

CURRENT STATUS: [Investigating / Containing / Fixing / Monitoring]

NEW SINCE LAST UPDATE:
- [New finding 1]
- [New finding 2]

BLAST RADIUS:
- Tasks affected: [N]
- Customers impacted: [N] (or "Assessing")
- Duration of degradation: [X] hours

NEXT STEPS:
- [Action 1 — owner, ETA]
- [Action 2 — owner, ETA]

IS THE AGENT STILL RUNNING? [Yes — constrained / No — killed at HH:MM]

NEXT UPDATE: [Time]
"""

CUSTOMER COMMUNICATION (via Customer Success, for SEV0/SEV1):

"""
We identified an issue with [agent name] that may have affected [describe impact
in plain language, no jargon]. We have disabled the agent and are investigating.

What this means for you: [Concrete impact. "3 reports generated between 2pm-4pm
may contain incorrect supplier names."]

What we're doing: [Actions taken. "We've disabled the agent, identified affected
reports, and are preparing corrected versions. You will receive corrected reports
by [time]."]

What you need to do: [If anything. "No action needed." or "Please discard reports
generated between 2pm-4pm today."]

We will update you by [time]. If you have questions, contact [person/channel].
"""

RESOLVED POST:

"""
✅ RESOLVED: Agent platform incident — [Brief]

DURATION: [Start time] → [End time] ([X] hours [Y] minutes)

ROOT CAUSE:
[1-2 sentences. No jargon. An executive should understand this.]

IMPACT:
- [N] tasks affected (X% of total)
- [N] customers impacted
- [N] agents killed or constrained

WHAT WE LEARNED:
- [Lesson 1 that will change how we operate]
- [Lesson 2 that will change the platform]

POSTMORTEM: Scheduled for [date]. Findings will be shared.
QUESTIONS: #agent-platform or [IC name]

#incident-resolved
"""
```

---

## 3. Crisis Leadership

### 3.1 The Principal's Role During Crisis

```
WHAT CRISIS LEADERSHIP LOOKS LIKE:

BEFORE THE CRISIS (this is where you earn your salary):
├── Kill switches are tested monthly. You KNOW they work.
├── On-call runbooks are written, practiced, and updated.
├── The team has done incident drills. SEV0, SEV1, SEV2 scenarios.
├── Communication templates exist. Nobody writes from scratch during an incident.
├── Legal, PR, and Customer Success know the agent platform. You briefed them.
├── Escalation paths are clear. Everyone knows who to call for what.
└── The team trusts each other. Incidents are blameless. Focus is on resolution.

DURING THE CRISIS:
├── You are calm. Panic is contagious. Your calm is also contagious.
├── You make fast decisions with incomplete information.
│   "We don't know if PII leaked. Kill the agent anyway. Find out later."
├── You protect the team. Handle exec escalations yourself.
│   "VP is asking for an update. I'll handle it. You focus on finding root cause."
├── You communicate clearly. No hedging. No hiding.
│   "Here's what we know. Here's what we don't. Here's when you'll hear next."
├── You don't rush the root cause. "Unknown" is an acceptable answer in hour 1.
│   "We're still investigating. Current hypothesis is a model behavior change.
│    We'll have more in 30 minutes."
└── You know when to escalate. SEV0 → VP immediately. Legal issue → Legal immediately.
    Don't wait to have all the answers. Escalate early.

AFTER THE CRISIS:
├── You lead the blameless postmortem. Focus on systems, not people.
├── You ensure action items are tracked, owned, and completed.
├── You share learnings broadly. One team's incident is every team's lesson.
├── You follow up on customer impact. Were affected customers made whole?
├── You update runbooks, kill switches, and monitoring based on findings.
└── You check on the team. Incidents are stressful. People matter more than systems.
```

### 3.2 The Incident Decision Framework

```
DECISIONS YOU'LL FACE DURING AN INCIDENT:

1. KILL vs CONSTRAIN?
   ├── SEV0 (safety, PII, legal): KILL. Always kill. Immediately.
   ├── SEV1 (correctness): Kill if blast radius is growing. Constrain if contained.
   ├── SEV2 (cost, reliability): Constrain. Fix without disrupting users.
   └── WHEN IN DOUBT, KILL. A dead agent does no more damage. You can always restore it.

2. COMMUNICATE NOW vs WAIT FOR MORE INFO?
   ├── "No update" is worse than "we don't know yet."
   ├── If the next update time arrives and you have nothing new, say:
   │   "Still investigating. No new findings. Next update in 30 minutes."
   ├── Don't wait for the full picture to communicate. Communicate what you know now.
   └── Exception: Legal may ask you to delay external comms. Follow their guidance.

3. WAKE SOMEONE UP vs WAIT UNTIL MORNING?
   ├── SEV0: Wake them up. Always.
   ├── SEV1 with customer impact: Wake them up.
   ├── SEV1 internal only: Your call. Err on the side of waking.
   ├── SEV2: Wait until morning.
   └── Rule: If you're wondering whether to wake someone, you probably should.

4. ASSIGN BLAME vs FOCUS ON FIX?
   ├── Never assign blame during an incident. Period.
   ├── "Who made this change?" → Wrong question.
   ├── "What changed and how do we fix it?" → Right question.
   ├── Blame shuts down information flow. People hide mistakes.
   └── Save accountability for the postmortem. Even then, focus on systems.

5. OVER-COMMUNICATE vs STAY FOCUSED?
   ├── Default: Over-communicate to stakeholders. Under-distract the responders.
   ├── Stakeholders want to know: "Should I be worried? When will it be fixed?"
   │   Answer those questions. Don't give them technical details.
   ├── Responders need: "Here's the evidence. What's your hypothesis? What do you need?"
   │   Don't interrupt them with stakeholder questions.
   └── IC's job: Filter stakeholder noise. Protect responder focus.
```

---

## 4. The Blameless Postmortem

### 4.1 The Postmortem Template

```markdown
# Incident Postmortem: [Title]
**Date of Incident:** [Date]  
**Date of Postmortem:** [Date]  
**Postmortem Owner:** [Name]  
**Incident Commander:** [Name]  

## Executive Summary
[3-4 sentences. What happened, impact, root cause, key action item.
 Written so a VP can understand it in 60 seconds.]

## Timeline (all times in UTC)
| Time | Event |
|------|-------|
| 14:00 | Model provider deployed update (unknown to us at this time) |
| 14:12 | Agent success rate begins degrading (undetected) |
| 15:30 | Customer reports incorrect data in procurement report |
| 15:34 | On-call acknowledges |
| 15:36 | IC confirms degradation on dashboard, executes kill switch |
| 15:45 | All procurement agents killed. Blast radius contained. |
| 16:00 | Root cause hypothesis: model behavior change |
| 17:30 | Confirmed: provider model update changed output formatting |
| 18:00 | Fix deployed: output parser updated for new format |
| 19:00 | Agents restored. Monitoring confirmed normal behavior. |

## Impact
- **Duration:** 3 hours 48 minutes (14:12 → 18:00)
- **Tasks affected:** 847 (3.2% of daily volume)
- **Customers impacted:** 12 (received reports with potential inaccuracies)
- **Financial impact:** $0 direct. Corrected reports issued within 24 hours.
- **Data exposure:** None. No PII or financial data was involved.

## Root Cause
[Detailed technical explanation of what happened.]

**Why did the model change?** The LLM provider deployed a model update that
changed the output formatting for structured data extraction. Our output parser
expected `{"supplier_name": "..."}` but the updated model produced
`{"name": "...", "type": "supplier"}`. The parser silently returned None, which
the agent interpreted as "no supplier found" and proceeded without supplier data.

## Why Didn't We Detect It Sooner?
1. **No monitoring on output parse success rate.** We monitored agent success
   rate but not the intermediate parse step. The agent didn't "fail" — it
   produced reports with missing data, which looked successful to our metrics.
2. **No semantic validation of agent outputs.** Structural validation passed
   (valid JSON) but semantic validation didn't exist (JSON had wrong schema).
3. **No provider model change alerting.** We didn't subscribe to provider
   update notifications or detect model behavior drift automatically.

## What Went Well
- IC responded within 2 minutes of alert. Kill switch executed within 6 minutes.
- Blast radius was contained quickly. Only 847 tasks affected.
- Corrected reports issued to all 12 customers within 24 hours.
- Team stayed calm. Communication was clear. No blame.

## What Went Poorly
- Detection lag: 1 hour 18 minutes from degradation start to detection.
- Customer found the issue before we did.
- We had no automated defense against model behavior changes.

## Action Items
| # | Action | Owner | Priority | Due |
|---|--------|-------|----------|-----|
| 1 | Add monitoring on output parse success rate | Platform team | P0 | 1 week |
| 2 | Add semantic output validation (schema check) | Platform team | P0 | 2 weeks |
| 3 | Subscribe to provider model update notifications | Platform lead | P0 | This week |
| 4 | Implement model behavior drift detection | Eval team | P1 | 4 weeks |
| 5 | Run incident drill: model behavior change scenario | IC rotation | P1 | 6 weeks |
| 6 | Add output schema validation to agent test suite | Eval team | P1 | 3 weeks |

## Lessons for the Organization
1. **Model providers change behavior without notice.** We must assume they will
   and build defenses: output validation, drift detection, provider monitoring.
2. **"Agent worked" ≠ "Agent worked correctly."** Our success metrics measured
   task completion, not task correctness. We need semantic validation.
3. **Customers are our canaries.** We need to detect issues before customers do.
```

### 4.2 The Postmortem Culture

```
POSTMORTEM RULES:

1. BLAMELESS
   ├── "Why did the system allow this to happen?" NOT "Who caused this?"
   ├── Assume everyone acted with good intent and the information they had.
   ├── If a person made a mistake, ask: "Why was the system set up so one
   │   person's mistake could cause an incident?"
   └── Counter-signal: If someone was reckless or malicious, that's not a
       postmortem issue. That's a management issue. Handle it separately.

2. WRITTEN, NOT JUST VERBAL
   ├── Postmortems are written documents. They live forever.
   ├── New team members read past postmortems to learn the system.
   ├── Executives read postmortems to understand platform risk.
   └── A verbal debrief is NOT a postmortem. Write it down.

3. PUBLISHED BROADLY
   ├── Postmortems are shared with the entire engineering organization.
   ├── Not just the platform team. Not just the agent guild. Everyone.
   ├── "But it might make us look bad." → Transparency builds trust.
   │   Hiding incidents destroys it.
   └── Exception: Security/legal sensitivity may limit distribution.

4. ACTION ITEMS TRACKED TO COMPLETION
   ├── Every action item has an owner and a due date.
   ├── Postmortem owner follows up at 1 week, 1 month, 3 months.
   ├── Action items are reviewed at the next incident review.
   └── Uncompleted action items are escalated. "Why isn't this done?"

5. POSTMORTEMS ARE LIVING DOCUMENTS
   ├── Update the postmortem if new information emerges.
   ├── Link to related postmortems. Patterns emerge over time.
   ├── "This is the 3rd model behavior change incident this year."
   │   → Now it's a systemic issue, not a one-off.
   └── Quarterly: review all postmortems. Identify systemic patterns.
```

---

## 5. Building Crisis Readiness

### 5.1 The Incident Drill Program

```
INCIDENT DRILL SCHEDULE (simulate, don't wait for real incidents):

MONTHLY: Kill Switch Test
├── Kill a canary agent in production.
├── Verify: agent stops within 30 seconds? All levels work?
├── Verify: alerts fire? on-call notified?
├── Restore canary agent.
└── Timebox: 15 minutes.

QUARTERLY: Tabletop Exercise
├── Scenario: "An agent has been hallucinating financial data for 3 hours.
│   A customer just reported it. Go."
├── Team walks through the response without touching production.
├── IC calls out actions. Team discusses decisions.
├── Identify gaps: "We don't have a runbook for this." → Create one.
└── Timebox: 60 minutes.

BIANNUAL: Full Production Drill
├── Scenario injected into production (on canary agent, clearly marked).
├── On-call responds as if real.
├── IC runs full incident protocol: detect, contain, communicate, resolve.
├── Postmortem written. Action items tracked.
└── Timebox: 2 hours (including postmortem).

ANNUAL: Cross-Team Crisis Simulation
├── Multi-team scenario. Agent incident + security incident + PR crisis.
├── Legal, PR, Customer Success participate.
├── Executive observers (they learn how incidents work).
├── Full postmortem. Organizational learnings.
└── Timebox: Half day.
```

### 5.2 The On-Call Runbook

```yaml
# On-Call Runbook: Agent Platform
# What to do when the pager goes off at 3am.

alerts:
  agent_success_rate_drop:
    severity: "SEV1 or SEV2"
    description: "Agent task success rate dropped below threshold."
    
    immediate_actions:
      - "Check dashboard: which agent? which team? how severe?"
      - "Check recent deploys: did we change anything?"
      - "Check model provider status: is the LLM degraded?"
      - "If > 20% drop: execute kill for affected agents."
      - "If < 20% drop: constrain. Notify team. Investigate in morning."
    
    investigation:
      - "Pull agent traces from last 30 minutes."
      - "Look for pattern: same error on all failures? or varied?"
      - "Check tool availability: are downstream tools healthy?"
      - "Check for prompt injection in failed tasks."
    
    escalation:
      - "If > 5% of all tasks affected: escalate to platform lead."
      - "If customer reports issue before alert fires: escalate to VP."
  
  safety_violation_detected:
    severity: "SEV0 — IMMEDIATE ACTION REQUIRED"
    description: "Agent violated a safety policy."
    
    immediate_actions:
      - "EXECUTE KILL SWITCH. Do not wait. Do not investigate first."
      - "Determine: what policy was violated? what data was involved?"
      - "If PII, financial data, or regulatory data involved:"
      - "  → Call Legal emergency line: [phone number]"
      - "  → Do NOT discuss in Slack. Use secure channel."
      - "If no sensitive data: investigate in incident channel."
    
    DO_NOT:
      - "Do NOT restore the agent. Ever. Without explicit sign-off."
      - "Do NOT discuss details in public channels if sensitive data involved."
      - "Do NOT notify customers without Legal approval."
  
  cost_spike:
    severity: "SEV2"
    description: "Platform cost per task exceeded threshold."
    
    immediate_actions:
      - "Check: which agent? which model? is routing working?"
      - "If single agent: constrain. Notify team lead."
      - "If platform-wide: check model routing. Is fallback to Opus stuck on?"
      - "Check provider billing: is there a pricing change?"
    
    escalation:
      - "If > 3x normal cost: escalate to platform lead."
      - "If projected monthly burn exceeds budget: escalate to VP."
  
  model_behavior_change_detected:
    severity: "SEV1"
    description: "Model output distribution shifted significantly."
    
    immediate_actions:
      - "Check: is this affecting accuracy? or just format?"
      - "If accuracy degraded: kill affected agents."
      - "If format changed but accuracy OK: constrain. Fix parser."
      - "Check provider status page and changelog."
    
    investigation:
      - "Compare recent outputs to baseline. What changed?"
      - "Run eval suite against current model version."
      - "Check: is this a provider update? A/B experiment? Model version change?"
```

---

## 6. Systems to Build

1. **Agent Kill Switch System** — Multi-level kill switches (agent, type, team, capability, platform) that work within 30 seconds and are independent of the agent runtime. Tested monthly in production. Accessible via CLI, dashboard, and Slack.

2. **Agent Incident Runbook System** — Comprehensive runbooks for every alert type. Written for a sleep-deprived on-call engineer at 3am. Clear immediate actions, investigation steps, and escalation paths. Reviewed and updated after every incident.

3. **Incident Drill Automation** — Scheduled automated drills: monthly kill switch tests, quarterly tabletop exercises, biannual production simulations. Tracks drill completion and findings. Identifies gaps before real incidents expose them.

4. **Postmortem Knowledge Base** — Searchable archive of all incident postmortems. Links related incidents. Identifies systemic patterns. Used for onboarding new engineers ("read the last 12 months of postmortems"). Feeds into platform reliability roadmap.

---

## References

- Chapter 339: Agent Security & Red-Teaming — safety incidents, prompt injection
- Chapter 341: Agent Reliability Engineering — SLOs, error budgets, incident response
- Chapter 336: Agent Observability & Production Debugging — detection, investigation
- Chapter 350: The Principal's Technical Writing — postmortem template and rules
- [Google SRE Book — Incident Management](https://sre.google/sre-book/managing-incidents/)
- [PagerDuty Incident Response](https://response.pagerduty.com/) — incident commander training
- [Etsy Debriefing Facilitation Guide](https://extfiles.etsy.com/DebriefingFacilitationGuide.pdf) — blameless postmortems
