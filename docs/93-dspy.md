# 93 — DSPy: Compiling Declarative LM Pipelines into Self-Improving Programs

**Paper.** Omar Khattab, Arnav Singhvi, Paridhi Maheshwari, Zhiyuan Zhang, Keshav Santhanam, Sri Vardhamanan, Saiful Haq, Ashutosh Sharma, Thomas T. Joshi, Hanna Moazam, Heather Miller, Matei Zaharia, Christopher Potts — *DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines* — **ICLR 2024** — arXiv:2310.03714 — Stanford / UC Berkeley / CMU / industry collaborators — 2023/2024.

**One-line definition.** A **programming model for LMs** that pairs declarative signatures and composable modules (Predict, ChainOfThought, ReAct, Retrieve) with **teleprompters** — optimizers that compile a pipeline from data by searching over bootstrapped demonstrations, instructions, and optionally fine-tuning small models — so that you write programs, not hand-tuned prompt strings, and the compiler derives the few-shot examples and prompt structure that maximize your metric.

## Why This Paper Matters

DSPy represents a fundamental re-framing of prompt engineering: from **artisanal craft** (tweak the prompt string, re-run, tweak again) to **compilation** (declare what each module does, specify a metric, let the optimizer find the best prompt structure and few-shot examples). This is the same transition that programming languages made from assembly to compiled high-level languages — you describe *what* you want, not *how* the LM should format its response.

The paper's thesis has proven prescient. By 2025–2026, the DSPy ecosystem (MIPROv2, evolutionary optimizers, and an expanding module library) has become the standard toolkit for production LM pipelines that need to be robust across model versions and domain shifts. When OpenAI deprecates a model or you switch from GPT-4 to Claude — update one line (`dspy.LM`), recompile, and your pipeline adapts. This is a qualitatively different maintenance model than hand-maintaining prompt templates.

The ICLR 2024 paper established the core abstractions (Signatures, Modules, Teleprompters) and proved the compilation thesis on GSM8K (25% → 82% via compiled CoT + ensemble) and HotPotQA (multi-hop retrieval compiled to beat expert-written ReAct prompts). The post-paper ecosystem (MIPRO, MIPROv2, evolutionary teleprompters) extended the optimization surface, but the core architecture remains unchanged.

## Problem It Solves

**1. Prompt brittleness across models and domains.** A prompt template hand-tuned for GPT-4 on one dataset often fails on Claude, on Llama, or on a shifted data distribution. Multi-stage systems (RAG, ReAct, multi-hop) multiply this sensitivity — if each stage's prompt is hand-tuned independently, the system's robustness is the product of fragile components.

**2. Manual prompt engineering that does not compose.** Techniques like Chain-of-Thought, ReAct, RAG, and reflection are published as *methods* but implemented as *giant string templates* copy-pasted between projects. There is no abstraction — you can't import `ChainOfThought` as a typed module. DSPy's modules are the abstraction: `dspy.ChainOfThought("question -> answer")` is a reusable, optimizable component with a well-defined interface.

**3. Unscalable "stacking."** Pipelines in early agent frameworks (LangChain-class) encode behavior through ad hoc templates, making it hard to systematically improve end-to-end quality when multiple LM calls must cooperate. If changing the retriever query in a RAG pipeline affects the answer quality, how do you optimize both jointly? DSPy's compilation treats the entire pipeline as an optimization surface — change the retriever and the answer module is re-compiled to adapt.

## Core Idea

DSPy is a **text transformation graph:**
- **Signatures** declare I/O roles (e.g., `"question, context -> answer"`) — they are the type system.
- **Modules** (CoT, ReAct, Retrieve, user-defined subclasses) replace ad hoc prompt strings and hold learnable parameters (demonstrations, LM choices).
- A **teleprompter** (optimizer) runs the program on a training set, bootstraps traces when the metric passes, optionally searches over demonstration subsets (random search, Optuna/Bayesian optimization), and optionally fine-tunes small LMs.
- Output: a **compiled** pipeline whose prompts and few-shot examples maximize the specified metric, not a one-off template.

```
┌─────────────────────────────────────────────────────────────┐
│                   DSPy COMPILATION WORKFLOW                  │
│                                                             │
│  1. WRITE PROGRAM (declarative)                             │
│     class RAG(dspy.Module):                                 │
│         def __init__(self):                                 │
│             self.retrieve = dspy.Retrieve(k=3)              │
│             self.answer = dspy.ChainOfThought("context,     │
│                                                question     │
│                                                -> answer")  │
│         def forward(self, question):                        │
│             ctx = self.retrieve(question).passages          │
│             return self.answer(context=ctx, question=q)     │
│                                                             │
│  2. SPECIFY METRIC                                          │
│     metric = dspy.evaluate.answer_exact_match               │
│                                                             │
│  3. COMPILE (teleprompter searches over demos)              │
│     teleprompter = dspy.BootstrapFewShot(metric=metric)     │
│     compiled_rag = teleprompter.compile(RAG(), trainset)    │
│                                                             │
│  4. USE (compiled prompts + demos are embedded)             │
│     result = compiled_rag("What is the capital of France?") │
└─────────────────────────────────────────────────────────────┘
```

## Mechanism (Step by Step)

### (a) Signatures: Typed LM I/O

A **signature** is a tuple of input and output fields, optionally with a natural-language instruction. Field names (e.g., `question`, `answer`, `context`, `search_query`) steer both prompt formatting and the compiler's bootstrapping:

```python
# Minimal signature — DSPy infers the instruction
qa = dspy.Predict("question -> answer")

# Explicit instruction for better initial behavior
qa = dspy.Predict("question -> answer", 
    instruction="Answer the question concisely and accurately.")

# Multi-field signature
rag = dspy.ChainOfThought("context, question -> answer, citation")
```

Signatures are the **stable interface** — they define what information flows in and out of each module. The concrete prompt text is emitted by the compiler, not hand-authored. When you change models (GPT-4 → Claude), the compiler re-emits the prompt in a format appropriate for the new model, but the signature stays the same.

**Why field names matter:** The field names (not just the types) carry semantic information. `"question -> answer"` and `"query -> response"` will produce different compiled prompts because the field names prime the LM differently and affect how bootstrapped demonstrations are formatted. The field names are part of the specification.

### (b) Modules: Composable, Optimizable Building Blocks

- **`Predict`:** The basic wrapper — stores a signature, optional LM override, and a list of demonstrations. In compile mode, it records traces for the teleprompter.
- **`ChainOfThought`:** Implements CoT by **expanding the signature** with a `rationale` field and delegating to `Predict` on the extended signature. The key design insight: CoT is just a signature transformation — add a rationale field, compile demonstrations that include rationales, and the LM learns to produce them.
- **`ReAct`:** A built-in agent loop over tools (e.g., retrieval) with a max-iteration cap. Same conceptual substrate as [13-react](13-react.md) but as a module with optimizable demonstration sets. The compiler can learn which tool invocations to demonstrate for a given task distribution.
- **`Retrieve`:** Non-LM "tool" module (ColBERTv2, Pyserini, Pinecone integrations in the paper's experiments). Retrievers are modules with signatures too — their inputs and outputs are typed, enabling the compiler to optimize the query formulation that feeds them.
- **User `Module` subclasses:** Compose these in `forward()`. Example: `RAG` = `Retrieve` then `ChainOfThought("context, question -> answer")`. The compiler optimizes both modules jointly.

### (c) Teleprompters: Optimizers Over Prompt Parameters

The **ICLR 2024 paper** defines these teleprompters:

**`BootstrapFewShot`:** Run a teacher program (default: zero-shot student) on training inputs. For each `Predict` module, collect full traces (inputs → all intermediate outputs → final output) when the pipeline satisfies the metric. Attach successful traces as demonstrations to their respective modules. This is **self-supervision of prompts** — the model teaches itself what good completions look like.

**`BootstrapFewShotWithRandomSearch`:** After bootstrapping candidate demonstrations, randomly search which subsets to keep, validated against a dev metric. This addresses the problem that not all bootstrapped demonstrations are equally helpful — some may even hurt by biasing the model toward spurious patterns.

**`BootstrapFewShotWithOptuna`:** Same as random search but using Optuna's Bayesian optimization (Tree-structured Parzen Estimator) for more sample-efficient search over demonstration subsets.

**`BootstrapFinetune`:** Turn bootstrapped traces into supervision for **fine-tuning a smaller LM** per predictor (e.g., T5-Large 770M). The teacher program supplies labels for intermediate fields (rationales, queries) even when end labels are missing — metrics like `answer_passage_match` gate ungrounded answers. This enables distillation: compile with an expensive teacher (GPT-4), fine-tune a cheap student (T5-Large), and deploy the student.

**`LabeledFewShot`:** Simple baseline — sample k labeled fields (e.g., 8) from the training set without trace bootstrapping. Useful for calibrating how much of the gain comes from bootstrapping vs. from having any examples at all.

**`Ensemble`:** Run multiple compiled program variants and reduce (e.g., majority vote). Used in both case studies to squeeze out additional points.

**MIPRO / MIPROv2 (post-paper, now in the DSPy library):** MIPRO jointly optimizes instruction text AND few-shot examples using Bayesian optimization with a surrogate model. It generates candidate instruction variants (by analyzing failure cases), constructs example pools from labeled + bootstrapped data, and searches the combinatorial space (e.g., 10 instructions × choose 5 examples from 50) efficiently. MIPROv2 typically converges in 100–300 evaluations, ~3–5× more sample-efficient than grid search.

### (d) The `compile()` Loop

1. **Candidate generation:** Find all `Predict` instances in the program graph. Propose demonstration sets by executing teachers/students on training inputs with metric filtering. Only traces that satisfy the metric are kept.
2. **Parameter optimization:** Discrete search (random, Optuna/Bayesian) over which demonstrations to keep, maximizing validation metric. OR fine-tune small LMs from accepted traces.
3. **Higher-order transforms:** Ensemble over multiple good compiled candidates. Nested bootstrapping — use an already-compiled program as teacher for a second compile pass (`bootstrap×2` in results).

### (e) Self-Improvement via Demonstration Generation

**Self-improvement in DSPy is not weight update** — it is self-supervision of prompts. Successful multi-stage trajectories on training inputs become few-shot demonstrations for every module, including intermediate fields (rationale, search queries) the developer never hand-labeled. Nested bootstrapping uses an already-compiled program as teacher for a second compile pass. Teacher-student composition lets a large, expensive compiled pipeline supervise a smaller one via `teacher=` in `BootstrapFinetune`.

## Empirical Results

### GSM8K (200 train / 300 dev / 1.3K test; GPT-3.5 unless noted)

| Program | Compilation | Dev | Test |
|---------|------------|-----|------|
| Vanilla `Predict` | None (zero-shot) | ~25% | 25.2% |
| `LabeledFewShot` | 8 labeled demos | 33.1% | — |
| `Predict` + bootstrap | Bootstrap×1 | 44.0% | — |
| `Predict` + bootstrap×2 | Nested bootstrap | 64.7% | 61.7% |
| `Predict` + bootstrap + ensemble | Bootstrap + majority | — | 61.9% |
| `ChainOfThought` | Human-written CoT demos | — | 72.4% |
| `ChainOfThought` + bootstrap | Bootstrap (no human CoT) | — | **72.9%** |
| `ChainOfThought` + bootstrap + ensemble | — | 88.3% | **81.6%** |
| `ThoughtReflection` + bootstrap | 5-chain + comparison | 83.0% | 76.0% |
| `ThoughtReflection` + ensemble | — | 86.7% | — |
| Llama2-13b-chat `ThoughtReflection` + ensemble | — | 49.0% | 46.9% |

**Key pattern:** Compiled CoT without any human-written chain-of-thought examples (72.9%) slightly beats hand-written CoT examples (72.4%). The compiler discovers effective reasoning patterns from data alone. Ensemble adds ~9 pp over the best single compiled program.

### HotPotQA (ColBERTv2, hard "bridge"-style training)

| Program | Compilation | Dev (Ans/Psg) | Test (Ans/Psg) |
|---------|------------|---------------|----------------|
| BasicMultiHop + bootstrap | Bootstrap | 48.7% / 47.0% | 39.6% / 43.8% |
| + ensemble | Ensemble | 54.7% Ans | 45.6% Ans |
| T5-Large finetune | 200 labeled + 800 unlabeled | 39.3% / 46.0% | — |
| ReAct (PaLM-540B, Yao et al.) | Hand-written | — | 27.4% EM |

**Key pattern:** A compiled DSPy program with GPT-3.5 beats hand-written ReAct prompts with PaLM-540B — a model roughly 100× larger. The compilation advantage can outweigh a massive model size gap.

### Cost-Efficiency: T5-Large

T5-Large (770M parameters) fine-tuned from bootstrapped GPT-3.5 traces achieves 39.3% answer accuracy on HotPotQA — competitive with much larger models at a fraction of the inference cost. This is the distillation pathway: compile with an expensive model, deploy with a cheap one.

## Variants and Ablations

**Program choice matters more than prompt tweaks.** Vanilla Predict (25%) → CoT (72.9%) → ThoughtReflection (76.0%) → ensemble (81.6%). Each program architecture upgrade adds significant points — more than any single prompt engineering tweak. DSPy's value is in making these architectural choices explicit and optimizable.

**Compilation strategy ranking:** `LabeledFewShot` < `BootstrapFewShot` < `BootstrapFewShot×2` < `BootstrapFewShot×2 + Ensemble`. More compilation passes and ensembling consistently help, with diminishing returns.

**Search over demonstrations:** Random search and Optuna search both outperform keeping all bootstrapped demonstrations. Not all bootstrapped traces are equally useful — selective retention is important.

**Signature reuse:** The same `"question -> answer"` signature is reused for GSM8K and HotPotQA — task adaptation is pushed into compiled demonstrations, not new string templates. This is the compilation thesis in action: the interface is stable; the implementation (prompts, demos) adapts to the data.

**Finetune vs. ICL:** T5-Large finetune trades some accuracy for massive inference cost reduction vs. proprietary chat models. For high-volume deployments, the cost-quality tradeoff favors distillation.

## Failure Modes and Limitations

**Compile cost.** Compilation is minutes to tens of minutes and requires O(thousands) of program evaluations (e.g., 10–20 trials on 150–300 validation items). MIPROv2 converges in ~100–300 evaluations but each evaluation is a full pipeline run. This is a one-time cost amortized over deployment, but it is not negligible.

**Metric specification is load-bearing.** Garbage metric → bootstrapped demos optimize the wrong thing. If your metric rewards verbosity, the compiler will produce verbose outputs. If your metric misses a critical dimension (safety, faithfulness, tool-use correctness), the compiled program will not optimize for it. Metric design is the hardest part of using DSPy effectively.

**Signature and decomposition design still require human judgment.** DSPy removes *string* anguish (hand-tuning prompt text) but not *problem factorization* anguish (how should the task be decomposed into modules?). If your `forward()` method has the wrong architecture, no amount of compilation will fix it.

**Reproducibility across retrievers/APIs.** HotPotQA results depend on the specific ColBERTv2 index and retrieval implementation. GSM8K results depend on value extraction heuristics (parsing the final numeric answer from the generated text). These dependencies are not abstracted by DSPy.

**Field-level typing is mostly strings.** The 2023 text notes this limitation explicitly — richer typed outputs (structured objects, enumerated types, constrained outputs) are future work. The post-paper ecosystem has partially addressed this with typed predictors and constrained decoding integrations.

**Ecosystem note:** Post-paper teleprompters (MIPROv2, evolutionary optimizers) may outperform the paper's random/Optuna search but add new hyperparameters and compute costs. The optimization landscape keeps expanding, and the "best" teleprompter is a moving target.

## When to Use, When Not

**Use DSPy when:**
- You have (or can cheaply get) a hundred-ish training examples and a defensible metric.
- Your pipeline has a stable graph structure (you know what modules to use and how they connect).
- You expect to iterate on models or retrievers — DSPy amortizes re-prompting across these changes.
- You want to distill large LMs or teacher pipelines into small, cheap, fine-tuned predictors.
- You need reproducibility — "LM X on task Y with program P and compiler S" is a precise specification.

**Avoid when:**
- Labels/metrics are scarce or misleading — bootstrapping from bad metrics produces bad prompts.
- The task is one-shot with no room for compilation budget — compilation is a batch process.
- Latency is dominated by compile-time exploration that can't be amortized — if you do one query per day, compilation overhead exceeds inference savings.
- The program's control flow cannot represent the true algorithm — DSPy optimizes prompt parameters, not program structure.

## Implications for Harness Engineering

DSPy occupies the **compiled prompt layer** of the agent stack — it sits between the raw LM and the agent harness:

```
┌──────────────────────────┐
│    Agent Harness          │  ← Planning, tool routing, async, state
│    (LangChain, CrewAI,    │
│     Claude Code, etc.)    │
├──────────────────────────┤
│    DSPy (compiled layer)  │  ← Optimized prompts, demos, fine-tuned LMs
│    Signatures + Modules   │
│    + Teleprompters        │
├──────────────────────────┤
│    Language Model          │  ← Raw inference
│    (GPT-4, Claude, Llama) │
└──────────────────────────┘
```

- **[42-langchain-deep-agents](42-langchain-deep-agents.md):** Harnesses own planning, tools, async. DSPy compiles the LM subgraph (prompts/small weights). They stack — compiled prompts inside a deep agent.
- **[13-react](13-react.md):** DSPy's `ReAct` module is the same tool-loop family, but metric-optimizable — not a full harness.
- **[21-llm-as-judge-trajectory-eval](21-llm-as-judge-trajectory-eval.md), [11-verifier-evaluator-loops](11-verifier-evaluator-loops.md):** Metrics from judges/verifiers map to `metric=` in teleprompters, aligning compilation with verification targets.
- **[93-dspy](93-dspy.md):** This file — ICLR-anchored mechanism and numbers.

**Positioning:** DSPy = declarative pipeline compiler. Free-form agent scaffolds = runtime orchestration. They are complementary and often combined — a compiled DSPy RAG module inside a LangChain agent that handles tool selection and state management.

## Connections to Other Work

- **ReAct (Yao et al., ICLR 2023):** Available as a DSPy module; the compiler can optimize its demonstrations.
- **RAG/ColBERT:** Retrieval modules in DSPy; the compiler optimizes query formulation for retrieval.
- **Chain-of-Thought (Wei et al., NeurIPS 2022):** Available as `dspy.ChainOfThought`; the compiler discovers effective reasoning patterns from data.
- **Self-consistency (Wang et al., ICLR 2023):** Available as `dspy.Ensemble` — program-level self-consistency.
- **Prompt optimization literature:** The paper positions DSPy as a compiler, not a prompt optimizer — the distinction is that DSPy optimizes the entire pipeline end-to-end, not individual prompts in isolation.

## Key Takeaways

1. **Signatures + modules** replace ad hoc templates with a reusable, optimizable interface. You write programs, not prompt strings.
2. **Teleprompters** (bootstrap, random/Optuna search, fine-tune, ensemble, MIPRO) implement actual compilation to few-shot prompts or weights.
3. **Compiled CoT matches hand-written CoT** on GSM8K (72.9% vs. 72.4%) — the compiler discovers effective reasoning patterns without human-written chain-of-thought examples.
4. **Compiled GPT-3.5 beats hand-prompted PaLM-540B** on HotPotQA — compilation advantage can outweigh a ~100× model size gap.
5. **The research agenda is reproducible comparisons:** "LM X on task Y with program P and compiler S" — not inscrutable prompt blobs.

## References

- Khattab, O. et al. (2024). *DSPy: Compiling Declarative Language Model Calls into Self-Improving Pipelines.* ICLR 2024. arXiv:2310.03714.
- Cobbe et al. *GSM8K.*
- Yang et al. *HotPotQA.*
- Yao et al. *ReAct* (tool-using agents, ICLR 2023).
- Wei et al.; Wang et al. (building blocks for CoT / self-consistency in modules).
- Project code: <https://github.com/stanfordnlp/dspy> (framework evolved significantly post-ICLR).
- MIPROv2: <https://www.comet.com/site/blog/mipro-optimization/> (post-paper optimizer architecture).
