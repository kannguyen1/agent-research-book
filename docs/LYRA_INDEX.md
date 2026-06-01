# 🎯 Lyra Research → Architecture Index

> **What this is:** The master map connecting every research paper to the specific Lyra feature it inspired.  
> **How to use:** Find a Lyra feature → see which papers informed it. Find a paper → see which Lyra feature it maps to.  
> **Companion to:** `LYRA.md` (system description) + `START_HERE.md` (onboarding)

---

## Part 1: Lyra Feature → Research Papers

Every Lyra subsystem, with the papers that inspired it.

### 🔄 Agent Loop & Execution

| Lyra Feature | Inspired By | Doc |
|-------------|------------|-----|
| Think→Act→Observe loop | ReAct (Yao et al. 2023) | 13 |
| Self-critique → retry | Reflexion (Shinn et al. 2023) | 14 |
| Tree-structured reasoning | Tree of Thoughts (Yao et al. 2023) | 15 |
| Read-only planning phase | Claude Code Plan Mode | 03 |
| Extended 4-phase loop (Think→Critique→Act→Observe) | OpenDev Terminal Agent (2603.05344) | **395** |
| Idle-time speculative planning (2-3× speedup) | IdleSpec (2605.22154) | **407** |
| Dynamic planning depth per task | Self-Regulated Planning (2605.19576) | **407** |
| 5-level adaptive context compaction | OpenDev ACC (2603.05344) | **395** |

### 🧠 Memory Architecture (8-Level Hierarchical)

| Lyra Feature | Inspired By | Doc |
|-------------|------------|-----|
| Sensory Buffer (raw, transient) | LightMem bio-inspired (ICLR 2026) | **385**, **389** |
| Working Memory (recent turns verbatim) | OpenDev dual memory (2603.05344) | **395** |
| Episodic Memory (LLM summaries ~5 msg) | Anthropic Context Cookbook | **383** |
| Short-Term Memory (multi-granularity index) | MemGAS (ICLR 2026) — 38.4% over HippoRAG 2 | **385** |
| Long-Term Memory (cross-session consolidated) | MemAgent RL (ICLR 2026) — 8K→3.5M tokens | **385** |
| Profile Memory (user-specific) | MemMachine (2604.04853) — 93% LongMemEvalS | **385** |
| Tertiary Index ("knows what it knows") | AnnaAgent (2506.00551) | **389** |
| Generative Memory (latent tokens) | MemGen (ICLR 2026) — memory-as-inference | **385**, **389** |
| Memory Consolidation ("Dreaming") | Anthropic Dreaming (May 2026) — ~6× improvement | **383** |
| Active forgetting (CraniMem gating) | CraniMem (ICLR 2026) — 11-16% noise reduction | **385** |
| Memory admission control (A-MAC 5-factor) | A-MAC (Workday) — LoCoMo F1 0.583 | **385** |
| Field-theoretic memory (future) | Field-Theoretic Memory (2602.21220) — +116% F1 | **398** |
| Base storage layer | Mem0 (2504.19413) | **181**, **389** |
| KG temporal memory | Zep/Graphiti | **389** |
| LLM-driven memory paging | Letta/MemGPT | **389** |

### 🎯 Deep Research Pipeline (10-Step)

| Lyra Feature | Inspired By | Doc |
|-------------|------------|-----|
| Ambiguity detection → clarification | Ask-before-Plan (2406.12639) | **390**, **406** |
| Question decomposition | Open Deep Research (LangChain) | **390** |
| Searcher-Navigator + evidence graph | Argus (2605.16217) — BrowseComp 86.2 | **381** |
| Parallel search fan-out (64 searchers) | Argus Searcher-Navigator | **381** |
| Evidence chain with confidence | Tongyi DeepResearch (2510.24701) | **390** |
| Report-as-memory (gap-driven re-search) | IterResearch (2511.07327) | **390** |
| Mind-Map KG during research | Agentic Reasoning Mind-Map (2502.04644) | **390** |
| Code verification of claims | Code Execution MCP (Anthropic) — 98.7% token reduction | **390** |
| Insight extraction from findings | MSI-Agent (2409.16686) | **389** |
| Self-organizing research teams | AutoScientists (2605.28655) | **408** |
| Virtual scientist team ideation | VirSci (2410.09403) | **408** |

### 🦾 Self-Evolution Pipeline

| Lyra Feature | Inspired By | Doc |
|-------------|------------|-----|
| GEPA v2: prompt evolution (gradient-free) | GEPA (ICLR 2026 Oral) | **388**, **400** |
| AEvo: per-task evolutionary adaptation | EvoTest (2510.13220) | **388**, **400** |
| Meta-Harness: harness code rewriting | Hyperagents/DGM-H (2603.19461) — SWE-bench 20%→50% | **379** |
| Designer+Executor RL co-evolution | MetaAgent-X (2605.14212) — +11.17pp avg | **380** |
| Proposer-Solver adversarial curriculum | Dr. Zero (2601.07055) — beats supervised by 14.1% | **380** |
| TF-TTCL: training-free learning (closed models) | TF-TTCL (2604.13552) | **388** |
| Strategy Bank (reusable strategies) | DarwinTOD (2601.07248) — ACL 2026 | **388** |
| Experience → skill distillation | MAGEO (2604.19516) | **387** |
| Influence-weighted experience replay | DITS (2502.00955) | **387** |
| SEAL: weight-level evolution (open-weight) | SEAL (2506.10943) | **388** |
| ADAS: meta-agent design search | ADAS (2408.08435) | **399** |

### 🛡️ Safety Architecture (6-Layer Cognitive-Executive Separation)

| Lyra Feature | Inspired By | Doc |
|-------------|------------|-----|
| Layer 1: Input Guard (PromptGuard 2) | LlamaFirewall (2505.03574) | **391**, **403** |
| Layer 2: Control/Data Separation | CaMeL (2503.18813) — Google DeepMind | **391**, **403** |
| Layer 3: Fine-Grained Permissions | Progent (2504.11703) — Berkeley/UCSB | **391** |
| Layer 4: Schema Gating (tools absent from schema) | OpenDev 5-Layer Safety (2603.05344) | **395** |
| Layer 5: Runtime Guardrails (Colang DSL) | NeMo Guardrails (2310.10501) — NVIDIA | **391** |
| Layer 6: Output Guard (Llama Guard + CodeShield) | LlamaFirewall (2505.03574) | **403** |
| Misevolution safety guard (3-pathway) | "Your Agent May Misevolve" (2509.26354) | **397** |
| Collusion detection (Lying with Truths) | Hu et al. (2601.01685) | **382** |
| Identity anonymization in debate | Identity Skews Debate (2510.07517) | **382** |
| Actor-Observer correction (ReTAS) | Actor-Observer Asymmetry (2604.19548) | **382** |
| Prompt injection regression | AgentDojo (2406.13352) — ETH Zurich | **391** |

### 🐝 Swarm/Fleet Architecture

| Lyra Feature | Inspired By | Doc |
|-------------|------------|-----|
| Supervisor daemon + detached sessions | Claude Code Agent View (§3.1) | **325** |
| Fleet view (state-grouped rows, peek/reply) | Claude Code Agent View | **325** |
| Dynamic topology per workflow (GTD) | GTD (2510.07799) — ACL 2026 | **387**, **401** |
| Rogue agent monitor + intervention | Preventing Rogue Agents (2502.05986) | **387**, **401** |
| Agent reputation tracking (ETI 2D traits) | ETI (2604.19278) — warmth/trust + competence | **387** |
| ErrorProbe failure attribution | ErrorProbe (2604.17658) — KCL/Amazon | **382** |
| MARS² learned tree search | MARS² (2604.14564) | **387** |
| Worktree isolation (parallel edit safety) | Claude Code Worktrees (§3.1) | (master prompt) |
| Git-worktree substrate + .worktreeinclude | Claude Code Worktrees | (master prompt) |

### 🎤 Voice Mode Pipeline

| Lyra Feature | Inspired By | Doc |
|-------------|------------|-----|
| VAD: Silero VAD | Silero VAD | **392** |
| Semantic turn detection (23 langs, VI+EN) | Smart Turn (Pipecat) | **392** |
| STT: Whisper large-v3 (VI+EN) | Whisper (OpenAI) | **392** |
| TTS: Kokoro-82M (Apache 2.0, CPU) | Kokoro TTS | **392** |
| Expressive TTS (emotion, voice cloning) | Orpheus TTS | **392** |
| Full-duplex S2S (Phase 2) | Moshi (2410.00037) / CSM (Sesame) | **392** |
| Voice benchmark: Full-Duplex-Bench v3 | Full-Duplex-Bench (2604.04847) | **392** |
| Voice + tool use: τ-Voice | τ-Voice (2603.13686) | **392** |

### 🧭 Model Router

| Lyra Feature | Inspired By | Doc |
|-------------|------------|-----|
| Cheapest-first cascade (50-90% savings) | FrugalGPT (2305.05176) — Stanford | **393** |
| Difficulty-aware routing + #samples | BEST-Route (2506.22716) — Microsoft ICML 2025 | **393** |
| Base routing infrastructure | RouteLLM (2406.18665) — LMSYS/Berkeley | **393** |
| Memory-aware routing (cache hits → cheap model) | Knowledge Access Beats Model Size (2603.23013) | **393** |
| Diffusion LM blocklist | Bitter Lesson of Diffusion LMs (2601.12979) | **393** |
| SLM default for monitoring/summarization | SLM Agents (2506.02153) — NVIDIA | **393** |
| Self-challenging self-training | Self-Challenging Agents (2506.01716) — Meta | **393** |

### 📊 Skills System

| Lyra Feature | Inspired By | Doc |
|-------------|------------|-----|
| Progressive disclosure (3-tier) | Claude Code Skills (§3.1) + OpenDev | **04**, **395** |
| SKILL.md format (open standard) | Agent Skills Standard | **04** |
| Skill graph (similarity/composition/dependency) | SkillNet (2603.04448) — ZJU-NLP | **408** |
| Contractual skills (permissions, governance) | Contractual Skills (2605.22634) | **408** |
| Composable skill modules | Skill Weaving (2605.22205) | **408** |
| Auto-skill extraction from trajectories | MAGEO (2604.19516) + SkillNet | **387**, **408** |
| Skill quality scoring (5 dimensions) | SkillNet | **408** |
| Provider-specific skill variants | Engine-specific from MAGEO | **387** |

### 📈 Reliability & Observability

| Lyra Feature | Inspired By | Doc |
|-------------|------------|-----|
| Langfuse V3 tracing (ClickHouse, 10K+ spans/sec) | Langfuse | **391** |
| OTel collector fan-out | OpenLLMetry | **391** |
| 14 semantic span kinds (OpenInference) | Arize Phoenix | **391** |
| pass^k reliability metric | τ-bench (2406.12045) — Sierra | **391**, **409** |
| Terminal-Bench (primary benchmark) | Terminal-Bench (2601.11868) | **409** |
| SWE-bench Verified (coding) | SWE-bench Verified | **409** |
| GAIA (general assistant) | GAIA (2311.12983) | **409** |
| Agentic Benchmark Checklist validation | Best Practices (2507.02825) | **409** |

### 🏗️ Harness Engineering Discipline

| Lyra Feature | Inspired By | Doc |
|-------------|------------|-----|
| 5-Pillar Framework | OpenAI 1M lines + Netflix 4-pillar + Anthropic + ThoughtWorks | **384** |
| Context Engineering pillar | Anthropic Context Cookbook + OpenDev ACC | **384**, **395** |
| Evaluation Infrastructure pillar | pass^k + evals as CI/CD + saturation monitoring | **384** |
| Safety Architecture pillar | 6-layer cognitive-executive separation | **384**, **391** |
| Methodology pillar (AI-SDLC) | BMAD Method + spec-to-code + agent lanes | **384** |
| Platform Prerequisites pillar | Netflix 4-pillar (no platform = near-zero adoption) | **384** |

---

## Part 2: Research Paper → Lyra Feature

Where every major paper from the master prompt maps to a Lyra feature.

| Paper | Lyra Feature | Doc |
|-------|-------------|-----|
| Hyperagents/DGM-H (2603.19461) | Meta-Harness: self-rewriting code | **379** |
| Dr. Zero (2601.07055) | Proposer-Solver adversarial curriculum | **380** |
| MetaAgent-X (2605.14212) | Designer+Executor RL co-evolution | **380** |
| Argus (2605.16217) | Searcher-Navigator + evidence graph | **381** |
| ErrorProbe (2604.17658) | Swarm failure attribution | **382** |
| Lying with Truths (2601.01685) | Collusion detection system | **382** |
| Identity Anonymization (2510.07517) | Debate identity stripping | **382** |
| Actor-Observer/ReTAS (2604.19548) | Review bias correction | **382** |
| Anthropic Dreaming (May 2026) | Memory consolidation loop | **383** |
| MemAgent RL (ICLR 2026) | RL-trained memory read/write | **385** |
| MemGAS (ICLR 2026) | Multi-granularity memory index | **385** |
| MemGen (ICLR 2026) | Generative memory layer | **385** |
| CraniMem (ICLR 2026) | Active forgetting policy | **385** |
| OpenDev (2603.05344) | 4-phase agent loop + 5-level ACC + 5-layer safety | **395** |
| Latent Agents (2604.24881) | Internalized debate (93% token savings) | **396** |
| Agent Misevolution (2509.26354) | 3-pathway safety guard | **397** |
| Field-Theoretic Memory (2602.21220) | Future memory paradigm | **398** |
| ADAS (2408.08435) | Meta-agent design search | **399** |
| GTD (2510.07799) | Dynamic swarm topology | **401** |
| MAGEO (2604.19516) | Experience → skill distillation | **401** |
| Preventing Rogue Agents (2502.05986) | Swarm monitor + intervention | **401** |
| COMPASS (2510.08790) | Meta-Thinker + Context Manager | **402** |
| AgentDojo (2406.13352) | Prompt injection regression suite | **403** |
| CaMeL (2503.18813) | Control/data flow separation | **403** |
| RouteLLM (2406.18665) | Model routing infrastructure | **404** |
| FrugalGPT (2305.05176) | Cascade routing (cheapest-first) | **404** |
| Knowledge Access (2603.23013) | Memory-aware routing | **404** |
| IterResearch (2511.07327) | Report-as-memory research loop | **406** |
| Mind-Map (2502.04644) | Visual KG during research | **406** |
| AutoScientists (2605.28655) | Self-organizing research teams | **408** |
| SkillNet (2603.04448) | Skill graph + auto-generation | **408** |
| Terminal-Bench (2601.11868) | Primary Lyra benchmark | **409** |
| τ-bench (2406.12045) | pass^k reliability metric | **409** |

---

## Part 3: MANGO Companies → Lyra Patterns

| Company | Key Insight | Lyra Feature |
|---------|------------|-------------|
| **Meta** | Agents that improve *how* they improve (DGM-H) | Meta-Harness self-rewriting |
| **Google** | Generate→Debate→Evolve (Co-Scientist) | Deep research debate loop |
| **OpenAI** | Harness > Model (1M lines, zero human code) | 5-pillar harness framework |
| **Apple** | On-device agent, sub-200ms, Secure Enclave memory | Local/edge deployment patterns |
| **Netflix** | 4-pillar platform prerequisite, adversarial code review | Platform foundations, adversarial verification |

---

## Quick Navigation

| I want to... | Read |
|-------------|------|
| Understand Lyra's architecture | [`LYRA.md`](LYRA.md) |
| See the research-to-feature map | **This doc** ← you are here |
| Get onboarded as a reader | [`START_HERE.md`](START_HERE.md) |
| Browse the full book | [`README.md`](README.md) |
| See the master research agenda | [`lyra-upgrade-master-prompt.md`](lyra-upgrade-master-prompt.md) |
| Browse the HTML book | [`index.html`](index.html) |

*Last updated: June 1, 2026*
