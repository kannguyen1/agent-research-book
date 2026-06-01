# 291 -- Orion-Code: Architecture of a SWE-Bench-Class Coding Agent

**Anchors.** Orion-Code -- software-engineering / coding agent with custom ACI, tree-search, and multi-reviewer code review ([projects/orion-code](../projects/orion-code/)). Extends [220-orion-code-multi-hop-collaborative-apply-plan](220-orion-code-multi-hop-collaborative-apply-plan.md). Companion: [46-components-of-coding-agent](46-components-of-coding-agent.md), [62-everything-claude-code](62-everything-claude-code.md), [68-atomic-skills-scaling-coding-agents](68-atomic-skills-scaling-coding-agents.md), [84-swe-search-mcts](84-swe-search-mcts.md), [92-chatdev](92-chatdev.md), [145-comparing-coding-harnesses](145-comparing-coding-harnesses.md). Synthesis anchors: [225](225-agent-era-scaling-synthesis.md), [236-tool-use-and-aci-scaling](236-tool-use-and-aci-scaling.md), [237-agent-trajectory-scaling](237-agent-trajectory-scaling.md), [258](258-agent-protocol-stack-synthesis-2026.md), [263](263-production-agent-runtime-synthesis-2026.md), [268](268-agent-operations-synthesis-2026.md), [273](273-agent-security-synthesis-2026.md).

**One-line definition.** Orion-Code is the **SWE-bench-class coding agent** built around three load-bearing architectural primitives: a **custom Agent-Computer Interface (ACI)** designed specifically for software engineering tasks (file viewing, editing, testing, debugging, git operations), a **worktree-per-task isolation model** that provides filesystem safety by construction, and a **tree-search inner skill** ([84-swe-search-mcts](84-swe-search-mcts.md)) that uses Monte Carlo Tree Search to explore solution paths for hard problems. The architecture is validated against SWE-bench Verified and augmented with a multi-reviewer code review team (security + performance + coverage + style) using the Anthropic Agent Teams lead-and-spokes pattern.

---

## 1. Core Architecture

### 1.1 Custom Agent-Computer Interface (ACI)

The ACI is the single highest-leverage capability multiplier for coding agents. SWE-agent demonstrated that a custom ACI can provide a 4x capability gain over a generic interface. Orion-Code's ACI is designed around the software engineering workflow:

```
[Orion-Code ACI Primitives]
    │
    ├── [View]  ← view_file(path, start_line, end_line), view_diff(), view_git_status()
    │            ← view_directory_tree(path), view_test_output(), view_lint_output()
    │
    ├── [Edit]  ← edit_file(path, old_string, new_string)  ← atomic string replacement
    │            ← write_file(path, content)  ← full file write (gated by worktree)
    │            ← create_directory(path), delete_file(path)  ← filesystem ops
    │
    ├── [Execute]  ← run_command(cmd, cwd, timeout)  ← in worktree or container
    │               ← run_tests(test_pattern)  ← specific test subset
    │               ← run_lint(file_pattern)  ← lint specific files
    │
    ├── [Git]  ← git_diff(), git_log(), git_branch(), git_status()
    │          ← git_add(), git_commit(), git_push()  ← gated by bright-line
    │          ← git_create_branch(), git_checkout(), git_stash()
    │
    ├── [Search]  ← search_code(pattern, file_pattern), search_by_symbol(name)
    │             ← search_git_history(pattern), search_dependency(name)
    │
    └── [Coordinate]  ← plan_task(description) → plan DAG
                       ← spawn_subtask(description, worktree) → subagent
                       ← request_code_review(files) → multi-reviewer team
```

**ACI design principles from [236-tool-use-and-aci-scaling](236-tool-use-and-aci-scaling.md) and [237-agent-trajectory-scaling](237-agent-trajectory-scaling.md):**
1. **Atomic operations, not conversational ones.** `edit_file` atomically replaces a string; it does not open an editor session. This eliminates the "edit war" failure mode where the agent and the user fight over the same file.
2. **Tools produce structured output.** `run_tests` returns JSON with per-test pass/fail, not raw terminal output. `run_lint` returns structured diagnostic positions, not a wall of text. Structured output reduces the LLM's parsing errors.
3. **Bounded viewport.** `view_file` shows a configurable number of lines around a target. The agent cannot "scroll infinitely" through a 10,000-line file; it must navigate intentionally.
4. **No shell interactivity.** Commands are fire-and-forget with a timeout. There is no `vim`, no `less`, no interactive prompts. This eliminates the "stuck in a pager" failure mode.
5. **Explicit search, not grep.** `search_code` uses AST-aware search (via tree-sitter), not raw text grep. `search_by_symbol` uses LSP symbol resolution. Semantic search gets the agent to the right code faster than pattern matching.

### 1.2 Worktree-per-Task Isolation

Every coding task (feature, bug fix, refactor) runs in an isolated git worktree:

```
[Task Received]
        │
        ▼
[Create Worktree]  ← `git worktree add /tmp/orion-task-{task_id} {base_branch}`
        │
        ▼
[Orion-Code runs in worktree]
        │
        ├── All file operations confined to worktree
        ├── Code execution sandboxed in container (optional, for untrusted code)
        ├── Git operations affect worktree branch only
        └── Task completion → `git worktree remove` (cleanup)
```

**Isolation properties:**
- The main repository is never directly modified. Only the worktree's branch is modified.
- Deleted files in the worktree do not affect the main repository.
- Force-push to main is prevented by bright-line gate (never allows force-push to protected branches).
- If the task fails or the agent goes off-track, the worktree is simply removed -- no cleanup needed.
- Parallel tasks use separate worktrees with no interference.

### 1.3 Tree-Search Inner Skill (MCTS for Code)

For hard software engineering problems (complex refactors, multi-file changes with cascading effects), Orion-Code uses Monte Carlo Tree Search (MCTS) as an inner skill:

```
[Hard Problem Detected]  ← difficulty classifier: problem complexity > threshold
        │
        ▼
[MCTS Root Node]  ← current codebase state
        │
        ▼
[Selection]  ← traverse tree using UCB1 (Upper Confidence Bound) to select promising node
        │
        ▼
[Expansion]  ← generate candidate edits from the selected state (LLM generates edit proposals)
        │
        ▼
[Simulation]  ← apply edit, run tests, observe outcome → reward signal
        │
        ▼
[Backpropagation]  ← update node statistics (win rate, avg reward) up the tree
        │
        ▼
[Repeat Selection→Expansion→Simulation→Backpropagation for N iterations]
        │
        ▼
[Best Path]  ← highest-reward path from root to terminal node = solution
```

The MCTS inner skill is a **cost amplifier**: it converts additional test-time compute into higher solution quality. It is only invoked when the difficulty classifier determines the problem is hard enough to justify the extra cost (the classifier itself is cheap -- a single Haiku-class call). The PRM (Process Reward Model) from [97-qwen-prm](97-qwen-prm.md) evaluates intermediate states and guides the search.

### 1.4 Multi-Reviewer Code Review Team

Before any code change is committed, it passes through a parallel code review team:

```
[Code Change Proposed]
        │
        ▼
[Review Lead dispatches to specialists (Agent Teams)]
        │
        ├── [Security Reviewer]  ← checks for auth bypass, injection, secrets, unsafe patterns
        ├── [Performance Reviewer]  ← checks for N+1 queries, unbounded loops, memory leaks
        ├── [Coverage Reviewer]  ← checks test coverage for changed lines
        └── [Style Reviewer]  ← checks naming, structure, complexity, documentation
        │
        ▼
[Review Lead aggregates findings]
        │
        ├── (CRITICAL issues) → block commit; must fix before merge
        ├── (HIGH issues) → warn; should fix before merge
        └── (MEDIUM/LOW) → annotate; consider fixing
        │
        ▼
[Orion-Code addresses findings] → re-review loop until no CRITICAL/HIGH remain
```

---

## 2. Component Breakdown by Seven-Layer Stack

### L1 -- Foundation

Standard `harness_core/foundation/`. Strict Permission Bridge for code operations: git_push, pip_install, npm_install, cargo_install, delete_file (outside worktree), modify_config. Bright-line gates: FORCE_PUSH_TO_MAIN (always denied), BRANCH_DELETE_PROTECTED (requires explicit approval), PROD_CONFIG_CHANGE (requires two-person review), DELETE_FILE_OUTSIDE_WORKTREE (always denied).

### L2 -- Capability (Code-Optimized)

- **Pretraining (A1):** Code-specialized base models: Claude Sonnet 4.6 for general coding, Qwen-2.5-Coder/DeepSeek-Coder-V2 for specialized code tasks, Haiku 4.5 for lint-fixing and simple refactors.
- **Test-Time Compute (A2):** Extended thinking on hard problems. MCTS inner skill for multi-file refactors. TTC allocation is difficulty-gated: easy problems get standard inference, hard problems get tree search.
- **Trajectory Budget (A3):** Custom ACI maximizes per-step productivity. T_plateau ~50 steps (from SWE-agent trajectory scaling). The trajectory budget is set per-task with plateau detection to terminate early when further steps produce diminishing returns.
- **Multi-Agent (A4):** Code review team (4 specialists + lead). Parallel sub-agents for large-scale refactors (each sub-agent handles a module; lead integrates).
- **Verifier (V):** The test suite is the primary verifier. Cross-channel verifier for security and correctness reviews. PRM evaluates intermediate states during tree search.

### L3 -- Protocol Stack

- **MCP** ([256](256-mcp-2025-2026-evolution.md)): Git MCP, file-edit MCP, test-runner MCP, lint MCP, search MCP (AST-aware), dependency-audit MCP, package-manager MCPs (pip, npm, cargo).
- **A2A** ([254](254-a2a-protocol-deep-dive.md)): Orion-Code exposes capabilities: `code_review`, `feature_implement`, `bug_fix`, `refactor`, `test_write`. Consumable by other agents (Polaris for code-related research, Mentat-Learn for user coding requests).
- **AGNTCY** ([255](255-agntcy-oasf-acp-deep-dive.md)): Published OASF with trust attributes: `verified-vendor`, `sandboxed` (code execution in worktrees/containers), `audited`.
- **SKILL.md + Marketplace** ([257](257-agent-skill-marketplace-landscape.md)): Vendored coding skills primary (language-specific patterns, framework idioms, testing conventions). Marketplace skills via argus with `audited` tier.
- **Routines** ([252](252-routines-pattern-for-self-hosted-agents.md)): Scheduled "weekly tech-debt sweep" (scan for deprecated patterns, update dependencies), "nightly dependency audit" (check for CVEs in dependencies).

### L4 -- Runtime (Hybrid: Agent Teams + LangGraph)

- **Anthropic Agent Teams** ([250](250-anthropic-agent-teams.md)): For multi-reviewer code review (parallel specialists + lead aggregator).
- **LangGraph** ([259](259-langgraph-deep-dive.md)): For the SWE workflow state machine: read → plan → edit → test → fix → review → commit. Postgres checkpointer for durable task execution.
- **MCTS Engine:** Custom implementation integrated with LangGraph nodes for tree search.

### L5 -- Security (Code-Specific Threats)

- **Prompt-injection defense (Critical):** Orion-Code reads attacker-controllable code (PRs, issues, dependency source code, documentation). Full 5-layer defense. Spotlight prompting on all external code.
- **Supply chain security:** SBOM of all installed packages. Signature verification on dependency installs (pip: `--require-hashes`, npm: integrity hashes). Vendored fallback for critical coding tools. Revocation routine checks for compromised packages.
- **Isolation:** Worktree per task mandatory. Container for code execution (builds, tests, dependency installs -- anything that runs arbitrary code). Micro-VM for untrusted-input code execution (third-party PRs, external code samples). Network egress allowlist: only package registries and required development services.
- **Bright-line gates:** GIT_PUSH (requires review-passing + test-passing), FORCE_PUSH (always denied on protected branches), PACKAGE_INSTALL (requires SBOM update + dependency audit), BRANCH_DELETE (requires confirmation), DELETE_FILE_OUTSIDE_WORKTREE (always denied), PROD_CONFIG_CHANGE (requires two-person review).

### L6 -- Operations (Dev Productivity Metrics)

- **Observability:** Per-step ACI productivity metrics: wasted-step ratio (steps that did not advance the task / total steps), per-tool success rate (how often does `edit_file` produce a valid edit?), test-suite pass rate over time. Cost attribution per task.
- **Evaluation:** SWE-bench Verified as the primary eval. Custom internal regression suite (real bugs from the project's history, reproduced and tested). ACI-quality eval (does the ACI enable faster task completion than a baseline ACI?).
- **Durability:** LangGraph Postgres checkpointer. Idempotency on git operations (git operations are naturally idempotent within a worktree). Saga pattern for multi-PR workflows.
- **SRE:** SLO on task-success-rate (SWE-bench Verified score), eval-pass-rate on internal regression suite, P95 task latency. Runbooks for: worktree corruption (remove and recreate), dependency compromise (rollback to vendored version), test-suite regression (git bisect automation).

### L7 -- Compliance

- **SOC 2 Type II:** For enterprise deployment.
- **EU AI Act:** Usually limited risk for internal coding. High-risk if used in critical-infrastructure code (Annex III, point 2). License auditing in SBOM for compliance with open-source license obligations.

---

## 3. Implementation Considerations

### 3.1 ACI Design as an Empirical Process

ACI design is not a one-time specification exercise. The SWE-agent research demonstrated that ACI quality is the single largest lever on coding-agent capability, but the optimal ACI is domain-specific and empirically determined:

- **Measure before designing.** Instrument the agent's current tool usage: which tools are used most? which produce errors? which require multiple calls to accomplish a single logical operation?
- **Iterate on tool granularity.** Tools that are too fine-grained (one tool per operation) increase trajectory length. Tools that are too coarse (one tool does everything) reduce flexibility. The optimal granularity is determined by ablating tool sets and measuring SWE-bench scores.
- **Error recovery as a first-class ACI concern.** The most common ACI failure mode is the agent issuing a malformed tool call, receiving an error, and then retrying with slight variations (wasting steps). A well-designed ACI validates tool parameters before execution and provides informative error messages that guide the agent toward the correct invocation.

### 3.2 Worktree Lifecycle Management

Worktrees are filesystem resources that must be managed across long-running agent sessions:
- **Worktree pool:** Pre-created worktrees for fast task start (avoids the `git worktree add` latency on every task).
- **Worktree cleanup:** Failed tasks may leave worktrees in inconsistent states. A cleanup routine runs every hour: removes worktrees that have been idle for more than 24 hours, prunes branches that were merged or abandoned.
- **Worktree resource limits:** Maximum concurrent worktrees per project (prevents disk exhaustion). Per-worktree disk quota.

### 3.3 MCTS Cost-Benefit Analysis

MCTS is a cost amplifier -- it converts additional compute into higher solution quality. The decision to invoke it must be justified:
- **Difficulty classifier:** A lightweight model (Haiku) classifies task difficulty before MCTS is considered. Only tasks above a difficulty threshold trigger MCTS.
- **Budget gating:** MCTS is allocated a sub-budget within the task's overall budget. If MCTS consumes its sub-budget without finding a solution, the agent falls back to standard single-path completion.
- **Ablation tracking:** SWE-bench scores are tracked with and without MCTS to quantify the marginal benefit. If MCTS provides less than 5% improvement for a given task class, it is disabled for that class.

### 3.4 Tool Security Boundaries

Code-executing tools must be bounded:
- **`run_command`:** Executes in the worktree directory only. Timeout enforced (default 120s, configurable). Environment variables sanitized (no secrets in env). Subprocess resource limits (max memory, max CPU time).
- **`pip_install`/`npm_install`:** Installs only in the worktree's virtual environment. Package name validated against allowlist (no typosquatting). Hash verification required.
- **`git_push`:** Requires bright-line gate approval. Force-push to protected branches is always denied. Push to the task's feature branch only -- never to main/master.

---

**One-line takeaway.** Orion-Code is the SWE-bench-class coding agent whose architecture is built on three load-bearing primitives: a custom Agent-Computer Interface (ACI) designed specifically for software engineering that provides atomic file operations, structured tool outputs, bounded viewports, and AST-aware search -- contributing up to 4x per-step productivity gains over generic interfaces; worktree-per-task isolation that constrains all file modifications to git worktrees, making damage containment mechanical rather than policy-based; and a Monte Carlo Tree Search inner skill that allocates additional test-time compute to hard problems, guided by a Process Reward Model evaluating intermediate solution states; these are composed with a multi-reviewer code review team (security + performance + coverage + style, lead-and-spokes) and bright-line gates on every destructive git operation -- the highest-leverage L2 lever is the custom ACI, the highest-leverage L5 lever is worktree isolation.
