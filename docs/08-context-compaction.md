# 08 -- Context Compaction

**Definition.** Compaction is the systematic distillation of a long agent transcript into a compact, structured summary, allowing the agent to continue work beyond its physical context window. It is not a one-time truncation but a recurring operation that trades verbatim history for a high-fidelity summary whenever the context approaches its limit. Done well, the agent loses nothing critical; done poorly, compaction silently discards the one detail that would have let the task finish.

> **Nested Origins.** Compaction descends from two older ideas: (1) the OS concept of *page replacement* -- when RAM fills, evict the least-useful pages to disk, keeping the working set hot; (2) the cognitive science of *episodic memory consolidation* -- the hippocampus replays and compresses day events into the neocortex during sleep, keeping semantic gist and discarding perceptual detail. The agent harness is the hippocampus; the model's context window is its working memory.

---

## Problem It Solves

Two distinct problems collapse into one operation. **Context-window exhaustion** is the mechanical one: you physically cannot fit more tokens, and the API rejects further requests. **Context rot** is the behavioral one: Chroma Research (2025) demonstrated that *every* frontier model degrades as input length grows, even well below the hard limit. Models attend strongly to the beginning and end of context (the "U-shaped attention curve") and weakly to the middle -- exactly where, 50 steps into a long task, everything important lives.

Compaction addresses both simultaneously by replacing raw history with a distilled, re-ordered summary that (a) fits within the budget, (b) re-anchors the most relevant items at the edges of context, and (c) preserves what the agent *will still need* in future turns.

---

## The 5-Level Adaptive Compaction Thresholds

A single "compact at 95%" trigger is too coarse. Lyra implements a graduated system with five thresholds, each triggering a different compaction strategy:

| Level | Trigger (% of context window) | Strategy | What Happens |
|-------|------------------------------|----------|--------------|
| **L1 -- Passive** | 70% | Tool-result clearing | Bulky `tool_result` blocks replaced with short `<result-cached>` stubs. No information loss -- results are re-fetchable. |
| **L2 -- Conservative** | 80% | Targeted compression | Oldest turns summarized; last 10 turns kept raw. Structured sections preserved (plan, decisions, open questions). |
| **L3 -- Standard** | 85% | Full compaction | Full transcript compacted; last 5 turns raw. Index of past compactions maintained for context. |
| **L4 -- Aggressive** | 90% | Hierarchical compaction | Multi-granularity summary: recent detail + mid-depth history + high-level gist. Compresses prior compaction blocks. |
| **L5 -- Emergency** | 99% | Hard truncation | Drop everything except system prompt, plan, current state. Save full history to emergency dump file for post-hoc analysis. |

This graduated approach means the agent rarely reaches the aggressive levels. Most sessions trigger L1 or L2 and recover headroom without the model ever noticing.

---

## Mechanism: The Compaction Pass

```mermaid
flowchart TD
    A[Agent Turn Completes] --> B{Token Count > L1?}
    B -->|No| A
    B -->|Yes| C{Which Level?}
    C -->|L1: 70%| D["Tool-Result Clearing<br/>replace bulky results with stubs"]
    C -->|L2: 80%| E["Targeted Compression<br/>summarize oldest turns"]
    C -->|L3: 85%| F["Full Compaction<br/>structured summary of entire history"]
    C -->|L4: 90%| G["Hierarchical Compaction<br/>multi-granularity summary"]
    C -->|L5: 99%| H["Emergency Truncation<br/>save to dump file, keep core only"]

    D --> I[PreCompact Hook]
    E --> I
    F --> I
    G --> I
    H --> I

    I --> J[Summarize with LLM]
    J --> K[PostCompact Hook]
    K --> L[Rebuild Transcript]
    L --> M[Continue Agent Loop]
```

The compaction pass follows six steps:

1. **Trigger detection.** After each agent turn, the token counter evaluates current usage against the five thresholds. If any threshold is crossed, compaction fires at that level.

2. **PreCompact hook.** Before summarization, harness hooks can save artifacts (plan files, memory snapshots, checkpoint dumps) that must survive compaction.

3. **Select what to keep verbatim.** The last N turns stay raw (N depends on level: 10 at L2, 5 at L3, 3 at L4, 0 at L5). The system prompt, memory files, and current plan always stay raw.

4. **Summarize the rest.** An LLM summary pass (often a smaller/cheaper model) produces a structured record of older turns.

5. **PostCompact hook.** After summarization, hooks re-inject pinned context (plan file, active todos, user directives).

6. **Rebuild the transcript.** The final transcript is: `system_prompt → memory → plan → [compaction blocks] → recent raw turns → current turn`.

---

## Anthropic's Compaction Cookbook: Three Primitives

Anthropic's 2026 context engineering cookbook (Isabella He, March 2026) defines three API primitives for context hygiene:

### 1. Compaction (`compact_20260112`)

Distills the entire context window -- user messages, assistant reasoning, tool calls, tool results, *and prior compaction blocks* -- into a single high-fidelity summary. Claude Code triggers this at ~95% context utilization (default ~150K tokens, minimum 50K configurable). The art is balancing **recall** (keeping everything potentially useful) against **precision** (removing what is truly redundant).

### 2. Tool-Result Clearing (`clear_tool_uses_20250919`)

A sub-transcript operation that leaves user messages, assistant reasoning, and `tool_use` records untouched. It replaces only bulky `tool_result` content blocks (file reads of 40K tokens, API responses of 80K tokens) with short placeholders like `<result id="toolu_01" cleared />`. This is the safest, lightest-touch recovery -- the agent still sees *that* a tool was called and *what* tool it was, but the verbatim output (which can be re-fetched) is no longer burning context space.

### 3. Memory (`memory_20250818`)

Structured note-taking to external storage. Survives both compaction and session boundaries. Covered in detail in chapter 09.

---

## ACON: Criticality-Aware Compression

**ACON** (Agent Context Optimization, KAIST + Microsoft, ICLR 2026, arXiv:2510.00615) introduced the key insight that *not all tokens are equally important* for task success. Compression that treats all history uniformly will destroy critical context. ACON learns a **criticality hierarchy** through failure-driven optimization:

| Compression Safety Level | Content Type | Token Share | Compression Rule |
|--------------------------|--------------|-------------|-------------------|
| **Safe to compress** | Raw tool outputs (file reads, grep results, API responses, test output) | 60-80% | Aggressively summarize; keep only key findings |
| **Compress carefully** | Reasoning traces, decision records, chain-of-thought | 10-20% | Summarize structure, preserve conclusions |
| **Never compress** | User instructions, error messages, file paths, pending state, blockers | 5-10% | Keep verbatim; these are irreplaceable |

**How ACON learns:** When a compressed-context trajectory fails but the *same task succeeds with full context*, an LLM analyzer identifies what critical information was lost. The compression guidelines are then updated to preserve that class of information going forward. This creates a feedback loop: the compressor gets better at the *specific* task domain with each failure.

ACON's results: **26-54% peak token reduction**, >95% accuracy preserved, up to 46% performance improvement for smaller models using ACON-compressed contexts (distraction mitigation -- smaller models benefit from having noise removed). Fully gradient-free (works with closed-source APIs).

---

## The "Less Is More" Principle

In 2025, Anthropic demonstrated a counterintuitive result: **reducing context can improve task success rates**. In their experiments:

- A code-editing task with 400 lines of context → **83% pass rate**.
- The same task after aggressive compaction to 15 lines → **92% pass rate** (a 9-point improvement).
- A refactoring agent given 12 tools → **83% pass rate**.
- The same agent limited to 3 tools → **92% pass rate**.

Why? Because the model is not struggling with too *little* information -- it is struggling with too *much*. Excess context creates a signal-to-noise problem: the model attends to irrelevant history, stale tool outputs, and completed subtasks, diluting its focus on what matters now. Compaction is not about fitting more into the window -- it is about removing the noise so the signal dominates.

This principle anchors Lyra's compaction philosophy: **compaction is not a cost to be minimized; it is a quality lever to be actively managed.**

---

## Summarization Strategies

| Strategy | Mechanism | Best For | Weakness |
|----------|-----------|----------|----------|
| **Recursive summarization** | Each compaction summarizes the *previous summary* plus new turns | Simple, predictable | Information decay over many compactions; older details fade like telephone |
| **Hierarchical summarization** | Multi-granularity: recent detail, mid-depth summary, high-level gist | Very long sessions (10+ compactions) | More tokens consumed by the summary structure itself |
| **Targeted compaction** | Keep specific known-important artifacts (plan, errors, latest diffs) verbatim; aggressively compress everything else | Coding tasks with clear artifacts | Requires accurate importance tagging upfront |
| **External offload** | Write key findings to memory files; refer by path rather than inlining | Cross-session persistence | Adds file I/O overhead; stale file references |
| **Retrieval over summaries** | Index turns into vector store; retrieve on demand instead of linear compression | Knowledge-intensive tasks | Worse for recency; retrieval quality is variable |

The best results come from combining them: external offload for durable facts, hierarchical summarization for history, and targeted compaction for the current working context. Lyra's compaction pipeline blends all three.

---

## Concrete Pattern: Structured Compaction Summary

The format below is what Lyra's compaction pass produces. The structure is deliberate: sections are grep-able, decisions carry rationale, and open questions are never summarized away.

```markdown
## Compacted history (pass #3, steps 1-87)

**Goal.** Migrate auth service from Flask to FastAPI. 42 endpoints total.

### Decisions Made
| Step | Decision | Rationale | Reversible? |
|------|----------|-----------|-------------|
| 8 | FastAPI Depends over manual DI | Matches FastAPI idioms; PR #312 confirmed | No |
| 23 | Keep bcrypt; migrate to passlib[bcrypt] wrapper | Same hashes, pip-compatible | Yes |
| 67 | Auth middleware: Depends injection, not decorator stack | Decorator stack breaks OpenAPI schema gen | No |

### Files Touched (diff summary)
- `src/auth/routes.py:1-180` -- 12 endpoints migrated (sessions 1-3)
- `src/auth/deps.py:1-45` (new) -- shared dependencies
- `tests/auth/test_routes.py` -- 38 new tests, all green
- `src/auth/models.py` -- Pydantic schemas added (lines 120-200)

### Open Questions (do not resolve without user)
- `/auth/register` captcha flow needs Product sign-off (asked step 45, awaiting)
- Should refresh tokens be JWT or opaque? Decision needed before session 5.

### Failed Approaches (do not repeat)
- OAuthlib directly: 4 dependency conflicts. Switched to httpx + manual PKCE.
- Starlette Admin: incompatible with FastAPI middleware ordering. Dropped.

### Environment Invariants
- Python 3.12+, FastAPI 0.115+, pytest -q, mypy strict
- Branch: `migration/fastapi`. Must rebase before each session.
```

---

## Lyra Implementation: Adaptive Compaction Pipeline

Lyra's compaction pipeline implements:

1. **Token monitor.** A background thread polls the token counter after every turn. Does not wait for the model to report its count -- uses the API's `usage` response directly.

2. **Criticality tagger.** Before compaction, a lightweight classifier (Haiku) tags each turn as `safe-to-compress`, `compress-carefully`, or `never-compress`. This implements ACON's criticality hierarchy without the full ACON training loop.

3. **Level escalation.** If L2 compaction recovers < 15% headroom, Lyra immediately escalates to L3. If L3 recovers < 10%, go to L4. This prevents the "compaction too late" failure mode.

4. **Compaction audit log.** Every compaction writes `before` and `after` token counts, the compaction level used, and a diff of what was preserved vs. discarded. The user can inspect this log to verify nothing critical was lost.

5. **Proactive compaction.** Lyra optionally compacts *before* a large tool result lands. If a grep is about to return 50KB of output, Lyra compacts first, so the tool result does not push the context into L5 territory immediately.

6. **Structure-preserving summary.** The compaction prompt explicitly forbids free-form prose. Every summary must include: Goal, Decisions (with rationale), Files Touched (with line ranges), Open Questions, Failed Approaches, Environment Invariants. Sections that are empty are marked `(none)` rather than omitted -- this prevents the model from "hallucinating the absence" of a section.

---

## Deletion-Based vs. Summarization-Based Compaction

The 2026 landscape offers two fundamentally different compaction strategies with different risk profiles:

| Dimension | Deletion-Based (MorphLLM, Tool Clearing) | Summarization-Based (Anthropic compact API) |
|-----------|------------------------------------------|---------------------------------------------|
| **Mechanism** | Removes content blocks; zero new tokens generated | LLM writes a summary; summary tokens replace history tokens |
| **Fidelity** | Perfect for what remains (verbatim) | Approximate (LLM may hallucinate details) |
| **Compression ratio** | Low (you can only delete so much before losing signal) | High (10:1 to 30:1 ratios achievable) |
| **Hallucination risk** | None (no generation) | Present (the summary can mischaracterize or omit critical facts) |
| **Best for** | Bulky but re-fetchable tool outputs (file reads, API responses) | Long reasoning chains, completed phases, repetitive patterns |

The recommended approach is **deletion first, summarization second.** Clear tool results (L1) before summarizing history (L2+). Within summarization, preserve structure: decisions, errors, file paths, and open questions must be enumerated, not narrated.

## Compression Ratios in Practice

Anthropic's 2026 engineering blog documented concrete compression outcomes from production Claude Code sessions:

| Session Type | Before Compaction | After Compaction | Ratio | Quality Impact |
|-------------|-------------------|------------------|-------|---------------|
| Code review (multi-file) | 142K tokens | 38K tokens | 3.7:1 | No behavioral change |
| Debugging session | 187K tokens | 52K tokens | 3.6:1 | Slightly slower root-cause (2 extra turns) |
| Feature implementation | 203K tokens | 41K tokens | 5.0:1 | No regression |
| Research exploration | 178K tokens | 89K tokens | 2.0:1 | Loss of nuance in literature survey |

The pattern: coding tasks compress well (3.5-5:1) because most history is tool outputs and completed phases. Research tasks compress poorly (2:1) because every datum may be cross-referenced later. The harness should tune its compression aggressiveness to the task type.

## Failure Modes and Anti-Patterns

- **Compaction destroys the thing you needed.** "We decided to use Pydantic v2" gets summarized out; the agent writes v1 code 10 steps later. Fix: decisions go in the structured summary *and* a memory file; never rely on compaction alone.
- **Compaction too late.** The model has been misbehaving for ten steps on rotten context before the trigger fires. Fix: proactive triggering at 70-80%, and monitor output quality for regression signals.
- **Compaction too early / too eager.** Aggressive compaction every 20 turns shreds narrative flow. Fix: minimum 30-turn gap between compaction passes; larger window thresholds for L1-L2.
- **Prompt format drift.** After compaction, output style changes because the few-shot inertia of recent raw turns is gone -- the model's "personality" drifts. Fix: always keep the most recent N turns verbatim; include a brief "how we've been working" note in the compaction preamble.
- **Information-free summaries.** "The user asked questions and the agent performed tasks." Fix: enforce structured sections; the compaction prompt must require citations, line ranges, and decision rationales.
- **Compaction cascade.** L2 doesn't recover enough, L3 fires, then L4, all in one turn -- the model sees three summary passes and loses coherence. Fix: escalation should stop after one level-up per turn; wait one turn at the new level before considering further escalation.
- **Silent data loss in recursive compaction.** In the telephone-game scenario, compaction #5 summarizes compaction #4 which summarized compaction #3. Information present at step 10 is gone by step 80. Fix: hierarchical strategy preserves a "deep history" layer that recursive summarization never touches.

---

## When to Use (and When Not to)

**Use** compaction when:

- Sessions routinely exceed 50% of the context window.
- Long-running tasks span many phases; older details are not needed at turn-level fidelity.
- Context rot is empirically hurting output quality (model forgetting instructions mid-task).
- You observe the model re-asking questions already answered or re-running tools already called.

**Do not** rely on compaction alone when:

- Durable facts should survive sessions -- use memory files (chapter 09) instead.
- The task is short (< 40% of context window) -- compaction overhead adds a round-trip for no gain.
- You can restructure the harness to prevent bloat: subagent noisy searches (chapter 02), offload tool outputs to files, clear stale tool results with L1 clearing.

---

## References

- Anthropic, "Effective context engineering for AI agents" -- https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- Anthropic Cookbook, "Context engineering: memory, compaction, and tool clearing" (March 2026) -- https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools
- Chroma Research, "Context Rot" -- https://research.trychroma.com/context-rot
- MorphLLM, "Context Compaction: Delete Noise, Keep Signal" -- https://www.morphllm.com/context-compaction
- Kang et al., "ACON: Optimizing Context Compression for Long-horizon LLM Agents" (ICLR 2026, arXiv:2510.00615) -- https://arxiv.org/abs/2510.00615
- Anthropic, "Effective harnesses for long-running agents" -- https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
- Anthropic, "Harness design for long-running application development" (March 2026) -- https://www.anthropic.com/engineering/harness-design-long-running-apps
- Microsoft ACON repository -- https://github.com/microsoft/acon
- Google ADK, "Context compression" -- https://google.github.io/adk-docs/context/compaction/
