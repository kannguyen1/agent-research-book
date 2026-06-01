# 10 -- Multi-Session Continuity

**Definition.** Multi-session continuity is the set of harness techniques that let an agent work on a task spanning multiple context windows, sessions, or even days -- so a session that ends without finishing does not throw its work away. The canonical deployed pattern is the **Initializer + Coder + Evaluator** trio, introduced by Anthropic in 2025 and hardened through 2026.

> **Nested Origins.** Continuity patterns draw from three sources: (1) Operating system **checkpointing** -- save process state to disk; restore on reboot (pioneered in Berkeley's BLCR, 1990s); (2) Database **write-ahead logging** -- record intent before execution so recovery can replay; (3) The **pomodoro technique** applied to software -- work in bounded intervals with explicit handoff notes. An agent session is a pomodoro; STATE.md is the handoff note.

---

## Problem It Solves

A context window is finite. A real engineering task is not. Migrations touching hundreds of files, multi-week refactors, and autonomous overnight agents all require surviving sessions. Naive approaches predictably fail:

- **"Just keep going tomorrow"** assumes the next session inherits perfect memory. It does not -- compaction, session resets, or a different person starting the session destroys state.
- **"Dump everything to memory"** floods the next session with irrelevant history; the agent spends 30% of its context reading what it already did rather than doing new work.
- **"Resume from commit log"** loses in-progress reasoning, failed approaches, and next-step intent. A commit says *what* changed, not *why* or *what's next*.

The initializer + coder split addresses the core tension: the initializer does the expensive context-building once; the coder, on every subsequent session, reads a structured handoff, does a bounded increment, and updates the handoff so the next session picks up where it left off.

---

## Mechanism: The Initializer-Coder-Evaluator Trio

```mermaid
graph TD
    subgraph Session0["Session 0: Initializer (runs once)"]
        I1["Clone repo + setup deps"]
        I2["Decompose task → roadmap"]
        I3["Write STATE.md + plan artifacts"]
        I4["Exit"]
        I1 --> I2 --> I3 --> I4
    end

    subgraph SessionN["Session N: Coder (runs per session)"]
        C1["Read STATE.md"]
        C2["Pick next work item"]
        C3["Execute bounded work chunk"]
        C4["Write tests + run evaluator"]
        C5["Update STATE.md"]
        C6["Commit on feature branch"]
        C1 --> C2 --> C3 --> C4 --> C5 --> C6
    end

    subgraph Gate["Per-Session Gate"]
        E1{"Evaluator Gate"}
        E2["Accept → proceed"]
        E3["Reject → rewrite + retry"]
    end

    Session0 -->|"STATE.md written"| SessionN
    C4 --> E1
    E1 -->|"tests pass, lint clean"| E2
    E1 -->|"fail"| E3
    E3 --> C3
    E2 --> C5

    C6 -->|"next day"| SessionN
```

Three roles collaborate across sessions:

### 1. Initializer Agent (runs once per task)

- Clones the target repository; installs all dependencies; runs bootstrap commands (database setup, seed data, Docker compose).
- Decomposes the high-level task into a **roadmap** of bounded work items, each estimated at <= 1 session of effort.
- Writes a task-state file (`STATE.md`) encoding: objective, progress tracker, environment invariants, open decisions, and blockers.
- Exits. The initializer's purpose is to do the expensive context-building once, so every coder session starts with a clear picture.

### 2. Coding Agent (runs per session)

- **First action**: reads `STATE.md` and verifies environment invariants (tests pass, branch is correct, dependencies are installed).
- Picks up the next work item, completes a self-contained chunk bounded by step budget (typically 40-60 steps) or time budget (15-30 minutes wall clock).
- **Before exit**: updates `STATE.md` with what it did, what's next, any new decisions, any new blockers. Commits progress to a dedicated feature branch.
- Never works beyond its budget -- stopping mid-stream and handing off is preferable to working past the budget on rotten context.

### 3. Evaluator (per session gate)

- After the coder declares completion of its work item, the evaluator checks objective criteria: tests pass? lint clean? type checker green? coverage >= 80%? work item's acceptance criteria met?
- If the evaluator rejects, the coder gets the critique and retries (with a retry budget, typically 3 attempts). If all retries fail, the state file records the blocker.
- The evaluator runs **before** the state file is updated and the commit is pushed -- it is a pre-commit gate, not a post-hoc review.

---

## The STATE.md Artifact

The state file is the crucial continuity artifact. It is *not* a transcript dump -- that would be useless for the next session. It is a structured handoff designed for an agent to parse and act on:

```markdown
# STATE.md -- Auth Service Migration

## Objective
Migrate 42 endpoints from Flask → FastAPI. Keep behavior identical.
Deadline: June 30.

## Progress (12 / 42 endpoints)
- [x] /users/me (session 1)
- [x] /users/<id> (session 1)
- [x] /auth/login (session 2)
- [x] /auth/logout (session 2)
- [x] /auth/refresh (session 3)
- [x] /auth/reset-password (session 3)
- [x] /users/search (session 4)
- [x] /users/bulk-create (session 4)
- [x] /roles/list (session 5)
- [x] /roles/assign (session 5)
- [x] /permissions/check (session 5)
- [ ] /auth/register   ← NEXT (session 6)
- [ ] /auth/verify-email
- [ ] ...30 more

## Environment Invariants
- `uv run pytest -q` must pass. Current: 203 tests, all green.
- `mypy src --strict` must pass. Current: clean.
- `ruff check src` must pass. Current: clean.
- Python 3.12+, FastAPI 0.115+, SQLAlchemy 2.0+
- Branch: `migration/fastapi`. Rebase before each session.

## Decisions Made
| Decision | Session | Rationale |
|----------|---------|-----------|
| FastAPI Depends for DI | 1 | Matches FastAPI idioms; cleaner than manual DI |
| JWT → Opaque token mapping | 3 | Refresh token rotation requires server-side state |
| Passlib[bcrypt] wrapper | 2 | Same hashes, pip-compatible, no bcrypt C-extension issues |

## Open Questions (need answer before continuing)
- /auth/register uses 2-step captcha. Product sign-off pending. **BLOCKER.**
- Should session tokens be JWT or opaque? Asked user session 7-28; awaiting.

## Failed Approaches (do not repeat)
- OAuthlib directly: 4 dependency conflicts. Switched to httpx + manual PKCE. (Session 1)
- Starlette Admin plugin: middleware ordering conflict with FastAPI Depends. Dropped. (Session 2)

## Last Session Summary (session 5, 2026-05-30)
- Touched: `src/auth/roles.py:1-145`, `src/auth/permissions.py:1-98`
- Tests added: `tests/auth/test_roles.py` (14 cases), `tests/auth/test_permissions.py` (9 cases)
- Cost: 28,400 tokens, 42 steps, 18 min wall
- Commit: `a3f8c91` on `migration/fastapi`
```

Key properties of a good STATE.md:

1. **Parseable.** The progress list is exactly checkboxes. The decisions table is markdown. An agent can grep for `← NEXT` to find its work item.
2. **Self-contained.** The coder does not need transcripts or memory to understand the task. STATE.md is sufficient to start working.
3. **Verifiable.** The evaluator can check "is the work item actually done?" by comparing the completed checkboxes against `git diff` and test results.
4. **Honest about blockers.** A blocker with no owner and no ETA is a time bomb. STATE.md surfaces it explicitly.

---

## Claude Code's Checkpointing Model

Claude Code (v2.x internals) implements a more granular form of continuity:

- **Session object**: `create → run → pause → destroy`. Sessions can be paused mid-work and resumed later, preserving the transcript, tool state, and in-progress todo list.
- **Failover mechanism**: If the API returns an unrecoverable error, the harness saves the current state and presents it for resumption.
- **Resume capability**: When resuming, the harness reloads the transcript, memory files, and `planning_state` (the todo list). The agent picks up where it left off.
- **Worktree isolation**: Each session can run in its own git worktree, enabling concurrent sessions without file-system collisions.

The key difference from STATE.md: Claude Code's checkpointing is *session-level* (resume the exact same session), while STATE.md continuity is *task-level* (a new session, possibly by a different person or model, picks up the task).

---

## Lyra Implementation: Session Continuity Design

Lyra's continuity system combines both approaches:

1. **Session checkpointing (resume the same session).** After every agent turn, Lyra writes a lightweight checkpoint: current turn number, todo list state, the last 5 turns of transcript, and the tool use context. If the harness crashes, the session can resume from the last checkpoint with < 1 turn of lost work.

2. **Task State Protocol (handoff between sessions).** For multi-session tasks, Lyra maintains a `TASK.md` (same format as STATE.md above) plus per-work-item `ITEM_NNN.md` files with detailed acceptance criteria. The coder agent reads `TASK.md` and the current item file, works only on that item, and updates both.

3. **Session budget enforcement.** Lyra's orchestrator enforces a hard session budget: max 60 steps AND max 20 wall-clock minutes, whichever comes first. At 15 minutes, the coder gets a warning: "You have 5 minutes. Wrap current work and update TASK.md." At 20 minutes, the session terminates. This prevents the "just one more endpoint" death spiral.

4. **Evaluator as pre-commit hook.** Lyra's evaluator (see chapter 11) runs as a pre-commit gate. The coder cannot commit until the evaluator passes. If the evaluator fails, the coder has 3 retries before the session terminates with a blocker recorded in TASK.md.

5. **Reconciliation on session start.** Before the coder starts working, Lyra reconciles the codebase state against TASK.md: "does the code actually reflect what TASK.md says is done?" If a completed work item's diff is not on the branch, the item is marked back to `pending` and re-done. This prevents state-file drift.

---

## Session Resumption: The Checkpoint vs. Handoff Spectrum

Continuity techniques fall on a spectrum from "perfect resumption" to "structured handoff":

```
Lossless ←————————————————————————————→ Portable

Checkpoint        Session Resume       Structured Handoff      Fresh Start
(save everything) (reload context)     (STATE.md + commit)     (read repo only)
     │                  │                      │                     │
     ▼                  ▼                      ▼                     ▼
Full process       Transcript +           Task state file         Clone repo,
snapshot.          todo state             + feature branch        read CLAUDE.md,
Huge file.         restored.              + diffs.                start from zero.
Not portable.      Same env required.     Portable.               No history.
                                           Different env OK.       Inefficient.
```

**Checkpoint** (left end): Save the entire process state -- transcript, model context, tool results, todo list, environment variables, open file handles. Restore produces an identical agent state. Used in Claude Code's internal failover mechanism. Impractical for cross-session handoff because the checkpoint is tied to a specific machine, model, and tool configuration.

**Session resume** (middle-left): Reload the transcript, `planning_state` (todo list), memory files, and tool use context. The agent picks up where it left off in the same environment. Claude Code's pause/resume implements this. Requires the same working directory, dependencies, and environment variables to be valid.

**Structured handoff** (middle-right): The agent reads `STATE.md` (or equivalent), the feature branch diff, and the task plan. It starts a fresh context window with this structured state. The most portable pattern -- a different person on a different machine with a different model can resume. Anthropic's three-agent harness uses this approach.

**Fresh start** (right end): Clone the repo, read project conventions, start from zero. No continuity. Acceptable only for trivial tasks.

Lyra defaults to **structured handoff** for cross-session work and uses **session resume** for same-day continuation. The boundary is configurable: if the session ended < 4 hours ago and the environment is unchanged, resume; otherwise, handoff.

## Session Budget Enforcement Pattern

A session without a hard budget is a session that never ends. Lyra's orchestrator enforces three simultaneous budgets:

| Budget Type | Limit | Warning | Hard Stop |
|------------|-------|---------|-----------|
| **Step budget** | 60 agent turns | At turn 50: "10 turns remaining. Wrap up." | At turn 60: session terminates |
| **Wall-clock budget** | 20 minutes | At 15 min: "5 minutes remaining. Update STATE.md." | At 20 min: session terminates |
| **Token budget** | 250K tokens | At 200K: "Token budget at 80%. Compact or exit." | At 250K: force compaction; if already at L4, terminate |

The 5-minute warning window is critical. It gives the coder enough time to: complete the current atomic operation, run the evaluator, update `STATE.md`, and commit. Without this window, the session terminates mid-operation with uncommitted changes.

The budget values are tunable per task type. A simple rename task gets 40 steps / 10 minutes. A complex refactor gets 80 steps / 30 minutes. The orchestrator reads `TASK.md`'s `estimated_effort` field to set the budget per work item.

## Variants and Related Techniques

- **Checkpointing (full state dump)**. Save the entire agent state -- transcript, tool results, model context, process image -- and resume from that exact point. Heavier, less portable, but lossless. Best for GPU-bound workflows.
- **Worktree-per-session**. Running each session in its own git worktree lets concurrent sessions coexist without file conflicts. The coder commits to a shared branch; worktrees isolate the working directory.
- **Episodic memory (Reflexion, chapter 14)**. Cross-episode learning from reflective summaries is orthogonal to state-file continuity -- you can do both: STATE.md tracks task progress; episodic memory tracks learning across tasks.
- **Cron agents / batch jobs.** For recurring work, continuity reduces to "run the agent on a schedule against this state file." An external scheduler (cron, Kubernetes CronJob, Airflow DAG) replaces human-initiated sessions.
- **Context reset (Anthropic 2025-2026)**. Instead of checkpointing, discard the entire context and rebuild from structured handoff files. The coder starts every session with a fresh context window -- no compaction, no context rot. Opus 4.6 largely resolved the "context anxiety" that made this necessary, but the pattern remains useful for very long tasks.

---

## Failure Modes and Anti-Patterns

- **State file drift.** Code says the endpoint is migrated; STATE.md says it is pending. Fix: reconciliation on session start -- scan the codebase to verify STATE.md's claims.
- **"Pick up where I left off" without reading invariants.** The coder starts coding immediately; misses that the branch needs rebasing or a dependency was upgraded. Fix: mandatory first step: read all environment invariants and verify they hold.
- **Too-large work items.** "Implement auth" takes 5 sessions; each session rediscovers context. Fix: decompose work items to <= 1 session of effort.
- **Too-small work items.** 100 items of 2-minute work each drown in session overhead. Fix: batch related micro-tasks into a single work item.
- **Uncommitted work.** Session ends with local changes but no commit; next session sees nothing. Rule: always end with `git commit` (or explicit "no progress, here's why" note in TASK.md).
- **Silent invariant violation.** The coder evolves the code but `mypy --strict` now fails. The evaluator catches this -- but only if it runs. Fix: evaluator is a pre-commit hook, not an optional step.
- **Blockers that never escalate.** A blocker sits in TASK.md for 10 sessions. Fix: escalation policy -- after 3 sessions of the same blocker, flag it for human intervention.

---

## When to Use (and When Not to)

**Use** multi-session continuity when:

- The task will exceed a single context window or wall-clock budget (estimated > 30 minutes or > 60 agent steps).
- You want autonomous overnight/weekend runs.
- Multiple humans or agent variants will collaborate on the same task.
- Progress must survive process crashes, OS restarts, or rate-limit windows.

**Do not** use it when:

- The task fits comfortably in one session -- the bookkeeping overhead exceeds the work.
- The task is highly interactive and depends on moment-to-moment human guidance.
- You cannot define evaluator-checkable invariants; without gates, continuity accumulates subtle drift.

---

## References

- Anthropic, "Effective harnesses for long-running agents" -- https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- Anthropic, "Harness design for long-running application development" (March 2026) -- https://www.anthropic.com/engineering/harness-design-long-running-apps
- InfoQ, "Anthropic Designs Three-Agent Harness" -- https://www.infoq.com/news/2026/04/anthropic-three-agent-harness-ai/
- ZenML LLMOps DB, "Long-Running Agent Harness for Multi-Context Software Development" -- https://www.zenml.io/llmops-database/long-running-agent-harness-for-multi-context-software-development
- GitHub, anthropics/cwc-long-running-agents -- https://github.com/anthropics/cwc-long-running-agents
- Cognition, "Devin's context engineering" -- https://cognition.ai/blog
- Anthropic Cookbook, "Context engineering: memory, compaction, and tool clearing" -- https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools
