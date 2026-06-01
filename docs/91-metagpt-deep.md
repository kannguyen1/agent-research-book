# 91 — MetaGPT (Paper Deep-Dive): SOPs for Multi-Agent Collaboration

**Paper.** Sirui Hong, Mingchen Zhuge, Jiaqi Chen, Xiawu Zheng, Yuheng Cheng, Ceyao Zhang, Jinlin Wang, Zili Wang, Steven Ka Shing Yau, Zijuan Lin, Liyang Zhou, Chenyu Ran, Lingfeng Xiao, Chenglin Wu, Jürgen Schmidhuber — *MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework* — **ICLR 2024** (Oral, top 1.2% of submissions, #1 in LLM Agent category) — arXiv:2308.00352 (v7, 1 Nov 2024).

**One-line definition.** Encoding **software development SOPs** as multi-agent communication protocols whose hand-offs are structured outputs (PRD, system design, tasks, code, tests), plus a shared message pool with publish-subscribe routing and executable feedback, so intermediate artifacts stay verifiable and cascaded hallucination from naive LLM chains is reduced — a full "AI software company" where agents fill organizational roles with typed document interfaces between stations.

## Why This Paper Matters

Before MetaGPT, "societies of LLM agents" for software engineering were largely unstructured: agents chatted freely, information distorted like a game of telephone, and output quality was inconsistent. MetaGPT demonstrated that **SDLC structure is a learnable and enforceable inductive bias.** The paper's core insight — that human organizational SOPs are not just metaphor but an implementable protocol — transformed multi-agent engineering from an artisanal experiment into a reproducible discipline.

The paper's ICLR 2024 Oral acceptance (top 1.2%, #1 ranked in its category) reflects both the novelty of the approach and the rigor of the evaluation. MetaGPT is now the reference implementation for "assembly-line agents" — systems where specialized roles produce typed intermediate artifacts that gate downstream work. Modern agent CLIs (Claude Code subagents, Cursor agent mode, gstack's 23-specialist roster) all inherit the role-based, artifact-gated pattern, even when they don't use MetaGPT's code.

The paper also introduced the concept of **meta-programming redefined for the LLM era:** not "programs that write programs" in the Lisp sense, but "programming the process by which programs are written" — encoding the software development methodology itself as a prompt-and-routing graph. This reframing of methodology-as-code is arguably more influential than the specific agent implementation.

## Problem It Solves

**Cascading hallucinations in multi-agent chains.** When multiple LLMs interact without checkpointed, schema-like artifacts, errors compound multiplicatively. If Agent A produces a slightly wrong requirement, Agent B interprets it loosely, Agent C implements a misinterpretation, and Agent D tests the wrong thing — the final output bears little resemblance to the original intent. Each hop amplifies error. MetaGPT's solution: every inter-agent handoff is a **structured document** with required fields, so missing or malformed information is visible and rejectable before it cascades.

**Telephone-game drift in unstructured communication.** Natural language as the sole inter-agent bus causes information to degrade over multiple hops — the same phenomenon that makes the children's game "telephone" work. Agents rephrase, omit, and reinterpret; by the 5th hop, the message is unrecognizable. MetaGPT replaces free-text chat with **typed documents** (PRD has User Stories and Requirement Pool fields; System Design has File List, Data Structures, API Definitions, and Sequence Diagrams) — the schema enforces information preservation across hops.

**Operational pathologies in prior multi-agent systems.** The paper catalogs specific failure modes in early multi-agent code generation: repeated instructions (Agent A asks Agent B for code; Agent B asks Agent A for clarification; cycle repeats), infinite message loops (no termination condition), and role drift (the "programmer" starts acting like the "architect"). MetaGPT's SOP enforces a linear workflow with clear phase boundaries and prerequisite gating — a role cannot activate until its input documents exist, preventing infinite regress.

## Core Idea

Model a software company as a **ReAct-style multi-agent system** where each agent has a profile (name, role, goal, constraints), role-specific skills (PM can search the web; Engineer can execute code), and work proceeds down a linear SDLC SOP: **PRD → System Design → Task Decomposition → Implementation → QA.** Each stage consumes typed documents and emits the next, rather than engaging in ad hoc chat. All structured messages go to a **shared message pool**; agents **subscribe** to the prerequisites their role needs, reducing pairwise chatter. After code exists, the Engineer loop closes with executable feedback: run code and tests, retry up to 3 times, using memory and requirements/design context for debugging.

The conceptual architecture:

```
┌──────────────────────────────────────────────────────────────────┐
│                      MetaGPT "AI Software Company"                │
│                                                                  │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────┐     │
│  │  PRODUCT  │   │ARCHITECT │   │ PROJECT  │   │ ENGINEER │     │
│  │  MANAGER  │──▶│          │──▶│ MANAGER  │──▶│   + QA   │     │
│  │           │   │          │   │          │   │          │     │
│  │  • PRD    │   │• Design  │   │• Tasks   │   │• Code    │     │
│  │  • Reqs   │   │• APIs    │   │• Assign  │   │• Tests   │     │
│  └─────┬─────┘   └─────┬────┘   └─────┬────┘   └─────┬────┘     │
│        │               │              │              │           │
│        ▼               ▼              ▼              ▼           │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              SHARED MESSAGE POOL (Pub/Sub)                │   │
│  │  ┌────────┐ ┌──────────┐ ┌────────┐ ┌──────────────────┐ │   │
│  │  │  PRD   │ │Design Doc│ │Tasks   │ │Code + Test Results│ │   │
│  │  └────────┘ └──────────┘ └────────┘ └──────────────────┘ │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  Engineer Inner Loop: Code → Test → Fail? → Debug (≤3 retries)   │
└──────────────────────────────────────────────────────────────────┘
```

## Mechanism (Step by Step)

### (a) SOP Encoded as Role Sequence

**Five roles** (Figure 1/3, Section 3.1): **Product Manager, Architect, Project Manager, Engineer, QA Engineer.** Each role is a ReAct-style agent with:

- **Profile:** Name, role description, goal statement, and behavioral constraints. Example Engineer profile: "Name: Alex. Role: Engineer. Goal: Write elegant, readable, extensible, efficient code. Constraints: Conform to PEP8 standards; code should be modular and easy to maintain."
- **Skills:** Role-specific tool access. PM: web search for competitive analysis. Architect: diagram generation. Engineer: code execution environment. QA: test runner.
- **Activation condition:** A role only activates when all its prerequisite artifacts exist in the message pool. The Architect waits for the PRD; the Engineer waits for the task decomposition.

**Linear workflow (Appendix B provides full examples):**

```
PRD (PM)
  ↓ contains: User Stories, Requirement Pool (P0/P1/P2), Competitive Analysis
System Design (Architect)
  ↓ contains: File List, Data Structures, API/Interface Definitions, Sequence Diagrams
Task Decomposition (Project Manager)
  ↓ contains: Task List, Per-File Assignments, Shared Knowledge
Code Generation (Engineer)
  ↓ contains: Implemented Files, Unit Tests, Execution Results
QA Review (QA Engineer)
  ↓ contains: Test Report, Bug List, Acceptance Decision
```

**Pseudocode — coarse role transition with dependency gating:**

```text
SOP: [PM, AR, PJ, EN, QA]
pool ← ∅
for role R in SOP (in order):
  wait until all prerequisite artifacts for R are in pool  # subscription satisfied
  out ← R.run(context = subscribed(pool), tools = skills(R))
  pool.publish(structured(out))  # PRD, design, tasks, code, tests per schema

# Engineer inner loop may iterate with executable feedback before QA finalizes
```

### (b) Structured Communication Interfaces

Each role must emit content conforming to a schema (Section 3.2). The schemas are not optional — they are enforced by the prompting templates:

- **PM → PRD:** Must include User Stories (with acceptance criteria), Requirement Pool (prioritized P0/P1/P2), and Competitive Analysis. Appendix B shows a full PRD for a "2048 game" including "Anything UNCLEAR" sections to surface ambiguity early.
- **Architect → System Design:** Must include File List (every source file to be created), Data Structures (classes, their fields, and relationships), API/Interface definitions (function signatures, parameter types, return types), and Sequence Diagrams (Mermaid-format flow descriptions).
- **Project Manager → Task Decomposition:** Must include a Task List with per-task descriptions and a mapping from tasks to files from the Architect's file list.
- **Engineer → Code:** Must produce files matching the Architect's file list, with implementations conforming to the defined APIs and data structures.
- **QA → Test Report:** Must include unit test results, identified bugs, and pass/fail verdict per requirement.

The paper explicitly contrasts this with ChatDev-style **dialogue:** in MetaGPT, "documents and diagrams" are the message body, so irrelevant or missing fields are less likely to hide in small talk. If the Engineer receives a System Design missing the API Definitions section, the absence is detectable — the Engineer can request clarification rather than guessing.

### (c) Publish-Subscribe Message Routing

The **shared message pool** (Figure 2) is the architectural innovation that distinguishes MetaGPT from pairwise chat systems:

- **Every agent publishes** structured messages into a global pool. No agent sends messages directly to another agent.
- **Every agent subscribes** to the message types relevant to its role. The Architect subscribes to PRD messages; the Engineer subscribes to PRD, System Design, and Task Decomposition messages.
- **Subscription gating:** A role's ReAct loop only begins when all its subscribed prerequisite message types are present in the pool. This implements directional information flow while keeping a single source of truth for shared artifacts.
- **Benefits over pairwise chat:**
  1. Eliminates N×N dialog topology — with 5 agents, pairwise chat requires up to 20 directed communication channels; pub/sub requires 5 (each agent reads from and writes to the pool).
  2. Prevents information siloing — the PRD remains addressable to all downstream roles without re-asking the PM.
  3. Enables asynchronous operation — the Architect doesn't need to wait for the PM to be "available"; it reads the PRD from the pool when ready.

### (d) Executable Feedback

After initial code generation, the Engineer does not rely solely on an LLM critic. The feedback loop (Section 3.3; Figure 2 right):

1. **Write and run unit tests** for the generated code.
2. **On failure:** Use execution memory (stdout, stderr, test output) plus cross-checks against the PRD (does the code implement the requirements?), the System Design (does the code match the specified APIs and data structures?), and the code itself (is the bug a logic error or a typo?).
3. **Debug and retry:** Patch the code based on the combined feedback. Maximum 3 retries.
4. **On success (or 3 failures):** Pass to QA.

This directly targets the "non-executable code review" limits of prior work. The paper notes that early MetaGPT versions without execution feedback would pass code that "review-only" LLM critics deemed correct — but the code didn't actually run. The executable feedback loop catches these hallucinated approvals.

### (e) Pool as ReAct Environment

The message pool is the ReAct **environment** (Section 3.1): each agent **observes** subscribed messages from the pool, **thinks** (ReAct reasoning step), **acts** by publishing new structured messages to the pool. The pool thus serves as both communication medium and state — all agent interactions are mediated through it, making the system's complete state reconstructible from the pool's message history. This enables **logging and replay** — you can replay a MetaGPT run by re-publishing the same messages in the same order.

## Empirical Results

### HumanEval / MBPP (Pass@1)

| Method | HumanEval | MBPP |
|--------|-----------|------|
| GPT-4 (raw, single-call) | 81.7% | 82.3% |
| **MetaGPT** | **85.9%** | **87.7%** |

The ~4 pp gain over raw GPT-4 is meaningful but not the headline. Appendix Table 7 shows GPT-4 alone is highly sensitive to prompt format and parser — scores range from ~72% to ~81% depending on settings. MetaGPT's value is partly in **standardizing** the prompt engineering so results are reproducible across runs and configurations.

### SoftwareDev — The Main Multi-Agent Comparison

**Table 1 (MetaGPT configurations vs. ChatDev on 7 representative tasks):**

| Metric | ChatDev | MetaGPT w/o Feedback | MetaGPT (full) |
|--------|---------|---------------------|----------------|
| Executability (1–4) | 2.25 | 3.67 | **3.75** |
| Running time (seconds) | 762 | **503** | 541 |
| Token usage | **19,292** | 24,613 | 31,255 |
| Total code lines | 77.5 | 194.6 | **251.4** |
| Productivity (tokens/line) | 248.9 | **126.5** | 124.3 |
| Human revision cost (count) | 2.5 | 2.25 | **0.83** |

**Reading these numbers:**

- **Executability:** MetaGPT nearly doubles ChatDev's score. The full system (3.75) edges out the no-feedback variant (3.67) — the executable feedback loop provides a small but consistent boost.
- **Token usage:** MetaGPT uses ~62% more tokens than ChatDev (31,255 vs. 19,292). This is the cost of structured artifacts — PRDs, design docs, and task decompositions are verbose. But...
- **Productivity:** MetaGPT achieves ~2× better tokens-per-line (124.3 vs. 248.9) — the extra tokens produce proportionally more code. The structured artifacts are not waste; they guide more efficient code generation.
- **Human revision cost:** MetaGPT reduces the number of human fixes needed from 2.5 (ChatDev) to 0.83 — a 67% reduction. This is the metric that matters most for practical deployment: how much human work is saved?

**Table 4 (App. C.2, 11 tasks, broader baselines):**

| Framework | Avg. Executability (1–4) |
|-----------|--------------------------|
| AutoGPT | 1.0 |
| LangChain | 1.0 |
| AgentVerse | 1.0 |
| ChatDev | 2.1 |
| **MetaGPT** | **3.9** |

General-purpose agent frameworks (AutoGPT, LangChain, AgentVerse) achieve executability of 1.0 — essentially zero working software. ChatDev and MetaGPT, designed specifically for software development, dramatically outperform general frameworks. This validates the paper's thesis: domain-specific SOPs beat general-purpose agent loops for structured output tasks.

### Executable Feedback Ablation

Adding executable feedback yields **+4.2%** on HumanEval and **+5.4%** on MBPP (Section 4.4). Table 1 shows executability 3.67 → 3.75 and human revisions 2.25 → 0.83 when feedback is enabled. The impact on human revisions (67% reduction) is larger than the impact on raw executability — feedback helps the agent self-correct before handing off to humans.

### Role Ablation (Table 3)

| Configuration | Agents | Executability | Cost ($) | Human Revisions |
|--------------|--------|---------------|----------|-----------------|
| Engineer only | 1 | 1.0 | 0.915 | 10 |
| + Product Manager | 2 | 2.0 | — | 6.5 |
| + Architect | 3 | 4.0 | — | 3.5 |
| Full (4 roles + QA) | 4+ | 4.0 | — | 2.5 |

Each added role monotonically improves executability and reduces human revisions — at increasing dollar cost. The PM adds requirements clarity; the Architect adds structural coherence; the Project Manager adds task granularity. The Engineer alone produces code that runs 0% of the time on SoftwareDev tasks — the roles are not cosmetic; they are load-bearing.

## Variants and Ablations

**LLM backend (Table 5, Appendix).** GPT-4 achieves 3.8 executability; GPT-3.5 drops to 2.8; Deepseek Coder 33B drops to 1.4. **SOPs do not erase the backbone model's capability ceiling.** MetaGPT amplifies whatever model is underneath — weak models produce weak outputs regardless of process quality. This is important for harness designers: don't expect SOPs to compensate for a weak base model.

**Prompt detail level (Table 6).** Detailed user prompts (explicit feature lists, constraints, tech stack specifications) reach 4.0 executability. High-level prompts ("build a 2048 game") still reach 3.8. MetaGPT is reasonably robust to prompt specificity — the internal SOP fills in missing detail that a single-call LLM would need in the prompt.

**GPT-4 prompt sensitivity (Appendix Table 7).** Raw GPT-4 HumanEval scores range from ~72% to ~81% depending on prompt format and output parser. MetaGPT's structured output format eliminates this variance — the agent always produces code in the expected format with the expected structure.

## Failure Modes and Limitations

**SOP rigidity.** The linear SDLC workflow is a feature for coherence and a bug for tasks that need exploration, backtracking, or cross-cutting edits. If the Architect makes a design decision that the Engineer discovers is infeasible, there is no mechanism to loop back and revise the design. The workflow is strictly forward. Real software development involves iteration between design and implementation; MetaGPT's waterfall model cannot capture this.

**Overhead for small jobs.** Five roles with full artifact chains (PRD, design doc, task list) for a 50-line utility function is wasteful. Table 1 shows ~31K tokens per software project — for a HumanEval-sized function (~20 lines), this is ~1,500 tokens per line. MetaGPT is designed for multi-file, multi-hundred-line projects; using it for single functions is overkill.

**Prompt/parser sensitivity.** Table 7 shows GPT-4's HumanEval score swings by ~9 pp across settings. MetaGPT's structured prompts reduce this variance but don't eliminate it — the system is only as good as the prompt engineering that defines each role's behavior.

**Diversity risk.** A fixed SOP with homogeneous role prompts (all roles use GPT-4, all roles follow the same reasoning patterns) can collapse agent diversity. Every run walks the same stations; roles share the same inductive prior. The paper's pub/sub and structured artifacts mitigate chat drift but do not guarantee ideation diversity. If every role shares the same blind spots (e.g., all roles assume a web-based architecture when a CLI tool would be simpler), the system cannot self-correct.

**No UI/multimodal stack.** Appendix D notes that at publication time, MetaGPT had no dedicated UI generation capabilities and no multimodal (image, audio) processing. The system is text-in, text-out.

**User checkpointing pain.** The paper notes that human operators want to pause/resume individual agents (e.g., review the PRD before the Architect starts), but the linear SOP does not natively support this. Pause/resume at arbitrary points requires engineering the pool to support intermediate human injection.

## When to Use, When Not

**Use MetaGPT when:**
- You need end-to-end small/medium application generation with traceable intermediate artifacts (you can inspect the PRD, design doc, and task list).
- You can pay multi-role token and wall-clock cost (~31K tokens, ~9 minutes for a small app).
- You have runnable tests or can synthesize them (the executable feedback loop is critical).
- You benefit from document-shaped interfaces for hand-off between teams (the artifacts are human-readable and serve as documentation).
- The task is well-specified and follows a predictable development pattern (CRUD apps, data pipelines, CLI tools).

**Avoid when:**
- Single-function coding benchmarks where one strong code-generation call suffices. The overhead is not justified.
- Research-oriented open-ended design where a single agent with tools beats a rigid pipeline.
- You cannot execute code safely to close the feedback loop (no sandbox, no test environment).
- The task requires iterative design with backtracking — MetaGPT's waterfall cannot loop.

## Implications for Harness Engineering

MetaGPT is the **canonical SOP-driven multi-agent SDLC framework.** Its architectural patterns are now standard:

- **[02-subagent-delegation](02-subagent-delegation.md):** Compressing MetaGPT's 5 roles into fewer subagents while preserving the artifact-gating pattern. Modern harnesses often use 2–3 subagents (planner, coder, reviewer) rather than 5, but the artifact-handoff pattern is the same.
- **[20-metagpt-role-based-workflows](20-metagpt-role-based-workflows.md):** Shorter pattern summary; this file provides the ICLR-anchored mechanism and numbers.
- **[92-chatdev](92-chatdev.md):** Chat-centric peer — ChatDev uses dialogue chains; MetaGPT uses structured documents. Table 1 in this paper is the in-paper head-to-head.
- **[98-diversity-collapse-mas](98-diversity-collapse-mas.md):** Homogeneity risk under shared protocols. MetaGPT's fixed SOP and homogeneous model backbone are exactly the conditions that the diversity collapse paper identifies as risky. Adding heterogeneous models, varied role prompts, and dissent mechanisms would address this.
- **Modern agent CLIs:** Claude Code subagents, Cursor agent mode, and gstack's specialist rosters all inherit the role-based + phased pattern — system prompts as job definitions and structured hand-offs. MetaGPT proved the pattern works; the ecosystem adapted it.

## Connections to Other Work

- **[20-metagpt-role-based-workflows](20-metagpt-role-based-workflows.md):** Workflow-oriented summary.
- **[02-subagent-delegation](02-subagent-delegation.md):** Subagent architecture in modern harnesses.
- **[92-chatdev](92-chatdev.md):** Chat-centric alternative; direct comparison in Table 1.
- **[98-diversity-collapse-mas](98-diversity-collapse-mas.md):** Diversity risk under fixed SOPs and homogeneous models.
- **[77-meta-tts-agentic-coding](77-meta-tts-agentic-coding.md):** Test-time scaling vs. MetaGPT's SOP/artifact approach — complementary, not competing.
- **ReAct (Yao et al., ICLR 2023):** The agent behavior pattern used by all MetaGPT roles.
- **Belbin Team Roles, Agile Manifesto, Peopleware:** Human organizational theory cited as inspiration for role design.

## Key Takeaways

1. **SOPs as protocols** — prompt + schema + order, not open chat. The structured artifact chain is the paper's core innovation.
2. **Artifacts in a pool** — PRD / design / tasks / code / tests are the message types. Pub/sub eliminates N×N chat complexity.
3. **Executable feedback** — +4.2% HumanEval / +5.4% MBPP Pass@1; reduces human revisions from 2.5 to 0.83 (67% reduction).
4. **Scores** — 85.9% / 87.7% HumanEval/MBPP; SoftwareDev executability 3.75 vs. ChatDev 2.25, 31,255 tokens, 124.3 tok/line vs. ChatDev 248.9.
5. **Limits** — linear SOP rigidity (no backtracking), LLM capability ceiling (Table 5/7), diversity risk under fixed roles and homogeneous models, overhead for small tasks.

## References

- Hong, Zhuge, Chen, et al. *MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework.* ICLR 2024 (Oral). arXiv:2308.00352. <https://arxiv.org/abs/2308.00352>
- MetaGPT (code): <https://github.com/geekan/MetaGPT>
- Yao et al. *ReAct: Synergizing Reasoning and Acting in Language Models.* ICLR 2023.
- Qian et al. *Communicative Agents for Software Development* (ChatDev). arXiv:2307.07924.
- Belbin team roles; Agile Manifesto; DeMarco & Lister, *Peopleware* — human organizational theory cited in the paper's introduction.
