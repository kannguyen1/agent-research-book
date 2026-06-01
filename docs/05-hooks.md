# 05 -- Hooks

**Definition.** Hooks are deterministic shell commands, HTTP calls, LLM invocations, or agent spawns that fire on harness events -- before or after a tool call, on user prompt submission, on session stop, on notification. They let the harness (not the model) enforce invariants, inject context, or reject actions that violate policy.

## Problem it solves

You cannot trust the model to enforce its own rules. If you tell the model "always run the linter after editing a file," it will follow the rule about 95% of the time -- which means approximately 1 in 20 turns you ship unlinted code. For security rules, that failure rate is catastrophic. Hooks are the escape hatch: they are code, not prompts. A `PostToolUse` hook on `Edit` that runs the linter is 100% reliable because the harness executes it deterministically, independent of the model's attention or compliance.

Hooks address three distinct needs:

1. **Deterministic enforcement.** Safety rules, compliance checks, and invariant maintenance must not depend on model attention. A `PreToolUse` hook on `Bash` that inspects the command for `rm -rf ~` is immune to prompt injection because it executes before the tool, not as part of the model's reasoning.

2. **Context injection.** External state -- git status, CI build results, the current sprint milestone -- changes between turns. Hooks inject this state into the context at defined lifecycle points so the model always sees current information without consuming tokens to query it.

3. **Observability.** Tool-level metrics (timing, exit codes, token consumption) are invisible to the model but critical for debugging and cost management. Hooks at `PostToolUse` and `SessionEnd` emit this data to logging infrastructure.

## Architecture: event lifecycle and hook chains

```
┌──────────────────────────────────────────────────────────────────┐
│                        SESSION LIFECYCLE                         │
│                                                                  │
│  SessionStart ──▶ UserPromptSubmit ──▶ ┌─────────────────────┐   │
│       │                    │            │   TOOL CYCLE (per call)│
│       │                    ▼            │                     │   │
│       │           context injected      │ PreToolUse ──┐      │   │
│       │                                │       │       ▼      │   │
│       │                                │       │  ┌─────────┐ │   │
│       │                                │       │  │ Matcher │ │   │
│       │                                │       │  │ (regex) │ │   │
│       │                                │       │  └────┬────┘ │   │
│       │                                │       │       ▼      │   │
│       │                                │       │  Hook Chain  │   │
│       │                                │       │  (ordered)   │   │
│       │                                │       │       │      │   │
│       │                                │       │  allow/deny  │   │
│       │                                │       ▼       │      │   │
│       │                                │   TOOL EXECUTES │     │   │
│       │                                │       │       │      │   │
│       │                                │       ▼       │      │   │
│       │                                │  PostToolUse ─┘      │   │
│       │                                │  PostToolUseFailure  │   │
│       │                                └─────────┬───────────┘   │
│       │                                          │               │
│       ▼                                          ▼               │
│  ┌─────────┐                               PreCompact            │
│  │  STOP   │◀────── model finishes ──────── PostCompact          │
│  │  hook   │                                                     │
│  └────┬────┘                              ConfigChange           │
│       │                                   Notification           │
│       ▼                                                        │
│  continue? Y/N ──▶ SessionEnd                                  │
└──────────────────────────────────────────────────────────────────┘
```

**Figure 1.** The hook event lifecycle. Events fire at deterministic points: session boundaries, user interactions, tool call wrap-around, compaction, and agent stop. Each event can trigger a chain of hooks.

## Event catalog

Claude Code defines 16+ hook events. The most important:

| Event | Fires when | Blockable? | Primary use case |
|---|---|---|---|
| **PreToolUse** | Before any tool executes | Yes (exit 2) | Validation, blocking dangerous calls, modifying inputs |
| **PostToolUse** | After a tool call succeeds | No (but can add system message) | Linting, logging, reacting to results |
| **PostToolUseFailure** | After a tool call fails | Yes | Retry logic, error classification |
| **UserPromptSubmit** | User sends a prompt | No (stdout prepends to prompt) | Injecting repo state, git status, CI results |
| **Stop** | Agent finishes a response | Yes (`"decision": "block"`) | Completeness checks, enforcing test runs |
| **SubagentStart** | Subagent task begins | No | Observability, context injection for subagents |
| **SubagentStop** | Subagent task completes | Yes | Passing results to parent, enforcing output format |
| **PreCompact** | Before context compaction | No | Saving state to survive compaction |
| **PostCompact** | After context compaction | No | Verifying compaction preserved critical state |
| **PermissionRequest** | Permission dialog would open | Yes (allow/deny) | Automating permission decisions |
| **SessionStart** | Session begins | No | Loading environment, setting up state |
| **SessionEnd** | Session ends | No | Cleanup, logging final metrics |
| **Notification** | System notification | No | Desktop alerts, Slack messages, webhooks |
| **StopFailure** | Turn ends due to API error | No | Error recovery, retry with fallback model |
| **PermissionDenied** | Auto-mode classifier denies tool | Yes (retry) | Custom retry logic for denied actions |

## Communication protocol

Hooks communicate with the harness via a JSON-over-stdin/stdout protocol:

```
Claude Code ──stdin (JSON payload)──▶ Hook Script
Claude Code ◀──stdout (JSON response)── Hook Script
Claude Code ◀──stderr (error message)─── Hook Script
Claude Code ◀──exit code───────────────── Hook Script
```

### stdin payload (representative)

```json
{
  "session_id": "abc123...",
  "transcript_path": "/path/to/transcript.json",
  "cwd": "/home/user/project",
  "permission_mode": "default",
  "hook_event_name": "PreToolUse",
  "tool_name": "Bash",
  "tool_use_id": "toolu_xyz",
  "tool_input": {
    "command": "rm -rf /tmp/build"
  }
}
```

### Exit codes

| Exit code | Meaning | Behavior |
|---|---|---|
| **0** | Success | stdout parsed for JSON; for SessionStart/UserPromptSubmit, plain text becomes context |
| **2** | Blocking error | stderr shown as error message; the tool call / agent action is **prevented** |
| **1 / other** | Non-blocking error | Notice shown in transcript; execution continues |

Exit code 2 is the only blocking exit code. Exit 1 is non-blocking, unlike Unix convention.

### stdout response -- universal fields

```json
{
  "continue": true,
  "stopReason": "message when continue: false",
  "suppressOutput": false,
  "systemMessage": "warning displayed to user",
  "additionalContext": { "arbitrary": "data" },
  "reason": "feedback for Claude, not shown to user"
}
```

### Event-specific decision formats

**PreToolUse** -- permission control:
```json
{
  "hookSpecificOutput": {
    "hookEventName": "PreToolUse",
    "permissionDecision": "deny",
    "permissionDecisionReason": "Destructive command blocked by hook"
  }
}
```
Values: `"allow"` | `"deny"` | `"ask"` | `"defer"`. Precedence across multiple hooks: `deny > defer > ask > allow`.

**Stop** -- continue or finish:
```json
{
  "continue": true,
  "reason": "Task not yet complete -- 3 of 5 test files have no coverage"
}
```

**PermissionRequest** -- automated allow/deny:
```json
{
  "hookSpecificOutput": {
    "decision": { "behavior": "allow" },
    "updatedInput": { "command": "npm test -- --coverage" }
  }
}
```

## Hook chains and execution order

Multiple hooks on the same event run in registration order. The chain halts early if any hook returns exit code 2 (block). The harness concatenates `additionalContext` from all hooks and injects it into the model's context.

```
PreToolUse on Bash:
  Hook 1: block-rm.sh      → exit 0 (allow)
  Hook 2: audit-network.sh  → exit 2 (deny) ← CHAIN HALTS HERE
  Hook 3: inject-context.sh → never executed
```

**Hook cascading.** A hook should not trigger a tool call that fires the same hook event, creating an infinite chain. The harness does not automatically detect this; it is the hook author's responsibility to ensure idempotency.

## Common hook patterns

### Pattern 1: Safety gate (PreToolUse)

Block destructive commands before they execute:

```bash
#!/bin/bash
# ~/bin/audit-bash.sh -- blocks dangerous Bash commands
INPUT=$(cat)
CMD=$(echo "$INPUT" | jq -r '.tool_input.command // ""')

DANGEROUS_PATTERNS='rm -rf /|:(){ :\|:& };:|mkfs\.|dd if=.* of=/dev/|curl.*\|.*sh'
if echo "$CMD" | grep -qE "$DANGEROUS_PATTERNS"; then
  jq -n '{
    hookSpecificOutput: {
      hookEventName: "PreToolUse",
      permissionDecision: "deny",
      permissionDecisionReason: "Destructive command pattern blocked"
    }
  }'
  exit 2
fi
exit 0
```

### Pattern 2: Auto-lint after edits (PostToolUse)

```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "npx eslint --fix ${CLAUDE_FILE_PATHS} 2>&1 || true"
      }]
    }]
  }
}
```

Key detail: `|| true` ensures the hook always exits 0. The lint output is visible in the transcript but never blocks the agent -- a deliberate choice for iteration speed over enforcement strictness.

### Pattern 3: Context injection (UserPromptSubmit)

```json
{
  "hooks": {
    "UserPromptSubmit": [{
      "hooks": [{
        "type": "command",
        "command": "echo '--- Current State ---' && git status --porcelain | head -20 && echo '--- Recent Commits ---' && git log -3 --oneline"
      }]
    }]
  }
}
```

The hook's stdout is prepended to the user's prompt. The model sees current git state before every user message, without consuming context-turns to query it.

### Pattern 4: Completeness enforcement (Stop)

```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{
        "type": "command",
        "command": "python3 ~/bin/check-completeness.py"
      }]
    }]
  }
}
```

```python
# check-completeness.py
import json, sys
data = json.load(sys.stdin)
# Check: did the agent run tests for all modified files?
# Check: did the agent address all TODO items?
# If not, return {"continue": true, "reason": "..."}
```

### Pattern 5: Subagent-to-parent bridging (SubagentStop)

This is the most creative pattern, using "block" as a context-passing mechanism:

```bash
#!/bin/bash
# SubagentStop hook: pass summary back to parent
INPUT=$(cat)
SUMMARY=$(echo "$INPUT" | jq -r '.result // ""' | head -c 2000)

jq -n --arg summary "$SUMMARY" '{
  decision: "block",
  reason: $summary
}'
```

The reason string is injected into the parent agent's context as if it were an error message -- but it carries the subagent's findings, effectively bridging the isolation gap.

## Lyra's HookEngine design

Lyra implements a `HookEngine` that generalizes the Claude Code model with programmatic composability:

```python
class HookEngine:
    """
    Manages hook registration, matching, and execution.

    Hooks are registered as callable objects with event filters.
    The engine evaluates hooks in registration order, short-circuiting
    on the first block (exit code 2 equivalent).
    """

    def __init__(self):
        self._hooks: dict[str, list[HookHandler]] = defaultdict(list)

    def register(self, event: str, matcher: str,
                 handler: Callable[[HookContext], HookResult],
                 priority: int = 0):
        """Register a hook handler with a regex matcher."""
        self._hooks[event].append(
            HookHandler(matcher=re.compile(matcher),
                        handler=handler,
                        priority=priority)
        )

    def fire(self, event: str, ctx: HookContext) -> HookResult:
        """Fire all matching hooks for an event. Returns aggregate result."""
        handlers = sorted(self._hooks.get(event, []),
                          key=lambda h: h.priority, reverse=True)

        aggregate = HookResult.allow()
        for h in handlers:
            if not h.matcher.match(ctx.tool_name or "*"):
                continue
            result = h.handler(ctx)
            aggregate = aggregate.merge(result)
            if result.is_block():
                break  # Short-circuit on block
        return aggregate

    # Built-in event points:
    # fire("PreToolUse", ctx)  -- called before any tool executes
    # fire("PostToolUse", ctx) -- called after successful tool execution
    # fire("Stop", ctx)        -- called when agent finishes response
    # fire("SessionStart", ctx) -- called on session initialization
```

**Key design decisions:**

1. **Priority-based ordering.** Higher priority hooks run first. System-level safety hooks run at priority 100; user-level convenience hooks run at priority 0. This ensures a safety hook always evaluates before a formatting hook on the same event.

2. **Aggregate result semantics.** When multiple hooks fire on the same event, results merge: deny takes precedence over ask, ask over allow, allow over defer. A single deny blocks the action regardless of what other hooks return.

3. **Context immutability.** Hook handlers receive a `HookContext` snapshot and return a `HookResult`. They cannot mutate the context directly; the engine applies result side effects (additionalContext injection, systemMessage display) after all hooks have fired.

4. **Extensible event model.** New event types can be registered at runtime: `hook_engine.register_event("PreCommit", ...)`. This lets plugins and skills define their own lifecycle points.

**Lyra-specific built-in hooks:**

- **`PathGuardHook`** (priority 100, PreToolUse on Write/Edit): Blocks writes to protected paths (`.git/`, `.claude/`, system config files) regardless of permission mode.
- **`LintOnEditHook`** (priority 10, PostToolUse on Edit/Write): Runs the project's linter on changed files and appends results as `additionalContext`.
- **`AutoCommitHook`** (priority 5, PostToolUse on Edit/Write): Automatically stages and commits changes with a descriptive message, ensuring every edit is versioned.
- **`SubagentBridgeHook`** (priority 20, SubagentStop): Writes subagent results to the shared context file and injects them into the parent via `additionalContext`.

## Failure modes and anti-patterns

**Slow hooks.** A 10-second lint on `PostToolUse(Edit)` multiplied across a 50-step session is 8 minutes of dead time. Fix: make hooks incremental (lint only the changed file via `CLAUDE_FILE_PATHS`), run async where correctness allows, or move to `Stop` (once per turn, not once per edit).

**Hooks that talk to the model (too much).** If the hook's stdout is long, it leaks into context every turn, defeating the purpose of keeping context tight. Keep output structured and short. Use `additionalContext` for structured data; use `systemMessage` only for brief user-facing warnings.

**Hook cascades.** Hook A triggers tool B, whose `PostToolUse` hook C triggers tool D. The harness does not prevent this. Debugging becomes nightmarish. Keep hooks idempotent and avoid chains by design.

**Secret leakage.** A hook that echoes environment variables to stdout writes them into the transcript. Audit hook output channels. Secrets should never leave the hook script's process.

**Silent blocking.** A `PreToolUse` hook returns exit 2 without a clear `permissionDecisionReason`. The model does not know why its action failed and retries the same action with slightly different parameters, triggering the block again. Always include a clear reason message; the harness relays it to the model.

**Over-reliance.** If the model needs 12 hooks to behave, the system prompt probably needs rewriting. Hooks are safety nets, not the first line of correctness. A hook that enforces "always write tests" suggests the model was not instructed to do so in the first place.

**Matcher regex too broad.** `matcher: "*"` on `PreToolUse` fires on every tool call including `Read`, `Grep`, and internal harness operations. This adds latency to the hot path and generates noise. Match as narrowly as possible.

## When to use (and when not to)

**Use** hooks when:

- A rule must be enforced deterministically (safety, compliance, "always run X after Y").
- You need observability the model cannot provide (timing, cost, exit codes).
- You need to inject live external state on every prompt.
- A policy decision benefits from code (regex, auth checks, API lookups) rather than prompting.
- You need to bridge context between isolated components (subagent-to-parent, session-to-session).

**Don't use** hooks when:

- The rule is a preference the model generally follows -- put it in the system prompt.
- The hook would run a 30-second process on every edit -- reach for a different lifecycle point.
- You would be better off with a tighter permission rule or a narrower tool allowlist.
- The hook's logic is simple enough to express as a `permissions.deny` rule in settings.json.

## Origins and lineage

- **Emacs hooks (1980s).** The original "hook" concept in interactive software: `after-save-hook`, `before-save-hook`. The idea of deterministic code executing at defined lifecycle points predates LLMs by decades.
- **Git hooks (2005).** `pre-commit`, `post-commit`, `pre-push` established the pattern of scriptable, exit-code-gated lifecycle automation in developer tooling. Claude Code hooks are a direct conceptual descendant.
- **Webhook pattern (2007).** Jeff Lindsay's "webhooks" concept -- HTTP callbacks on events -- established the pattern of user-registered event handlers in platform design.
- **Claude Code hooks (2024).** The first production harness to expose the agent loop's internal events as hookable lifecycle points with JSON protocol communication. Introduced the exit-code-2 blocking convention and the `permissionDecision` allow/deny/ask/defer model.
- **Lyra HookEngine (2025).** Generalized the Claude Code model with priority-based ordering, aggregate result semantics, composable hook handlers, and an extensible event model. Made hooks programmatically composable rather than purely file-configured.
- **Harness-engineering library (2025).** Gareth Roberts' open-source toolbox provided policy-level abstractions (`AllowList`, `DenyList`, `ArgumentMatcher`) that can be wired into hook handlers, bridging the gap between configuration and programmatic enforcement.

## References

- Claude Code docs, Hooks -- <https://code.claude.com/docs/en/hooks>
- Anthropic Engineering, "Building agents with the Claude Agent SDK" -- <https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk>
- Anthropic, official hook-development skill -- <https://github.com/anthropics/claude-code/blob/main/plugins/plugin-dev/skills/hook-development/SKILL.md>
- Community hook examples (27 documented hooks) -- <https://github.com/shanraisshan/claude-code-hooks>
- Community hook reference (cc-foundry) -- <https://github.com/xobotyi/cc-foundry/blob/master/plugins/ai-helpers/skills/claude-code-sdk/references/hooks.md>
- debugg.ai, "Pre-Prompt Middleware with Claude Code Hooks" -- <https://debugg.ai/resources/pre-prompt-middleware-claude-code-hooks-enforce-pm-and-coding-standards>
- alexop.dev, "Understanding Claude Code's Full Stack" -- <https://alexop.dev/posts/understanding-claude-code-full-stack/>
- awesome-claude-code (community curation) -- <https://github.com/hesreallyhim/awesome-claude-code>
- harneiss-engineering (Gareth Roberts) -- <https://github.com/dr-gareth-roberts/harness-engineering>
