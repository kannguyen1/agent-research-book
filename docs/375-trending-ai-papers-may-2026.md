# 🔥 Trending AI Agent Papers — May–June 2026

> **Research Date:** May 22 – June 1, 2026 | **Status:** Comprehensive multi-part research  
> **Coverage:** 200+ papers across 15+ categories, 100+ GitHub repos  
> **Lyra Master Prompt:** §3.5

---

## Research Corpus Structure

The trending papers research is split across multiple files for manageability:

| File | Focus | Lines |
|------|-------|-------|
| `trending-ai-agent-papers-2026-comprehensive.md` | Master overview, 79 papers across 12 categories | 759 |
| `trending-ai-agent-papers-2026-part2.md` | Part 2 — Additional papers | 661 |
| `trending-ai-agent-papers-2026-part3.md` | Part 3 — Additional papers | 814 |
| `trending-ai-agent-papers-2026-part4-hallucination.md` | Hallucination & factuality papers | 572 |
| `trending-ai-agent-papers-2026-part5-memory-context.md` | Memory & context papers | 768 |
| `trending-ai-agent-papers-2026-part6-advanced-reasoning.md` | Advanced reasoning papers | 813 |
| `trending-ai-agent-papers-2026-part7-autonomous-self-evolution.md` | Autonomous & self-evolution papers | 281 |
| `trending-ai-agent-papers-2026-part8-multihop-deep-research.md` | Multi-hop & deep research papers | 272 |
| `trending-ai-agent-papers-2026-part9-sdlc-devops.md` | SDLC & DevOps agent papers | 595 |
| `trending-ai-agent-papers-2026-part6-skills-plugins-tools.md` | Skills, plugins & tools | (supplemental) |

## Key Papers Catalog (Sampled from Corpus)

### 🧬 Self-Evolution & Memory
- **DecentMem** (2605.22721): Dual-pool per-agent memory (exploit/explore), peer messaging, no central bottleneck
- **MOSS** (2605.22794): Agent rewrites its own harness source code via external coding CLI + trial workers
- **Sibyl-AutoResearch** (2605.22343): Research agents need trial harnesses, not paper generators
- **Ratchet** (2605.22148): 5-step deterministic pipeline: trajectory → verify → merge → deploy → rollback
- **Trace2Skill** (2605.21810): Long-context EDA → verifier extracts reusable skills from trajectories
- **Search-E1** (2605.22511): Self-distillation for search-augmented reasoning
- **Skill Weaving** (2605.22205): Composable skill modules that agent adds/removes without retraining
- **Compiling Workflows into Weights** (2605.22502): 100× cost reduction by compiling multi-step workflows

### 🛡️ Multi-Agent Safety & Security
- **LCGuard** (2605.22786): Representation-level defense for latent multi-agent communication
- **Boiling the Frog** (2605.22643): Gradual safety erosion across many turns
- **CASPIAN** (2605.19240): Cross-channel causal monitoring for cascade attack detection
- **Temporal/Spatial/Semantic Evasion** (2605.22321): Multi-turn attacks bypass current safety monitors

### ⚙️ Agent Harness & Tooling
- **HarnessAPI** (2605.22733): One typed skill → HTTP + MCP, 74% less boilerplate
- **Runtime Harness Adaptation** (2605.22166): Adapt harness at runtime instead of fine-tuning
- **Direct Evaluation of Harness Optimizers** (2605.22505): Benchmark harness-level optimizers without expensive LLM eval
- **The Log Is the Agent** (2605.21997): Append-only event log as source of truth — audit, fork, replay
- **GraphFlow** (2605.22566): Graph-based workflow management for serving agents at scale

### 🧠 Reasoning & Inference
- **Multi-Stream LLMs** (2605.12460): Separate prompts, thinking, I/O into parallel streams
- **CLORE** (2605.22211): 40% faster reasoning by skipping redundant tokens
- **Self-Regulated Simulative Planning** (2605.19576): Agent dynamically budgets planning vs acting
- **ArborKV** (2605.22109): Structure-aware KV cache for tree-based reasoning (ToT/MCTS)
- **IdleSpec** (2605.22154): Use tool-waiting idle time — 2-3× agent loop speedup

### 📊 Benchmarks & Evaluation
- **TerminalWorld** (2605.22535): 150+ SSH/docker/git/pkg tasks — most agents <30%
- **SGR-Bench** (2605.22219): Multi-step search requiring state tracking — agents fail >3 steps
- **Agentic CLEAR** (2605.22608): System/trace/node-level insights, dynamic taxonomy
- **PESS** (2605.22541): Bayesian evaluation with credible intervals, not point estimates

### 🌐 Multi-Agent Systems & Coordination
- **When Coordinated AI Agents Improve Inference** (2605.22300): Distributed partial evidence → multi-agent > single-agent
- **DecisionBench** (2605.19099): 23K instances — routing fidelity 7.5-29.5%
- **How Far Are We From True Auto-Research?** (2605.19156): High execution, near-zero hypothesis generation

### 🔧 Software Engineering Agents
- **Contractual Skills** (2605.22634): Skill.md as task contracts with permissions, approvals, governance
- **Why Agentic PRs Are Merged or Rejected** (2605.22534): 11K PRs — rejection ≠ bad code
- **Refactoring Runaway** (2605.22526): 3.6K patches — agents over-refactor
- **Privileged Process Supervision** (2605.21996): Verifier uses oracle signals agent doesn't see

### 🔒 Agent Security
- **Measuring Security Without Fooling Ourselves** (2605.22568): Benchmarks suffer bypassability, staleness
- **Auth Security in MCP Servers** (2605.22333): 7,973 servers — **40.55% have zero authentication**

### 🔍 RAG & Information Retrieval
- **Agentic GraphRAG** (2605.18770): KG + multi-agent RAG pipeline, +18% over standard RAG
- **The 99% Success Paradox** (2605.18857): >99% retrieval ≠ good — near-perfect can equal random
- **Trust or Abstain? Self-Aware RAG** (2605.18792): Estimates evidence sufficiency, abstains when insufficient

---

## See Also
- **377** — Trending Papers & Repos June 2026 (39 papers + 18 repos catalog with trends)
- **379–399** — Individual paper deep-dives for the most impactful papers
- **lyra-upgrade-master-prompt.md** — Complete research agenda with all annotated papers

> **Note:** The original 4845-line comprehensive catalog was split into this index + the part files listed above for better organization and readability.
