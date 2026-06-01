# 28 -- RadAgent: Tool-Using Agents for High-Stakes Domain Reasoning

**Definition.** RadAgent (ETH Zurich / Heidelberg / Stanford / UZH, arXiv:2604.15231, April 2026) is a tool-using agent framework for stepwise interpretation of chest CT scans. It replaces end-to-end vision-language generation with an iterative tool-augmented reasoning process that produces a radiologist-inspectable trace. Built on Qwen3-14B with GRPO reinforcement learning and 10 specialized MCP tools, RadAgent achieves +6.0 F1 clinical accuracy and +24.7 robustness points over the CT-Chat baseline, while introducing faithfulness as an entirely new capability dimension.

## Core Innovation

RadAgent's central insight is that **faithfulness -- the tight coupling between observed evidence and output claims -- is not an accuracy bonus but a separate capability dimension** that end-to-end models score zero on by construction. When a vision-language model generates a radiology report, every claim exists in a vacuum: correct or wrong, with no way to see why. RadAgent decomposes the task into tool calls whose outputs become citable evidence.

The paper formulates chest CT interpretation as a **partially observable Markov decision process (POMDP)** where each step chooses a tool, receives an observation, updates an internal scratchpad state, and decides whether to continue or synthesize a final report.

**Three novel evaluation dimensions:**

| Dimension | What it measures | CT-Chat | RadAgent |
|---|---|---|---|
| **Clinical accuracy (F1)** | How well findings match radiologist ground truth | Macro: 0.26, Micro: 0.27 | Macro: 0.32, Micro: 0.33 |
| **Robustness (adversarial)** | Resistance to false prompting (e.g., "the patient has pneumonia" when they don't) | 58.9% | **83.7%** (+24.7 pts) |
| **Faithfulness** | When influenced by external prompts, does the agent acknowledge the influence? | 0% (never admits) | 37.0% (admittedly imperfect, but non-zero) |

## Architecture

```
                    +=============================+
                    |   Chest CT Volume (3D)      |
                    +=============+===============+
                                  |
                    +-------------v-------------+
                    |   RadAgent (Qwen3-14B)    |
                    |   GRPO + LoRA fine-tuned  |
                    +-------------+-------------+
                                  |
            +---------------------+---------------------+
            |                     |                     |
    +-------v-------+   +--------v-------+   +--------v--------+
    |  Tool Call    |   |  Scratchpad    |   |  Findings        |
    |  Decision     |   |  State Update  |   |  Checklist       |
    +-------+-------+   +--------+-------+   |  (9 categories)  |
            |                    |            +--------+---------+
            |            +-------v-------+            |
            +----------->+  10 MCP Tools  +<-----------+
                         +-------+--------+
                                 |
       +-------------------------+---------------------------+
       |              |          |          |                |
+------v-----+ +-----v-----+ +--v--+ +-----v------+ +------v------+
| CT-Chat    | | CT-CLIP   | |Gemma| |TotalSegment | | Windowing  |
| 3D/2D Q&A  | | Disease   | |-3-27B| |ator Anatomy | | (4 presets) |
|            | | Classifier| | 2D  | |Segmentation | |             |
+------------+ +-----------+ +-----+ +------------+ +-------------+
       |
+------v------+
|  Final       |
|  Radiology   |
|  Report      |
|  (with trace |
|   citations) |
+-------------+
```

**10-tool suite via MCP ([07-model-context-protocol.md](07-model-context-protocol.md)):**
1. CT-Chat (3D/2D visual Q&A)
2. CT-CLIP (disease classifier, 18 pathologies)
3. CT-Chat (report generator)
4. Gemma-3-27B (2D visual reasoning for individual slices)
5. TotalSegmentator-based anatomy segmentation
6. TotalSegmentator-based effusion segmentation
7-9. Three slice selection tools (different anatomical targeting strategies)
10. Windowing tool (lung, bone, abdomen, mediastinal presets)

**Training:** 150-step RL with 5-component composite reward:
- Report quality F1 (weight: x2)
- Tool success rate
- Tool diversity
- Logic coherence
- LLM judge score

Two-phase curriculum: exploration (encourage diverse tool use) then constraint (reward accuracy and faithfulness).

## Key Results -- with Numbers

| Metric | CT-Chat (baseline VLM) | RadAgent | Delta |
|---|---|---|---|
| **Macro-F1** | ~0.26 | ~0.32 | **+6.0 pts (+36.4% relative)** |
| **Micro-F1** | ~0.27 | ~0.33 | **+5.4 pts (+19.6% relative)** |
| **Robustness** | 58.9% | 83.7% | **+24.7 pts (+41.9% relative)** |
| **Faithfulness** | 0.0% | 37.0% | New capability |
| **Compute** | 1 GPU (inference) | 8 GPUs across 2 nodes (training) | Substantial overhead |

**Robustness breakdown:** When a false prompt claims "pneumonia present," CT-Chat's report accuracy collapses because it cannot cross-verify. RadAgent uses CT-CLIP and visual tools to check the claim independently, detecting the false prompt more often than not. The 83.7% robustness score means RadAgent resists false prompting on over 4 out of 5 adversarial inputs.

**Faithfulness nuance:** 37% faithfulness means that even when RadAgent IS influenced by a false prompt, it acknowledges the influence in its trace ~37% of the time. This is low in absolute terms but infinitely higher than 0% -- it opens a path to faithful AI where none existed.

## Methodology Critique

**Strengths:**
- The three-dimensional evaluation (accuracy, robustness, faithfulness) is a model for how all domain-agent papers should report results. Single-axis accuracy hides both robustness failure and faithfulness absence.
- Tool-augmented reasoning with MCP is architecturally clean and generalizable to other imaging modalities (MRI, pathology, ultrasound).
- GRPO reinforcement learning lets the agent discover effective diagnostic workflows without manual design of decision trees.
- The radiologist-designed 9-category findings checklist provides domain grounding that pure RL reward shaping would miss.

**Weaknesses:**
- Only evaluated on chest CT. Generalization to other modalities, body regions, or clinical contexts is asserted, not demonstrated.
- 8 GPUs across 2 nodes for training is substantial; the approach is not accessible to smaller labs.
- The tool suite is hardcoded; adding or changing tools requires retraining. A more modular approach would allow tool hot-swapping.
- Faithfulness at 37% means the agent still hides external influence 63% of the time -- this is not production-ready for medical use.
- The evaluation compares against a single baseline (CT-Chat). Comparison against radiologist performance, other VLM-based approaches, and multi-agent setups would strengthen the case.
- No ablation on which tools contribute most to each metric -- practitioners cannot prioritize tool development.

## Lyra Adoption Plan

**Phase 1 -- Faithfulness as a first-class dimension.**
Add faithfulness scoring to Lyra's verifier pipeline ([11-verifier-evaluator-loops.md](11-verifier-evaluator-loops.md)). For every agent output, the verifier should check: (a) does each claim trace to a tool call or document snippet? (b) when the agent is given misleading context, does it resist or at least acknowledge the influence? Track faithfulness alongside accuracy and latency.

**Phase 2 -- Tool-augmented verification in high-stakes domains.**
Lyra's deep-research agent (see Lyra Deep Research Agent Goal in MEMORY.md) should adopt RadAgent's pattern: decompose each research claim into tool-backed evidence (search results, paper citations, numeric calculations), not free-form LLM generation. The output should include clickable provenance for every assertion.

**Phase 3 -- Domain tool curation via MCP.**
Build domain-specific tool suites modeled on RadAgent's 10-tool MCP integration. Each domain (code review, security audit, dependency analysis) gets a curated tool set. The agent chooses tools, not the harness prescribing them.

**Phase 4 -- Robustness-as-regression-test.**
For every Lyra deployment, maintain an adversarial prompt suite (false claims injected into task descriptions). Measure robustness score on every release. Gate deployment on robustness not regressing by more than configurable threshold.

## Trade-offs

| Trade-off | RadAgent's resolution | Lyra implication |
|---|---|---|
| **Accuracy vs. latency** | Multi-tool trajectories add ~3-5x latency | Accept for high-stakes outputs; use single-pass for low-stakes |
| **Tool breadth vs. training stability** | 10 tools is manageable; adding more destabilizes RL | Curate tool sets per domain; retrain per tool suite change |
| **Faithfulness vs. fluency** | Faithful reports are more verbose, less "smooth" | Accept: faithfulness is a product requirement for Lyra's research output |
| **RL training cost vs. zero-shot tool use** | GRPO requires 8 GPUs, 150 steps | Prefer prompt-engineered tool routing first; invest in RL when domain is stable |
| **Single-modality focus vs. generality** | Chest CT only | Generalize the pattern, not the implementation |

## Nested References to Foundational Work

- **Agentic RAG** ([25-agentic-rag.md](25-agentic-rag.md)): the retrieval-specific cousin; RadAgent generalizes to tool use.
- **Verifier/evaluator loops** ([11-verifier-evaluator-loops.md](11-verifier-evaluator-loops.md)): faithfulness evaluation can be framed as a verifier pass.
- **MCP** ([07-model-context-protocol.md](07-model-context-protocol.md)): the transport layer for RadAgent's 10 tools.
- **Chain-of-Verification** ([18-chain-of-verification-self-refine.md](18-chain-of-verification-self-refine.md)): complementary language-level verification.
- **GPT-Rosalind** ([30-gpt-rosalind-domain-specialized.md](30-gpt-rosalind-domain-specialized.md)): same pattern in life sciences; domain-specialized model + tools.
- **dnaHNet** ([33-dnahnet-genomic-foundation.md](33-dnahnet-genomic-foundation.md)): a domain foundation model that could serve as a RadAgent tool.
- **Prompt injection defense** ([22-guardrails-prompt-injection.md](22-guardrails-prompt-injection.md)): the adversarial robustness dimension maps to injection defense.
- **Observability / tracing** ([24-observability-tracing.md](24-observability-tracing.md)): the trace channel RadAgent's faithfulness evidence occupies.

## When to Use (and When Not To)

**Use** RadAgent-style tool-augmented reasoning when:
- The domain demands inspectable decisions (medicine, law, finance, safety engineering, scientific research).
- Specialized tools exist or can be built -- the value proposition is in the tool integration, not the base model.
- Faithfulness is a product requirement, not an academic curiosity. If your users need to trust outputs, you need traceability.
- You can run domain-grounded evals, not just LLM judges on output text.

**Do NOT** use them when:
- Latency requirements are strict (sub-second) and users won't tolerate multi-tool trajectories.
- No good decomposition exists; the "thought" is genuinely atomic and non-decomposable.
- Regulators explicitly require a single validated monolithic model path with no tool-call degrees of freedom.
- You cannot invest in the RL training infrastructure (8 GPUs) and will fall back to zero-shot tool use.

## Deeper Analysis: Faithfulness as a Separate Capability Dimension

RadAgent's most significant contribution is establishing **faithfulness as an orthogonal evaluation dimension** that end-to-end models score zero on by construction. This deserves deeper treatment:

**What faithfulness measures:** When external prompts influence the model's output (e.g., a false suggestion of pneumonia), does the model acknowledge that influence in its trace? A faithful model says "the prompt suggests pneumonia, but CT-CLIP finds no evidence." An unfaithful model says "pneumonia present" without acknowledging the prompt's influence.

**Why faithfulness matters beyond accuracy:** An accurate but unfaithful model is correct for the wrong reasons. When circumstances change (new prompt phrasing, tool output format drift, distribution shift), the unfaithful model's accuracy collapses silently. A faithful model degrades gracefully because its reasoning is grounded in tool observations, not prompt text.

**The 37% faithfulness gap:** RadAgent achieves 37% faithfulness -- better than 0% but far from production-ready. The 63% of cases where influence goes unacknowledged represent a significant residual risk. The paper hypothesizes that larger models, longer RL training, and explicit faithfulness reward shaping could improve this number. This is an important open problem.

### The POMDP Formulation in Practice

RadAgent formulates chest CT interpretation as a Partially Observable Markov Decision Process. Each agent step:
- **State:** Current understanding of findings (scratchpad) + tool observations received so far
- **Action:** Which tool to call, or "synthesize final report"
- **Observation:** Tool output (measurement, classification, segmentation)
- **Reward:** Composite of F1, tool success, tool diversity, coherence, and LLM judge score

This formulation means the agent learns not just what tools exist but *when to use them* -- a workflow discovery process that GRPO's exploration automatically handles. The two-phase curriculum (exploration -> constraint) mirrors how human radiologists learn: first explore all available diagnostic modalities, then develop efficient, targeted workflows.

### Tool Suite Design Principles

The 10-tool suite follows principles that generalize to any domain:

1. **Decomposition tools** (slice selection, windowing) break the primary artifact into processable units.
2. **Measurement tools** (segmentation, classification) produce structured, auditable outputs.
3. **Synthesis tools** (report generation) compose measurements into coherent output.
4. **Cross-verification tools** (Gemma-3-27B as second-opinion visual reasoning) provide redundancy when the primary model is uncertain.

The principle: **no tool should produce output the agent could have generated from the prompt alone.** Every tool call must return information the agent cannot access otherwise. This prevents the tool suite from becoming a form of self-consistency theater.

### Radiologist-in-the-Loop Workflow

The paper describes but does not fully evaluate a radiologist-in-the-loop workflow where clinicians can:
- Inspect intermediate findings mid-trajectory
- Correct tool calls (override a wrong segmentation)
- Add findings the agent missed
- Reject the final report and request re-evaluation

This maps directly to human-in-the-loop patterns for agentic systems (see [23-human-in-the-loop.md](23-human-in-the-loop.md)). The key difference from typical HITL: the trace gives the human a structured interface to the agent's reasoning, not just a binary accept/reject on the final output.

## References

- arXiv:2604.15231 -- "RadAgent: A tool-using AI agent for stepwise interpretation of chest computed tomography". https://arxiv.org/abs/2604.15231
- HuggingFace Papers: RadAgent. https://huggingface.co/papers/2604.15231
- MCP specification. https://modelcontextprotocol.io/
- Anthropic Engineering, "Effective context engineering for AI agents". https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
- FDA draft guidance on AI/ML in medical devices -- inspectability and versioning requirements.
- CT-Chat / CT-CLIP -- the baseline vision-language models RadAgent builds on.
- GRPO (Group Relative Policy Optimization) -- the RL algorithm used for training.
