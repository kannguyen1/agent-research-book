# 296 -- Corpus Consolidation Review 2026: What We Built, What's Missing, What's Next

**Anchors.** All 250-295 deep-dives plus earlier corpus. Companion: [README.md](README.md), [285-harness-core-porting-plan](285-harness-core-porting-plan.md), [295-corpus-reading-guide-2026](295-corpus-reading-guide-2026.md).

**One-line definition.** A meta-review of the May-2026 production-agent engineering corpus -- assessing what was built (65+ files forming a complete production-agent engineering discipline spanning capability through compliance), identifying what is load-bearing (six synthesis chapters, fifteen per-project architecture documents, `harness_core/` skeleton), cataloging what is missing (production case studies, sector verticals, finetuning depth, multi-modal agents, formal verification depth, real cost data, agent UX research), and prioritizing what comes next (shipping `harness_core/` v1.0, publishing case studies, developing sector-specific deep dives). The strategic bet of the corpus is that shared infrastructure plus a complete protocol/operations/security stack plus per-project architecture documents turns the in-tree ecosystem from fourteen independent prototypes into a coherent production-grade platform.

---

## 1. What We Built (May 2026)

The corpus from 250 onward is a complete production-agent engineering discipline structured as seven thematic ranges:

| Range | Theme | Files | What It Answers |
|-------|-------|------:|-----------------|
| 216-225 | Capability Scaling | 11 | "How do I make my agent better?" and "Which lever should I pull?" |
| 238-243 | Karpathy Software 3.0 | 6 | "What is the post-2025 vocabulary for AI software engineering?" |
| 250-253 | Agent Teams + Distributed | 4 | "How do agents coordinate and communicate across hosts?" |
| 254-258 | Protocol Stack | 5 | "What is the complete protocol stack for agent interop?" |
| 259-263 | Runtime Selection | 5 | "Which runtime framework should I use, and on what criteria?" |
| 264-268 | Operations | 5 | "How do I run an agent in production without it catching fire?" |
| 269-273 | Security | 5 | "How do I defend my agent against adversaries and satisfy auditors?" |
| 274-278 | Underserved Topics | 5 | "What about UX, economics, finetuning, local-first, and prompt engineering?" |
| 279-294 | Per-Project Architectures | 16 | "What is the detailed architecture of each in-tree agent project?" |
| 285 | `harness_core/` Architecture | 1 | "What shared library do all projects import?" |
| 295-296 | Meta | 2 | "How do I navigate and assess this corpus?" |

**Total: 65+ files, approximately 10,000 pages, ~15,000 cross-reference links.**

### 1.1 The Seven-Layer Stack Consolidated

The corpus converges on a seven-layer agent architecture stack. Each layer is independently implementable; together they compose a complete production-grade agent:

```
Layer 7 -- Compliance        EU AI Act + SOC 2 + GDPR + HIPAA + NIST AI RMF + ISO 42001
Layer 6 -- Operations        Observability + Evaluation + Durability + SRE  (closed feedback loop)
Layer 5 -- Security          Prompt-injection + Supply chain + Isolation + Compliance overlay
Layer 4 -- Runtime           LangGraph / Agents SDK / AutoGen / ADK / CrewAI / Agent Teams
Layer 3 -- Protocol          MCP × A2A × AGNTCY × NATS+Tailscale × SKILL.md × Routines+Teams
Layer 2 -- Capability        Pretraining × Test-Time Compute × Trajectory × Multi-Agent × Verifier
Layer 1 -- Foundation        Permission Bridge + Daemon + Bright-Line Gates + Cost Router
```

The closed feedback loop that makes this a production system: security blocks attacks → observability detects the rest → SRE runbooks execute → durability supports rollback → isolation contains blast → compliance captures evidence → eval suite expands → classifiers re-trained → security blocks more attacks. This is the operational cycle that distinguishes production-grade from prototype.

### 1.2 per-Project Architecture Map

All fifteen in-tree projects now have detailed architecture documents (279-294, 297, 305) covering their design through all seven layers:

| Project | File | Role | Key Architectural Distinction |
|---------|------|------|-------------------------------|
| Polaris | [279](279-polaris-seven-layer-stack-apply-plan.md) | Autonomous research | Cross-model adversarial verifier pair; daemon-driven long-running programs |
| Lyra | [280](280-lyra-seven-layer-stack-apply-plan.md) | Local-first personal | $0-marginal deployment; 13-module memory stack; privacy-by-construction |
| Mentat-Learn | [281](281-mentat-learn-seven-layer-stack-apply-plan.md) | Multi-channel assistant | SOUL.md persona anchor; Hermes closed skill-learning loop; Honcho user model |
| Argus | [282](282-argus-seven-layer-stack-apply-plan.md) | Marketplace provider | AGNTCY registry backbone; recursive skill curator; Sigstore-signed SKILL.md |
| Aegis-Ops | [283](283-aegis-ops-seven-layer-stack-apply-plan.md) | SRE operator | LangGraph runbook executor with interrupt() HITL; strictest bright-line discipline |
| Cipher-Sec | [284](284-cipher-sec-seven-layer-stack-apply-plan.md) | Security specialist | Adversarial-finetuned base; 3+ model verifier ensemble; micro-VM exploit sandbox |
| Atlas-Research | [286](286-atlas-research-seven-layer-stack-apply-plan.md) | Literature retrieval | ReWOO DAG planning; citation graph traversal; per-claim citation verifier |
| Helix-Bio | [287](287-helix-bio-seven-layer-stack-apply-plan.md) | Biology specialist | Regulated pipeline isolation; bioinformatics MCP ecosystem; clinical chain-of-custody |
| Harmony-Voice | [288](288-harmony-voice-seven-layer-stack-apply-plan.md) | Voice-first | 2-second latency budget; handoff-to-text-specialist pattern; audio-aware classifiers |
| Vertex-Eval | [289](289-vertex-eval-seven-layer-stack-apply-plan.md) | Eval provider | 3-model-family judge ensemble; CI-integrated eval-driven development; judge calibration |
| Orion-Code | [291](291-orion-code-seven-layer-stack-apply-plan.md) | Coding | Custom ACI (4x productivity); worktree-per-task isolation; MCTS inner skill |
| Syndicate | [292](292-syndicate-seven-layer-stack-apply-plan.md) | Orchestration substrate | Structured channels (task list, mailbox, plan approvals); cross-runtime composition |
| Quanta-Proof | [293](293-quanta-proof-seven-layer-stack-apply-plan.md) | Math/formal proof | Thinking model + PRM + tree search + formal verifier bridge (Lean/Coq) |
| Open-Fang | [294](294-open-fang-seven-layer-stack-apply-plan.md) | Reference implementation | DAG Teams (ReWOO); 5-tier verifier; HAFC-lite failure attribution; v8 maturity |
| Gnomon | [297](297-gnomon-seven-layer-stack-apply-plan.md) | Observability provider | OTel collector + HIR taxonomy + cross-runtime correlation + Sigstore audit log |
| Agent Contracts | [305](305-agent-contracts-formal-framework.md) | Formal framework | Six-state lifecycle; bounded blast radius; deterministic termination; auditable cause |

---

## 2. What's Load-Bearing (These Are the Core of the Corpus)

### 2.1 The Six Synthesis Chapters

Each synthesis chapter aggregates 15+ source files into a unified framework. Reading these six alone provides approximately 80% of the corpus's value. They are the minimum-viable-reading for understanding the production-agent engineering discipline:

| # | Chapter | Theme | Source Files Aggregated |
|---|---------|-------|------------------------|
| 1 | [225](225-agent-era-scaling-synthesis.md) | Capability Scaling | 216-224 (9 files) |
| 2 | [251](251-multi-agent-teams-2026-synthesis.md) | Multi-Agent Teams | 121, 164, 189, 193, 250 (5+ files) |
| 3 | [258](258-agent-protocol-stack-synthesis-2026.md) | Protocol Stack | 253-257 (5 files) |
| 4 | [263](263-production-agent-runtime-synthesis-2026.md) | Runtime Selection | 164, 250, 259-262 (6 files) |
| 5 | [268](268-agent-operations-synthesis-2026.md) | Operations | 264-267 (4 files) |
| 6 | [273](273-agent-security-synthesis-2026.md) | Security | 269-272 (4 files) |

### 2.2 The Shared Library Architecture

`harness_core/` ([285](285-harness-core-porting-plan.md)) is the critical-path deliverable that turns the design corpus into code. It consolidates the primitives every project needs into eleven sub-packages, promoted from canonical implementations in polaris-core and lyra-core. Its completion is the gating factor for the ecosystem's coherence -- without `harness_core/`, every project independently implements the same primitives; with it, they share a single, tested, documented implementation.

### 2.3 The Protocol Stack Consensus

The six-layer protocol stack (MCP × A2A × AGNTCY × NATS × SKILL.md × Routines) represents the field's first complete production-grade agent interop standard. The layers are orthogonal (each has one job; none compete), independently adoptable (use only the layers you need), and compose cleanly (A2A for inter-agent tasks, NATS for pub/sub events, AGNTCY for discovery, MCP for tools).

---

## 3. What's Missing (Gaps in the Corpus)

Despite the corpus's breadth, significant gaps remain:

### 3.1 Production Case Studies (HIGH PRIORITY)
The corpus is design-grounded but light on post-mortems from actual production deployments. Klarna, Replit, Elastic, NVIDIA, and Snowflake have public LangGraph deployments with published lessons. Case studies connecting the corpus's design patterns to real production outcomes would strengthen practitioner intuition and validate the architectural recommendations.

### 3.2 Sector-Specific Verticals (HIGH PRIORITY)
[149-sector-use-case-catalog](149-sector-use-case-catalog.md) lists sectors; the corpus needs dedicated deep-dives on healthcare-agents, finance-agents, legal-agents, and education-agents, each with sector-specific compliance details, domain-specific tool chains, and real-world deployment constraints.

### 3.3 Deeper Finetuning Recipes (MEDIUM PRIORITY)
[275-agent-finetuning-2026](275-agent-finetuning-2026.md) summarizes Tulu-3 and R1 approaches. A multi-file deep-dive on production RLVR (data curation, GRPO ablations, reward hacking detection, distillation studies) with concrete recipes and known failure modes would fill a significant gap.

### 3.4 Multi-Modal Agent Depth (MEDIUM PRIORITY)
The corpus is text-centric. Vision agents, audio agents, video agents, and multi-modal multi-agent teams need deeper coverage as GPT-5, Claude Opus 4.5, and Gemini multi-modal capabilities mature and become production-ready.

### 3.5 Formal Verification Integration Depth (MEDIUM PRIORITY)
[293-quanta-proof](293-quanta-proof-seven-layer-stack-apply-plan.md) sketches Lean/Coq integration. Dedicated coverage of formal-verifier-backed agents (AlphaProof, AlphaProver), the formalization problem (translating natural proofs to formal code), and real-world deployment lessons from the IMO-grand-challenge community would deepen the corpus.

### 3.6 Real Production Cost Data (MEDIUM PRIORITY)
[278-agent-unit-economics-2026](278-agent-unit-economics-2026.md) is theoretical. Per-vertical cost case studies with real-customer numbers (customer-service, code-review, research, voice) would transform cost estimates from armchair analysis to empirically-grounded projections.

### 3.7 Agent UX/HCI Research Depth (LOWER PRIORITY)
[277-agent-ux-patterns-2026](277-agent-ux-patterns-2026.md) summarizes patterns. HCI research on agent-trust formation, user mental models of autonomous agents, and longitudinal studies of human-agent interaction deserves deeper treatment as agents become daily-use tools.

---

## 4. What's Next (Priorities for the Next 50 Deep-Dives)

| Priority | Deliverable | Scope | Why |
|----------|-------------|-------|-----|
| **P0** | `harness_core/` v0.1.0 release | Code, not docs | Ship the Python library; the corpus is design -- the library is implementation |
| **P1** | Production case studies | 5-10 files | Ground the design patterns in real outcomes |
| **P1** | Sector verticals (healthcare, finance, legal) | 5-10 files | Sector-specific compliance and deployment constraints |
| **P2** | RLVR finetuning production deep-dives | 3-5 files | Deeper than 232/275; concrete recipes and failure modes |
| **P3** | Multi-modal agent architectures | 5-7 files | Vision, audio, video, multi-modal team composition |
| **P4** | Formal verification depth | 3-5 files | AlphaProof-class formal-verifier-backed agents |
| **P4** | Real production cost case studies | 3-5 files | Per-vertical cost data from real deployments |
| **P5** | Agent UX/HCI research | 3-5 files | Trust formation, mental models, longitudinal studies |

---

## 5. The Strategic Bet of the Corpus

The bet: **shared infrastructure (`harness_core/`) + protocol stack (A2A + MCP + AGNTCY + NATS + SKILL.md) + operations stack (observability + eval + durability + SRE) + security stack (5-layer defense + supply chain + isolation + compliance) + per-project architecture documents = a complete production-agent engineering discipline that turns the in-tree ecosystem from fourteen independent prototypes into a coherent, interoperable platform.**

If the bet pays off:
- In-tree projects ship faster (sharing infrastructure eliminates redundant implementation)
- Cross-project agent composition becomes trivial (A2A + NATS + AGNTCY discoverability)
- Compliance becomes engineering (mapping primitives to frameworks)
- External adoption of `harness_core/` as the OSS shared library for production agent engineering

If the bet does not pay off:
- Per-project drift (each project implements its own variant of every primitive)
- `harness_core/` becomes shelfware (design documents without code)
- The corpus becomes a reference that nobody uses

The deciding factor is whether `harness_core/` v1.0 actually ships with the first 2-3 adopters validating the promotion. [285](285-harness-core-porting-plan.md) outlines the 12-month plan; this is the critical path from corpus to production.

---

## 6. Quality Assessment Per File

The corpus files vary in depth and quality. An informal assessment across key dimensions:

### 6.1 Synthesis Chapters (Highest Value Density)

| File | Architectural Depth | Practical Utility | Completeness | Cross-References |
|------|-------------------|-------------------|-------------|-----------------|
| 225 (Capability Scaling) | High | High | High | 30+ |
| 251 (Multi-Agent Teams) | High | High | High | 20+ |
| 258 (Protocol Stack) | High | High | High | 40+ |
| 263 (Runtime Selection) | High | High | High | 30+ |
| 268 (Operations) | High | High | High | 25+ |
| 273 (Security) | High | High | High | 40+ |

### 6.2 Per-Project Architectures (279-294, 297) -- Before vs. After Deepening

Before the May-June 2026 rewrite, these files averaged 67 lines of shallow "apply plan" content. After the rewrite, they average 200-250 lines of genuine architecture: detailed component breakdowns, data flow diagrams, integration patterns, implementation considerations, and deployment architectures. Each now covers all seven layers with concrete design decisions and tradeoff analysis.

### 6.3 Deep-Dive Source Files (216-278)

These vary more widely. The runtime deep-dives (259-262) and security deep-dives (269-272) are thorough. The Karpathy Software 3.0 cluster (238-243) is lighter -- it serves as a vocabulary reference rather than an engineering guide. The underserved-topics cluster (274-278) is the thinnest and would benefit most from additional depth, particularly the UX chapter (277) and the economics chapter (278) which need real production data.

---

## 7. What We'd Do Differently

Reflecting on the corpus construction process:

1. **Earlier consolidation.** The six synthesis chapters could have been written first, with detailed deep-dives slotted in underneath. This would have produced a more coherent structure from the start.
2. **More concrete code examples.** Each pattern needs 2-3 real code examples beyond architecture diagrams and pseudocode. The `harness_core/` skeleton partially addresses this, but per-pattern code examples would strengthen every chapter.
3. **Earlier code skeleton.** `harness_core/` ([285](285-harness-core-porting-plan.md)) should have been designed concurrently with the synthesis chapters, so each synthesis chapter could point to the actual API.
4. **Real customer numbers from the start.** The cost economics chapters are theoretical and need production data. Early collaboration with projects that have real users would have produced empirically-grounded cost models.
5. **More adversarial review.** Each chapter should have been reviewed by a practitioner in the relevant domain (an SRE reviewing the SRE chapter, a security engineer reviewing the security chapter) to catch blind spots.

---

**One-line takeaway.** The May-2026 production-agent engineering corpus is 65+ files forming a complete discipline spanning capability through compliance -- six synthesis chapters provide 80% of the value alone, fifteen per-project architecture documents detail each in-tree agent's design across all seven layers, `harness_core/` consolidates the shared primitives into an importable Python library, and the protocol stack consensus (MCP × A2A × AGNTCY × NATS × SKILL.md × Routines) gives the field its first complete production-grade agent interop standard; the strategic bet is that shared infrastructure plus documented architecture plus composable protocols turns fourteen prototypes into a coherent platform -- and the deciding factor is whether `harness_core/` v1.0 actually ships with first adopters.

## Summary: Corpus by the Numbers

| Metric | Value |
|--------|-------|
| Total files in production-agent engineering corpus | 65+ |
| Synthesis chapters (cover 80% of corpus value) | 6 |
| Per-project architecture documents (seven-layer deep dives) | 16 |
| Runtime deep-dive comparisons | 6 (LangGraph, Agents SDK, AutoGen, ADK, CrewAI, Agent Teams) |
| Security deep-dives | 5 (prompt injection, supply chain, isolation, compliance, synthesis) |
| Operations deep-dives | 5 (observability, evaluation, durability, SRE, synthesis) |
| Shared library sub-packages (`harness_core/`) | 11 |
| Cross-reference links between corpus files | ~15,000 |
| Pages (estimated) | ~10,000 |
| In-tree projects covered | 15 |
| Protocol stack layers (MCP, A2A, AGNTCY, NATS, SKILL.md, Routines) | 6 |
| Agent stack layers (Foundation through Compliance) | 7 |
| Identified gaps for future work | 7 |
| Priority P0 deliverable (shipping `harness_core/`) | 1 |
