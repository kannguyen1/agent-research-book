# 92 — ChatDev: Communicative Agents for Software Development

**Paper.** Chen Qian, Wei Liu, Hongzhang Liu, Nuo Chen, Yufan Dang, Jiahao Li, Cheng Yang, Weize Chen, Yusheng Su, Xin Cong, Juyuan Xu, Dahai Li, Zhiyuan Liu, Maosong Sun — *ChatDev: Communicative Agents for Software Development* — **ACL 2024** — arXiv:2307.07924v5 — Tsinghua University; The University of Sydney; BUPT; Modelbest Inc. — 2023 (revised 5 June 2024).

**One-line definition.** A multi-agent virtual software company organized as a **waterfall SDLC** with chat-based collaboration along a **chat chain** — instructor/assistant dyads per subtask that engage in bounded multi-turn dialogue, a **communicative dehallucination** pattern where the assistant interrogates the instructor for specificity before committing code, and **staged short-/long-term memory** that carries only prior subtask solutions (not raw chat logs) across phase boundaries — achieving 88% executability and 56% completeness on the SRDD benchmark with ChatGPT-3.5.

## Why This Paper Matters

ChatDev and MetaGPT are the two canonical multi-agent software development frameworks from the 2023–2024 era, and they represent fundamentally different design philosophies. MetaGPT encodes SDLC as **structured documents with typed schemas** passing through a publish-subscribe message pool. ChatDev encodes SDLC as **structured conversation** — dyadic dialogues between an instructor and an assistant, organized into phases and subtasks, where the "artifact" is the agreed-upon solution extracted from the conversation.

The distinction matters for harness engineering because it defines a design spectrum: **artifact-centric** (MetaGPT) vs. **dialogue-centric** (ChatDev) multi-agent coordination. Modern harnesses mix both — structured artifacts for handoffs, dialogue for debugging and refinement. ChatDev contributed the dialogue-side primitives: the chat chain (sequential decomposition of development into conversational subtasks), communicative dehallucination (the assistant interrogates the instructor before generating), and staged memory (short-term for intra-phase coherence, long-term for cross-phase context).

ChatDev also demonstrated that **ChatGPT-3.5** (not GPT-4) could produce working software through structured multi-agent collaboration — a cost-efficiency result (~$1–2 per software project in API costs at the time) that made multi-agent software development economically viable for budget-constrained deployments.

## Problem It Solves

**Technical inconsistency across SDLC phases.** Prior work often used different deep-learning machinery for different development phases (e.g., a specialized model for requirements analysis, another for code generation, another for testing). These models had incompatible representations, making cross-phase information transfer lossy and error-prone. ChatDev uses a single communication substrate (natural language dialogue) for all phases, eliminating the representation mismatch.

**Coding hallucinations from vague instructions.** Single-step or one-shot LLM coding produces incomplete, non-executable, or requirement-inconsistent code when instructions are vague. ChatDev's multi-turn dialogue within each subtask forces the instructor to progressively specify requirements and the assistant to request clarification before generating — reducing the "guess and hallucinate" failure mode.

**Fragmented development pipelines.** Separate tools for design, coding, and testing require manual integration and handoff. ChatDev's unified chat chain carries context across phases automatically — the design discussion informs the coding discussion, which informs the testing discussion — without manual pipeline engineering.

## Core Idea

Instantiate a virtual software company with agents playing social roles (CEO, CTO, programmer, reviewer, tester). Organize work as a **chat chain** C = ⟨P_1, ..., P_{|C|}⟩ where each phase P_i is a sequence of subtasks, and each subtask is a **bounded dyadic dialogue** between an Instructor and an Assistant. The dialogue loops until consensus and a typed solution τ is extracted (text or code). **Inception prompts** lock role behavior at subtask start. **Short-term memory** carries the current phase dialogue; **long-term memory** injects only prior subtask solutions into the next phase. **Communicative dehallucination (CDH)** modifies the standard turn pattern so the assistant first interrogates the instructor for missing concrete detail before generating a final answer.

```
┌──────────────────────────────────────────────────────────────┐
│                     CHATDEV FRAMEWORK                         │
│                                                              │
│  Chat Chain: Design → Coding → Testing                       │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Phase: DESIGN                                        │    │
│  │  Subtask 1: Requirements Analysis                    │    │
│  │   [Instructor: CEO] ◄─── dialogue ───► [Assistant: CTO]  │
│  │   → Solution τ₁ (requirements spec)                  │    │
│  └─────────────────────────────────────────────────────┘    │
│                         │                                    │
│                         ▼ (long-term memory: τ₁ only)        │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Phase: CODING                                        │    │
│  │  Subtask 2: Code Writing                             │    │
│  │   [Instructor: CTO] ◄─── dialogue ───► [Asst: Programmer]│
│  │   → Solution τ₂ (source code)                        │    │
│  │  Subtask 3: Code Completion                          │    │
│  │   [Instructor: CTO] ◄─── dialogue ───► [Asst: Programmer]│
│  │   → Solution τ₃ (completed code)                     │    │
│  └─────────────────────────────────────────────────────┘    │
│                         │                                    │
│                         ▼ (long-term memory: τ₂, τ₃)         │
│  ┌─────────────────────────────────────────────────────┐    │
│  │ Phase: TESTING                                       │    │
│  │  Subtask 4: Code Review (static)                     │    │
│  │   [Instructor: Reviewer] ◄──► [Asst: Programmer]     │    │
│  │  Subtask 5: System Testing (dynamic)                 │    │
│  │   [Instructor: Tester] ◄──► [Asst: Programmer]       │    │
│  └─────────────────────────────────────────────────────┘    │
│                                                              │
│  Memory: Short-term = current phase dialogue                 │
│          Long-term  = {τ₁, τ₂, τ₃, ...} (solutions only)    │
└──────────────────────────────────────────────────────────────┘
```

## Mechanism (Step by Step)

### (a) Chat Chain Architecture

The chat chain is the formal backbone (paper Eq. 1):

- C = ⟨P_1, ..., P_{|C|}⟩ — the overall development process is a sequence of phases.
- P_i = ⟨T_1, ..., T_{|P_i|}⟩ — each phase is a sequence of subtasks.
- T_j = τ(C(I, A)) — each subtask is a solution τ extracted from a bounded dialogue C(I, A).
- C(I, A) = ⟨I → A, A ; I⟩ — the dialogue alternates: Instructor speaks, Assistant responds, and the cycle repeats.

**Key property: sequential and bounded.** Each subtask must reach consensus within a fixed dialogue budget (10 rounds max, or 2 successive rounds with unchanged code for code-heavy subtasks). If the budget is exhausted, the best answer so far is extracted. This prevents infinite loops and bounds cost.

**Why dyads?** Two agents per subtask (Instructor + Assistant) rather than multi-agent broadcast. This simplifies consensus — with only two participants, agreement or disagreement is clear. It also reduces communication complexity: O(1) per subtask rather than O(N²) for N-agent broadcast.

### (b) SDLC Phases

The operational decomposition is **three core phases with five subtasks** (Section 4):

1. **Design phase:** Requirements analysis — CEO (Instructor) and CTO (Assistant) discuss what to build. The CTO asks clarifying questions; the CEO specifies features, constraints, and priorities. Output: a requirements specification (τ₁).
2. **Coding phase (two subtasks):**
   - **Code writing:** CTO (Instructor) and Programmer (Assistant) translate requirements into code. CDH is active here — the Programmer interrogates the CTO about dependencies, APIs, and edge cases before generating.
   - **Code completion:** CTO and Programmer fill in missing implementations, handle edge cases, and ensure all functions have bodies. CDH active.
3. **Testing phase (two subtasks):**
   - **Code review (static):** Reviewer (Instructor) and Programmer (Assistant) examine code for bugs, style issues, and requirement mismatches. CDH active.
   - **System testing (dynamic):** Tester (Instructor) and Programmer (Assistant) run the code, identify runtime errors, and fix them. CDH active.

**Documentation** is not a separate named phase but emerges from the design dialogue and code comments — the natural-language artifacts produced during discussion serve as informal documentation.

### (c) Inception Prompts and Role Specialization

At subtask start, the framework applies **inception prompting** (paper Eq. 2): symmetric system prompts P_I and P_A that encode:

- **Subtask overview:** What this subtask is about and why it matters.
- **Role definition:** Who each agent is (name, title, responsibilities).
- **Specialized knowledge:** Domain-specific guidance (e.g., "prefer GUI applications" for a Programmer working on a GUI task).
- **Tools and capabilities:** What each agent can do (e.g., the Programmer can write code; the Tester can run code).
- **Communication protocol:** How to structure messages, when to ask questions, when to conclude.
- **Stop conditions:** When the subtask is complete (consensus reached, solution acceptable).
- **Behavioral constraints:** No role-flipping (Instructor stays Instructor), no repeated non-progress instructions, no facile acknowledgments that don't change artifacts.

The ablation removing roles (**⧹Roles**) collapses executability to 0.58 and quality to 0.2212 (Table 4). Roles are not cosmetic — the "prefer GUI" constraint causes the Programmer to generate GUI code instead of CLI defaults; the "careful reviewer" role produces concrete defect findings instead of vague praise.

### (d) Thought Instructions for Agent Communication

The Instructor steers multi-turn flow toward subtask completion; the Assistant complies without role-flipping. Turn updates follow paper Eqs. 3–4:

- **Short-term memory M_i^t** accumulates all (Instructor, Assistant) pairs within the current phase.
- The **Instructor** conditions on M_i^{t-1} to generate the next instruction.
- The **Assistant** conditions on M_i^{t-1} plus the latest instruction to generate the response.
- **Termination:** After 10 communication rounds OR 2 successive rounds with unchanged code (for code subtasks) OR explicit consensus declaration.

### (e) Communicative Dehallucination (CDH)

This is ChatDev's most distinctive contribution — a **pattern-level fix for vague instruction → placeholder code:**

**Standard (vanilla) turn pattern (paper Eq. 6):**
```
I → A:   "Build a login page"
A → I:   "Here's the code: [placeholder, TODO: implement authentication]"
```

**CDH turn pattern (paper Eq. 7):**
```
I → A:   "Build a login page"
A → I:   "What authentication method should I use? (JWT, session, OAuth?)
          What should the page look like? (fields, styling, error messages?)
          What backend API endpoint handles login?"
I → A:   "Use JWT. Fields: email, password, 'remember me' checkbox.
          Endpoint: POST /api/auth/login. Style: minimal, centered card."
A → I:   "Here's the code: [complete, working implementation]"
```

The CDH insertion — Assistant interrogates Instructor for specifics before generating — is a simple prompt-engineering change with measurable impact. Ablating CDH (**⧹CDH**) drops completeness from 0.56 → 0.47 and quality from 0.3953 → 0.3094 (Table 4). The mechanism targets the root cause of placeholder code: vague instructions.

**Why CDH works:** LLMs are trained to be helpful and will generate *something* even when instructions are vague — leading to `TODO`, `pass`, and placeholder implementations. By requiring the Assistant to first interrogate, CDH forces the Instructor to provide specificity *before* generation, eliminating the vague-instruction failure mode at its source.

### (f) Memory Stream

**Short-term memory (Eq. 3):** All (Instructor_k, Assistant_k) pairs in the current phase. This maintains dialogue coherence — the Instructor's next instruction builds on the full conversation history.

**Long-term memory (Eq. 5):** Only the **solutions τ** from prior subtasks — not the raw dialogue. At phase i+1, the first Instructor prompt merges the injected memory M̃ (prior solutions only) with the phase entry prompt. This is a deliberate compression: raw dialogue is noisy and verbose; extracted solutions are clean and actionable. It also mitigates context overflow — storing full dialogue logs across phases would exhaust the context window on complex projects.

**The staged memory design directly addresses a key harness engineering concern:** how to carry context across long, multi-phase agent runs without exceeding context limits. ChatDev's answer — store only the outputs, not the process — is simple but effective. Modern agent harnesses can improve on this with summarization (store compressed dialogue) or embedding-based retrieval (store everything, retrieve relevant snippets), but the principle (don't dump raw logs into the next phase's context) remains valid.

## Empirical Results

### Holistic Software Metrics (Table 1, SRDD benchmark, 1,200 prompts, ChatGPT-3.5, temp=0.2)

| Metric | ChatDev | GPT-Engineer | MetaGPT |
|--------|---------|-------------|---------|
| **Completeness** (no placeholders) | **0.5600** | 0.5022 | 0.4834 |
| **Executability** (compiles + runs) | **0.8800** | 0.3583 | 0.4145 |
| **Consistency** (code↔req embedding cosine) | **0.8021** | 0.7887 | 0.7601 |
| **Quality** (product of three) | **0.3953** | 0.1419 | 0.1523 |

Differences vs. baselines are marked statistically significant at p ≤ 0.05 where shown. ChatDev dominates on all four metrics, most dramatically on executability (0.88 vs. 0.36–0.41 for baselines) and quality (0.40 vs. 0.14–0.15).

**Why is ChatDev's executability so high relative to MetaGPT here?** Two factors: (a) This comparison uses ChatGPT-3.5 for both; MetaGPT was designed for and performs best with GPT-4. (b) ChatDev's CDH pattern and multi-turn debugging dialogue within each subtask may be more effective at catching and fixing execution errors than MetaGPT's structured document approach on simpler tasks. On more complex SoftwareDev tasks (MetaGPT's Table 1 comparison), MetaGPT's structured artifacts outperform ChatDev's dialogue — the right approach depends on task complexity.

### Pairwise Preferences (Table 2)

| Comparison | GPT-4 Judge Pref | Human Pref | Ties |
|------------|-----------------|------------|------|
| ChatDev vs. GPT-Engineer | 77.08% ChatDev | 90.16% ChatDev | — |
| ChatDev vs. MetaGPT | 57.08% ChatDev | 88.00% ChatDev | 5.42% / 4.08% |

Human evaluators strongly prefer ChatDev's outputs over both baselines. The GPT-4 judge also prefers ChatDev but with smaller margins — particularly against MetaGPT (57% vs. 88% human), suggesting the GPT-4 judge is less sensitive to differences in code quality than human evaluators.

### Cost and Runtime (Table 3)

| Framework | Time (s) | Tokens | Files | Lines |
|-----------|----------|--------|-------|-------|
| ChatDev | 148.21 | 22,949 | 4.39 | 144.3 |
| GPT-Engineer | 15.60 | 7,183 | — | — |
| MetaGPT | 154.00 | 29,279 | — | — |

ChatDev is ~9.5× slower than GPT-Engineer (single-agent baseline) but produces higher-quality output. It is marginally faster and uses ~22% fewer tokens than MetaGPT on comparable tasks. At ChatGPT-3.5 pricing (~$0.002/1K tokens at the time), a ChatDev run costs approximately $0.05 in API calls — remarkably cheap for end-to-end software generation.

## Variants and Ablations

**Truncated chains (Table 4).** Removing the testing phase (≤Coding): quality drops to 0.2512. Removing code completion (≤Design+Coding without completion): quality 0.3690. The full chain (Design → Coding → Completion → Review → Testing) achieves 0.3953. Each phase contributes, but testing contributes least to aggregate metrics because executability (0.88) is already high after coding — the testing phase primarily catches edge cases visible only in the review metrics.

**⧹CDH ablation:** Removing communicative dehallucination drops completeness from 0.56 → 0.47 and quality from 0.3953 → 0.3094 — a 22% relative quality reduction. CDH is the strongest single component after roles.

**⧹Roles ablation:** Removing role specialization (all agents use a generic "helpful assistant" persona) causes executability to collapse to 0.58 and quality to 0.2212. The "prefer GUI" and "write testable code" constraints that roles provide are essential for producing working software.

**Utterance analysis (Figure 3).** 57.20% of all agent utterances are natural-language (mostly in the design phase); the remaining are code. The design phase is dialogue-heavy; later phases concentrate on code generation and review. This validates the chat chain's allocation of dialogue budget — more conversation during design (when ambiguity is highest), less during coding (when precision matters most).

## Failure Modes and Limitations

**Runtime errors persist (Figure 5 analysis).** Despite 88% executability, the 12% of cases that fail are dominated by import/wiring errors: ModuleNotFoundError (45.76% of failures), NameError (15.25%), ImportError (15.25%). The agents can generate syntactically correct code that references nonexistent modules or undefined names. CDH helps (the Assistant asks "what dependencies should I use?"), but the Instructor may specify dependencies that don't exist or are misspelled.

**Shallow logic.** Section 6 notes that ChatDev excels at "shallow" applications — CRUD apps, simple games, utilities with clear specifications — but struggles with deep algorithmic logic, complex state management, and applications requiring non-trivial architecture. This is a fundamental LLM capability limitation, not a ChatDev-specific flaw.

**Not a full functional/safety/UX test.** The SRDD metrics measure executability (does it run?), completeness (are there placeholders?), and consistency (does the code match the requirements semantically?). They do not measure functional correctness (does it do the right thing?), security (are there vulnerabilities?), or UX quality (is it usable?). A program that runs and has no placeholders may still be buggy, insecure, or unusable.

**Token/time vs. single-agent.** ChatDev uses ~3.2× more tokens and ~9.5× more time than a single-agent baseline (GPT-Engineer). The quality improvement justifies the cost for many use cases, but for latency-sensitive or cost-sensitive deployments, the overhead must be weighed against the benefit.

**Single-language focus.** The paper uses Python exclusively. Adapting to other languages requires rewriting the inception prompts, CDH templates, and execution environment — nontrivial engineering per language.

## When to Use, When Not

**Use ChatDev when:**
- You need a reproducible, inspectable multi-agent dialogue log for small/medium Python utilities or prototypes.
- Decomposing a vague brief into design → code → test is more reliable than a single-shot repo synthesis.
- You can pay higher token and latency costs than a single agent in exchange for higher executability and completeness.
- You can provide instructor-grade system prompts and role cards — the roles are load-bearing.
- You want the dialogue log for debugging or audit purposes — ChatDev's chat chain produces a complete trace of every design decision and its rationale.

**Avoid when:**
- You need provable correctness, subtle security properties, or large-scale refactors.
- You need non-Python output without retooling the prompts, CDH, and execution environment.
- Tight latency/cost envelopes where ~23K+ tokens per app is uneconomical.
- The task is trivial enough that a single strong code-generation call suffices.
- You need deep algorithmic logic or complex state management — these exceed ChatGPT-3.5's capability ceiling.

## Implications for Harness Engineering

ChatDev defines the **dialogue-centric** end of the multi-agent SDLC spectrum:

| Dimension | ChatDev (dialogue) | MetaGPT (artifacts) |
|-----------|-------------------|---------------------|
| Inter-agent communication | Multi-turn dyadic chat | Typed document publication |
| Error correction | CDH (interrogate before generate) | Executable feedback (run tests, debug) |
| Memory | Short-term (full dialogue); Long-term (solutions only) | Shared message pool (all artifacts) |
| Best for | Ambiguous requirements, iterative refinement | Well-specified tasks, structured output |

Modern harnesses combine both: structured artifact handoffs for phase transitions (MetaGPT pattern), dialogue-based debugging and refinement within phases (ChatDev pattern). The hybrid pattern — MetaGPT-style staged artifacts + ChatDev-style CDH debug loops — captures the strengths of both approaches.

- **[02-subagent-delegation](02-subagent-delegation.md):** ChatDev's dyads are a specific delegation pattern — two agents per subtask. Modern harnesses generalize to N agents with more flexible topologies.
- **[91-metagpt-deep](91-metagpt-deep.md):** The artifact-centric peer. Read both to understand the design spectrum.
- **[98-diversity-collapse-mas](98-diversity-collapse-mas.md):** Dyadic chat can produce premature consensus — the Instructor and Assistant converge on a shared (potentially wrong) frame. The diversity collapse paper's NGT and subgroup mitigations apply.

## Connections to Other Work

- **GPT-Engineer:** Single-agent baseline. ChatDev outperforms it significantly, demonstrating the value of multi-agent structure.
- **MetaGPT:** Artifact-centric peer; directly compared in Tables 1–3.
- **CAMEL (Li et al., NeurIPS 2023):** Communicative "inception" prompting — cited as precedent for role-based agent initialization.
- **CodeGen / Codex-era models:** Programming-language subtask models cited as predecessors to LLM-based code generation.
- **AutoGPT:** General-purpose agent momentum cited in related work; ChatDev is a domain-specific alternative.

## Key Takeaways

1. **Chat chain** = explicit SDLC serialization + per-subtask instructor/assistant consensus loop. Solutions τ bridge phases.
2. **Inception prompts + roles are load-bearing.** Removing roles devastates executability (0.88 → 0.58) and quality (0.40 → 0.22).
3. **Communicative dehallucination** is a pattern-level fix (Assistant asks; Instructor specifies) that measurably raises completeness (+9 pp) and quality (+8.6 pp).
4. **Memory is staged:** full dialogue in-phase; cross-phase = solutions only to fit context and reduce noise.
5. **0.88 executability with ChatGPT-3.5** is the headline number — multi-agent structure enables strong results from a weak model, at ~$0.05 per project.
6. **ChatDev vs. MetaGPT** = dialogue-centric vs. artifact-centric — complementary design philosophies, not competitors.

## References

- Qian, C. et al. *ChatDev: Communicative Agents for Software Development.* ACL 2024. arXiv:2307.07924v5. <https://arxiv.org/abs/2307.07924>
- Code and data: <https://github.com/OpenBMB/ChatDev>
- Baselines: Osika, *GPT-Engineer*; Hong et al., *MetaGPT* (ICLR 2024).
- Communicative/inception precedent: Li et al., *CAMEL* (NeurIPS 2023).
