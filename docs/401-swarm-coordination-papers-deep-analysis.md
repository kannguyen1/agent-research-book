# Swarm Coordination Papers — Individual Deep Analysis

> **Analysis date:** 2026-06-01
> **Scope:** Seven recent swarm/coordination papers spanning topology generation, skill distillation, trait inference, tree-search RL, critic-free MARL, influence-guided self-training, and rogue-agent prevention.
> **Common theme:** All papers address the core challenge of making multi-agent systems (MAS) more efficient, reliable, and scalable through structured coordination mechanisms rather than ad-hoc agent interaction.

---

## Table of Contents

1. [GTD — Guided Topology Diffusion (2510.07799)](#1-gtd--guided-topology-diffusion-251007799)
2. [MAGEO — Multi-Agent Generative-Engine Optimization (2604.19516)](#2-mageo--multi-agent-generative-engine-optimization-260419516)
3. [ETI — Explicit Trait Inference (2604.19278)](#3-eti--explicit-trait-inference-260419278)
4. [MARS² — Multi-Agent Tree Search via RL (2604.14564)](#4-mars²--multi-agent-tree-search-via-rl-260414564)
5. [MHGPO — Heterogeneous-Group Policy Optimization (2506.02718)](#5-mhgpo--heterogeneous-group-policy-optimization-250602718)
6. [DITS — Data Influence-Oriented Tree Search (2502.00955)](#6-dits--data-influence-oriented-tree-search-250200955)
7. [Preventing Rogue Agents (2502.05986)](#7-preventing-rogue-agents-250205986)

---

## 1. GTD — Guided Topology Diffusion (2510.07799)

**Title:** *Dynamic Generation of Multi-LLM Agents Communication Topologies with Graph Diffusion Models*
**Authors:** Eric Hanchen Jiang, Guancheng Wan, Sophia Yin, Mengting Li, Yuchen Wu, Xiao Liang, Xinfeng Li, Yizhou Sun, Wei Wang, Kai-Wei Chang, Ying Nian Wu (UCLA et al.)
**Venue:** ACL 2026 Main Conference
**Link:** [arxiv.org/abs/2510.07799](https://arxiv.org/abs/2510.07799)

### Core Innovation

GTD introduces the first **conditional discrete graph diffusion model** for dynamically generating multi-agent communication topologies. The key insight is that the communication graph of a MAS is a design variable that should be optimized per-task, not a static artifact. GTD frames topology generation as an iterative graph construction process — starting from an empty graph and progressively adding edges — guided by task-specific reward signals via zeroth-order (gradient-free) optimization. This is the first paper to apply discrete diffusion models to MAS topology generation, and it operates without requiring access to agent model gradients.

### Architecture

GTD comprises four tightly coupled components:

1. **Conditional Discrete Graph Diffusion:** A discrete-state diffusion process over adjacency matrices. The forward process corrupts graph edges via categorical noise; the reverse process learns to denoise toward task-optimal topologies. Conditioning is on task embeddings derived from the input query and agent role descriptions.

2. **Context-Aware Graph Transformer Denoiser:** A graph transformer serves as the denoising network, processing the partially-noised topology alongside agent/role context. Unlike prior graph generative models, it explicitly models multi-agent communication semantics: edge existence, message direction, and bandwidth.

3. **Lightweight Proxy Model:** A small predictor network trained to estimate multidimensional communication metrics (utility, token cost, latency, robustness) from a candidate topology. This proxy enables rapid evaluation of candidate topologies without executing the full MAS on every proposal, reducing the cost of iterative topology search by orders of magnitude.

4. **Zeroth-Order Guided Sampling:** During inference (topology generation), the proxy model's reward signal is used to steer the reverse diffusion trajectory. Since the reward is non-differentiable with respect to the discrete graph, GTD employs zeroth-order optimization — perturbing the denoising trajectory and accepting/rejecting based on proxy reward — achieving real-time, gradient-free adaptation.

The pipeline operates as: Task Specification → Graph Diffusion (reverse process) → Proxy-Guided Trajectory Steering → Sparse Task-Adaptive Topology → MAS Execution.

### Key Results

- **Task-adaptive sparsity:** GTD generates topologies that are consistently sparser than fully-connected baselines, reducing token consumption by 30–60% while maintaining or improving task accuracy.
- **Multi-objective Pareto frontier:** The zeroth-order guidance successfully navigates trade-offs between accuracy, communication cost, and robustness — achieving Pareto-dominant configurations unreachable by static topologies (fully-connected, star, chain, random).
- **Generalization:** Topologies generated for one LLM backbone transfer reasonably to other backbones, suggesting the topology structure encodes task-relevant communication patterns above the specific agent implementation.
- **Ablations:** Removing proxy guidance degrades to near-random topology quality; removing the graph transformer denoiser (replacing with an MLP) causes a ~25% drop in topology quality.

### Lyra Adoption Plan

- **Phase 1 — Immediate (1–2 weeks):** Replace Lyra's current static agent communication patterns (fully-connected subagent fan-out) with GTD-generated sparse topologies per research query. Implement the proxy model for rapid topology evaluation.
- **Phase 2 — Medium-term (1 month):** Integrate zeroth-order guidance into Lyra's research loop. When Lyra decomposes a research question into sub-questions, use GTD to dynamically wire subagents to minimize redundant information exchange.
- **Phase 3 — Long-term (3 months):** Extend GTD conditioning to include Lyra's confidence calibration signals and source-credibility scores, so topology edges preferentially route high-confidence information through trusted verification paths.

### Caveats

- **Proxy model training overhead:** The proxy model requires upfront training on a corpus of (topology, reward) pairs generated by executing the MAS. This is amortized over many queries but represents a cold-start cost.
- **Discrete diffusion sampling latency:** While faster than executing the full MAS, the iterative denoising adds ~2–5 seconds of latency per topology generation. For real-time Lyra queries this may be noticeable.
- **Task embedding quality:** GTD's conditioning is only as good as the task embedding; for highly novel or out-of-distribution research queries, the generated topology may be suboptimal.
- **Single-backbone assumptions:** The paper evaluates on homogeneous agent backbones. Lyra uses heterogeneous models (Haiku, Sonnet, Opus) — extending GTD to mixed-capability agent pools is open research.

---

## 2. MAGEO — Multi-Agent Generative-Engine Optimization (2604.19516)

**Title:** *From Experience to Skill: Multi-Agent Generative Engine Optimization via Reusable Strategy Learning*
**Authors:** Beining Wu, Fuyou Mao, Jiong Lin, Cheng Yang, Jiaxuan Lu, Yifu Guo, Siyu Zhang, Yifan Wu, Ying Huang, Fu Li (Hangzhou Dianzi University, Central South University, Shanghai AI Lab, Sun Yat-sen University, Ramus, HKUST Guangzhou)
**Venue:** ACL 2026 Main Conference
**Link:** [arxiv.org/abs/2604.19516](https://arxiv.org/abs/2604.19516)
**Code:** [github.com/Wu-beining/MAGEO](https://github.com/Wu-beining/MAGEO)

### Core Innovation

MAGEO reframes Generative Engine Optimization (GEO — the problem of optimizing content to rank well in LLM-powered search engines) from per-instance heuristic tuning into a **strategy learning problem with reusable skills**. The central insight is that successful content optimization patterns are not instance-specific; they are learnable, transferable strategies that can be distilled from execution experience into a persistent skill memory and reused across queries and engines. This moves GEO from a "search-then-optimize" paradigm to a "learn-then-apply" paradigm. The experience-to-skill distillation loop is the key mechanism: validated edit patterns are abstracted, parameterized, and stored in a hierarchical Skill Bank.

### Architecture

MAGEO has a clean two-layer architecture:

**Execution Layer (4 specialized agents in a Generate-Evaluate-Select loop):**

- **Preference Agent:** Analyzes the query and target engine's known ranking biases to set optimization objectives.
- **Planner Agent:** Retrieves applicable skills from the Skill Bank and formulates an editing plan.
- **Editor Agent:** Executes the plan, modifying the target document according to retrieved skill patterns.
- **Evaluator Agent:** Assesses output quality using the Twin Branch protocol and DSV-CF metric; feedback flows back to the Planner for iterative refinement.

**Learning Layer (Skill Bank with hierarchical memory):**

- **Step-level Memory:** Stores atomic editing operations (e.g., "add structured data markup," "reorder sections by query relevance") with per-engine success rates.
- **Creator-level Memory:** Stores higher-level composition patterns (e.g., "for medical queries on Gemini, prioritize authority signals before factual density").
- Skills are updated via a distillation process: after each execution, successful editing trajectories are abstracted into parameterized skill templates, while unsuccessful patterns are deprecated.

**Twin Branch Evaluation Protocol:** A causal evaluation method that freezes the retrieval list (the set of documents the engine considers) across an A/B comparison of original vs. optimized content, enabling clean causal attribution of ranking changes to content edits.

**DSV-CF Metric:** A dual-axis metric balancing **surface visibility** (Word-Level Visibility, Direct Position Appearance, Content Presence, Source Identification) with **citation fidelity** (Attribution Accuracy, Factual Alignment, Knowledge Consistency, Authority Density) — ensuring optimization does not degrade trustworthiness.

### Key Results

- **Visibility Gains:** MAGEO achieves ~3.4x improvement in Word-Level Visibility over the best heuristic baselines on GPT-5.2 (4.52 vs. 1.33), with consistent gains on Gemini-3 Pro and Qwen-3 Max.
- **Human Validation:** DSV-CF achieves Spearman correlation of 0.81 with human evaluators, confirming the metric captures what humans value.
- **Ablations:** Removing preference modeling causes a ~19% performance drop; removing the Skill Bank causes a ~13% drop.
- **Over-optimization fatigue:** Performance peaks at ~5 refinement iterations, after which aggressive optimization begins to harm citation fidelity. MAGEO's dynamic early stopping prevents this degradation.
- **Cross-engine transfer:** Skills learned on one engine (e.g., GPT-5.2) transfer with ~60–70% retained efficacy to other engines, demonstrating genuine strategy generalization.

### Lyra Adoption Plan

- **Phase 1 — Immediate (1–2 weeks):** Adopt the Skill Bank concept for Lyra's research pipeline. Distill successful search strategies (query formulations, source prioritization patterns) into reusable skill templates rather than re-discovering them per research topic.
- **Phase 2 — Medium-term (1 month):** Implement a Twin Branch-like causal evaluation for Lyra's multi-source verification: when Lyra synthesizes findings from multiple sources, isolate the contribution of each source to the final conclusion for attribution accuracy.
- **Phase 3 — Long-term (3 months):** Build Lyra's own DSV-CF analog — a metric that balances research comprehensiveness (visibility) with factual accuracy (citation fidelity). Use this for online self-evaluation of research output quality.

### Caveats

- **GEO-specific assumptions:** MAGEO targets LLM-powered search engine ranking; direct transfer to Lyra's general research tasks requires abstraction of the "search ranking" framing to "research quality" framing.
- **Skill Bank staleness:** Engine behaviors and ranking algorithms evolve. The Skill Bank requires continuous updating. For Lyra, this maps to the evolving nature of information sources — skills must be periodically re-validated.
- **Hierarchical memory complexity:** The two-level memory introduces hyperparameters (skill granularity, pruning thresholds) that need tuning per domain.
- **Over-optimization detection:** MAGEO's early stopping relies on detecting when citation fidelity begins to drop. Lyra would need its own "trustworthiness degradation" signal to detect when optimization harms accuracy.

---

## 3. ETI — Explicit Trait Inference (2604.19278)

**Title:** *Explicit Trait Inference for Multi-Agent Coordination*
**Authors:** Suhaib Abdurahman, Etsuko Ishii, Katerina Margatina, Divya Bhargavi, Monica Sunkara, Yi Zhang
**Venue:** ACL 2026 Main Conference
**Link:** [arxiv.org/abs/2604.19278](https://arxiv.org/abs/2604.19278)

### Core Innovation

ETI provides the first systematic evidence that LLM agents can **(1) reliably infer partner agents' latent traits from interaction histories** and **(2) leverage that structured awareness to significantly improve coordination outcomes.** The paper is grounded in established psychological dimensions — **warmth** (trustworthiness, cooperativeness) and **competence** (skill, reliability) — drawn from social cognition research. Agents maintain explicit trait profiles of their partners and use these profiles to predict partner actions, guiding their own decisions. The innovation is making trait inference *explicit and structured* rather than implicit in the prompt — enabling systematic tracking and updating of beliefs about collaborators.

### Architecture

ETI's architecture has three stages per interaction round:

1. **Trait Inference Module:** Given the full interaction history (past actions, messages, outcomes), an LLM-based inference module estimates each partner's warmth and competence scores. The inference uses structured prompts that ask the agent to explicitly rate partners on standardized scales with justifications grounded in observed behavior.

2. **Action Prediction Module:** Using the inferred trait profiles, the agent predicts each partner's likely action for the current round. The prediction is a weighted combination of trait-driven expectations (e.g., "high-warmth agents are more likely to cooperate") and history-driven pattern matching ("this agent cooperated in the last 3 rounds").

3. **Decision Module:** The agent selects its own action to maximize expected payoff given predicted partner actions. This is a straightforward utility-maximization step informed by the structured social understanding from stages 1–2.

The key architectural insight is that **trait inference and action prediction are decoupled** — the trait profile is a stable, reusable representation that persists across rounds, while action prediction is round-specific. This decoupling enables efficient belief updating (only update traits when new evidence warrants) and makes the trait profiles interpretable and auditable.

### Key Results

- **Payoff loss reduction (Economic Games):** ETI reduces payoff loss by **45–77%** compared to a Chain-of-Thought baseline across Iterated Prisoner's Dilemma, Public Goods Game, and Ultimatum Game variants. This is the headline result — near-optimal coordination in controlled game-theoretic settings.
- **MultiAgentBench performance:** On realistic, complex multi-agent scenarios, ETI improves task performance by **3–29%** depending on scenario complexity and base model capability. Gains are larger in scenarios requiring nuanced trust calibration.
- **Trait inference accuracy:** LLM-inferred warmth and competence scores show significant correlation with ground-truth agent behavior patterns, validating that the inference is not hallucinated.
- **Ablation on trait dimensions:** Using only warmth or only competence degrades performance; both dimensions contribute complementary information. Warmth is more predictive for cooperation decisions; competence is more predictive for task-delegation decisions.

### Lyra Adoption Plan

- **Phase 1 — Immediate (1–2 weeks):** Implement explicit trait tracking for Lyra's subagent pool. Each subagent invocation produces a structured "reliability profile" (competence = answer quality, warmth = adherence to instructions) that Lyra's orchestrator uses for future task assignment.
- **Phase 2 — Medium-term (1 month):** Extend trait inference to external entities Lyra interacts with — source domains (which websites are consistently reliable?), API endpoints (which tools return accurate results?). Build a persistent "entity reputation store."
- **Phase 3 — Long-term (3 months):** Use trait profiles for dynamic role assignment in Lyra's research pipeline: high-competence agents handle fact verification, high-warmth agents handle synthesis and narrative construction. Agents with declining traits are flagged for retraining or replacement.

### Caveats

- **Trait inference overhead:** Explicit trait inference adds an LLM call per partner per round. For Lyra's typical fan-out patterns (5–10 subagents), this could add 5–10 extra inference calls per coordination round.
- **Stereotyping risk:** Trait inference can lead to self-fulfilling prophecies — if an agent is initially misclassified as low-competence, it may receive worse tasks and never have a chance to prove otherwise. Requires explicit exploration mechanisms.
- **Psychological dimension fit:** The warmth/competence framework is validated for human social cognition. Whether these dimensions capture all relevant agent properties in Lyra's research context (e.g., creativity, thoroughness, speed) is unverified.
- **Cold-start problem:** New agents or sources have no trait history. ETI's paper does not deeply address cold-start trait initialization; Lyra would need a default prior and rapid trait updating strategy.

---

## 4. MARS² — Multi-Agent Tree Search via RL (2604.14564)

**Title:** *MARS²: Scaling Multi-Agent Tree Search via Reinforcement Learning for Code Generation*
**Authors:** Pengfei Li, Shijie Wang, Fangyuan Li, Yikun Fu, Kaifeng Liu, Kaiyan Zhang, Dazhi Zhang, Yuqiang Li, Biqing Qi, Bowen Zhou (Shanghai AI Lab, Shanghai Innovation Institute, Harbin Institute of Technology, Tsinghua University)
**Venue:** ACL 2026 Main Conference
**Link:** [arxiv.org/abs/2604.14564](https://arxiv.org/abs/2604.14564)
**Code:** [github.com/TsinghuaC3I/MARTI](https://github.com/TsinghuaC3I/MARTI)

### Core Innovation

MARS² unifies two previously separate paradigms — **multi-agent collaboration** and **structured tree search** — into a single reinforcement learning framework where a shared search tree serves as a **learnable multi-agent environment**. The key insight is that a search tree is not just a reasoning scaffold; it is a shared workspace where multiple heterogeneous agents can collaboratively explore, expand, and refine solution paths. By treating tree nodes as states and agent actions as tree-expansion operations (generate, critique, refine, merge), MARS² enables RL optimization over the joint collaborative search process rather than over individual agent policies in isolation.

### Architecture

MARS² has three architectural layers:

1. **Shared Search Tree Environment:** A tree-structured state space where each node represents a partial solution (code snippet, reasoning step). Nodes contain the current solution state, the agent that produced it, and metadata (confidence, test results). Edges represent transformation operations (expand, refine, merge branches). This is a *learnable* environment — the structure and reward dynamics of the tree are shaped by agent behavior and can be optimized.

2. **Heterogeneous Agent Pool:** Multiple independently-optimized agents with distinct roles (Generator, Critic, Refiner, Merger) operate within the shared tree. Each agent has its own policy network, optimized via RL with rewards coming from downstream task success (code passes tests, reasoning reaches correct answer). Agents are heterogeneous in both function and optimization — they can use different base models, different reward functions, and different update schedules.

3. **Path-Level Group Advantage with Tree-Consistent Reward Shaping:** The core RL formulation. Instead of assigning credit to individual agent actions (which suffers from sparse rewards and temporal credit assignment challenges), MARS² computes advantage at the *path level* — the contribution of an entire trajectory through the search tree to final solution quality. Tree-consistent reward shaping ensures that rewards propagate backward through the tree in a way that respects the tree topology (shared ancestors get partial credit, dead-end branches are penalized).

The training loop: (1) Agents collaboratively expand the search tree, (2) terminal nodes are evaluated (code execution, answer verification), (3) path-level advantages are computed, (4) each agent's policy is updated independently using its own advantage estimates, (5) the tree structure itself is pruned/restructured based on accumulated reward statistics.

### Key Results

- **Consistent gains across model combinations:** MARS² consistently outperforms both single-agent tree search (breadth-first, MCTS variants) and multi-agent dialogue-based approaches across code generation benchmarks (HumanEval, MBPP, APPS).
- **Scaling behavior:** Performance improves monotonically with more agents and deeper search trees, without the diminishing-returns pattern seen in single-policy search — the heterogeneity of the agent pool prevents exploration collapse.
- **Credit assignment:** Path-level group advantage significantly outperforms both individual-level advantage (standard policy gradient) and joint-action advantage (MAPPO-style) for multi-agent tree search.
- **Ablations:** Removing tree-consistent reward shaping causes credit misattribution and a ~12% performance drop. Using homogeneous agents (same base model, same role) reduces gains by ~18%.

### Lyra Adoption Plan

- **Phase 1 — Immediate (1–2 weeks):** Structure Lyra's research decomposition as an explicit search tree. Each sub-question spawns a tree node; subagent responses are node expansions; synthesis operations are merge nodes. Track the provenance of every conclusion through the tree.
- **Phase 2 — Medium-term (1 month):** Implement path-level credit assignment for Lyra's verification loop. When a final research output is correct/incorrect, propagate credit backward through the tree to identify which subagents and which reasoning paths contributed positively or negatively.
- **Phase 3 — Long-term (3 months):** Apply RL optimization to Lyra's agent policies using the search tree as the training environment. Agents that consistently generate high-value tree expansions are reinforced; agents that generate dead-end branches are retrained or reweighted.

### Caveats

- **Code-generation specificity:** MARS² is evaluated on code generation where "correctness" is objectively verifiable (unit tests). Lyra's research tasks have softer, multi-dimensional quality criteria — extending tree-consistent reward shaping to subjective rewards is non-trivial.
- **Tree state explosion:** The shared search tree can grow combinatorially. MARS² relies on pruning heuristics that may not transfer to Lyra's longer-horizon research tasks.
- **Training infrastructure:** Joint RL training of multiple heterogeneous agents requires significant compute and orchestration infrastructure. Lyra would need a dedicated training loop separate from its inference pipeline.
- **Convergence guarantees:** The paper does not provide theoretical convergence guarantees for the multi-agent RL process. In practice, training can be unstable with certain agent pool compositions.

---

## 5. MHGPO — Heterogeneous-Group Policy Optimization (2506.02718)

**Title:** *End-to-End Optimization of LLM-Driven Multi-Agent Search Systems via Heterogeneous-Group-Based Reinforcement Learning*
**Authors:** Guanzhong Chen, Shaoxiong Yang, Chao Li, Wei Liu, Jian Luan, Zenglin Xu
**Venue:** ACL 2026 Main Conference
**Link:** [arxiv.org/abs/2506.02718](https://arxiv.org/abs/2506.02718)

### Core Innovation

MHGPO eliminates the **critic network** — the central bottleneck in standard multi-agent RL (MAPPO) — by estimating **relative advantage across heterogeneous groups of rollouts** rather than evaluating joint actions through a learned value function. The core insight is that in LLM-based multi-agent search systems (MASS), what matters is not "how good was each agent's individual action?" but "did this group's collaborative trajectory outperform alternative group trajectories?" By shifting evaluation from local (per-agent) to global (per-group), MHGPO achieves critic-free optimization that is both more stable and more computationally efficient than MAPPO.

### Architecture

MHGPO consists of three components:

1. **Group Rollout Sampling:** For each training episode, multiple *groups* of agents execute the same task independently, producing distinct rollout trajectories. Groups are heterogeneous — they can vary in agent composition, communication patterns, or role assignments. Each group produces a terminal reward (task success/failure, answer quality score).

2. **Heterogeneous Group Advantage Estimation:** Instead of training a critic to predict expected returns from joint states, MHGPO computes advantage by comparing a group's reward against the *average reward across all groups* for the same task. Formally: Advantage(Group_i) = Reward(Group_i) - mean(Reward_all_groups). This is a Monte Carlo estimate that requires no learned value function — it leverages the natural diversity of group rollouts as a baseline.

3. **Three Sampling Strategies:**
   - **Uniform Sampling:** All groups use the same agent composition; advantage comes from trajectory-level variance.
   - **Stratified Sampling:** Groups are deliberately composed with different agent configurations to maximize the diversity of the advantage baseline.
   - **Adaptive Sampling:** Group compositions are adjusted online based on which configurations are currently underperforming, focusing optimization effort where it is most needed.

The policy update is a standard clipped PPO objective applied per-agent, but using the group-level advantage as the signal rather than individual TD errors or GAE estimates.

### Key Results

- **Training Stability:** MHGPO converges without the oscillation and divergence patterns common in MAPPO training for MAS. No warm-up phase is required — training is stable from initialization.
- **Computational Efficiency:** Eliminating the critic network reduces per-update computation by ~30–40% and eliminates the memory overhead of storing critic parameters (significant for large LLM backbones).
- **Task Performance:** MHGPO consistently matches or exceeds MAPPO on multi-agent search tasks (HotpotQA, MuSiQue, Bamboogle) while using less compute.
- **Sampling Strategy Comparison:** Adaptive sampling provides the best performance-efficiency trade-off, achieving near-optimal performance with ~25% fewer training episodes than uniform sampling.

### Lyra Adoption Plan

- **Phase 1 — Immediate (1–2 weeks):** Replace Lyra's current single-trajectory subagent evaluation with group-based comparison. For each research sub-question, run 2–3 parallel agent groups with different configurations and select the best output based on downstream synthesis quality.
- **Phase 2 — Medium-term (1 month):** Implement MHGPO-style advantage estimation for Lyra's orchestrator policy optimization. When Lyra chooses between candidate orchestration strategies, use the relative performance of different strategy groups as the training signal without training a separate value estimator.
- **Phase 3 — Long-term (3 months):** Integrate adaptive group sampling into Lyra's self-improvement loop. Automatically detect which agent configurations are underperforming and allocate more exploration budget to improving them.

### Caveats

- **Group diversity requirement:** MHGPO's advantage estimation quality depends on the diversity of group rollouts. If all groups produce similar trajectories (low diversity), the advantage estimates become noisy and uninformative. Lyra would need deliberate mechanisms to maintain group diversity.
- **Terminal reward only:** MHGPO uses only terminal (end-of-episode) rewards. For Lyra's longer-horizon research tasks, intermediate signals (partial answer quality, source credibility) may be valuable but are not incorporated.
- **Sampling overhead:** Running multiple groups per task multiplies inference cost. The paper's 2–3x sampling overhead may be acceptable for training but burdensome for Lyra's production inference.
- **No theoretical regret bounds:** The paper is empirical; theoretical guarantees on the quality of group-based advantage estimation compared to learned critics are absent.

---

## 6. DITS — Data Influence-Oriented Tree Search (2502.00955)

**Title:** *Efficient Multi-Agent System Training with Data Influence-Oriented Tree Search*
**Authors:** Wentao Shi, Zichun Yu, Fuli Feng, Xiangnan He, Chenyan Xiong (USTC, CMU)
**Venue:** Published February 2025
**Link:** [arxiv.org/abs/2502.00955](https://arxiv.org/abs/2502.00955)

### Core Innovation

DITS replaces the traditional **Q-value** criterion in Monte Carlo Tree Search (MCTS)-based data synthesis with **influence scores** — estimates of how much a candidate training example would improve the model if added to the training set. The key insight is that Q-values (which estimate the expected return from a state-action pair) answer "how good is this trajectory?" while influence scores answer "how much would the model learn from this trajectory?" These are fundamentally different questions, and optimizing for the latter produces training data that is more effective per synthesis token. This is especially important for self-training MAS where the goal is to generate high-quality preference pairs for iterative improvement.

### Architecture

DITS integrates influence estimation into the MCTS pipeline at two points:

1. **Influence-Guided Tree Expansion:** During MCTS, when the tree is expanded by generating new agent interaction trajectories, each candidate trajectory is scored not by its Q-value (expected task success) but by its estimated **influence** on model parameters. Influence is estimated via a lightweight approximation that avoids gradient computation — DITS uses inference-time statistics (prediction confidence shifts, output distribution changes) to approximate how much the model would change if trained on this example. This makes influence estimation tractable for non-differentiable metrics and large models.

2. **Influence-Weighted Data Selection:** After tree search completes, the synthesizer produces a set of candidate preference pairs (preferred vs. dispreferred agent behaviors). DITS selects the subset that maximizes aggregate influence, subject to a synthesis budget. This is a knapsack-style selection problem: choose the examples with highest influence-per-token ratio.

The influence score itself is computed as: Influence(x) = Change in validation loss if example x were included in training, estimated via a first-order approximation using the gradient of the loss with respect to the training example, computed efficiently through inference-time heuristics.

### Key Results

- **Single-round improvement:** DITS achieves +2.1% absolute improvement over Q-value-based selection in single-round self-training iterations across 8 datasets.
- **Multi-round improvement:** In multi-round self-training (where each round's model is trained on the previous round's synthesized data), DITS achieves +2.5% improvement.
- **Data efficiency:** Within the same synthesis budget (fixed number of generated training examples), DITS-selected examples produce more model improvement per token than Q-value-selected examples.
- **Task diversity:** Results are consistent across Information Exchange and Debate tasks, suggesting the influence criterion generalizes across MAS coordination paradigms.
- **Computational overhead:** The influence estimation adds ~10–15% overhead per synthesis iteration compared to Q-value-based selection, which is modest relative to the gains.

### Lyra Adoption Plan

- **Phase 1 — Immediate (1–2 weeks):** Apply influence-based selection to Lyra's self-training data pipeline. When Lyra generates candidate training examples from its own research outputs, use influence scores (not just quality scores) to select which examples to retain for fine-tuning.
- **Phase 2 — Medium-term (1 month):** Integrate influence-guided search into Lyra's research exploration. When Lyra explores multiple reasoning paths, prioritize paths that are estimated to have high influence on downstream answer quality — paths that will genuinely change conclusions rather than confirm existing beliefs.
- **Phase 3 — Long-term (3 months):** Build a continuous influence-tracking system. Monitor which types of research queries, source materials, and reasoning patterns produce the highest-influence training data, and use this to guide Lyra's self-improvement curriculum.

### Caveats

- **Influence approximation quality:** DITS uses a first-order approximation to avoid computing full gradients. The approximation error may be significant for Lyra's complex, multi-turn research trajectories where influence propagates through many reasoning steps.
- **Validation set dependence:** Influence is computed with respect to a fixed validation set. If Lyra's validation set does not adequately represent the diversity of research queries, influence estimates will be biased.
- **Cold-start:** Influence estimation requires a trained model to estimate influence *on*. At the start of self-training (iteration 0), there is no training history to ground the estimates.
- **MAS task specificity:** Evaluated on Information Exchange and Debate tasks — relatively structured MAS paradigms. Extension to Lyra's open-ended research tasks requires validating that influence estimation remains predictive.

---

## 7. Preventing Rogue Agents (2502.05986)

**Title:** *Preventing Rogue Agents Improves Multi-Agent Collaboration*
**Authors:** Ohav Barbi, Ori Yoran, Mor Geva (Tel Aviv University)
**Venue:** REALM Workshop (ACL 2025), Spotlight
**Link:** [arxiv.org/abs/2502.05986](https://arxiv.org/abs/2502.05986)
**Code:** [github.com/Ohav/rogue-agents](https://github.com/Ohav/rogue-agents)

### Core Innovation

This paper identifies and systematically addresses a critical **single-point-of-failure problem** in multi-agent collaboration: a single erroneous, uncertain, or hallucinating "rogue agent" can propagate misinformation through the communication graph and cause entire-system failure. The innovation is a **live monitoring and intervention framework** that detects rogue agents during execution using intrinsic uncertainty signals — not external evaluation — and intervenes by resetting communication before errors cascade. This is a runtime safety mechanism, complementary to training-time improvements.

### Architecture

**Monitoring Layer (Rogue Agent Detection):**

The monitor analyzes three **intrinsic uncertainty signals** from each agent's output probability distribution during action prediction:

- **Entropy:** High entropy in the output distribution indicates the agent is uncertain about what action to take.
- **Varentropy:** The variance of entropy across tokens — high varentropy indicates inconsistent uncertainty, a hallmark of hallucination-prone states.
- **Kurtosis:** The peakedness of the output distribution. Low kurtosis (flat distribution) plus high entropy indicates the agent is essentially guessing.

A simple classifier (logistic regression or small MLP) trained on these features predicts the probability that an agent's current state will lead to task failure. When this probability exceeds a threshold τ, the agent is flagged as rogue and intervention is triggered.

**Intervention Layer (Communication Reset):**

Two intervention strategies:

- **Reversible Reset:** The entire environment state is rolled back to a clean starting point. All agents restart. Used when the error is judged to be fundamental (e.g., the agent hallucinated a fact that contaminated the shared context).
- **Irreversible Reset:** Only the last communication round is reverted. Agents retain accumulated knowledge from earlier rounds. Used when the error is judged to be localized (e.g., a single misinterpretation in the most recent message).

**WhoDunitEnv Environment:**

A modular multi-agent benchmark inspired by Guess Who — agents collaborate to identify a culprit among suspects. Configurable complexity (suspect count, attribute count, turn limits). Two variants:
- **Asymmetric:** Two agents (Accuser with partial info + Intel with complementary info) with different knowledge.
- **Symmetric:** Multiple equal agents with different starting facts.

Also tested on **GovSim** (resource sustainability simulation).

### Key Results

- **WhoDunitEnv improvement:** Up to **17.4%** absolute gain in task success rate with monitoring and intervention.
- **GovSim improvement:** Up to **20%** absolute gain in sustainable resource management.
- **Cross-model robustness:** Results hold across LLaMA-3.1-70B, Qwen-2.5-72B, and GPT-4o, demonstrating that the rogue-agent problem is model-agnostic and the solution generalizes.
- **Detection quality:** The entropy-based monitor successfully identifies critical confusion points that correlate with downstream failure. The detection is causal — interventions at detected points prevent the failures that would have otherwise occurred.
- **Intervention strategy comparison:** Reversible resets are more effective for fundamental errors (hallucinated facts), while irreversible resets are sufficient for communication misunderstandings. The choice of strategy matters — using the wrong intervention type reduces gains by ~30%.

### Lyra Adoption Plan

- **Phase 1 — Immediate (1–2 weeks):** Implement entropy/varentropy monitoring for Lyra's subagent outputs. Before a subagent's response enters the shared research context, check uncertainty signals. Flag high-entropy, high-varentropy outputs for human review or regeneration.
- **Phase 2 — Medium-term (1 month):** Build a rogue-agent intervention system. When Lyra detects a subagent producing low-quality or hallucinated output, automatically intervene: (a) for factual claims, trigger reversible reset — re-query with different sources, (b) for reasoning errors, trigger irreversible reset — restart the reasoning step with clarification.
- **Phase 3 — Long-term (3 months):** Extend rogue detection to Lyra's source evaluation. Treat unreliable sources as "rogue agents" in the information supply chain. When a source's content shows high intrinsic uncertainty (inconsistent claims, low confidence markers), deprioritize or flag it before it contaminates Lyra's synthesis.

### Caveats

- **Detection threshold sensitivity:** The threshold τ is critical and task-dependent. Too low — excessive interventions waste compute. Too high — rogue agents slip through. Lyra would need per-task-type threshold calibration.
- **Intervention cost:** Each intervention resets progress and consumes additional inference compute. For Lyra's long-running research queries, excessive interventions could multiply cost.
- **Intrinsic vs. extrinsic signals:** The paper uses only intrinsic signals (output distribution statistics). Extrinsic signals (factual consistency with known sources, cross-agent agreement) are not used but may be critical for Lyra's fact-heavy research domain.
- **Simple environment evaluation:** WhoDunitEnv and GovSim are relatively simple compared to Lyra's open-ended research tasks. The rogue-agent detection patterns observed in these environments may not fully transfer to complex, multi-turn research scenarios.
- **No malicious agents:** The paper studies *erroneous* rogue agents (uncertain, hallucinating), not *adversarial* rogue agents (deliberately deceptive). Lyra interacting with potentially adversarial sources (misinformation sites) would need additional detection mechanisms.

---

## Cross-Cutting Themes and Synthesis

### Theme 1: From Static to Dynamic Coordination

GTD, MARS², and MHGPO all move MAS coordination from static, pre-configured patterns to dynamic, task-adaptive mechanisms. GTD generates topologies on-the-fly; MARS² grows and prunes search trees during execution; MHGPO adapts group compositions during training. The trend is clear: coordination is not a design-time decision but a runtime optimization problem.

### Theme 2: Learning to Coordinate vs. Engineering Coordination

MAGEO and DITS represent a shift from hand-engineering coordination strategies to learning them from experience. MAGEO distills coordination skills from execution traces into a reusable skill bank. DITS selects training data based on what maximizes learning rather than what maximizes immediate reward. Both approaches treat coordination itself as a learnable capability.

### Theme 3: Safety and Reliability as First-Class Concerns

ETI and Preventing Rogue Agents address the reliability dimension. ETI improves coordination by making agents explicitly aware of partner reliability. Preventing Rogue Agents adds runtime monitoring to catch and contain failures before they cascade. Together, they provide complementary approaches: ETI improves coordination quality during normal operation; Rogue Agent prevention provides a safety net for abnormal operation.

### Theme 4: Critic-Free and Gradient-Free Optimization

MHGPO eliminates the critic network; GTD uses zeroth-order optimization to avoid gradient computation through discrete graphs; DITS approximates influence without full gradient computation. A practical pattern emerges: as MAS grow in complexity (heterogeneous agents, discrete communication structures, non-differentiable rewards), gradient-based optimization becomes increasingly impractical, and the community is developing effective alternatives.

### Integration Roadmap for Lyra

A phased integration that layers these innovations:

```
                    ┌─────────────────────────────────────────────────┐
                    │          Lyra Coordination Stack                │
                    ├─────────────────────────────────────────────────┤
Phase 3 (3mo)      │  DITS: Influence-guided self-training            │
                    │  curriculum + continuous improvement loop        │
                    │  MAGEO: Skill Bank for reusable research         │
                    │  strategies across query types                   │
                    ├─────────────────────────────────────────────────┤
Phase 2 (1mo)      │  MARS²: Search tree as shared agent              │
                    │  environment with path-level credit              │
                    │  MHGPO: Group-based orchestrator optimization    │
                    │  ETI: Entity reputation tracking & trait         │
                    │  profiles for dynamic role assignment            │
                    ├─────────────────────────────────────────────────┤
Phase 1 (1-2wk)    │  GTD: Dynamic communication topology per          │
                    │  research query (sparse, task-adaptive)          │
                    │  Rogue Agents: Entropy/varentropy monitoring     │
                    │  for all subagent outputs                        │
                    │  MAGEO Skill Bank: Basic strategy extraction     │
                    │  ETI: Subagent reliability profiles              │
                    └─────────────────────────────────────────────────┘
```

Each phase builds on the previous: Phase 1 establishes dynamic coordination and safety monitoring; Phase 2 adds structured learning and reputation tracking; Phase 3 enables continuous self-improvement through influence-guided curriculum learning and reusable strategy distillation.

---

## References

1. Jiang, E.H., Wan, G., Yin, S., et al. (2025). *Dynamic Generation of Multi-LLM Agents Communication Topologies with Graph Diffusion Models.* arXiv:2510.07799. ACL 2026.

2. Wu, B., Mao, F., Lin, J., et al. (2026). *From Experience to Skill: Multi-Agent Generative Engine Optimization via Reusable Strategy Learning.* arXiv:2604.19516. ACL 2026.

3. Abdurahman, S., Ishii, E., Margatina, K., et al. (2026). *Explicit Trait Inference for Multi-Agent Coordination.* arXiv:2604.19278. ACL 2026.

4. Li, P., Wang, S., Li, F., et al. (2026). *MARS²: Scaling Multi-Agent Tree Search via Reinforcement Learning for Code Generation.* arXiv:2604.14564. ACL 2026.

5. Chen, G., Yang, S., Li, C., et al. (2025). *End-to-End Optimization of LLM-Driven Multi-Agent Search Systems via Heterogeneous-Group-Based Reinforcement Learning.* arXiv:2506.02718. ACL 2026.

6. Shi, W., Yu, Z., Feng, F., He, X., Xiong, C. (2025). *Efficient Multi-Agent System Training with Data Influence-Oriented Tree Search.* arXiv:2502.00955.

7. Barbi, O., Yoran, O., Geva, M. (2025). *Preventing Rogue Agents Improves Multi-Agent Collaboration.* arXiv:2502.05986. REALM Workshop, ACL 2025 (Spotlight).
