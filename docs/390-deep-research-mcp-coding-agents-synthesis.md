# §3.19 Synthesis: Deep Research, MCP & Coding Agents — Deep Research

> **Master Prompt Section:** §3.19 | **Lyra Workstreams:** §4.15 Deep Research + §4.6 Tools + §4.8 MCP  
> **Covered:** Open Deep Research (LangChain), Tongyi DeepResearch (Alibaba 2510.24701), IterResearch (2511.07327), GPT Researcher, Agentic Reasoning Mind-Map (2502.04644), MCP Spec/Servers, Code Execution with MCP, OpenHands/OpenDevin, Anthropic Multi-Agent Research System, GAIA (2311.12983), AgentBench (2308.03688), Terminal-Bench (2601.11868), Ask-before-Plan (2406.12639), BLADE (2408.09667), STReasoner (2601.03248), CodeWiki (2510.24428), InsightAgent (2504.14822)

---

## 1. Open Deep Research — LangChain
**Code:** [github.com/langchain-ai/open_deep_research](https://github.com/langchain-ai/open_deep_research)

### Architecture
Configurable open-source deep research agent. Key components:
- **Planner:** Decomposes question into sub-questions
- **Researcher:** Searches web + retrieves documents per sub-question
- **Synthesizer:** Merges findings into cited report
- **Configurable:** Model, search depth, breadth, report format

### Lyra Adoption
- Reference architecture for Lyra's deep research pipeline
- LangChain-agnostic reimplementation in Lyra's native orchestration
- Configurable depth/breadth control → expose as `/deep-research --depth 3 --breadth 5`

---

## 2. Tongyi DeepResearch — Alibaba (⭐ Top Performer)
**Paper:** [arxiv.org/abs/2510.24701](https://arxiv.org/abs/2510.24701) | **Code:** [github.com/Alibaba-NLP/DeepResearch](https://github.com/Alibaba-NLP/DeepResearch)

### Core Idea
Open web agent on par with OpenAI Deep Research. Key innovations:
- **Multi-turn search refinement:** Agent refines search queries based on intermediate findings
- **Evidence chain:** Every claim traces back to source with confidence
- **Report generation:** Structured, cited, with confidence annotations

### Lyra Adoption
- **Search refinement loop:** Don't search once → search → evaluate → refine query → search again
- **Evidence chain:** Every claim in Lyra's research output has a provenance trail
- **Confidence annotation:** Mark each finding as [High/Medium/Low confidence]

---

## 3. IterResearch — Iterative Long-Horizon Deep Research
**Paper:** [arxiv.org/abs/2511.07327](https://arxiv.org/abs/2511.07327) | Alibaba, 2025

### Core Idea
MDP-style workspace reconstruction with **evolving report-as-memory**:
- Report is the memory — updated incrementally as research progresses
- Periodic insight synthesis to prevent context suffocation
- Re-reads own report to identify gaps → targeted re-search

### Key Innovation
**Report-as-memory:** The document being written IS the memory. No separate memory system — the evolving report captures all findings, and the agent re-reads it to decide what's missing.

### Lyra Adoption
- **Report-driven research:** Lyra's research agent writes + re-reads its own draft to identify gaps
- **Periodic synthesis:** Every N search rounds, synthesize findings to prevent context bloat
- **Gap-driven search:** "What's still missing from my report?" → search specifically for gaps

---

## 4. Agentic Reasoning Mind-Map (⭐ User-Flagged Standout)
**Paper:** [arxiv.org/abs/2502.04644](https://arxiv.org/abs/2502.04644) | Wu et al., 2025

### Core Idea
Tool-using agents for deep research with a **structured Mind-Map knowledge graph** as memory for long reasoning chains. Three tools:
1. **Web Search:** Gather external evidence
2. **Code Execution:** Run computations, verify claims programmatically
3. **Mind-Map:** Structured KG that grows as research progresses — nodes are concepts, edges are relationships

### Key Innovation
Mind-Map as both memory AND reasoning substrate. Not just "store what you found" — the map STRUCTURE reveals insights (missing connections, contradictions, clusters).

### Lyra Adoption
- **Visual knowledge graph during research:** Lyra should build a mind-map visible to the user
- **Map-driven reasoning:** "These two findings connect via concept X — I should investigate that link"
- **Code execution for verification:** "This claim can be checked programmatically" → run code → update map

---

## 5. GPT Researcher — Autonomous Cited-Report Research
**Code:** [github.com/assafelovic/gpt-researcher](https://github.com/assafelovic/gpt-researcher)

### Architecture
```
Query → Sub-Question Generation → Parallel Web Search → 
Source Scraping → Information Extraction → Report Generation → Citation Formatting
```

### Lyra Adoption
- **Pipeline template** for Lyra's research agent
- **Citation quality:** Auto-verify citations actually support the claim (not just present)
- **Parallel search:** Fan out searches across sub-questions (Argus pattern from 381)

---

## 6. MCP — Model Context Protocol (Spec + Reference)
**Spec:** [github.com/modelcontextprotocol/modelcontextprotocol](https://github.com/modelcontextprotocol/modelcontextprotocol) | **Servers:** [github.com/modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers)

### 2026 Status
- 13,000+ servers, 97M monthly SDK downloads
- Stateless protocol coming (2026-07-28 Release Candidate)
- Tasks extension (long-running work with persistent handles)
- Authorization hardening (OAuth 2.0, OIDC, DPoP)
- Tool Search: progressive discovery, ~85% token overhead reduction
- Linux Foundation governance (Agentic AI Foundation, 100+ member orgs)

### Lyra Adoption
- **Deep MCP integration** (not shallow multi-protocol): MCP is consolidating as THE standard
- **Lazy tool discovery:** Load tool schemas on-demand, not at startup (Tool Search pattern)
- **Gateway pattern:** Centralized MCP Gateway + Registry for Lyra's tool ecosystem
- **Stateless transport:** Adopt 2026-07-28 stateless spec when released
- **Auth verification:** 40% of MCP servers have zero auth → Lyra must verify before connecting

---

## 7. Code Execution with MCP — Token Reduction Pattern
**Blog:** [anthropic.com/engineering/code-execution-with-mcp](https://www.anthropic.com/engineering/code-execution-with-mcp)

### Core Pattern
Instead of returning full code execution output in context (~50K tokens), return a **reference URL** (~100 tokens). Agent retrieves output only when needed. ~98.7% token reduction.

### Lyra Adoption
- **Lazy output retrieval:** Tool returns a reference, not the full output
- **On-demand expansion:** Agent calls `output.read(ref)` only when it needs to inspect results
- **Apply to ALL high-volume tools:** File reads, search results, code execution, API responses

---

## 8. Anthropic Multi-Agent Research System
**Blog:** [anthropic.com/engineering/built-multi-agent-research-system](https://www.anthropic.com/engineering/built-multi-agent-research-system)

### Architecture
Orchestrator-worker pattern optimized for research:
- **Orchestrator:** Decomposes question, assigns sub-tasks, synthesizes results
- **Workers:** Specialized by domain/tool (web search, code, data analysis, literature)
- **Result:** +90.2% vs single agent on research tasks

### Lyra Adoption
- Already aligned with Lyra's §4.13 swarm + §4.15 deep research
- Key detail: workers are domain-specialized, not generic — Lyra should do the same

---

## 9. OpenHands / OpenDevin — SOTA SWE-Agent Platform
**Code:** [github.com/All-Hands-AI/OpenHands](https://github.com/All-Hands-AI/OpenHands)

### Key Features
- SOTA SWE-bench Verified performance
- Docker-sandboxed agent execution
- Web UI + CLI + headless modes
- CodeAct: unified action space (code + shell + browser)

### Lyra Adoption
- **Study CodeAct action space** for Lyra's tool interface design
- **Sandboxing pattern:** Docker-per-agent isolation (complementary to worktree isolation)
- **Headless mode:** Lyra's background agent sessions should work like OpenHands headless

---

## 10. Terminal-Bench — Most Lyra-Relevant Benchmark
**Paper:** [arxiv.org/abs/2601.11868](https://arxiv.org/abs/2601.11868) | **Code:** [github.com/laude-institute/terminal-bench](https://github.com/laude-institute/terminal-bench)

### What It Tests
Containerized CLI agent tasks: 150+ real terminal operations (SSH, docker, git, package management, file operations, system administration). Most agents score <30%.

### Lyra Adoption
- **Primary benchmark for Lyra's terminal agent:** This is the most Lyra-relevant eval
- **Track score over time:** Current SOTA → Lyra's score → target
- **Regression suite:** Every Lyra release must pass Terminal-Bench

---

## 11. GAIA & AgentBench — General Agent Benchmarks

### GAIA (2311.12983)
General AI Assistant benchmark: 466 real-world questions requiring reasoning, multi-modality, web browsing, and tool use. Human: ~92%. Current agents: far below.

### AgentBench (2308.03688)
LLMs-as-agents across 8 environments: OS, database, knowledge graph, web, game, code, etc.

### Lyra Adoption
- **Lyra eval suite:** Terminal-Bench (primary) + GAIA (general) + AgentBench (comprehensive) + τ-bench (tool use)
- **Track all four** — different benchmarks measure different capabilities

---

## 12. Ask-before-Plan — Proactive Clarification
**Paper:** [arxiv.org/abs/2406.12639](https://arxiv.org/abs/2406.12639) | Zhang et al., 2024

### Core Idea
Agent predicts clarification needs from ambiguous instructions BEFORE planning. Clarification-Execution-Planning multi-agent framework.

### Lyra Adoption
- **Ambiguity detection:** Before Lyra starts a complex task, check: is this ambiguous?
- **Proactive clarification:** "I can interpret your request in 3 ways: A, B, C. Which did you mean?"
- **Prevent wasted work:** Clarifying upfront saves hours of wrong-direction execution

---

## 13. BLADE — Data-Driven Science Benchmark
**Paper:** [arxiv.org/abs/2408.09667](https://arxiv.org/abs/2408.09667) | Gu et al., 2024

Benchmark for LM agents on open-ended data-driven science: 12 datasets + expert ground-truth analyses.

### Lyra Adoption
- **Data science eval:** If Lyra targets data science tasks, BLADE is the benchmark
- **Multifaceted scoring:** Evaluates analytical decisions, not just final answers

---

## 14. STReasoner — Spatio-Temporal Reasoning
**Paper:** [arxiv.org/abs/2601.03248](https://arxiv.org/abs/2601.03248) | Emory/Microsoft/Griffith, Jan 2026

Domain-specific (time series). Transferable insight: multi-agent data-synthesis pipeline for reasoning-over-accuracy benchmarks.

---

## 15. CodeWiki — Automated Repo-Level Documentation
**Paper:** [arxiv.org/abs/2510.24428](https://arxiv.org/abs/2510.24428) | Late 2025

### Core Idea
Automated repo-level documentation across 7 languages:
- Hierarchical decomposition preserving architectural context
- Recursive multi-agent processing with dynamic task delegation
- Multi-modal synthesis (text + architecture diagrams)

### Lyra Adoption
- **Auto-documentation skill:** Lyra reads a codebase → produces structured documentation with diagrams
- **Directly serves §6 Docs/README deliverable**

---

## 16. InsightAgent — Interactive Research with Human Steering
**Paper:** [arxiv.org/abs/2504.14822](https://arxiv.org/abs/2504.14822) | Qiu et al., 2025

### Core Idea
Human-centered interactive agent for systematic reviews:
- Identifies relevant studies + generates summaries
- Visualizes corpus and agent trajectory for real-time human monitoring/feedback
- Human can steer at any point

### Lyra Adoption
- **Interactive deep research:** User watches research progress + can redirect mid-stream
- **Trajectory visualization:** Show what the agent searched, read, and concluded
- **Steering integration (§4.22):** Mid-research intervention: "focus more on X, skip Y"

---

## Synthesis: Lyra Deep Research Architecture

```
┌──────────────────────────────────────────────────────────────┐
│           Lyra Deep Research Pipeline (§4.15)                 │
│           (Synthesized from §3.19 + §3.6 + §3.5)             │
│                                                               │
│  INPUT: Research question                                     │
│       │                                                       │
│       ▼                                                       │
│  ┌──────────────────────────────────────────────────┐        │
│  │ Ambiguity Detection (Ask-before-Plan)            │        │
│  │ → Clarify if ambiguous before researching        │        │
│  └──────────────────────────────────────────────────┘        │
│       │                                                       │
│       ▼                                                       │
│  ┌──────────────────────────────────────────────────┐        │
│  │ Planner (Open Deep Research + IterResearch)      │        │
│  │ → Decompose into sub-questions                   │        │
│  │ → Generate search plan (depth × breadth)         │        │
│  └──────────────────────────────────────────────────┘        │
│       │                                                       │
│       ▼                                                       │
│  ┌──────────────────────────────────────────────────┐        │
│  │ Parallel Research (Argus Searcher-Navigator)     │        │
│  │ → Fan out to researcher agents per sub-question  │        │
│  │ → Each agent: web search + code exec + retrieval  │        │
│  │ → Build evidence graph (Mind-Map KG)             │        │
│  └──────────────────────────────────────────────────┘        │
│       │                                                       │
│       ▼                                                       │
│  ┌──────────────────────────────────────────────────┐        │
│  │ Evidence Assembly (Tongyi + IterResearch)        │        │
│  │ → Every claim source-traced with confidence       │        │
│  │ → Gap detection: re-read report, find missing    │        │
│  │ → Targeted re-search for gaps                    │        │
│  └──────────────────────────────────────────────────┘        │
│       │                                                       │
│       ▼                                                       │
│  ┌──────────────────────────────────────────────────┐        │
│  │ Synthesis & Report                                │        │
│  │ → Structured cited report                        │        │
│  │ → Confidence annotation per finding               │        │
│  │ → Human steering at any stage (InsightAgent)     │        │
│  └──────────────────────────────────────────────────┘        │
│                                                               │
│  TOOLS: Web search + Code execution + Document retrieval      │
│  + MCP servers (lazy discovery, gateway pattern)              │
│                                                               │
│  BENCHMARKS: Terminal-Bench + GAIA + AgentBench +            │
│  τ-bench + BrowseComp + BLADE                                │
└──────────────────────────────────────────────────────────────┘
```

## Implementation Priority

| Priority | Component | Effort | Impact |
|----------|-----------|--------|--------|
| **P0** | MCP deep integration (lazy discovery, gateway) | Medium | Foundation |
| **P0** | Ask-before-Plan ambiguity detection | Low | High |
| **P0** | Report-as-memory (IterResearch pattern) | Medium | High |
| **P1** | Mind-Map KG during research (Agentic Reasoning) | Medium | High |
| **P1** | Evidence chain with confidence (Tongyi pattern) | Medium | High |
| **P1** | Gap-driven re-search (IterResearch pattern) | Low | High |
| **P1** | Terminal-Bench eval integration | Low | Foundation |
| **P2** | Code execution verification of claims | Medium | Medium |
| **P2** | CodeWiki-style auto-documentation | Medium | Medium |
| **P2** | Interactive research with human steering | High | High |
| **P3** | Multi-modal report (text + diagrams) | High | Medium |
