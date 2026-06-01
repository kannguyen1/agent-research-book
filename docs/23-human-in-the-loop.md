# 23 — Human-in-the-Loop Approval

**Definition.** Human-in-the-loop (HITL) is the architectural pattern of routing high-stakes agent decisions through a human approver before execution. The agent proposes; the human disposes. HITL is not a failure mode — it is a deliberate control design that trades speed for reversibility, accountability, and trust. In regulated domains (finance, healthcare, compliance) it is a legal requirement. In all domains, it is the safety net that catches the 0.1% of cases that bypass every automated guardrail.

## The HITL Design Space: Four Forces

Rohit Sharma's widely-cited 2024 framework identifies four competing forces any HITL architecture must balance:

1. **Trust.** Prevent the agent from acting on guesses when stakes are high. A wrong database migration is a multi-hour outage; a human spending 30 seconds to review it is cheap insurance.

2. **Speed.** Avoid gating every keystroke behind human latency. An agent editing a local file shouldn't need approval. An agent deploying to production should. The art is drawing the line at the right place and adjusting it as the agent demonstrates reliability.

3. **Cost.** Human time is the most expensive resource in the system. Every approval request that a human rubber-stamps without actually evaluating is pure waste. Every approval that catches a catastrophic error repays its cost a thousandfold. HITL must minimize the former and maximize the latter.

4. **Authority.** Only the right people should approve or override. A junior developer approving a production database migration they don't understand is worse than no approval at all. The approval path must respect organizational authority structures.

## Five Interaction Patterns

### 1. Approval Gates (Synchronous Interrupt)

The agent reaches a decision point, pauses, and presents a structured proposal to the human. Execution blocks until the human responds.

```
Agent: I need to run: `gh pr create --title "Feature: dark mode"`
       Reason: completing the feature per your request at step 40.
       Risk: low (PR creation, no merges, no deploys).

[1] Approve once    [2] Approve always for this pattern    [3] Reject
```

Best for: interactive sessions where the human is present, short tasks (<5 minutes), first-time trust-building.

Worst for: long-running autonomous agents, overnight batch jobs, tasks where the human is on a different schedule.

Implementation in Claude Code: permission modes (chapter 06) with "ask" / "allow" / "deny" / "always allow for this pattern."

### 2. Confidence-Based Routing (Tiered Autonomy)

The agent assesses its own confidence and escalates only when uncertain:

| Confidence | Action |
|-----------|--------|
| 95%+ | Auto-execute, log for audit |
| 80-95% | Auto-execute, notify human with a T-second override window |
| 60-80% | Require human approval |
| <60% | Require senior human approval; escalate immediately |

This prevents both "constant nagging" (annoying the human with trivial decisions) and "catastrophic silence" (executing a high-risk action the agent was unsure about without warning).

The critical implementation detail: confidence estimation must be calibrated. An agent that reports 95% confidence on 100% of its decisions is performing confidence theater. Calibration requires: (a) tracking predicted vs. actual outcome for every auto-executed action, (b) adjusting the confidence → action mapping based on real data ("95% confidence actions succeed 87% of the time → tighten thresholds"), and (c) using a separate model to estimate confidence, not the same model that generated the action.

### 3. Human-as-a-Tool

The agent invokes a human just like it would invoke a web search or a calculator. When uncertain, it sends a structured query to a human and blocks until the response arrives:

```
agent> tool_call: ask_human(question="The tests for module X are failing
       with a race condition. Should I: (A) add retry logic, (B) refactor
       to synchronous, (C) skip the test for now? Context: this is a
       pre-existing issue, not caused by my changes.")
human> Choose (B) — refactor to synchronous. The race condition has been
       causing flakes for weeks. This is a good time to fix it.
agent> [Proceeds with refactoring]
```

Best for: complex judgment calls (architecture decisions, trade-off analysis), domain-specific expertise (legal, medical, financial), and situations where the agent has identified the ambiguity but cannot resolve it.

Implementation: CrewAI's `human_input()` tool, HumanLayer SDK's `@require_approval` decorator, Lyra's `ask_expert` tool.

### 4. Fallback Escalation (Asynchronous)

The agent attempts full autonomy but escalates on failure, permission denial, or stall. The human is notified via Slack, email, or a dashboard and can intervene at their convenience.

```
[Agent runs autonomously for 45 minutes]
[Agent hits a permission denial: "cannot deploy to prod without approval"]
→ Slack notification: "Agent run #4281 is blocked on deploy approval.
   Review: https://dashboard.lyra.ai/runs/4281"
→ Human clicks "Approve" on dashboard → agent resumes with approval token
→ Agent completes deploy and notifies: "Deploy #4281 complete. ✅"
```

Best for: long-running agents, multi-hour research tasks, overnight batch processing, any scenario where the human is on a different schedule than the agent.

The critical design choice: timeouts with defined fallbacks. If no human responds within N minutes, does the agent retry? Escalate to a different human? Abort and save state? The default should be "pause and persist state" — the agent should be resumable from the exact point it paused, not lose 45 minutes of work because nobody approved a step.

### 5. Sandboxed Run + Diff Review

The agent executes its full plan in a sandboxed environment. It produces a complete diff of all changes it would make. The human reviews the diff and approves or rejects the entire change as a unit.

Best for: code changes, infrastructure-as-code modifications, configuration updates, any change where the full scope can be evaluated at once.

This pattern avoids the "death by a thousand approvals" problem — instead of approving 20 individual file edits, the human reviews one coherent diff. It also catches emergent issues: individual edits might all be correct, but the combination reveals a design flaw visible only at the diff level.

## Mermaid Flow: Tiered Approval Architecture

```mermaid
flowchart TD
    Action["Agent proposes action"] --> Classify["Classify risk level"]
    Classify --> Tier["Determine approval tier"]

    Tier -->|"Low risk"| Auto["Auto-execute<br/>Log for audit"]
    Tier -->|"Medium risk"| Notify["Auto-execute<br/>Notify human<br/>(override window)"]
    Tier -->|"High risk"| SyncApprove["Synchronous approval<br/>Block until human responds"]
    Tier -->|"Critical risk"| SeniorApprove["Senior + Quorum approval<br/>Two humans must approve"]

    SyncApprove --> Outcome{"Human<br/>decision?"}
    Outcome -->|Approve| Execute["Execute action"]
    Outcome -->|Reject| Adapt["Agent adapts:<br/>try alternative approach"]

    SeniorApprove --> Quorum{"Quorum<br/>reached?"}
    Quorum -->|Yes| Execute
    Quorum -->|Timeout| Escalate["Escalate to<br/>on-call manager"]

    Execute --> Log["Log: action, approver,<br/>timestamp, justification"]
    Adapt --> LogFail["Log: rejected action,<br/>reason, alternative chosen"]
```

## Concrete Code: HITL Middleware

```python
from enum import Enum
from dataclasses import dataclass
import time

class RiskLevel(Enum):
    LOW = "low"           # Auto-execute
    MEDIUM = "medium"     # Notify with override window
    HIGH = "high"         # Synchronous approval required
    CRITICAL = "critical" # Two-person approval required

class ApprovalOutcome(Enum):
    APPROVED = "approved"
    REJECTED = "rejected"
    TIMED_OUT = "timed_out"

@dataclass
class ApprovalRequest:
    action: str
    arguments: dict
    reason: str
    expected_effect: str
    risk: RiskLevel
    blast_radius: str        # e.g., "single_file", "entire_repo", "production"
    reversibility: str       # "fully_reversible", "partially_reversible", "irreversible"
    agent_run_id: str
    timestamp: float = field(default_factory=time.time)

class HITLGateway:
    """Tiered human-in-the-loop approval gateway."""

    def __init__(self, risk_classifier, notifier, approval_store,
                 override_window: int = 30):  # seconds
        self.classifier = risk_classifier
        self.notifier = notifier
        self.store = approval_store
        self.override_window = override_window

    async def gate(self, action: str, arguments: dict,
                   context: dict) -> ApprovalOutcome:
        # Classify risk
        risk = self.classifier.assess(action, arguments, context)
        request = ApprovalRequest(
            action=action, arguments=arguments,
            reason=context.get("reason", "No reason provided"),
            expected_effect=context.get("expected_effect", ""),
            risk=risk,
            blast_radius=context.get("blast_radius", "unknown"),
            reversibility=context.get("reversibility", "unknown"),
            agent_run_id=context["run_id"],
        )

        if risk == RiskLevel.LOW:
            self._audit_log(request, "auto_approved")
            return ApprovalOutcome.APPROVED

        elif risk == RiskLevel.MEDIUM:
            self.notifier.send(request, channel=context.get("channel"))
            # Human has override_window seconds to reject
            outcome = await self._wait_for_override(
                request, timeout=self.override_window)
            self._audit_log(request, outcome)
            return outcome

        elif risk == RiskLevel.HIGH:
            return await self._sync_approval(request, context)

        elif risk == RiskLevel.CRITICAL:
            return await self._quorum_approval(request, context,
                                               required_approvers=2)

    async def _sync_approval(self, request: ApprovalRequest,
                             context: dict) -> ApprovalOutcome:
        """Block until human approves or rejects."""
        ticket_id = self.store.create(request)
        self.notifier.send_urgent(request, ticket_id,
                                  channel=context.get("channel"))

        outcome = await self.store.wait_for_decision(
            ticket_id, timeout=context.get("approval_timeout", 3600))
        return outcome

    async def _quorum_approval(self, request: ApprovalRequest,
                               context: dict,
                               required_approvers: int) -> ApprovalOutcome:
        """Require multiple human approvers."""
        ticket_id = self.store.create(request)
        self.notifier.send_urgent(request, ticket_id,
                                  channel=context["escalation_channel"])
        self.notifier.send_urgent(request, ticket_id,
                                  channel=context["secondary_channel"])

        outcome = await self.store.wait_for_quorum(
            ticket_id, required=required_approvers,
            timeout=context.get("approval_timeout", 7200))
        return outcome

    def _audit_log(self, request: ApprovalRequest,
                   outcome: ApprovalOutcome):
        """Immutable audit trail for compliance."""
        self.store.append_audit({
            "timestamp": request.timestamp,
            "action": request.action,
            "risk": request.risk.value,
            "outcome": outcome.value,
            "run_id": request.agent_run_id,
        })
```

## Trust Calibration: The Over-Trust / Under-Trust Duality

The hardest problem in HITL is neither technical nor regulatory — it is psychological. Human operators fall into two failure modes:

- **Over-trust (rubber-stamping):** After seeing 50 correct agent proposals, the human stops reading and clicks "approve" by muscle memory. A 2023 CMU study found that users receiving AI recommendations without explanations agreed 89% of the time — but only 61% of those agreements were correct. Providing structured explanations increased accuracy by 31%.

- **Under-trust (rejection fatigue):** After the agent makes one memorable mistake, the human rejects everything by default, defeating the purpose of having an agent. The agent's proposals become noise the human ignores.

Calibration strategies:

1. **Rotate the cost.** Occasionally (1 in 50 approvals), inject a deliberate error into the approval proposal to keep the human alert. If the human catches it, they're engaged. If they miss it, they get feedback and the system logs the miss for training.

2. **Require active engagement.** Don't present a simple "Approve / Reject" button. Require the human to select a reason: "Approve: strategy is sound," "Approve: I've verified the preconditions," "Reject: risk assessment incomplete," "Reject: alternative approach is better." This transforms passive rubber-stamping into active decision-making.

3. **Display calibration metrics.** Show the human their own approval stats: "You've approved 87% of deploy requests this month. The post-deploy incident rate was 3%. Your peers approve 72% with a 2% incident rate. Consider whether you're approving too quickly."

## The Audit Imperative

In regulated industries, HITL exists not because it improves outcomes (though it does) but because it creates an audit trail. Regulators want to know: who approved this action? When? Why? Could a different decision have been made?

Every approval/rejection must be logged with: actor identity, timestamp, action proposed, decision rendered, justification provided, and the agent's reasoning at the time of proposal. This data serves three purposes: regulatory compliance, incident post-mortems, and training data for improving the agent's future proposals.

The audit trail also closes the loop on trust calibration: over time, the system can answer the question "which types of proposals do humans approve correctly and which do they approve incorrectly?" — and use that data to adjust risk classifications, confidence thresholds, and training for both the agent and the humans.

## Lyra's Adoption

Lyra implements a tiered HITL architecture that maps directly to its permission system (chapter 06):

1. **Session mode (interactive).** The user is present. Approval gates are synchronous. The agent pauses and presents proposals inline. The user can approve, reject, or "approve always for this pattern." Over time, the pattern-approval memory (stored in `~/.claude/settings.json`) builds a personalized trust profile.

2. **Background mode (autonomous).** The user is not watching. The agent classifies risk and auto-executes low-risk actions. Medium-risk actions notify via Slack with a 5-minute override window. High-risk actions pause the run and wait for approval. If no human responds within the configured timeout, the run saves state and notifies the configured escalation contact.

3. **CI/CD mode (programmatic).** The agent runs in a pipeline. Approval is configured via environment variables and hook scripts. A PreToolUse hook checks the action against the configured policy and either auto-approves (if permitted), blocks (if denied), or defers to the pipeline's external approval step (e.g., a GitHub PR review).

4. **Compliance mode (regulated).** Every write action generates an approval ticket with full context, alternatives, risk assessment, and blast radius. Critical actions require two-person approval. The audit trail is immutable and exportable for compliance review.

## Nested Research: The CMU HCI Findings

A foundational study in human-AI collaboration (Carnegie Mellon, 2023) established several findings that directly inform HITL design:

- **Explanation quality matters more than explanation presence.** Simply showing "the AI recommends X" has no effect on decision accuracy. Showing "the AI recommends X because Y, with Z% confidence, based on factors A, B, C" improves accuracy by 31%.
- **Calibrated confidence is the strongest trust signal.** When the AI's reported confidence correlates with its actual accuracy (r > 0.8), humans calibrate appropriately. When confidence is uniformly high (r < 0.3), humans either over-trust or ignore.
- **The "first AI, then human" order bias.** Humans are significantly less likely to override an AI recommendation if they see the AI's output before forming their own judgment. The mitigation: have the human record their initial assessment, then reveal the AI's recommendation, then make a final decision. This "wisdom of the independent mind" pattern preserves human judgment while still benefiting from AI insight.

## References

- Sharma, "Beyond Approval: Designing Human-in-the-Loop Control for Agentic AI", 2024
- Carnegie Mellon HCI Lab, "Human-AI Decision Making: The Role of Explanations and Confidence Calibration", 2023
- Adedokun et al., "A Unified Framework for Human-AI Collaboration", 2025 — https://arxiv.org/abs/2505.23397
- Claude Code, Permissions and IAM documentation — https://docs.claude.com/en/docs/claude-code/iam
- HumanLayer SDK — https://www.humanlayer.dev/
- EU AI Act (2024), Article 14: Human Oversight requirements for high-risk AI systems
- NIST AI Risk Management Framework (2023) — https://www.nist.gov/itl/ai-risk-management-framework
- MIT Sloan, "Enterprise AI Workflow Latency Study", 2024 — research on human approval latency in enterprise AI systems
