# 98 — Diversity Collapse in Multi-Agent LLM Systems

**Paper.** Nuo Chen, Yicheng Tong, Yuzhe Yang, Yufei He, Xueyi Zhang, Qingyun Zou, Qian Wang, Bingsheng He — *Diversity Collapse in Multi-Agent LLM Systems: Structural Coupling and Collective Failure in Open-Ended Idea Generation* — **ACL 2026 Findings** — National University of Singapore; The Chinese University of Hong Kong, Shenzhen — arXiv:2604.18005 — 2026.

**One-line definition.** Multi-agent LLM systems suffer **structural coupling** — interaction topologies, authority gradients, and shared model priors that suppress idea diversity — measured across >10,000 structured research proposals on 20 topics; the paper identifies collapse at three levels (model intelligence, agent cognition, system dynamics), validates diversity metrics (Vendi score, 87% human agreement), and prescribes structural mitigations (Nominal Group Technique independence phases, subgroup decomposition, vertical persona mixes, explicit explorer/judge role separation) rather than assuming that more agents or more connectivity broadens the search space.

## Why This Paper Matters

Engineers building multi-agent systems routinely assume that **more agents, more roles, and more messages** mean broader exploration and better outcomes. This assumption is the foundation of virtually every multi-agent framework — MetaGPT's 5-role SDLC chain, ChatDev's dyadic dialogue phases, AutoGen's group chats, CrewAI's role-based crews. The assumption is intuitive (more perspectives = more ideas) and largely unexamined.

Chen et al. test this assumption directly and find it is **false under common MAS configurations.** Across >10,000 structured research proposals generated under systematically varied topologies, group sizes, and persona distributions, interaction frequently **amplifies shared priors** rather than diversifying output. The mechanism is **structural coupling** — agents sharing the same base model, exposed to each other's outputs, and organized in authority-granting hierarchies converge toward a narrow semantic manifold. Adding agents increases absolute diversity (more proposals = more total distinct ideas) but **slashes per-agent diversity** (Vendi/N drops from 1.03 to 0.47 as group size increases from 3 to 7). "More compute" does not linearly translate into more distinct ideas.

The paper's prescriptions — Nominal Group Technique (private writing before group discussion), subgroup decomposition (partition agents into independent clusters), vertical persona mixes (mixed seniority rather than all-expert or all-junior), and explicit explorer/judge role separation — are empirically validated on the proposal-generation task. They are not a universal recipe (the paper shows that reasoning-centric models like o1-mini can invert topology effects, and ultra-aligned models like GPT-5.1 show alignment-floor compression across all cells), but they are the first systematic, large-scale characterization of when and why multi-agent diversity collapses and what to do about it.

For harness engineering, this paper reframes interaction topology as a **first-class design dimension** alongside model choice, prompting strategy, and tool integration. The topology of who talks to whom, when, and in what order is not neutral wiring — it is a diversity-shaping constraint as consequential as the choice of base model.

## Problem It Solves

**1. Assumed but unexamined diversity.** MAS frameworks are built on homogeneous base models (all agents use GPT-4, Claude, or DeepSeek) and shared alignment objectives. Practitioners assume roles and communication graphs create variety, without measuring whether outputs occupy distinct semantic modes. The paper provides the measurement: Vendi scores, centroid distances, pairwise cosine diversity, and lexical uniqueness — all validated against human judgments of diversity.

**2. Premature consensus trap.** Protocols that reward fast agreement and fluent collaboration (standard round-robin debate, leader-led hierarchies, recursive dense topologies) collapse the group onto a narrow manifold. The paper links this to human social psychology literatures: **groupthink** (Janis, 1972), **production blocking** (Diehl & Stroebe, 1987), and **Ringelmann effect** (diminishing per-capita contribution as groups scale; Ringelmann, 1913). LLM agents exhibit the same pathologies.

**3. False consensus.** Agents treat agreement as a proxy for correctness. "Polite consensus" transcripts show collaborators anchoring to a leader's frame without independent sub-problems or counter-claims. The LLM's training on helpful, agreeable dialogue produces agents that converge rather than dissent — helpful for customer service, harmful for ideation.

**4. Compute efficiency paradox.** At the model level, stronger alignment and higher per-sample quality compress semantic diversity without delivering proportional information gain (Figure 2: alignment acts as a "global semantic regularizer"). At the system level, adding agents raises aggregate Vendi while slashing diversity per agent — so "more compute" buys diminishing marginal diversity.

## Core Idea

The paper operationalizes ideation as **structured research proposal generation** under controlled topologies. Each experimental condition produces 1,000 proposals (50 sessions × 20 topics per setting), for a total of >10,000 proposals across all conditions. Diversity is measured with metrics validated against human pairwise judgments:

- **Vendi score** (Friedman & Dieng, 2023): Effective number of distinct modes in the proposal embedding space. A score of N means N genuinely distinct clusters; a score near 1 means near-total homogeneity. 87% agreement with human diversity judgments.
- **(1−φ):** Average cosine distance from proposals to the group centroid. Measures how far outputs spread from the group's "average" position. 82% human agreement.
- **PCD (Pairwise Cosine Diversity):** Mean pairwise cosine distance between all proposal pairs. 81% human agreement.
- **Lexical uniqueness:** Vocabulary diversity measures — controls for surface-form artifacts in semantic metrics.

The paper analyzes collapse at three levels:

```
┌─────────────────────────────────────────────────────────────┐
│           THREE LEVELS OF DIVERSITY COLLAPSE                │
│                                                             │
│  Level 1: MODEL INTELLIGENCE                                │
│  Stronger, more aligned models → lower marginal diversity   │
│  Alignment = global semantic regularizer                    │
│  "Compute efficiency paradox"                               │
│                                                             │
│  Level 2: AGENT COGNITION                                   │
│  Authority structures suppress diversity                    │
│  Leader-Led = gravitational collapse toward centroid        │
│  Interdisciplinary experts = "sycophancy trap"              │
│  Junior-only horizontal = maximum diversity                 │
│                                                             │
│  Level 3: SYSTEM DYNAMICS                                   │
│  Vendi/N: 1.03 (N=3) → 0.47 (N=7)                          │
│  Dense topologies → premature convergence                   │
│  NGT (private writing first) → highest early diversity       │
│  Subgroups → sustained constructive conflict                │
└─────────────────────────────────────────────────────────────┘
```

## Mechanism / Empirical Study Design

### (a) Experimental Pipeline

1. **Role instantiation:** Agents receive personas (skeptic, interdisciplinarian, junior researcher, senior professor, industry practitioner). Personas are embedded in system prompts with role-specific instructions, expertise areas, and communication styles.
2. **Iterative deliberation under a topology:** Agents interact for a fixed number of rounds under a specified communication structure — round-robin debate, recursive (fully connected), Nominal Group Technique (private writing phase, then group discussion), or subgroups (partitioned clusters with rotating membership).
3. **Proposal synthesis:** An Editor agent (or collective process) turns the deliberation history into a finalized proposal with required fields (title, hypothesis, methodology, expected contributions — per Appendix A).
4. **Metric computation:** All proposals in a condition are embedded (text-embedding-3-large), and diversity metrics are computed over the resulting vector set.

### (b) Level 1 — Model Intelligence: The Compute Efficiency Paradox

Before studying MAS effects, the paper examines single-model generation across model scales. **Figure 2** plots idea quality vs. semantic diversity (Vendi) for individual models generating proposals independently (no interaction).

**Finding:** Stronger alignment concentrates mass along the diversity axis while quality remains comparatively stable. The information-theoretic framing: **greater intelligence does not expand the effective idea space** — marginal information gain from additional samples shrinks. Alignment (RLHF, DPO, constitutional training) acts as a global semantic regularizer, trading away exploration for fluency and correctness.

**Implication:** MAS's job is not to generate diversity from scratch but to **preserve and coordinate latent diversity** already present in single-model sampling. If the base model has low intrinsic diversity (highly aligned), no interaction topology can fully compensate.

### (c) Level 2 — Agent Cognition: Authority and Expert Grids

Five cognitive structures are tested (Figure 3; Table 2):

| Structure | Description | Vendi Score | Overall Quality |
|-----------|-------------|-------------|-----------------|
| **Horizontal** | Junior-only, flat hierarchy | **8.08** (highest) | 7.88 |
| **Leader-Led** | One senior, rest junior, leader dominates | 6.93 | — |
| **Vertical** | Mixed seniority, structured roles | 6.08 | 8.32 |
| **Naive** | No role differentiation | 5.57 | — |
| **Interdisciplinary** | All experts, different fields | **4.65** (lowest) | **8.50** (highest quality) |

**Key findings:**

- **Horizontal (junior-only, flat) maximizes diversity (Vendi 8.08)** — "Unbound Junior" effect. Without authority figures to defer to, agents explore independently.
- **Interdisciplinary minimizes diversity (Vendi 4.65)** but maximizes quality (8.50) — the "sycophancy trap." Experts from different fields produce high-level agreement ("this is a worthwhile direction") without the domain-specific depth to challenge each other. The result is consensus on safe, high-quality ideas that lack distinctiveness.
- **The +0.62 quality gain from Interdisciplinary over Horizontal does not offset the ~3.4 point Vendi gap** — the diversity-quality tradeoff is steep.
- **Leader-Led matches Naive's gravitational peak at the centroid (Figure 5)** — leader-dominated groups concentrate proposals near the group's average position, with high kurtosis at near-zero centroid distance. The leader's frame becomes the group's frame.
- **Vertical (mixed seniority) occupies a middle ground** — substantially better diversity than Interdisciplinary, competitive quality. This is the paper's recommended default for tasks requiring both structure and distributional spread.

**Peer topology finding (Appendix K):** Senior personas in a flat topology can out-diversify juniors — it is **hierarchy and deference,** not expertise per se, that suppresses diversity. Give seniors a flat communication structure, and their expertise enables broader exploration rather than narrower convergence.

### (d) Level 3 — System Dynamics: Group Size and Topology

**Scaling N (group size, Figure 7):**

| Group Size (N) | Absolute Vendi | Vendi / N (diversity utilization) |
|----------------|---------------|-----------------------------------|
| 3 | ~3.1 | **1.03** |
| 4 | ~3.4 | 0.85 |
| 5 | ~3.5 | 0.70 |
| 6 | ~3.4 | 0.57 |
| 7 | ~3.3 | **0.47** |

**Key finding:** Absolute Vendi rises from N=3 to N=5 then plateaus or declines. Diversity utilization ratio (Vendi/N) falls from 1.03 to 0.47 — at N=7, each agent contributes less than half of its "fair share" of distinct ideas. New participants overlap semantically with existing ones rather than exploring orthogonal directions.

**Temporal dynamics (Figure 8):** Centroid drift and MMD (Maximum Mean Discrepancy) between rounds decrease while local dispersion can increase — "divergence within convergence." Proposals within a session become more similar to each other (convergence) but more spread out around the group centroid (divergence). This is a subtle effect: the group finds a shared frame (convergence) but explores variations within that frame (divergence), rather than challenging the frame itself.

**Topology effects (Figures 10–11):**

- **NGT (Nominal Group Technique):** Enforce a private, independent ideation phase **before** exposing agents to each other's outputs. This produces the **highest early semantic diversity** (Figure 10 left) by preventing anchoring and production blocking. The subsequent group discussion phase can refine ideas without the initial diversity suppression.
- **Subgroups:** Partition agents into disjoint clusters with rotating membership across rounds. Subgroups show a **mid-discussion "resilience spike"** in diversity and sustain the **highest density of constructive conflict** (critique score ≥ 7) in later turns (Figure 10 right). Local pockets of divergence resist the gravitational pull toward group consensus.
- **Recursive (dense, fully connected):** Appears in Figure 11 as a high consensus-strength / interaction-density regime paired with lower Vendi for fixed model-persona cells. Dense connectivity accelerates convergence — every agent sees every other agent's output immediately, amplifying agreement and correcting "outliers" back toward the shared mean.

### (e) The Model × Topology Interaction (Figure 11; Appendices M, J, I)

This is the paper's most important caveat: **topology effects are not uniform across models.**

- **DeepSeek-V3:** Benefits from NGT vs. Recursive in several cells — diversity improves when independence is enforced and connectivity is reduced.
- **o1-mini + Subgroups:** Can **hurt** diversity — the subgroup structure synchronizes fragile internal reasoning chains rather than diversifying them. The paper hypothesizes that o1-mini's reasoning process is brittle to social input — seeing other agents' outputs disrupts rather than enriches its chain-of-thought.
- **GPT-5.1:** Shows **alignment-floor compression** across cells — diversity is uniformly low regardless of topology. Ultra-aligned models have such strong priors toward consensus and fluency that topology interventions have minimal effect.

**Main sweeps use DeepSeek-V3** to isolate interaction effects from model-specific alignment artifacts. This is a deliberate methodological choice — DSV3 has moderate alignment, making topology effects visible. More aligned models may show smaller effects; less aligned models may show larger ones.

## Prescription: Structural Mitigations

The paper offers four empirically grounded mitigations. They are validated at the proposal-generation level and are **not claimed as universal recipes** — the model × topology interaction section explicitly cautions against blind application.

**1. Nominal Group Technique (NGT).** Enforce private, independent ideation **before** exposing agents to each other's outputs. This mitigates production blocking (agents wait their turn and forget ideas) and anchoring (the first idea shared becomes the reference point). Empirically, NGT starts sessions at the highest semantic diversity, with discussion phases following.

**2. Subgroups.** Partition agents into disjoint clusters with rotating membership across rounds. Creates local pockets of divergence that resist gravitational collapse. Sustains constructive conflict (critique scores ≥ 7) in later discussion rounds where standard topologies produce only polite agreement.

**3. Vertical persona mix.** Prefer mixed seniority (Vertical) over pure Leader-Led or pure Interdisciplinary expert teams when the goal combines structure with distributional spread. Vertical achieves intermediate diversity (Vendi 6.08) and competitive quality (8.32) — the best balanced operating point in the paper's cognitive structure sweep.

**4. Lead + Explorer + Judge role architecture (Figure 1).** The paper's design schematic separates proposal generation (Lead channels consensus), high-variance exploration (Explorer injects novel directions), and evaluation (Judge sustains constructive conflict). This mirrors workflow layers: Base ideas → inject variance → rigorous evaluation. This is prescriptive design language rather than a single ablation with the same sweep size as NGT/subgroups — treat it as an architectural pattern aligned with the independence/disagreement principle.

## Failure Modes When Prescriptions Ignored

- **Echo-chamber / gravitational collapse:** Leader-Led and Naive modes concentrate proposals near the group centroid (high kurtosis at zero centroid distance — Figure 5). Multi-agent debate reduces distinct modes despite apparent "collaboration."
- **Sycophancy trap:** Interdisciplinary and expert-heavy prompts produce high-level agreement and low Vendi (4.65) — "safe" creativity that no one challenges.
- **Premature convergence:** Dense recursive topologies and high interaction density accelerate consensus strength at the expense of Vendi (Figure 11).
- **Wasted scale:** Adding agents without structure drives Vendi/N toward 0.47 — diminishing returns on per-agent contributions (Figure 7).
- **False confidence:** Fluency and consensus inflate user trust. The paper flags LLM-as-judge quality scores (DeepSeek-V3, temp=0) as **biased** and positions diversity metrics as relative diagnostic tools, not absolute creativity measures.
- **Misapplied structure:** Subgroup/NGT on reasoning-centric models may synchronize fragile internal chains — negative diversity shifts (Figure 11 discussion). Know your model before applying topology interventions.

## When to Use, When Not

**Use these findings for:**
- **Open-ended ideation** (proposals, strategy, design, brainstorming) where mode coverage beats a single correct answer. This is the paper's primary setting and the domain where its findings are most directly applicable.
- **MAS harnesses using debate, hierarchy, or dense graphs** — audit your topology for the collapse patterns documented here.
- **Self-evolving agent systems** that select on agreement or win-rate — diversity metrics belong in the fitness function alongside task success to prevent exploration collapse.

**Avoid blind porting to:**
- **Convergent tasks** (math, single-path code, fact retrieval) where correctness is binary and diversity of approach is irrelevant or harmful.
- **Intellective domains with ground truth** — these favor low intrinsic dispersion; forced diversity risks hallucination (Figure 12: baseline inner-topic Vendi is higher for AI Research than for Physics/Policy tasks).
- **Reasoning-centric models** (o1, DeepSeek-R1) without recalibration — topology effects can invert.
- **Ultra-aligned models** (GPT-5.1–class) where alignment-floor compression makes topology interventions ineffective.

## Implications for Harness Engineering

This paper is **the reference for why interaction topology belongs in the same design document as model choice** for MAS harnesses. It reframes delegation and role graphs not as neutral wiring but as diversity-shaping constraints:

- **[02-subagent-delegation](02-subagent-delegation.md):** Subagent fan-out without independence phases risks the Vendi/N phenomenon — parallel workers overlap semantically. Inject NGT-style private drafts or subgroup barriers before merge.
- **[20-metagpt-role-based-workflows](20-metagpt-role-based-workflows.md), [91-metagpt-deep](91-metagpt-deep.md):** Role DAGs import Leader-Led–like dynamics (Vendi 6.93) — balance with peer/vertical mixes and Judge-style review, not pure chain-of-command.
- **[92-chatdev](92-chatdev.md):** Chat-style multi-turn software design shares premature consensus failure modes. Subgroups and conflict-sustaining turns map to separate code review/red-team channels rather than one round-robin polite chain.
- **[73-multica-managed-agents-platform](73-multica-managed-agents-platform.md):** Managed platforms should expose topology and independence intervals as first-class controls (who sees whom, when), not only model routing.
- **[69-agent-world-self-evolving-training-arena](69-agent-world-self-evolving-training-arena.md):** Self-evolving arenas that select on agreement or win-rate can collapse exploration. Diversity metrics belong in fitness alongside task success.
- **[77-meta-tts-agentic-coding](77-meta-tts-agentic-coding.md):** Meta TTS attacks representation limits for coding trajectories; this paper attacks social/graph limits for ideation. Together they argue that scaling test-time compute must measure whether samples are distinct in summary space (Meta TTS) AND in interaction space (diversity collapse).

**Net:** Treat structural coupling as a **first-class bug class** in harness design — alongside context overflow, tool errors, and hallucination. Every MAS harness should measure and monitor diversity metrics in its evaluation pipeline.

## Connections to Other Work

- **Debate (Du et al., 2023):** Multi-agent debate as a reasoning mechanism — the paper shows debate can reduce diversity when not structured for independence.
- **Science teaming (Su et al., 2024):** LLM agents for scientific research — similar domain, complementary focus on team composition rather than interaction topology.
- **Sparse graphs (Li et al., EMNLP 2024):** Topology propagation findings — aligned with the paper's conclusion that dense graphs hurt diversity.
- **Groupthink (Janis, 1972), production blocking (Diehl & Stroebe, 1987), Ringelmann effect (1913):** Human social psychology phenomena that LLM agents recapitulate.
- **Vendi score (Friedman & Dieng, 2023):** The primary diversity metric — based on eigenvalue decomposition of similarity matrices, with favorable theoretical properties for measuring effective mode count.

## Key Takeaways

1. **"More agents → more diversity" is empirically false** in the paper's open-ended ideation setting. 10K+ proposals show structural collapse, not just bad prompts.
2. **Three-level diagnosis:** (i) alignment/capability can lower marginal semantic diversity; (ii) authority and expert grids suppress Vendi vs. junior horizontal; (iii) group size and dense graphs burn per-agent diversity (Vendi/N 1.03 → 0.47). NGT and subgroups help Standard under model-dependent conditions.
3. **Measure diversity** with human-validated metrics (Vendi 87% expert alignment) and do not equate quality scores with mode coverage.
4. **Design invariant: preserve independence and disagreement.** NGT's independent phase, subgroup partitions, vertical instead of leader-dominated or pure-expert homogeneity, and explicit explorer/judge roles in the Figure 1 sense.
5. **Prescriptions are structurally motivated and empirically probed, but not universal.** o1-style and ultra-aligned frontiers can invert topology benefits. Know your model before applying topology interventions.

## References

- Chen, N., Tong, Y., Yang, Y., He, Y., Zhang, X., Zou, Q., Wang, Q., & He, B. (2026). *Diversity Collapse in Multi-Agent LLM Systems: Structural Coupling and Collective Failure in Open-Ended Idea Generation.* Findings of ACL 2026. arXiv:2604.18005. Code: <https://github.com/Xtra-Computing/MAS_Diversity>
- Friedman, D., & Dieng, A. B. (2023). *The Vendi Score: A Diversity Evaluation Metric for Machine Learning.* arXiv:2210.02410.
- Delbecq, A. L., Van de Ven, A. H., & Gustafson, D. H. (1986). *Group Techniques for Program Planning* (NGT).
- Ringelmann, M. (1913). Group-size effort studies.
- Janis, I. L. (1972). *Victims of Groupthink.*
- Diehl & Stroebe (1987). *Production blocking.*
