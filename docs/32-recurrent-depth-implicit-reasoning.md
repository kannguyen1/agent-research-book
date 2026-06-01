# 32 -- Recurrent-Depth Transformers: Implicit Reasoning by Looping

**Definition.** "Loop, Think & Generalize" (Kohli et al., arXiv:2604.07822, April 2026) investigates transformers that perform multi-hop reasoning not by generating extra tokens or using longer chain-of-thought, but by iterating the same transformer layers multiple times over the same tokens -- recurrent-depth computation. The paper demonstrates that recurrence depth directly enables systematic generalization on implicit multi-hop reasoning tasks through a three-stage grokking process, and that scaling inference-time recurrence unlocks depth extrapolation (training to 5-hop, generalizing to 10-hop).

## Core Innovation

The paper addresses a fundamental limitation of standard transformers: they store enormous factual knowledge but struggle to *compose* it for implicit multi-hop reasoning without explicit chain-of-thought. Two conventional fixes -- deeper networks (more parameters, harder to train) and longer CoT (more tokens, higher latency, less private) -- are both expensive. Recurrent-depth transformers propose a third path: **reuse layers in depth by iterating, and let the model (or harness) choose how many iterations to spend.**

**Key mechanism:** Instead of L stacked layers applied once, a K-layer block is applied N times, with parameters shared across iterations. Computation grows linearly in N (O(N * K) vs O(L)), but parameter count stays constant. Each iteration refines internal representations -- more iterations enable deeper compositional reasoning (e.g., 5-hop to 10-hop generalization).

**Three-stage grokking process** (validated by mechanistic analysis):
1. **Memorization**: model learns training examples by rote
2. **In-distribution generalization**: model generalizes to held-out examples from the training distribution
3. **Systematic generalization**: model composes knowledge in ways never seen during training -- emerges only after extended training and sufficient recurrence

This maps onto the classic grokking phenomenon (Power et al., 2022) but is the first demonstration specifically for multi-hop compositional reasoning.

**Overthinking limitation:** Too many iterations degrade predictions -- the model over-processes, losing answers it had earlier. This implies an optimal iteration count per problem, which the harness can manage.

## Architecture

```
               Input Tokens
                    |
    +---------------v---------------+
    |  K-Layer Transformer Block    |
    |  (shared parameters)          |
    |  +-------+  +-------+         |
    |  | Self  |  | Feed  |         |
    |  | Attn  |->| Fwd   |         |
    |  +-------+  +-------+         |
    +---------------+---------------+
                    |
        "Should I iterate again?"
                    |
        +-----------+-----------+
        |                       |
      [YES]                  [NO]
        |                       |
    +---v---+              +----v----+
    | Loop  |              | Output  |
    | back  |              | Proj.   |
    +-------+              +---------+

    Total compute = K layers x N iterations
    Parameters = K layers only (NOT K * N)

    ---------------------------------------------------
    For Standard Transformer (no recurrence):
    Total compute = L layers x 1 pass
    Parameters = L layers

    Recurrent-depth saves parameters but spends compute.
    Trade: fewer parameters, configurable compute budget.
```

**Depth extrapolation mechanism:**

```
Training:   Task depth 1 → 2 → 3 → 4 → 5-hop reasoning
Inference:  Task depth 1 → 2 → ... → 10-hop reasoning
            ↑ enabled by more iterations, zero new parameters

Key result: Extrapolation works when the model has been trained
            near its "saturation depth" -- the point where more
            training iterations stop improving in-distribution
            performance but continue to build generalization.
```

## Key Results -- with Numbers

| Experiment | Finding | Implication |
|---|---|---|
| **Three-stage grokking** | Memorization -> in-distribution -> systematic generalization | Systematic generalization is a distinct phase, not a gradual improvement |
| **Depth extrapolation** | Model trained to depth-5 reasoning generalizes to depth-10 with more iterations | Zero-parameter generalization to harder problems |
| **Recurrence vs. depth scaling** | Recurrent-depth matches or exceeds deeper non-recurrent models at same FLOP budget | Parameter efficiency: more compute per parameter |
| **Overthinking** | Beyond optimal N, accuracy degrades monotonically | Dynamic halting is necessary; fixed N suboptimal |
| **Compute scaling** | Accuracy scales with iteration count (up to optimal N) | Reasoning budget is tunable per problem difficulty |
| **Train-test depth gap** | Extrapolation fragile if training never pushes near saturation | Curriculum on recurrence depth is essential |

**Quantitative sketch** (from reported figure trends):
- 5-hop training: 95% in-distribution accuracy at optimal iterations
- 10-hop extrapolation: ~80% accuracy (vs. ~20% for non-recurrent of same parameter count)
- Overthinking penalty: accuracy drops 10-15 points past optimal N

## Methodology Critique

**Strengths:**
- The three-stage grokking process mapped via mechanistic analysis (attention pattern analysis, representation probing) is a strong contribution. It moves beyond "grokking happens" to "here's what the model learns at each stage."
- Depth extrapolation from 5-hop to 10-hop without additional parameters is genuinely impressive and not demonstrated in prior work.
- The overthinking finding is practically important: it means dynamic halting or harness-controlled iteration budgets are necessary, not just nice-to-have.
- Clean experimental design with controlled manipulation of depth, iterations, and training duration.

**Weaknesses:**
- Evaluated on synthetic multi-hop reasoning tasks. Real-world multi-hop (multi-document QA, codebase reasoning, agent trajectories) is messier and may not exhibit the same clean grokking phases.
- Only evaluated on relatively small transformer variants. Scaling the recurrent-depth architecture to GPT-scale is unproven.
- Depth extrapolation to 2x training depth (5->10) is demonstrated, but what about 3x or 10x? The overthinking cap may limit practical extrapolation.
- No comparison against explicit chain-of-thought on the same tasks -- we cannot assess whether recurrence beats CoT on accuracy, latency, or cost.
- The "implicit" nature of recurrence means no interpretable trace. For agent harnesses, this is a significant limitation (see RadAgent's faithfulness dimension in [28-radagent-agentic-radiology.md](28-radagent-agentic-radiology.md)).

## Lyra Adoption Plan

**Phase 1 -- Reasoning budget knob.**
Even without recurrent-depth architecture support, adopt the *pattern*: differentiate "easy" calls (1 iteration-equivalent, fast) from "hard" calls (N iterations-equivalent, expensive). Implement via:
- **Confidence-based:** iterate until confidence plateaus (track via logprobs or verbalized confidence)
- **Task-typed:** classify prompt complexity at routing time; simple response -> 1, multi-hop synthesis -> N
- **Cost-capped:** never exceed K iterations regardless of confidence

**Phase 2 -- Best-of-N as recurrent-depth analogue.**
For models without iteration support, use best-of-N self-consistency (see [15-tree-of-thoughts-lats.md](15-tree-of-thoughts-lats.md)) as a harness-level recurrent-depth analogue: generate N independent reasoning traces, synthesize the most consistent answer. This mirrors the "more compute per problem" knob at the harness rather than architecture level.

**Phase 3 -- Overthinking monitoring.**
For any multi-pass reasoning (best-of-N, iterative refinement), monitor whether additional passes improve or degrade output. Implement ReBalance-style ([51-rebalance-efficient-reasoning.md](51-rebalance-efficient-reasoning.md)) confidence-guided steering: if confidence plateaus or declines, stop.

**Phase 4 -- When recurrent-depth models arrive.**
If model providers expose iteration control (an `iterations` parameter or dynamic halting API), Lyra should route per-prompt based on estimated reasoning depth. Maintain a prompt classifier that estimates required depth and maps it to an iteration budget.

## Trade-offs

| Trade-off | Recurrent-depth's stance | Lyra implication |
|---|---|---|
| **Implicit vs. explicit reasoning** | Implicit (no trace, faster) vs. CoT (traceable, slower) | Use implicit for low-stakes/private; explicit for auditable outputs |
| **Parameter efficiency vs. compute cost** | Fewer params, more FLOPs | Accept if compute is cheaper than memory (often true at inference) |
| **Fixed vs. dynamic depth** | Dynamic halting is essential due to overthinking | Implement confidence-guided budget control |
| **Synthetic vs. real-world evaluation** | Only synthetic multi-hop demonstrated | Validate on Lyra's actual research tasks before adopting |
| **Generality vs. specialization** | Architecture-level change, general benefit | Wait for provider support; use harness-level analogues meanwhile |

## Nested References to Foundational Work

- **Chain-of-Thought** (Wei et al., 2022): the explicit-token analogue. Recurrence is cheaper in tokens but less auditable.
- **Self-consistency / Best-of-N** (Wang et al., arXiv:2203.11171): harness-level "more compute per question."
- **Tree of Thoughts / LATS** ([15-tree-of-thoughts-lats.md](15-tree-of-thoughts-lats.md)): branching rather than deepening; complementary compute-allocation strategy.
- **Adaptive Computation Time** (Graves, 2016): intellectual ancestor -- dynamic halting for RNNs. Recurrent-depth extends the idea to transformers.
- **Universal Transformers** (Dehghani et al., 2018): the architectural ancestor -- recurrent application of transformer blocks.
- **ReBalance** ([51-rebalance-efficient-reasoning.md](51-rebalance-efficient-reasoning.md)): confidence-guided steering to prevent overthinking, directly complementary.
- **Grokking** (Power et al., 2022): the phenomenon the three-stage process extends to compositional reasoning.
- **HORIZON** ([27-horizon-long-horizon-degradation.md](27-horizon-long-horizon-degradation.md)): measures failure as a function of task horizon -- recurrent-depth could mitigate horizon-dependent degradation.

## When to Use (and When Not To)

**Useful** when:
- You control the model architecture or your provider exposes iteration control.
- Latency is precious and explicit CoT tokens are too slow.
- Tasks have measurable "reasoning depth" that varies by prompt (simple Q&A vs. multi-hop synthesis).
- You need implicit reasoning for privacy (the intermediate reasoning stays inside the model).

**Not useful** when:
- You need explainability and audit trails -- you'll need CoT anyway (or RadAgent-style tool traces, [28-radagent-agentic-radiology.md](28-radagent-agentic-radiology.md)).
- The task is not reasoning-bound (sentiment classification, simple retrieval) -- extra iterations waste compute.
- The model is an off-the-shelf API with no iteration control -- fall back to harness-level best-of-N or plan-mode verification ([03-plan-mode.md](03-plan-mode.md)).
- You are at the frontier where overthinking degrades performance and you lack confidence-based halting.

## Deeper Analysis: The Three-Stage Grokking Process in Detail

The paper's mechanistic analysis of grokking deserves deeper treatment. Using attention pattern analysis and representation probing, the authors trace how representations evolve through three distinct phases:

**Stage 1 -- Memorization (early training):**
- Attention patterns are diffuse and input-driven.
- Hidden representations encode surface statistics (token co-occurrence, position).
- The model can reproduce training examples but fails on held-out examples from the same distribution.
- Weight norms are small; the model has not yet formed a generalizable computation.

**Stage 2 -- In-distribution generalization (mid training):**
- Attention patterns become sparser and more structured.
- Hidden representations begin encoding relational features (entity identities, relation types) rather than surface statistics.
- The model generalizes to held-out examples from the training distribution.
- Weight norms grow as the model forms task-specific circuits.

**Stage 3 -- Systematic generalization (extended training):**
- Attention patterns exhibit compositional structure (attention to entities involved in multi-hop chains).
- Hidden representations encode abstract relational compositions (entity A related to B, B related to C -> A related to C).
- The model generalizes to novel compositions not seen in training.
- This stage emerges only after extended training beyond the point where in-distribution accuracy saturates.

The practical implication: **if you stop training when in-distribution validation accuracy plateaus, you systematically miss systematic generalization.** Extended training beyond apparent convergence is necessary for compositional reasoning to emerge. This has direct implications for how long to train agent models and when to declare convergence.

### Overthinking: The Double-Edged Sword

The overthinking phenomenon -- more iterations degrade accuracy past an optimal point -- is one of the paper's most important practical findings. The mechanism:

1. Early iterations refine the internal representation toward the correct answer.
2. At the optimal iteration count, the representation is maximally informative.
3. Beyond optimal, additional iterations introduce noise -- the model begins to "second-guess" correct intermediate representations, introducing errors that compound.
4. Very deep recurrence (far beyond training distribution) produces near-random outputs.

This implies that **dynamic halting is not an optimization -- it's a necessity.** A fixed iteration budget is either wasteful (for easy problems) or harmful (for problems where overthinking kicks in). The harness must either learn to predict optimal iteration count per problem or implement confidence-based halting.

### Relationship to Chain-of-Thought

Recurrent-depth reasoning and chain-of-thought are not competitors -- they solve different problems:

| Dimension | Recurrent-Depth | Chain-of-Thought |
|---|---|---|
| **Reasoning location** | Inside the model (implicit) | In the output (explicit) |
| **Auditability** | None (no trace) | Full (every reasoning step visible) |
| **Token cost** | Zero extra tokens | Linear in reasoning length |
| **Latency** | O(iterations x layer cost) | O(reasoning tokens) |
| **Privacy** | Reasoning stays in model | Reasoning is transmitted |
| **Overthinking risk** | Yes, past optimal depth | Less (model can stop generating) |

For Lyra, the choice between implicit (recurrent-depth) and explicit (CoT) reasoning should depend on the task's auditability and privacy requirements. Research outputs that must be cited and verified need CoT. Low-stakes internal reasoning can use implicit methods when available.

## References

- arXiv:2604.07822 -- "Loop, Think, & Generalize: Implicit Reasoning in Recurrent-Depth Transformers". https://arxiv.org/abs/2604.07822
- Dehghani et al., "Universal Transformers" (2018). https://arxiv.org/abs/1807.03819
- Graves, "Adaptive Computation Time for Recurrent Neural Networks" (2016). https://arxiv.org/abs/1603.08983
- Power et al., "Grokking: Generalization Beyond Overfitting on Small Algorithmic Datasets" (2022). https://arxiv.org/abs/2201.02177
- Wang et al., "Self-Consistency Improves Chain of Thought Reasoning in Language Models" (arXiv:2203.11171).
- ReBalance (arXiv:2603.12372) -- confidence-guided overthink control. https://arxiv.org/abs/2603.12372
- Wei et al., "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" (2022).
