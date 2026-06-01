# 33 -- dnaHNet: Hierarchical Foundation Models as Agent Tools

**Definition.** dnaHNet (University of Toronto / Vector Institute / Arc Institute, arXiv:2602.10603, ICML 2026 Poster) is a tokenizer-free, autoregressive foundation model for genomic sequence learning. Its key novelty is a differentiable dynamic chunking mechanism that hierarchically compresses raw nucleotides (A, C, G, T, N) into latent tokens, producing approximately 3x inference speedup and ~3.89x better compute efficiency over Transformer baselines while matching or exceeding StripedHyena2 on zero-shot genomic benchmarks (protein variant fitness prediction, gene essentiality). The model also demonstrates emergent biological interpretability: its chunk boundaries align with real functional elements (promoters, start codons) in a fully unsupervised manner.

## Core Innovation

dnaHNet addresses the central tension in genomic sequence modeling: fixed-vocabulary tokenizers (k-mers, codons) fragment biologically meaningful units at arbitrary boundaries, while raw nucleotide-level modeling is computationally prohibitive (1M+ nucleotide sequences with quadratic attention).

**The solution -- differentiable dynamic chunking:**

```
Raw nucleotides: A C T G A T C C G A T C G A T C G A T C ...
                         |
                 +-------v--------+
                 | Dynamic Chunker |  <- Learns WHERE to split
                 | (differentiable) |    based on information density
                 +-------+--------+
                         |
        +----------------+----------------+
        |                |                |
    [chunk 1]        [chunk 2]        [chunk 3]
    "ACTGA"          "TCCGA"          "TCGATCGATC..."
    (high entropy,   (low entropy,    ...
     small chunk)     large chunk)
                         |
                 +-------v--------+
                 | Hierarchical   |  <- Chunks at level N become
                 | Stack (Level 1)|    tokens at level N+1
                 +-------+--------+
                         |
                 [progressively coarser representations]
                         |
                    Output / Prediction
```

**Why this matters:**
1. No fixed vocabulary -- biologically relevant units are discovered, not imposed.
2. Hierarchical compression yields quadratic FLOP reduction (the key to scaling).
3. Chunking boundaries are interpretable -- the model's "attention" to specific genomic regions is a direct readout of biological importance.
4. The mechanism is end-to-end differentiable -- chunking and sequence modeling train jointly.

## Architecture

```
                    Raw Nucleotide Sequence (A, C, G, T, N)
                    Length: up to 10^6 nucleotides
                                  |
                    +-------------v-------------+
                    |   Differentiable Dynamic  |
                    |   Chunking Mechanism      |
                    |   - Learns split points   |
                    |   - High-entropy regions  |
                    |     -> small chunks       |
                    |   - Low-entropy regions   |
                    |     -> large chunks       |
                    +-------------+-------------+
                                  |
                    +-------------v-------------+
                    |   Hierarchical Encoder    |
                    |   Level 1: chunk -> latent|
                    |   Level 2: coarser latent |
                    |   Level 3: global repr.   |
                    +-------------+-------------+
                                  |
                    +-------------v-------------+
                    |   Autoregressive Decoder  |
                    |   Predicts next latent(s) |
                    |   Maps back to nucleotides|
                    +-------------+-------------+
                                  |
                    +-------------v-------------+
                    |   Downstream Tasks        |
                    |   - Variant fitness (zero-|
                    |     shot, MaveDB)         |
                    |   - Gene essentiality     |
                    |     (DEG, zero-shot)      |
                    |   - Emergent interpret.   |
                    |     (codon periodicity,   |
                    |      promoter detection)  |
                    +---------------------------+
```

## Key Results -- with Numbers

| Experiment | dnaHNet | StripedHyena2 | Transformer++ | Notes |
|---|---|---|---|---|
| **Compute efficiency** (fixed FLOP: 8x10^19) | **1x (baseline)** | ~3.75x more FLOPs needed | Baseline for speed | dnaHNet achieves same performance at ~3.89x less compute |
| **Inference speed** | **>3x vs Transformer** | -- | 1x (baseline) | Speedup from hierarchical chunking |
| **Variant fitness (MaveDB, zero-shot)** | **Best at all compute budgets** | Consistently lower | Consistently lower | Spearman correlation; gap widens at higher budgets |
| **Gene essentiality (DEG, AUROC)** | **0.6050** (3,2 hierarchy) | 0.5759 (best config) | Lower | (3,2) = 2-stage recursive chunking, best configuration |
| **Parameters** | 218M | 166M | -- | dnaHNet is slightly larger but far more efficient |

**Emergent biological interpretability (B. subtilis genome):**

| Functional Region | Level-1 Selection Rate | Level-2 Selection Rate |
|---|---|---|
| **Promoters** | 35.6% | **71.5%** |
| **Start codons** | 35.1% | **81.3%** |
| **Intergenic regions** | 35.3% | **74.6%** |
| **Coding regions** | 35.8% | 48.4% |
| **Global average** | 35.8% | 51.3% |

Level-1 captures 3-base periodicity (codon structure): position-3 selection rate 58.4% vs. position-1 6.5%. Level-2 preferentially selects functional elements (promoters, start codons) -- the model discovers biologically meaningful structure without supervision.

## Methodology Critique

**Strengths:**
- Differentiable dynamic chunking is a genuine architectural innovation with clear motivation (biological sequences don't respect fixed vocabularies).
- Scaling laws are rigorously measured -- the paper doesn't just claim efficiency gains, it plots them across compute budgets.
- Emergent interpretability is validated against known biological ground truth (codon periodicity, functional element positions). This is stronger evidence of "understanding" than most model interpretability claims.
- ICML 2026 acceptance indicates peer review validation.
- The architecture is general -- tokenizer-free hierarchical chunking applies to any long-sequence domain (music, code, sensor data).

**Weaknesses:**
- Pretrained only on prokaryotic genomes -- eukaryotic generalization (introns, splicing, chromatin context) is claimed but not demonstrated.
- 218M parameters is small for a "foundation model." Scaling to billions of parameters while maintaining the chunking mechanism's efficiency is unproven.
- Zero-shot evaluation is on curated benchmarks (MaveDB, DEG) -- real clinical utility requires prospective validation that goes far beyond benchmark scores.
- The emergent interpretability is correlational, not causal -- the model attends to promoters, but does it *use* them for prediction the way a biologist would?
- No comparison against large language models prompted with nucleotide strings (GPT-4/Claude reasoning about sequences). The claim that a specialist model is necessary rests on the assumption that LLMs perform poorly here, which is not measured.

## Lyra Adoption Plan

**Phase 1 -- Specialist foundation models as MCP tools.**
Implement the "agent as dispatcher, foundation model as calculator" pattern. Lyra's research agent queries a specialist model (dnaHNet or equivalent) for domain-grounded scores, then synthesizes the response. The specialist provides correctness; Lyra provides context and explanation.

```
User: "What is the predicted fitness effect of this variant?"
Lyra: -> calls dnaHNet tool via MCP
     -> receives fitness score + confidence
     -> synthesizes: "This variant is predicted to reduce fitness by
        0.87 (confidence: 0.92), consistent with its location in a
        conserved domain."
```

**Phase 2 -- Tool quality monitoring.**
For each specialist tool Lyra integrates, maintain:
- Ground-truth evaluation scores (is the specialist actually better than the generalist?)
- Latency and cost per call
- Confidence calibration (does the reported confidence match actual accuracy?)

**Phase 3 -- Dynamic chunking for Lyra's own embeddings.**
If Lyra ever builds document-level embeddings for the research corpus, explore tokenizer-free hierarchical representations inspired by dnaHNet's chunking. This is aspirational -- not needed for current architecture.

**Phase 4 -- Interpretability as a product feature.**
Adopt dnaHNet's emergent interpretability pattern: when a model's internal representations align with domain structure, expose that alignment to users. For Lyra, this could mean showing which parts of a research paper the embedding model focused on.

## Trade-offs

| Trade-off | dnaHNet's resolution | Lyra implication |
|---|---|---|
| **Specialist vs. generalist for domain tasks** | Specialist achieves better performance at lower compute | Measure the gap before deciding; don't assume |
| **Tokenizer-free vs. fixed vocabulary** | Tokenizer-free preserves biological units | Adopt for Lyra domains where segmentation matters |
| **Interpretability vs. black-box accuracy** | Emergent interpretability is a byproduct, not a design goal | Expose interpretability when it exists; don't force it |
| **Pretraining domain vs. deployment domain** | Prokaryotic training, eukaryotic gap unknown | Validate on target domain before deploying specialist tools |
| **Model maintenance burden** | Adding a specialist model adds an ops dependency | Only integrate specialists when the accuracy gap justifies the ops cost |

## Nested References to Foundational Work

- **GPT-Rosalind** ([30-gpt-rosalind-domain-specialized.md](30-gpt-rosalind-domain-specialized.md)): the orchestrator that composes specialist models like dnaHNet via tool use.
- **RadAgent** ([28-radagent-agentic-radiology.md](28-radagent-agentic-radiology.md)): analogous agent-plus-tool decomposition for medical imaging.
- **MCP** ([07-model-context-protocol.md](07-model-context-protocol.md)): the distribution format for specialist tools like dnaHNet.
- **StripedHyena2, HyenaDNA, Evo**: prior genomic foundation models benchmarked against.
- **Tokenizer-free language models** (ByT5, MEGABYTE): same principle applied to text; dnaHNet generalizes to genomics.
- **Agentic RAG** ([25-agentic-rag.md](25-agentic-rag.md)): the retrieval pattern; dnaHNet represents the "compute, don't retrieve" alternative for sequence-structured domains.
- **Neuro-symbolic AI** ([37-neuro-symbolic-ai.md](37-neuro-symbolic-ai.md)): dnaHNet's emergent chunk boundaries as a form of learned symbolic structure.

## When to Use (and When Not To)

**Use** specialized foundation models as tools when:
- Generalist LLMs empirically underperform on the domain task (measure this -- don't assume).
- The task is genuinely sequence-structural (DNA, RNA, proteins, music, code byte-sequences, sensor streams).
- You can evaluate the specialist against domain ground truth, not just benchmark scores.
- Latency and cost of an extra tool call are acceptable for the use case.
- The specialist model is maintainable -- if it rots, the integration becomes a liability.

**Do NOT** use them when:
- The generalist already clears the performance bar -- adding a specialist is complexity for negligible gain.
- The domain lacks stable training data or evaluation suites -- the specialist's advantage is unquantifiable.
- Your team cannot maintain the additional model pipeline; operational burden outweighs capability gain.
- The domain's sequence structure doesn't benefit from tokenizer-free processing (text tokenization is a solved problem for most NLP tasks).

## References

- arXiv:2602.10603 -- "dnaHNet: A Scalable and Hierarchical Foundation Model for Genomic Sequence Learning". https://arxiv.org/abs/2602.10603
## The "Agent as Dispatcher, Foundation Model as Calculator" Pattern in Detail

The integration pattern dnaHNet exemplifies deserves explicit formalization:

```
Pattern: Agent as Dispatcher, Specialist FM as Calculator

Components:
  Dispatcher (LLM): Handles user intent, context synthesis, explanation generation.
                    Decides which specialist to query for which sub-task.
  Calculator (Specialist FM): Accepts structured input (sequence, parameters).
                              Returns structured output (score, embedding, classification).
                              Correctness is independently verifiable against ground truth.

Communication:
  Dispatcher -> Calculator: JSON/MCP call with typed parameters.
                            "sequence": "ACGT...", "task": "variant_fitness", "position": 147
  Calculator -> Dispatcher: JSON/MCP response with typed output + confidence.
                            "score": 0.87, "confidence": 0.92, "method": "zero_shot_embedding"

Trust model:
  The Calculator's outputs are trusted to the extent its evaluation benchmarks support.
  The Dispatcher's synthesis is trusted to the extent it faithfully represents Calculator outputs.
  Neither trust is blind; both are independently evaluable.

Failure modes:
  1. Dispatcher routes to wrong Calculator (sends protein sequence to nucleotide model).
     Mitigation: Calculator validates input domain; returns error on mismatch.
  2. Calculator returns low-confidence result; Dispatcher treats it as high-confidence.
     Mitigation: confidence threshold gating; require fallback on low confidence.
  3. Dispatcher hallucinates Calculator outputs that the Calculator never produced.
     Mitigation: post-hoc verification that every claim traces to a Calculator output.

Applicability to Lyra:
  Replace "Calculator = dnaHNet" with:
  - Calculator = CodeQL (static analysis)
  - Calculator = CVE database lookup (vulnerability verification)
  - Calculator = npm audit / pip audit (dependency scanning)
  - Calculator = tree-sitter (AST parsing)

  The Dispatcher is always Lyra's LLM agent.
  The Calculator is always a domain-specialized, independently evaluable module.
```

This pattern is more general than RadAgent's tool use (which is domain-specific to radiology) but less general than MCP (which doesn't prescribe the dispatcher/calculator trust split). It occupies a useful middle ground: structured enough to reason about correctness guarantees, flexible enough to apply across domains.

### Scaling Laws and What They Imply

dnaHNet's scaling analysis shows that its advantage over StripedHyena2 and Transformer++ widens at larger compute budgets. This is the opposite of what you would expect if the advantage were an artifact of small-scale experiments. The implication: **dnaHNet's architecture scales better than the alternatives, not just at 218M parameters but increasingly at larger scales.** If this trend holds at billion-parameter scales, the architecture becomes the default choice for genomic sequence modeling.

However, the paper only demonstrates scaling up to 218M parameters. The claim that the advantage *widens* with scale is based on extrapolation from existing data points, not direct measurement at larger scales. This is a standard scaling-law methodology but should be treated as a prediction, not a demonstrated fact.

- ICML 2026 Poster acceptance.
- Nguyen et al., "HyenaDNA: Long-Range Genomic Sequence Modeling at Single Nucleotide Resolution". https://arxiv.org/abs/2306.15794
- Poli et al., "StripedHyena: Moving Beyond Transformers with Hybrid Signal Processing Models".
- Yu et al., "MEGABYTE: Predicting Million-byte Sequences with Multiscale Transformers". https://arxiv.org/abs/2305.07185
- Xue et al., "ByT5: Towards a Token-Free Future with Pre-trained Byte-to-Byte Models". https://arxiv.org/abs/2105.13626
- "Introducing GPT-Rosalind for life sciences research" (OpenAI). https://openai.com/index/introducing-gpt-rosalind/
