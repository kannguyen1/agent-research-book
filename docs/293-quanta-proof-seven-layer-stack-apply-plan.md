# 293 -- Quanta-Proof: Architecture of a Mathematical Formal-Proof Agent

**Anchors.** Quanta-Proof -- math / formal-proof agent integrating thinking models, tree search, PRMs, and formal verifiers ([projects/quanta-proof](../projects/quanta-proof/)). Companion: [39-ai-and-mathematics-structure](39-ai-and-mathematics-structure.md), [85-alphaevolve](85-alphaevolve.md), [97-qwen-prm](97-qwen-prm.md), [232-rl-on-reasoning-traces-scaling](232-rl-on-reasoning-traces-scaling.md), [156-heavyskill-parallel-reasoning-deliberation](156-heavyskill-parallel-reasoning-deliberation.md), [15-tree-of-thoughts-lats](15-tree-of-thoughts-lats.md), [84-swe-search-mcts](84-swe-search-mcts.md). Synthesis anchors: [225](225-agent-era-scaling-synthesis.md), [258](258-agent-protocol-stack-synthesis-2026.md), [263](263-production-agent-runtime-synthesis-2026.md), [268](268-agent-operations-synthesis-2026.md).

**One-line definition.** Quanta-Proof is the **mathematical reasoning and formal-proof agent** that layers three load-bearing primitives: a **thinking-model** base (DeepSeek-R1 or similar RL-on-reasoning-traces model) for deep mathematical reasoning, a **Process Reward Model** (Qwen-PRM or similar) for sub-step evaluation that guides tree search, and a **formal verifier bridge** (Lean, Coq, Isabelle) that serves as the bright-line truth gate -- a proof is valid if and only if the formal verifier accepts it. The architecture separates "the model generated something that looks like a proof" from "the proof is mechanically verified," making the formal verifier the single source of truth for proof validity.

---

## 1. Core Architecture

### 1.1 The Proof Generation Pipeline

```
[Theorem / Problem Statement]
        │
        ▼
[Problem Decomposition]  ← LLM decomposes into lemmas and sub-goals
        │                  Plan: {theorem, lemmas_needed, proof_strategy, expected_depth}
        │
        ▼
[Proof Search Loop]  ← for each sub-goal:
        │
        ├── [Step 1: Candidate Generation]  ← thinking model generates proof step candidates
        │
        ├── [Step 2: PRM Scoring]  ← Qwen-PRM scores each candidate step (0.0-1.0)
        │       Score reflects: correctness, progress toward goal, elegance
        │
        ├── [Step 3: Tree Search]  ← MCTS or beam search guided by PRM scores
        │       │
        │       ├── [Selection]  ← select promising partial proof to expand
        │       ├── [Expansion]  ← generate next steps from selected state
        │       ├── [Simulation]  ← roll out proof to completion (fast, approximate)
        │       ├── [PRM Evaluation]  ← evaluate new states
        │       └── [Backpropagation]  ← update node values up the tree
        │
        ├── [Step 4: Formal Verifier Check]  ← translate candidate proof to Lean/Coq/Isabelle
        │       │
        │       ├── (verifier accepts) → proof is valid → proceed to next sub-goal
        │       └── (verifier rejects) → feedback includes error location → return to Step 1
        │
        └── [Step 5: Lemma Generalization]  ← extract reusable lemmas from successful proofs
                │
                ▼
        [Lemma Library]  ← grows over time, accelerating future proofs
```

### 1.2 Formal Verifier Bridge (Lean / Coq / Isabelle)

The formal verifier bridge translates the agent's natural-language or semi-formal proofs into the formal language of an interactive theorem prover:

```
[Quanta-Proof Proof State]  ← semi-formal proof: natural language + symbolic math + structured steps
        │
        ▼
[Formalization Agent]  ← specialized model fine-tuned on proof formalization
        │                  Translates semi-formal proof → Lean/Coq/Isabelle code
        │
        ▼
[Formal Verifier Execution]  ← runs Lean/Coq/Isabelle on the formalized proof
        │
        ├── [Verifier: ACCEPT]  ← proof is mechanically verified → PROOF_VALID
        │
        └── [Verifier: REJECT]  ← proof contains an error
                │
                ▼
        [Error Localization]  ← parse verifier error messages → identify which step failed
                │
                ▼
        [Error Feedback]  ← structured feedback to the proof generator:
                {
                  "error_step": 7,
                  "error_type": "type_mismatch",
                  "error_context": "expected nat, got int",
                  "suggested_fix": "insert type coercion or change hypothesis type"
                }
                │
                ▼
        [Proof Revision]  ← proof generator revises the failing step → re-formalize → re-verify
```

**Key design decisions:**
- The formal verifier is the **single source of truth.** If the verifier accepts, the proof is valid -- no model judgment, no ensemble voting, no confidence threshold. This is the architectural primitive that distinguishes Quanta-Proof from "the model said it proved it."
- Formalization is the hardest step. Translating natural mathematical reasoning into formal proof code is a non-trivial translation problem. The formalization model is fine-tuned on a dataset of (natural proof, formal proof) pairs.
- Error feedback is structured, not raw verifier output. Raw Lean error messages are notoriously cryptic. The error localization agent parses them into actionable feedback.

### 1.3 HeavySkill Parallel-Reasoning-Deliberation

For very hard problems (Olympiad-class), Quanta-Proof uses the HeavySkill parallel-then-deliberate pattern ([156-heavyskill-parallel-reasoning-deliberation](156-heavyskill-parallel-reasoning-deliberation.md)):

```
[Hard Problem]
        │
        ▼
[Parallel Exploration Phase]  ← K independent thinking-model instances explore different approaches
        │
        ├── [Instance 1: algebraic approach]
        ├── [Instance 2: geometric approach]
        ├── [Instance 3: analytic approach]
        ├── [Instance 4: combinatorial approach]
        └── [Instance K: ...]
        │
        ▼
[Deliberation Phase]  ← a deliberation agent reviews all K approaches
        │                  Identifies: promising partial insights, dead ends, contradictions
        │
        ▼
[Integration Phase]  ← synthesize best insights from all approaches into a unified proof
        │
        ▼
[Formal Verification]  ← as always: the verifier is the truth gate
```

The parallel phase explores diverse approaches (increasing the probability that at least one finds a viable path). The deliberation phase synthesizes insights across approaches (ideas from the algebraic approach may simplify the geometric approach). The integration phase produces a single coherent proof.

---

## 2. Component Breakdown by Seven-Layer Stack

### L1 -- Foundation

Standard `harness_core/foundation/`. Permission Bridge gates external math-tool calls (Wolfram Alpha, Sympy, formal-verifier sessions). Bright-line gates: PUBLISH_PROOF (requires formal verification + human review), MODIFY_LEMMA_LIBRARY (requires formal verification that the lemma is true + that existing proofs using the lemma remain valid), EXTERNAL_COMPUTATION (math tools requiring network access).

### L2 -- Capability (Math-Optimized)

- **Pretraining (A1):** Math-finetuned base models: DeepSeek-R1 (strong reasoning traces), R1-Distill-Qwen-32B (efficient reasoning), AlphaProof/AlphaProver (formal-proof-specialized). The formalization model is fine-tuned on (natural, formal) proof pairs.
- **Test-Time Compute (A2):** Maximum TTC allocation. Proof search is unbounded in principle; in practice, bounded by a per-problem budget (iterations, wall-clock, cost). Extended thinking by default. Tree search with MCTS or beam search guided by PRM scores. HeavySkill parallel-then-deliberate for the hardest problems.
- **Trajectory Budget (A3):** Very long trajectories for hard proofs (can run for hours). The LangGraph checkpointer preserves state across long runs. Trajectory budget is configurable per problem difficulty.
- **Multi-Agent (A4):** HeavySkill team (K parallel explorers + 1 deliberation agent + 1 integration agent). Lemma-library agent (manages the growing library of proven lemmas). Formalization agent (translates natural proofs to formal code).
- **Verifier (V):** The formal verifier (Lean/Coq/Isabelle) is the primary and absolute verifier -- no model judgment can override it. The PRM ([97-qwen-prm](97-qwen-prm.md)) is a secondary, approximate verifier used during search (cheaper than full formal verification, guides search toward promising directions). Cross-channel verifier ensemble for high-stakes published proofs (additional check beyond formal verification).

### L3 -- Protocol Stack

- **MCP** ([256](256-mcp-2025-2026-evolution.md)): Lean MCP (interact with Lean prover), Coq MCP, Isabelle MCP, Sympy MCP (symbolic computation), Wolfram Alpha MCP (computational knowledge), SageMath MCP.
- **A2A** ([254](254-a2a-protocol-deep-dive.md)): Quanta-Proof exposes capabilities: `prove` (full proof generation), `verify_proof` (standalone formal verification of a provided proof), `simplify` (symbolic simplification), `solve` (computational problem solving). Consumed by Polaris (math-domain research programs) and other agents needing formal verification.
- **AGNTCY** ([255](255-agntcy-oasf-acp-deep-dive.md)): Published OASF with trust attributes: `verified-vendor`, `sandboxed` (formal verifier runs in isolated environment), `audited`.
- **SKILL.md + Marketplace** ([257](257-agent-skill-marketplace-landscape.md)): Math skills (proof tactics, lemma libraries) via argus marketplace. Vendored skills for proof strategies (induction, contradiction, case analysis, diagonalization).
- **Routines** ([252](252-routines-pattern-for-self-hosted-agents.md)): Scheduled "weekly review of unsolved problems" (re-attempt with latest models and expanded lemma library), "lemma library maintenance" (remove unused lemmas, optimize lemma search indexing).

### L4 -- Runtime (LangGraph + Tree Search)

- **LangGraph** ([259](259-langgraph-deep-dive.md)): For the proof-generation state machine: decompose → search → formalize → verify → revise → publish. Postgres checkpointer for long-running proofs.
- **MCTS Engine:** Custom implementation for tree search within LangGraph nodes. The search state is checkpointed so that long searches can be paused and resumed.
- **HeavySkill Orchestrator:** Parallel-then-deliberate pattern implemented as a LangGraph subgraph with parallel exploration nodes.

### L5 -- Security

- **Prompt-injection defense:** Less critical than for agents that read adversarial web content (Quanta-Proof primarily processes mathematical statements and proof code). Standard classifier + instruction hierarchy.
- **Supply chain security:** Vendored math skills and lemma libraries. Signed lemma libraries (cosign/Sigstore) to prevent tampering that could introduce false lemmas.
- **Isolation:** Container per proof attempt. Formal verifier runs in dedicated container. Lemma library is read-only during proof attempts (write access only during library maintenance routines).
- **Bright-line gates:** PUBLISH_PROOF (requires formal verification + human review), MODIFY_LEMMA_LIBRARY (requires formal verification that lemma is true + regression test that existing proofs remain valid).

### L6 -- Operations (Proof-Quality SRE)

- **Observability:** Per-step PRM scores, per-search-tree-node metrics (visits, value, depth), per-formal-verification attempt metrics (pass/fail, error type, fix time). Cost attribution per proof attempt.
- **Evaluation:** AIME-2024/2025 (competition math), MATH-500 (benchmark), MiniF2F (Lean formal-proof benchmark -- the gold standard for formal-proof agents), AlphaProof's open subset. Proof-validity rate (Lean-verified) as the primary SLI.
- **Durability:** LangGraph Postgres checkpointer. Long proof attempts (hours) are checkpointed so they survive restarts. PRM states and tree search states are also persisted.
- **SRE:** SLO on proof-validity (Lean-verified) ≥ 99% on attempted proofs. Quality before quantity: an unverified proof is not a proof. SLO on MiniF2F pass rate (benchmark tracking). Runbooks for: formal-verifier timeout (proof too complex → decompose into smaller lemmas), search explosion (tree grows too large → restrict branching factor, increase PRM threshold), lemma-library regression (lemma changed → re-verify all proofs that depend on it).

### L7 -- Compliance

- **EU AI Act:** Limited risk (academic/research mathematics). If used in high-stakes contexts (cryptographic proof verification, safety-critical system verification), risk tier elevates.
- **Authorship:** Clear AI-assistance disclosure when proofs are published. The human mathematician and Quanta-Proof share authorship credit.

---

## 3. Deployment Architecture

```
[Quanta-Proof Daemon]  ← manages proof queue
    │
    ├── [Proof Generator (LangGraph)]  ← decompose → search → verify
    │       │
    │       ├── [Thinking Model]  ← DeepSeek-R1 / R1-Distill-Qwen
    │       ├── [PRM (Qwen-PRM)]  ← sub-step evaluation during search
    │       ├── [MCTS Engine]  ← tree search guided by PRM scores
    │       └── [HeavySkill Orchestrator]  ← parallel-then-deliberate for hard problems
    │
    ├── [Formal Verifier Bridge]  ← proof formalization + verification
    │       ├── [Formalization Agent]  ← natural → Lean/Coq/Isabelle
    │       └── [Verifier Executor]  ← Lean/Coq/Isabelle in container
    │
    ├── [Lemma Library]  ← versioned, signed lemma database
    │
    └── [A2A Server]  ← exposes prove, verify_proof, simplify, solve
```

---

## 4. Implementation Considerations

### 4.1 The Formalization Problem

Translating natural mathematical reasoning into formal proof code is the hardest step in the pipeline. The formalization agent faces several challenges:
- **Type system mismatches.** Natural proofs often use implicit type conversions (e.g., treating a natural number as an integer) that formal systems reject. The formalization agent must insert explicit type coercions.
- **Missing lemmas.** The natural proof may rely on "obvious" intermediate results that the formal system's standard library does not contain. The agent must either prove these lemmas or find them in the lemma library.
- **Proof strategy translation.** Natural proofs use high-level strategies ("by induction on n", "by contradiction") that map to specific tactic sequences in the formal system. The formalization model is fine-tuned on (strategy, tactic_sequence) pairs.

**Mitigation strategies:**
- **Incremental formalization.** Instead of formalizing the entire proof at once, formalize one step at a time, verifying each step before proceeding to the next. This isolates errors to individual steps.
- **Lemma library growth.** Every lemma proven during formalization is added to the lemma library with its formal proof. Over time, the library covers more of the "obvious" steps that bridge natural and formal proofs.
- **Feedback loop.** When formalization fails, the error is fed back to the proof generator with structured localization. The proof generator revises the specific failing step, not the entire proof.

### 4.2 Tree Search Parameter Tuning

MCTS performance is sensitive to hyperparameters:
- **Exploration constant (c in UCB1):** Controls the exploration-exploitation tradeoff. Higher c explores more diverse proof paths; lower c exploits the most promising path. Tuned per problem domain (combinatorics benefits from higher exploration; algebra benefits from lower).
- **Rollout depth:** How far to simulate before evaluating. Shallow rollouts are cheaper but noisier; deep rollouts are more accurate but slower. Default: 3-5 steps, tuned by problem difficulty.
- **PRM threshold:** Minimum PRM score for a step to be considered viable. Higher threshold → fewer but higher-quality candidates. Lower threshold → more exploration but more noise. Tuned by problem domain.

### 4.3 Cost Management for Long-Running Proofs

Proof search is unbounded in principle. In practice, it is bounded by an Agent Contract ([305](305-agent-contracts-formal-framework.md)):
- **Budget envelope:** max_usd for the proof attempt, max_wall_clock_s, max_iterations.
- **Checkpointing:** The contract state is checkpointed with the LangGraph state. A proof that times out at iteration 500 can be resumed from iteration 500 with an extended budget.
- **Early termination heuristics:** If PRM scores have been declining for 50+ consecutive steps, or if the search tree has been expanding without finding any viable path for 100+ iterations, the proof attempt is terminated early as unlikely to succeed.

### 4.4 Integration with the Broader Math Community

Quanta-Proof's outputs are most valuable when they integrate with the mathematical community's existing workflows:
- **Lean mathlib integration.** Proven lemmas are formatted for submission to Lean's mathlib (the standard mathematical library). Community-accepted lemmas become available to all mathlib users.
- **ITP (Interactive Theorem Prover) export.** Proofs are exported in formats compatible with multiple proof assistants (Lean, Coq, Isabelle), not locked into a single system.
- **Human-readable proof generation.** The formal proof is translated back into human-readable mathematical prose for publication in journals and conference proceedings. The human-readable version includes a link to the formal verification certificate.

---

**One-line takeaway.** Quanta-Proof is the mathematical formal-proof agent whose architecture is built on the foundational distinction between "the model generated something that looks like a proof" and "the proof is mechanically verified by a formal system" -- it layers a thinking-model base (DeepSeek-R1) for deep mathematical reasoning, a Process Reward Model (Qwen-PRM) for sub-step evaluation during tree search, Monte Carlo Tree Search guided by PRM scores to explore the proof space efficiently, HeavySkill parallel-then-deliberate for Olympiad-class problems, and a formal verifier bridge (Lean/Coq/Isabelle) that serves as the absolute truth gate; the formal verifier is not advisory -- it is the bright-line distinction between a proof and a proof attempt, and every published Quanta-Proof output carries the verifier's acceptance as its certificate of validity.
