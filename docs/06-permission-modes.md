# 06 -- Permission Modes

**Definition.** Permission modes are named postures that control which tool calls run automatically, which require user approval, and which are forbidden outright. They let an agent and its user move along a gradient of autonomy without reconfiguring per-tool rules from scratch. A mode is a coarse dial; rules and hooks are the fine-grained controls layered beneath it.

## Problem it solves

Agents perform a wide range of tool calls -- some trivial (`Read`), some risky (`git push`, `Bash rm`). A binary "ask every time" is unusably noisy; "ask for nothing" is a ticking time bomb. Permission modes solve four interconnected problems:

1. **Gradient of trust.** Users want different postures at different times: tight control during an unfamiliar task, relaxed approvals during a tight iteration loop, full delegation for an overnight run. Modes encode those postures as first-class, switchable states.

2. **Trust bootstrapping.** As users build confidence in an agent's judgment, they can shift to a more permissive mode without editing per-tool allowlists. The mode ladder (Plan -> Default -> acceptEdits -> bypass) is a progressive trust journey.

3. **Cognitive offload.** Without modes, the user must evaluate every tool call. With `acceptEdits`, the user delegates the decision for edits to the harness, reserving their attention for Bash and network calls. This is the difference between supervising an intern who asks about every keystroke and one who only escalates meaningful decisions.

4. **Safety composability.** Modes, rules, and hooks compose into a layered defense. A mode sets the baseline posture; rules carve out exceptions; hooks enforce dynamic conditions. No single layer must be perfect because the layers backstop each other.

## Architecture: the 8-layer decision chain

When the agent attempts a tool call, it passes through an 8-layer decision chain. This is not a simple if-else -- it is a structured cascade where deny always beats allow, and earlier layers are harder to override:

```
┌─────────────────────────────────────────────────────────────────────┐
│  TOOL CALL REQUESTED by model                                       │
│                         │                                           │
│                         ▼                                           │
│  ╔═══════════════════════════════════════════════════════════════╗  │
│  ║  LAYER 1: HARD DENY (cannot be bypassed)                     ║  │
│  ║  ┌──────────────────────────────────────────────────────────┐║  │
│  ║  │ 1a. Hard Deny Rules     │ Explicit deny in settings.json │║  │
│  ║  │ 1b. Ask Rules           │ Force user dialog              │║  │
│  ║  │ 1c. Tool Self-Check     │ checkPermissions() callback    │║  │
│  ║  │ 1d. Tool Internal Deny  │ Tool logic refuses (e.g.,      │║  │
│  ║  │                         │ rm -rf / rejected by tool)     │║  │
│  ║  │ 1e. User Interaction    │ AskUserQuestion type tools     │║  │
│  ║  │     Required            │ must always prompt             │║  │
│  ║  │ 1f. Content-Level Ask   │ Argument pattern match triggers│║  │
│  ║  │                         │ ask (e.g., "Bash(git push:*)") │║  │
│  ║  │ 1g. Protected Paths     │ .git/, .claude/, shell configs │║  │
│  ║  │     (bypass-immune)     │ blocked regardless of mode     │║  │
│  ║  └──────────────────────────────────────────────────────────┘║  │
│  ║  ─── Circuit Breaker: rm -rf / and rm -rf ~ (even in bypass) ║  │
│  ╚═══════════════════════════════════════════════════════════════╝  │
│                         │ (if not blocked)                          │
│                         ▼                                           │
│  ╔═══════════════════════════════════════════════════════════════╗  │
│  ║  LAYER 2: AUTO-APPROVAL                                      ║  │
│  ║  ┌──────────────────────────────────────────────────────────┐║  │
│  ║  │ 2a. bypassPermissions    │ --dangerously-skip-permissions │║  │
│  ║  │     flag active          │ skips all dialogs              │║  │
│  ║  │ 2b. alwaysAllow Rules    │ User/permission rules that     │║  │
│  ║  │                          │ auto-approve specific calls    │║  │
│  ║  └──────────────────────────────────────────────────────────┘║  │
│  ╚═══════════════════════════════════════════════════════════════╝  │
│                         │ (if not auto-approved)                    │
│                         ▼                                           │
│  ╔═══════════════════════════════════════════════════════════════╗  │
│  ║  LAYER 3: AUTO-MODE CLASSIFIER (semi-auto)                   ║  │
│  ║  ┌──────────────────────────────────────────────────────────┐║  │
│  ║  │ YOLO classifier judges: shouldBlock?                     │║  │
│  ║  │ Fast paths: acceptEdits sim, safe-tool whitelist,        │║  │
│  ║  │ then 2-stage AI classification with token/latency budget │║  │
│  ║  └──────────────────────────────────────────────────────────┘║  │
│  ╚═══════════════════════════════════════════════════════════════╝  │
│                         │ (if classifier defers or mode != auto)    │
│                         ▼                                           │
│  ╔═══════════════════════════════════════════════════════════════╗  │
│  ║  LAYER 4: USER DIALOG (fallback)                             ║  │
│  ║  ┌──────────────────────────────────────────────────────────┐║  │
│  ║  │ User sees: tool name, input, risk indicators             │║  │
│  ║  │ Options: Allow Once | Always Allow | Deny                │║  │
│  ║  └──────────────────────────────────────────────────────────┘║  │
│  ╚═══════════════════════════════════════════════════════════════╝  │
└─────────────────────────────────────────────────────────────────────┘
```

**Figure 1.** The 8-layer permission decision chain. Layers 1a-1g are hard denials immune to bypass. Layer 2 auto-approves. Layer 3 delegates to an AI classifier. Layer 4 falls back to the human. A single deny at any layer blocks execution.

## The five permission modes

Claude Code ships with five named modes. Each is a preset point on the autonomy gradient:

| Mode | Activation | Read tools | Write tools | Bash | MCP | Best for |
|---|---|---|---|---|---|---|
| **Plan** | `Shift+Tab` or `/plan` | Auto | **Blocked** | Blocked (except readonly) | Blocked (except readonly) | Understanding-first tasks, unfamiliar codebases |
| **Default** | Default at session start | Auto | Prompt per call | Prompt per call | Prompt per call | Normal pair-programming |
| **acceptEdits** | `Shift+Tab` cycle | Auto | **Auto** | Prompt per call | Prompt per call | Tight iteration on trusted tasks |
| **auto** (semi-auto) | `--permission-mode auto` | Auto | AI classifier decides | AI classifier decides | AI classifier decides | Research, previews, exploration |
| **bypass** | `--dangerously-skip-permissions` | Auto | Auto | Auto | Auto | Sandboxed CI, overnight autonomous runs |

### Plan mode

Read-only. Only Read, Grep, Glob, WebFetch-type tools run. Any mutation requires exiting plan mode. The write tool schema is removed from the model's available functions entirely. See [03-plan-mode.md](03-plan-mode.md) for the full design.

### Default mode

The balanced posture: read/search tools auto-run; Edit, Write, Bash, and MCP mutations prompt for approval per call. The user may approve "just this once," "always for this tool," or deny. This is the mode for interactive pair-programming where the user wants to see what the agent does before it does it.

### acceptEdits

Fast iteration: Edit and Write run automatically. Bash still prompts. Intended for trusted-repo coding sessions where the user has verified the agent is on-track (typically after a planning phase and a few approved edits in Default mode). The key insight: file edits are the high-frequency, low-risk operation; Bash is the low-frequency, high-risk operation. acceptEdits removes the approval tax from the former while preserving it for the latter.

### auto (semi-auto)

The most architecturally interesting mode. Instead of prompting the user, the harness invokes a **YOLO classifier** -- a 52KB TypeScript module (`yoloClassifier.ts`) that uses a two-stage AI model to predict whether the tool call should be blocked:

1. **Fast path 1:** Simulate acceptEdits -- if the operation would have been auto-approved under acceptEdits, skip the classifier.
2. **Fast path 2:** Safe-tool whitelist -- Read, Grep, Glob, TodoWrite, and similar non-mutating tools always pass.
3. **Classification:** Call `classifyYoloAction()` which runs a two-stage model inference. Stage 1 is a fast binary classifier; Stage 2 runs only if Stage 1 is uncertain. Both stages have independent token and latency budgets.
4. **Bash special case:** Bash has a dedicated allow classifier that races against the user confirmation dialog -- whichever completes first wins.

The classifier is not the model itself; it is a separate, smaller model tuned for permission decisions. This separation prevents the agent from "deciding to allow its own dangerous actions."

### bypass (YOLO mode)

All tools run without prompting. This is `--dangerously-skip-permissions`. The name is a warning. Intended only for sandboxed environments (Docker containers, CI runners, VM-isolated workspaces) where the blast radius is physically bounded.

## Permission persistence and rule precedence

Users accumulate permission decisions across sessions. "Always allow `npm test`" persists to `settings.json` as:

```json
{
  "permissions": {
    "allow": [
      "Bash(npm test:*)",
      "Bash(git status:*)",
      "Bash(git diff:*)",
      "Read(*)",
      "Grep(*)"
    ]
  }
}
```

Rule sources, in priority order (higher overrides lower):

| Priority | Source | Scope | Managed by |
|---|---|---|---|
| 1 (highest) | `session` | Current session only | Runtime decisions |
| 2 | `command` | Current invocation | CLI flags |
| 3 | `cliArg` | Current invocation | `--permission-*` flags |
| 4 | `policySettings` | Enterprise-managed | IT admin |
| 5 | `flagSettings` | Feature flags | Harness config |
| 6 | `localSettings` | Local machine overrides | User's `settings.local.json` |
| 7 | `projectSettings` | Team-shared | `.claude/settings.json` |
| 8 (lowest) | `userSettings` | Personal defaults | `~/.claude/settings.json` |

**Precedence principle:** `deny > ask > allow > default behavior`. A deny at any level blocks regardless of allows at higher levels. This is the opposite of CSS-style override semantics -- safety rules are cumulative, not overwritable.

**Managed settings.** Enterprise deployments can set `allowManagedPermissionRulesOnly`, which locks permissions to IT-managed policy settings. Users cannot override with local or project settings. This is the "corporate laptop" posture: the company decides what the agent can do.

## Doom-loop detection (denialTracking)

When the agent gets stuck in a "denied -> retry -> denied -> retry" loop, denial tracking intervenes:

```
denialTracking state machine:
┌──────────────────────────────────────────────┐
│  CONSECUTIVE DENIALS ≥ 3                     │
│  → Downgrade to human confirmation dialog    │
│                                              │
│  TOTAL DENIALS ≥ 20                          │
│  → Downgrade to human confirmation dialog    │
│                                              │
│  HEADLESS ENVIRONMENT (no UI)                │
│  → Throw AbortError (permanent condition)    │
│    Rationale: transcript only grows, retry   │
│    would hit same denial forever             │
└──────────────────────────────────────────────┘
```

In `auto` mode specifically:
- `maxConsecutive: 3` -- after 3 consecutive classifier denials, fall back to user dialog.
- `maxTotal: 20` -- after 20 cumulative denials in the session, fall back.
- Headless: immediate `AbortError` since there is no human to fall back to.

**Transcript-length protection.** If the transcript grows too long for the classifier to process within its token budget, the system falls back to human confirmation in interactive mode or throws `AbortError` in headless mode. This prevents the "transcript so long the safety system degrades" failure.

## Risk-based escalation

The permission system classifies tool calls by risk tier:

| Risk tier | Score | Examples | Gating |
|---|---|---|---|
| **READ** | 1 | Read, Grep, Glob, WebFetch | Auto in all modes |
| **WRITE** | 3 | Write, Edit (within project) | Auto in acceptEdits; prompt in Default |
| **SHELL** | 5 | Bash (non-destructive: npm test, git status) | Prompt in all modes except bypass |
| **DESTRUCTIVE** | 7 | Bash (rm, sudo, chmod -R) | Force-ask or deny; bypass-immune circuit breaker |
| **NETWORK** | 6 | curl, wget, MCP servers with external APIs | Force-ask in all modes except bypass |
| **ADMIN** | 10 | git push, npm publish, AWS/cloud MCP tools | Always ask; deny without explicit allow rule |

The circuit breaker for `rm -rf /` and `rm -rf ~` operates at a level below the permission system: even in bypass mode, these commands are intercepted before they reach the shell. This is not a permission rule -- it is a hardcoded safety invariant in the tool execution layer.

## Comparison: Claude Code vs. Cline vs. Aider vs. OpenHands

| Dimension | Claude Code | Cline | Aider | OpenHands |
|---|---|---|---|---|
| **Permission model** | 5 modes + rules + hooks + classifier | Binary approve/deny per step | Architect/Editor split + git-based review | Agent delegation + SecurityAnalyzer |
| **Autonomous mode** | auto (AI classifier) + bypass (skip all) | bypassPermissions for subagents only | `--yes-always` flag | Fully autonomous by default (sandboxed) |
| **Plan mode enforcement** | Schema gate (hard) | UI gate (hard) | Prompt-level (soft) | Agent delegation (hard) |
| **Doom-loop detection** | denialTracking (3 consecutive, 20 total) | None (user sees every step) | None (user reviews commits) | Container timeout |
| **Sandboxing** | None by default (host FS) | None (VS Code workspace) | None (host FS) | Docker containers mandatory |
| **Enterprise/IT controls** | Managed settings, policySettings | "Fine-Grained Permissioning (Coming Soon)" | None (CLI tool) | Configurable SecurityAnalyzer |
| **Classifier** | YOLO classifier (52KB TS, 2-stage AI) | None (always human-in-loop) | None | SecurityAnalyzer (risk scores) |
| **Best for** | General pair-programming, range of autonomy | Beginners, safety-first users | Experienced devs, terminal workflow | Autonomous complex projects, teams |

**Philosophical difference.** Cline is built on the principle "nothing runs without your say-so" -- every step requires human approval. Claude Code offers a gradient where the human can dial autonomy up or down. Aider treats the human as the reviewer of git commits -- the agent does the work, the human reviews the diff. OpenHands treats the agent as fully autonomous within a sandbox -- safety is physical (container isolation), not logical (permission prompts).

## Concrete configuration: a production posture

A typical production `settings.json` for a TypeScript project:

```json
{
  "permissions": {
    "defaultMode": "default",
    "allow": [
      "Bash(git status:*)",
      "Bash(git diff:*)",
      "Bash(git log:*)",
      "Bash(npm test:*)",
      "Bash(npm run lint:*)",
      "Bash(npx tsc --noEmit:*)",
      "Read(*)",
      "Grep(*)",
      "Glob(*)"
    ],
    "deny": [
      "Bash(rm -rf *)",
      "Bash(sudo:*)",
      "Bash(curl:*)",
      "Bash(wget:*)",
      "mcp__production-db__*",
      "mcp__aws-prod__*"
    ],
    "ask": [
      "Bash(git push:*)",
      "Bash(npm publish:*)",
      "Write(**/.env*)",
      "Write(**/credentials*)"
    ]
  }
}
```

This configuration:
- Sets Default mode as the baseline (write tools prompt, read tools auto).
- Permanently allowlists safe, read-only, or testing commands so they never prompt.
- Hard-denies destructive commands, network egress, and production MCP tools -- these cannot run even in bypass.
- Force-asks for git push, npm publish, and any write to env/credential files regardless of mode.

## Lyra-specific implementation: PermissionEngine

Lyra's `PermissionEngine` generalizes the Claude Code model with a composable, policy-driven architecture:

```python
class PermissionEngine:
    """
    Evaluates tool calls against rules, modes, hooks, and classifiers.

    Architecture:
    1. Hard deny rules (bypass-immune)
    2. Hooks (PreToolUse, PermissionRequest)
    3. Mode-based default posture
    4. Auto-mode classifier (if applicable)
    5. User fallback dialog

    Decision precedence: DENY > ASK > ALLOW > DEFER
    """

    def __init__(self, mode: PermissionMode,
                 rules: list[PermissionRule],
                 hooks: HookEngine,
                 classifier: Optional[YoloClassifier] = None):
        self.mode = mode
        self._rules = rules
        self._hooks = hooks
        self._classifier = classifier
        self._denial_tracker = DenialTracker()
        self._protected_paths = [".git/", ".claude/", ".omc/",
                                 "~/.ssh/", "~/.aws/"]

    def evaluate(self, tool: ToolCall) -> Decision:
        # Layer 1: Hard denies
        deny = self._match_deny_rules(tool)
        if deny:
            self._denial_tracker.record_denial(tool)
            if self._denial_tracker.should_abort():
                raise AbortError("Denial limit exceeded")
            return Decision.DENY

        # Layer 1g: Protected paths (bypass-immune)
        if self._touches_protected_path(tool):
            return Decision.DENY

        # Layer 1b: Ask rules (force dialog)
        if self._match_ask_rules(tool):
            return Decision.ASK

        # Layer 1c: Tool self-check
        if not tool.check_permissions():
            return Decision.DENY

        # Delegate to hooks (PreToolUse, PermissionRequest)
        hook_result = self._hooks.fire("PreToolUse", tool)
        if hook_result.is_block():
            return Decision.DENY

        # Layer 2: Bypass mode
        if self.mode == PermissionMode.BYPASS:
            return Decision.ALLOW

        # Layer 2b: Always-allow rules
        if self._match_allow_rules(tool):
            return Decision.ALLOW

        # Layer 3: Auto-mode classifier
        if self.mode == PermissionMode.AUTO and self._classifier:
            result = self._classifier.classify(tool)
            if result.is_confident():
                return Decision.ALLOW if result.allow else Decision.DENY

        # Layer 4: Mode-based default
        mode_default = self._mode_default(tool)
        if mode_default is not None:
            return mode_default

        # Layer 5: User fallback
        return Decision.DEFER_TO_USER

    def _match_deny_rules(self, tool: ToolCall) -> Optional[PermissionRule]:
        """Deny rules match tool name + argument pattern."""
        for rule in self._rules:
            if rule.action == "deny" and rule.matches(tool):
                return rule
        return None

    def _touches_protected_path(self, tool: ToolCall) -> bool:
        """Check if tool input references a protected path."""
        if tool.name in ("Write", "Edit"):
            target = tool.input.get("file_path", "")
            return any(target.startswith(p) for p in self._protected_paths)
        return False
```

**Key Lyra extensions beyond Claude Code:**

1. **Pluggable classifiers.** The `YoloClassifier` is an interface. Lyra ships with a default classifier but allows teams to plug in their own (e.g., a fine-tuned classifier for proprietary codebases, an OPA/Rego policy engine for enterprise compliance).

2. **Denial audit trail.** Every denial is logged with (tool, arguments hash, rule that triggered, timestamp, session ID). This creates an audit trail for security review and helps identify patterns (e.g., "the agent keeps trying to write to `.env` files -- why?").

3. **Runtime mode transitions with confirmation.** Switching from Default to acceptEdits requires user confirmation (the user must explicitly cycle Shift+Tab). Switching from acceptEdits to Default is automatic on git push or npm publish (these force a downgrade). This prevents "mode creep" where the agent drifts into a more permissive posture without the user noticing.

4. **Per-subagent permission inheritance.** When a subagent is spawned, it inherits the parent's permission mode unless its definition specifies `permission_mode: plan` or `permission_mode: acceptEdits`. This allows the orchestrator to be in acceptEdits while a code-reviewer subagent is locked to plan (read-only).

## Failure modes and anti-patterns

**Prompt fatigue in Default mode.** If every edit requires approval, the user rubber-stamps. The approval dialog becomes a speed bump, not a review. Fix: use `acceptEdits` once you trust the task, or tighten the system prompt so edits are fewer and chunkier (one edit that restructures a function rather than ten small edits).

**bypass-by-default.** Some teams run CI with `bypass` against production-capable tools. A prompt injection becomes a data-exfiltration event. Fix: sandbox or deny-list production tools even in bypass. The deny layer (Layer 1) is bypass-immune by design -- use it.

**Silent overrides.** A user-level rule allows something the project-level configuration intended to block. Since projectSettings beats userSettings, this should not happen -- but `settings.local.json` can override project settings. Audit local overrides regularly.

**Mode amnesia.** The model forgets it is in Plan mode and tries to `Edit`. The harness blocks it, the model retries with slightly different arguments, the harness blocks again. Fix: Lyra reinjects the current mode on every turn as part of the system prompt, not a one-time message. The denial tracker also catches retry loops.

**Coarse modes for fine-grained work.** If your codebase has zones where the agent should never write (e.g., `src/legacy-migration/`), modes alone are not enough. Layer path-specific deny rules on top of the mode posture.

**Approval-in-the-hot-path.** Approving every prompt adds latency; in long-running autonomous runs, approvals should be async where possible (queue + notification) rather than blocking the agent loop.

**The "always allow" trap.** Users click "always allow" for a tool during a trusted task, forget about it, and that permission persists to a less-trusted task in a different context. Fix: Lyra supports time-bounded always-allow ("allow for the next 30 minutes") and context-scoped always-allow ("allow for this git branch only").

## When to use (and when not to)

**Use** permission modes deliberately:

- **Plan** for understanding-first tasks, new codebases, destructive migrations, and architectural reviews.
- **Default** for normal pair-programming sessions where you want to see what the agent does.
- **acceptEdits** for tight iteration on a well-defined task in a trusted repo, after the agent has proven it is on-track.
- **auto** for research, exploration, and preview tasks where the classifier's judgment is good enough and you want speed.
- **bypass** only inside a physical sandbox (container, VM, isolated CI runner), and only for autonomous runs where approvals are impossible.

**Don't** rely on modes alone:

- Modes are a coarse dial. Pair them with per-tool rules (deny/ask/allow) and hooks for anything safety-critical.
- A mode label does not make a harness safe. An `acceptEdits` session inside a repo with `rm -rf /` history is not safer than `default`; the right answer is to clean up dangerous history and restrict Bash.

## Origins and lineage

- **Android/iOS permission models (2008-2012).** The modern "permission mode" concept in consumer software: coarse categories (Camera, Location, Contacts) with user-granted allow/deny decisions. Claude Code's modes extend this to agent tool calls.
- **sudo and capabilities (1980s-1990s).** The Unix tradition of privilege escalation: a user operates in a restricted mode and temporarily elevates for specific operations. The bypass mode is essentially `sudo` for agents.
- **AWS IAM / GCP IAM (2010s).** Cloud permission models established the "default deny, explicit allow" pattern, role-based access control, and policy composability that the 8-layer decision chain inherits.
- **Claude Code permission system (2024).** The first production agent harness to implement: multiple named permission modes, a YOLO AI classifier for automatic decisions, the 8-layer decision chain, and denial tracking for doom-loop detection.
- **Anthropic Agent SDK (2025).** Formalized permission callbacks as a programmable pattern (`canUseTool`), separating permission logic from the agent loop in a reusable way.
- **Cline permission model (2024-2025).** Demonstrated the human-in-the-loop extreme: every step approved. Established that transparency and control are viable even at the cost of speed.
- **Lyra PermissionEngine (2025).** Generalized Claude Code's permission model with pluggable classifiers, structured denial auditing, runtime mode transitions with confirmation gating, and per-subagent permission inheritance.
- **AgentArmor (2025).** An open-source 8-layer security framework for AI agents, mapping OWASP Agentic Security Integrity risks to permission layers, influencing the layered-defense model.

## References

- Claude Code docs, Permissions -- <https://code.claude.com/docs/en/permissions>
- Anthropic Engineering, "Building agents with the Claude Agent SDK" -- <https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk>
- Claude Code Ultimate Guide, "Permission System and Safety Gates" -- <https://deepwiki.com/FlorianBruniaux/claude-code-ultimate-guide/3.7-permission-system-and-safety-gates>
- Claude Code Issue #2058, "Mode-specific permissions" -- <https://github.com/anthropics/claude-code/issues/2058>
- PermissionRequest Hook blog post -- <https://claude-blog.setec.rs/blog/permission-request-hook-automation/>
- Cline blog, "Top 6 Claude Code Alternatives" -- <https://cline.bot/blog/top-6-claude-code-alternatives-for-agentic-coding-workflows-in-2025>
- The New Stack, "Anthropic's harness shakeup" -- <https://thenewstack.io/anthropic-claude-harness-restrictions/>
- Introl, "Claude Code CLI: The Definitive Technical Reference" -- <https://introl.com/blog/claude-code-cli-comprehensive-guide-2025>
- AgentArmor, "8-layer security framework for AI agents" -- <https://github.com/viamin/aidp>
- harneiss-engineering toolbox (Gareth Roberts) -- <https://github.com/dr-gareth-roberts/harness-engineering>
