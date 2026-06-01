# AutoScientists, Skills & MCP — Individual Deep Analysis

**Research Date:** June 1, 2026
**Focus Areas:** Autonomous scientific research agents, AI skill ecosystems (creation/composition/governance), Model Context Protocol (MCP) for efficient tool use, multi-agent architectures for code generation and reasoning

---

## Executive Summary

This document provides individual deep analysis of 12 papers and engineering artifacts spanning three interconnected frontiers of agentic AI: (1) autonomous scientific research agents that self-organize, critique, and iterate toward discovery; (2) skill ecosystems that treat agent capabilities as discoverable, composable, and governable packages; and (3) infrastructure innovations around MCP that drastically reduce token cost and enable production-grade multi-agent orchestration. Each entry covers core innovation, architecture, key results, and concrete adoption pathways for Lyra — the personal super-intelligent Deep Research AI Researcher Agent.

**Papers/Repos Analyzed:**

| # | Name | Identifier | Category |
|---|------|-----------|----------|
| 1 | AutoScientists | arXiv:2605.28655 | Auto-Scientist |
| 2 | VirSci | arXiv:2410.09403 | Auto-Scientist |
| 3 | AutoResearchClaw | github.com/aiming-lab/AutoResearchClaw | Auto-Scientist |
| 4 | SkillNet | arXiv:2603.04448 | Skills |
| 5 | Contractual Skills | arXiv:2605.22634 | Skills |
| 6 | Skill Weaving | arXiv:2605.22205 | Skills |
| 7 | Code Execution with MCP | Anthropic Engineering Blog | MCP |
| 8 | Multi-Agent Research System | Anthropic Engineering Blog | MCP / Multi-Agent |
| 9 | GenesisFunc | arXiv:2605.28835 | Multi-Agent Training |
| 10 | CollabCoder | arXiv:2604.13946 | Multi-Agent Code |
| 11 | Cross-Team Collaboration CTC | arXiv:2406.08979 | Multi-Agent Code |
| 12 | DRT | arXiv:2412.17498 | Multi-Agent Reasoning |

---

## 1. AutoScientists — Decentralized Self-Organizing Research Teams

**Paper.** Shanghua Gao, Ada Fang, Marinka Zitnik — *AutoScientists: Self-Organizing Agent Teams for Long-Running Scientific Experimentation* — arXiv:2605.28655 — Harvard Medical School / Kempner Institute / Broad Institute — May 27, 2026. Underlying agent runtime: Claude Code (Claude Sonnet 4.6).

**One-line definition.** AutoScientists replaces the central-planner multi-agent paradigm with a decentralized, self-organizing research community where agents spontaneously form teams around promising hypotheses, critique each other's proposals before spending compute ("critique-before-spend"), and autonomously merge, split, or pivot when research directions stagnate — achieving 74.4% average leaderboard percentile on BioML-Bench (vs. 66.07% for prior SOTA) and 1.9x faster convergence on GPT nanochat training.

### Core Innovation

The central insight is that long-running scientific experimentation is not bottlenecked by the ability to generate candidate hypotheses, but by the ability to manage exploration direction, detect stagnation, reuse failure knowledge, and enable agents to collaborate like a real human lab. Prior systems (AI Scientist, AutoResearch) use a fixed "generate -> execute -> evaluate" loop with a single agent or a central orchestrator. AutoScientists abandons the orchestrator entirely in favor of emergent team formation.

Three design elements make this work:

1. **Critique-before-spend.** Before any experiment consumes GPU budget, multiple agents write structured peer reviews of each other's proposals in a shared forum. Only proposals that survive critique proceed to execution. This converts an expensive resource-allocation problem (running experiments) into a cheap deliberation problem (reviewing proposals).

2. **Stagnation reorganization.** When a research direction ceases producing improvements, agents autonomously merge, split, or pivot — without a central scheduler. A "dead-end registry" prevents re-exploration of failed paths.

3. **Shared state as coordination medium.** Agents interact through a shared state S containing: current champion solution, experiment log, research forum, team queue, and dead-end registry. No agent "owns" another agent; coordination is emergent from read/write access to S.

### Architecture

```
Shared State S = {
  champion: current best solution,
  experiment_log: all prior runs + outcomes,
  forum: threaded critique/discussion,
  team_queue: active and pending teams,
  dead_end_registry: failed directions + why
}

Agent lifecycle:
  1. Read S -> identify under-explored directions or stale teams
  2. Propose hypothesis in forum
  3. Receive critiques from peer agents
  4. If proposal survives critique -> form/join team -> execute experiment
  5. Write results back to S
  6. If no improvement for k iterations -> trigger reorganization
```

### Key Results

| Benchmark | AutoScientists | Prior SOTA | Delta |
|-----------|:---:|:---:|:---:|
| BioML-Bench (24 tasks) avg. percentile | **74.4%** | 66.07% (AutoResearch) | +8.33% |
| GPT nanochat convergence (experiments) | **34** | 65 (AutoResearch) | 1.9x faster |
| ProteinGym ACE2-Spike rho | **0.840** | 0.747 | +12.5% |
| ProteinGym 217-task avg. rho | **0.700** | 0.657 (supervised best) | +6.5% |

- Only system across all 24 BioML-Bench tasks to produce viable output on every task.
- Drug discovery domain showed the largest improvement margin.
- On GPT nanochat (from a starting point where single-agent had fully saturated): AutoScientists found 7 further improvements; AutoResearch found 0.

### Lyra Adoption

**Immediate (Tier 1):** The critique-before-spend pattern is directly portable to Lyra's research pipeline. Before executing any expensive deep-research trajectory (multi-source retrieval, long-context synthesis), Lyra should run a lightweight multi-perspective critique loop where subagents review the proposed research plan and reject underspecified or redundant queries. This costs tokens but saves latency and compute on dead-end trajectories.

**Medium-term (Tier 2):** The shared-state coordination model (forum + dead-end registry + experiment log) maps directly to Lyra's multi-session continuity layer. Replace the BioML-specific experiment log with a research-trajectory log; replace the dead-end registry with a "failed query pattern" store; reuse the forum pattern for cross-trajectory knowledge sharing.

**Long-term (Tier 3):** Emergent team formation without a central orchestrator is the end-state for Lyra's multi-agent research architecture. Lyra's planner should evolve from "one lead agent delegates to workers" toward "agents self-organize around sub-questions discovered during research."

---

## 2. VirSci — Virtual Scientist Teams for Idea Generation

**Paper.** Haoyang Su, Renqi Chen, Shixiang Tang et al. (13 authors) — *Many Heads Are Better Than One: Improved Scientific Idea Generation by A LLM-Based Multi-Agent System* — arXiv:2410.09403 — October 2024. Venue: ACL 2025 Main Conference. Code: github.com/open-sciencelab/Virtual-Scientists.

**One-line definition.** VirSci simulates a collaborative team of scientist agents (built as RAG-grounded "digital twins" of real researchers) through a five-stage pipeline — collaborator selection, topic discussion, idea generation, novelty assessment, abstract generation — achieving +13.8% alignment with contemporary research and +44.1% potential impact over single-agent SOTA, while reproducing established Science of Science principles (e.g., fresh teams produce more innovative research).

### Core Innovation

VirSci's core contribution is demonstrating that multi-agent collaboration produces measurably better scientific ideas than single-agent generation — not merely because "more LLM calls = better," but because structured disagreement, role specialization, and diversity of perspective matter in ways that map to known social-science findings about human research teams.

The "digital twin" construction is the key enabler: each agent is grounded in a real scientist's publication history via RAG over a knowledge bank, giving each agent a distinct research persona rather than generic role-play prompts. When these grounded personas interact, the system reproduces Science of Science findings (fresh teams = more innovative; diverse teams = broader ideas) as emergent behaviors, not as programmed rules.

### Architecture

Five-stage pipeline:

1. **Collaborator Selection.** A lead agent analyzes the research topic and selects experts from a pool of digital-twin agents based on publication-history match.
2. **Topic Discussion.** Selected agents engage in structured, multi-turn dialogue about the research question.
3. **Idea Generation.** Inter-team and intra-team refinement loops produce candidate research ideas.
4. **Novelty Assessment.** Each idea is benchmarked against past literature (via the knowledge bank) and contemporary papers to score novelty.
5. **Abstract Generation.** The winning idea is expanded into a structured scientific abstract.

### Key Results

- +13.8% alignment with contemporary research trends over single-agent generation
- +44.1% potential impact score over single-agent baselines
- Emergent social behaviors match established Science of Science principles
- VirSci 2.0 (April 2025) scales to million-agent collaboration scenarios

### Lyra Adoption

**Immediate (Tier 1):** The RAG-grounded persona construction maps directly to Lyra's need for diverse research perspectives. Instead of prompting "act as a skeptical reviewer," Lyra should construct reviewer personas from actual literature clusters in the research domain — retrieval-grounded, not prompt-grounded.

**Medium-term (Tier 2):** The five-stage VirSci pipeline is a template for Lyra's research-ideation module: collaborator selection becomes "sub-question decomposition with expert assignment"; novelty assessment becomes "claim verification against retrieved evidence."

**Long-term (Tier 3):** The Science of Science emergent behaviors suggest Lyra should measure and optimize for team-composition diversity metrics (publication-venue diversity, methodological diversity, temporal diversity) when assigning subagents to research sub-questions.

---

## 3. AutoResearchClaw — Fully Autonomous Research from Idea to Paper

**Repo.** aiming-lab/AutoResearchClaw — github.com/aiming-lab/AutoResearchClaw — 11,900+ stars — MIT License.

**One-line definition.** AutoResearchClaw executes a 23-stage research pipeline across 8 phase groups (topic definition -> literature discovery -> knowledge synthesis -> experiment design -> sandbox execution with self-healing -> multi-agent analysis with PIVOT/REFINE decisions -> paper drafting with peer review -> final output with 4-layer citation verification) that takes a single research idea as input and produces a complete LaTeX paper with verified references, experiment code, charts, and peer-review artifacts as output.

### Core Innovation

AutoResearchClaw's distinguishing contribution is the completeness of the closed loop — and specifically, two mechanisms that address the reliability problems that plague autonomous research systems:

1. **4-layer citation anti-hallucination.** Every reference passes through: (1) arXiv ID validation, (2) CrossRef/DataCite DOI verification, (3) Semantic Scholar title fuzzy match (>= 0.80 similarity), (4) LLM relevance scoring. Any failure at any layer triggers automatic removal. This is the most thorough citation-verification pipeline in any open-source research agent and directly addresses the "fake reference" problem.

2. **PIVOT / REFINE / PROCEED decision loop (Stage 15).** After seeing experimental results, the system does not blindly proceed to paper writing. It can PIVOT (generate new hypotheses), REFINE (tune parameters and re-run), or PROCEED (continue to drafting). This decision is made by a multi-agent analysis panel, not a single threshold check.

Additional innovations: hardware-aware code generation (auto-detects CUDA/MPS/CPU), self-healing execution with up to 10 auto-fix iterations, and MetaClaw self-evolution (lessons extracted from each run with 30-day time decay; +18.3% robustness in controlled experiments).

### Architecture

```
Phase Group A: Topic Definition       (Stages  1-2)  Init + Decomposition
Phase Group B: Literature Discovery   (Stages  3-6)  Search -> Collect -> Screen [gate] -> Extract
Phase Group C: Knowledge Synthesis    (Stages  7-8)  Analyze -> Multi-Agent Debate -> Hypothesize
Phase Group D: Experiment Design      (Stages  9-11) Design [gate] -> Hardware-Aware Code -> Plan
Phase Group E: Experiment Execution   (Stages 12-13) Sandbox Execute -> Self-Heal (up to 10x)
Phase Group F: Analysis & Decision    (Stages 14-15) Multi-Agent Analysis -> PIVOT/REFINE/PROCEED
Phase Group G: Paper Drafting         (Stages 16-19) Outline -> Draft -> Multi-Agent Peer Review -> Revise
Phase Group H: Finalization           (Stages 20-23) Quality Gate -> Archive -> LaTeX Export -> 4-Layer Citation Verify
```

Deliverables: `paper.tex`, `paper_draft.md`, `references.bib`, `verification_report.json`, experiment code and results, auto-generated charts, multi-agent review comments.

### Key Results

- 11,900+ GitHub stars and rapid community adoption
- 4-layer citation verification eliminates hallucinated references
- MetaClaw self-evolution: +18.3% robustness improvement over non-learning baseline
- 6 human-intervention modes: full-auto, gate-only, checkpoint, step-by-step, co-pilot, custom

### Lyra Adoption

**Immediate (Tier 1):** The 4-layer citation verification pipeline should be adopted as Lyra's standard reference-validation module. Every citation in a Lyra-generated research report passes through: existence check (DOI/arXiv ID) -> content match (Semantic Scholar fuzzy title >= 0.80) -> relevance check (LLM scoring). This directly addresses the trustworthiness gap identified in AutoResearchBench.

**Medium-term (Tier 2):** The PIVOT/REFINE/PROCEED decision pattern should be integrated into Lyra's research trajectory control. After each evidence-gathering phase, a multi-perspective analysis panel decides whether to deepen the current direction, broaden the search, or finalize and synthesize.

**Long-term (Tier 3):** MetaClaw's self-evolution pattern — extract lessons, store with time decay, inject into future runs — is the template for Lyra's continuous-learning system across research sessions.

---

## 4. SkillNet — "npm for AI Skills"

**Paper.** ZJU-NLP, Alibaba, Tencent, Ant Group, Tongji University — *SkillNet: Create, Evaluate, and Connect AI Skills* — arXiv:2603.04448 — February 2026. Code: github.com/zjunlp/SkillNet. Platform: skillnet.openkg.cn.

**One-line definition.** SkillNet is an open infrastructure that treats AI agent skills as discoverable, installable, evaluable, and composable first-class packages — complete with search (500K+ skills via keyword + semantic vector), one-line install, auto-creation from GitHub/PDF/PPT/conversation logs, 5-dimensional automated evaluation, and a skill graph that discovers similarity, composition, dependency, and belonging relationships — delivering +40% average reward and -30% execution steps across ALFWorld, WebShop, and ScienceWorld benchmarks.

### Core Innovation

SkillNet's thesis is that AI skills today are where JavaScript packages were before npm: scattered across GitHub repos, Discourse threads, and personal dotfiles, with no standard discovery, no dependency management, no versioning, and no quality signal. SkillNet provides all four layers at once.

The most novel component is the **Skill Graph** — an automated system that discovers four relationship types between skills:

- `similar_to`: alternative implementations of the same capability
- `belong_to`: category membership in the 10-domain ontology
- `compose_with`: skills that can be chained into pipelines
- `depend_on`: hard dependencies (skill A requires skill B)

This graph enables queries like "find all skills that compose with pdf-parsing and can replace my current table-extraction skill" — impossible in current flat skill directories.

### Architecture

```
┌──────────────────────────────────────────────────┐
│                  SkillNet Platform                 │
├────────────┬────────────┬────────────┬────────────┤
│  Search     │  Install   │  Create    │  Evaluate  │
│  keyword +  │  one-line  │  auto-gen  │  5-dim     │
│  vector     │  download  │  from src  │  scoring   │
├────────────┴────────────┴────────────┴────────────┤
│                  Skill Graph                       │
│  similar_to │ belong_to │ compose_with │ depend_on │
├───────────────────────────────────────────────────┤
│          3-Layer Ontology                          │
│  Category Layer -> Relation Layer -> Bundle Layer  │
├───────────────────────────────────────────────────┤
│          500K+ Community Skills                    │
└───────────────────────────────────────────────────┘
```

5-Dimensional Evaluation: Safety, Completeness, Executability, Maintainability, Cost Awareness.

### Key Results

- +40% average reward across ALFWorld, WebShop, ScienceWorld
- -30% execution steps (more efficient trajectories)
- Robust across models: DeepSeek V3.2, Gemini 2.5 Pro, o4 Mini all benefit
- Strong generalization to unseen tasks
- Search and download are free and require no API key

### Lyra Adoption

**Immediate (Tier 1):** Lyra should integrate SkillNet as its skill discovery layer. Replace the current flat `skills/` directory with SkillNet-backed search and install. When Lyra encounters an unfamiliar research task, it queries SkillNet for relevant skills before attempting de novo implementation.

**Medium-term (Tier 2):** The 5-dimensional evaluation rubric should be applied to Lyra's internally developed skills. Every Lyra-created skill gets a safety/completeness/executability/maintainability/cost score before promotion to the active skill registry.

**Long-term (Tier 3):** Lyra's skill graph should be published as a SkillNet node, making Lyra's research capabilities discoverable by other agents and enabling cross-agent skill composition. The `compose_with` edge type enables Lyra to chain its own research sub-skills into novel pipelines.

---

## 5. Contractual Skills — GovernSpec Framework for Enterprise AI Agents

**Paper.** Ting Liu, SymbolicLight Research — *Contractual Skills: A GovernSpec Design Framework for Enterprise AI Agents* — arXiv:2605.22634 — May 2026. Code: github.com/SymbolicLight-AGI/contractual-skill.

**One-line definition.** Contractual Skills augment the standard `SKILL.md` format with explicit task-contract fields — When To Use, Goal, Permissions, Human Gates, Constraints, Evidence, Output, Quality Bar, Verification, Handoff — turning agent instructions from free-form prose into auditable, reviewable, and governable specifications that improved output quality across all 8 tested models while reducing high-risk tool attempts.

### Core Innovation

The paper identifies a structural gap in current agent-skill ecosystems: `SKILL.md` files encode agent behavior as prose that is human-readable but not machine-auditable, not testable, and not reviewable against a governance standard. The fix is not to replace prose with code, but to add structured contract fields that make the *semantic contract* explicit.

The key architectural insight is the separation of concerns between:
- **Skill contract** (what this skill promises, permits, and prohibits) — expressed in structured fields
- **Runtime enforcement** (what actually gets blocked) — handled by tool adapters, guardrails, permission systems

The contract does not replace enforcement; it gives enforcement something to align to. This is the same relationship that API specs have to API gateways: the spec declares intent; the gateway enforces it; both are necessary.

The 12-field model:

| Field | Governance Function |
|-------|-------------------|
| When To Use | Reduces mis-triggering |
| Goal | Reduces goal drift |
| Audience | Controls tone and granularity |
| Inputs | Prevents overconfidence from missing data |
| Permissions | Declares allowed/blocked tools, files, network |
| Human Gates | Conditions requiring human confirmation |
| Constraints | Hard rules and prohibitions |
| Evidence | Source requirements, fact-vs-inference separation |
| Output | Format, language, schema, length |
| Quality Bar | Criteria for trustworthy result |
| Verification | Pre-final self-checks |
| Handoff | Escalation and transfer rules |

### Key Results

- 960 text-generation outputs, 1,680 cross-judge records across 8 models
- Contractual skills scored higher than no-skill and minimal-skill baselines on all 8 models
- 192 simulated tool-call records: contractual skills reduced high-risk tool attempts, but effect varies by model
- Explicitly documents that contractual skills do not replace tool-level guardrails

### Lyra Adoption

**Immediate (Tier 1):** Lyra's existing skills should be retrofitted with the 12-field contract model. This makes every Lyra skill auditable and gives the verifier subagent concrete criteria to evaluate whether a skill invocation produced acceptable output.

**Medium-term (Tier 2):** The Human Gates field should be mapped to Lyra's autonomous-vs-supervised operating modes. Skills that require human confirmation (e.g., sending external emails, modifying production configurations) are automatically routed to supervised mode.

**Long-term (Tier 3):** Contractual Skills provide the specification layer for Lyra's self-modification capabilities. When Lyra proposes to modify its own skills, the contract fields become the review checklist — "does the modified skill still satisfy its declared Goal? Does it violate its declared Constraints?"

---

## 6. Skill Weaving — Modular Skillpacks for Efficient LLM Improvement

**Paper.** Zhuo Li et al. — *Skill Weaving: Efficient LLM Improvement via Modular Skillpacks* — arXiv:2605.22205 — May 21, 2026. Venue: ACL 2026.

**One-line definition.** Skill Weaving partitions a general-purpose LLM's capabilities into lightweight, domain-specific delta modules ("skillpacks") that can be added or removed without retraining the base model, compressed via SkillZip into inference-ready formats, and swapped at runtime — a 9B SkillWeave model surpasses a 32B monolithic LLM on multi-task and agentic benchmarks while achieving up to 4x speedup.

### Core Innovation

The paper addresses a fundamental tension in LLM deployment: general-purpose models are expensive to serve (large memory footprint, high latency), but task-specific fine-tuned models fragment the deployment surface and require retraining for each new capability. Skill Weaving proposes a middle path: keep one base model, and swap in compressed domain-specific delta modules on demand.

The modules are "skillpacks" — lightweight weight deltas that reorganize and refine the model's internal knowledge for a specific domain. SkillZip compresses these deltas into compact formats, enabling multiple skillpacks to coexist within a fixed memory budget. Skillpacks are composable and additive: adding a new skill does not require retraining or degrading existing skills, unlike multi-task fine-tuning where new tasks often interfere with old ones.

### Architecture

```
Base LLM (e.g., 9B)
    │
    ├── Skillpack A (code generation)       <- loaded on demand
    ├── Skillpack B (scientific reasoning)  <- loaded on demand
    ├── Skillpack C (creative writing)      <- loaded on demand
    │   ...
    └── SkillZip compression <- keeps total memory within budget

Runtime:
  1. Task classifier selects relevant skillpack(s)
  2. SkillZip decompresses into inference-ready format
  3. Base model + skillpack delta = specialized model
  4. After task completion, skillpack can be evicted
```

### Key Results

- 9B SkillWeave model outperforms 32B monolithic LLM on multi-task and agentic benchmarks
- Up to 4x inference speedup vs. running the larger model
- Skillpacks are additive: adding a new skill does not degrade existing skills
- Memory budget stays fixed regardless of number of skillpacks (only active ones consume memory)

### Lyra Adoption

**Immediate (Tier 1):** The skillpack concept maps directly to Lyra's research-mode specialization. Instead of running a single large model for all research phases, Lyra should maintain domain-specific skillpacks: a literature-search pack, a statistical-analysis pack, a writing-and-citation pack. Each pack activates only during its relevant phase.

**Medium-term (Tier 2):** SkillZip-like compression for Lyra's research context. Long research trajectories produce large context artifacts; compressing these into reusable "research skillpacks" that can be reloaded across sessions reduces the cost of session continuity.

**Long-term (Tier 3):** Composable skillpacks enable Lyra to specialize for radically different research domains without model retraining — add a genomics skillpack for bio papers, remove it and add an economics skillpack for policy analysis, all on the same base model.

---

## 7. Code Execution with MCP — Anthropic Engineering Blog

**Source.** Adam Jones, Conor Kelly — *Code Execution with MCP: Building More Efficient Agents* — Anthropic Engineering Blog, October 2025. URL: anthropic.com/engineering/code-execution-with-mcp.

**One-line definition.** Instead of exposing MCP tools as direct function-calling syntax (loading all tool definitions upfront and passing intermediate results through the context window), present MCP servers as code APIs within a filesystem sandbox — the agent writes TypeScript to interact with them — achieving 98.7% token reduction (150K -> 2K tokens for tool definitions) and enabling progressive tool discovery, context-efficient data processing, and persistent skill storage.

### Core Innovation

The post identifies a scaling ceiling for MCP-based agents: as the number of connected MCP servers grows, loading all tool definitions upfront burns tens of thousands of tokens before the model processes a single request, and every intermediate tool result passes through the context window — even when it just needs to be piped to another tool.

The solution is an architectural inversion: instead of the model calling tools directly and receiving full results in-context, the model writes code that calls tool APIs, and the code executes in a sandbox. Results are filtered, aggregated, and transformed in the execution environment before the model sees a compact summary. This is sometimes called "Code Mode" (Cloudflare's term for the same pattern).

Two mechanisms drive the token savings:

1. **Progressive tool discovery.** Tools are not loaded upfront. The agent explores a `./servers/` directory at runtime, loading only the tools needed for the current task. Tool definitions drop from ~150K tokens to ~2K tokens.

2. **In-sandbox data processing.** Filtering 10,000 rows down to 5, computing aggregates, joining datasets — all happen in the execution environment. The model sees only the final 5 rows, not the intermediate 10,000.

Additional benefits: tighter control flow (loops/conditionals in code vs. chained LLM calls), privacy preservation (PII can be tokenized so the model never sees it), and skill persistence (reusable functions saved as `SKILL.md` files in the sandbox).

### Architecture

```
Traditional MCP:
  Agent -> [load all tools: 150K tokens] -> call tool -> [full result in context] -> call next tool

Code Execution MCP:
  Agent -> [explore ./servers/: 2K tokens] -> write TypeScript code ->
    Sandbox executes code -> code calls tool APIs -> code filters/aggregates ->
    [compact summary in context: ~500 tokens]
```

### Key Results

- 98.7% token reduction for tool definitions (150K -> 2K tokens)
- 10x faster task completion for multi-step tool workflows
- Privacy-preserving: intermediate results stay in sandbox by default
- Skills persist across sessions as sandbox files

### Lyra Adoption

**Immediate (Tier 1):** Lyra's MCP tool-calling should adopt the code-execution pattern immediately. All research tools (search, fetch, parse) should be exposed as code APIs, not direct tool calls. This alone cuts Lyra's token consumption per research trajectory by an estimated 60-80%.

**Medium-term (Tier 2):** Progressive tool discovery should replace Lyra's current "load all MCP servers at startup" pattern. Research tools are loaded lazily based on the current research phase: literature-search tools during discovery, statistical tools during analysis, citation tools during writeup.

**Long-term (Tier 3):** The sandbox-as-persistent-workspace pattern enables Lyra to accumulate reusable research functions across sessions — a code library that grows with usage, stored as `SKILL.md` files in the sandbox filesystem.

---

## 8. Anthropic Multi-Agent Research System — Production Architecture

**Source.** Jeremy Hadfield, Barry Zhang, Kenneth Lien, Florian Scholz, Jeremy Fox, Daniel Ford — *How We Built Our Multi-Agent Research System* — Anthropic Engineering Blog, June 13, 2025. URL: anthropic.com/engineering/built-multi-agent-research-system.

**One-line definition.** Anthropic's production research system (powering Claude's "Research" feature) uses an orchestrator-worker architecture where a LeadResearcher (Claude Opus 4) analyzes queries, develops research strategies, and spawns parallel subagents (Claude Sonnet 4) with independent context windows — achieving +90.2% over single-agent Claude Opus 4 on internal research evaluations, with token usage alone explaining 80% of performance variance.

### Core Innovation

This is the most important multi-agent engineering artifact of 2025 because it comes from a team that built and shipped a production system at scale, and they are unusually candid about what worked and what did not. The central finding challenges both the "just use one good agent" and the "always use multi-agent" camps: multi-agent helps dramatically for breadth-first queries (many independent exploration directions) but adds cost without benefit for depth-first queries (single chain of reasoning).

The 8 prompt-engineering principles are the post's most actionable contribution:

1. **Think like your agents.** Design the orchestrator's reasoning to match how subagents actually process information.
2. **Teach the orchestrator how to delegate.** Explicitly train the lead to identify parallelizable sub-questions.
3. **Scale effort to query complexity.** Simple queries get single-agent; complex queries fan out.
4. **Tool design and selection are critical.** The quality of search tools dominates model quality in research tasks.
5. **Let agents improve themselves.** Agents refine their own search strategies based on intermediate results.
6. **Start wide, then narrow down.** Broad exploration first; deep dive only on promising leads.
7. **Guide the thinking process.** Structured reasoning templates outperform open-ended reasoning.
8. **Parallel tool calling transforms speed and performance.** Independent tool calls should never be sequential.

### Architecture

```
User Query
    │
    v
LeadResearcher (Claude Opus 4)
    │
    ├─ Analyze query -> develop research strategy
    ├─ Spawn parallel subagents (Claude Sonnet 4)
    │   ├── Subagent 1: independent context window, web search
    │   ├── Subagent 2: independent context window, Google Workspace
    │   ├── Subagent 3: independent context window, academic databases
    │   └── Subagent N: ...
    ├─ Compress and aggregate subagent findings
    ├─ Synthesize final report
    │
    v
CitationAgent -> add standardized source citations
    │
    v
Final Research Report
```

Token economics: Single-agent ~4x chat tokens. Multi-agent ~15x chat tokens. Economically viable only for high-value, highly parallelizable tasks.

### Key Results

- +90.2% performance improvement over single-agent Claude Opus 4
- Token usage alone explains 80% of performance variance
- Up to 90% reduction in research time for complex queries via parallel execution
- 200K-token context windows get truncated; memory system persists research plans across truncation boundaries

### Lyra Adoption

**Immediate (Tier 1):** Adopt the 8 prompt-engineering principles as Lyra's orchestrator design guidelines. Principle 3 ("scale effort to query complexity") is directly actionable: classify incoming research queries as breadth-first or depth-first, and select single-agent or multi-agent execution accordingly.

**Medium-term (Tier 2):** Implement the orchestrator-worker architecture with model tiering: Lyra's lead researcher uses a reasoning-heavy model (Opus-class), while parallel subagents use lighter models (Sonnet/Haiku-class) for literature retrieval, data extraction, and fact-checking.

**Long-term (Tier 3):** The memory system that persists research plans across 200K-token context truncation boundaries is the pattern for Lyra's infinite-research-session capability. Research state checkpoints at context boundaries, with automatic resumption.

---

## 9. GenesisFunc — Multi-Agent Function-Calling Training Data Generation

**Paper.** Hao-Xiang Xu, Chong Deng, Jiaqing Liu, Wen Wang, Qian Chen, Lujia Bao, Xiangang Li, Zhen-Hua Ling — *GenesisFunc: Multi-Agent Data Generation for Accurate and Generalizable Function-Calling* — arXiv:2605.28835 — May 2026. Venue: ACL 2026 Main.

**One-line definition.** GenesisFunc is an automated pipeline that uses a multi-agent framework to generate diverse, high-quality function-calling dialog data from verified public-benchmark tools, reinforced by a multi-stage evaluation system; an 8B model fine-tuned on this synthetic data matches API-based model function-calling capabilities and generalizes strongly to unseen tools.

### Core Innovation

The function-calling training data problem has the same structure as the Claw-agent training data problem: real annotated data is scarce and expensive; synthetic pipelines produce unreliable outputs (hallucinated APIs, limited tool diversity, weak quality signals). GenesisFunc solves this with two design choices:

1. **Start from verified tools.** Instead of generating synthetic tools (which produces hallucinated APIs), GenesisFunc draws tools from established public benchmarks where tool schemas are known-correct. This anchors the synthetic data in real, verifiable tool definitions.

2. **Multi-agent generation + multi-stage evaluation.** Multiple agents collaborate to produce dialog data covering diverse scenarios, and a multi-stage evaluation pipeline verifies accuracy at each stage. This is the data-generation analog of the "critique-before-spend" pattern: reject low-quality training samples before they enter the fine-tuning dataset.

The result is a synthetic dataset that trains an 8B model to function-calling performance competitive with much larger API-based models — a data-quality win, not a model-scale win.

### Architecture

```
Verified Tools (from public benchmarks)
    │
    v
Multi-Agent Dialog Generation
    ├── Scenario diversity agent
    ├── Dialog generation agent
    └── Consistency checking agent
    │
    v
Multi-Stage Evaluation Pipeline
    ├── Stage 1: Schema validity check
    ├── Stage 2: Semantic coherence check
    └── Stage 3: Tool-call accuracy check
    │
    v
Filtered Synthetic Dataset
    │
    v
Fine-tune 8B Model -> Function-Calling Agent
```

### Key Results

- 8B fine-tuned model outperforms similarly sized open-source models on both in-domain and out-of-domain function calling
- Reaches function-calling capabilities comparable to API-based models
- Strong scalability to downstream tools not seen during training
- Multi-stage evaluation eliminates low-quality samples before they enter training

### Lyra Adoption

**Immediate (Tier 1):** GenesisFunc's "start from verified tools" principle should guide Lyra's tool-definition strategy. Every tool in Lyra's MCP registry should originate from a verified schema (public benchmark, official API spec, or validated by execution), not from LLM-generated tool descriptions.

**Medium-term (Tier 2):** The multi-agent dialog-generation pipeline can generate Lyra-specific training data for research-tool interactions. Seed with Lyra's actual research trajectories; use multi-agent generation to create diverse variations; filter through multi-stage evaluation.

**Long-term (Tier 3):** Continuous fine-tuning of Lyra's function-calling abilities using GenesisFunc-style synthetic data generation, triggered automatically when new tools are added to Lyra's MCP registry.

---

## 10. CollabCoder — Plan-Code Co-Evolution via Collaborative Decision-Making

**Paper.** Duy Tung Doan, Quang Huy Phung, Dzung Nguyen, Khac-Hoai Nam Bui — *CollabCoder: Plan-Code Co-Evolution via Collaborative Decision-Making for Efficient Code Generation* — arXiv:2604.13946 — April 2026. Venue: ACL 2026 Findings.

**One-line definition.** CollabCoder replaces the static "plan then code" pipeline with a dynamic co-evolution loop where a Plan Module and a Code Module collaboratively decide which module executes next during debugging — adaptively switching between plan refinement and code revision — achieving 11-20% improvement over strong baselines on LiveCodeBench and xCodeEval while reducing API calls by 4-10 per execution.

### Core Innovation

The standard multi-agent code-generation pipeline is rigid: plan first, then code, then debug. This wastes compute because not all bugs require plan revision (sometimes the plan is correct but the implementation is wrong) and not all plan revisions require full replanning (sometimes a local fix suffices). CollabCoder's collaborative decision-making mechanism decides at each step whether to refine the plan or revise the code, based on the current debugging state.

This maps to how human developers actually debug: they don't always go back to the whiteboard when a test fails; they decide — sometimes subconsciously — whether the problem is architectural (fix the plan) or implementational (fix the code). CollabCoder makes this decision explicit and learned.

The efficiency gains are as important as the accuracy gains. By avoiding unnecessary plan revisions, CollabCoder saves 4-10 API calls per execution. The savings increase with problem difficulty — precisely when token budgets are most strained.

### Architecture

```
Problem Statement
    │
    v
Plan Module <-----------+
    │                   │
    v                   │
Code Module             │
    │                   │
    v                   │
Execution + Test        │
    │                   │
    v                   │
Collaborative Decision  │
    ├── "Fix Plan" -----+
    ├── "Fix Code" -----+ (loop back to Code Module)
    └── "Done" -> Output
```

### Key Results

- 11-20% improvement over strong baselines on LiveCodeBench and xCodeEval
- 4-10 fewer API calls per execution vs. static plan-then-code pipelines
- Efficiency gains increase with problem difficulty
- Matches or exceeds SOTA methods while reducing computational overhead

### Lyra Adoption

**Immediate (Tier 1):** Adopt the plan-code co-evolution pattern for Lyra's code-generation tasks. When Lyra generates analysis scripts or visualization code, use a lightweight Plan Module + Code Module with collaborative decision-making instead of a single generate-execute-debug loop.

**Medium-term (Tier 2):** Generalize the co-evolution pattern beyond code. Lyra's research synthesis has the same structure: a research-plan module and an evidence-synthesis module that should co-evolve, with a collaborative decision mechanism choosing whether to revise the research plan or gather more evidence.

**Long-term (Tier 3):** The collaborative decision mechanism can be trained on Lyra's own debugging history, learning when plan revisions vs. implementation fixes are most effective for different classes of research tasks.

---

## 11. Cross-Team Collaboration CTC — Parallel Multi-Team Decision Paths

**Paper.** Zhuoyun Du, Chen Qian, Wei Liu, Zihao Xie, Yifei Wang, Yufan Dang, Weize Chen, Cheng Yang — *Multi-Agent Software Development through Cross-Team Collaboration* — arXiv:2406.08979 — June 2024. Venue: ACL 2025 Findings. Code: github.com/OpenBMB/ChatDev (macnet branch).

**One-line definition.** CTC (Cross-Team Collaboration, also called Croto) extends the ChatDev lineage by running multiple agent teams in parallel on the same development task — each team independently produces a decision path, teams exchange and aggregate solutions at critical phases, and low-quality content is greedily pruned — achieving quality score 0.840 vs. ChatDev's 0.779 on software generation and generalizing to non-code domains like story generation.

### Core Innovation

Single-team multi-agent frameworks (ChatDev, MetaGPT) produce exactly one decision path through the solution space. This is fragile: a single poor decision at any phase propagates through the entire pipeline. CTC's cross-team aggregation breaks this fragility by exploring multiple paths in parallel and merging the best elements from each.

The key algorithmic components:

1. **Single-Team Proposal.** Each team independently generates a complete solution.
2. **Cross-Team Aggregation.** At critical phases, teams exchange insights. This is not majority voting — it is structured aggregation that identifies complementary strengths across teams.
3. **Greedy Pruning.** Low-quality content is filtered out before it pollutes downstream phases.
4. **Hierarchy Partitioning.** Teams are grouped to manage communication overhead as team count scales — preventing the O(n^2) communication blowup that would make many-team systems impractical.

The framework's generalization to story generation (ROCStories dataset) is significant: it shows that cross-team collaboration is a domain-independent pattern, not a code-specific optimization.

### Architecture

```
Task Input
    │
    ├── Team 1 --> Decision Path 1 --+
    ├── Team 2 --> Decision Path 2 --+
    ├── Team 3 --> Decision Path 3 --+
    │   ...                          │
    └── Team N --> Decision Path N --+
                                     │
                                     v
                           Cross-Team Aggregation
                           (at critical phases)
                                     │
                                     v
                           Greedy Pruning
                           (remove low-quality content)
                                     │
                                     v
                           Final Merged Solution
```

### Key Results

| Framework | Quality Score |
|-----------|:---:|
| ChatDev (baseline) | 0.779 |
| CTC (Croto) | **0.840** |
| MetaGPT | below CTC |
| GPT-Engineer | below CTC |
| AgentVerse | below CTC |

- Generalizes to story generation (ROCStories), demonstrating domain independence
- Hierarchy partitioning keeps communication overhead manageable as team count scales

### Lyra Adoption

**Immediate (Tier 1):** CTC's multi-path exploration pattern should be applied to Lyra's research question decomposition. When Lyra decomposes a complex research question, spawn multiple decomposition teams in parallel, aggregate the best sub-question structures, and prune redundant or low-quality sub-questions.

**Medium-term (Tier 2):** Cross-team aggregation at critical phases maps to Lyra's evidence-synthesis stage. Multiple synthesis teams produce independent syntheses; cross-team aggregation identifies complementary findings; greedy pruning removes unsupported claims.

**Long-term (Tier 3):** Hierarchy partitioning enables Lyra to scale to very large research questions that require dozens of parallel exploration threads, without the O(n^2) communication overhead collapsing the token budget.

---

## 12. DRT — Multi-Agent Thought-Sample Synthesis for Complex Reasoning

**Paper.** Jiaan Wang, Fandong Meng, Yunlong Liang, Jie Zhou (Tencent AI Lab) — *DRT: Deep Reasoning Translation via Long Chain-of-Thought* — arXiv:2412.17498 — December 2024 (v3: February 2025).

**One-line definition.** DRT generates long chain-of-thought reasoning data for machine translation using a three-agent iterative synthesis framework (Translator generates, Advisor critiques, Evaluator scores) that produces 22,264 samples averaging 500+ reasoning tokens each; fine-tuning a 7B model on this data yields +8.26 BLEU and +3.36 CometScore over the base model, with the 7B DRT model surpassing the 32B QwQ-Preview by 7.82 BLEU.

### Core Innovation

DRT addresses a domain where long chain-of-thought reasoning was thought to be inapplicable: machine translation. Math and coding benefit from explicit reasoning chains (equations, algorithms), but translation — especially of metaphors and similes — was assumed to require implicit linguistic knowledge. DRT shows that explicit multi-step reasoning about cultural context, figurative meaning, and target-language equivalents systematically improves translation quality for literary texts.

The three-agent synthesis framework is the mechanism that makes this data generation possible:

1. **Translator.** Iteratively translates the source sentence, refining based on feedback.
2. **Advisor.** Provides detailed feedback — explains why a literal translation fails, suggests cultural equivalents, identifies register mismatches.
3. **Evaluator.** Quantifies whether the current translation is better than the previous one. Terminates the loop when quality exceeds threshold.

The resulting reasoning chains are not mechanical "first do X, then do Y" steps. They are rich, deliberative text that reasons about metaphor, culture, register, and fluency — closer to a translator's internal monologue than to a math problem's derivation.

### Architecture

```
Source Sentence (simile/metaphor)
    │
    v
┌─────────────────────────────────────┐
│  Iterative Multi-Agent Loop          │
│                                      │
│  Translator -> generates translation │
│       │                              │
│       v                              │
│  Advisor -> critiques, suggests      │
│       │                              │
│       v                              │
│  Evaluator -> scores improvement     │
│       │                              │
│       +-- score < threshold? -> loop │
│       +-- score >= threshold? -> exit│
└─────────────────────────────────────┘
    │
    v
GPT-4o Polish -> Fluency refinement
    │
    v
Long-Thought Translation Sample
(500+ tokens of reasoning + final translation)
```

### Key Results

| Model | BLEU | CometScore |
|-------|:----:|:----------:|
| Qwen2.5-7B-Instruct (base) | baseline | baseline |
| DRT-o1-7B | **+8.26** | **+3.36** |
| Qwen2.5-14B-Instruct (base) | baseline | baseline |
| DRT-o1-14B | **+7.33** | **+1.66** |
| QwQ-32B-Preview | baseline | baseline |
| DRT-o1-7B vs. QwQ-32B | **+7.82** | **+1.46** |

- DRT-o1-7B outperforms QwQ-32B-Preview by 7.82 BLEU despite being 4.6x smaller
- Dataset: 22,264 long-thought MT samples from 400+ public-domain books, filtered to 63K metaphor/simile sentences

### Lyra Adoption

**Immediate (Tier 1):** The three-agent iterative synthesis pattern (generator + critic + evaluator) is directly applicable to Lyra's research-report generation. Replace single-pass report drafting with: Writer generates draft -> Critic provides structured feedback -> Evaluator scores against quality criteria -> loop until quality threshold met.

**Medium-term (Tier 2):** DRT's data-generation methodology should be applied to Lyra's research-reasoning training. Seed with Lyra's best research trajectories; use the three-agent framework to generate diverse variations with explicit reasoning chains; fine-tune Lyra's research-reasoning model on the resulting dataset.

**Long-term (Tier 3):** The finding that explicit reasoning chains improve even "intuitive" tasks (like metaphor translation) suggests Lyra should generate explicit reasoning traces for all research activities — including those currently treated as implicit (relevance judgments, source credibility assessments, synthesis decisions).

---

## Cross-Cutting Themes and Lyra Integration Roadmap

### Theme 1: Critique Before Execution

Three papers independently converge on the same pattern: AutoScientists (critique-before-spend), Contractual Skills (verification fields before invocation), and DRT (advisor critique before final output). This is not a coincidence — it reflects a structural property of agentic systems where execution is expensive and deliberation is cheap. **Lyra should adopt a universal "critique gate" before every expensive operation:** research-plan execution, long-context synthesis, and external communication.

### Theme 2: Skills as First-Class Packages

SkillNet, Contractual Skills, and Skill Weaving together define the emerging skill-ecosystem stack: discovery (SkillNet), governance (Contractual Skills), and efficient deployment (Skill Weaving). **Lyra should implement all three layers:** search + install via SkillNet, govern via contractual fields, and deploy via modular skillpacks that can be swapped without model retraining.

### Theme 3: MCP as Infrastructure, Not Just Protocol

Code Execution with MCP and the Anthropic Multi-Agent Research System show MCP evolving from a simple tool-call protocol into a full infrastructure layer: sandboxed code execution, progressive tool discovery, persistent skill storage, and production orchestrator-worker architectures. **Lyra's MCP integration should be rebuilt around code-execution semantics** (not direct tool-call semantics) to capture the 60-80% token reduction demonstrated in the Anthropic blog post.

### Theme 4: Multi-Agent for Breadth, Single-Agent for Depth

The Anthropic Multi-Agent Research System, CTC, CollabCoder, and AutoScientists all demonstrate that multi-agent architectures help when the task has parallelizable independent dimensions — but add cost without benefit for sequential reasoning chains. **Lyra's orchestration should be query-adaptive:** breadth-first research questions fan out to parallel subagents; depth-first questions stay single-agent with extended reasoning.

### Priority Integration Sequence

| Priority | Integration | Source | Effort | Impact |
|----------|------------|--------|--------|--------|
| P0 | Critique-before-execution gate | AutoScientists | Low | High |
| P0 | 4-layer citation verification | AutoResearchClaw | Low | High |
| P1 | Code-execution MCP pattern | Anthropic MCP Blog | Medium | High |
| P1 | SkillNet search + install | SkillNet | Low | Medium |
| P2 | Orchestrator-worker with model tiering | Anthropic MAS Blog | High | High |
| P2 | Contractual skill fields | Contractual Skills | Medium | Medium |
| P3 | Multi-path research decomposition | CTC | High | Medium |
| P3 | Plan-code co-evolution for analysis scripts | CollabCoder | Medium | Low |
| P4 | Skillpack modular deployment | Skill Weaving | High | Medium |
| P4 | Multi-agent training data generation | GenesisFunc / DRT | High | Medium |

---

**Document Version:** 1.0
**Next Update:** After Lyra integration of P0 items (critique gate + citation verification)
