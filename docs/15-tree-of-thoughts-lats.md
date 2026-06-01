# 15 — Tree of Thoughts & LATS: Tree Search for Reasoning

**Definition.** Tree of Thoughts (ToT, Yao et al. 2023, NeurIPS) generalizes chain-of-thought reasoning from a single linear path to a tree — the model generates multiple candidate next thoughts at each stage, evaluates them, and searches the resulting space with BFS or DFS. **LATS** (Language Agent Tree Search, Zhou et al. 2023, ICML 2024) extends this to full agent trajectories, using Monte Carlo Tree Search (MCTS) with an explicit value function to explore action sequences, incorporating environment feedback and self-reflection. Both techniques trade more compute for better reasoning on problems where linear thinking fails.

## Why Linear Reasoning Breaks

Chain-of-Thought commits to one path. If step 3 goes wrong, every subsequent step builds on a false premise. Humans don't reason this way for hard problems — they try a path, realize it's a dead end, backtrack, and try another. The canonical examples where linear CoT fails:

- **Game of 24** (combine 4 numbers using +, -, x, / to make 24). CoT: 4%. ToT (BFS, b=5): 74%. The difference is branching: CoT commits to "4+9=13" immediately; ToT explores 5 candidate first operations and pursues the promising ones.

- **Creative writing** with coherence constraints. CoT produces a story that gradually drifts from the constraints. ToT samples 5 candidate next paragraphs at each stage and picks the one most aligned with the plan.

- **Mini crosswords** (5x5). CoT: <10% letter-level accuracy. ToT: 60%+. Brute-force BFS would explore an impossibly large space; the LLM's learned prior prunes it dramatically.

- **Multi-hop agent tasks** (HotpotQA, WebShop). A ReAct agent commits to "search for X" when a slightly different query would yield the critical evidence. LATS explores both variants and selects the one whose observation contains the target answer.

## Paper Origins: Tree of Thoughts (Yao et al., NeurIPS 2023)

Shunyu Yao, Dian Yu, Jeffrey Zhao, Izhak Shafran, Thomas L. Griffiths, Yuan Cao, and Karthik Narasimhan introduced ToT at NeurIPS 2023 (arXiv:2305.10601). The paper's core contribution is the formalization of LLM reasoning as search over a tree of "thoughts" — intermediate reasoning states.

### The Four Primitives

1. **Thought decomposition.** Define what constitutes one "thought" for the task domain. For Game of 24, a thought is one arithmetic operation ("4+9=13"). For essay planning, a thought is one paragraph outline. For an agent, a thought is one Thought/Action/Observation step. The granularity is critical: too fine-grained and the tree explodes; too coarse and search adds nothing over linear CoT.

2. **Thought generation.** At each node, prompt the model to generate k candidate next thoughts. The paper tested two strategies: *sample* (independently sample k completions) and *propose* (prompt the model to output k candidates in one call, explicitly labeled 1., 2., ...). Propose was more efficient but sometimes produced correlated candidates (all variations on the same idea).

3. **State evaluation.** The model scores each candidate. The paper tested two approaches:
   - **Value** (scalar 1-10 or continuous): higher resolution but higher variance between calls.
   - **Vote** (sure/likely/impossible): lower resolution but more consistent and directly prunable.
   The paper found that "vote" (categorical) was more reliable than "value" (scalar) for open-ended reasoning tasks, and the opposite for tasks with well-defined optimal states.

4. **Search algorithm.** BFS at each level: generate k candidates, score them, keep top b (beam width), expand those b nodes at the next level. DFS when the tree is deeper and BFS would exceed memory. The beam width b is the critical hyperparameter: too small and you miss the solution; too large and cost explodes.

## Paper Origins: LATS (Zhou et al., ICML 2024)

Andy Zhou, Kai Yan, Michal Shlapentokh-Rothman, Haohan Wang, and Yu-Xiong Wang introduced LATS at ICML 2024 (arXiv:2310.04406). LATS unifies reasoning, acting, and planning under one MCTS framework applied to language agent trajectories.

### Why MCTS Instead of BFS/DFS?

ToT's BFS/DFS has three limitations LATS addresses:
- **Fixed beam width:** BFS keeps exactly b nodes per level regardless of how many are genuinely promising. MCTS allocates compute proportionally to promise.
- **No depth exploration tradeoff:** BFS exhausts a level completely before moving deeper. MCTS can explore a deep promising branch before exhausting shallow alternatives.
- **No learning across search trees:** Each ToT run starts fresh. LATS incorporates Reflexion-style verbal lessons that persist across searches, learning which types of branches tend to be fruitful.

### LATS Architecture

MCTS adapted for language agents has six operations per iteration:

```
Selection (UCT) → Expansion (LLM-samples actions) → Evaluation (value function)
  → Simulation (rollout to terminal) → Backpropagation (propagate reward)
  → Reflection (on failure, write lesson for future searches)
```

**Selection** uses UCT (Upper Confidence Bound for Trees):

```
UCT(s, a) = Q(s, a) + w * sqrt(ln N(parent) / N(s, a))
```

Q(s,a) is the average reward from taking action a in state s. N(s,a) is the visit count. The weight w controls exploration: higher w means more exploration of under-visited branches; lower w means exploitation of high-value ones.

**Expansion** asks the LLM to propose candidate next actions from the current trajectory state. The LLM sees the task, the trajectory so far, and the evaluation context. It outputs 2-5 candidate actions, each with a short justification.

**Evaluation** combines three signals (the paper designates these as E1, E4, E5):
- E1 (self-evaluation): the LLM scores the new state 1-10.
- E4 (self-consistency): if multiple rollouts from this state reach the same answer, score is higher.
- E5 (environment feedback): actual tool results, test pass/fail, game scores. This is the strongest signal and is weighted highest when available.

**Simulation** continues greedily from the node to a terminal state. For reasoning tasks, this means continuing CoT until an answer. For agent tasks, continuing the ReAct loop until finish or budget.

**Backpropagation** sends the reward up the tree, updating Q values for all ancestor nodes. LATS uses a simple average: Q_new = (Q_old * N + reward) / (N + 1).

**Reflection** triggers when a terminal state receives a low reward. The LLM self-critiques: "What went wrong? What should have been done differently?" The critique is stored and loaded into context for future searches, effectively giving the value function a verbal upgrade without retraining.

### LATS Key Results

| Benchmark | GPT-4 ReAct | GPT-4 Reflexion | GPT-4 LATS |
|-----------|------------|----------------|------------|
| HumanEval pass@1 | 80.0% | 91.0% | **94.4%** |
| HotpotQA EM | 32.0% | 36.0% | **64.3%** |
| WebShop (GPT-3.5) | 62.4 | 67.1 | **75.9** |

The WebShop result is particularly notable: LATS with GPT-3.5 matched or exceeded gradient-based fine-tuning baselines — showing that tree search can substitute for training data when the value function is reliable enough.

## Mermaid Flow Diagrams

### Tree of Thoughts (BFS)

```mermaid
flowchart TD
    R["Root: Initial State"] --> G1["Generate k=5 candidate thoughts"]
    G1 --> E1["Evaluate each candidate"]
    E1 --> P1["Prune: keep top b=3"]
    P1 --> N1A["Node 1a"]
    P1 --> N1B["Node 1b"]
    P1 --> N1C["Node 1c"]
    N1A --> G2A["Generate k=5"]
    N1B --> G2B["Generate k=5"]
    N1C --> G2C["Generate k=5"]
    G2A --> E2["Evaluate, prune b=3"]
    G2B --> E2
    G2C --> E2
    E2 --> S["Solution found<br/>or budget exhausted"]
```

### LATS MCTS (Single Iteration)

```mermaid
flowchart TD
    Root["Root Node<br/>(initial trajectory state)"] --> Sel["1. Selection: traverse<br/>tree using UCT"]
    Sel --> Exp["2. Expansion: LLM generates<br/>2-5 candidate actions"]
    Exp --> Eval["3. Evaluation: combine E1 + E4 + E5<br/>(self-eval + consistency + env)"]
    Eval --> Sim["4. Simulation: greedy rollout<br/>to terminal state"]
    Sim --> Back["5. Backpropagation: update Q values<br/>up the selected path"]
    Back --> Ref{"Terminal<br/>reward low?"}
    Ref -->|Yes| Rfx["6. Reflection: LLM writes<br/>verbal lesson for future searches"]
    Rfx --> Root
    Ref -->|No| Root
```

## Value Function Design: The Five Families

The open-review survey literature identifies five evaluation signal types used in LLM tree search:

| Code | Method | Strength | Weakness | Used By |
|------|--------|----------|----------|---------|
| E1 | Self-evaluation (LLM scores its own state) | No external dependency, always available | Unreliable on hard tasks (model is bad judge of its own reasoning) | ToT, LATS, RAP |
| E2 | Trained process reward model (PRM) | High accuracy on in-distribution tasks | Requires training data and compute; doesn't generalize | Let's Verify Step by Step |
| E3 | Log-probability of generated tokens | Zero-overhead, interpretable | Only captures generation confidence, not correctness | RAP |
| E4 | Self-consistency (majority vote over N samples) | Simple, robust, improves with N | N × cost; requires binary/limited answer space | LATS, rStar |
| E5 | Environment rollouts (run code, check test) | Ground truth — the best signal | Only available for verifiable tasks | LATS, RethinkMCTS |

LATS's innovation is combining E1+E4+E5 adaptively: when the environment provides a clear reward (test passes = 1.0, fails = 0.0), that dominates. When no environment signal exists, it falls back to self-evaluation calibrated by self-consistency across multiple rollouts.

## Concrete Code: Minimal LATS Implementation

```python
from dataclasses import dataclass, field
from math import sqrt, log
import random

@dataclass
class MCTSNode:
    state: dict              # trajectory so far
    parent: "MCTSNode | None" = None
    children: list["MCTSNode"] = field(default_factory=list)
    visits: int = 0
    total_reward: float = 0.0
    depth: int = 0

    @property
    def q_value(self) -> float:
        return self.total_reward / self.visits if self.visits > 0 else 0.0

    @property
    def ucb_score(self, exploration_weight: float = 1.414) -> float:
        if self.visits == 0:
            return float("inf")
        parent_visits = self.parent.visits if self.parent else 1
        return self.q_value + exploration_weight * sqrt(log(parent_visits) / self.visits)


class LATSAgent:
    def __init__(self, llm, tools, value_fn, max_iterations=50):
        self.llm = llm
        self.tools = tools
        self.value_fn = value_fn   # combines E1+E4+E5
        self.max_iterations = max_iterations

    def search(self, task: str) -> str:
        root = MCTSNode(state={"task": task, "trajectory": [],
                                "observation": "", "done": False})
        reflections: list[str] = []

        for iteration in range(self.max_iterations):
            # Selection: traverse to most promising leaf
            node = root
            while node.children:
                node = max(node.children, key=lambda n: n.ucb_score)

            # Expansion: LLM proposes candidate next actions
            if not node.state["done"]:
                candidates = self.llm.propose_actions(
                    task=task,
                    trajectory=node.state["trajectory"],
                    observation=node.state["observation"],
                    reflections=reflections,
                    k=3,
                )
                for candidate in candidates:
                    child_state = self._apply_action(node.state, candidate)
                    child = MCTSNode(state=child_state, parent=node,
                                     depth=node.depth + 1)
                    node.children.append(child)

                # Pick a child to simulate
                if node.children:
                    node = random.choice(node.children)

            # Simulation: greedy rollout to terminal
            sim_state = dict(node.state)
            while not sim_state["done"] and sim_state.get("steps", 0) < 10:
                action = self.llm.greedy_action(task, sim_state["trajectory"],
                                                 sim_state["observation"])
                sim_state = self._apply_action(sim_state, action)

            # Evaluation: compute reward
            reward = self.value_fn(sim_state, task)

            # Backpropagation
            while node is not None:
                node.visits += 1
                node.total_reward += reward
                node = node.parent

            # Reflection on failure
            if reward < 0.3:
                lesson = self.llm.reflect(task, sim_state, reward)
                reflections.append(lesson)
                reflections = reflections[-3:]

        # Return best trajectory found
        best_child = max(root.children, key=lambda n: n.q_value)
        return best_child.state.get("answer", "No answer found.")
```

## When Tree Search Beats Linear Reasoning (and When It Doesn't)

### Tree search is worth the cost when:

- **The branching factor is moderate** (2-10 candidates per node) AND the LLM's candidate proposals are diverse. If all k candidates are essentially the same thought rephrased, the tree is a line.

- **The value function is reliable.** The quality of the search is bounded by the quality of the evaluation. A weak evaluator (50% accuracy distinguishing good from bad branches) produces no better results than linear CoT — and costs 50x more. The paper shows that when E5 (ground-truth environment feedback) is available, LATS dominates. When only E1 (self-evaluation) is available, the cost-quality ratio is worse than simpler methods like self-consistency.

- **Failure cost is high.** For a medical coding task or a production database migration, the cost of a wrong path dwarfs the cost of thorough search.

- **The task has clear sub-goal decomposition.** Game of 24 works because each operation is an independently evaluable unit. Open-ended tasks without clear intermediate milestones (e.g., "write a poem about longing") benefit less because you can't reliably score partial poems.

### Tree search is NOT worth it when:

- A single CoT call solves the task >85% of the time — the 50x compute multiplier only helps the 15% tail, and cheaper methods (self-consistency, Reflexion) may close most of that gap.
- The evaluator is as noisy as the generator. Search amplifies noise: a 10% evaluation error rate at each node compounds over 5 levels to ~41% of final selections being wrong.
- Latency is the dominant constraint. A 500-call tree search takes minutes; users in an interactive coding session can't wait that long.
- **Self-consistency** (N parallel CoT samples, majority vote) already closes most of the CoT-ToT gap. Always benchmark self-consistency before deploying ToT.

## Lyra's Adoption

Lyra uses LATS selectively, not as a default reasoning mode:

1. **Critical-path decisions.** When the planner (chapter 03) produces a plan with a decision that has high downstream impact (e.g., "which database migration strategy"), Lyra allocates a small tree search (budget: 30 iterations) to explore candidate strategies. The value function is primarily E5 (does the migration test pass in staging?) backed by E1 (LLM plausibility check).

2. **Research multi-hop verification.** Lyra's deep-research pipeline uses ToT-style BFS when a factual claim requires branching verification. "Does paper X cite paper Y?" → generate candidate search strategies → execute in parallel → prune branches that return negative results. This collapses what would be a sequential 5-step research loop into a parallel 2-level tree.

3. **Self-consistency as the default, tree search as the escalation.** For most tasks, Lyra runs self-consistency (N=5) with majority vote. Only when the 5 samples disagree broadly (variance > threshold) does it escalate to a full tree search. This keeps the cost profile flat for routine tasks and allocates compute to the genuinely hard cases.

## Nested Research: Deeper Dimensions

### Graph of Thoughts (Besta et al., 2023)

Graph of Thoughts (GoT) extends ToT by allowing cross-branch merging: two separate branches can combine their partial solutions at a merge node. For sorting algorithms, branch A discovers "quicksort partition logic" and branch B discovers "merge step" — they merge into a complete hybrid algorithm. GoT adds a new primitive: `merge(thoughts[]) → thought`. The overhead of managing the merge operation is considerable; for most reasoning tasks, trees are sufficient and graphs add complexity without commensurate gain.

### Process Reward Models (PRMs)

The "Let's Verify Step by Step" paper (Lightman et al., 2023) showed that training a dedicated process reward model — one that scores each intermediate step rather than just the final answer — significantly outperforms outcome-based reward. PRMs are E2 in the taxonomy. The catch: they require human-annotated step-by-step correctness labels, which are expensive to produce at scale. For Lyra, PRMs are aspirational: as the system accumulates more trajectories with step-level evaluation labels (from human reviewers and environment feedback), fine-tuning a PRM becomes feasible.

### The Compute-Optimal Frontier

Recent work on test-time compute scaling (Snell et al., 2024; chapter 217) shows that for a fixed compute budget, the optimal strategy shifts: at low budgets, a single strong CoT call is best; at medium budgets, self-consistency dominates; at high budgets, tree search wins. Lyra dynamically selects the strategy based on the available budget and the task's historical difficulty. This means the same agent code path that handles "yes/no" questions with a single pass can handle "analyze this codebase for security vulnerabilities" with a full tree search.

## References

- Yao et al., "Tree of Thoughts: Deliberate Problem Solving with LLMs", NeurIPS 2023 — https://arxiv.org/abs/2305.10601
- Zhou et al., "Language Agent Tree Search Unifies Reasoning, Acting and Planning in Language Models", ICML 2024 — https://arxiv.org/abs/2310.04406
- Besta et al., "Graph of Thoughts: Solving Elaborate Problems with LLMs", AAAI 2024 — https://arxiv.org/abs/2308.09687
- Lightman et al., "Let's Verify Step by Step" (PRMs), 2023 — https://arxiv.org/abs/2305.20050
- Hao et al., "Reasoning with Language Model is Planning with World Model" (RAP), EMNLP 2023 — https://arxiv.org/abs/2305.14992
- Snell et al., "Scaling LLM Test-Time Compute Optimally", 2024 — https://arxiv.org/abs/2408.03314
- LangChain LATS tutorial — https://python.langchain.com/docs/tutorials/lats/
- Review of MCTS for LLMs (OpenReview) — https://openreview.net/pdf?id=7ilyXVopzY
