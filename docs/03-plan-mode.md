# 03 -- Plan Mode

**Definition.** Plan Mode is a harness state in which the agent can read, search, and reason but cannot mutate anything. It produces an explicit plan artifact that the user (or a downstream agent) approves before execution resumes with write permissions. The core invariant: **no tool in the model's schema accepts write operations** during plan mode.

## Problem it solves

Agents tend to conflate exploration with execution: they start editing before they finish understanding. This leaks cost (edits that have to be undone), risk (wrong-file modifications), and trust (users watching the agent change things they did not ask for).

Beyond the obvious "don't edit yet," plan mode solves three deeper problems:

1. **Intent alignment.** A plan artifact is an auditable checkpoint. The user sees exactly what the agent intends to do, in what order, and why -- *before* any file changes. Misunderstandings are corrected at understanding-cost, not at implementation-cost.

2. **The "twenty-minute tangent" problem.** Unconstrained agents tend to chase a wrong approach deep into the codebase before realizing it is wrong. Plan mode forces a commitment-to-approach early. If the plan is wrong, the waste is the planning session, not the implementation session.

3. **Requirement ambiguity surfacing.** When the agent cannot execute, it must ask clarifying questions. The plan artifact makes ambiguity explicit: a plan's "Scope & decisions" section forces the agent to state assumptions, and the human review catches those that were wrong.

Plan mode is also the structural prerequisite for the "diverge then converge" design workflow: broad exploration (read-only, wide searches, multiple hypotheses) narrows into a committed plan (concrete files, concrete changes) before a single file is touched.

## Architecture: the plan mode state machine

```
                         ┌──────────────────────┐
                         │    NORMAL MODE        │
                         │  (read + write tools) │
                         └──────────┬───────────┘
                                    │ EnterPlanMode tool called
                                    │ (saves prePlanMode, activates
                                    │  plan-mode permission context)
                                    ▼
                         ┌──────────────────────┐
                         │    PLAN MODE          │
                         │  ┌─────────────────┐  │
                         │  │ 1. UNDERSTAND   │  │  ← Read, Grep, Glob, WebFetch
                         │  │    Map request   │  │     (all read-only tools)
                         │  │    to real code  │  │
                         │  └────────┬────────┘  │
                         │           ▼            │
                         │  ┌─────────────────┐  │
                         │  │ 2. DESIGN       │  │  ← Optionally spawn Plan
                         │  │    Propose       │  │     subagent for alternative view
                         │  │    approach      │  │
                         │  └────────┬────────┘  │
                         │           ▼            │
                         │  ┌─────────────────┐  │
                         │  │ 3. REVIEW       │  │  ← Read critical files
                         │  │    Read files    │  │     the plan will touch
                         │  │    plan touches  │  │
                         │  └────────┬────────┘  │
                         │           ▼            │
                         │  ┌─────────────────┐  │
                         │  │ 4. FINAL PLAN   │  │  ← Write plan file
                         │  │    Write plan.md │  │     (the ONLY write allowed)
                         │  └────────┬────────┘  │
                         │           ▼            │
                         │  ┌─────────────────┐  │
                         │  │ 5. CONFIRM      │  │  ← ExitPlanMode OR
                         │  │    AskUserQuestion│  │     AskUserQuestion
                         │  │    or ExitPlan   │  │
                         │  └────────┬────────┘  │
                         └───────────┼───────────┘
                                     │ ExitPlanMode tool called
                                     │ (restores prePlanMode; circuit-breaker:
                                     │  if auto-mode closed, falls back to default)
                                     ▼
                         ┌──────────────────────┐
                         │    NORMAL MODE        │
                         │  (plan file injected  │
                         │   into system prompt) │
                         └──────────────────────┘
```

**Figure 1.** Plan mode as a state machine. The five-phase workflow (Understanding, Design, Review, Final Plan, Confirm) runs entirely under read-only constraints. The exit gate restores the original mode with a circuit-breaker safety check.

## Mechanism: schema gating as a hard invariant

Plan mode is not a prompt-level suggestion ("please don't edit files"). It is implemented as a **schema gate**: write-capable tools are removed from the model's available tool definitions entirely. The model cannot call `Edit`, `Write`, `Bash` (non-readonly), or any write-capable MCP tool because those tools do not exist in its function-calling schema.

### The EnterPlanMode / ExitPlanMode gate pair

Claude Code implements the gate through a dedicated tool pair:

1. **`EnterPlanModeTool`** triggers a permissions context switch. It saves the current mode to `prePlanMode`, runs a classifier activation via `prepareContextForPlanMode`, and swaps the permissions context to plan-mode configuration. Sub-agents are blocked from entering Plan Mode (architectural constraint to prevent orphaned approval requests).

2. **`ExitPlanModeV2Tool`** restores the original permissions from `prePlanMode`. It includes a circuit-breaker: if the original mode was `auto` but the auto-mode gate has been closed during the planning session (e.g., due to a denial-limit trip), it falls back to `default` mode to prevent bypassing newly activated safety restrictions.

### Triple injection for persistent enforcement

Plan mode instructions are injected at three points in every response cycle, ensuring the constraint cannot be lost to context compaction or attention decay:

```
[System Instructions]
        ↓
[Tool Definitions]           ← Write tools ABSENT from schema
        ↓
<system-reminder>            ← Injection Point 1: CLAUDE.md + mode flag
        ↓
[User Message]
        ↓
<system-reminder>            ← Injection Point 2: Plan mode directive
        ↓
[Assistant Response]
        ↓
[After any tool use]
        ↓
<system-reminder>            ← Injection Point 3: Plan mode directive (repeated)
```

The injected directive reads: *"Plan mode is active. You MUST NOT make any edits, run any non-readonly tools (including changing configs or making commits), or otherwise make any changes to the system. This supersedes any other instructions you have received."*

### Tool-level enforcement (v2.1.136+)

As of v2.1.136, plan-mode write blocks are unconditional. File writes are blocked even when a permissive `Edit(...)` rule exists in `permissions.allow`. Previously, an `Edit(...)` rule could let writes through in plan mode -- that bypass is now closed. This closing of the loophole was in response to documented escape bugs (e.g., Issue #6716 where the agent executed `Bash(cat > ...)` and `python3` despite the plan mode indicator).

### Mode-specific permission schemas (proposed enhancement)

A community proposal (Issue [#2058](https://github.com/anthropics/claude-code/issues/2058)) formalizes the split with explicit read-only allowlists:

```json
{
  "permissions": {
    "allow": [
      "Bash(git:*)",
      "Bash(npm:*)",
      "Write",
      "Edit"
    ],
    "allowReadonly": [
      "Bash(ls:*)",
      "Bash(grep:*)",
      "Bash(git log:*)",
      "Read",
      "Glob",
      "WebFetch"
    ],
    "deny": [
      "Bash(sudo:*)",
      "Bash(rm -rf:*)"
    ]
  }
}
```

When in plan mode, only `allowReadonly` tools are available. `deny` always takes precedence.

## The plan file: the only mutable resource

The plan file is the single artifact produced during plan mode -- stored at `.claude/plans/{prompt-derived-name}.md`. It is the *only* file the agent can write. This single-file-is-mutable policy preserves "plan-only" as a hard invariant: the agent can record its intent, but cannot act on it.

```markdown
# Plan: <one-line task title>

## Context
<Why this change, what prompted it, what outcome the user wants.>

## Scope & decisions (confirmed with user)
- decision 1
- decision 2

## Technique / approach
<One recommended approach only; no ABC analysis. State assumptions.>

## Files to modify
- `path/to/file.ts:42` -- change X because Y
- `path/to/test.ts` -- add test for Z

## Reused components
- Existing util `foo()` at `lib/foo.ts:12` -- reused, not reimplemented.

## Verification
- Run `npm test -- foo.test.ts`.
- Manual: open `/settings`, toggle X, confirm Y.

## Non-goals
- Not touching the auth module.
- Not refactoring error handling.
```

The *Context*, *Reused components*, and *Verification* sections are non-negotiable. A plan without verification is a wish. A plan without reused-components is reimplementation. A plan without context is unmoored.

### Plan persistence and recovery

Plans survive context-clearing events via a three-layer recovery system:

1. **Layer 1:** `tool_use input` from `ExitPlanMode` -- most reliable, API-protocol guaranteed.
2. **Layer 2:** User message `planContent` field -- survives `clear context`.
3. **Layer 3:** Attachment message with `plan_file_reference` -- survives auto-compact.

After approval, the plan file path is pinned into the execution phase's system prompt. A pre-commit hook can then check that each edit touches a file listed in the plan, catching plan drift.

## Comparison: plan-then-execute across systems

Four major coding agents implement plan-then-execute differently:

### Claude Code: permission-gated plan mode

The agent enters a read-only permission context. The model's tool schema is filtered to exclude writes. The plan is produced as a file artifact, approved by the user, then executed in normal mode with the plan injected into the system prompt. Strengths: hard enforcement (schema gate), persistent artifact (plan file), circuit-breaker on exit. Weaknesses: rigid two-phase model, no iterative replanning within a single session without user intervention.

### OpenHands: ReadOnlyAgent delegation

OpenHands (formerly OpenDevin) implements plan mode via agent delegation: switching to plan mode dispatches a `ReadOnlyAgent` whose action space contains only read operations. Plan artifacts are written to `PLAN.md`. Switching back dispatches a `AgentFinishAction` that returns control to the main `CodeActAgent`, which auto-injects the plan as a context summary. Strengths: context isolation (planning does not pollute the main agent), paves the way for parallel agents. Weaknesses: delegation overhead, separate agent means the planner cannot leverage the executing agent's running state.

### Aider: Architect/Editor split

Aider's plan-then-execute uses a two-model split: an "architect" model (e.g., Opus) plans the changes and explains reasoning, then an "editor" model (e.g., Sonnet) implements them. Both models run in the same session; the architect's output becomes the editor's prompt. Strengths: simple, leverages model strength differences (reasoning vs. coding). Weaknesses: no hard enforcement (the editor can deviate from the architect's plan since it is prompt-level only), no suspension of write tools during planning.

### Cline (VS Code): Plan / Act modes

Cline implements a Plan/Act split with hard enforcement: in Plan mode, the agent proposes concrete steps but is blocked from all execution. After user approval, Act mode executes step-by-step, still requiring per-step permission for writes and shell commands. Strengths: the cleanest human-in-the-loop experience, checkpoint-based rollback. Weaknesses: highest approval overhead, less suitable for autonomous workflows.

### Comparison matrix

| Dimension | Claude Code | OpenHands | Aider | Cline |
|---|---|---|---|---|
| Enforcement | Schema gate (hard) | Agent delegation (hard) | Prompt-level (soft) | UI gate (hard) |
| Planning model | Same agent, filtered tools | Separate ReadOnlyAgent | Separate "architect" model | Same agent, filtered tools |
| Artifact | Plan file (.md) | PLAN.md | Architect's message | Plan steps in UI |
| Approval | User reviews plan file | User switches mode | User reviews commit-by-commit | User approves plan then each step |
| Replanning | Re-enter plan mode | Re-delegate to ReadOnlyAgent | Ask architect model again | Switch back to Plan mode |
| Sandboxing | No (host filesystem) | Docker containers | No (host filesystem) | No (host filesystem) |

## Failure modes and anti-patterns

**Plan inflation.** The agent writes a 3,000-word plan nobody reads. The plan becomes a compliance artifact rather than a decision artifact. Mitigation: length discipline in the template. If a section would be boilerplate, remove it. A good plan is 200-500 words, not 2,000.

**Planning in the wind.** The agent proposes a plan without reading the code first; the plan turns out to be impossible. Mitigation: enforce a minimum exploration step count before `ExitPlanMode` can be called, or require the plan to cite specific `file:line` references for at least 3 critical files.

**Plan drift after approval.** The plan said A, the execution did B. Mitigation: after approval, the plan file becomes part of the system prompt for the execution phase, and a pre-commit hook checks that each edit touches a file listed in the plan. Lyra's `PlanGuardedRunner` enforces this programmatically (see below).

**Approval fatigue.** If every action needs a plan, users stop reading plans. Mitigation: reserve plan mode for non-trivial or destructive tasks. A typo fix does not need a plan.

**Forgetting the plan exists.** Multi-hour sessions lose the plan to context compaction. Mitigation: pin the plan file path into memory so compaction preserves it. Lyra's approach: the plan file path is injected at Layer 3 (attachment message) which survives auto-compact.

**Semantic confusion: plan mode vs. read-only mode.** Plan mode steers the agent toward producing structured plans; users also want a pure read-only interactive mode for collaborative exploration without the plan-formatting bias. These are distinct use cases but share the same permission posture. Aider's `/ask` mode (read-only, no plan format) is a cleaner separation.

**Execution escape.** The agent in plan mode finds a write-capable tool that slipped through the schema filter (e.g., an MCP tool not properly gated). Mitigation: the bypass closure in v2.1.136 (unconditional write blocking regardless of `permissions.allow`) and systematic auditing of all MCP tools for write capability before registering them.

## Lyra-specific implementation

Lyra implements Plan Mode through its `PlanGuardedRunner`, which extends the Claude Code model with programmatic enforcement:

**PlanGuardedRunner.** A runner wrapper that loads an approved plan file and enforces conformance. The guard operates on three axes:

1. **File allowlisting.** Only files listed in the plan's "Files to modify" section can be written to. Any `Edit` or `Write` targeting an unlisted file is blocked at the PreToolUse hook level.

2. **Step budget alignment.** The plan declares an estimated step count. If execution exceeds 2x the estimate, the guard pauses execution and asks whether the plan should be revised. This catches the "20-minute tangent" before it becomes a 40-minute tangent.

3. **Verification gating.** Before execution can be marked complete, the guard verifies that every verification step in the plan has been executed (by scanning the transcript for matching tool calls). A verification step that was never run is a red flag.

```python
class PlanGuardedRunner:
    """Wraps a runner to enforce plan conformance."""

    def __init__(self, runner, plan: Plan, strict: bool = True):
        self._runner = runner
        self._plan = plan
        self._strict = strict
        self._allowlisted_files = set(plan.files_to_modify)
        self._verified_steps = set()

    def pre_tool_use(self, tool_name: str, tool_input: dict) -> bool:
        if tool_name in ("Write", "Edit"):
            target = tool_input.get("file_path", "")
            if target not in self._allowlisted_files:
                if self._strict:
                    return False  # block
                return self._ask_user(target)  # prompt for override
        return True

    def post_tool_use(self, tool_name: str, tool_input: dict, result):
        for step in self._plan.verification_steps:
            if step.matches(tool_name, tool_input):
                self._verified_steps.add(step.id)

    def can_complete(self) -> bool:
        missing = [s for s in self._plan.verification_steps
                   if s.id not in self._verified_steps]
        return len(missing) == 0
```

**Plan revision loop.** Lyra supports iterative replanning within a single session: when execution hits an obstacle that invalidates the plan, the agent can call `ReplanTool` which temporarily re-enters read-only mode, updates the plan file, and resumes execution with the revised plan. This avoids the Claude Code pattern of "exit entirely and start a new plan mode session."

## When to use (and when not to)

**Use** Plan Mode when:

- The task spans more than ~5 file edits across multiple modules.
- The blast radius is non-trivial (destructive migrations, schema changes, auth changes).
- You are collaborating with a human reviewer who wants an artifact to approve.
- The requirements are ambiguous -- planning forces the ambiguity to surface early.
- The codebase is unfamiliar -- read-only exploration prevents costly wrong turns.

**Don't use** Plan Mode when:

- The task is a one-line fix, a typo, or a known mechanical refactor.
- The user has explicitly asked for direct action ("just do it").
- The agent is already in a tight iteration loop where feedback is fast and cheap.
- The plan-writing overhead exceeds the cost of a wrong edit.

## Origins and lineage

- **Plan-and-Solve prompting (2023).** arXiv:2305.04091 by Wang et al. introduced the "plan then solve" prompting strategy, showing that a dedicated planning step before execution improved reasoning accuracy. This was a prompt-level technique with no permission enforcement.
- **Tree of Thoughts (2023).** Yao et al.'s ToT framework (arXiv:2305.10601) introduced the "generate candidate plans, evaluate, backtrack" pattern that underpins the diverge-then-converge planning workflow.
- **Claude Code Plan Mode (2024).** The first production harness to make plan-then-execute a permission-gated state rather than a prompt convention. Introduced the EnterPlanMode/ExitPlanMode tool pair with schema-level tool filtering.
- **OpenHands ReadOnlyAgent (2024).** Extended plan-then-execute with agent delegation: a separate agent with a read-only action space produces the plan, cleanly separating planning context from execution context.
- **Lyra PlanGuardedRunner (2025).** Added programmatic plan conformance enforcement, closing the gap between "the plan said X" and "the agent actually did X."

## References

- Claude Code docs, Plan Mode -- <https://docs.claude.com/en/docs/claude-code/sub-agents>
- Claude Code Issue #2058, "Mode-specific permissions" -- <https://github.com/anthropics/claude-code/issues/2058>
- Claude Code Issue #2469, "Plan mode not working as expected" -- <https://github.com/anthropics/claude-code/issues/2469>
- Claude Code Issue #6716, "Plan Mode Failure: agent executes commands instead of planning" -- <https://github.com/anthropics/claude-code/issues/6716>
- OpenHands Issue #557, "Introduce Ask/Plan mode" -- <https://github.com/OpenHands/agent-sdk/issues/557>
- Google Gemini CLI Issue #4666, "Introduce Plan Mode" -- <https://github.com/google-gemini/gemini-cli/issues/4666>
- Plan-and-Solve prompting, arXiv:2305.04091 -- <https://arxiv.org/abs/2305.04091>
- Tree of Thoughts, arXiv:2305.10601 -- <https://arxiv.org/abs/2305.10601>
- Anthropic Engineering, "Harness design for long-running application development" -- <https://www.anthropic.com/engineering/harness-design-long-running-apps>
- SDpower blog, "Claude Code Subagents and Plan Mode" -- <https://blog.sd.idv.tw/en/posts/2025-11-01_claude-code-subagents-and-plan-mode-guide/>
