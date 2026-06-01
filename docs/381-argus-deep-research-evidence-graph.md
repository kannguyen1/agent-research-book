# Argus: Evidence Assembly for Scalable Deep Research Agents

> **Paper:** [arxiv.org/abs/2605.16217](https://arxiv.org/abs/2605.16217) | **Date:** May 15, 2026  
> **Key Result:** BrowseComp 86.2 (surpasses all proprietary agents) with context <21.5K tokens  
> **Lyra Workstream:** §4.15 Deep Research

---

## Core Architecture: Searcher-Navigator

Argus treats deep research as **assembling a jigsaw from complementary evidence**:

```
┌─────────────────────────────────────────────────────────┐
│                   Argus Architecture                      │
│                                                           │
│  ┌─────────────────┐                                    │
│  │   Navigator      │  Maintains shared evidence graph   │
│  │   (orchestrator) │  • What's known?                   │
│  │                  │  • What's missing?                 │
│  │                  │  • What contradicts?               │
│  │                  │  • Dispatches Searchers            │
│  └──────┬───────────┘                                    │
│         │ dispatch                                       │
│         ▼                                                │
│  ┌──────────────────────────────────────────┐           │
│  │  Searcher 1  Searcher 2  ...  Searcher N │           │
│  │  (parallel,   (parallel,       (parallel │           │
│  │   independent  independent      independ.)│           │
│  │   searches)    searches)        searches) │           │
│  └──────────────────────────────────────────┘           │
│         │ return evidence                                │
│         ▼                                                │
│  ┌─────────────────┐                                    │
│  │   Navigator      │  Updates evidence graph            │
│  │   (synthesizer)  │  • Merges new evidence             │
│  │                  │  • Resolves contradictions         │
│  │                  │  • Identifies remaining gaps       │
│  │                  │  • Re-dispatches if needed         │
│  └──────┬───────────┘                                    │
│         │ final synthesis                                │
│         ▼                                                │
│  ┌─────────────────┐                                    │
│  │  Source-traced  │  Every claim linked to evidence     │
│  │  Final Answer   │  with provenance in the graph      │
│  └─────────────────┘                                    │
└─────────────────────────────────────────────────────────┘
```

## Key Design Decisions

1. **Shared evidence graph, not shared context:** Searchers don't read each other's full outputs — the Navigator maintains a structured graph of findings, gaps, and contradictions. This is how 64 parallel searchers fit under 21.5K tokens.

2. **Complementary dispatch:** Navigator asks "what evidence would complete this picture?" — not "search for X" — and dispatches searchers for missing pieces specifically.

3. **Contradiction-driven re-search:** When two searchers return conflicting evidence, the Navigator dispatches a third searcher specifically to resolve the contradiction.

4. **Source provenance:** Every claim in the final answer traces back to specific evidence nodes in the graph. No hallucinated citations.

## Results

- **BrowseComp: 86.2** — surpasses all proprietary agents benchmarked
- **64 parallel Searchers** on a 35B MoE backbone
- **Context stays under 21.5K tokens** (Navigator's evidence graph, not raw search results)
- Scales linearly with searcher count up to ~64, then diminishing returns

## Comparison with Other Deep Research Architectures

| System | Architecture | Key Innovation | Lyra Fit |
|--------|-------------|----------------|----------|
| **Argus** | Searcher-Navigator + evidence graph | Complementary dispatch, contradiction resolution | Best base architecture for §4.15 |
| **NanoResearch** (2605.10813) | Tri-level co-evolution: Skill Bank + Memory + SDPO planner | Learns from past research runs | Skill/Memory persistence layer |
| **Claw AI Lab** (2605.22662) | Lab-native platform, code harness, real-time dashboard | Connects codebases to runnable experiments | Execution/infra layer |
| **Google Co-Scientist** | Generate→Debate→Evolve, idea tournament | AlphaGo-inspired debate for hypothesis ranking | Hypothesis generation |
| **STRIDE** (SIGIR 2026) | Strategy→Control→Execution, Meta-Planner | Abstract reasoning skeletons before entity grounding | Planning layer |

## What Lyra Should Adopt

### Tier 1: Argus as Core Deep Research Architecture (§4.15)
- Navigator = Lyra's orchestrator agent
- Searchers = Lyra's sub-agents (each with browser + code execution + retrieval tools)
- Evidence graph = structured JSON/Markdown state file (NOT in context window)
- Source tracing = every claim in Lyra's research output linked to evidence

### Tier 2: NanoResearch Skill/Memory Persistence
- Skill Bank: reusable research skills learned from past runs
- Memory Module: what worked, what didn't, which sources were reliable
- SDPO Planner: learns user preferences for research depth/style over time

### Tier 3: Claw AI Lab Execution Layer
- Code harness connecting Lyra to local codebases/datasets
- Real-time dashboard showing research progress (phases, agents, findings)
- Experiment runner: hypothesis → code → execute → results → back to Navigator

### Combined Lyra Deep Research Architecture

```
User Question
     │
     ▼
┌─────────────────────────────────────────────┐
│  Meta-Planner (STRIDE-style)                │
│  • Abstract reasoning skeleton              │
│  • Decomposition into sub-questions         │
│  • Parallel/serial/fork-join scheduling     │
└──────────────┬──────────────────────────────┘
               │
               ▼
┌─────────────────────────────────────────────┐
│  Navigator (Argus-style)                    │
│  • Evidence graph management                │
│  • Gap identification                       │
│  • Contradiction resolution                 │
│  • Searcher dispatch                        │
└──────┬──────────────┬──────────────┬────────┘
       │              │              │
       ▼              ▼              ▼
   Searcher 1    Searcher 2    Searcher N
   (browser)     (code exec)   (retrieval)
       │              │              │
       └──────────────┴──────────────┘
               │
               ▼
┌─────────────────────────────────────────────┐
│  Synthesizer                                │
│  • Evidence-grounded report                 │
│  • Every claim source-traced                │
│  • Confidence scores per finding            │
└─────────────────────────────────────────────┘
```

## Caveats

- **35B MoE backbone:** Results are on a strong model. Performance on smaller/cheaper models needs validation.
- **BrowseComp-specific:** May not generalize to all research tasks. Need Lyra-specific eval.
- **Parallel searcher cost:** 64 searchers × search budget = significant token cost per query. Need cost-aware dispatch.
