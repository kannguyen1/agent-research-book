# 295 -- Corpus Reading Guide 2026: Navigable Paths Through the Production-Agent Engineering Canon

**Anchors.** All 250-294 deep-dives plus the earlier 1-249 corpus. Companion: [README.md](README.md), [296-corpus-consolidation-review-2026](296-corpus-consolidation-review-2026.md).

**One-line definition.** A structured reading guide for navigating the 65+ file (~10,000 page) production-agent engineering corpus -- five goal-aligned reading paths, each a curated 8-15 file sequence optimized for a specific reader objective: shipping a personal agent, picking a runtime, operationalizing for production, hardening for security/compliance, or starting a new project. The guide makes the corpus traversable by organizing it around reader goals rather than around the topic structure, and identifying the six synthesis chapters that each provide approximately 80% of their theme's value alone.

---

## 1. Why a Reading Guide Matters

The production-agent engineering corpus from 250 onward comprises 65+ deep-dive files totaling approximately 10,000 pages of dense technical material. Reading it linearly is neither practical nor effective -- the corpus is a reference library, not a narrative. Different readers need different subsets, and the subsets are organized by reader goal, not by file number.

The corpus has natural structure:

| Range | Theme | Files | Role |
|-------|-------|-------|------|
| 216-237 | Capability Scaling | 11 | How to make agents better |
| 238-243 | Karpathy Software 3.0 | 6 | Post-2025 vocabulary |
| 250-253 | Agent Teams + Distributed | 4 | How agents coordinate |
| 254-258 | Protocol Stack | 5 | How agents communicate |
| 259-263 | Runtime Selection | 5 | Which framework to use |
| 264-268 | Operations | 5 | How to run in production |
| 269-273 | Security | 5 | How to defend agents |
| 274-278 | Underserved Topics | 5 | UX, economics, finetuning, local-first, prompt engineering |
| 279-294 | Per-Project Architectures | 16 | How each in-tree agent works |
| 285 | `harness_core/` | 1 | Shared library architecture |
| 295-296 | Meta (this guide + consolidation) | 2 | How to navigate and assess the corpus |

But readers should not read by range -- they should read by goal. The five reading paths below map reader goals to curated file sequences.

---

## 2. The Six Synthesis Chapters (Read These First If Anything)

Six chapters synthesize 15+ source files each and provide approximately 80% of their theme's value alone. If you read nothing else, read these:

| # | Chapter | Theme | Covers |
|---|---------|-------|--------|
| 1 | [225-agent-era-scaling-synthesis](225-agent-era-scaling-synthesis.md) | Capability Scaling | Pretraining × TTC × Trajectory × Multi-Agent × Verifier axes |
| 2 | [251-multi-agent-teams-2026-synthesis](251-multi-agent-teams-2026-synthesis.md) | Multi-Agent | MAST failure taxonomy, lead-and-spokes consensus architecture |
| 3 | [258-agent-protocol-stack-synthesis-2026](258-agent-protocol-stack-synthesis-2026.md) | Protocol Stack | MCP × A2A × AGNTCY × NATS × SKILL.md × Routines |
| 4 | [263-production-agent-runtime-synthesis-2026](263-production-agent-runtime-synthesis-2026.md) | Runtime | LangGraph vs Agents SDK vs AutoGen vs ADK vs CrewAI vs Teams |
| 5 | [268-agent-operations-synthesis-2026](268-agent-operations-synthesis-2026.md) | Operations | Observability + Evaluation + Durability + SRE feedback loop |
| 6 | [273-agent-security-synthesis-2026](273-agent-security-synthesis-2026.md) | Security | Threat model, 8-control layered defense, 30-item checklist |

Each synthesis chapter is self-contained -- you do not need to read the source files to understand the synthesis. The source files provide depth and evidence for the claims in the synthesis.

---

## 3. Reading Path 1: "I Want to Ship a Personal Agent" (Lyra-Class)

**Goal:** Deploy a local-first, privacy-first personal AI assistant on consumer hardware at $0 marginal cost.

**Entry point:** [276-local-first-privacy-first-agents](276-local-first-privacy-first-agents.md) -- the deployment shape overview.

**Sequence (8 files, ~6 hours):**

1. **[276-local-first-privacy-first-agents](276-local-first-privacy-first-agents.md)** -- Overview of the Lyra-class deployment: local-first, privacy-first, consumer hardware, $0 marginal cost.
2. **[280-lyra-seven-layer-stack-apply-plan](280-lyra-seven-layer-stack-apply-plan.md)** -- Concrete architecture for a local-first personal agent.
3. **[Lyra Block 07 -- Three-Tier Memory](../projects/lyra/docs/blocks/07-memory-three-tier.md)** -- Memory architecture (the foundational reference for all agent memory in the ecosystem).
4. **[233-memory-scaling-for-agents](233-memory-scaling-for-agents.md)** -- Memory scaling theory: tiers, decay, consolidation, provenance.
5. **[252-routines-pattern-for-self-hosted-agents](252-routines-pattern-for-self-hosted-agents.md)** -- How to fire your agent from anywhere (cron, API, webhook).
6. **[253-tailscale-nats-mesh-for-distributed-agents](253-tailscale-nats-mesh-for-distributed-agents.md)** -- Multi-device deployment: run on a home server, access from anywhere.
7. **[277-agent-ux-patterns-2026](277-agent-ux-patterns-2026.md)** -- UX patterns: streaming, plan mode, permission review.
8. **[278-agent-unit-economics-2026](278-agent-unit-economics-2026.md)** -- What this will cost: model pricing, caching, local-first economics.

**What you'll know:** How to deploy a Lyra-class personal agent on your own hardware, with privacy-first defaults, multi-device access via Tailscale, routine-driven scheduled tasks, and a clear cost model.

---

## 4. Reading Path 2: "I'm Picking a Runtime"

**Goal:** Make a confident, architecturally-grounded decision about which agent runtime to use for your workload.

**Entry point:** [263-production-agent-runtime-synthesis-2026](263-production-agent-runtime-synthesis-2026.md) -- the decision matrix.

**Sequence (7 files, ~5 hours):**

1. **[263-production-agent-runtime-synthesis-2026](263-production-agent-runtime-synthesis-2026.md)** -- Six-runtime decision matrix with architectural patterns, durability, cross-vendor support, and cost characteristics.
2. **Pick the most relevant runtime deep-dive(s):**
   - **[259-langgraph-deep-dive](259-langgraph-deep-dive.md)** -- Best for state-machine workflows with HITL and time-travel.
   - **[260-openai-agents-sdk-deep-dive](260-openai-agents-sdk-deep-dive.md)** -- Best for handoff workflows (triage → specialist).
   - **[261-autogen-v04-deep-dive](261-autogen-v04-deep-dive.md)** -- Best for event-driven actor patterns and code-execution pairs.
   - **[262-google-adk-deep-dive](262-google-adk-deep-dive.md)** -- Best for multi-language enterprise with A2A-native support.
   - **[164-crewai-multi-agent-framework](164-crewai-multi-agent-framework.md)** -- Best for declarative role-playing crews.
   - **[250-anthropic-agent-teams](250-anthropic-agent-teams.md)** -- Best for parallel review and multi-hypothesis investigation.
3. **[251-multi-agent-teams-2026-synthesis](251-multi-agent-teams-2026-synthesis.md)** -- MAST failure modes: what can go wrong with multi-agent systems and how structured channels prevent it.
4. **[258-agent-protocol-stack-synthesis-2026](258-agent-protocol-stack-synthesis-2026.md)** -- The protocol layer that makes runtimes interoperable (A2A, MCP, NATS).

**What you'll know:** Which runtime matches your workload pattern, what its durability and multi-language characteristics are, how to interoperate with agents on other runtimes, and what multi-agent failure modes to watch for.

---

## 5. Reading Path 3: "I'm Operationalizing for Production"

**Goal:** Ship a production-grade agent with observability, evaluation, durability, and SRE discipline.

**Entry point:** [268-agent-operations-synthesis-2026](268-agent-operations-synthesis-2026.md) -- the four legs of the operations stack.

**Sequence (10 files, ~10 hours):**

1. **[268-agent-operations-synthesis-2026](268-agent-operations-synthesis-2026.md)** -- Operations overview: the four-leg feedback loop.
2. **[264-agent-observability-stack-2026](264-agent-observability-stack-2026.md)** -- OTel + HIR: what to instrument, how to correlate across runtimes.
3. **[265-agent-evaluation-2026](265-agent-evaluation-2026.md)** -- Eval-driven development: benchmarks, judges, statistical methodology.
4. **[266-agent-durability-and-idempotency](266-agent-durability-and-idempotency.md)** -- Crash safety: checkpointers, idempotency keys, saga patterns.
5. **[267-agent-sre](267-agent-sre.md)** -- Operating discipline: SLOs, runbooks, four-axis rollback, postmortems.
6. **[225-agent-era-scaling-synthesis](225-agent-era-scaling-synthesis.md)** -- Capability axes: what to scale when quality isn't enough.
7. **[278-agent-unit-economics-2026](278-agent-unit-economics-2026.md)** -- What production costs: per-task, per-feature, per-user.
8. **[274-prompt-and-context-engineering-2026](274-prompt-and-context-engineering-2026.md)** -- Context discipline: caching, compaction, assembly.
9. **[275-agent-finetuning-2026](275-agent-finetuning-2026.md)** -- The finetuning lever: when and how to fine-tune for domain quality.
10. **[235-inference-compression-scaling](235-inference-compression-scaling.md)** -- Deployment economics: quantization, speculative decoding, KV-cache optimization.

**What you'll know:** The complete operations toolkit for shipping production-grade agents -- from observability instrumentation through eval pipelines, durability guarantees, SRE discipline, and cost optimization.

---

## 6. Reading Path 4: "I'm Hardening for Security + Compliance"

**Goal:** Build a defensible agent with layered security controls and compliance-ready evidence collection.

**Entry point:** [273-agent-security-synthesis-2026](273-agent-security-synthesis-2026.md) -- the unified security stack.

**Sequence (8 files, ~8 hours):**

1. **[273-agent-security-synthesis-2026](273-agent-security-synthesis-2026.md)** -- Threat model, 8-control layered defense, 30-item production checklist.
2. **[269-prompt-injection-2026](269-prompt-injection-2026.md)** -- Prompt injection: attack taxonomy, classifier ensemble, instruction hierarchy.
3. **[270-agent-supply-chain-security](270-agent-supply-chain-security.md)** -- Supply chain: SBOM, signing, trust tiering, revocation propagation.
4. **[271-agent-isolation-patterns](271-agent-isolation-patterns.md)** -- Isolation: worktree, container, micro-VM, capability-based MAC.
5. **[272-agent-compliance-and-audit](272-agent-compliance-and-audit.md)** -- Regulatory: EU AI Act, SOC 2, GDPR, HIPAA, ISO/IEC 42001.
6. **[267-agent-sre](267-agent-sre.md)** -- Incident response for security incidents, security-aware runbooks.
7. **[02-cross-model-adversarial-pair](../projects/polaris/docs/blocks/02-cross-model-adversarial-pair.md)** -- Verifier discipline: cross-model verification as a security control.
8. **[233-memory-scaling-for-agents](233-memory-scaling-for-agents.md)** -- Memory poisoning: provenance, redaction, tier promotion gates.

**What you'll know:** The complete security model for production agents -- from prompt-injection defense through supply-chain attestation, isolation architecture, regulatory compliance mapping, and incident response.

---

## 7. Reading Path 5: "I'm Starting a New Project"

**Goal:** Design and implement a new agent project leveraging the entire shared infrastructure.

**Entry point:** [285-harness-core-porting-plan](285-harness-core-porting-plan.md) -- the shared library skeleton and architecture.

**Sequence (12 files, ~10 hours):**

1. **[285-harness-core-porting-plan](285-harness-core-porting-plan.md)** -- What to import: the `harness_core/` shared library architecture.
2. **[211-cross-project-power-up-plan-with-tradeoffs](211-cross-project-power-up-plan-with-tradeoffs.md)** -- Strategic frame for cross-project architecture decisions.
3. **[225-agent-era-scaling-synthesis](225-agent-era-scaling-synthesis.md)** -- Capability axes: how to allocate your capability budget.
4. **[258-agent-protocol-stack-synthesis-2026](258-agent-protocol-stack-synthesis-2026.md)** -- Protocol stack: how your agent communicates.
5. **[263-production-agent-runtime-synthesis-2026](263-production-agent-runtime-synthesis-2026.md)** -- Runtime selection: which framework fits your workload.
6. **[268-agent-operations-synthesis-2026](268-agent-operations-synthesis-2026.md)** -- Operations: observability, eval, durability, SRE from day one.
7. **[273-agent-security-synthesis-2026](273-agent-security-synthesis-2026.md)** -- Security: the 30-item checklist applied to a new project.
8. **[279-polaris-seven-layer-stack-apply-plan](279-polaris-seven-layer-stack-apply-plan.md)** -- Reference architecture: an autonomous research agent.
9. **[280-lyra-seven-layer-stack-apply-plan](280-lyra-seven-layer-stack-apply-plan.md)** -- Reference architecture: a local-first personal agent.
10. **[282-argus-seven-layer-stack-apply-plan](282-argus-seven-layer-stack-apply-plan.md)** -- Reference architecture: a provider-role agent.
11. **[252-routines-pattern-for-self-hosted-agents](252-routines-pattern-for-self-hosted-agents.md)** -- Invocation surface: how users fire your agent.
12. **[296-corpus-consolidation-review-2026](296-corpus-consolidation-review-2026.md)** -- What's missing, what's next, what we'd do differently.

**What you'll know:** End-to-end design for a new agent project -- from capability allocation through protocol stack integration, runtime selection, operations infrastructure, security posture, and deployment architecture.

---

## 8. Topic Dependencies and Prerequisite Chains

For readers who want to understand the dependency relationships between topics:

### 8.1 Prerequisite Chain: Foundation → Capability → Everything Else

```
[225: Capability Scaling Synthesis]  ← start here for the conceptual framework
        │
        ├──► [258: Protocol Stack]    ← depends on: understanding what agents need to communicate
        │       │
        │       ├──► [259-263: Runtimes]  ← depends on: understanding protocol stack options
        │       └──► [250-253: Teams + Distributed]  ← depends on: understanding inter-agent comms
        │
        ├──► [268: Operations]        ← depends on: understanding capability axes to measure
        │       │
        │       ├──► [264: Observability]  ← depends on: understanding what to observe
        │       ├──► [265: Evaluation]     ← depends on: understanding capability metrics
        │       ├──► [266: Durability]     ← depends on: understanding failure modes
        │       └──► [267: SRE]            ← depends on: understanding all three above
        │
        └──► [273: Security]          ← depends on: understanding all attack surfaces
                │
                ├──► [269: Prompt Injection]  ← depends on: understanding input vectors
                ├──► [270: Supply Chain]       ← depends on: understanding dependency graph
                ├──► [271: Isolation]          ← depends on: understanding blast radius
                └──► [272: Compliance]         ← depends on: understanding regulatory frameworks
```

### 8.2 Cross-Cutting Dependencies

Some chapters are prerequisites for many others:
- **[225](225-agent-era-scaling-synthesis.md)** is a prerequisite for understanding capability decisions in every per-project architecture chapter (279-294).
- **[258](258-agent-protocol-stack-synthesis-2026.md)** is a prerequisite for understanding the L3 Protocol sections in every per-project architecture chapter.
- **[273](273-agent-security-synthesis-2026.md)** is a prerequisite for understanding the L5 Security sections in Cipher-Sec, Aegis-Ops, and Helix-Bio (the three security-rigorous projects).
- **[285](285-harness-core-porting-plan.md)** is a prerequisite for understanding how the shared library integrates across all projects.

### 8.3 Independent Clusters

Some topic clusters can be read independently:
- **Finetuning cluster** (232, 275): Can be read without the operations or security clusters.
- **Karpathy Software 3.0** (238-243): Can be read independently as a vocabulary-building exercise.
- **Per-project architectures** (279-294, 297): Each is self-contained; read only the ones relevant to your project's domain.

---

## 9. Corpus Statistics

| Metric | Value |
|--------|-------|
| Total files in the corpus | 296+ |
| Pages (estimated) | ~10,000 |
| Cross-reference links between files | ~15,000 |
| Time to read entire corpus linearly | ~80 hours (10 working days) |
| Time to read one reader path | 5-10 hours (1-2 working days) |
| Synthesis chapters covering 80% of value | 6 |
| In-tree projects with architecture documents | 15 |
| Shared library sub-packages (`harness_core/`) | 11 |

---

**One-line takeaway.** The 65+ file production-agent engineering corpus is organized by reader goal, not by file number -- pick the path that matches your objective (personal agent, runtime selection, operations, security, or new project) and follow the curated 8-15 file sequence; read the six synthesis chapters first if you want the fastest path to 80% of the corpus's value -- each is self-contained and cross-references the source files for depth; the corpus is a reference library designed for goal-driven traversal, and the reading guide is the map.
