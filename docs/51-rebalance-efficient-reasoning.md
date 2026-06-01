# 51 -- ReBalance: Confidence-Guided Balanced Thinking

**Definition.** "Efficient Reasoning with Balanced Thinking" (Harbin Institute of Technology at Shenzhen, Huawei Noah's Ark Lab, Tsinghua, CUHK, Zhongguancun Lab; arXiv:2603.12372, March 2026; accepted at ICLR 2026) introduces **ReBalance**, a training-free framework for large reasoning models (LRMs) that dynamically controls thinking depth per problem. It addresses the twin pathologies of **overthinking** (wasted compute on easy problems, where the model generates hundreds of reasoning tokens that add nothing, sometimes introducing hallucinations) and **underthinking** (insufficient exploration despite capability, where the model terminates reasoning early with consistent overconfidence). ReBalance uses real-time confidence signals to steer the model via prototype-based hidden-state vectors.

The framework is training-free -- it ports across model versions without fine-tuning -- and adds only ~90MB of additional memory overhead (steering vectors are ~tens of KB).

## Problem it solves

Reasoning models -- o1, R1, QwQ, and their successors -- spend enormous compute on chain-of-thought, and the compute is often misallocated:

```
┌──────────────────────────────────────────────────────────────┐
│            THE TWO REASONING PATHOLOGIES                      │
│                                                               │
│  OVERTHINKING:                                                │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Easy problem → hundreds of reasoning tokens → correct   │ │
│  │  answer, but 80% of tokens were redundant.              │ │
│  │  Cost: wasted compute, increased latency,               │ │
│  │         occasional hallucination from over-elaboration  │ │
│  │                                                         │ │
│  │  Signal: HIGH TOKEN-LEVEL CONFIDENCE VARIANCE           │ │
│  │          (model flip-flops between alternatives)        │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                               │
│  UNDERTHINKING:                                               │
│  ┌─────────────────────────────────────────────────────────┐ │
│  │  Hard problem → too-short reasoning → wrong answer      │ │
│  │  Model terminates with overconfidence.                   │ │
│  │  Cost: shipped wrong answer; no opportunity to recover  │ │
│  │                                                         │ │
│  │  Signal: CONSISTENT HIGH CONFIDENCE + LOW VARIANCE      │ │
│  │          (model dug in too soon, never explored)        │ │
│  └─────────────────────────────────────────────────────────┘ │
│                                                               │
│  EXISTING FIXES (all flawed):                                 │
│    - Suppress reflection keywords → reduces overthinking     │
│      but induces underthinking                                │
│    - Force longer reasoning → reduces underthinking           │
│      but amplifies overthinking                               │
│    - Best-of-N → 3-30x cost, not a real solution             │
└──────────────────────────────────────────────────────────────┘
```

ReBalance frames the problem as a *control* problem rather than a *training* problem: without fine-tuning, manipulate the model's hidden states at inference time to make it reason harder when it should and stop when it shouldn't. Training-free matters -- it ports across model versions and doesn't require GPU training.

## Mechanism -- three-component framework

### 1. Confidence monitoring

Token-level confidence (logit-based) and its variance are computed on the fly. The paper identifies two diagnostic patterns:

- **High variance** → overthinking. The model is flip-flopping between alternative answers; additional reasoning tokens are unlikely to resolve the uncertainty.
- **Consistent overconfidence** despite problem complexity → underthinking. The model settled on an answer too quickly; deeper exploration is warranted.

Confidence is not a perfect signal, but the paper demonstrates it is reliable enough for control: when variance is high, pushing toward commitment improves accuracy; when confidence is high but the problem is known-complex, pushing toward exploration helps.

### 2. Prototype-based steering vectors

From a small calibration dataset (only 500 samples -- remarkably sample-efficient), aggregate hidden states of two behavioral modes:

- **Deep-exploratory mode:** Hidden states from reasoning tokens that preceded correct answers on complex problems.
- **Efficient-committal mode:** Hidden states from reasoning tokens that preceded correct answers on simple problems (minimal reasoning was sufficient).

The steering vector is the difference: **H_deep - H_crisp**. This vector encodes the direction "push toward deeper reasoning" / "push toward crisp commitment."

The calibration process requires only one forward pass on 500 samples -- no training, no gradient updates.

### 3. Dynamic control function

At generation time, a modulation function adjusts the steering vector's strength (alpha) based on the real-time confidence signal:

```
┌──────────────────────────────────────────────────────────┐
│              REBALANCE CONTROL FUNCTION                   │
│                                                           │
│  For each token during decoding:                          │
│                                                           │
│  1. Forward pass → extract hidden state at layer L        │
│                                                           │
│  2. Compute confidence signal from recent tokens:         │
│     variance = var(recent_token_confidences)              │
│     mean_conf = mean(recent_token_confidences)            │
│                                                           │
│  3. Classify state:                                       │
│     IF variance > threshold_high:                         │
│         state = OVERTHINKING                              │
│         alpha = +overthink_push (push toward crisp)       │
│     ELIF mean_conf > conf_threshold AND                   │
│          variance < threshold_low:                        │
│         state = UNDERTHINKING                             │
│         alpha = -underthink_push (push toward deep)       │
│     ELSE:                                                 │
│         alpha = 0 (neutral, leave alone)                  │
│                                                           │
│  4. Apply steering:                                       │
│     hidden = hidden - alpha * steer_vec                   │
│     (positive alpha: steer toward crisp output)            │
│     (negative alpha: steer toward deeper reasoning)       │
│                                                           │
│  5. Decode token from steered hidden state                │
└──────────────────────────────────────────────────────────┘
```

## Results

Results across four models and nine benchmarks (math, QA, coding, science):

| Model | Benchmark | Accuracy Gain | Reasoning Length Reduction |
|-------|-----------|---------------|---------------------------|
| DeepSeek-R1-1.5B | MATH-500 | **+5.0 pp** (78→83%) | **-26.8%** |
| DeepSeek-R1-7B | AIME24 | **+16.7 pp** (40→56.7%) | **-35.6%** |
| QwQ-32B | MATH-500 | **+2.5 pp** (92.7→95.2%) | **-21.4%** |
| DeepSeek-R1-7B | GPQA-D (Science) | +5.6 pp | -29.9% |
| DeepSeek-R1-7B | LiveCodeBench | +2.5 pp | -12.2% |

Key insights from the results:
- **Both accuracy and efficiency improve simultaneously** -- not a trade-off. ReBalance is not "faster but worse" or "better but slower." It is "faster AND better."
- **Cross-domain generalization:** Steering vectors extracted from math data transfer to science, coding, and commonsense reasoning -- the vectors encode reasoning depth, not math-specific knowledge.
- **Diminishing returns on larger models:** QwQ-32B gains are smaller (2.5 pp) than R1-7B (16.7 pp). Larger models already self-regulate better; ReBalance helps most where the model's native self-regulation is weakest.
- **Near-zero overhead:** Steering vectors are ~tens of KB; additional memory is ~90MB (hidden states at one layer). No second model, no extra inference.

## Surgical precision of the intervention

An important finding: steering at the wrong layer does nothing or harms quality. The paper probes each layer during calibration to identify the optimal intervention layer (typically mid-stack, around layer 15-20 of 32). This layer-specificity matters: generic activation steering (all layers, no targeting) degrades quality. ReBalance's layer-specific targeting is a key source of its effectiveness.

## Deployment pseudo-code

```python
# Offline: calibration (once per model, 500 samples)
H_deep  = mean_hidden_states(deep_reasoning_examples, layer=L_opt)
H_crisp = mean_hidden_states(efficient_examples, layer=L_opt)
steer_vec = H_deep - H_crisp

# Online: inference
for token in decoding:
    hidden = model.forward_layer(L_opt, ...)
    conf_signal = analyze_confidence(recent_tokens, window=W)
    
    if conf_signal == 'overthinking':
        hidden = hidden - alpha_high * steer_vec  # push crisp
    elif conf_signal == 'underthinking':
        hidden = hidden + alpha_low * steer_vec   # push deep
    # else: alpha = 0 (neutral)
    
    token = decode_from(hidden)
```

## Lyra relevance

ReBalance has direct implications for Lyra's reasoning architecture:

1. **Training-free adaptability.** Lyra cannot fine-tune its base model. ReBalance's training-free, activation-steering approach is exactly the kind of inference-time optimization Lyra can use.
2. **Research reasoning depth control.** Lyra's research tasks vary widely in complexity: a simple fact-check is "easy" (risks overthinking), while a cross-domain synthesis is "hard" (risks underthinking). ReBalance-style confidence monitoring could dynamically adjust Lyra's reasoning depth per sub-task.
3. **Cost-aware reasoning.** Lyra's API costs scale with reasoning tokens. ReBalance reduces token waste by 20-35% on average without accuracy loss -- a direct cost optimization.
4. **Model-agnostic.** ReBalance works across models (DeepSeek, QwQ, etc.). Lyra's model-routing architecture can apply the technique to whichever model handles a given sub-task.
5. **Confidence as a meta-signal.** The core insight -- token-level confidence patterns diagnose reasoning quality -- could inform Lyra's self-evaluation: when confidence variance is high, Lyra should seek additional sources rather than committing to an uncertain answer.

## Limitations and requirements

- **Activation access required:** ReBalance needs intermediate hidden states. Works for open-weight models deployed locally; not available for closed API models (Anthropic, OpenAI). For Lyra, this means the technique applies to locally-hosted reasoning models but not to Claude API calls.
- **Calibration overhead per model:** Each model requires one calibration pass (500 samples, one forward pass -- negligible compute). Calibration must be refreshed if the model distribution shifts significantly.
- **Layer identification:** The optimal intervention layer must be found during calibration. Wrong layer = no benefit or harm.
- **Confidence signal quality:** Token-level confidence is noisy. The paper's windowed-statistics smoothing is essential; without it, spurious patterns trigger bad steering.

## Trade-offs

- **Training-free vs. training-based.** Training-free means no GPU cost and instant deployment, but ceiling is lower than fine-tuning. For most use cases (70-90% of the benefit for 0% of the training cost), training-free is the right trade-off.
- **Open models only vs. API access.** Activation steering requires weight access. This excludes closed-model API users (the majority of production deployments). The technique is most valuable for organizations that self-host open models.
- **Steering vector quality vs. calibration data quality.** The vector is only as good as the calibration data. If calibration data doesn't match deployment distribution, steering pushes in the wrong direction.

## Variants and related techniques

- **Recurrent-depth transformers** ([32-recurrent-depth-implicit-reasoning.md](32-recurrent-depth-implicit-reasoning.md)) -- structural mechanism for varying depth; ReBalance is an activation-level control layered on standard transformers.
- **Adaptive Computation Time (ACT)** -- the training-time antecedent; ReBalance is training-free, making it more practical.
- **Best-of-N / self-consistency** -- harness-level "more compute when needed" without touching internals. 3-30x more expensive than ReBalance.
- **Speculative decoding** -- cheap/fast for many tokens, verify with strong model on others. Orthogonal: ReBalance controls depth; speculative decoding controls width.
- **Tree of Thoughts** ([15-tree-of-thoughts-lats.md](15-tree-of-thoughts-lats.md)) -- search-level depth control; ReBalance is activation-level.
- **Activation steering literature** ("Activation Addition", arXiv:2308.10248) -- the broader research thread ReBalance belongs to.

## Failure modes and anti-patterns

- **Prototype drift.** The calibration data doesn't reflect the deployment distribution; steering pushes in the wrong direction. Fix: calibrate on a deployment-representative set; periodically refresh calibration.
- **Over-steering.** Too aggressive alpha changes the model's outputs dramatically and unpredictably. Fix: clamp alpha; ablation test with multiple alpha values; start conservative.
- **Confidence-signal noise.** Token-level confidence is noisy; spurious patterns trigger bad steering. Fix: windowed statistics; apply smoothing; ignore single-token anomalies.
- **Closed-model unavailability.** No activation access means no ReBalance; harness-level alternatives (best-of-N, self-consistency) must be used instead. Fix: accept the limitation; use harness-level techniques for closed models.
- **Layer misidentification.** Steering at the wrong layer does nothing or harms quality. Fix: probe each layer during calibration; validate on a held-out set.
- **Training-free is not free.** There is still calibration work per model; budget the engineering time.

## When to use (and when not to)

**Useful** when:
- You run open-weight reasoning models and care about cost (API tokens for reasoning add up fast).
- You see concrete evidence of overthinking (token counts disproportionate to problem difficulty, e.g., 2000 tokens for "what is 2+2?").
- You have the ML infrastructure to expose mid-stack activations.
- You want to improve reasoning efficiency without GPU training.

**Not useful** when:
- You're API-bound to closed models (Anthropic, OpenAI) -- no activation access available.
- Your cost is dominated by tool execution (web search, code execution), not reasoning tokens.
- You already achieve desired behavior through simple prompt tricks ("be concise", "think step by step only if needed") combined with best-of-N.
- Your model is already near-optimal on both accuracy and reasoning length.

## References

- arXiv:2603.12372 -- "Efficient Reasoning with Balanced Thinking" (HIT, ICLR 2026, March 2026). https://arxiv.org/abs/2603.12372
- Project page: https://rebalance-ai.github.io
- Code: https://github.com/yu-lin-li/ReBalance
- Authors: Yulin Li, Tengyao Tu, Li Ding, Junjie Wang, Huiling Zhen, Yixin Chen, Yong Li, Zhuotao Tian
- Recurrent-depth transformers (arXiv:2604.07822). https://arxiv.org/abs/2604.07822
- Wang et al., "Self-Consistency Improves Chain of Thought" (arXiv:2203.11171). https://arxiv.org/abs/2203.11171
- "Activation Addition" (arXiv:2308.10248). https://arxiv.org/abs/2308.10248
- OpenAI o1 / DeepSeek R1 / QwQ reasoning-model documentation.
- Related files: [15-tree-of-thoughts-lats.md](15-tree-of-thoughts-lats.md), [32-recurrent-depth-implicit-reasoning.md](32-recurrent-depth-implicit-reasoning.md).
