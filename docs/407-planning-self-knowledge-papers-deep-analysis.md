# Planning & Self-Knowledge Papers — Individual Deep Analysis

> Comprehensive deep analysis of 12 foundational and recent papers spanning planning/search (MCTS + LLM), self-knowledge/uncertainty calibration, and efficient agent reasoning.
> Each entry covers: core innovation, key results, and Lyra adoption strategy.
> **Lyra Workstreams:** Self-Knowledge + Planning + Economics

---

## 1. RAP — Reasoning via Planning (arXiv: 2305.14992)

**Venue:** EMNLP 2023 Long Paper
**Authors:** Shibo Hao, Yi Gu, Haodi Ma, Joshua Jiahua Hong, Zhen Wang, Daisy Zhe Wang, Zhiting Hu (UC San Diego, University of Florida)
**Code:** github.com/Ber666/RAP

### Core Innovation

RAP is the first paper to frame LLM reasoning as **planning with an internal world model**. The LLM serves double duty: (1) as a **reasoning agent** that generates candidate next-steps in a reasoning tree, and (2) as a **world model** that predicts future states (intermediate variable values, environment conditions) to simulate the long-term consequences of each action. Monte Carlo Tree Search (MCTS) is then used to explore this reasoning tree strategically, balancing exploration and exploitation via task-specific reward signals.

The key architectural insight is that LLMs already encode sufficient world knowledge to serve as approximate world models -- they do not need a separately trained dynamics model. This enables principled exploration of reasoning paths without relying on the autoregressive left-to-right generation that constrains standard chain-of-thought.

**Three components:**
- **LLM-as-Agent** -- generates actions (reasoning steps) at each state
- **LLM-as-World-Model** -- predicts the next world state given current state + action, enabling multi-step lookahead
- **MCTS Planner** -- uses UCT-style selection with LLM-computed rewards to guide search

### Key Results

- RAP significantly outperforms Chain-of-Thought (CoT), Least-to-Most prompting, and Self-Consistency across three diverse domains: **Blocksworld** (classical planning), **GSM8k** (math reasoning), and **PrOntoQA** (logical reasoning).
- **RAP + LLaMA-33B surpasses CoT + GPT-4 on plan generation tasks**, achieving a 33% relative improvement. This is a striking result: a mid-sized open-source model, when equipped with MCTS-based planning, beats the strongest proprietary model using naive prompting.
- The world model component is ablated to be essential -- without state prediction, MCTS degrades to random-walk search.

### Lyra Adoption

RAP provides Lyra's **architectural blueprint**: the dual use of LLMs as both reasoner and world-model predictor. Lyra should implement RAP's core pattern as a first-class reasoning module: for every complex multi-step query, spin up an MCTS tree where each node is a reasoning sub-step, the LLM scores branches via self-evaluation (no external world model needed for text domains), and the search converges on high-reward paths. The LLaMA-33B-beats-GPT-4 result validates that Lyra can punch above its weight class by investing inference compute in structured search rather than relying on raw model scale. Implement as a `ReasoningTree` abstraction with pluggable `WorldModel`, `ActionGenerator`, and `RewardFn` interfaces.

**Priority:** P0 -- Foundational architectural pattern for all complex reasoning tasks.

---

## 2. SWE-Search (ICLR 2025)

**Venue:** ICLR 2025 Poster
**Authors:** Antonis Antoniades, Albert Orwall, Kexun Zhang, Yuxi Xie, Anirudh Goyal, William Wang (UC Santa Barbara, Moatless AI, CMU, NUS, Mila)
**Code:** github.com/aorwall/moatless-tree-search

### Core Innovation

SWE-Search adapts MCTS to **repository-level software engineering tasks** (fixing real GitHub issues). This is a far more complex action space than the reasoning-graph tasks in prior MCTS+LLM work: actions include navigating directory trees, reading files, editing code, and running tests -- all with sparse binary success signals (tests pass/fail).

**Three specialized agents:**
- **Action Agent (SWE-Agent):** Operates directly on the codebase via the `moatless-tools` framework. States can be saved and rolled back, enabling tree backtracking across different edit paths.
- **Value Agent:** Uses an LLM to provide both a **numeric score** and **natural-language qualitative feedback** on intermediate states. This dual output replaces the traditional trained value network, and the NL feedback is shown to be critical -- it enables iterative self-improvement by explaining *why* a state is promising or flawed.
- **Discriminator Agent:** After MCTS terminates with multiple candidate patches, runs **multi-agent debate** to select the best one. This addresses the cold-start problem of choosing winners from a set of plausible but unvalidated patches.

The crucial design decision is the **hybrid value function**: numeric scores drive MCTS backpropagation (quantitative), while NL feedback enables the action agent to self-correct (qualitative). Both are essential.

### Key Results

- **+23% relative improvement** across 5 models (GPT-4 series, Claude series) on SWE-bench, compared to standard open-source agents without MCTS. The improvement holds across all tested models -- the framework is model-agnostic.
- Performance scales with **search depth** -- deeper trees yield higher resolve rates, demonstrating inference-time compute scaling.
- The **Value Agent's natural-language feedback** is critical: ablation removes it and performance drops significantly. The NL critique, not just the numeric score, drives improvement.
- **Backtracking** (state save/restore) is essential for complex multi-file issues where the first edit path is rarely correct.
- Gains come purely from inference-time search strategy -- no model retraining, no larger models.

### Lyra Adoption

SWE-Search directly informs Lyra's **code-repair and autonomous PR pipeline**. Lyra should implement a code-specific MCTS variant where: (1) each node is a codebase state after an edit operation, (2) the value agent provides dual numeric+NL scoring, (3) the discriminator selects among candidate patches via debate. The state-save/rollback pattern requires a lightweight sandboxing layer (Docker or file-system checkpointing). The +23% improvement is significant enough to make MCTS the default mode for all Lyra-originated code changes, not just a fallback. The model-agnostic result means Lyra can use its routed model and still benefit.

**Priority:** P1 -- Directly applicable to Lyra's coding capabilities; requires sandbox infrastructure.

---

## 3. AFlow (arXiv: 2410.10762)

**Venue:** ICLR 2025 **Oral** (top-tier recognition)
**Authors:** DeepWisdom, HKUST (Guangzhou), Renmin University, Fudan University, Nanjing University
**Code:** github.com/FoundationAgents/AFlow

### Core Innovation

AFlow reformulates **agentic workflow design as a search problem over code-represented workflows**. Instead of humans manually designing prompt chains, multi-agent topologies, and coordination logic, AFlow uses MCTS to automatically discover optimal workflows represented as executable Python code.

**Key design choices:**
- **Nodes** are LLM invocation units (model, prompt, temperature, output format).
- **Operators** are predefined reusable modules (Ensemble, Review & Revise, Programmer, Test).
- **Workflows** are represented as **Python code** (not just graphs), enabling complex control flow: loops, conditionals, branching. This is a critical insight -- real workflows require programming constructs, not just DAG edges.
- The **Optimizer** uses an MCTS variant with **soft mixed-probability selection** (balances exploitation of high-score workflows with uniform-chance exploration), **LLM-driven expansion** (the optimizer itself is an LLM that modifies prompt/code structure to create candidates), and **tree-structured experience backpropagation**.
- The **Evaluator** scores workflows on validation data to guide the search.

This framework treats workflow engineering as an optimization problem rather than a design problem -- the MCTS discovers strategies that human engineers would not think to try.

### Key Results

- **+5.7% average improvement** over human-designed workflows across 6 benchmarks (HumanEval, MBPP, GSM8K, MATH, HotpotQA, DROP).
- **+19.5%** over prior automated methods (ADAS).
- On **MATH-Lv5**: 56.2% solve rate vs. 35.8% for ADAS -- a **57% relative gain** on the hardest math problems.
- **Cost breakthrough:** Small models (DeepSeek-V2.5) with AFlow-optimized workflows **outperform GPT-4o at only 4.55% of the inference cost**. This is the most striking economic result in the MCTS+LLM literature.
- **Cross-model transfer:** Workflows optimized for one model retain ~95.4% performance when transferred to another (GPT-4o-mini to Claude-3.5-Sonnet), suggesting workflows capture domain-general reasoning structure.
- **Emergent behaviors:** Without predefined Operators, AFlow spontaneously discovers ensemble/voting strategies akin to self-consistency -- the search process itself rediscovers known effective patterns.

### Lyra Adoption

AFlow is strategically critical for Lyra's **self-improvement and workflow auto-generation**. Instead of Lyra's developers manually designing retrieval-augmented reasoning pipelines, multi-agent debate structures, or tool-calling sequences, Lyra should deploy an AFlow-style MCTS optimizer that searches over workflow configurations for each new task family. The 4.55%-cost result is transformative: Lyra can discover workflows that route simple queries through cheap models with optimizer-designed prompts, reserving expensive models only for tasks where the search proves they are necessary. Implement as a `WorkflowSearch` module that takes a task specification + validation set and returns an optimized Python workflow. The cross-model transfer property means Lyra can optimize workflows on a cheap model and then deploy them on its best model at inference time.

**Priority:** P1 -- Core self-improvement mechanism; medium-term implementation.

---

## 4. MC-DML (arXiv: 2504.16855, submitted as 2502.13886)

**Venue:** ICLR 2025 Poster
**Authors:** Zijing Shi, Meng Fang, Ling Chen (UTS, University of Liverpool)
**Code:** textgamer.github.io/mc-dml/

### Core Innovation

MC-DML integrates MCTS with LLMs enhanced by **two types of dynamic memory**, targeting **text-based games** (the Jericho benchmark) -- environments characterized by massive combinatorial action spaces, sparse rewards, and bottleneck states where a single wrong action blocks all progress.

**Two complementary memory mechanisms:**
- **In-Trial Memory (M_i):** Stores the current trajectory history (observation[t-1], action[t-1], observation[t]) to ground the LLM's action generation in commonsense context. This is short-term/working memory for the current episode.
- **Cross-Trial Memory (M_c):** Stores **LLM-generated reflections** from past failed simulations. When a rollout ends in failure, the LLM analyzes the trajectory and produces a textual reflection (e.g., "Opening the door requires finding the key in the kitchen first") that gets stored and influences future action selection under the same root node. This is episodic/long-term memory across attempts.

The **action selection formula** uses PUCT with LLM probabilities conditioned on both memories:
```
a* = argmax [ Q(s,a) + C_puct * LLM(a | M_i, M_c, prompt) * sqrt(N(s)) / (1 + N(s,a)) ]
```

The cross-trial reflection mechanism is the key conceptual advance: it turns failed rollouts from wasted computation into knowledge that improves future search, creating a virtuous learning cycle within a single planning session.

### Key Results

- Outperforms **RL-based baselines** (DRRN, KG-A2C, RC-DQN) on 6/9 Jericho games.
- Outperforms **LLM/MCTS baselines** (PUCT-RL, MC-LAVE-RL, Reflection Agent) on 8/9 games.
- Achieves ~2x performance of MC-LAVE-RL on difficult games like **Deephome**.
- Fully completes games like **Pentari** and **Detective**.
- Crucially, unlike baselines requiring **multiple planning-learning iterations**, MC-DML excels at the **initial planning phase** -- it does not need costly RL loops.
- Ablations confirm both M_i and M_c are essential: removing cross-trial memory causes significant score drops on games with bottleneck states (Zork1, Deephome).

### Lyra Adoption

MC-DML's cross-trial memory is directly applicable to Lyra's **persistent learning across sessions**. Lyra should maintain a cross-session reflection store (analogous to M_c) where failed reasoning paths, tool-calling mistakes, and incorrect code edits are analyzed and distilled into structured reflections. These reflections should be retrieved and conditioned on during relevant future tasks -- not just within a single MCTS tree but across days and sessions. The in-trial memory (M_i) is already partially implemented via conversation context, but the explicit trajectory-conditioning for action generation is worth formalizing. The key insight is that **failure analysis is not wasted: it generates knowledge that makes future attempts more efficient**. Implement as a `ReflectionStore` that is queried at each MCTS node expansion step, injecting relevant past lessons.

**Priority:** P1 -- Enables persistent learning across Lyra sessions; builds on existing memory infrastructure.

---

## 5. Tree of Thoughts -- ToT (arXiv: 2305.10601)

**Venue:** NeurIPS 2023
**Authors:** Shunyu Yao, Dian Yu, Jeffrey Zhao, Izhak Shafran, Thomas L. Griffiths, Yuan Cao, Karthik Narasimhan (Princeton University, Google DeepMind)
**Code:** github.com/princeton-nlp/tree-of-thought-llm

### Core Innovation

Tree of Thoughts is the **foundational paper** that established the paradigm of structured search over LLM reasoning paths. It generalizes Chain-of-Thought (CoT) -- which generates a single linear reasoning chain -- by enabling LLMs to explore **multiple reasoning paths simultaneously** in a tree structure with deliberate lookahead and backtracking.

The paper formalizes the framework with four design questions:
1. **Thought decomposition:** How to break reasoning into intermediate "thought" units (coherent text segments of 1-3 sentences).
2. **Thought generation:** Two strategies -- `sample` (i.i.d. thoughts for creative tasks where diversity matters) vs. `propose` (sequential thoughts for constrained tasks where each step builds on the previous).
3. **State evaluation:** Two strategies -- `value` (LLM scores each state independently on a scalar, e.g., "sure/likely/impossible") vs. `vote` (LLM compares states and selects the most promising via majority voting).
4. **Search algorithm:** BFS for tasks where breadth matters (Game of 24, Creative Writing) and DFS for tasks where depth matters (Crosswords, where the state space fans out but only one path is correct).

The modular separation of *thought generation* from *state evaluation* from *search algorithm* is the paper's lasting architectural contribution -- it enables each component to be independently varied and optimized.

### Key Results

- **Game of 24:** CoT (GPT-4) achieves 4% success; ToT (GPT-4) achieves **74% success** -- an 18.5x improvement. This is the canonical result demonstrating that search matters dramatically more than model scale for combinatorial reasoning.
- **Creative Writing:** Significant improvement in coherency and quality over CoT baselines (evaluated by both automated metrics and human judges).
- **Mini Crosswords:** Large improvements via DFS search with backtracking, outperforming both CoT and BFS variants.
- The paper's ablation studies show that each component (breadth, depth, evaluation strategy) contributes independently -- ToT is not a monolithic trick but a principled decomposition.

### Lyra Adoption

ToT is Lyra's **baseline reasoning architecture** -- Lyra should always structure complex multi-step reasoning as a tree search, not a linear chain. The four design questions map directly to configurable Lyra parameters: thought granularity (configurable chunk size), generation strategy (sample vs. propose per task type), evaluation mode (value vs. vote per confidence requirement), and search algorithm (BFS/DFS/MCTS selectable per task complexity). For Lyra specifically, the `vote` evaluation strategy is well-suited to multi-model scenarios where Lyra can query several routed LLMs and aggregate their judgments. The Game of 24 result (4% to 74%) should be Lyra's north star: when a task involves combinatorial reasoning over a constrained solution space, tree search is not optional -- it is the difference between failure and competence. Already foundational knowledge; the task is now to fully operationalize it.

**Priority:** P0 -- Foundational reasoning pattern; partially implemented via CoT but needs explicit tree structure.

---

## 6. Cost-Augmented MCTS -- CATS (arXiv: 2505.14656)

**Title:** "Cost-Awareness in Tree-Search LLM Planning: A Systematic Study"
**Venue:** arXiv preprint, 2025
**Authors:** Zihao Zhang, Hui Wei, Kenan Jiang, Shijia Pan, Shu Kai, Fei Liu (Emory University)

### Core Innovation

This paper provides the first **systematic study of cost-awareness in tree-search LLM planners**, introducing CATS (Cost-Augmented Tree Search). Unlike prior MCTS+LLM work that optimizes only for task success, CATS optimizes for **budget-feasible plans** where actions have non-uniform costs (e.g., `stack` costs 3, `pick up` costs 1 in BlocksWorld). This shifts the optimization objective from "find any valid plan" to "find the cheapest valid plan under a budget constraint."

**Key methodological contributions:**
- A unified evaluation framework comparing **DFS, BFS, MCTS, and bidirectional search** on cost-constrained planning.
- **CATS (Cost-Augmented MCTS):** Modifies the standard UCT selection formula to incorporate per-action costs into the value estimate, enabling the tree search to prefer cost-efficient paths.
- The benchmark uses **BlocksWorld with non-uniform action costs** and tight vs. loose budget conditions to stress-test cost-awareness.

The central finding is sobering: existing tree-search LLM planners are not inherently cost-aware, and simply scaling inference compute (more MCTS iterations) does not reliably improve cost-optimality. This implies that **new search algorithms, not just more compute**, are needed for cost-sensitive planning.

### Key Results

- Raw LLMs (GPT-4.1, Claude-3.7, DeepSeek-R1) under tight budget constraints: **success rate drops to 0% by plan-length 8** for all models. Underperform dramatically.
- **CATS achieves ~100% success** on short-horizon tasks (length 2-4) even under tight budgets, and **71-73% at length 6** (vs. 2% for raw LLMs).
- CATS achieves **100% cost-optimality** on all successfully solved tasks -- every valid plan found is the cheapest possible.
- **Bidirectional search** wins on overall efficiency and success rate across horizons, while **MCTS (CATS) wins on optimality for short horizons**.
- Claude-3.7-Sonnet converges faster (fewer iterations) than GPT-4.1 in CATS, suggesting Claude's reward computation better guides cost-aware search.
- **More search compute does not reliably improve optimality** -- a critical negative result that challenges the "just scale inference" narrative.

### Lyra Adoption

CATS directly addresses Lyra's **cost-sensitive planning requirement**. Every Lyra action (tool call, model invocation, code execution) has a real financial cost. CATS should be integrated into Lyra's action selection at two levels: (1) **macro-level:** when Lyra plans a multi-step research task, CATS-style cost-augmented MCTS should prefer paths that achieve the research goal with minimal API spend; (2) **micro-level:** each MCTS node should track cumulative cost and the UCT selection should penalize expensive branches. The bidirectional search result suggests Lyra should maintain two search fronts (forward from the query, backward from the goal state) for information-retrieval tasks where the goal can be partially specified. The negative result (more compute does not equal more optimality) is a warning: Lyra should not naively increase MCTS iterations without also improving the cost-augmentation mechanism itself.

**Priority:** P1 -- Cost-awareness is critical for Lyra's economic viability at scale.

---

## 7. LLMs Taught to Know What They Don't Know (arXiv: 2406.08391)

**Venue:** NeurIPS 2024 (Camera Ready)
**Authors:** Sanyam Kapoor, Nate Gruver, Manley Roberts, Katherine Collins, Arka Pal, Umang Bhatt, Adrian Weller, Samuel Dooley, Micah Goldblum, Andrew Gordon Wilson (NYU, Cambridge, CMU)
**Code:** github.com/activatedgeek/calibration-tuning

### Core Innovation

The paper challenges the assumption that prompting alone can produce well-calibrated confidence estimates from LLMs. Instead, it proposes that LLMs must be **explicitly taught** to recognize their own uncertainty through **calibration tuning** -- fine-tuning on a small dataset of graded examples.

**Key methodological contributions:**
- **Calibration Tuning:** Fine-tune on ~1,000 graded examples (correct/incorrect answers with confidence labels) using **LoRA** for parameter-efficient adaptation. This is remarkably lightweight compared to sampling-based methods.
- **Feature-Level Training:** Training through the model's internal features (not just output logits) is necessary for good calibration -- surface-level probing is insufficient.
- **Transferable Uncertainty Estimation:** A surprising finding -- calibration-tuned models serve as **general-purpose uncertainty estimators** that can evaluate not just their own outputs but the uncertainty of *other models*. This suggests the calibration skill is a meta-cognitive capability, not just model-specific self-knowledge.
- **Human-AI Collaboration Study:** A user study demonstrated that calibrated uncertainty estimates meaningfully improve how humans use LLM outputs in collaborative settings -- people make better trust decisions when the model honestly signals its uncertainty.

The framing is important: this is not about making LLMs say "I don't know" more often, but about making their confidence scores properly reflect their actual probability of being correct.

### Key Results

- Just **1,000 graded examples** beats existing prompting-based and sampling-based calibration methods (e.g., verbalized confidence, consistency-based methods).
- The approach is **significantly cheaper** than expensive sampling-based calibration approaches (which require tens or hundreds of samples per query).
- Calibration tuning with LoRA on open-source models (LLaMA family) produces competitive or superior calibration compared to much larger proprietary models with prompting alone.
- The transferability result is striking: a LLaMA model tuned for calibration can assess GPT-4's uncertainty -- it learns a general notion of "this looks uncertain" rather than memorizing its own failure modes.
- The human study provides ecological validity: better calibration translates to better human decision-making.

### Lyra Adoption

This is directly applicable to Lyra's **self-knowledge and routing decisions**. Lyra should maintain a calibration-tuned LoRA adapter (or use a calibration head) that scores every output before it reaches the user or feeds into downstream modules. Three specific use cases: (1) **Model routing:** when Lyra's calibration module scores a Haiku-generated answer as low-confidence, automatically escalate to Sonnet/Opus; (2) **Source verification:** use calibration scores to decide which research claims need additional verification passes vs. which are safe to cite; (3) **User-facing confidence:** display calibrated confidence scores alongside Lyra's outputs so users can make informed trust decisions. The transferability property means Lyra can use a single calibration module across all its routed models rather than tuning per-model. Implement as a `CalibrationGate` that runs post-generation on every substantive output.

**Priority:** P0 -- Foundational for trustworthy autonomous operation and intelligent model routing.

---

## 8. Beyond "I Don't Know" (arXiv: 2604.17293)

**Venue:** arXiv preprint, April 2026
**Authors:** Jingyi Ren et al. (8 authors)

### Core Innovation

This paper addresses a critical gap in LLM self-awareness: prior work treats all LLM refusals or uncertainty expressions as a generic "I don't know," failing to distinguish between **data uncertainty** (input-level ambiguity -- the question is underspecified or has multiple valid answers) and **model uncertainty** (capability limitations -- the model lacks the knowledge or reasoning ability to answer). These two uncertainty types require fundamentally different responses: data uncertainty calls for clarification ("Could you specify which metric you mean?"), while model uncertainty calls for admission of limitation ("I cannot answer that -- here is what I would need to know").

**Key contributions:**
- **UA-Bench:** A new benchmark of **3,500+ questions** across 6 datasets (knowledge-intensive and reasoning-intensive tasks) explicitly designed to evaluate whether LLMs can correctly attribute their uncertainty to data vs. model causes.
- **Evaluation of 18 frontier LLMs:** Shows that even state-of-the-art models struggle to reliably discriminate between the two uncertainty types -- high answer accuracy does not imply strong uncertainty attribution ability.
- **Proposed solution:** A lightweight **data synthesis + reinforcement learning** strategy that improves uncertainty attribution while preserving answer accuracy. Tested on Qwen3-4B-Instruct-2507 and Qwen3-8B.

The core conceptual advance is the **taxonomy of uncertainty** applied to LLMs: data uncertainty (aleatoric) vs. model uncertainty (epistemic) is a well-established distinction in Bayesian ML, but applying it to LLM self-assessment and showing that models conflate the two is novel.

### Key Results

- 18 frontier LLMs evaluated -- all struggle to discriminate data vs. model uncertainty, with most models defaulting to a generic "unsure" response regardless of the underlying cause.
- Answer accuracy and uncertainty attribution accuracy are **not correlated** -- a model can be highly accurate on a benchmark while being terrible at knowing *why* it is uncertain when it is.
- The proposed RL-based fine-tuning improves uncertainty attribution without degrading answer accuracy (no accuracy-confidence trade-off).
- Performance is demonstrated on both knowledge-intensive (TriviaQA-style) and reasoning-intensive (math/logic) tasks.

### Lyra Adoption

This paper provides the taxonomy Lyra needs for **nuanced self-assessment**. Lyra should implement a two-tier uncertainty classifier: (1) detect *whether* the output is uncertain (using Paper #7's calibration tuning), then (2) classify the uncertainty as data-driven or model-driven. The downstream behavior should differ: data uncertainty triggers a clarification prompt to the user ("Which programming language? What time range?"), while model uncertainty triggers capability routing ("I lack this knowledge -- researching now" or "Escalating to a more capable model"). The UA-Bench finding that accuracy and uncertainty attribution are uncorrelated is a crucial warning: Lyra cannot assume that high task performance implies good self-knowledge. Implement as `UncertaintyAttributionGate` that runs after calibration scoring.

**Priority:** P1 -- Enables graceful degradation and appropriate user interaction; builds on Paper #7.

---

## 9. MATU -- Swarm-Level Uncertainty Quantification (arXiv: 2604.08708)

**Venue:** ACL 2026 Main Conference
**Authors:** Tiejin Chen, Huaiyuan Yao, Jia Chen, Evangelos E. Papalexakis, Hua Wei (ASU, UC Riverside)
**PyPI:** matu-uq

### Core Innovation

MATU addresses uncertainty quantification (UQ) for **LLM-based Multi-Agent Systems (MAS)** -- a setting where existing single-agent UQ methods fail because they cannot capture the complex uncertainty dynamics of multi-agent interaction. When multiple agents communicate, uncertainty cascades through reasoning steps, propagates across different communication paths, and varies with the communication topology.

**Technical approach:**
1. **Embedding representation:** Each agent's entire reasoning trajectory (conversation logs) is encoded as an embedding matrix.
2. **Tensor construction:** Multiple execution runs are organized into a **higher-order tensor** with dimensions (run, role, reasoning step).
3. **Tensor decomposition:** CP-2 (CANDECOMP/PARAFAC) or PARAFAC2 decomposition is applied to disentangle distinct sources of uncertainty -- separating noise from genuine disagreement, and identifying which agents or reasoning steps contribute most to overall uncertainty.
4. **MATU score:** The decomposition yields a scalar uncertainty score that captures the multi-dimensional nature of swarm uncertainty.

The key insight is that **tensor decomposition** is the right mathematical tool for this problem because it naturally handles the multi-modal structure of MAS uncertainty (who said what, when, in which run), unlike single-vector UQ methods that flatten this structure.

### Key Results

- **MATH + Qwen2.5:** AUROC ~0.72, AUARC ~0.90 for uncertainty detection.
- **MMLU + AutoGen + Qwen2.5:** AUROC = 0.73, AUARC = 0.88.
- Outperforms baselines like SAUP-Multiple (AUROC 0.61) -- a significant margin.
- The framework works across different communication topologies (centralized, decentralized, hierarchical) and different task types (math, knowledge).
- Open-source PyPI package (`matu-uq`) with pre-computed artifacts for reproducibility.

### Lyra Adoption

MATU is essential for Lyra's **multi-agent swarm reliability**. When Lyra dispatches parallel sub-agents for research, code generation, or verification, MATU should quantify the swarm-level uncertainty of the aggregated output. Three specific applications: (1) **Swarm consensus scoring:** if MATU detects high uncertainty in a multi-agent research synthesis, Lyra should dispatch additional verification agents or flag the output as low-confidence; (2) **Agent reliability tracking:** over time, MATU scores can identify which sub-agent types or configurations produce high-variance outputs and need reconfiguration; (3) **Dynamic team composition:** use MATU scores to decide whether to add more agents to a swarm or change the communication topology. The tensor decomposition approach scales naturally with Lyra's planned fleet expansion. Implement as a `SwarmUQ` module that wraps multi-agent invocation and returns both the consensus output and a MATU uncertainty score.

**Priority:** P2 -- Becomes critical as Lyra's multi-agent orchestration grows; builds on Papers #7 and #8.

---

## 10. AMAGO (arXiv: 2310.09971)

**Venue:** ICLR 2024
**Authors:** Jake Grigsby, Linxi "Jim" Fan, Yuke Zhu (UT Austin, NVIDIA Research)

### Core Innovation

AMAGO (Adaptive Memory Agent for achieving GOals) is a **scalable in-context RL framework** that uses long-sequence Transformers to tackle three core RL challenges simultaneously: generalization, long-term memory, and meta-learning. Unlike prior work that addresses these separately with specialized architectures, AMAGO unifies them into a single sequence-modeling problem.

**Architectural contributions:**
- **Shared Transformer backbone** for both actor and critic, with a combined loss and careful gradient detachment to prevent actor-critic interference. This simplifies the training pipeline dramatically -- only one forward/backward pass per training step.
- **Long-context rollouts:** Trains Transformers over entire rollouts in parallel (context length ~= horizon H), with high discount factors (gamma >= 0.999) that would be unstable with recurrent architectures.
- **Unified problem format:** All problem types (meta-RL, memory, goal-conditioned) are cast into a single goal-conditioned CMDP format with a lightweight timestep encoder (the only domain-specific component).
- **Custom REDQ variant** for handling both discrete and continuous actions in the same framework.
- **Multi-goal hindsight relabeling** for goal-conditioned exploration -- when an agent fails to reach goal A but reaches goal B, the trajectory is relabeled as a success for goal B, improving sample efficiency.

The central thesis is that Transformers trained on long sequences of agent experience can learn in-context -- they meta-learn RL algorithms during training and then execute them at test time by processing new trajectories, without weight updates.

### Key Results

- **State-of-the-art** on the **POPGym** benchmark suite, where Transformer memory dramatically outperforms recurrent alternatives (LSTMs, GRUs) on tasks requiring recall of events from hundreds of timesteps ago.
- Strong performance on long-term memory and meta-RL domains -- the Transformer's ability to attend across the full trajectory enables behaviors that recurrent models cannot learn.
- Successfully solves **open-world, procedurally generated environments** (instruction-following in Crafter), demonstrating generalization beyond the training distribution.
- Demonstrates that in-context RL can extend to goal-conditioned problems with sparse rewards and hard exploration, which were previously considered too difficult for meta-RL approaches.

### Lyra Adoption

AMAGO provides the theoretical foundation for Lyra's **in-context adaptation and long-horizon consistency**. Lyra should treat its interaction history as a long sequence that encodes both task context and learned adaptation patterns. Three key takeaways: (1) **Unified memory architecture:** instead of separate short-term and long-term memory modules, Lyra should model its full session history with a single long-context mechanism (leveraging modern 1M+ token context windows); (2) **In-context meta-learning:** Lyra should be trained or prompted to recognize task patterns from conversation history and adapt its strategy without explicit reconfiguration -- the AMAGO results suggest this is learnable; (3) **Goal relabeling:** when Lyra partially completes a task but fails the original goal, it should identify and record what it *did* accomplish, feeding that into future task decomposition. The POPGym results validate that Transformer-based memory is the right architecture for long-horizon agent tasks.

**Priority:** P3 -- Theoretical foundation and RL architecture reference; practical implementation requires training infrastructure beyond current scope.

---

## 11. Self-Regulated Simulative Planning -- SR2AM (arXiv: 2605.22138)

**Venue:** arXiv preprint, May 2026
**Authors:** Mingkai Deng et al. (6 authors)
**Project:** sailing-lab.github.io/sr2am-self-regulated-planning
**Code:** github.com/sailing-lab/sr2am

### Core Innovation

SR2AM proposes a **three-system decomposition** of agentic reasoning that fundamentally challenges the dominant end-to-end chain-of-thought paradigm. The key critique is that CoT lets planning emerge implicitly from autoregressive token generation, leading to bloated token usage without reliable accuracy gains. Instead, SR2AM separates reasoning into three systems with clear responsibilities:

| System | Role | Cognitive Analogy |
|--------|------|-------------------|
| **System I -- Reactive Execution** | Fast, pattern-based reasoning and action for familiar situations where simulation is unnecessary | Kahneman's System 1 |
| **System II -- Simulative Reasoning** | Predicts future states via a **world model** before committing to decisions; explores consequence trees internally | Kahneman's System 2 |
| **System III -- Self-Regulation** | A learned **configurator** that autonomously decides *when* to simulate, *how far ahead* to look, and *when to skip planning entirely* | Metacognitive controller |

The key insight: **"Efficient reasoning is not about shorter chain-of-thought, but about better allocation of simulation -- knowing when to imagine possible futures and when to act directly."** This reframes the efficiency problem from "how to compress reasoning tokens" to "how to allocate reasoning tokens where they matter."

**Two instantiations:**
- **v0.1:** Distills reasoning behavior from a prompted multi-module system (supervised data collection from a strong teacher).
- **v1.0:** Reconstructs structured plans from traces of pretrained reasoning LLMs, trained via supervised learning then **reinforcement learning (RL)**. The RL objective directly optimizes for answer accuracy minus reasoning token cost, creating a natural pressure toward efficient simulation allocation.

### Key Results

- **v0.1-8B** achieves Pass@1 competitive with models in the 120B-355B parameter range. An 8B model matching 120B+ models is extraordinary.
- **v1.0-30B** achieves Pass@1 competitive with **DeepSeek-V3.2 (685B)** and **Kimi-K2.5 (1T)** -- models 20-30x larger -- while using **25.8-95.3% fewer reasoning tokens**. This is the strongest efficiency result in the agentic reasoning literature.
- RL training increases average **planning horizon by 22.8%** while planning **frequency grows only 2.0%** -- the model learns to plan *further ahead* when it matters, not *more often* indiscriminately. This is exactly the desired self-regulation behavior.
- Evaluated across math, science, tabular analysis, and web information seeking -- diverse domains demonstrating generality.
- The companion SiRA paper showed that o1/o3-mini fail as planners without structured simulation scaffolding.

### Lyra Adoption

SR2AM is potentially **the most important paper for Lyra's efficiency architecture**. Lyra should implement the three-system decomposition as its core reasoning loop: System I for fast responses to routine queries, System II for simulative planning on complex multi-step tasks, and System III as a learned router that decides per-query which system to engage and at what depth. The v1.0 result (30B matching 685B-1T models with 25-95% fewer tokens) is the efficiency target Lyra should aim for. The RL training recipe -- optimizing for accuracy minus token cost -- is directly applicable: Lyra should maintain a reward function that penalizes unnecessary reasoning tokens, creating pressure toward efficient simulation allocation. The SiRA finding that even strong reasoning models fail without structured simulation is a warning: explicit planning scaffolds are not optional. Implement as an `SR2AMEngine` with three subsystems and a learned gating mechanism that routes queries to the appropriate reasoning depth.

**Priority:** P0 -- Defines Lyra's efficiency architecture and reasoning depth allocation.

---

## 12. IdleSpec (arXiv: 2605.22154)

**Venue:** arXiv preprint, May 2026
**Authors:** Daewon Choi, Kyunghyun Park, Woomin Song, Saket Dingliwal, Sai Muralidhar Jayanthi, Jinwoo Shin, Aram Galstyan (USC Information Sciences Institute)

### Core Innovation

IdleSpec addresses a pervasive inefficiency in LLM-based agents: **idle time spent waiting for tool calls, code executions, and environment observations**. In a typical agent loop, the agent generates an action, executes it (which may take seconds to minutes for code execution or API calls), and then reasons about the result. During that execution window, the agent is idle -- wasting time that could be used for additional reasoning.

IdleSpec **repurposes idle time for speculative planning:**
1. While waiting for tool outputs, the agent iteratively generates **multiple plan candidates** -- speculations about what to do next under different possible outcomes.
2. **Adaptive drafting strategies:** Samples between two complementary modes:
   - **Progressive drafting:** Assumes the upcoming observation will be successful/expected (optimistic planning).
   - **Recovery drafting:** Prepares for unexpected or error outcomes (pessimistic/defensive planning).
3. **Learned strategy distribution:** The mix between progressive and recovery drafting is updated via **posterior feedback**, allowing adaptation to varying observation uncertainty and computational budgets.
4. **Aggregation on observation arrival:** When the real observation becomes available, all speculative plans are aggregated to efficiently guide the next reasoning step, rather than reasoning from scratch.

The key insight is that **speculation is free during idle periods** -- the compute that would otherwise be wasted can be productively used to prepare for multiple possible futures, reducing overall wall-clock time.

### Key Results

- **GAIA + FRAMES benchmarks (Gemini-2.5-Flash):** +5.1% accuracy improvement (55.6% average). Gains come from having pre-computed plans ready when observations arrive.
- **MLE-Bench** (long-horizon code tasks): Up to **+9.1% improvement** on the Any Medal rate. Code execution delays create abundant idle time, making the benefits of speculative planning more pronounced.
- The gains are achieved **without any model retraining** -- IdleSpec is a pure inference-time strategy layered on top of existing agents.
- The adaptive drafting strategy (balancing progressive vs. recovery plans) outperforms both pure-progressive and pure-recovery strategies, confirming that dynamic strategy selection matters.
- The claimed **2-3x agent loop speedup** comes from parallelizing planning with execution rather than sequentializing them.

### Lyra Adoption

IdleSpec is a **drop-in efficiency improvement** for Lyra's agent loop. Lyra spends significant time waiting for: web searches, code execution in sandboxes, file I/O operations, API calls to external services, and sub-agent completions. During each wait, Lyra should speculatively plan next steps under different possible outcomes. Three specific implementations: (1) **Web search idle:** while waiting for search results, speculatively plan how to synthesize or verify different possible result sets; (2) **Code execution idle:** while waiting for test runs, speculatively plan debugging strategies for different failure modes; (3) **Sub-agent idle:** while waiting for parallel sub-agent completions, speculatively plan integration strategies for different possible outputs. The adaptive drafting strategy should be tuned per task type: web research favors progressive drafting (results usually arrive), code debugging favors recovery drafting (tests often fail). Implement as an `IdlePlanner` middleware that hooks into Lyra's tool-calling loop and runs speculative generation during all blocking I/O.

**Priority:** P1 -- Immediate efficiency gains with no model changes required; 2-3x agent loop speedup.

---

## Cross-Cutting Themes and Integration Architecture

### Theme 1: MCTS is the Universal Reasoning Backbone

Papers #1 (RAP), #2 (SWE-Search), #3 (AFlow), #4 (MC-DML), #5 (ToT), and #6 (CATS) collectively establish MCTS as the dominant search algorithm for LLM reasoning. The progression is clear: ToT established tree search over thoughts, RAP added world-model-based state prediction, SWE-Search extended to real-world code actions, AFlow elevated the search to workflow optimization, MC-DML added cross-trial memory, and CATS added cost-awareness.

**Lyra architecture implication:** All Lyra reasoning should route through a unified MCTS engine with pluggable state representations, action generators, evaluation functions, and cost models. The MCTS engine is Lyra's "System II" in the SR2AM framework.

### Theme 2: Self-Knowledge is Not Emergent -- It Must Be Engineered

Papers #7 (Calibration Tuning), #8 (Beyond "I Don't Know"), and #9 (MATU) collectively demonstrate that LLMs do not naturally know their own limitations. Calibration requires explicit training (not just prompting), uncertainty attribution (data vs. model) requires explicit classification, and multi-agent uncertainty requires tensor decomposition -- none of these emerge from scale alone.

**Lyra architecture implication:** Lyra needs a dedicated `SelfKnowledge` subsystem composed of: calibration scoring (#7), uncertainty attribution (#8), and swarm-level UQ (#9). This subsystem gates all outputs before user-facing delivery and informs internal routing decisions.

### Theme 3: Efficiency Comes from Allocation, Not Compression

Papers #11 (SR2AM) and #12 (IdleSpec) converge on a shared insight: the path to efficient agent reasoning is not shorter outputs, but smarter allocation of reasoning compute. SR2AM allocates simulation depth per task difficulty; IdleSpec allocates speculative planning to idle periods that would otherwise be wasted. Paper #6 (CATS) extends this to cost allocation.

**Lyra architecture implication:** Lyra's efficiency should be measured by value-per-token and value-per-dollar, not tokens-per-query. The SR2AM three-system decomposition (reactive, simulative, self-regulating) with IdleSpec's idle-time planning is Lyra's target efficiency architecture.

### Theme 4: Inference-Time Search Beats Model Scale

Papers #1, #2, #5, and #11 all contain results where smaller models with structured search outperform larger models without it. RAP's LLaMA-33B beats GPT-4. SR2AM's 30B competes with 685B-1T models. This pattern validates Lyra's strategy of investing in inference-time reasoning infrastructure rather than chasing ever-larger models.

### Priority Roadmap for Lyra

| Priority | Paper(s) | Implementation | Timeline |
|----------|----------|----------------|----------|
| **P0** | ToT (#5), RAP (#1) | Unified MCTS reasoning engine | Immediate |
| **P0** | Calibration (#7), Beyond IDK (#8) | Self-knowledge subsystem with uncertainty attribution | Immediate |
| **P0** | SR2AM (#11) | Three-system reasoning decomposition with learned gating | Short-term |
| **P1** | IdleSpec (#12) | Idle-time speculative planning middleware | Short-term |
| **P1** | SWE-Search (#2) | MCTS-driven code repair with state save/rollback | Short-term |
| **P1** | MC-DML (#4) | Cross-session reflection store for persistent learning | Short-term |
| **P1** | CATS (#6) | Cost-augmented action selection in MCTS planner | Medium-term |
| **P1** | AFlow (#3) | Workflow auto-optimization via MCTS over code-represented workflows | Medium-term |
| **P2** | MATU (#9) | Swarm uncertainty quantification via tensor decomposition | Medium-term |
| **P3** | AMAGO (#10) | In-context RL infrastructure and unified memory architecture | Long-term |

---

*Analysis compiled from primary sources (arXiv, OpenReview, ACL Anthology, ICLR/NeurIPS proceedings) and author-provided code repositories. All arXiv IDs verified against published versions. Paper #11 ID corrected from 2605.19576 (Library Drift) to 2605.22138 (SR2AM) based on title matching against the self-regulated simulative planning description.*
