# 20 — MetaGPT Role-Based Workflows

**Definition.** MetaGPT (Hong et al., 2024, ICLR) is a multi-agent framework that simulates a software company by assigning distinct SDLC role-agents (Product Manager, Architect, Project Manager, Engineer, QA Engineer) and having them communicate exclusively through structured artifacts (PRDs, design documents, task lists, code, test reports). The Standard Operating Procedures (SOPs) are encoded as prompt sequences; the artifact templates are the system architecture. The result: multi-agent collaboration that produces coherent, end-to-end software from a one-line requirement with dramatically fewer consistency failures than free-form multi-agent chat.

## The Free-Form Multi-Agent Problem

A naive multi-agent system — N agents chatting in natural language — degenerates quickly:
- Agent A says "build a login page"; Agent B hears "build a signup page" and starts coding.
- Agent C proposes a database schema change; Agent D wasn't listening and overwrites it.
- Every agent holds a slightly different understanding of the task; there is no single source of truth.
- The transcript is a novel-length chat log that no human can audit.

Human software teams solved this problem decades ago: they produce structured documents (PRDs, design docs, task lists, code reviews) that constrain downstream work. The PRD doesn't say "build something nice" — it says "user story: As a returning visitor, I want to log in with email/password so that I can access my saved preferences." Ambiguity is pushed to the earliest possible stage and resolved through artifact revision. MetaGPT formalizes exactly this for LLM agents.

## Paper Origins

MetaGPT was introduced by Sirui Hong, Mingchen Zhuge, Jonathan Chen, Xiawu Zheng, Yuheng Cheng, Ceyao Zhang, Jinlin Wang, Zili Wang, Steven Ka Shing Yau, Zijian Lin, Liyang Zhou, Chenyu Ran, Lingfeng Xiao, Chenglin Wu, and Jurgen Schmidhuber at ICLR 2024 (arXiv:2308.00352). The paper's key results:

- **HumanEval pass@1: 85.9%** (GPT-4 alone: 81.7%)
- **MBPP pass@1: 87.7%**, beating all baselines
- **SoftwareDev benchmark: 100% task completion**, code executability 3.75/4 (ChatDev scored 2.1/4)
- **Ablation:** The full 4-role team (PM + Architect + PM + Engineer + QA) produced 130% more code than a single Engineer agent, with 75% lower human revision cost.

The paper's core contribution is not the individual role-prompts — those are straightforward. It is the *artifact pipeline*: structured output schemas that agents must conform to, enforced at generation time. The templates are the architecture; the agents are workers feeding an assembly line.

## Architecture: The SOP Assembly Line

```
User requirement (one line)
        │
        ▼
┌─────────────────────────────────────┐
│ PRODUCT MANAGER                      │
│ System prompt: "You are a PM..."     │
│ Output: PRD (structured template)    │
│  - Goals, User Stories, Features     │
│  - UI Draft, Requirement Pool (P0-2) │
└──────────────┬──────────────────────┘
               │ PRD artifact
               ▼
┌─────────────────────────────────────┐
│ ARCHITECT                            │
│ System prompt: "You are an architect"│
│ Input: PRD                           │
│ Output: System Design                │
│  - Architecture, Data structures     │
│  - API Spec, File List               │
└──────────────┬──────────────────────┘
               │ Design artifact
               ▼
┌─────────────────────────────────────┐
│ PROJECT MANAGER                      │
│ System prompt: "You are a PM..."     │
│ Input: PRD + Design                  │
│ Output: Task List (numbered)         │
│  - File-by-file implementation tasks │
│  - Dependencies, estimates           │
└──────────────┬──────────────────────┘
               │ Task list artifact
               ▼
┌─────────────────────────────────────┐
│ ENGINEER(S)                          │
│ System prompt: "You are a dev..."    │
│ Input: PRD + Design + Task List      │
│ Output: Code (one file per task)     │
│  - Implementation with tests         │
└──────────────┬──────────────────────┘
               │ Code artifacts
               ▼
┌─────────────────────────────────────┐
│ QA ENGINEER                          │
│ System prompt: "You are a QA..."     │
│ Input: PRD + Design + Code           │
│ Output: Test Report + Bug List       │
└──────────────┬──────────────────────┘
               │ Test report
               ▼
         ┌──────────┐
         │ RELEASE   │
         │ (if QA OK)│
         └──────────┘
```

Each arrow is a structured artifact handoff. Each role subscribes to the upstream artifacts it needs and publishes its output to a shared message queue. The SOP enforces the sequence: the Architect cannot begin until the PM's PRD is complete and validated. The Engineer cannot code until the task list exists. This is bureaucracy, but productive bureaucracy — it prevents the consistency errors that plague free-form multi-agent systems.

## Message Sharing and Subscription

MetaGPT uses a publish-subscribe pattern over a shared message pool:

```python
class Message:
    role: str            # "PM", "Architect", "Engineer", "QA"
    artifact_type: str   # "PRD", "Design", "TaskList", "Code", "TestReport"
    content: str         # The structured document
    version: int         # Incremented on revision
    parent_id: str       # Links to the artifact this was derived from

class MessagePool:
    def publish(self, msg: Message):
        """Role publishes an artifact. All subscribers are notified."""
        self.messages.append(msg)

    def subscribe(self, role, artifact_types: list[str]):
        """Role queries for artifacts it needs (by type, latest version)."""
        return [m for m in self.messages
                if m.artifact_type in artifact_types]
```

Crucially, roles do NOT see each other's raw thoughts, internal deliberations, or failed attempts. They see only the published artifact. This is the opposite of "share everything" — it is need-to-know communication through schematized documents. The constraint is the feature.

## Mermaid Flow Diagram

```mermaid
flowchart TD
    User["User: Build a task management app"] --> PM["Product Manager Agent"]
    PM --> PRD["PRD Artifact<br/>Goals, Stories, Features, UI draft"]
    PRD --> Arch["Architect Agent"]
    Arch --> Design["Design Artifact<br/>Architecture, API, File List"]
    Design --> PJM["Project Manager Agent"]
    PJM --> Tasks["Task List Artifact<br/>File-by-file tasks, deps"]

    Tasks --> E1["Engineer: Task 1"]
    Tasks --> E2["Engineer: Task 2"]
    Tasks --> E3["Engineer: Task N"]

    E1 --> C1["Code: file1.py"]
    E2 --> C2["Code: file2.py"]
    E3 --> CN["Code: fileN.py"]

    C1 --> QA["QA Agent"]
    C2 --> QA
    CN --> QA
    PRD --> QA
    QA --> Report["Test Report<br/>Pass/Fail + Bugs"]

    Report -->|"Pass"| Release["Release"]
    Report -->|"Fail"| Fix["Engineer fixes bugs"]
    Fix --> QA
```

## Concrete Code: MetaGPT-Style Role Definition

```python
from dataclasses import dataclass
from abc import ABC, abstractmethod

@dataclass
class Artifact:
    role: str
    artifact_type: str
    content: str
    version: int = 1

class Role(ABC):
    """Abstract role in the MetaGPT assembly line."""

    def __init__(self, llm, template: str, subscriptions: list[str]):
        self.llm = llm
        self.template = template
        self.subscriptions = subscriptions

    @abstractmethod
    def act(self, context: list[Artifact]) -> Artifact:
        """Consume upstream artifacts, produce a new artifact."""
        ...


class ProductManager(Role):
    def act(self, context: list[Artifact]) -> Artifact:
        # Extract the user requirement (first message, no parent)
        requirement = context[0].content
        prd = self.llm.generate(
            system="You are a senior Product Manager at a software company. "
                   "Given a user requirement, produce a structured PRD.",
            prompt=f"""Requirement: {requirement}

Produce a PRD with these sections:
## Goals (measurable outcomes)
## User Stories (As a <role>, I want <action>, so that <benefit>)
## Competitive Analysis (similar products, pros/cons)
## Anti-Goals (explicitly NOT building these)
## UI Draft (ASCII wireframe or description)
## Requirement Pool
### P0 (must have)
### P1 (should have)
### P2 (could have)

Be specific. Quantify where possible. Do not leave ambiguity
for the Architect.""",
        )
        return Artifact(role="PM", artifact_type="PRD", content=prd)


class Architect(Role):
    def act(self, context: list[Artifact]) -> Artifact:
        prd = next(a for a in context if a.artifact_type == "PRD")
        design = self.llm.generate(
            system="You are a senior Architect. Given a PRD, produce a "
                   "system design. Be specific about tech choices, data "
                   "structures, and API contracts.",
            prompt=f"""{prd.content}

Produce a System Design:
## Architecture (components, responsibilities, data flow)
## Tech Stack (languages, frameworks, databases, versions)
## Data Structures / API Spec (TypeScript interfaces, OpenAPI, Proto)
## File List (every file that must be created, with 1-line description)
## Open Questions (things to clarify with PM)

Be precise. Every file in the File List will be implemented by an Engineer.
Underspecified files produce bugs.""",
        )
        return Artifact(role="Architect", artifact_type="Design", content=design)


class Engineer(Role):
    def act(self, context: list[Artifact]) -> Artifact:
        prd = next(a for a in context if a.artifact_type == "PRD")
        design = next(a for a in context if a.artifact_type == "Design")
        tasks = next(a for a in context if a.artifact_type == "TaskList")

        # Extract the specific task this engineer is assigned to
        my_task = self._extract_my_task(tasks.content)

        code = self.llm.generate(
            system="You are a senior Software Engineer. Given a PRD, "
                   "a system design, and a specific task, implement "
                   "the code. Write idiomatic, tested code.",
            prompt=f"""PRD:\n{prd.content}\n
Design:\n{design.content}\n
Your task:\n{my_task}\n
Implement the code. Include imports, types, error handling, and unit tests.
Output the complete file.""",
        )
        return Artifact(role="Engineer", artifact_type="Code", content=code)


class QARole(Role):
    def act(self, context: list[Artifact]) -> Artifact:
        prd = next(a for a in context if a.artifact_type == "PRD")
        code_artifacts = [a for a in context if a.artifact_type == "Code"]

        report = self.llm.generate(
            system="You are a QA Engineer. Review code against the PRD. "
                   "Write a structured test report. Run the tests.",
            prompt=f"""PRD requirements:\n{prd.content}\n
Code files:\n{self._format_code(code_artifacts)}\n
Produce a Test Report:
## Test Results (pass/fail per requirement)
## Bugs Found (severity, reproduction steps, which file/line)
## Regression Risk (what might break with this change)
## Recommendation (Ship / Fix then Ship / Do Not Ship)""",
        )
        return Artifact(role="QA", artifact_type="TestReport", content=report)
```

## Comparison: MetaGPT vs. Single-Agent vs. Free-Form Multi-Agent

| Dimension | Single Agent | Free-Form Multi-Agent | MetaGPT (Artifact SOP) |
|-----------|-------------|----------------------|------------------------|
| Coherence | Good (one mind) | Poor (N divergent minds) | Good (artifacts align) |
| Specialization | Generalist | Roles exist but drift | Deep, enforced by templates |
| Audit trail | One transcript | Chat log (chaos) | Artifact versions, traceable |
| Cost | 1x | 5-20x | 5-10x (roles × iterations) |
| Code quality | Moderate | Inconsistent | High (QA gate) |
| Best for | Small tasks | Never (avoid this pattern) | Production-quality, multi-file output |

## Failure Modes

### Artifact Rot
The PRD is written at step 1. By step 20, the Engineer discovers an edge case that requires changing a user story. But the PRD is frozen — it was published and consumed. The Engineer implements the original story, the QA tests against the original story, and neither catches that the story was wrong.

Fix: artifact versioning with explicit revision. When the Engineer discovers a PRD issue, it files a "Clarification Request" artifact. The PM revises the PRD, increments the version, and downstream roles re-consume the updated artifact. This is expensive (rewind and replay) but necessary for correctness.

### Bureaucracy Overhead
A one-line typo fix launches the full 5-role pipeline. The PM writes a PRD for "change 'colur' to 'color'"; the Architect designs the change; the Project Manager assigns it to an Engineer; the QA writes a test report. Cost: 10 LLM calls. Value: zero.

Fix: task triage at the entry point. Classify tasks as "trivial" (typo, comment fix, formatting) → single Engineer call, no pipeline. "Minor" (single-file logic change) → Engineer + QA. "Feature" → full pipeline. This matches how human teams actually work — not every change goes through the full SDLC.

### Role Specialization vs. Over-Specialization
Roles with too-narrow system prompts develop tunnel vision. The Architect designs a beautiful API but ignores database migration complexity. The Engineer implements the API but ignores authentication. Cross-cutting concerns fall in the gaps between roles.

Fix: every artifact template includes cross-cutting checklist sections: Security, Performance, Accessibility, Internationalization. Even if the PM doesn't fill them in, the presence of the section forces the model to consider them. Additionally, MetaGPT benefits from a "Reviewer" role that cross-checks all artifacts for consistency.

## Lyra's Adoption

Lyra uses a lightweight MetaGPT pattern for its multi-agent orchestration (see chapter 02 on subagent delegation). Key adaptations:

1. **Two-role default, N-role escalation.** For most tasks, a Planner + Executor pair suffices. When the Planner detects cross-cutting concerns (security, data model changes, API compatibility), it spawns specialized reviewer roles on-demand rather than running them for every task.

2. **Artifact-as-file, not artifact-as-message.** Lyra's artifacts are actual files on disk — a `plan.md`, a `design.md`, a `task-list.json`. This means artifacts are version-controlled (git), human-readable between agent runs, and can be opened in an IDE. The file system is the message queue.

3. **Structured schemas via JSON Schema validation.** Lyra validates every artifact against a JSON Schema before downstream roles consume it. If the Architect produces a design missing the required "api_endpoints" field, the validation fails and the Architect is re-prompted with the schema error. This catches hallucinated or incomplete outputs before they propagate.

## Nested Research

### ChatDev: The Parallel Tradition
ChatDev (Qian et al., 2024, arXiv:2307.07924) independently developed a similar SDLC-based multi-agent system with roles like CEO, CTO, Programmer, Reviewer, and Tester, organized in a waterfall model. The key difference from MetaGPT: ChatDev uses chat-based communication between phases (roles talk to each other at each handoff), while MetaGPT uses artifact publication (roles read documents, not chat logs). MetaGPT's approach produces more coherent outputs; ChatDev's approach is more flexible for ambiguous requirements. The trade is structure vs. adaptability.

### Cognition's Counter-Argument
Cognition AI (makers of Devin) published a widely-circulated piece, "Don't Build Multi-Agents," arguing that context-sharing beats role-sharding for most engineering tasks. Their thesis: splitting context across agents means no single agent has the full picture, and the overhead of inter-agent communication exceeds the benefit of specialization. Their data: a single agent with the full task context outperforms a multi-agent team on 80% of SWE-bench tasks.

The counter-counter-argument: single agents outperform when the task fits in one context window and one person could do it. MetaGPT-style systems are for tasks that exceed one context window and genuinely require multiple specialized perspectives. The practical synthesis: use a single agent with tool access for tasks that fit in context; use artifact-based multi-agent workflows for tasks that don't.

## References

- Hong et al., "MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework", ICLR 2024 — https://arxiv.org/abs/2308.00352
- MetaGPT GitHub — https://github.com/geekan/MetaGPT
- Qian et al., "Communicative Agents for Software Development" (ChatDev), ACL 2024 — https://arxiv.org/abs/2307.07924
- Wu et al., "AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation", 2023 — https://arxiv.org/abs/2308.08155
- Cognition AI, "Don't Build Multi-Agents" — https://cognition.ai/blog/dont-build-multi-agents
- Li et al., "CAMEL: Communicative Agents for 'Mind' Exploration", NeurIPS 2023 — https://arxiv.org/abs/2303.17760
