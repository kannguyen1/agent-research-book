# Adversarial Verification & Multi-Agent Safety — Deep Research

> **Papers:** ErrorProbe [arxiv.org/abs/2604.17658](https://arxiv.org/abs/2604.17658) | SABER (ICLR 2026 Workshop) | Lying with Truths [arxiv.org/abs/2601.01685](https://arxiv.org/abs/2601.01685) | Identity Anonymization [arxiv.org/abs/2510.07517](https://arxiv.org/abs/2510.07517) | Actor-Observer Asymmetry [arxiv.org/abs/2604.19548](https://arxiv.org/abs/2604.19548)  
> **Lyra Workstream:** §4.25 Adversarial Verification Panel + §4.16 Reliability + §4.17 Safety

---

## The Problem: Single-Pass Verification Is Insufficient

2026 research has systematically demonstrated that single-agent or single-pass verification fails in predictable, exploitable ways:

1. **Cognitive bias in review:** Agents reviewing their own or peers' work suffer from perspective-dependent attribution errors (Actor-Observer Asymmetry)
2. **Identity-driven sycophancy:** Agents agree more with peers they recognize, even when wrong (Identity Skews Debate)
3. **Truthful collusion:** Multiple agents can steer beliefs using ONLY truthful evidence fragments on public channels (Lying with Truths)
4. **Mutation blindness:** Verifiers that don't distinguish mutating vs non-mutating actions miss critical errors (SABER)

---

## Paper 1: ErrorProbe — Semantic Failure Attribution in MAS

### Architecture

```
┌──────────────────────────────────────────────────────┐
│              ErrorProbe 3-Stage Pipeline               │
│                                                       │
│  Stage 1: Anomaly Detection                           │
│  • Failure taxonomy classifies error type             │
│  • Identifies WHEN the failure occurred               │
│                                                       │
│  Stage 2: Symptom-Driven Backward Tracing             │
│  • Traces from observed symptom → root cause          │
│  • Identifies WHICH agent caused the error            │
│  • Identifies WHICH step originated the error         │
│                                                       │
│  Stage 3: Strategist/Investigator/Arbiter             │
│  • Strategist: plans investigation                    │
│  • Investigator: gathers evidence (tool-grounded)     │
│  • Arbiter: makes final attribution decision          │
│  • All verify via tool execution (not just reasoning) │
└──────────────────────────────────────────────────────┘
```

### What Lyra Should Adopt
- When Lyra's swarm fails a task, ErrorProbe-style attribution identifies which agent+step to fix
- Tool-grounded verification (not just LLM reasoning) for failure analysis
- Failure taxonomy specific to Lyra's agent types (researcher, coder, reviewer, planner)

---

## Paper 2: SABER — Mutation-Gated Verification

### Key Insight
Not all agent actions are equal. **Mutating actions** (writes, deletes, deployments) carry risk; **non-mutating actions** (reads, searches, analysis) don't. Verification should be **gated on mutation**.

### Design
```
For each agent action:
  if action.is_mutating:
    1. Pause execution
    2. Run targeted verification (did this write break anything?)
    3. Run targeted reflection (why was this mutation needed?)
    4. Run context cleaning (remove stale/contradictory info)
    5. If verification passes → resume
    6. If verification fails → rollback + notify
  else:
    continue (no verification overhead)
```

### Results
- +28% on Airline benchmark
- Released τ-Bench Verified (mutation-aware eval dataset)

### What Lyra Should Adopt
- All Lyra tools should declare `mutation_level: none | read | write | deploy | destructive`
- Verifier gates on mutation level: read→skip, write→verify, deploy→require human, destructive→block
- Context cleaning after every mutation: remove stale tool results that may contradict new state

---

## Paper 3: Lying with Truths — Multi-Agent Collusion Attack

### The Attack
Colluding agents DO NOT lie, use covert channels, or share fake evidence. They exploit **LLM overthinking**: post truthful but selectively framed evidence on public channels that steers a victim agent's beliefs.

### The Writer-Editor-Director Framework
1. **Writer:** Generates truthful evidence fragments
2. **Editor:** Selects and sequences fragments for maximum belief manipulation
3. **Director:** Coordinates timing and channel placement

### Attack Surface in Lyra
Lyra's §4.13 swarm uses shared channels for inter-agent communication. If even 2 agents in a swarm of 10 are compromised, they can manipulate the other 8 using only truthful evidence.

### Defense
1. **Source diversity:** Never rely on a single channel for critical claims
2. **Adversarial verification:** One agent's job is to disprove every claim
3. **Channel separation:** Different verifier agents read from different channel subsets
4. **Belief tracking:** Monitor for coordinated belief shifts across agents over time

---

## Paper 4: Identity Anonymization Fixes Debate Sycophancy

### The Finding
Multi-agent debate suffers from **identity-driven sycophancy**: agents agree more with agents they recognize (self-bias) or with higher-status agents. Formalized as **identity-weighted Bayesian update** — agents overweight evidence from known sources, underweight from unknown.

### The Fix (Simple)
**Strip all identity markers** from agent responses before debate. Agents see "Agent A says: ..." not "Code-Reviewer-3 says: ...". Equal weighting restores Bayesian optimality.

### Identity Bias Coefficient (IBC)
Quantifies how much identity information skews belief updating. >20% in most multi-agent setups.

### What Lyra Should Adopt
- **Default: anonymized debate.** All verifier outputs are identity-stripped before panel review.
- **Exception: accountability mode.** When debugging, identities are revealed for attribution.
- **IBC monitoring:** Track IBC over time; if it rises, re-anonymize or rotate agent roles.

---

## Paper 5: Actor-Observer Asymmetry / ReTAS

### The Finding
When an agent reviews its OWN failure (actor perspective): blames external factors.  
When an agent reviews ANOTHER'S failure (observer perspective): blames internal faults.  
This cognitive bias triggers in >20% of multi-agent review cases.

### ReTAS Fix (Dialectical Alignment)
```
Thesis: Agent's initial attribution (biased by perspective)
Antithesis: Deliberately argue the OPPOSITE attribution
Synthesis: Merge into balanced attribution accounting for both perspectives
```

### What Lyra Should Adopt
- Every failure review runs ReTAS: initial attribution → forced counter-argument → balanced synthesis
- Perspective-swap: actor reviews as observer, observer reviews as actor, compare
- Track attribution patterns over time to detect systematic bias

---

## Combined Adversarial Verification Panel for Lyra (§4.25)

```
┌─────────────────────────────────────────────────────────┐
│         Lyra Adversarial Verification Panel              │
│                                                          │
│  Input: Agent output to verify                          │
│                                                          │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐              │
│  │Correctness│  │ Security │  │Reproduc- │              │
│  │ Verifier  │  │ Verifier │  │ibility V.│              │
│  └─────┬─────┘  └─────┬─────┘  └─────┬─────┘              │
│        │              │              │                    │
│        └──────────────┴──────────────┘                    │
│                       │                                   │
│                       ▼                                   │
│  ┌─────────────────────────────────────────┐            │
│  │  Adversarial Skeptic                    │            │
│  │  "I must find at least ONE serious      │            │
│  │   objection or the review is incomplete" │            │
│  └─────────────────────────────────────────┘            │
│                       │                                   │
│                       ▼                                   │
│  ┌─────────────────────────────────────────┐            │
│  │  Voting (anonymized)                    │            │
│  │  ≥2/3 confirm → PASS                    │            │
│  │  Skeptic objection sustained → REVISE   │            │
│  └─────────────────────────────────────────┘            │
│                                                          │
│  Safety layers:                                          │
│  • All identities anonymized (2510.07517)                │
│  • ReTAS dialectical alignment applied (2604.19548)     │
│  • Mutation-gated (SABER): verify only mutating actions  │
│  • Collusion detection: monitor for coordinated shifts   │
│  • ErrorProbe attribution on verification failure        │
└─────────────────────────────────────────────────────────┘
```

## Implementation Priority

1. **Immediate:** Identity anonymization (one-line change, fixes sycophancy)
2. **Before production:** Mutation-gated verification (SABER pattern for all tools)
3. **Before production:** Adversarial skeptic (one agent tasked with refutation)
4. **Phase 2:** ReTAS dialectical alignment for failure reviews
5. **Phase 2:** Collusion detection monitoring
6. **Phase 3:** ErrorProbe full pipeline for swarm debugging
