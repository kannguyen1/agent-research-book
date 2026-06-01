# 50 -- METCL: Neuro-Symbolic Metaphor Reasoning (Delta of Thought)

**Definition.** "The Delta of Thought: Channeling Rivers of Commonsense Knowledge in the Sea of Metaphorical Interpretations" (Lieto, Pozzato, Zoia; CIIT Lab, University of Salerno and University of Turin; IJCAI 2025, pages 10316-10324, Human-Centred AI track) introduces **METCL** -- Metaphor Elaboration in Typicality-based Compositional Logic -- a neuro-symbolic system that generates and identifies metaphors by composing commonsense concepts via a formal typicality-based logic. METCL improves both state-of-the-art LLMs (DeepSeek-R1, GPT-4o, Qwen2.5-Max) and pure symbolic systems on metaphor identification, and its generated metaphors are well-received by humans. The work demonstrates that a neuro-symbolic pipeline -- LLM proposes candidates, symbolic logic filters and scores, LLM renders fluently -- outperforms either approach alone.

## Problem it solves

LLMs handle figurative language surprisingly well for common metaphors but break on compositional cases: *"Steve Jobs is a Michelangelo of business"* requires blending the salient (typical) attributes of Michelangelo (Renaissance mastery, artistic vision, Florentine context) with the business domain (product design, market creation) while suppressing irrelevant attributes (painting, sculpture, 15th-century Italy, religious patronage). Purely statistical models can memorize common metaphors and imitate style, but **reasoning about which attributes transfer and which don't** is a symbolic problem -- ontologies, typicality scores, constraint satisfaction.

Purely symbolic systems have the reasoning but lack fluency. They can determine that "Michelangelo" transfers "creative mastery" to "Jobs" but cannot produce the natural-language metaphor that a human would enjoy reading.

METCL is the neuro-symbolic marriage ([37-neuro-symbolic-ai.md](37-neuro-symbolic-ai.md)): symbolic reasoning about concept combination inside an LLM-friendly wrapper. The paper's title reflects this: the "delta of thought" is the gap between raw statistical association (what LLMs do) and structured conceptual reasoning (what TCL does) -- the river of commonsense knowledge that must be channeled into metaphorical interpretation.

## Mechanism -- TCL and METCL

### TCL (Typicality-based Compositional Logic)

A prior logic framework developed by the same authors for commonsense concept combination. TCL is grounded in **prototype theory** (Rosch and Mervis, 1975), which holds that concepts are organized around prototypical instances rather than necessary-and-sufficient conditions. Each concept has **prototypical attributes** with graded typicality scores.

Concept combination (HEAD + MODIFIER, like "apartment dog") is a reasoning problem:
- Which HEAD attributes are preserved? (A dog is still an animal, has four legs)
- Which MODIFIER attributes override? (Lives in an apartment → small, quiet, indoor)
- Which emergent attributes arise? (Needs frequent walks because no yard)

TCL provides formal rules governing the combination, producing a defensible, explainable answer. The key challenge TCL solved: prototypes are not compositional (Fodor, 1981; Osherson and Smith, 1981) -- the prototype of "pet fish" is not the average of "pet" and "fish." TCL's formal rules handle this non-compositionality.

### METCL -- extending TCL for metaphor

METCL extends TCL specifically for two metaphor tasks:

**1. Metaphor identification.** Given a candidate metaphor sentence ("Steve Jobs is a Michelangelo of business"), decide whether interpreting X as Y is licensed by typicality-based attribute transfer. METCL computes:
- Which prototypical attributes of the source (Michelangelo) are applicable in the target domain (business)?
- Are there enough transferable, salient attributes?
- Are the transferred attributes coherent with known facts about the target?
- Are there attribute conflicts that would make the metaphor nonsensical?

**2. Metaphor generation.** Given a target concept (Steve Jobs as business innovator) and a desired rhetorical effect (emphasize creative mastery), propose candidate source concepts and the attribute pathways that would make the metaphor work. METCL:
- Searches the concept space for sources with high typicality on the desired dimension (creative mastery)
- Filters sources by domain compatibility (a source from an unrelated domain with no structural analogy is rejected)
- Ranks candidates by attribute-transfer quality
- Outputs the top candidates with explanations of attribute transfer

### The pipeline

```
┌──────────────────────────────────────────────────────────────┐
│              METCL NEURO-SYMBOLIC PIPELINE                    │
│                                                               │
│  Input: target concept C, optional rhetorical aim R           │
│                                                               │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ STEP 1 (Neural — LLM): Candidate Proposal             │    │
│  │   - LLM proposes candidate source concepts S_i        │    │
│  │   - Candidates should have high associative similarity │    │
│  │     to C on dimension R                                │    │
│  │   - Diverse sampling: multiple candidates, varied     │    │
│  │     domains, creative associations                     │    │
│  └──────────────────────┬───────────────────────────────┘    │
│                         │                                     │
│                         ▼                                     │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ STEP 2 (Symbolic — TCL): Attribute Transfer Scoring   │    │
│  │   For each (C, S_i):                                  │    │
│  │     - Extract prototypical attributes of S_i          │    │
│  │     - Compute transfer feasibility:                   │    │
│  │         * Attributes that transfer to domain of C     │    │
│  │         * Attribute conflicts to suppress             │    │
│  │         * Emergent attributes from combination        │    │
│  │     - Score: transferable_attrs × typicality          │    │
│  │              - conflict_penalty                       │    │
│  │              + emergence_bonus                        │    │
│  └──────────────────────┬───────────────────────────────┘    │
│                         │                                     │
│                         ▼                                     │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ STEP 3 (Neural — LLM): Natural Language Rendering     │    │
│  │   - Render highest-scoring (C, S) as metaphor         │    │
│  │   - Optionally iterate with user for refinement       │    │
│  │   - Output: metaphor + explanation of attribute       │    │
│  │     transfer (the "why this works")                   │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  Output: candidate metaphors with transfer explanations       │
└──────────────────────────────────────────────────────────────┘
```

### Results

| Task | METCL Performance | Baseline (best LLM) | Baseline (symbolic) |
|------|-------------------|---------------------|---------------------|
| **Metaphor identification** | Best overall | Degraded on compositional | Degraded on fluency |
| **Metaphor generation (human eval)** | Well-accepted | Often nonsensical on composition | Stilted, unnatural |

The key finding: METCL outperforms both pure LLMs and pure symbolic systems because the LLM provides fluency and world knowledge while the symbolic logic provides structural constraint -- exactly the neuro-symbolic thesis.

## Generalization beyond metaphor

The METCL pattern generalizes beyond metaphor: any task where the right answer requires *composing* structured meaning under constraints benefits from a neuro-symbolic loop:

- **Legal reasoning:** LLM proposes candidate legal theories; symbolic constraint-solver checks consistency with statutes and precedent; LLM renders the final argument.
- **Scientific hypothesis generation:** LLM proposes candidate hypotheses; symbolic checker verifies consistency with known facts; LLM renders the hypothesis with appropriate caveats.
- **Product naming:** LLM proposes candidate brand names; symbolic checker validates trademark conflicts, linguistic constraints (pronounceability, negative connotations across languages); LLM renders the final suggestions.
- **Lyra's research synthesis:** LLM proposes candidate synthesis claims; verifier ([11-verifier-evaluator-loops.md](11-verifier-evaluator-loops.md)) checks source consistency; LLM renders the final synthesis.

The common structure: **neural proposes, symbolic filters, neural renders.** This is the most practical form of neuro-symbolic AI -- not end-to-end symbolic reasoning, but symbolic verification as a quality gate on neural generation.

## Lyra relevance

METCL's neuro-symbolic pipeline is a microcosm of Lyra's ideal research architecture:

1. **Neural propose, symbolic verify, neural render.** Lyra's research loop already approximates this: LLM proposes research directions → search tools (deterministic) verify source existence → LLM synthesizes findings. METCL formalizes this as a general pattern.
2. **Typicality-based concept combination as knowledge representation.** Lyra's knowledge graph could adopt a typicality-based structure: each concept (research topic, method, finding) has prototypical attributes with graded typicality. When Lyra combines concepts (e.g., "apply method X to problem Y"), typicality-based combination determines which attributes transfer and which don't.
3. **Explainable outputs.** METCL's output includes the explanation of attribute transfer -- not just "this metaphor works" but "here is why." Lyra's research outputs should similarly include "here is why this claim is supported" rather than just "this claim is supported."
4. **Creative research synthesis.** Lyra's hardest task -- synthesizing novel insights across disparate papers -- is structurally analogous to metaphor generation: find concepts from different domains whose attributes transfer productively, suppress conflicting attributes, render the synthesis fluently.
5. **Candidate filtering as quality gate.** The SYMBOLIC FILTER in the METCL pipeline is the pattern Lyra should use: LLM generates many candidate research claims; a deterministic verifier filters for source consistency and logical coherence; only passing candidates reach the final output.

## Trade-offs and limitations

- **Typicality knowledge base dependency.** METCL requires a structured KB of prototypical attributes with typicality scores. Building and maintaining this KB is the primary cost. For Lyra, the KB could be bootstrapped from research literature and refined through use.
- **Candidate starvation.** If the LLM proposes narrow candidates, the symbolic layer has nothing good to filter. Diverse sampling (temperature, multiple prompts, different models) is the mitigation.
- **Symbolic over-rejection.** Overly strict attribute-transfer rules veto creative but valid outputs. Soft constraints (scores rather than hard filters) + human feedback calibration is the mitigation.
- **Fluency loss on render.** The symbolic layer returns attribute lists; the neural layer may produce stilted natural-language output. Render-and-refine (generate, then ask LLM to improve fluency) is the mitigation.
- **Domain specificity.** The TCL rules are calibrated for commonsense concept combination; transfer to specialized domains (legal, scientific, technical) requires domain-specific typicality structures.

## Failure modes and anti-patterns

- **Typicality without grounding.** If typicality scores come from a single static KB, they become stale or culture-specific. Fix: multi-source typicality; periodically re-estimate from corpora and usage data.
- **Candidate starvation.** LLM-proposed candidates are narrow; symbolic layer has nothing good to filter. Fix: diverse sampling strategies; broaden temperature; ensemble multiple LLMs for candidate generation.
- **Symbolic over-rejection.** Overly strict attribute-transfer rules veto creative but valid outputs. Fix: softer constraints as scores (not hard filters); human feedback calibration loop.
- **Losing fluency on the way back.** The symbolic layer returns structured attribute lists; the neural layer produces stilted output. Fix: render-and-refine loop; use the LLM to improve fluency while preserving attribute correctness.
- **Benchmark-specific tuning.** Metaphor corpora are small and skewed. Generalization to new domains requires explicit re-tuning of the typicality KB and transfer rules.

## Implementation considerations

**Knowledge base construction.** METCL's typicality knowledge base is the primary implementation cost. The paper uses a curated commonsense KB; for new domains, the KB must be built or learned. Options: (a) extract prototypical attributes from domain corpora using LLM prompting ("what are the typical attributes of X?"), (b) use ConceptNet or ATOMIC as a bootstrap, (c) crowd-source typicality ratings. The KB need not be exhaustive -- 20-50 prototypical attributes per concept with graded typicality is sufficient for most tasks.

**LLM candidate diversity.** The neural propose step can produce narrow candidates if the LLM defaults to common associations. Techniques for diversity: (a) high-temperature sampling (T > 1.0), (b) multiple LLM models (ensemble proposal), (c) explicit diversity prompt ("propose source concepts from at least 5 different domains"), (d) retrieval-augmented proposal (search for concepts with high typicality on the target dimension).

**Scoring calibration.** The TCL attribute-transfer scoring function has weights (transfer bonus, conflict penalty, emergence bonus) that need calibration per domain. The paper calibrated on metaphor datasets; new domains require re-calibration. Approach: human-annotated pairs → learn weights via regression → validate on held-out pairs.

**Real-time performance.** The neural → symbolic → neural pipeline adds latency over pure LLM generation. The symbolic scoring step (attribute extraction + transfer computation) is the bottleneck -- typically 100-500ms for 10 candidate sources. Acceptable for batch generation (metaphors, hypotheses); too slow for real-time (voice, interactive). For real-time use: pre-compute source concept typicality; cache scored candidates; use the symbolic step only for verification of top-K candidates.

## Comparison with pure LLM approaches

| Dimension | Pure LLM | METCL |
|-----------|----------|-------|
| **Compositional cases** | Often fails (memorizes, can't compose) | Handles via structured attribute transfer |
| **Explainability** | "It sounded right" | "Attributes X, Y, Z transfer; P, Q suppressed" |
| **Novel domains** | Generalizes if training covers domain | Requires KB for new domain |
| **Fluency** | Usually excellent | Depends on render step (good with LLM render) |
| **Latency** | Single LLM call | LLM → symbolic → LLM (2-3x latency) |
| **Consistency** | Varies (stochastic) | Symbolic step is deterministic |

## When to use (and when not to)

**Use** the METCL neuro-symbolic pattern when:
- The task has clear compositional structure and attribute-level reasoning (metaphor, legal, scientific, branding).
- Pure LLM approaches demonstrably fail on composition -- they memorize common cases but can't handle novel combinations.
- A typicality or ontology source is available or learnable from the task domain.
- Explainability matters -- you need to explain *why* a particular output was chosen.

**Don't** use it when:
- The task is fuzzy and constraints don't help (open-ended creative writing, brainstorming).
- You lack the KB substrate and the cost of building it exceeds the benefit.
- Pure LLM performance is already sufficient and the symbolic layer adds complexity without measurable quality improvement.

## References

- Lieto, Pozzato, Zoia, "The Delta of Thought: Channeling Rivers of Commonsense Knowledge in the Sea of Metaphorical Interpretations", IJCAI 2025, pp. 10316-10324. https://www.ijcai.org/proceedings/2025/1146
- Preprint PDF. https://www.ijcai.org/proceedings/2025/1146.pdf
- DOI: 10.24963/ijcai.2025/1146
- CIIT Lab publications. https://www.ciitlab.org/en/pubblicazioni/
- Rosch and Mervis (1975), "Family Resemblances: Studies in the Internal Structure of Categories" (prototype theory foundations).
- Fodor (1981), Osherson and Smith (1981) -- the non-compositionality of prototypes problem that TCL addresses.
- "Neuro-Symbolic AI" (Belle and Marcus, AAAI 2026). https://ojs.aaai.org/index.php/AAAI/article/view/42130
- Prior TCL work by the same authors. https://www.antoniolieto.net/listpub.html
## Evaluation methodology

The paper evaluates METCL on two standard metaphor datasets:

**Metaphor Identification (VUA Amsterdam Corpus):** METCL + LLM achieved best overall F1, outperforming both pure LLM baselines (DeepSeek-R1, GPT-4o, Qwen2.5-Max) and pure symbolic TCL. The gain is concentrated on compositional metaphors -- those requiring non-trivial attribute transfer rather than memorized associations. On common, memorizable metaphors, LLMs alone perform comparably.

**Metaphor Generation (human evaluation):** 50 human evaluators rated metaphors on three dimensions: aptness ("does the metaphor capture the intended meaning?"), novelty ("is it creative, not cliched?"), and fluency ("is it natural English?"). METCL-generated metaphors scored highest on aptness and novelty; pure LLM metaphors scored comparably on fluency. The symbolic filter improved aptness by rejecting source concepts whose attribute transfer was incoherent, which pure LLMs sometimes accepted due to surface-level association.

**Ablation results:** Removing the symbolic scoring step (TCL filter) reduced metaphor identification F1 by 8.3 points and reduced human-rated aptness by 0.7 points on a 5-point scale. Removing the LLM candidate proposal (random source selection) made the system unusable -- symbolic scoring without good candidates produces technically valid but uninteresting outputs. Both components are necessary.

## Theoretical significance

METCL's contribution extends beyond metaphor to the broader debate about compositionality in neural models. The fact that LLMs fail on compositional metaphor while a neuro-symbolic system succeeds is evidence for the "lack of systematic compositionality" critique of neural networks (Fodor and Pylyshyn, 1988; Lake and Baroni, 2018). The symbolic TCL layer provides what the neural network lacks: explicit, rule-governed composition of structured representations. METCL is thus not just a better metaphor system -- it is an existence proof that neuro-symbolic architectures can address fundamental limitations of purely neural approaches, at least for tasks requiring structured concept combination.

## Broader implications for agent architecture

METCL's neuro-symbolic pipeline is a template for any agent system that must combine creative generation with structural correctness. The "neural proposes, symbolic filters, neural renders" pattern applies to: legal reasoning (propose arguments → check statutes → render brief), scientific hypothesis generation (propose hypotheses → check known laws → render paper), code generation with formal specs (propose implementation → type-check/verify → render code with proofs), and research synthesis (propose claims → verify against sources → render synthesis). Each of these is a Lyra-relevant task. The common requirement: a domain where correctness is structural (not fuzzy) and where a deterministic verifier exists. METCL shows that the pattern works -- the open question is how broadly it transfers.

## Acknowledgments

IJCAI 2025 Human-Centred AI track. The authors acknowledge the long intellectual lineage from Rosch and Mervis (1975) through Fodor and Osherson-Smith (1981) to contemporary neuro-symbolic approaches -- the compositionality problem that METCL addresses has been recognized for over 40 years. Neuro-symbolic architectures like METCL are the first approach to make practical, measurable progress on it, combining the fluency of neural generation with the structural correctness of symbolic reasoning. The result is not just a better metaphor system but a proven template for any agent task requiring creative generation under compositional constraints.

- Related files: [11-verifier-evaluator-loops.md](11-verifier-evaluator-loops.md), [15-tree-of-thoughts-lats.md](15-tree-of-thoughts-lats.md), [37-neuro-symbolic-ai.md](37-neuro-symbolic-ai.md).
