# 29 -- Dive Into Claude Code: The Architecture Under the Hood

**Definition.** "Dive into Claude Code" (MBZUAI / UCL, arXiv:2604.14228, April 2026) reverse-engineers the publicly available Claude Code TypeScript source (v2.1.88, ~1,900 files, ~512K lines) to document how a modern coding harness is actually built. Its headline finding: only 1.6% of the codebase is AI decision logic; the remaining 98.4% is deterministic operational infrastructure -- permission gates, context management, tool routing, compaction pipelines, and recovery logic. The paper traces every architectural feature through 5 human values, 13 design principles, and back to specific source files.

## Core Innovation

The paper's innovation is not novel algorithms but **methodology**: it shifts harness engineering from folklore and blog posts to citable, code-grounded documentation. When the paper says "Claude Code has a 5-layer compaction pipeline," that's a verified fact from reading the source, not a rumor from Twitter. This enables the field to move from "what should harnesses look like?" to "given a value, which design principle follows, and which implementations match?"

**The central ratio -- 98.4% infrastructure, 1.6% AI -- is the paper's most important empirical contribution.** It reframes harness engineering: you are not building an AI product; you are building a deterministic industrial control system with an AI component plugged into it. Most of the code handles permissions, compaction, error recovery, tool dispatch, and state management. The model call itself is a tiny fraction.

The paper also performs a structured comparison with OpenClaw, demonstrating that the same design questions (safety, extensibility, memory, trust) admit fundamentally different engineering answers depending on deployment context.

## Architecture: The 5 Values and 13 Design Principles

```
                        +===============================+
                        |    5 HUMAN VALUES             |
                        +===============================+
                        | 1. Human Decision Authority   |
                        | 2. Safety, Security, Privacy  |
                        | 3. Reliable Execution         |
                        | 4. Capability Amplification   |
                        | 5. Contextual Adaptability    |
                        +===============+===============+
                                        |
                        +===============v===============+
                        |   13 DESIGN PRINCIPLES        |
                        +===============================+
                        | D1: Deny-first w/ escalation  |
                        | D2: Graduated trust spectrum  |
                        | D3: Defense in depth (7 layers)|
                        | D4: Externalized programmable |
                        |     policy (hooks + configs)  |
                        | D5: Context as scarce resource|
                        | D6: Append-only durable state |
                        | D7: Minimal scaffolding,      |
                        |     maximal harness           |
                        | D8: Values over rules         |
                        | D9: Composable multi-mechanism|
                        |     extensibility (4 mech.)   |
                        | D10: Reversibility-weighted   |
                        |      risk assessment          |
                        | D11: Transparent file-based   |
                        |      config and memory        |
                        | D12: Isolated subagent        |
                        |      boundaries               |
                        | D13: Graceful recovery and    |
                        |      resilience               |
                        +===============+===============+
                                        |
                +-----------------------+------------------------+
                |                       |                        |
    +-----------v--------+  +----------v---------+  +----------v---------+
    | Permission System  |  | Context Compaction |  | Extensibility      |
    | - 7 modes          |  | - 5-layer pipeline |  | - Hooks (27 events)|
    | - ML classifier    |  | - Cheapest-first   |  | - Skills (SKILL.md)|
    | - 7 safety layers  |  |   execution order  |  | - Plugins (10 types|
    | - Deny rules       |  | - Non-destructive  |  | - MCP (5 transports|
    |   override allow   |  |   collapse store   |  +--------------------+
    +--------------------+  +--------------------+
```

### The Agentic Query Loop (Core)

```
while True:
    1. Assemble context (CLAUDE.md hierarchy + todo + memory + transcript)
    2. Apply 5-layer compaction pipeline (budget -> snip -> microcompact -> collapse -> autocompact)
    3. Call model (single prompt, no tree search, no planning phase)
    4. Parse response (tool calls, text)
    5. Check permissions (7 safety layers, any single layer can block)
    6. Execute tools (with hooks for pre/post interception)
    7. Log to append-only JSONL transcript
    8. Repeat
```

The loop is a pure ReAct pattern (see [13-react.md](13-react.md)) -- no state graphs, no explicit planning. The model decides what to do; the harness decides whether it's permitted. All complexity lives in the systems wrapped around the loop, not the loop itself.

## Key Subsystems Deep-Dive

### 1. Permission System (7 Modes + ML Classifier)

| Mode | Trust Level | Typical Use |
|---|---|---|
| `plan` | Approve everything for planning | Plan-mode sessions |
| `default` | Standard interactive prompts | Normal use |
| `acceptEdits` | Auto-approve file edits only | Refactoring sessions |
| `auto` | ML classifier (yoloClassifier) decides | Trusted directories |
| `dontAsk` | Minimal prompting | High-trust contexts |
| `bypassPermissions` | Near-full autonomy | Automated CI/CD |
| Internal bubble | System-internal operations | Harness self-management |

**7 independent safety layers** (defense in depth): Tool pre-filtering, Deny-first rule evaluation (deny always overrides allow -- inverse of typical ACLs), Permission mode constraints, ML auto-mode classifier, Shell sandboxing, Permission non-restoration on resume (trust is per-session), Hook interception. Any single layer can block an action.

### 2. Five-Layer Context Compaction Pipeline

Runs cheapest-first before every model call:

| Layer | Mechanism | Cost | Trigger |
|---|---|---|---|
| 1. Budget Reduction | Cap individual tool output sizes | Negligible | Always |
| 2. Snip | Lightweight trim of older history | Low | Context approaching limit |
| 3. Microcompact | Fine-grained compression (time-based + cache-aware) | Medium | Threshold exceeded |
| 4. Context Collapse | Read-time projection over history; summary lives in *collapse store*, not the REPL array (non-destructive) | High | Budget still insufficient |
| 5. Auto-Compact | Model-generated summary of entire history | Highest | Last resort |

### 3. Four Extensibility Mechanisms

| Mechanism | Context Cost | Use Case | Example |
|---|---|---|---|
| **Hooks** (27 event types) | Zero (no prompt tokens) | Block/rewrite/annotate tool calls | PreToolUse validation |
| **Skills** (SKILL.md + YAML) | Low (on-demand injection) | Domain instruction injection | Code-review skill loaded via SkillTool |
| **Plugins** (10 component types) | Medium | Multi-dimensional packages | Custom tool providers |
| **MCP Servers** (5 transports) | High (tool schemas in prompt) | External tool integration | Database query via stdio MCP |

### 4. Subagent Delegation and Isolation

Subagents are spawned via AgentTool with isolated context + permissions. Only **summary text** returns to parent; full conversation stored in sidechain files. Supports worktree, remote, and in-process isolation modes. This directly implements the pattern documented in [02-subagent-delegation.md](02-subagent-delegation.md).

### 5. Session Persistence

Append-only JSONL transcripts. Separate files for session transcript, prompt history, and subagent sidechains. Session-scoped permissions are **never restored** on resume/fork -- trust is re-established every session. Memory files (CLAUDE.md hierarchy) are the only durable cross-session state mechanism.

### 6. Comparative Architecture: Claude Code vs. OpenClaw

| Dimension | Claude Code | OpenClaw |
|---|---|---|
| Safety model | Per-action deny-first, 7 layers | Perimeter-level access control |
| Runtime | Single CLI `queryLoop` | Embedded runtime within gateway |
| Extension | 4 graduated mechanisms | Manifest-driven plugin registry |
| Trust | Progressive spectrum (session-scoped) | Role-based, static |
| Memory | File-based Markdown (no vector DB) | Hybrid vector + keyword search |
| Persistence | Append-only JSONL | Database-backed state |

The key insight: **same design questions, fundamentally different answers -- shaped entirely by deployment context**. Claude Code is a per-user coding tool; OpenClaw is a multi-channel gateway. Their architectures reflect these different starting points.

## Concrete Pattern: The Value-to-Code Audit

The paper's methodological contribution generalizes:

```
1. Articulate the values (what non-negotiables does the system protect?)
2. Derive principles from values (e.g., "model must not have root by default"
   derives from "safety > convenience")
3. For each principle, name the implementation features that uphold it
4. For each feature, map to source code: file, function, config
5. Compare to one peer system; disagreements are your research agenda
```

The artifact is a matrix of value x principle x feature x file, which doubles as documentation for new engineers and a security case for auditors.

## Key Findings for Harness Builders

1. **The loop is trivial.** Complexity lives in compaction, permissions, recovery, and state management. Invest engineering effort there.
2. **Deny-first over allow-first.** In Claude Code, deny rules always override allow rules. This is the inverse of typical Unix ACLs and critical for safety.
3. **Session-scoped trust.** Permissions are not durable. Resume = re-establish trust. This is a deliberate design choice.
4. **File-based memory beats vector DBs for this use case.** CLAUDE.md files are transparent, diffable, version-controllable, and zero-latency. No embeddings pipeline to maintain.
5. **Extension mechanisms have graduated costs.** Hooks cost zero context tokens. MCP servers cost the most. Choose the right mechanism for the integration depth needed.
6. **OpenClaw comparison reveals open design questions.** Where Claude Code and OpenClaw differ on the same question, the difference reflects a deployment-context trade-off, not a mistake. Study both before choosing.

## Methodology Critique

**Strengths:**
- Code-grounded analysis with specific file/function references -- every claim is traceable to source.
- Value-to-principle-to-implementation traceability is genuinely useful for teams building their own harnesses.
- OpenClaw comparison reveals design-space dimensions that single-system analysis would miss.
- 6 open research directions are well-chosen and actionable.

**Weaknesses:**
- Reverse-engineering one version (v2.1.88) captures a snapshot; the architecture may have since changed.
- The 1.6% AI code figure depends on how you count: if "AI decision logic" excludes prompt templates, tool schemas, and evaluator prompts, the number shifts.
- No evaluation of the harness's actual performance -- the paper describes what the code does, not how well it works.
- The 13 principles are derived post-hoc (observing what the code does and inferring intent). They are not confirmed by Anthropic.
- Comparison with only one peer system (OpenClaw) limits the design-space mapping.

## Lyra Adoption Plan

**Phase 1 -- Value-to-implementation audit.**
Apply the paper's 5-step audit methodology to Lyra's own harness. Articulate Lyra's values (the Lyra Deep Research Agent Goal documented in MEMORY.md already defines some: autonomy, depth, transparency, auditability). Derive principles. Map to code. Publish as Lyra's architecture documentation.

**Phase 2 -- Graduated extension mechanisms.**
Ensure Lyra's extension points follow the graduated-cost pattern: hooks for zero-cost interception, skills for domain instruction, MCP for external tools. Audit that the right mechanism is used for each integration.

**Phase 3 -- Session-scoped trust.**
Adopt the principle that Lyra session permissions should not survive resume without re-authorization. This is already partially implemented but needs formalization.

**Phase 4 -- Deny-first permission model.**
Audit Lyra's permission checks to ensure deny rules always override allow rules (if not already the case).

**Phase 5 -- Architecture comparison.**
Compare Lyra's architecture against both Claude Code and OpenClaw. Document where Lyra makes different choices and why (Lyra's context: deep research automation, not per-user coding).

## Trade-offs

| Design Question | Claude Code's Answer | Lyra's Appropriate Answer |
|---|---|---|
| Memory model | Markdown files, no vector DB | Hybrid: Markdown for short-term, semantic search for research corpus |
| Permission durability | Session-scoped, never restored | Same for tool execution; persistent for research corpus access |
| Extension depth | 4 graduated mechanisms | Same pattern, different mechanism mix (more MCP for research tools) |
| Compaction strategy | 5-layer, cheapest-first | Adapt layer count to Lyra's research trajectories (longer horizons) |
| Subagent isolation | Worktree + summary-only return | Same, plus research-artifact isolation between sub-research threads |

## Nested References to Foundational Work (Chapters in This Folder)

- **Agent loop** ([01-agent-loop-architecture.md](01-agent-loop-architecture.md)): the simple `while` loop the paper confirms as Claude Code's core.
- **Subagents** ([02](02-subagent-delegation.md)): AgentTool + worktree isolation documented here.
- **Skills** ([04](04-skills.md)): the SkillTool + SKILL.md mechanism.
- **Hooks** ([05](05-hooks.md)): 27 event types for lifecycle interception.
- **Permission modes** ([06](06-permission-modes.md)): the 7-mode graduated trust spectrum.
- **MCP** ([07](07-model-context-protocol.md)): one of 4 extensibility mechanisms.
- **Compaction** ([08](08-context-compaction.md)): the 5-layer pipeline detailed here.
- **Memory files** ([09](09-memory-files.md)): CLAUDE.md hierarchy as durable state.
- **Multi-session continuity** ([10](10-multi-session-continuity.md)): session resumption with trust re-establishment.
- **Harness engineering principles** ([40](40-harness-engineering-principles.md)): press-side summary of the same leak/audit.
- **12 harness patterns** ([43](43-twelve-harness-patterns.md)): industry taxonomy of the same primitives.

## References

- arXiv:2604.14228 -- "Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems". https://arxiv.org/abs/2604.14228
- GitHub: VILA-Lab/Dive-into-Claude-Code -- full architectural documentation. https://github.com/VILA-Lab/Dive-into-Claude-Code
- Anthropic Engineering, "Building agents with the Claude Agent SDK". https://www.anthropic.com/engineering/building-agents-with-the-claude-agent-sdk
- BDTechTalks, "The art of AI harness engineering". https://bdtechtalks.com/2026/04/06/ai-harness-engineering-claude-code-leak/
- Generative Programmer, "12 Agentic Harness Patterns". https://generativeprogrammer.com/p/12-agentic-harness-patterns-from
- Sebastian Raschka, "Components of a Coding Agent". https://magazine.sebastianraschka.com/p/components-of-a-coding-agent
- OpenClaw -- the comparison peer system.
