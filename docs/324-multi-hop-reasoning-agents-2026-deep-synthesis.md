# 324 - Multi-hop Reasoning Agents 2026: Deep Synthesis

**Scope.** A next-paper-oriented synthesis of **multi-hop reasoning for AI agents**: systems that decompose questions, retrieve or browse intermediate evidence, reason over chains, verify hop faithfulness, and synthesize grounded answers across text, knowledge graphs, web pages, tables, images, video, tools, and execution traces. The seed atlas is [`references/Multi-hop Reasoning for AI Agents - A Comparative Synthesis (2023-2026).md`](../references/Multi-hop%20Reasoning%20for%20AI%20Agents%20%E2%80%94%20A%20Comparative%20Synthesis%20%282023%E2%80%932026%29.md), but this chapter is structured as a standalone research map for paper ideation.

**Thesis.** The 2025-2026 frontier is collapsing onto three pillars: **RL-trained agentic search**, **graph-structured retrieval/memory**, and **multi-agent orchestration**. The open problem is their intersection: agents that learn to search, traverse graph memory, and verify intermediate hops while staying faithful under ambiguity, noisy retrieval, and multimodal evidence. HotpotQA-style two-hop text QA is no longer enough; the next publishable benchmark must score **hop provenance**, **retrieval decisions**, **tool traces**, **modality alignment**, and **cost/latency** in one execution record.

**Local companions.** This document extends the local multi-hop block [`198-multi-hop-qa-datasets-canon.md`](198-multi-hop-qa-datasets-canon.md), [`199-multi-hop-reasoning-techniques-arc.md`](199-multi-hop-reasoning-techniques-arc.md), [`200-graph-grounded-multi-hop-retrieval.md`](200-graph-grounded-multi-hop-retrieval.md), [`201-compositionality-gap-canon.md`](201-compositionality-gap-canon.md), and [`202-multi-agent-multi-hop-reckoning-2026.md`](202-multi-agent-multi-hop-reckoning-2026.md). It also connects to [`13-react.md`](13-react.md), [`15-tree-of-thoughts-lats.md`](15-tree-of-thoughts-lats.md), [`17-rewoo.md`](17-rewoo.md), [`25-agentic-rag.md`](25-agentic-rag.md), [`265-agent-evaluation-2026.md`](265-agent-evaluation-2026.md), [`302-multimodal-agents-2026.md`](302-multimodal-agents-2026.md), [`322-agent-split-view-monitoring-2026-deep-synthesis.md`](322-agent-split-view-monitoring-2026-deep-synthesis.md), and [`323-agent-model-routing-2026-deep-synthesis.md`](323-agent-model-routing-2026-deep-synthesis.md).

---

## 0. Interactive Reading Map

| If you care about... | Start here | Then read |
|---|---|---|
| Benchmark lineage | [Benchmark map](#6-benchmark-map) | [`198-multi-hop-qa-datasets-canon.md`](198-multi-hop-qa-datasets-canon.md) |
| Reasoning techniques | [Canonical method arc](#3-canonical-method-arc) | [`199-multi-hop-reasoning-techniques-arc.md`](199-multi-hop-reasoning-techniques-arc.md) |
| Graph memory / graph RAG | [Graph retrieval and memory](#4-graph-retrieval-and-memory) | [`200-graph-grounded-multi-hop-retrieval.md`](200-graph-grounded-multi-hop-retrieval.md) |
| RL-trained search agents | [RL-trained search agents](#5-rl-trained-search-agents) | Search-R1, R1-Searcher, DeepDive, OpenSeeker |
| Multimodal reasoning | [Reasoning from multimodal data](#7-reasoning-from-all-multimodal-data) | Agent-X, WebQA, MultiModalQA |
| GitHub repos | [Repo landscape](#8-github-and-oss-landscape) | GraphRAG, LightRAG, HippoRAG, Search-R1 |
| Next paper idea | [Next-paper ideas](#10-next-paper-ideas) | `MultiHopAgentTraceBench` |

---

## 1. Taxonomy

Multi-hop reasoning for agents is no longer one technique. It is a stack:

```text
L5  Evaluation and trace
    hop faithfulness, supporting facts, tool trace, modality alignment, cost, latency

L4  Verification
    citation binding, PRM, KG triple checks, self-critique, step-level human feedback

L3  Orchestration and control
    single agent, planner-worker-solver, multi-agent roles, MCTS, self-play, route by step

L2  Retrieval and memory
    BM25/vector, iterative retrieval, graph RAG, KG walks, web browsing, multimodal evidence

L1  Reasoning strategy
    CoT, Self-Ask, decomposition, ToT/GoT, ReAct, ReWOO, Reflexion, Plan-and-Solve

L0  Task distribution
    text QA, long-context docs, web research, biomedical QA, GUI/vision tasks, games, KGs
```

The key design question is where to spend compute. Prompted systems spend at inference through repeated calls. Graph-memory systems spend at ingest so query-time retrieval is cheaper. RL-trained search agents spend in training so the model internalizes when to search. Multi-agent systems spend in orchestration and redundancy. Multimodal systems spend on expensive vision/video observations, so routing and trace compression become central.

---

## 2. Seed Paper Atlas

The provided reference centers twelve recent papers. This table preserves its structure while reframing each paper by the gap it exposes.

| Paper / system | Main contribution | Modality | Control pattern | Why it matters | Open gap |
|---|---|---|---|---|---|
| MIRAGE / CLARION | Ambiguous multi-hop questions and a clarifying multi-agent framework [MIRAGE OpenReview](https://openreview.net/forum?id=FXYZ55r2al) | Text | Multi-agent ambiguity resolution | Names ambiguity as a first-class multi-hop failure. | Withdrawn; needs stronger evidence and multimodal ambiguity. |
| MA-RAG | Multi-agent RAG with collaborative chain-of-thought [MA-RAG OpenReview](https://openreview.net/forum?id=Yc9LTfD7DY) | Text | Multi-agent roles | Clean training-free decomposition over retrieval. | Token cost and role-collapse risk. |
| KGARevion | Biomedical QA agent that generates and verifies KG triples [KGARevion OpenReview](https://openreview.net/forum?id=tnB94WQGrn) | Text / biomedical KG | Generate-verify loop | Verification is grounded in structured knowledge, not vibes. | KG incompleteness and domain portability. |
| Agent Q | MCTS, self-critique, and off-policy DPO for web agents [Agent Q OpenReview](https://openreview.net/forum?id=LuytzzohTa) | Web/text | Tree search + RL | Shows search over actions can radically improve autonomous agents. | Expensive training and fragile reward design. |
| PRISM | Three-role agentic retrieval for multi-hop QA [PRISM OpenReview](https://openreview.net/forum?id=2rwqNNIKeI) | Text | Analyzer / selector / adder | Separates retrieval recall from answer synthesis. | Mostly retrieval, less full reasoning. |
| Agent-X | Vision-centric agentic benchmark with 828 tasks and 14 tools [Agent-X OpenReview](https://openreview.net/forum?id=Vjruxvp1Xd), [Agent-X GitHub](https://github.com/mbzuai-oryx/Agent-X) | Image / video / text | Tool-using vision agent | Makes multimodal multi-step reasoning measurable. | Best models remain below 50% full-chain success per paper summary. |
| Chain of Agents | Sequential worker agents plus manager for long-context tasks [Chain of Agents OpenReview](https://openreview.net/forum?id=LuCLf4BJsr) | Long text | Worker chain + manager | Converts long context into segmented agent collaboration. | Latency-bound and weak on adaptive retrieval. |
| Rich human feedback | Multi-hop correction, explanations, and error types [NuCLeaR OpenReview](https://openreview.net/forum?id=wxfqhp9bNR) | Text | SFT on feedback | Step-level feedback improves self-judgment. | Small-scale and hard to collect at frontier scale. |
| AgentsNet | Coordination benchmark for up to 100 LLM agents [AgentsNet OpenReview](https://openreview.net/forum?id=gsSIH0mZ0Y) | Text / protocols | Networked multi-agent coordination | Connects multi-hop reasoning to distributed protocols. | Translation from toy protocols to messy web tasks is open. |
| DeepDive | KG-synthesized data plus multi-turn RL for deep search [DeepDive arXiv](https://arxiv.org/html/2509.10446), [DeepDive GitHub](https://github.com/THUDM/DeepDive) | Web/text/KG | RL search agent | Combines graph-generated tasks with multi-turn search training. | Needs transparent trace faithfulness and cost accounting. |
| MARSHAL | Multi-agent self-play RL for strategic reasoning [MARSHAL OpenReview](https://openreview.net/forum?id=GCd5v3ehmr) | Text/games | Self-play multi-agent RL | Trains coordination, not just single-agent search. | Game transfer to real evidence-grounded QA is unresolved. |
| Scaling Reasoning Hop | Mechanistic analysis of hop generalization [Scaling Hop OpenReview](https://openreview.net/forum?id=qK4JKOu0Gx) | Text | Analysis + intervention | Shows hop length generalization can break internally. | Needs connection to retrieval and multimodal agents. |

**Synthesis.** None of the seed papers simultaneously solves ambiguity, graph memory, RL-trained search, multimodal evidence, and faithful hop-level provenance. That intersection is the strongest next-paper opening.

---

## 3. Canonical Method Arc

| Method family | Representative sources | Core move | Strength | Failure mode |
|---|---|---|---|---|
| Chain-of-Thought | CoT prompting [CoT arXiv](https://arxiv.org/abs/2201.11903) | Write intermediate reasoning | Simple and universal | Reasoning may be unfaithful. |
| Self-Ask / decomposition | Self-Ask [Self-Ask arXiv](https://arxiv.org/abs/2210.03350), Decomposed Prompting [Decomposed Prompting arXiv](https://arxiv.org/abs/2210.02406), Least-to-Most [Least-to-Most arXiv](https://arxiv.org/abs/2205.10625) | Turn one question into sub-questions | Natural fit for multi-hop QA | Decomposition errors propagate. |
| ReAct | ReAct [ReAct arXiv](https://arxiv.org/abs/2210.03629), local [`13-react.md`](13-react.md) | Interleave thought, action, observation | Tool grounding | Can loop or over-search. |
| ToT / GoT / LATS | Tree of Thoughts [ToT arXiv](https://arxiv.org/abs/2305.10601), Graph of Thoughts [GoT arXiv](https://arxiv.org/abs/2308.09687), local [`15-tree-of-thoughts-lats.md`](15-tree-of-thoughts-lats.md) | Search over reasoning states | Recovers from bad branches | High inference cost. |
| ReWOO / Plan-and-Solve | ReWOO [ReWOO arXiv](https://arxiv.org/abs/2305.18323), Plan-and-Solve [Plan-and-Solve arXiv](https://arxiv.org/abs/2305.04091), local [`17-rewoo.md`](17-rewoo.md) | Plan retrieval needs before observing | Parallelizable tool calls | Plan can be stale after evidence arrives. |
| Reflexion / Self-Refine | Reflexion [Reflexion arXiv](https://arxiv.org/abs/2303.11366), Self-Refine [Self-Refine arXiv](https://arxiv.org/abs/2303.17651) | Critique and revise | Training-free repair | Critic shares model blind spots. |
| Toolformer / Chameleon | Toolformer [Toolformer arXiv](https://arxiv.org/abs/2302.04761), Chameleon [Chameleon arXiv](https://arxiv.org/abs/2304.09842) | Learn/select tool use | Bridges reasoning and APIs | Tool choice is hard to supervise. |
| IRCoT | IRCoT [IRCoT arXiv](https://arxiv.org/abs/2212.10509), [IRCoT GitHub](https://github.com/StonyBrookNLP/ircot) | Generate one reasoning step, retrieve, repeat | Canonical iterative retrieval loop | Latency grows with hops. |
| Self-RAG / CRAG | Self-RAG [Self-RAG arXiv](https://arxiv.org/abs/2310.11511), CRAG [CRAG arXiv](https://arxiv.org/abs/2401.15884) | Reflection tokens and corrective retrieval | Filters retrieval noise | Reflection tokens can be miscalibrated. |

**Arc.** The field moves from **prompted reasoning** to **retrieval-aware reasoning** to **adaptive retrieval** to **RL-trained search policies**. The unit of optimization changes from prompt text, to pipeline, to reflection token, to trajectory.

---

## 4. Graph Retrieval and Memory

Graph retrieval matters because vector similarity is a weak proxy for relation traversal. A second-hop answer may not resemble the original question, but it is connected by entities and relations.

| System | Core technique | Repo signal | Multi-hop value | Limitation |
|---|---|---:|---|---|
| GraphRAG | LLM-extracted entity-relation graph, Leiden communities, local/global search [GraphRAG paper](https://arxiv.org/abs/2404.16130), [GitHub API](https://api.github.com/repos/microsoft/graphrag) | 32,979 stars, MIT, Python | Global corpus sensemaking and entity-neighborhood retrieval | Indexing and summarization cost. |
| LightRAG | Dual-level graph retrieval with incremental updates [LightRAG paper](https://arxiv.org/abs/2410.05779), [GitHub API](https://api.github.com/repos/HKUDS/LightRAG) | 35,184 stars, MIT, Python | Production-friendly graph RAG with lower operational friction | Still depends on graph extraction quality. |
| HippoRAG | LLM-built schemaless KG plus Personalized PageRank [HippoRAG arXiv](http://arxiv.org/abs/2405.14831v1), [GitHub API](https://api.github.com/repos/OSU-NLP-Group/HippoRAG) | 3,513 stars, MIT, Python | Single retrieval step can integrate multi-hop evidence | Entity linking and KG construction remain brittle. |
| HippoRAG 2 | Non-parametric continual learning / memory update [HippoRAG 2 arXiv](https://arxiv.org/pdf/2502.14802) | Same repo family | Moves from static RAG to memory | More complex memory maintenance. |
| NodeRAG | Node-centric graph retrieval [NodeRAG arXiv](https://arxiv.org/abs/2504.11544) | Paper-first | Moves retrieval unit from chunks to graph nodes | Requires reliable node construction. |
| Think-on-Graph | LLM reasons over KG paths [ToG arXiv](https://arxiv.org/abs/2307.07697) | Paper-first | Makes path traversal explicit | KG coverage bottleneck. |
| ToG-2 | Deep and faithful LLM reasoning with KGs [ToG-2 arXiv](https://arxiv.org/abs/2407.10805), [GitHub API](https://api.github.com/repos/IDEA-FinAI/ToG-2) | 114 stars, Apache-2.0, Python | Faithfulness-oriented graph traversal | Smaller OSS footprint. |

**Design pattern.** Graph RAG is strongest when the corpus is stable enough to amortize graph construction. RL search is strongest when the evidence space is dynamic or web-scale. A next-generation agent should combine both: graph memory for stable knowledge, web/RAG search for fresh evidence, and hop-level verification for both.

---

## 5. RL-trained Search Agents

RL-trained search agents internalize when to search, how to form queries, and how to stop. This is the major 2025-2026 shift beyond prompted IRCoT.

| System | Training signal | Search substrate | Reported direction | Research value |
|---|---|---|---|---|
| Search-R1 | RL for interleaved reasoning and search, retrieved-token masking [Search-R1 arXiv](https://arxiv.org/abs/2503.09516), [GitHub API](https://api.github.com/repos/PeterGriffinJin/Search-R1) | Search engine / retrieval | Search result reports improvements over baselines for Qwen and Llama models | Canonical open RL-search framework; 4,697 stars. |
| R1-Searcher | Reinforcement learning to incentivize search capability [R1-Searcher arXiv](https://arxiv.org/abs/2503.05592), [GitHub API](https://api.github.com/repos/RUCAIBox/R1-Searcher) | Search actions | Trains search behavior rather than prompting it | Useful baseline for agentic search policies. |
| Search-o1 | Reasoning with search for o1-style models [Search-o1 arXiv](https://arxiv.org/abs/2501.05366) | Search | Early bridge between reasoning models and retrieval | Less system-level than later agents. |
| DeepDive | KG-synthesized tasks and multi-turn GRPO [DeepDive arXiv](https://arxiv.org/html/2509.10446), [GitHub API](https://api.github.com/repos/THUDM/DeepDive) | Web search / KG-synth data | Targets BrowseComp-style deep search | Combines graph-generated data with RL trajectories. |
| OpenSeeker | Open-source search agent with scalable QA synthesis [OpenSeeker arXiv](https://arxiv.org/pdf/2603.15594v1) | Web search | Search result reports strong BrowseComp numbers | High-signal new baseline for deep-search agents. |
| DeepResearcher | Deep research agent training [DeepResearcher arXiv](https://arxiv.org/abs/2504.03160) | Web/research | Moves from QA to research reports | Closest to user-facing research agents. |

**Core tension.** RL makes search behavior stronger, but it also risks training agents to optimize final-answer reward while hiding unfaithful intermediate hops. This is why future benchmarks need hop-level provenance, not only answer accuracy.

---

## 6. Benchmark Map

| Benchmark | Modality | What it measures | Why it matters now |
|---|---|---|---|
| HotpotQA | Text / Wikipedia | Diverse multi-hop QA with supporting facts [HotpotQA](https://hotpotqa.github.io/), [HotpotQA arXiv](https://arxiv.org/abs/1809.09600) | Foundational but increasingly saturated. |
| 2WikiMultiHopQA | Text + Wikidata | KG-grounded evidence chains [2Wiki arXiv](https://arxiv.org/abs/2011.01060) | Important for graph-faithfulness claims. |
| MuSiQue | Text | Bottom-up composed 2-4 hop questions [MuSiQue TACL](https://transacl.org/index.php/tacl/article/view/3639), [MuSiQue arXiv](https://arxiv.org/abs/2108.00573) | Harder to shortcut than HotpotQA. |
| MultiHop-RAG | Text/news RAG | Multi-document evidence retrieval [MultiHop-RAG OpenReview](https://openreview.net/forum?id=t4eB3zYWBK) | Separates retrieval evidence from answer quality. |
| BrowseComp | Web | Hard-to-find web answers [BrowseComp](https://openai.com/index/browsecomp/) | Stress test for deep search agents. |
| GAIA | Text/web/tools | General assistant multi-step tasks [GAIA arXiv](https://arxiv.org/abs/2311.12983) | Measures tool-using assistant ability beyond QA. |
| WebQA | Multimodal web | Multi-hop and multimodal QA [WebQA paper](https://openaccess.thecvf.com/content/CVPR2022/papers/Chang_WebQA_Multihop_and_Multimodal_QA_CVPR_2022_paper.pdf) | Text-image evidence fusion. |
| MultiModalQA | Text/tables/images | Complex QA over heterogeneous evidence [MultiModalQA arXiv](https://arxiv.org/abs/2104.06039) | Forces table-image-text routing. |
| Agent-X | Images/video/text/tools | Vision-centric agentic tasks [Agent-X OpenReview](https://openreview.net/forum?id=Vjruxvp1Xd) | Step-level multimodal agent reasoning. |
| AgentsNet | Multi-agent protocols | Coordination and collaborative reasoning [AgentsNet OpenReview](https://openreview.net/forum?id=gsSIH0mZ0Y) | Tests multi-agent reasoning at network scale. |

**Benchmark warning.** Answer accuracy alone is insufficient. Multi-hop agents can retrieve the wrong evidence, generate a plausible chain, and still answer correctly. The next benchmark should score evidence path correctness, retrieval/tool decision quality, intermediate-hop support, and modality alignment.

---

## 7. Reasoning From All Multimodal Data

Multi-hop reasoning becomes harder when the evidence spans modalities. A realistic agent may need to connect a web page, a table, a screenshot, a video segment, a terminal log, and a knowledge-graph triple.

| Evidence type | Hop object | Failure mode | Needed verifier |
|---|---|---|---|
| Text passage | Claim / citation span | Citation theater | Citation-support checker |
| Table | Cell / row / aggregation | Wrong join or unit conversion | SQL/table executor |
| Image | Region / OCR text / object | OCR or visual grounding error | Region-level visual verifier |
| Video | Frame interval / event | Temporal ordering error | Frame-time alignment check |
| Browser DOM | Node / action target | UI element mismatch | DOM/action replay |
| Tool call | Input/output pair | Tool result misread | Tool schema and replay |
| KG triple | Subject-relation-object | Missing or stale KG edge | Triple provenance check |
| Execution trace | Step / action / observation | Hidden state drift | Trace-level evaluator |

This pushes the field toward a **multimodal hop trace**:

```text
hop_id
question_subgoal
evidence_items[]
modality
tool_or_retriever
support_score
contradiction_score
cost
latency
decision
```

That trace connects directly to [`322-agent-split-view-monitoring-2026-deep-synthesis.md`](322-agent-split-view-monitoring-2026-deep-synthesis.md): a split-view monitor should show not only final answers, but the chain of evidence and modality-specific support for each hop.

---

## 8. GitHub and OSS Landscape

| Repo | Stars / license | Core technique | Best research use | Gap |
|---|---:|---|---|---|
| [`HKUDS/LightRAG`](https://github.com/HKUDS/LightRAG) | 35,184 / MIT [GitHub API](https://api.github.com/repos/HKUDS/LightRAG) | Simple fast graph RAG with incremental updates | Production graph-RAG baseline | Needs hop-faithfulness trace by default. |
| [`microsoft/graphrag`](https://github.com/microsoft/graphrag) | 32,979 / MIT [GitHub API](https://api.github.com/repos/microsoft/graphrag) | Graph-based RAG for local/global search | Corpus sensemaking baseline | Heavy indexing and summarization. |
| [`assafelovic/gpt-researcher`](https://github.com/assafelovic/gpt-researcher) | 27,050 / Apache-2.0 [GitHub API](https://api.github.com/repos/assafelovic/gpt-researcher) | Autonomous deep research agent | Popular practical research-agent baseline | Needs rigorous hop-level evaluation. |
| [`langchain-ai/open_deep_research`](https://github.com/langchain-ai/open_deep_research) | 11,384 / MIT [GitHub API](https://api.github.com/repos/langchain-ai/open_deep_research) | Open deep research workflow | Reproducible LangGraph-style research agent | More framework than benchmark. |
| [`PeterGriffinJin/Search-R1`](https://github.com/PeterGriffinJin/Search-R1) | 4,697 / Apache-2.0 [GitHub API](https://api.github.com/repos/PeterGriffinJin/Search-R1) | RL for interleaved search and reasoning | RL-search training baseline | Needs multimodal and graph extensions. |
| [`OSU-NLP-Group/HippoRAG`](https://github.com/OSU-NLP-Group/HippoRAG) | 3,513 / MIT [GitHub API](https://api.github.com/repos/OSU-NLP-Group/HippoRAG) | KG + Personalized PageRank memory | Single-shot multi-hop retrieval | KG construction quality bottleneck. |
| [`RUCAIBox/R1-Searcher`](https://github.com/RUCAIBox/R1-Searcher) | 712 / MIT [GitHub API](https://api.github.com/repos/RUCAIBox/R1-Searcher) | RL-trained search behavior | Search-policy comparison | Smaller ecosystem. |
| [`THUDM/DeepDive`](https://github.com/THUDM/DeepDive) | 300 / no license metadata [GitHub API](https://api.github.com/repos/THUDM/DeepDive) | KG-synthesized data + multi-turn RL | Deep search agent baseline | Newer repo; limited ecosystem. |
| [`DataArcTech/ToG-2`](https://github.com/DataArcTech/ToG-2) | 114 / Apache-2.0 [GitHub API](https://api.github.com/repos/IDEA-FinAI/ToG-2) | Think-on-Graph 2.0 | Faithful KG reasoning baseline | Narrower footprint. |
| [`mbzuai-oryx/Agent-X`](https://github.com/mbzuai-oryx/Agent-X) | 41 / no license metadata [GitHub API](https://api.github.com/repos/mbzuai-oryx/Agent-X) | Multimodal agent benchmark | Vision-centric multi-hop evaluation | Benchmark is young. |

**Interpretation.** The most-starred repos are graph-RAG and deep-research systems, not pure multi-hop QA codebases. That is the market signal: users want agentic research and corpus reasoning, while papers still often evaluate on narrow QA.

---

## 9. What Is Still Missing

| Gap | Why current work falls short | Research direction |
|---|---|---|
| Ambiguity-aware multi-hop | Most benchmarks assume one intended chain | Clarification actions and ambiguity labels per hop |
| Hop generalization | Models trained on 2 hops fail at 4+ hops | Synthetic hop-scaling plus mechanistic probes |
| Faithful intermediate traces | Final answer can be correct for wrong reasons | Hop-level provenance and support scoring |
| Graph memory plus RL search | Graph RAG and RL search are mostly separate | Train search policies over graph+web hybrid memories |
| Multimodal provenance | Vision/video evidence lacks citation-like support | Region/frame-level evidence spans |
| Cost-aware reasoning | More hops and more tools inflate latency/cost | Route by hop difficulty via [`323`](323-agent-model-routing-2026-deep-synthesis.md) |
| Operator visibility | Agent traces are hard to inspect | Split-view hop trace UI via [`322`](322-agent-split-view-monitoring-2026-deep-synthesis.md) |
| Benchmark realism | HotpotQA-style tasks are saturated | Browse/web/multimodal/tool traces with noisy evidence |

---

## 10. Next-Paper Ideas

### 10.1 `MultiHopAgentTraceBench`

**Claim.** The field needs a benchmark that evaluates the **trajectory**, not just the answer.

| Component | Design |
|---|---|
| Tasks | Text QA, graph QA, web research, multimodal QA, browser/tool tasks |
| Trace | Decomposition, retrievals, tools, evidence spans, modality, model route, cost |
| Metrics | Answer F1, hop support F1, evidence precision/recall, contradiction rate, tool success, cost, latency |
| Baselines | IRCoT, Self-RAG, HippoRAG, LightRAG, Search-R1, R1-Searcher, DeepDive, Agent-X-style multimodal agent |
| Ablations | no graph, no verifier, no RL, no multimodal evidence, no route-by-hop |
| Publishability | Extends HotpotQA/MuSiQue/MultiHop-RAG from answer/evidence evaluation to full agent trace evaluation. |

### 10.2 Faithful Multimodal Graph-RL Agent

Combine:

1. Graph memory for stable corpus facts.
2. RL-trained search actions for fresh web evidence.
3. Multimodal evidence spans for images, tables, video, DOM, and screenshots.
4. Hop-level verifier that checks each intermediate claim against the right modality.
5. Split-view trace UI that exposes why each hop was accepted.

**Baseline set:** GraphRAG, LightRAG, HippoRAG 2, Search-R1, R1-Searcher, DeepDive, Agent-X, and a strong long-context model with no retrieval.

### 10.3 Ambiguity-First Multi-hop Agents

MIRAGE points to the right failure mode: many multi-hop questions are not just hard; they are under-specified. A strong paper would add a `clarify_or_answer` action at every hop and score whether the agent asks the minimum necessary clarifying question before retrieval [MIRAGE OpenReview](https://openreview.net/forum?id=FXYZ55r2al).

### 10.4 Hop-Routed Model Switching

Use [`323-agent-model-routing-2026-deep-synthesis.md`](323-agent-model-routing-2026-deep-synthesis.md) to route by hop:

| Hop type | Model tier |
|---|---|
| Entity extraction | Fast |
| Retrieval query generation | Fast/mid |
| Contradiction resolution | Reasoning |
| Visual grounding | Vision specialist |
| KG path verification | Tool/verifier |
| Final synthesis | Reasoning |

This turns multi-hop reasoning into a cost-aware agent runtime problem, not only a reasoning benchmark.

---

## 11. Recommended Research Roadmap

1. **Build a unified hop trace schema.** Include subgoal, evidence spans, modality, tool calls, verifier output, model route, cost, latency, and final decision.
2. **Replay existing benchmarks into traces.** Convert HotpotQA, 2Wiki, MuSiQue, MultiHop-RAG, WebQA, and Agent-X examples into hop-labeled traces.
3. **Implement baseline agents.** IRCoT, Self-RAG/CRAG, GraphRAG/LightRAG, HippoRAG, Search-R1/R1-Searcher, and a multimodal Agent-X-style agent.
4. **Score trace faithfulness.** Do not accept final-answer accuracy without evidence path accuracy.
5. **Add ambiguity and noise.** Use MIRAGE-style ambiguity and SealQA-style noisy retrieval to stress robust behavior.
6. **Publish a benchmark plus system.** The best paper is both a dataset and a reference harness.

---

## 12. Final Takeaways

1. **Multi-hop reasoning is now an agent problem.** It involves tools, retrieval, graph memory, routing, verification, and traces.
2. **Graph memory and RL search are complementary.** Graphs amortize stable multi-hop structure; RL search handles dynamic and web-scale evidence.
3. **Multimodal evidence breaks text-only assumptions.** A claim can be supported by a table cell, image region, video interval, DOM node, or tool output.
4. **Faithfulness is the bottleneck.** The next frontier is proving that each intermediate hop is supported, not merely producing a plausible final answer.
5. **The next paper should benchmark traces.** `MultiHopAgentTraceBench` is the cleanest path to a high-signal contribution.

---

## 13. Sources

- [MIRAGE / CLARION OpenReview](https://openreview.net/forum?id=FXYZ55r2al)
- [MA-RAG OpenReview](https://openreview.net/forum?id=Yc9LTfD7DY)
- [KGARevion OpenReview](https://openreview.net/forum?id=tnB94WQGrn)
- [Agent Q OpenReview](https://openreview.net/forum?id=LuytzzohTa)
- [PRISM OpenReview](https://openreview.net/forum?id=2rwqNNIKeI)
- [Agent-X OpenReview](https://openreview.net/forum?id=Vjruxvp1Xd)
- [Agent-X GitHub](https://github.com/mbzuai-oryx/Agent-X)
- [Chain of Agents OpenReview](https://openreview.net/forum?id=LuCLf4BJsr)
- [Rich Human Feedback for Multi-hop Reasoning OpenReview](https://openreview.net/forum?id=wxfqhp9bNR)
- [AgentsNet OpenReview](https://openreview.net/forum?id=gsSIH0mZ0Y)
- [DeepDive arXiv](https://arxiv.org/html/2509.10446)
- [DeepDive GitHub](https://github.com/THUDM/DeepDive)
- [MARSHAL OpenReview](https://openreview.net/forum?id=GCd5v3ehmr)
- [Scaling Reasoning Hop OpenReview](https://openreview.net/forum?id=qK4JKOu0Gx)
- [HotpotQA](https://hotpotqa.github.io/)
- [HotpotQA arXiv](https://arxiv.org/abs/1809.09600)
- [2WikiMultiHopQA arXiv](https://arxiv.org/abs/2011.01060)
- [MuSiQue TACL](https://transacl.org/index.php/tacl/article/view/3639)
- [MuSiQue arXiv](https://arxiv.org/abs/2108.00573)
- [MultiHop-RAG OpenReview](https://openreview.net/forum?id=t4eB3zYWBK)
- [BrowseComp](https://openai.com/index/browsecomp/)
- [GAIA arXiv](https://arxiv.org/abs/2311.12983)
- [WebQA paper](https://openaccess.thecvf.com/content/CVPR2022/papers/Chang_WebQA_Multihop_and_Multimodal_QA_CVPR_2022_paper.pdf)
- [MultiModalQA arXiv](https://arxiv.org/abs/2104.06039)
- [CoT arXiv](https://arxiv.org/abs/2201.11903)
- [ReAct arXiv](https://arxiv.org/abs/2210.03629)
- [Tree of Thoughts arXiv](https://arxiv.org/abs/2305.10601)
- [Graph of Thoughts arXiv](https://arxiv.org/abs/2308.09687)
- [Self-Ask arXiv](https://arxiv.org/abs/2210.03350)
- [Decomposed Prompting arXiv](https://arxiv.org/abs/2210.02406)
- [Least-to-Most arXiv](https://arxiv.org/abs/2205.10625)
- [Plan-and-Solve arXiv](https://arxiv.org/abs/2305.04091)
- [ReWOO arXiv](https://arxiv.org/abs/2305.18323)
- [Reflexion arXiv](https://arxiv.org/abs/2303.11366)
- [Self-Refine arXiv](https://arxiv.org/abs/2303.17651)
- [Toolformer arXiv](https://arxiv.org/abs/2302.04761)
- [Chameleon arXiv](https://arxiv.org/abs/2304.09842)
- [IRCoT arXiv](https://arxiv.org/abs/2212.10509)
- [IRCoT GitHub](https://github.com/StonyBrookNLP/ircot)
- [Self-RAG arXiv](https://arxiv.org/abs/2310.11511)
- [CRAG arXiv](https://arxiv.org/abs/2401.15884)
- [GraphRAG paper](https://arxiv.org/abs/2404.16130)
- [GraphRAG GitHub API](https://api.github.com/repos/microsoft/graphrag)
- [LightRAG paper](https://arxiv.org/abs/2410.05779)
- [LightRAG GitHub API](https://api.github.com/repos/HKUDS/LightRAG)
- [HippoRAG arXiv](http://arxiv.org/abs/2405.14831v1)
- [HippoRAG 2 arXiv](https://arxiv.org/pdf/2502.14802)
- [HippoRAG GitHub API](https://api.github.com/repos/OSU-NLP-Group/HippoRAG)
- [NodeRAG arXiv](https://arxiv.org/abs/2504.11544)
- [Think-on-Graph arXiv](https://arxiv.org/abs/2307.07697)
- [ToG-2 arXiv](https://arxiv.org/abs/2407.10805)
- [ToG-2 GitHub API](https://api.github.com/repos/IDEA-FinAI/ToG-2)
- [Search-R1 arXiv](https://arxiv.org/abs/2503.09516)
- [Search-R1 GitHub API](https://api.github.com/repos/PeterGriffinJin/Search-R1)
- [R1-Searcher arXiv](https://arxiv.org/abs/2503.05592)
- [R1-Searcher GitHub API](https://api.github.com/repos/RUCAIBox/R1-Searcher)
- [Search-o1 arXiv](https://arxiv.org/abs/2501.05366)
- [OpenSeeker arXiv](https://arxiv.org/pdf/2603.15594v1)
- [DeepResearcher arXiv](https://arxiv.org/abs/2504.03160)
- [open_deep_research GitHub API](https://api.github.com/repos/langchain-ai/open_deep_research)
- [gpt-researcher GitHub API](https://api.github.com/repos/assafelovic/gpt-researcher)
