# 39 -- AI and the Structure of Mathematics

**Definition.** Barkeshli, Douglas, and Freedman (Harvard CMSA, Meta FAIR, University of Maryland; arXiv:2604.06107, April 2026, 45 pages) sketch a program for AI-assisted and AI-driven mathematics, proposing that mathematics can be understood through "universal proof and structural hypergraphs" -- a lens complementary to traditional mathematical logic. They identify what capabilities AI agents must satisfy to autonomously discover novel mathematics, and argue that such agents may reveal both the holistic structure of the field and the "small ribbons conducive to human understanding."

## Problem it solves

Mathematics, unlike empirical science, has an especially clean substrate: proofs are checkable; falsehoods are falsifiable at the level of individual steps. That makes it an ideal testbed for autonomous AI reasoning -- and a domain where trust in AI can be unusually high because every claimed result is in principle verifiable. But current LLMs flail at anything beyond well-trodden undergraduate mathematics. The paper asks two questions whose answers are load-bearing for the broader agentic-AI project:

1. What *architecture* of AI system could plausibly autonomously discover substantive new mathematics?
2. What can such a system, in turn, teach us about the structure of mathematics itself?

The paper's contribution is not a technical proof but a **research program**: transforming previously fuzzy philosophical questions (how do we know which theorems matter? is mathematics discovered or invented?) into precise, graph-theoretic, and combinatorial problems that can be studied systematically. This matters for Lyra because mathematical discovery is the hardest possible test of an agent's reasoning depth, creativity, and self-evaluation.

## Mechanism -- the universal proof hypergraph

The paper models mathematics as a **directed, ordered, colored, acyclic hypergraph U** (the "universal proof hypergraph"):

- **Vertices** are propositions (theorems, lemmas, definitions).
- **Hyperedges** encode deduction rules. For instance, *modus ponens* requires two ordered inputs (A and A->B) to yield output B. The hypergraph edge encodes this n-to-1 dependency structure.
- **Colors** distinguish deduction-rule types (logical, algebraic, topological, etc.).
- **Acyclicity** guarantees foundational consistency.

A richer **"structural hypergraph" S** also includes all well-formed expressions (types, functions, values), not just provable propositions. This is the raw material from which the universal proof hypergraph is built.

```
        Structural Hypergraph S                    Universal Proof Hypergraph U
       ========================                    ============================
    All well-formed expressions                    Only proven propositions
    (types, functions, values)                     (theorems, lemmas)
              │                                            │
              │   formal definitions                       │   deduction rules
              │   (choose axioms)                          │   (hyperedge colors)
              ▼                                            ▼
    ┌──────────────────────┐                    ┌──────────────────────┐
    │  Raw combinatorial   │  ──filtering──>   │  Provable structure  │
    │  space of statements │                    │  (U is a subgraph of S)│
    └──────────────────────┘                    └──────────────────────┘
```

### Human mathematics as a narrow ribbon

A key framing: **"human mathematics H"** is a narrow ribbon within the doubly-exponentially larger space U of all provable statements. The authors hypothesize that H exhibits only **polynomial growth** (not exponential), characterized by extreme **compressibility** via nested definitions and abstractions. The vast majority of provable truths have never been, and will never be, of interest to humans -- but AI operating at scale may discover them and then must decide which are worth reporting back.

This connects to Lyra's deep-research mandate: a research agent must learn to distinguish "technically correct" from "actually interesting," a judgment that current LLMs lack.

### Theorem importance as graph-theoretic measures

The paper introduces objective metrics for theorem significance grounded in the hypergraph structure:

- **Efficiency:** The ratio of minimal proof complexity to statement length. A theorem that is short but requires a long proof is "important" -- it compresses a great deal of reasoning into a compact result.
- **Hub centrality:** A proposition that participates in many hyperedges (used in many proofs) is a structural hub.
- **Bottleneck:** A proposition through which many proof-paths must pass; removing it fractures the hypergraph.
- **Bridge:** A proposition connecting otherwise-disconnected subgraphs -- analogous to bridges between mathematical fields.

These measures give an AMD (Autonomous Mathematical Discovery) agent an objective signal for what to explore next, independent of human fashion or fundability.

### Requirements on AI agents for autonomous discovery

The paper proposes 6+ criteria that an AMD system must satisfy:

1. **Formal verification integration** -- every claimed result must be checkable in Lean, Coq, or Mizar.
2. **Retrieval and synthesis** -- the agent must search over millions of existing theorems across multiple formal libraries.
3. **Conjecture generation** -- creative proposal of candidate statements, not just verification.
4. **Internal interestingness metric** -- an objective function for ranking conjectures by significance (using the graph-theoretic measures above).
5. **Abstraction synthesis** -- discovering new definitions that compress large proof-graph regions into reusable lemmas.
6. **Pedagogical compression** -- identifying "ribbons" (human-communicable paths) through discovered structure.

### Benchmarking existing systems

The paper evaluates existing systems against these criteria using ratings from Claude Opus 4.6, Gemini 3.1 Pro, and ChatGPT 5.4 Pro:

| System | Formal verification | Retrieval | Conjecture | Abstraction | Overall |
|--------|---------------------|-----------|------------|-------------|---------|
| Minimo | Medium | Low | Low | Low | Partial |
| Fermat | High | Medium | Low | Medium | Partial |
| DreamCoder | Medium | Low | Medium | High | Partial |
| Lilo/Stitch | Medium | Low | Low | High | Partial |
| Graffiti | Low | Low | High | Low | Partial |

No existing system scores high across all criteria. The gap is clear: full-stack AMD remains aspirational.

### Discovery as reinforcement learning

The paper frames mathematical discovery as an RL problem:

- **State C_t:** The current knowledge hypergraph (proven theorems, open conjectures).
- **Actions:** Conjecture, prove (using existing theorems), abstract (define new concepts), curate (add to canonical library).
- **Reward:** Graph-theoretic measures of importance (efficiency, hub centrality, bottleneck status).

The agent traverses and expands the hypergraph. The RL framing is not merely a metaphor -- it suggests that the same RL machinery used to train reasoning models (RLVR, GRPO) could be applied to mathematical discovery with the right reward structure.

### Coarse equivalence and Platonic worlds

An intriguing concept from the paper: **coarse equivalence** (inspired by Gromov's coarse geometry) to compare different "Platonic worlds." Different formal systems (with different axiom choices, a la Godel incompleteness) produce different proof hypergraphs. Coarse equivalence asks: are these hypergraphs "the same at large scale"? If yes, then the choice of foundational system does not fundamentally alter the structure of mathematics. If no, there are genuinely *different* mathematicses reachable from different starting axioms.

### Philosophical reflection

The authors raise the epistemological question -- is mathematics discovered or invented? -- as newly tractable empirically. If AI-generated structure reveals that human mathematics is one of many possible mathematicses (differing by coarse equivalence class), the "invention" thesis gains support. If all plausible axiom choices lead to coarsely equivalent hypergraphs, the "discovery" thesis is strengthened.

## Concrete pattern -- a math-agent stack

Combining this program with harness techniques from earlier in the folder:

```
Architecture: Neuro-Symbolic Math Agent

┌──────────────────────────────────────────────────┐
│                 MATH AGENT LOOP                   │
│                                                   │
│  1. Load open problem from registry               │
│  2. Retrieve adjacent lemmas (hypergraph distance)│
│  3. Propose candidate intermediate lemmas         │
│  4. Verify each in Lean/Coq (deterministic)       │
│  5. Compose verified lemmas toward target         │
│  6. On stuck state, widen hypergraph neighborhood │
│  7. On proof found: extract "ribbon" for humans   │
│  8. Update knowledge hypergraph C_{t+1}           │
└──────────────────────────────────────────────────┘
         │                │              │
         ▼                ▼              ▼
   ┌──────────┐   ┌──────────┐   ┌──────────────┐
   │  Formal  │   │Literature│   │  Conjecture   │
   │ Verifier │   │Retrieval│   │  Generator    │
   │(Lean/Coq)│   │ (arXiv,  │   │ (neural,      │
   │          │   │ MathOver.│   │  RL-trained)  │
   └──────────┘   └──────────┘   └──────────────┘
         │                │              │
         └────────────────┼──────────────┘
                          ▼
              ┌──────────────────┐
              │ Analogy Finder   │
              │(hypergraph       │
              │ distance search) │
              └──────────────────┘
```

This is the neuro-symbolic posture ([37-neuro-symbolic-ai.md](37-neuro-symbolic-ai.md)) in its strongest natural habitat: symbolic verification is ground truth, neural generation is the heuristic.

## Lyra relevance

As a deep-research agent, Lyra's ultimate capability frontier is the ability to conduct **autonomous mathematical discovery**. The implications for Lyra's architecture are concrete:

1. **Verifier-first design.** Every Lyra research claim should, in principle, be checkable by an external verifier (not necessarily formal proof, but testable predictions, reproducible experiments, source-cited claims). The math-agent stack is the extreme case of the verifier pattern.
2. **Interestingness as a learned function.** Lyra needs to learn what constitutes a "worthwhile" research finding -- the same problem the paper formalizes via hypergraph metrics. Explicit interestingness scoring should be a Lyra sub-component.
3. **Hypergraph representations of knowledge.** Lyra's knowledge base could be modeled as a weighted hypergraph where nodes are facts/papers and edges are citation, dependency, analogy, and contradiction relations.
4. **Ribbon extraction for human collaborators.** Lyra's output should distinguish "here is the full exploration trace" from "here is the compressed human-understandable ribbon."
5. **Neuro-symbolic decomposition.** The hardest Lyra tasks (novel research claims, contradiction detection, cross-domain analogy) benefit from the neuro-symbolic split: an LLM proposes, and a deterministic verifier confirms or rejects.

## Trade-offs and limitations

- **Formal verification overhead.** Translating every claim into formal language is expensive. For Lyra, full formal verification is overkill for most tasks; light-weight verification (source check, reproducibility, consistency) suffices.
- **Hypergraph cold-start.** Building the initial knowledge hypergraph requires significant upfront work. The arXiv + MathOverflow ecosystem provides a reasonable bootstrap, but deduplication and normalization are hard.
- **RL reward shaping.** The graph-theoretic importance measures are elegant but unvalidated -- we don't know if optimizing them produces theorems humans find important. Calibration requires human feedback.
- **Philosophical uncertainty.** Coarse equivalence is a beautiful idea with no known algorithm for computing it. The philosophical payoff may remain out of reach.
- **Long horizon.** This is a research program, not a production roadmap. The timeline from "first AMD agent" to "agent that produces Nobel-prize-worthy mathematics" is years, not quarters.

## Failure modes and anti-patterns

- **LLM-only "proofs."** Plausible-sounding arguments that don't check. Fix: require every step in a verified proof assistant; treat unverified claims as conjectures, not results.
- **Benchmark gaming.** Training on formalized Olympiad problems and reporting high scores; the structure insight doesn't generalize to open problems. Fix: hold out novel problems and open conjectures.
- **Human-comprehensibility ignored.** AI proves theorems no one can read; mathematicians can't build on them. Fix: ribbon extraction as a first-class objective function.
- **Over-broad philosophical claims from narrow results.** One solved problem doesn't settle invention-vs-discovery. Fix: humility in framing; require statistical evidence across many axiom choices.
- **Attention only on proof, none on conjecture.** Choosing the right problem is half of mathematics. Research the conjecture-generation side explicitly -- it's arguably harder than proof search.

## When to use (and when not to)

**Useful** for research-program framing, for agent builders in formal-verification domains (program synthesis, hardware verification, proof engineering), and as a north-star capability target for Lyra's reasoning depth.

**Not directly operational** for commercial agent builders with short product cycles. The payoff horizon is long, and most practical agent work does not need the full formal-verification stack.

## What has been demonstrated vs. what remains aspirational

The paper is explicitly a research program, not a paper with definitive theorems. It is valuable precisely because it transforms fuzzy philosophical questions into precise graph-theoretic problems. What has been demonstrated:

- **Plausible graph-theoretic measures of theorem importance.** Efficiency (proof-complexity-to-statement-length ratio), hub centrality, and bottleneck status are well-defined and can be computed on existing formal libraries (given a formalized proof hypergraph).
- **Partial AMD systems exist.** Minimo, Fermat, DreamCoder, and others demonstrate components of the full vision -- none complete, but each a proof-of-concept for one piece.
- **RL framing is operationalizable.** The state-action-reward formulation maps cleanly onto existing RL infrastructure (RLVR, GRPO).

What remains aspirational:
- **No full AMD system exists.** No system scores high across all six criteria. The gap between partial and complete is large and may require model capabilities we don't yet have.
- **The hypergraph does not exist as a computable object.** Building the universal proof hypergraph for all of mathematics is a meta-mathematical undertaking comparable to the formalization of math itself (the Lean Mathlib project, while impressive, covers a fraction of known mathematics).
- **Interestingness metrics are unvalidated.** We don't know whether optimizing graph-theoretic measures produces theorems humans find important. Validation requires deployment and mathematician feedback -- a multi-year process.
- **Coarse equivalence is a mathematical concept with no known algorithm.** Comparing two Platonic worlds for coarse equivalence is currently a philosophical exercise, not a computational one.

The paper's enduring value is the map, not the territory. It tells us what a complete AMD system would need and gives us a language for measuring progress toward it.

## Comparison with existing math AI systems

| System | Approach | Strengths | Gaps per AMD criteria |
|--------|----------|-----------|----------------------|
| **AlphaProof** | RL + Lean formalization | Strong on proof verification (criterion 1) | No conjecture generation, no abstraction synthesis |
| **AlphaGeometry** | Neuro-symbolic (DD+AR + LLM) | Solves Olympiad geometry | Domain-specific; no retrieval over general math |
| **Minimo** | LLM + formal proof search | End-to-end formal proofs | Limited retrieval, weak conjecture |
| **DreamCoder** | Program synthesis + abstraction | Strong abstraction synthesis (criterion 5) | Limited to program-like domains |
| **Graffiti** | Symbolic conjecture generation | Strong conjecture generation (criterion 3) | No formal verification; purely symbolic |
| **Desired AMD** | All criteria combined | Full-stack mathematical agent | Does not exist yet |

## References

- arXiv:2604.06107 -- "Artificial Intelligence and the Structure of Mathematics" (Barkeshli, Douglas, Freedman; April 2026). https://arxiv.org/abs/2604.06107
- DeepMind, "AlphaProof / AlphaGeometry" blog posts. https://deepmind.google/
- Lean Mathlib. https://leanprover-community.github.io/
- Neuro-Symbolic AI survey (Belle and Marcus, AAAI 2026). https://ojs.aaai.org/index.php/AAAI/article/view/42130
- Gromov, "Geometric Group Theory" (coarse geometry foundations).
- Related files: [37-neuro-symbolic-ai.md](37-neuro-symbolic-ai.md), [11-verifier-evaluator-loops.md](11-verifier-evaluator-loops.md), [15-tree-of-thoughts-lats.md](15-tree-of-thoughts-lats.md).
