# 12 -- Todo / Scratchpad State

**Definition.** A todo (or scratchpad) is a structured, externalized record of the agent's own plan and progress, maintained as a tool-writable artifact the agent updates between actions. It is working memory the agent keeps about *itself mid-task* -- not about the user, not about the codebase, not about the world. In Claude Code, this is the `TodoWrite` tool and the `planning_state` object. In Lyra, it is the **LifecycleBus** state machine pattern.

> **Nested Origins.** The concept traces to three sources: (1) Newell & Simon's *Human Problem Solving* (1972) -- the observation that human problem solvers externalize state to overcome working-memory limits, writing subgoals in the margins; (2) the Getting Things Done (GTD) methodology (David Allen, 2001) -- capture everything externally, process one item at a time, trust the system; (3) the PDA (pushdown automaton) in automata theory -- a finite state machine augmented with a stack, exactly what a todo list provides: an ordered stack of subgoals to pop and process.

---

## Problem It Solves

LLMs lose the thread. Somewhere between turn 10 and turn 30, the original request, the decomposed plan, and the current position blur. The model attends to whatever is freshest in its context window and drops subtasks on the floor. This is a consequence of the U-shaped attention curve (see chapter 08): the middle of the context -- where the task's original intent now lives -- is the least-attended region.

A scratchpad anchors the plan *outside* the model's working memory. The agent re-reads it before each move, updates it after each completion, and -- crucially -- the *user* can see what the agent believes it is doing. This dual use (private agent memory + public status board) is what makes the scratchpad uniquely valuable.

Beyond attention anchoring, the scratchpad solves three other problems:

1. **Decomposition discipline.** Writing todos forces the agent to break the task into concrete, verifiable steps rather than an amorphous "build X" that never completes.
2. **Progress visibility.** The user sees exactly what is in-progress, what is done, and what is pending -- no guessing, no trust required.
3. **Resumption surface.** After compaction or session restart, the scratchpad (if persisted to a file) provides a perfect resumption point -- see chapter 10.

---

## The Core State Machine

At minimum, a todo system implements three states with explicit transitions:

```mermaid
stateDiagram-v2
    [*] --> pending: Task created
    pending --> in_progress: Agent claims task
    in_progress --> completed: Task verified done
    in_progress --> pending: Agent blocked / de-prioritizes
    completed --> [*]
```

**Three states, one invariant:** exactly one task `in_progress` at any time. This is the critical discipline. Multiple items `in_progress` is a polite fiction -- the agent cannot actually parallelize; it context-switches. The single-in-progress rule forces the agent to explicitly declare "I am doing THIS one thing right now." If it is blocked, it must move the task back to `pending` before claiming another.

In Claude Code's internal architecture, this constraint is enforced by a `ValueError` if violated. It is a *teaching constraint*, not a simulation of real-world workflow.

Two additional disciplines complete the state machine:

- **Immediate completion.** When a task is finished, it must be marked `completed` on the same turn -- not batched at the end. Batching erodes the signal: the user sees a static list for 10 minutes, then a flood of "done" marks. Real-time visibility requires real-time updates.
- **`rounds_since_update` tracking.** Claude Code maintains a counter of how many agent loop iterations have passed without a todo update. After 3 rounds without a `TodoWrite` call, a nag reminder is injected: `<reminder>Update your todos. What have you actually completed?</reminder>`

---

## Todo Format Comparison

Three formats dominate in production harnesses:

### 1. Markdown Checklist (Simplest)

```markdown
## Task: Migrate auth endpoints (12/42)

- [x] /users/me — session 1
- [x] /users/<id> — session 1
- [x] /auth/login — session 2
- [ ] /auth/register — **IN PROGRESS** (session 3)
- [ ] /auth/verify-email — pending
- [ ] /auth/reset-password — pending
```

**Strengths:** Human-readable, diff-able, works in any text editor, survives any tool change. **Weaknesses:** No structured dependency tracking, no metadata (timestamps, effort estimates), brittle parsing for automated tooling.

### 2. JSON Task List (Claude Code, Structured)

```json
[
  {
    "id": "1",
    "content": "Find all usages of getCwd",
    "activeForm": "Finding all usages of getCwd",
    "status": "completed",
    "completedAt": "2026-05-30T14:22:00Z"
  },
  {
    "id": "2",
    "content": "Rename getCwd in src/fs.ts:18",
    "activeForm": "Renaming getCwd in src/fs.ts:18",
    "status": "in_progress",
    "claimedAt": "2026-05-30T14:23:00Z"
  },
  {
    "id": "3",
    "content": "Rename getCwd in src/fs.ts:42",
    "activeForm": "Renaming getCwd in src/fs.ts:42",
    "status": "pending"
  }
]
```

**Strengths:** Structured, parseable by tools, supports `activeForm` (present-continuous phrasing for UI spinners), timestamps enable duration tracking. **Weaknesses:** Not human-writable (verbose), requires tool support, hard to diff meaningfully.

### 3. Custom DSL / LifecycleBus (Lyra)

```yaml
task_id: "auth-migration-session-3"
created: 2026-05-30T14:00:00Z
state: in_progress
active_item: "3"

items:
  - id: "1"
    desc: "Find all auth endpoint handlers"
    state: completed
    duration_s: 45
    artifact: "grep results in /tmp/lyra/auth-endpoints.txt"

  - id: "2"
    desc: "Migrate /auth/login endpoint"
    state: completed
    duration_s: 380
    commit: "a3f8c91"
    verification: "tests/auth/test_login.py: 8/8 pass"

  - id: "3"
    desc: "Migrate /auth/register endpoint"
    state: in_progress
    claimed_at: 2026-05-30T14:42:00Z
    retries: 1
    blocker: "Captcha flow needs product sign-off"

  - id: "4"
    desc: "Migrate /auth/verify-email endpoint"
    state: pending
    depends_on: ["3"]

dependencies:
  - item: "4"
    blocked_by: ["3"]
  - item: "3"
    blocked_by: []
```

**Strengths:** Dependencies explicit, complete audit trail (timestamps, commits, verification results), blocker tracking, YAML is both human-readable and machine-parseable. **Weaknesses:** More complex to implement, more tooling required.

---

## Integration with the Agent Loop

The scratchpad is not a standalone tool -- it is wired into the agent loop at multiple hook points:

```
┌──────────────────────────────────────────────────────┐
│                 AGENT LOOP + SCRATCHPAD                │
│                                                       │
│  1. ASSEMBLE CONTEXT                                  │
│     - Read system prompt + memory + rules             │
│     - Read active scratchpad ← injected at top        │
│                                                       │
│  2. MODEL REASONS                                     │
│     - Sees current state: "1 in-progress, 4 pending"  │
│                                                       │
│  3. MODEL CALLS TOOL                                   │
│     - Tool runs; scratchpad unchanged                 │
│                                                       │
│  4. POST-TOOL: Update scratchpad ← hook point          │
│     - Mark completed if tool achieved task            │
│     - Append new tasks if tool revealed subtasks      │
│     - Move to pending if tool revealed blocker        │
│                                                       │
│  5. rounds_since_update += 1                          │
│     - If >= 3: inject reminder                        │
│                                                       │
│  6. RETURN TO STEP 1                                  │
│     - Scratchpad now reflects actual progress         │
└──────────────────────────────────────────────────────┘
```

Key hook points:

- **PostToolUse hook.** After every tool execution, the harness checks: did this tool result complete the `in_progress` task? If the task was "find all usages of getCwd" and the grep returned results, the task is complete. The hook auto-marks it if the tool output matches the task's expected completion signal.
- **PreCompact hook.** Before compaction fires, the scratchpad is saved to a durable file. After compaction, it is reloaded. This ensures the agent's plan survives context distillation.
- **Stop hook.** On session end, the scratchpad is persisted to `.lyra/scratchpads/task_{id}.yaml`. On next session start, the harness offers to resume.

---

## Lyra Implementation: The LifecycleBus Pattern

Lyra elevates the scratchpad from a simple tool to a first-class **state management bus** called the LifecycleBus. The bus owns the task state and publishes state-change events to subscribers.

```python
from dataclasses import dataclass, field
from enum import Enum
from typing import Callable
import time

class TaskStatus(Enum):
    PENDING = "pending"
    IN_PROGRESS = "in_progress"
    COMPLETED = "completed"
    BLOCKED = "blocked"
    CANCELLED = "cancelled"

@dataclass
class TaskItem:
    id: str
    description: str
    status: TaskStatus = TaskStatus.PENDING
    claimed_at: float | None = None
    completed_at: float | None = None
    depends_on: list[str] = field(default_factory=list)
    artifact_refs: list[str] = field(default_factory=list)
    retries: int = 0

class LifecycleBus:
    """Centralized state bus for task lifecycle events."""

    def __init__(self):
        self._tasks: dict[str, TaskItem] = {}
        self._subscribers: dict[str, list[Callable]] = {
            "task:claimed": [],
            "task:completed": [],
            "task:blocked": [],
            "task:all_done": [],
            "nag:reminder": [],
        }
        self._rounds_since_update: int = 0
        self._active_task_id: str | None = None

    def claim(self, task_id: str) -> None:
        if self._active_task_id:
            raise ValueError(
                f"Cannot claim '{task_id}': '{self._active_task_id}' is already in progress. "
                "Complete or un-claim it first."
            )
        task = self._tasks[task_id]
        task.status = TaskStatus.IN_PROGRESS
        task.claimed_at = time.time()
        self._active_task_id = task_id
        self._publish("task:claimed", task)

    def complete(self, task_id: str, artifacts: list[str] | None = None) -> None:
        task = self._tasks[task_id]
        task.status = TaskStatus.COMPLETED
        task.completed_at = time.time()
        if artifacts:
            task.artifact_refs.extend(artifacts)
        self._active_task_id = None
        self._rounds_since_update = 0
        self._publish("task:completed", task)
        self._unblock_dependents(task_id)

        if all(t.status == TaskStatus.COMPLETED for t in self._tasks.values()):
            self._publish("task:all_done", None)

    def block(self, task_id: str, reason: str) -> None:
        task = self._tasks[task_id]
        task.status = TaskStatus.BLOCKED
        self._active_task_id = None
        self._publish("task:blocked", {"task": task, "reason": reason})

    def notify_turn(self) -> None:
        self._rounds_since_update += 1
        if self._rounds_since_update >= 3:
            self._publish("nag:reminder", {
                "rounds_stale": self._rounds_since_update,
                "active_task": self._active_task_id,
            })

    def _unblock_dependents(self, completed_id: str) -> None:
        for task in self._tasks.values():
            if completed_id in task.depends_on:
                task.depends_on.remove(completed_id)

    def _publish(self, event: str, data) -> None:
        for handler in self._subscribers.get(event, []):
            handler(data)

    def subscribe(self, event: str, handler: Callable) -> None:
        self._subscribers[event].append(handler)

    def snapshot(self) -> dict:
        """Serializable snapshot for persistence."""
        return {
            "tasks": {tid: t.__dict__ for tid, t in self._tasks.items()},
            "active_task_id": self._active_task_id,
            "rounds_since_update": self._rounds_since_update,
        }
```

The LifecycleBus pattern enables internal subscribers without coupling:

```python
bus = LifecycleBus()

# Subscriber: Log task completions
bus.subscribe("task:completed", lambda t: logger.info(f"Done: {t.description}"))

# Subscriber: Update the plan file on every state change
bus.subscribe("task:completed", lambda _: persist_plan_file(bus.snapshot()))
bus.subscribe("task:blocked", lambda _: persist_plan_file(bus.snapshot()))

# Subscriber: Nag the orchestrator when todos are stale
bus.subscribe("nag:reminder",
    lambda d: orchestrator.inject_reminder(
        f"You have not updated your todos in {d['rounds_stale']} rounds. "
        f"Active task: {d['active_task']}. Is it still in progress?"
    ))
```

This event-driven design means the scratchpad is not a passive data structure -- it is an active participant in the agent loop, triggering reminders, persisting state, and gating transitions.

---

## Dependency Management

Advanced todo systems support `blockedBy` / `depends_on` edges, forming a directed acyclic graph (DAG) of tasks:

```
[auth/login] ──→ [auth/register] ──→ [auth/verify-email]
                                    └──→ [auth/reset-password]
```

In Lyra, when task "auth/login" completes, `_unblock_dependents` removes it from all dependents' `depends_on` lists. Tasks with an empty `depends_on` list are eligible to be claimed. Tasks with non-empty `depends_on` are rendered as "blocked" in the UI, with the blocking task names displayed.

**Cycle detection** is critical: if task A depends on B and B depends on A, neither can ever start. Lyra runs a simple DFS cycle check on every `depends_on` assignment and rejects cycles with a diagnostic.

---

## Failure Modes and Anti-Patterns

- **Todo porn.** The agent spends more tokens on task decomposition than on the work itself. Fix: only decompose when the task has >= 3 distinct steps; one-step tasks do not need a todo.
- **Stale in-progress.** The agent starts a task, hits a dead end, moves on mentally, but never updates the todo. The UI shows "in progress" for 20 minutes while nothing happens. Fix: `rounds_since_update` nag; the `block()` method formalizes giving up.
- **Batched completion.** Agent does five things silently, then marks five todos done in one burst. The user sees no progress, then a flood. Fix: immediate-completion discipline; the `complete()` method resets `rounds_since_update`.
- **Single giant task.** "Implement auth system" as one item. Provides zero signal. Fix: a one-item todo list is a smell; the task should be decomposed or it is trivial enough to not need a scratchpad.
- **Hidden parallelism.** Agent sets three todos `in_progress` simultaneously. The `ValueError` guard prevents this, but the model needs prompting to understand *why* -- it cannot genuinely do three things at once; it serializes them while pretending to parallelize.
- **Re-planning thrash.** After every tool result, the agent rewrites the entire todo list. This consumes tokens and fragments context. Fix: only amend on meaningful new information (new subtask discovered, task revealed to be blocked, task scope changed).
- **Dependency deadlock.** Two tasks depend on each other. Fix: cycle detection; reject cyclic `depends_on` assignments.
- **Scratchpad survives compaction but not semantics.** The todo list structure survives because it is pinned into the post-compaction context. But the meaning of "rename getCwd" is lost because the context explaining *why* we renamed it was compacted away. Fix: attach brief rationales to task items; do not rely on surrounding context.

---

## When to Use (and When Not to)

**Use** a todo/scratchpad when:

- The task has >= 3 distinct, non-trivial steps.
- You want the user to see progress in real time.
- The agent will run long enough (> 10 turns) for attention to degrade without an anchor.
- There is a benefit to surfacing discovered subtasks (e.g., a rename task reveals extra call sites).
- The task spans multiple sessions and needs a resumption surface.

**Do not** use a todo when:

- The task is a single tool call or two.
- You are doing pure research / Q&A where the output *is* the plan.
- The decomposition is obvious and already encoded in a skill or subagent (chapter 04).
- The overhead of maintaining the scratchpad exceeds the cognitive benefit.

---

## References

- Claude Code TodoWrite tool documentation -- https://docs.claude.com/en/docs/claude-code
- Anthropic, "Effective context engineering for AI agents" -- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Chroma Research, "Context Rot" -- https://research.trychroma.com/context-rot
- "Plan-and-Solve Prompting" (arXiv:2305.04091) -- https://arxiv.org/abs/2305.04091
- Claude Code source architecture analysis -- community deep-dives on agent lifecycle, state management, and todo system internals
- David Allen, *Getting Things Done* (2001) -- externalization and single-focus discipline
- Newell & Simon, *Human Problem Solving* (1972) -- subgoal externalization and working-memory limits
