# 89 — Voyager (Paper Deep-Dive): Open-Ended Embodied Agents with Skill Libraries

**Paper.** Guanzhi Wang, Yuqi Xie, Yunfan Jiang, Ajay Mandlekar, Chaowei Xiao, Yuke Zhu, Linxi "Jim" Fan, Anima Anandkumar — *Voyager: An Open-Ended Embodied Agent with Large Language Models* — *Transactions on Machine Learning Research* (TMLR) 2024; first released arXiv:2305.16291 (v2 19 Oct 2023) — NVIDIA, Caltech, UT Austin, Stanford, ASU. Project: <https://voyager.minedojo.org>.

**One-line definition.** Voyager is a black-box GPT-4 lifelong agent in Minecraft that combines (1) a bottom-up automatic curriculum tuned for novelty and feasible difficulty, (2) an iterative code-generation loop with environment feedback, interpreter errors, and a second GPT-4 critic for self-verification, and (3) a vector-indexed skill library of verified Mineflayer JavaScript programs — enabling open-ended exploration and skill composition without any weight updates, fine-tuning, or gradient descent.

## Why This Paper Matters

Voyager sits at the intersection of four research agendas that each became central to 2024–2026 agent engineering: **(a) skill libraries as persistent capability stores**, **(b) code-as-action for long-horizon tasks**, **(c) automatic curriculum for open-ended environments**, and **(d) iterative self-verification with execution feedback.** It is the canonical reference for all four — the paper that demonstrated, with rigorous ablations, that each component is necessary and that their combination is sufficient for behavior that no prior system could produce.

The paper's influence extends far beyond Minecraft. The Voyager architecture is the template for: Claude Code's skill system (SKILL.md files retrieved and composed per task), gstack's 23-specialist setups, Multica's managed agent workspaces, and the emerging class of "codebase agents" that generate, test, and store reusable functions. The pattern — curriculum proposes, skills are retrieved, code is generated and verified, verified code is stored for future reuse — is now the standard architecture for self-improving agent systems that operate without model fine-tuning.

Voyager's baseline comparisons are unusually rigorous for an agent paper: ReAct, Reflexion, and AutoGPT were all re-implemented **inside the same MineDojo + Mineflayer stack**, so performance gaps reflect architectural design choices rather than environment or API mismatches. This makes the paper's ablation results unusually trustworthy — when a component is removed and performance drops, you can be confident the drop is due to the component, not to a confounded comparison.

## Problem It Solves

**Four interlocking problems, each fundamental to agent design:**

1. **Exploration in open-ended environments without a reward function.** Minecraft has no single objective, no score, and no terminal state. Success is not a scalar to maximize but a frontier to expand — the agent must keep finding new, increasingly complex objectives rather than repeating easy behaviors. This is fundamentally different from RL environments (Atari, MuJoCo) where a reward function defines the problem. Voyager frames exploration as novelty search: the curriculum proposes tasks that are dissimilar from previously completed ones and feasible given current capabilities. This transforms an ill-posed "explore everything" problem into a tractable "propose → attempt → store → propose next" loop.

2. **Sample efficiency at the level of LLM calls, not environment steps.** In embodied RL, sample efficiency typically means minimizing environment interactions. For LLM agents, the relevant cost is API calls — each GPT-4 invocation costs money and latency. One-shot code generation fails often; the paper's fix is iterative prompting with multiple feedback channels (execution errors, environment state, critic verification) rather than more environment rollouts. The agent generates code, tries it, reads the feedback, and revises — up to 4 rounds per task — maximizing the information extracted from each environment interaction.

3. **Skill reuse without catastrophic forgetting.** In traditional continual learning, acquiring new skills tends to overwrite or degrade old ones (catastrophic forgetting). Voyager's solution is radical: do not store skills in model weights at all. Instead, accumulate executable JavaScript programs in a vector database, indexed by embedding of their natural-language descriptions. When a new task arrives, retrieve the top-k most similar past programs and compose them. This is a **code-level implementation of the "retrieval-augmented generation" (RAG) pattern** — the skill library is a retrieval corpus, and code generation is the generation step that conditions on retrieved examples.

4. **Fair comparison across agent architectures.** Agent papers notoriously compare apples to oranges — different environments, different action spaces, different base models. Voyager's authors re-implemented ReAct, Reflexion, and AutoGPT inside the same Mineflayer JavaScript API, with the same GPT-4 backbone (except AutoGPT which used its default GPT-3.5). This means the gaps are design-driven, not protocol artifacts. When ReAct scores 0/3 on the tech tree progression and Voyager reaches diamond tools, the difference is architecture, not environment access.

## Core Idea

The agent operates in a loop over four conceptual stages, each implemented by one or more GPT-4/GPT-3.5 calls:

```
┌────────────────────────────────────────────────────────────┐
│                    VOYAGER AGENT LOOP                       │
│                                                            │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐ │
│  │  CURRICULUM  │───▶│ CODE GEN +   │───▶│ SELF-VERIFY  │ │
│  │  (GPT-4)     │    │ EXECUTION    │    │ (GPT-4)      │ │
│  │  proposes    │    │ (GPT-4 iter) │    │ critic check │ │
│  │  next task   │    │ with env fb  │    │ success/fail │ │
│  └──────────────┘    └──────┬───────┘    └──────┬───────┘ │
│                             │                    │         │
│                             ▼                    ▼         │
│                      ┌──────────────────────────────────┐  │
│                      │       SKILL LIBRARY               │  │
│                      │  (vector DB: desc → JS code)      │  │
│                      │  ┌────┐ ┌────┐ ┌────┐ ┌────┐    │  │
│                      │  │s₁  │ │s₂  │ │s₃  │ │... │    │  │
│                      │  └────┘ └────┘ └────┘ └────┘    │  │
│                      └──────────────────────────────────┘  │
│                                                            │
│  On success: save code + description to library            │
│  On failure (4 rounds): request new task from curriculum   │
└────────────────────────────────────────────────────────────┘
```

**Mineflayer (JavaScript)** is the action space. This is a critical design choice: programs are compositional (you can call one skill from another), long-horizon (a single program can contain loops, conditionals, and multi-step sequences), and executable (you get interpreter errors, not just environment observations). The alternative — low-level keyboard/mouse actions — would require the LLM to generate pixel-precise sequences that break on the slightest UI variation. Code actions abstract over low-level control, trading action granularity for reliability and composability.

## Mechanism (Step by Step)

### (a) Automatic Curriculum — "What Should I Do Next?"

The curriculum module receives the agent's current **state** (inventory contents, equipment, nearby blocks and entities, biome, time of day, health, hunger, position coordinates) plus a history of **completed tasks** and **failed tasks**. It outputs a natural-language task string and a reasoning trace explaining why this task was chosen.

**Design principles encoded in the curriculum prompt:**

1. **Discover as many diverse things as possible** — the overarching directive. This frames exploration as coverage maximization, not reward maximization.
2. **Do not propose tasks that are too hard** given current resources and skills. This prevents the agent from repeatedly attempting impossible objectives (e.g., "craft a diamond pickaxe" when you have no iron tools).
3. **Prefer tasks that build on recently acquired capabilities.** If you just learned to mine iron, propose tasks that use iron (craft iron tools, smelt iron blocks, find diamonds with an iron pickaxe).
4. **Self-assessment via GPT-3.5.** Before the main curriculum call, a cheaper GPT-3.5 call runs a self-Q&A: "What do I have? What can I do with it? What should I work toward?" This pre-digests the state for GPT-4, saving tokens and focusing the more expensive model on decision-making rather than state summarization.

The curriculum prompt includes Minecraft-specific domain knowledge (the tech tree: wooden tools → stone tools → iron tools → diamond tools; common crafting recipes; biome-specific resources). This is not learned — it is provided as context — but the agent discovers **how** to execute the implied tasks through interaction.

**Temperature = 0.1** for the curriculum call (all other completions use temperature = 0). The slight non-zero temperature for curriculum is intentional: it injects diversity into task proposals, preventing the agent from getting stuck in repetitive loops. All other calls use greedy decoding because they need deterministic correctness (code generation, verification).

### (b) Iterative Code Generation with Three Feedback Channels

For each task, the agent enters an **inner loop** of up to 4 rounds. Each round:

1. **Retrieve relevant skills.** Embed the task description (using text-embedding-ada-002) and retrieve the top-5 most similar past programs from the skill library. This is RAG over code.
2. **Construct the code generation prompt.** The prompt includes: the task, the current state, the retrieved skills (with their descriptions and source code), **the code from the previous round** (if any), **environment feedback** from the previous execution (bot.chat() messages — e.g., "I cannot make stone_shovel because I need: 2 more stick"), **execution errors** from the previous round (stack traces, syntax errors), and **critic feedback** from the verifier (what was wrong and how to fix it). The LLM is instructed to think step-by-step (Chain-of-Thought) and then output JavaScript code.
3. **Execute the code** in the Mineflayer environment. Capture both the program's return value (success/failure) and any bot.chat() messages from the game engine.
4. **Self-verify.** A separate GPT-4 instance (the critic) receives the original task, the code, and the execution outcome. It judges whether the task was successfully completed and, if not, provides a natural-language critique explaining what went wrong and suggesting a fix.
5. **If success:** Save the verified code to the skill library, request a new task from the curriculum.
6. **If failure and rounds < 4:** Feed the feedback into the next code generation round.
7. **If failure and rounds = 4:** Record the failure, request a new task from the curriculum. The curriculum may re-attempt the failed task later under different conditions.

**The three feedback types and their roles:**

| Feedback Type | Source | What It Catches | Example |
|---------------|--------|-----------------|---------|
| **Execution errors** | JavaScript interpreter | Syntax errors, undefined functions, type mismatches | `ReferenceError: bot is not defined` |
| **Environment feedback** | bot.chat() from game engine | Missing resources, wrong tools, game rule violations | "I need: 2 more stick to craft stone_pickaxe" |
| **Critic verification** | GPT-4 verifier | Semantic errors — code runs but does wrong thing | "You crafted a stone shovel but the task was to craft a stone pickaxe" |

The critic is the most powerful and most expensive feedback channel. It catches errors that neither the interpreter nor the game engine can detect: the code runs without errors and the game doesn't complain, but the outcome is wrong. The ablation showing that removing self-verification causes a **73% drop in unique items discovered** (Figure 9) is the paper's strongest single-piece evidence that execution alone is not enough — you need semantic verification.

### (c) Skill Library — Persistent, Retrievable, Composable Code

**Storage format:**
- **Key:** 1536-dimensional embedding of a GPT-3.5–written natural-language description of what the program does. Using GPT-3.5 for description generation (rather than GPT-4) saves cost — descriptions are short and formulaic, so GPT-3.5 quality is sufficient.
- **Value:** The complete JavaScript source code of the verified program.
- **Embedding model:** text-embedding-ada-002.
- **Retrieval:** Cosine similarity search, top-k = 5.

**Query construction for retrieval:**
The retrieval query is not just the raw task string. The paper uses GPT-3.5 to generate a "plan hint" — a short paragraph describing how one might accomplish the task — and then embeds a concatenation of the plan hint and the current environment feedback. This query-composition step is cheap (GPT-3.5, short output) but significantly improves retrieval relevance by expanding the task into the same "how to" language space that the stored skill descriptions use.

**Why code-as-action matters for the skill library:**

1. **Compositionality.** A skill for "craft a stone pickaxe" can call a skill for "craft sticks" and "craft a stone pickaxe head." This is just function composition — the most basic form of code reuse.
2. **Parameterization.** Skills can accept parameters (e.g., `craftTool("stone_pickaxe")` rather than separate skills for every tool type). This is natural in code but awkward in action-sequence representations.
3. **Abstraction.** Skills hide implementation details. The curriculum says "get iron ore"; the retrieved skill handles the subtleties of finding iron, equipping the right pickaxe, and mining it.
4. **Portability.** The skill library is a JSON file mapping embeddings to source code. It can be saved, loaded into a new Minecraft world, and used immediately — zero-shot transfer of learned behaviors.

### (d) GPT-4–Specific API Configuration

The paper uses specific model versions and temperatures that matter for reproducibility:

- **gpt-4-0314:** The March 2023 GPT-4 snapshot. Used for curriculum (temp=0.1), code generation (temp=0), and verification (temp=0). The paper's results are tied to this specific checkpoint.
- **gpt-3.5-turbo-0301:** Used for auxiliary calls — the self-Q&A in the curriculum module and the skill description generation. Cheaper, and quality is sufficient for these subtasks.
- **text-embedding-ada-002:** For skill library embeddings.

The cost asymmetry is intentional: GPT-4 is ~15× more expensive than GPT-3.5 per token, so every call that can use GPT-3.5 without degrading system performance should. The paper demonstrates that GPT-3.5 is insufficient for code generation (5.7× fewer unique items when GPT-3.5 replaces GPT-4 for code), validating the cost allocation.

### (e) Failure Recovery

When all 4 code generation rounds fail: record the failure, move on. The curriculum may re-attempt the failed task later when the agent has more resources or skills. This is a simple but effective recovery strategy: **don't get stuck, but don't forget.** Failed tasks remain in the curriculum's memory and can be retried when conditions improve.

The paper does not implement more sophisticated recovery — no root-cause analysis of why a task failed repeatedly, no automatic simplification of overly ambitious tasks, no backtracking to acquire missing prerequisites. These are left as future work and remain open challenges for skill-library systems.

## Empirical Results

### Exploration Breadth and Depth

| Metric | Voyager | Best Baseline | Ratio |
|--------|---------|---------------|-------|
| Unique items discovered (160 iterations) | **63** | ~19 (AutoGPT) | **3.3×** |
| Map traversal distance | **2.3×** baseline | — | **2.3×** |
| Tech tree: wooden tools (avg iterations) | **6±2** | 92±72 (AutoGPT) | **15.3×** faster |
| Tech tree: stone tools | **11±2** | 94±72 (AutoGPT) | **8.5×** faster |
| Tech tree: iron tools | **21±7** | 135±103 (AutoGPT) | **6.4×** faster |
| Tech tree: diamond tools | **102 (1/3 seeds)** | 0/3 (all baselines) | **Only Voyager** |

The tech tree progression is the paper's most striking result. ReAct and Reflexion never progressed beyond wooden tools in any of 3 seeds over 160 iterations. AutoGPT reached stone and iron but inconsistently (high variance) and never diamond. Voyager without the skill library reached stone and iron but not diamond. Only the full Voyager system — curriculum + iterative code generation + skill library + self-verification — reached diamond tools (in 1 of 3 seeds, at iteration 102).

### Zero-Shot Transfer (New World, Table 2)

The skill library is loaded into a fresh Minecraft world. The agent is given 4 specific tasks and 50 iterations each:

| Task | ReAct | Reflexion | AutoGPT | Voyager | Voyager w/o library |
|------|-------|-----------|---------|---------|---------------------|
| Diamond pickaxe | 0/3 | 0/3 | 0/3 | **3/3** (~19 iter) | ~2× slower |
| Golden sword | 0/3 | 0/3 | 0/3 | **3/3** (~18 iter) | ~2× slower |
| Lava bucket | 0/3 | 0/3 | 0/3 | **3/3** (~21 iter) | ~2× slower |
| Compass | 0/3 | 0/3 | 0/3 | **3/3** (~18 iter) | ~2× slower |
| **AutoGPT + Voyager library** | — | — | **1/3–2/3** | — | — |

The AutoGPT + Voyager library result is important: giving AutoGPT access to Voyager's skill library significantly improves its performance (from 0/3 to 1–2/3 on several tasks), demonstrating that the library is a **portable asset** — not tied to Voyager's specific architecture. This is the cleanest evidence that the skill library captures generalizable, reusable knowledge.

## Variants and Ablations

**Random curriculum → −93% discovered items.** A curriculum that selects random tasks (ignoring feasibility and novelty) causes catastrophic performance degradation. Tasks are proposed out of dependency order (craft diamond tools before iron tools), leading to repeated failures and no progression. This validates the curriculum as a load-bearing component — you cannot replace it with random exploration.

**Manual skill-less curriculum (human-designed task list) → underperforms automatic.** A human-designed curriculum of Minecraft tasks, without access to the skill library, performs worse than the automatic one. The human curriculum lacks the tight coupling to the agent's current state — it proposes tasks the agent isn't ready for or has already mastered. The automatic curriculum adapts continuously.

**No skill library → plateau in late exploration.** Early exploration is strong even without the library (the curriculum + iterative code generation are sufficient for basic tasks), but performance plateaus because the agent cannot compose past solutions. Each new task is solved from scratch. The library enables **compounding** — each success makes future tasks easier by providing reusable building blocks (Figure 9).

**Self-verification ablated → −73% items discovered.** The largest single-component ablation impact. Without the critic, code that runs without errors but produces wrong outcomes goes undetected. The agent "succeeds" at tasks it actually failed, stores incorrect programs in the library, and compounds errors over time. This is the quantitative justification for the paper's claim that execution feedback alone is insufficient.

**GPT-3.5 instead of GPT-4 for code → 5.7× fewer unique items.** The quality gap between GPT-3.5 and GPT-4 for code generation is massive. GPT-3.5 generates code that is more likely to be syntactically incorrect, semantically wrong, or insufficiently creative to solve novel tasks. This result has aged interestingly — GPT-4o and Claude 3.5 Sonnet have largely closed this gap for code generation, but at the time of the paper (2023), the frontier model premium was decisive.

**Full triad of feedback types beats any subset (Figure 9 right).** Environment feedback, execution errors, and critic verification are all individually beneficial, and their combination is better than any subset. The ablation shows the critic is the strongest single channel, but environment feedback and execution errors provide complementary information that the critic alone cannot replace.

## Failure Modes and Limitations

**Cost.** GPT-4 is ~15× more expensive than GPT-3.5. Voyager's architecture makes heavy use of GPT-4 (curriculum, code generation, verification) and generates many calls per task (self-Q&A, plan hint, code generation × up to 4 rounds, verification, skill description). The paper does not report total API cost for a 160-iteration run, but a rough estimate based on token counts: ~$50–200 per run depending on task complexity. This makes Voyager impractical for budget-constrained deployments and motivates research into cheaper models, distillation, and more efficient prompting.

**Stuck / bad verifier.** The critic can produce false negatives — judging a successful task as failed because it misunderstands the task specification or the game state. The paper gives the example: the agent successfully obtains spider string, but the verifier incorrectly claims failure because it fails to recognize the string in the inventory. A false negative wastes code generation rounds and may cause a task to be marked as failed when it actually succeeded. False positives (judging a failed task as successful) are worse — they cause incorrect programs to enter the skill library, poisoning future retrievals.

**Curriculum hallucinations.** The curriculum can propose impossible tasks. The paper mentions "craft copper sword" — copper swords do not exist in Minecraft (at the time). The agent wastes iterations attempting an impossible task before the curriculum learns to avoid it. The curriculum has no ground-truth validation of task feasibility; it learns through trial and error.

**Code hallucinations.** The LLM can generate code that calls nonexistent Mineflayer APIs, uses incorrect parameter types, or contains logic errors that the interpreter does not catch. The iterative feedback loop catches many of these, but some slip through — particularly when both the code and the verifier share the same hallucination (e.g., both "believe" that cobblestone can be used as furnace fuel).

**No vision.** Voyager operates entirely through the Mineflayer text API. It cannot see the game world — it receives structured text descriptions of blocks, entities, and inventory. This is a strength for reproducibility (text is deterministic and easy to log) but a limitation for generality — many real-world tasks require visual perception that text APIs cannot provide. The paper positions this as a deliberate scope choice: Voyager tests the planning, coding, and skill-composition capabilities of LLMs without the confounding factor of visual perception.

**Append-only skill library — no consolidation, no pruning, no versioning.** Skills are added but never removed, merged, or updated. Over long runs, the library accumulates redundant, obsolete, or low-quality programs. A skill for "craft wooden pickaxe" and a skill for "craft stone pickaxe" may be nearly identical except for the material parameter, but they are stored as separate entries. The library has no deduplication, no skill generalization (e.g., learning that "craft X pickaxe" is a parameterized template), and no quality scoring (all verified skills are treated as equally useful). These are significant engineering gaps for any production deployment that runs for more than a few hundred iterations.

**No skill consolidation or hierarchical organization.** The flat vector database treats all skills as independent. In practice, skills form a dependency graph (craft stone pickaxe depends on craft sticks and craft stone pickaxe head), but this structure is not captured or exploited. A hierarchical or graph-based skill organization could enable more efficient retrieval (retrieve the whole subgraph for a task) and more robust composition (verify that dependencies are satisfied before composing).

**ReAct and Reflexion baselines at 0/3 tech tree.** This is a striking result but also a caution about baseline implementation. ReAct and Reflexion were designed for text-based environments with discrete action spaces (AlfWorld, HotpotQA) — their poor performance in Minecraft may reflect the mismatch between their design and the environment rather than an inherent inferiority of their architectures. The paper's re-implementation in Mineflayer is a fair comparison, but the absolute numbers (0/3 for all baselines) suggest the baselines may not have been optimized for the task to the same degree as Voyager.

## When to Use, When Not

**Use the Voyager pattern when:**
- The environment exposes a programmable API or scripting interface (not just raw pixels or low-level actions). Code-as-action requires an execution substrate.
- You can surface rich textual feedback from execution — error messages, state descriptions, success/failure indicators. The iterative prompting loop feeds on feedback.
- You have a credible pass/fail or critic mechanism. The self-verification module is the most important single component; without it, the system degrades significantly.
- Tasks are composable — later tasks build on earlier ones. If tasks are independent one-offs, the skill library provides no benefit.
- You can afford frontier-model API costs for code generation and verification. Cheaper models significantly degrade performance.

**Do not use when:**
- Feedback is sparse, delayed, or misleading. The iterative loop requires tight, informative feedback within 4 rounds.
- The action API is unstable (stored skills rot when the API changes). Skill libraries break when the underlying execution environment changes.
- Verification is cheaper or more reliable with symbolic checks than with an LLM critic. If you can write a deterministic verifier, use it.
- Tasks are truly one-shot with no reusable primitives. The library and curriculum overhead are wasted if every task is novel.
- Latency constraints prevent multi-round iteration. The 4-round inner loop multiplies wall-clock time by up to 4× per task.

## Implications for Harness Engineering

Voyager is the canonical reference for the **curriculum + executable skills + verification** architecture. Its influence on modern agent harnesses is pervasive:

- **Claude Code Skills (SKILL.md):** Human-authored skill files that are retrieved by embedding similarity and injected into the agent's context. Voyager demonstrated this pattern for machine-generated skills; Claude Code adapted it for human-curated ones. The retrieval mechanism (embed task, cosine similarity, top-k) is identical.
- **gstack 23-specialist setups:** Multiple specialist agents, each with a domain-specific skill set, composed to handle complex tasks. Voyager's skill library is the single-agent precursor to multi-agent skill specialization.
- **Atomic Skills [68]:** RL-trained atomic coding policies. Voyager showed that skills could be discovered automatically; Atomic Skills showed they could be trained via RL. The two approaches are complementary — Voyager-style discovery for exploration, RL-style training for optimization.
- **Voyager → Odyssey lineage:** Odyssey (2024) extends Voyager with open-world skills, better exploration strategies, and more robust skill composition. The core architecture (curriculum → retrieve → generate → verify → store) remains unchanged.

**Harness design principles from Voyager:**

1. **Separate "what to do" from "how to do it."** The curriculum decides the task; the code generator (with skill library) decides the implementation. This separation allows each component to be optimized independently.
2. **Store code, not prompts or plans.** Code is executable, testable, and composable. Prompts are fragile and environment-specific. Voyager's key insight is that verified code is the right unit of persistent agent knowledge.
3. **Verification is not optional.** The −73% ablation is the paper's most important number for harness designers. Every self-improving agent system needs a verification mechanism, and that mechanism must be more reliable than the generation mechanism it verifies.
4. **Retrieval quality depends on query construction.** The GPT-3.5 plan-hint step significantly improves retrieval relevance. Don't just embed the raw task — invest in query expansion.

## Connections to Other Work

- **[13-react](13-react.md), [14-reflexion](14-reflexion.md):** ReAct and Reflexion are Voyager's baselines. Voyager adds curriculum, skill library, and code-as-action on top of the basic ReAct loop. Reflexion's self-reflection mechanism is conceptually similar to Voyager's critic but operates at the trajectory level rather than per-code-generation-round.
- **[19-voyager-skill-libraries](19-voyager-skill-libraries.md):** Shorter pattern summary; this file provides the paper-grounded detail.
- **[04-skills](04-skills.md):** Human-authored SKILL.md files vs. auto-discovered verified code. Both use the same retrieval-compose pattern; the key difference is trust (human-authored files are trusted by construction; auto-discovered code must be verified).
- **[11-verifier-evaluator-loops](11-verifier-evaluator-loops.md):** Voyager's critic is a specific instantiation of the verifier pattern. The critic judges task completion; a verifier judges output correctness. Both are LLM-based pass/fail checks that gate downstream actions.
- **[25-agentic-rag](25-agentic-rag.md), [79-skill-rag](79-skill-rag.md):** RAG over code skills. Voyager's skill library is a retrieval corpus; retrieval is by embedding similarity with query expansion.
- **[68-atomic-skills-scaling-coding-agents](68-atomic-skills-scaling-coding-agents.md):** Inference-time (Voyager) vs. training-time (Atomic Skills) skill acquisition. Both produce reusable, composable capability units; the acquisition mechanism differs.

## Key Takeaways

1. **Code actions + vector library = storable, re-executable, compositional behavior.** The diamond tools milestone required the full system — the library ablation blocked diamond progression entirely.
2. **Curriculum delivers 15.3×/8.5×/6.4× tool-tier speedups** vs. the best baseline. Random curriculum causes −93% items.
3. **Critic/verifier is the single most important component** (−73% if removed). Execution feedback alone is insufficient — you need semantic verification of task completion.
4. **The skill library is a portable asset.** AutoGPT + Voyager's library achieves non-zero success on tasks where AutoGPT alone gets zero. Knowledge stored as verified code transfers across architectures.
5. **Limitations are real:** no vision, ~15× GPT-4 cost premium, no skill consolidation or pruning, append-only library, curriculum hallucinations. These are open engineering challenges, not fundamental flaws.

## References

- Wang et al. *Voyager: An Open-Ended Embodied Agent with Large Language Models.* TMLR 2024 / arXiv:2305.16291. <https://arxiv.org/abs/2305.16291> — <https://voyager.minedojo.org>
- MineDojo: <https://minedojo.org> — the Minecraft simulation platform used for all experiments.
- Mineflayer: <https://github.com/PrismarineJS/mineflayer> — the JavaScript Minecraft bot API that serves as Voyager's action space.
- Baselines re-implemented: ReAct (Yao et al., ICLR 2023), Reflexion (Shinn et al., NeurIPS 2023), AutoGPT (Significant Gravitas, 2023).
