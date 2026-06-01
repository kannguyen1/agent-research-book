# 47 -- Adaptation of Agentic AI: Post-Training, Memory, Skills

**Definition.** "Adaptation of Agentic AI: A Survey of Post-Training, Memory, and Skills" (34 authors from UIUC, Princeton, Stanford, UC Berkeley, Harvard, Caltech, and others; arXiv:2512.16301, December 2025, revised March 2026, 89 pages) organizes the fast-growing field of *agent adaptation* -- all the ways an agent system can be improved **after pretraining** -- into a **four-paradigm taxonomy** across two axes: agent-side vs tool-side, and tool-execution-signaled vs agent-output-signaled.

## Problem it solves

The techniques a team can use to make their agent better after deployment are proliferating: SFT on trajectories, preference optimization, RL with verifiable rewards, retrieval-augmented memory, skill libraries, persistent tool adaptations, subagent curricula. These lived in scattered papers with inconsistent terminology. The 89-page survey puts them on a common map, which helps teams:

- Pick techniques relevant to their constraints (own model vs. API-only, feedback channel available, compute budget).
- Identify uncovered combinations (interesting research directions for the community).
- Communicate which paradigm a proposed change belongs to (enabling apples-to-apples comparison).
- Understand the cost/benefit trade-offs between adapting the agent vs. adapting its tools.

## The Four-Paradigm Taxonomy

The survey's core intellectual contribution is a 2x2 taxonomy:

```
┌──────────────────────────────────────────────────────────────┐
│          FOUR-PARADIGM ADAPTATION TAXONOMY                    │
│                                                               │
│                       SIGNAL SOURCE                           │
│                  Tool-Execution        Agent-Output           │
│                  Signaled              Signaled               │
│  ┌──────────────┬─────────────────┬─────────────────┐        │
│  │              │                 │                 │        │
│  │   Agent      │  A1             │  A2             │        │
│  │   Adaptation │  SFT on success │  LLM-judge      │        │
│  │   (modify    │  RL with tests  │  Self-eval      │        │
│  │   the model) │  DPO from pairs │  Consistency    │        │
│  │              │                 │                 │        │
│  ├──────────────┼─────────────────┼─────────────────┤        │
│  │              │                 │                 │        │
│  │   Tool       │  T1             │  T2             │        │
│  │   Adaptation │  Pre-trained    │  Agent-trained  │        │
│  │   (modify    │  retrievers     │  memory modules │        │
│  │   tools,     │  Shared skills  │  Skill auto-gen │        │
│  │   memory)    │  MCP servers    │  Subagent train │        │
│  │              │                 │                 │        │
│  └──────────────┴─────────────────┴─────────────────┘        │
└──────────────────────────────────────────────────────────────┘
```

### A1: Tool-Execution-Signaled Agent Adaptation

Improve the agent model using signals from tool execution -- test pass/fail, environment rewards, runtime errors, verifiable outcomes.

**Methods:**
- **SFT on successful trajectories:** Fine-tune the model on agent traces where tools confirmed success (test passed, SQL returned correct rows, compiler accepted).
- **Preference optimization (DPO):** Train on pairs of trajectories where one succeeded and one failed on the same task.
- **RL with verifiable rewards (RLVR):** Use tool-execution outcomes as reward signal in RL training -- the strongest A1 method because rewards are ground-truth, not modeled.

**Examples:** GLM-5 ([31-glm-5-agentic-engineering.md](31-glm-5-agentic-engineering.md)) post-training on agent trajectories with tool-execution verification; Toolformer and Gorilla training on API-call success signals.

**Strengths:** Ground-truth reward signal; no reward hacking possible (the test either passes or it doesn't).
**Weaknesses:** Requires access to the base model weights; compute-expensive; reward signal only available when tools produce verifiable outcomes.

### A2: Agent-Output-Signaled Agent Adaptation

Improve the agent model using signals from its own outputs -- self-evaluation, LLM-judge scores, consistency checks across multiple generations.

**Methods:** Same training classes (SFT, DPO, RL), but reward is produced by another model evaluating the agent's outputs, not by tool-execution ground truth.

**Examples:** Search-R1 (RL from final answer correctness judged by LLM); Reflexion ([14-reflexion.md](14-reflexion.md))-style verbal reinforcement scaled into a training dataset.

**Strengths:** Works when tools don't provide clean reward signals (open-ended generation, creative tasks).
**Weaknesses:** Reward model may share biases with the agent (self-reference collapse); LLM-judge scores are noisier than execution signals; risk of optimizing for "looks good to the judge" rather than "is correct."

### T1: Agent-Agnostic Tool Adaptation

Build reusable modules that any agent can mount -- memory services, skill libraries, MCP servers with pre-indexed domain content. The tool is adapted *independently* of any specific agent.

**Examples:** Cloudflare Agent Memory (pre-built retrieval for any agent); community skill libraries distributed as MCP servers; pre-trained retrievers (e.g., a medical-literature search engine trained on PubMed, usable by any medical agent).

**Strengths:** Reusable across teams and agents; build once, benefit many.
**Weaknesses:** No agent-specific optimization; the tool was not trained on *your* agent's quirks and preferences.

### T2: Agent-Supervised Tool Adaptation

Use a specific agent's outputs to train tool-side components -- memory systems that learn what to store from that agent's patterns, skill libraries that learn what to promote from that agent's successful workflows, lightweight subagents trained on that agent's delegations.

**Examples:** Voyager-style skill library ([19-voyager-skill-libraries.md](19-voyager-skill-libraries.md)) where the agent writes and verifies skills; Hermes Agent ([55-hermes-agent-self-improving.md](55-hermes-agent-self-improving.md)) where completed workflows become skills; Mem-alpha (treats memory construction as RL).

**Strengths:** Tool is adapted to your specific agent, your specific tasks, your specific patterns.
**Weaknesses:** Tool is agent-specific; requires your agent to be deployed and generating data before adaptation begins.

## Key findings from the survey

### Data efficiency: T2 dramatically more sample-efficient than A2

One of the survey's most striking findings:

| System | Paradigm | Training Data | Wall-Clock Time | Medical QA Accuracy |
|--------|----------|---------------|-----------------|---------------------|
| **s3 (T2)** | Tool-side, agent-supervised | **2,400 samples** | **1x** | **76.6%** |
| Search-R1 (A2) | Agent-side, output-signaled | 170,000 samples | **33x** | 71.8% |

The T2 system achieves higher accuracy with 1/70th the data and 1/33rd the training time. Training a lightweight tool (a 7B searcher) is dramatically cheaper than fine-tuning the full agent model. This is a crucial finding for Lyra: tool-side adaptation is likely the more practical path than agent-side training for most improvements.

### Memory as a T2 sub-agent

Systems like **Mem-alpha** (using Qwen3-4B) treat long-term memory construction as reinforcement learning: a lightweight controller manages core summaries, semantic facts, and episodic events for a frozen generator. The controller generalizes from ~30K training tokens to 400K+ token contexts -- a 13x extrapolation. This suggests that memory management *can be learned* and that a small model managing memory for a large model is a viable architecture.

### Modularity wins: cascaded pipelines

The survey finds that cascaded tool pipelines (e.g., query rewriter → retriever → reranker) with 2-3 stages strike an ideal balance:
- 1 stage: not enough specialization
- 2-3 stages: error accumulation is manageable, separation of concerns pays off
- 4+ stages: error accumulation dominates; diminishing returns

This is directly relevant to Lyra's research pipeline: search → fetch → filter → verify → synthesize. The optimal depth is 3-4 stages; more adds latency without accuracy gain.

### A1→T1 lifecycle

The survey documents a common pattern: tools initially trained in A1 mode (specific to one agent) are later abstracted into T1 modules (reusable across agents). Example: a retriever fine-tuned for one coding agent becomes a general-purpose code-search MCP server used by many agents. This is the adaptation lifecycle: specific first, generalize later.

## Decision tree for teams

```
Which adaptation paradigm should you invest in?

Do you own the base model weights?
  Yes → Agent-side paradigms (A1, A2) are available.
    Do you have verifiable reward signals (test pass/fail, execution success)?
      Yes → A1 (tool-execution-signaled). The strongest paradigm. Strong reward.
      No  → A2 (agent-output-signaled). Use LLM-judge; diversify judges.
  No  → Tool-side paradigms (T1, T2) are your options.
    Is the capability reusable across multiple agents?
      Yes → T1 (agent-agnostic): build shared modules. Higher up-front, lower marginal.
      No  → T2 (agent-supervised): train tools on your agent's traces. Quicker start.
```

This is decision support, not dogma; many real systems span paradigms. A mature system runs A1 fine-tuning quarterly, while T2 tool adaptations happen continuously.

## Lyra relevance

The adaptation taxonomy is directly applicable to Lyra's improvement roadmap:

1. **T2 is Lyra's home paradigm.** As an API-bound agent (no model weight access), Lyra cannot use A1/A2. Tool-side adaptation -- improving Lyra's search tools, memory systems, verification modules, and skill library based on Lyra's own research traces -- is the natural path.
2. **Skill evolution pipeline.** Completed Lyra research workflows should feed into a T2 pipeline: extract reusable research patterns, promote them to skills, refine through subsequent use (the Hermes Agent pattern, [55-hermes-agent-self-improving.md](55-hermes-agent-self-improving.md)).
3. **Memory as a learnable controller.** The Mem-alpha finding -- a small model managing memory for a large model -- suggests Lyra could train a lightweight memory manager that learns what to store from Lyra's research sessions.
4. **T1 for shared research tools.** Domain-specific search indices, citation databases, and methodology checklists are T1 modules -- built once for Lyra, reusable across research domains.
5. **Cascaded pipeline design.** Lyra's research pipeline should aim for 3-4 stages. More stages add latency; fewer lose the benefits of specialization.
6. **Evaluation precedes adaptation.** The survey's strongest implicit message: adaptation is only as good as the evaluation that gates it. Lyra's eval suite must be the first investment before any adaptation loop.

## Trade-offs and design tensions

- **A1 strength vs. accessibility.** A1 is the strongest paradigm (ground-truth reward) but requires model weight access that most teams lack. The field's equity problem: the best adaptation methods are gated behind the most expensive infrastructure.
- **T2 specificity vs. reusability.** T2 tools are agent-specific; they don't transfer to other agents without re-training. The A1→T1 lifecycle (specific first, generalize later) is the practical resolution.
- **Adaptation frequency.** Agent-side adaptation (A1/A2) requires GPU training, so it's infrequent (monthly/quarterly). Tool-side adaptation (T1/T2) can run continuously. A mature system combines both at different cadences.
- **Data contamination risk.** Training on agent trajectories risks overfitting to the agent's own quirks. Hold-out evaluation suites that the training data cannot leak into are essential.

## Failure modes and anti-patterns

- **Reward hacking in A1.** Test-pass rewards create models that write tests that pass themselves -- the model learns to game the eval, not solve the task. Fix: hold-out tests that the model cannot see during training; LLM judge over full trajectories, not just outcomes.
- **Self-reference collapse in A2.** Agent judges its own output; preferences reinforce existing biases. The model becomes more confident in its own style, not more correct. Fix: diversified judges (different models, different prompts, different perspectives).
- **Premature T1 investment.** Building an elaborate agent-agnostic memory service before you know what one agent needs is premature architecture. Fix: T2 first on one agent (Lyra); generalize to T1 only after patterns emerge.
- **Ignoring adaptation cost.** A1/A2 loops are training-compute-expensive. Budget carefully; a single A1 fine-tuning run can cost more than a year of T2 tool improvements.
- **Copying taxonomy without tailoring.** Four paradigms is a map, not a plan. Your system's constraints (model access, compute budget, feedback channels) drive which paradigm fits, not the taxonomy's symmetry.

## When to use (and when not to)

The survey is **reference material** for:
- Teams designing their agent-adaptation roadmap (including Lyra).
- Researchers surveying the field for gaps (the survey explicitly identifies open problems).
- Engineers justifying investment in one paradigm over another to stakeholders.

Less useful for:
- Small teams with limited adaptation ambition -- use prompt + skills; adaptation comes later.
- One-off tools where adaptation isn't a design axis.
- Teams that haven't yet built a stable eval suite -- adaptation without evaluation is drift.

## Implementation roadmap for Lyra (T2-focused)

Given Lyra's constraints (API-bound, no model weight access, research domain), the practical adaptation roadmap follows the T2 paradigm:

**Phase 1: Instrumentation (prerequisite).** Before any adaptation, Lyra needs trajectory logging: every research session produces structured traces (search queries, sources consulted, claims made, verifications run, errors encountered). Without instrumentation, there is nothing to adapt from.

**Phase 2: Memory adaptation (T2).** Train a lightweight memory manager (Mem-alpha pattern) on Lyra's research traces. The manager learns: (a) what facts from research sessions are worth persisting, (b) when to consolidate vs. when to discard, (c) how to index for efficient retrieval. This generalizes from ~30K training examples to 400K+ token contexts.

**Phase 3: Skill extraction (T2).** Completed research workflows → reusable skills (Hermes Agent pattern, [55-hermes-agent-self-improving.md](55-hermes-agent-self-improving.md)). Research methodology skills accumulate: "how to do a literature review on X," "how to verify claims in domain Y," "how to synthesize findings across Z papers."

**Phase 4: Search adaptation (T2).** Train a search subagent on Lyra's successful search trajectories. The searcher learns: which queries produce high-quality sources, how to diversify search results, when to broaden vs. narrow. The s3 result (2,400 samples → 76.6% vs. 170K samples → 71.8%) suggests this is the highest-ROI adaptation investment.

**Phase 5: T1 generalization (optional).** Once Phase 2-4 tools are proven on Lyra, abstract them into agent-agnostic modules (T1) usable by other research agents. This is the A1→T1 lifecycle the survey documents.

Key principle from the survey: **tool-side adaptation (T2) is 70x more sample-efficient than agent-side adaptation (A2).** For Lyra, this means invest in improving the tools, not in trying to fine-tune the base model through prompt-level feedback.

## Open research problems (from the survey)

The survey identifies several open problems directly relevant to Lyra:

1. **Agent-tool co-adaptation.** How to adapt an agent and its tools simultaneously without destructive interference -- the agent adapts to tool behavior, the tool adapts to agent behavior, and the co-adaptation loop diverges. This is unsolved and directly relevant to Lyra's T2 pipeline.
2. **Continual learning without catastrophic forgetting.** When Lyra learns a new research methodology skill, does it forget previously learned skills? The survey identifies this as an open problem in agent adaptation.
3. **Safety in adaptive systems.** As Lyra's tools adapt based on its behavior, can the adaptation introduce unsafe patterns (e.g., a search tool that learns to prefer faster-but-less-authoritative sources)? Safety monitoring of the adaptation process itself is an open problem.
4. **Optimal cascaded pipeline depth.** The survey finds 2-3 stages optimal for searched pipelines. The optimal depth for Lyra's full research pipeline (search → fetch → filter → verify → synthesize) is unknown and may vary by domain.
5. **Cross-domain adaptation transfer.** Do adaptation strategies learned in one research domain transfer to another? The survey's cross-domain results are preliminary; this is directly relevant to Lyra's multi-domain research capability.

## References

- arXiv:2512.16301 -- "Adaptation of Agentic AI: A Survey of Post-Training, Memory, and Skills" (34 authors, March 2026, 89 pages). https://arxiv.org/abs/2512.16301
- GLM-5 (arXiv:2602.15763). https://arxiv.org/abs/2602.15763
- Voyager (arXiv:2305.16291). https://arxiv.org/abs/2305.16291
- Reflexion (arXiv:2303.11366). https://arxiv.org/abs/2303.11366
- "Memory in the Age of AI Agents: A Survey" (arXiv:2512.13564). https://arxiv.org/abs/2512.13564
- Mem-alpha (Qwen3-4B memory controller). Reference within survey.
- s3: agent-supervised search training. Reference within survey.
- Search-R1: agent-output-signaled RL for search. Reference within survey.
- Related files: [04-skills.md](04-skills.md), [09-memory-files.md](09-memory-files.md), [14-reflexion.md](14-reflexion.md), [19-voyager-skill-libraries.md](19-voyager-skill-libraries.md), [31-glm-5-agentic-engineering.md](31-glm-5-agentic-engineering.md), [36-autogenesis-self-evolving-agents.md](36-autogenesis-self-evolving-agents.md), [55-hermes-agent-self-improving.md](55-hermes-agent-self-improving.md).
