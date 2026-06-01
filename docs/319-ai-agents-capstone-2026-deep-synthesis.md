# 319 - AI Agents 2026 Capstone: Deep Synthesis

**Scope.** A capstone synthesis for the broad AI Agents field, using [masamasa59/ai-agent-papers](https://github.com/masamasa59/ai-agent-papers) as the field-map spine and `references/AI Agents - Capstone Synthesis (Report #6).md` as the local synthesis reference. This upgraded version imports the repo-wide link universe, then separates complete coverage from deeper judgment: every repo link is preserved in the atlas, while the highest-signal papers get comparative analysis for next-paper ideation.

**Thesis.** By 2026, "AI agent" is no longer one architecture. It is a stack:

1. **Foundation model brain** - frozen, post-trained, or RL-trained.
2. **Context/memory middleware** - Write, Select, Compress, Isolate.
3. **Tool and protocol layer** - function calling, MCP, A2A, AGENTS.md, code actions.
4. **Embodiment shell** - text, web, desktop GUI, mobile, API, robot, enterprise workflow.
5. **Evaluation and safety envelope** - benchmarks, telemetry, policy gates, adversarial robustness.

The repo spine shows the field spreading across more than two thousand linked papers/resources. The synthesis point is not to read them linearly. It is to identify which layer each paper strengthens, which benchmark it trusts, what it ignores, and what paper idea becomes possible when two layers are forced to meet.

---

## 0. Interactive Reading Map

Parsed source: `40` Markdown files from the local checkout of [masamasa59/ai-agent-papers](https://github.com/masamasa59/ai-agent-papers). Extracted `2931` raw Markdown links and `2128` deduplicated links: `2038` paper-like links and `90` resources/code/project links.

If you only have one hour:

1. Read the stack in Section 2 and the coverage gaps in Section 3.
2. Use the topic jump table below to pick one research lane.
3. Read the interpretive elite matrix in Section 4 before opening the complete atlas.
4. Pick a publishable gap from Section 8 and use the cited elite papers as the first baseline set.

| Topic | Jump | Why read it |
|---|---|---|
| Surveys and foundations | [41-surveys-and-foundations](#41-surveys-and-foundations) | Vocabulary, taxonomies, and field boundaries. |
| Planning and reasoning | [42-planning-and-reasoning](#42-planning-and-reasoning) | Inner-loop cognition before tools and memory. |
| Tools, skills, protocols | [43-tool-use-skills-and-protocols](#43-tool-use-skills-and-protocols) | The bridge from prompt agents to callable systems. |
| Memory and self-evolution | [44-memory-and-self-evolution](#44-memory-and-self-evolution) | Persistent improvement, experience compression, and failure modes. |
| Research and scientific agents | [45-research-and-scientific-agents](#45-research-and-scientific-agents) | The strongest next-paper ideation domain. |
| Web, GUI, mobile, computer-use | [46-web-gui-mobile-and-computer-use](#46-web-gui-mobile-and-computer-use) | Commercial frontier where APIs disappear. |
| Embodied and robotic agents | [47-embodied-and-robotic-agents](#47-embodied-and-robotic-agents) | Where skills meet physical action and VLA models. |
| Software and coding agents | [48-software-and-coding-agents](#48-software-and-coding-agents) | Best-instrumented long-horizon agent domain. |
| RL and post-training | [49-rl--post-training-for-agents](#49-rl--post-training-for-agents) | Capability escalator for verifiable tool/web/search tasks. |
| Safety and adversarial robustness | [410-safety-and-adversarial-robustness](#410-safety-and-adversarial-robustness) | Persistent-state and tool-bound attack surface. |
| Evaluation and agent ops | [411-evaluation-and-agent-ops](#411-evaluation-and-agent-ops) | Reliability, cost, telemetry, and production readiness. |
| Complete repo link atlas | [11-complete-repo-link-atlas](#11-complete-repo-link-atlas) | All extracted links, grouped by original repo source. |

---

## 1. Repo Spine: `masamasa59/ai-agent-papers`

The repo describes an AI agent as an autonomous system powered by LLMs that perceives its environment, reasons through tasks, uses tools, and acts toward goals. Its curation stance is selective rather than exhaustive: papers are added when they introduce a distinctively new approach or novel concept.

| Field | Snapshot |
|---|---|
| Repo | [masamasa59/ai-agent-papers](https://github.com/masamasa59/ai-agent-papers) |
| Local checkout | `repos/ai-agent-papers` |
| Parsed Markdown files | 40 |
| Deduplicated links | 2128 total, 2038 paper-like, 90 resource/code/project |
| Curation style | weekly arXiv search; novelty-biased rather than complete |
| Markers | recommended, survey, benchmark |
| Best use | field map, recency radar, and source graph for agent research ideation |

### 1.1 Category Structure

| Pillar | Categories |
|---|---|
| Agent capabilities | environment, ideation, planning, reasoning, profile, perception, tool use and skills, self-correction, search, memory, self-evolution, safety, agent tuning, agent evaluation |
| Architecture | single-agent, multi-agent, agent-ops / UX |
| Applications | embodied, digital, GUI, web, mobile, software, data, research, API, deep research, agentic AI systems, enterprise, financial, multi-agent simulation/problem-solving |
| Presentations and newsletters | tutorials, 2025 trends, monthly memory/self-evolution/tool-use/skills/deep-research reports |

### 1.2 Repo Coverage Density

| Repo source topic | Unique links | Paper-like links |
|---|---:|---:|
| Architecture: Agent Framework | 207 | 204 |
| README highlights | 194 | 149 |
| Application: Agentic Ai System | 138 | 138 |
| Application: Multi Agent | 126 | 126 |
| Application: Digital Agents | 117 | 117 |
| Application: Research Agents | 106 | 102 |
| Application: Deep Research Agents | 101 | 101 |
| Capability: Learning | 93 | 92 |
| Application: Data Agents | 91 | 91 |
| Capability: Memory | 89 | 88 |
| Capability: Reasoning | 83 | 83 |
| Capability: Safety | 75 | 75 |
| Application: Software Agents | 71 | 71 |
| Capability: Self Evolution | 71 | 70 |
| Capability: Tool Use | 70 | 70 |
| Capability: Evaluation | 67 | 66 |
| Application: Embodied Agents | 58 | 56 |
| Capability: Self Correction | 55 | 55 |
| Capability: Planning | 43 | 43 |
| Capability: Profile | 36 | 36 |
| Application: Finance Agents | 35 | 35 |
| Capability: Perception | 35 | 35 |
| Application: Api Agents | 33 | 33 |
| Capability: Environment | 32 | 32 |
| Lecture: Tutorial Lecture | 32 | 1 |
| Capability: Ideation | 24 | 24 |
| Application: Enterprise Agents | 20 | 20 |
| Capability: Prediction | 10 | 10 |
| Capability: Knowledge | 8 | 8 |
| Capability: Search | 4 | 4 |
| Lecture: 2025_Trend | 4 | 3 |

---

## 2. Unified AI Agent Stack

```text
L7  Goal / meta-cognition
    Why am I doing this? Should I continue, ask, verify, or stop?

L6  Orchestration
    single-agent, multi-agent, hierarchical, federated via A2A

L5  Context engineering
    Write, Select, Compress, Isolate

L4  Memory and experience
    working, episodic, semantic, procedural, skills, policy banks

L3  Planning and reasoning
    ReAct, Reflexion, ToT, LATS, ReWOO, MCTS, verifiers

L2  Tools and protocols
    function calling, code actions, MCP, A2A, AGENTS.md, API/tool schemas

L1  Perception and embodiment
    text, web DOM, screenshots, desktop GUI, mobile, robot sensors/actions

L0  Foundation model
    frozen, SFT/DPO tuned, RLVR/agentic-RL trained, distilled
```

The older ReAct loop still matters, but it is now the inner loop inside broader harnesses, tool protocols, memory systems, and evaluation envelopes. The papers become most useful when mapped to stack layers instead of treated as a flat bibliography.

---

## 3. Coverage Map Against Prior Reports

| Area | Prior coverage | Current gap | Repo signal |
|---|---|---|---|
| Memory | strong: MemGPT/Letta, Mem0, Zep, A-Mem, LightMem, ReasoningBank, Memento | memory under tool/API distribution shift | large memory category plus 2026 memory newsletters |
| Self-evolution | strong: skills, ReasoningBank, ACE, DGM, Memento | adversarial and faithfulness evaluation | dense 2026 stream: SEA-Eval, Frontier-Eng, PolicyBank, EVOAGENT |
| AI research agents | strong: AI Scientist, Agent Laboratory, PaperQA2, DeepResearch, AgentRxiv | lab-in-loop and production evals | deep-research and research-agent benchmark expansion |
| Context engineering | strong: Write/Select/Compress/Isolate, ACE, LoCoBench-Agent, DCI | GUI/computer-use context engineering | GUI, web, software, and long-context benchmarks now separate |
| Tool use | partial | BFCL-style long-horizon tool memory and MCP quality | tool-use papers plus tool-use trends newsletter |
| Web/GUI/computer-use | thin | OSWorld/WebArena/BrowserGym/Agent-S-style agents | repo marks OSWorld as elite and has many digital-agent papers |
| Embodied/robotics | thin | VLA memory, skills, and safety | embodied files connect VLA, navigation, planning, safety |
| RL/post-training | partial | agentic RL beyond math/code into tools and web | learning and agent-tuning category is now a major frontier |
| Safety/adversarial | partial | prompt injection in memory, skills, MCP, self-evolution | safety category plus web/OS harm benchmarks |
| Agent ops/evaluation | partial | production telemetry, SLOs, cost, reliability | evaluation, enterprise, and Measuring Agents in Production signals |

---

## 4. Elite Paper Comparison Matrix

This section is interpretive. The complete link atlas is in Section 11; this matrix selects papers that are foundational, benchmark-defining, repo-marked, repeatedly cited, or directly useful for next-paper ideas.

### 4.1 Surveys and Foundations

| Work | Core mechanism | Evidence role | Limitation | Next-paper leverage |
|---|---|---|---|---|
| [Survey on LLM-based Autonomous Agents](https://arxiv.org/abs/2308.11432) | profile, memory, planning, action taxonomy | early agent taxonomy | pre-tool-protocol era | Use as baseline vocabulary, not frontier claim |
| [Rise and Potential of LLM Based Agents](https://arxiv.org/abs/2309.07864) | brain, perception, action framing | broad conceptual map | coarse on production ops | Good intro for readers before stack-specific papers |
| [Agentic Reasoning for Large Language Models](https://arxiv.org/abs/2601.12538v1) | reasoning methods from CoT to agent loops | reasoning lineage | reasoning-heavy, less ops-heavy | Use to position planning modules inside modern harnesses |
| [Adaptation of Agentic AI](https://arxiv.org/abs/2512.16301v1) | post-training, memory, skills | unifies adaptation mechanisms | survey, not a benchmark | Best umbrella for self-improving agent paper framing |
| [Memory in the Age of AI Agents](https://arxiv.org/abs/2512.13564v1) | memory forms, functions, dynamics | taxonomy anchor | weak on adversarial persistent state | Use to define memory variables before tool/context experiments |

### 4.2 Planning and Reasoning

| Work | Core mechanism | Evidence role | Limitation | Next-paper leverage |
|---|---|---|---|---|
| [ReAct](https://arxiv.org/abs/2210.03629) | interleaves thought and action | canonical inner loop | fragile over long horizons | Use as low-cost baseline for any agent benchmark |
| [Tree of Thoughts](https://arxiv.org/abs/2305.10601) | search over intermediate thoughts | inference-time search | expensive and task-shaped | Use as planner baseline when branching matters |
| [Reflexion](https://arxiv.org/abs/2303.11366) | verbal feedback as memory | self-correction ancestor | reflection can rationalize failures | Bridge to faithfulness and memory contamination tests |
| [LATS](https://arxiv.org/abs/2310.04406) | tree search plus reflection | strong planning scaffold | cost and branching control | Good high-compute baseline for hard tasks |
| [PlanBench](https://arxiv.org/abs/2206.10498) | planning and change reasoning benchmark | planning eval anchor | not a full tool agent | Use to isolate planning from tool execution |
| [Reflection-Bench](https://arxiv.org/abs/2410.16270) | probes reflection ability | reflection evaluation | may not test action consequences | Use to separate reflection quality from task success |

### 4.3 Tool Use, Skills, and Protocols

| Work | Core mechanism | Evidence role | Limitation | Next-paper leverage |
|---|---|---|---|---|
| [Toolformer](https://arxiv.org/abs/2302.04761) | self-supervised tool-call insertion | tool-use learning origin | simple tool environments | Historical baseline for learned tool use |
| [ToolLLM / ToolBench](https://arxiv.org/abs/2307.16789) | large API corpus and benchmark | long-tail API grounding | API selection not full ops | Use for tool distribution shift baselines |
| [Gorilla](https://arxiv.org/abs/2305.15334) | retrieval-aware API calling | API-call grounding | single-call emphasis | Useful for schema retrieval comparisons |
| [BFCL](https://gorilla.cs.berkeley.edu/leaderboard.html) | function-call benchmark | modern tool-call leaderboard | limited persistent memory | Natural substrate for MemoryBench-Tool |
| [ToolSandbox](https://arxiv.org/abs/2408.04682) | stateful conversational tool eval | closer to real tool sessions | still synthetic | Good stateful tool baseline |
| [GTA: A Benchmark for General Tool Agents](https://arxiv.org/abs/2407.08713) | general tool-agent benchmark | repo recommended benchmark | benchmark breadth over mechanism depth | Use to compare generality vs specialization |
| [Evolution of Tool Use in LLM Agents](https://arxiv.org/abs/2603.22862) | survey from single-call to orchestration | tool roadmap | survey only | Use as literature backbone for tool-memory paper |
| [SKILL0](https://arxiv.org/abs/2604.02268) | in-context RL for skill internalization | skill learning frontier | needs external validation | Bridge between RL and procedural memory |
| [EvoSkills](https://arxiv.org/abs/2604.01687) | skill co-evolution with verification | verification-centered skill evolution | verification may overfit | Good comparison for co-evolutionary skill libraries |
| [SkillX](https://arxiv.org/abs/2604.04804) | constructs skill knowledge bases | skill KB automation | quality and governance open | Use for skill retrieval and registry design |
| [SkillsBench](https://arxiv.org/abs/2602.12670) | benchmark for skill usage | skill eval anchor | wild settings still thin | Use as baseline for skill vs tool experiments |
| [SKILLFLOW](https://arxiv.org/abs/2604.17308) | lifelong skill discovery/evolution benchmark | continual skill eval | benchmark recency risk | Strong benchmark neighbor for SkillNet-style work |
| [SkillLearnBench](https://arxiv.org/abs/2604.20087) | continual skill generation benchmark | real-world skill learning | may not cover adversarial skills | Use to test skill accumulation failure modes |
| [SoK: Agentic Skills](https://arxiv.org/abs/2602.20867) | skills beyond tool use | definition anchor | survey not system | Use to define skill boundaries in next paper |

### 4.4 Memory and Self-Evolution

| Work | Core mechanism | Evidence role | Limitation | Next-paper leverage |
|---|---|---|---|---|
| [MemGPT / Letta](https://arxiv.org/abs/2310.08560) | virtual context and memory paging | stateful agent memory ancestor | memory safety not central | Baseline for long-lived memory experiments |
| [SimpleMem](https://arxiv.org/abs/2601.02553) | efficient lifelong memory | practical memory baseline | needs tool-rich validation | Use as lightweight baseline for MemoryBench-Tool |
| [MEMRL](https://arxiv.org/abs/2601.03192) | runtime RL on episodic memory | memory plus RL bridge | reward design challenge | Key reference for RL memory experiments |
| [Active Context Compression](https://arxiv.org/abs/2601.07190v1) | autonomous memory/context compression | context engineering bridge | compression faithfulness risk | Ablate Write/Select/Compress/Isolate policies |
| [Trajectory-Informed Memory Generation](https://arxiv.org/abs/2603.10600) | memory from execution traces | self-improving experience extraction | trace poison risk | Natural adversarial memory target |
| [Large Language Model Agents Are Not Always Faithful Self-Evolvers](https://arxiv.org/abs/2601.22436) | tests faithfulness of self-evolution | safety and evaluation warning | does not solve governance | Anchor for faithful self-evolution paper |
| [SEA-Eval](https://arxiv.org/abs/2604.08988) | benchmark beyond episodic self-evolution | self-evolution eval anchor | new benchmark maturity | Use to measure persistent improvement, not one-shot success |
| [Frontier-Eng](https://arxiv.org/abs/2604.12290) | self-evolving engineering benchmark | real-world engineering orientation | domain-specific | Baseline for terminal/coding evolution |
| [PolicyBank](https://arxiv.org/abs/2604.15505) | evolving policy understanding | policy memory primitive | needs safety controls | Bridge to governance memory |

### 4.5 Research and Scientific Agents

| Work | Core mechanism | Evidence role | Limitation | Next-paper leverage |
|---|---|---|---|---|
| [The AI Scientist](https://arxiv.org/abs/2408.06292) | automated open-ended scientific discovery | field-shaping system | evaluation and novelty concerns | Must-cite for research-agent papers |
| [AI Scientist-v2](https://arxiv.org/abs/2504.08066) | workshop-level automated scientific discovery | improved AI Scientist lineage | still hard to validate novelty | Compare against human-in-loop research IDEs |
| [Agent Laboratory](https://arxiv.org/abs/2501.04227) | research workflow automation | end-to-end research scaffold | lab grounding varies | Useful baseline for research pipeline agents |
| [Deep Research: A Systematic Survey](https://arxiv.org/abs/2512.02038v1) | deep research system taxonomy | research-agent anchor | survey lag risk | Use to structure deep research benchmark sections |
| [How Far Are We from Genuinely Useful Deep Research Agents?](https://arxiv.org/abs/2512.01948v1) | gap analysis for deep research utility | practical critique | may be product-context dependent | Use to motivate synthesis-gap papers |
| [DeepResearch Bench](https://arxiv.org/abs/2506.11763) | benchmark for deep research agents | research eval anchor | report quality remains hard | Baseline for report/synthesis tasks |
| [AIRS-Bench](https://arxiv.org/abs/2602.06855) | frontier AI research science tasks | science-agent benchmark | domain breadth vs depth tradeoff | Use for scientific agent evaluation |
| [FIRE-Bench](https://arxiv.org/abs/2602.02905) | rediscovery of scientific insights | rediscovery benchmark | may reward known-path reasoning | Good controlled science benchmark |
| [SciVisAgentBench](https://arxiv.org/abs/2603.29139) | scientific data analysis and visualization agents | analysis plus visualization eval | new and domain-specific | Bridge to data-agent and lab-agent work |

### 4.6 Web, GUI, Mobile, and Computer-Use

| Work | Core mechanism | Evidence role | Limitation | Next-paper leverage |
|---|---|---|---|---|
| [WebArena](https://github.com/web-arena-x/webarena) | realistic web task environment | web-agent eval anchor | self-hosting ops burden | Use for browser context-engineering experiments |
| [VisualWebArena](https://arxiv.org/abs/2401.13649) | vision-grounded web tasks | visual web benchmark | web-only | Ablate screenshot vs DOM context |
| [BrowserGym](https://github.com/ServiceNow/BrowserGym) | Gym-style browser-agent environments | unified web harness | environment maintenance | Best infra for repeatable web-agent papers |
| [Mind2Web](https://arxiv.org/abs/2306.06070) | real website task dataset | open-web generalization | offline/trace bias | Use for web action prediction baseline |
| [OSWorld](https://arxiv.org/abs/2404.07972) | full OS-in-VM benchmark | desktop GUI anchor | VM cost and flakiness | Core target for computer-use context engineering |
| [WorldGUI](https://arxiv.org/html/2502.08047v3) | GUI tasks from any starting point | distribution shift stress | benchmark maturity | Use for robustness under UI-state variation |
| [DigiRL](https://arxiv.org/abs/2406.11896) | offline plus online RL for Android agents | mobile GUI training | Android-specific | Bridge mobile agency to RL |
| [Foundations and Recent Trends in Multimodal Mobile Agents](https://arxiv.org/abs/2411.02006) | mobile-agent survey | mobile taxonomy | survey only | Use to scope mobile vs desktop CUA |

### 4.7 Embodied and Robotic Agents

| Work | Core mechanism | Evidence role | Limitation | Next-paper leverage |
|---|---|---|---|---|
| [SayCan](https://arxiv.org/abs/2204.01691) | LLM planning plus affordance values | embodied LLM grounding | limited manipulation generality | Historical anchor for robot agents |
| [PaLM-E](https://arxiv.org/abs/2303.03378) | embodied multimodal LM | VLM-to-robot bridge | closed and compute-heavy | Use to trace multimodal embodiment |
| [RT-2](https://arxiv.org/abs/2307.15818) | vision-language-action fine-tuning | robotic generalization | closed stack | Contrast with open VLA stacks |
| [OpenVLA](https://arxiv.org/abs/2406.09246) | open 7B vision-language-action model | open robot policy anchor | robot data cost | Strong platform for robot skill memory |
| [pi0](https://arxiv.org/html/2410.24164v1) | flow-matching VLA for dexterous control | contact-rich control frontier | robotics-specific data burden | Bridge continuous control to skill abstraction |
| [pi0.5](https://arxiv.org/pdf/2504.16054) | open-world VLA generalization | deployment generalization | hardware and evaluation barriers | Test memory/skills under new environments |
| [Voyager](https://github.com/MineDojo/Voyager) | Minecraft skill library | procedural memory bridge | game domain | Conceptual link from skills to embodiment |

### 4.8 Software and Coding Agents

| Work | Core mechanism | Evidence role | Limitation | Next-paper leverage |
|---|---|---|---|---|
| [SWE-bench](https://github.com/SWE-bench/SWE-bench) | real GitHub issues to patches | coding-agent eval anchor | patch success not full engineering quality | Use for code-agent baselines |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | agent-computer interface for code | academic software-agent scaffold | code-domain focus | Good controllable coding-agent baseline |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | open CodeAct-style software agent platform | production-like coding harness | heavy stack | Use for realistic terminal-agent studies |
| [CodeAct](https://arxiv.org/abs/2402.01030) | code as action language | programmatic action bridge | sandbox/security burden | Useful action-language baseline |
| [OpenDev](https://arxiv.org/abs/2603.05344) | terminal coding-agent architecture | context engineering lessons | technical report scope | Directly relevant to harness engineering |
| [LoCoBench](https://arxiv.org/abs/2509.09614) | long-context software benchmark | context-policy eval | coding-specific | Use for context strategy ablations |

### 4.9 RL / Post-Training for Agents

| Work | Core mechanism | Evidence role | Limitation | Next-paper leverage |
|---|---|---|---|---|
| [Search-R1](https://github.com/PeterGriffinJin/Search-R1) | RL for search-tool use | agentic retrieval training | search-specific | Bridge retrieval, tools, and RL |
| [WebDancer](https://arxiv.org/abs/2505.22648) | SFT cold start plus RL for web agents | trained web agency | web-domain focus | Compare prompted vs trained browser agents |
| [Agent Lightning](https://github.com/microsoft/agent-lightning) | decoupled RL for agent loops | train arbitrary agent workflows | framework maturity | Candidate training substrate for tool agents |
| [GRPO analysis](https://arxiv.org/abs/2503.06639) | group-relative RL dynamics | RLVR methodology | not agent-specific | Use for method section when using GRPO-like training |
| [DAPO](https://arxiv.org/html/2503.14476v2) | large-scale RL recipe | post-training infrastructure | math/code bias | Contrast RLVR recipes with tool/web rewards |

### 4.10 Safety and Adversarial Robustness

| Work | Core mechanism | Evidence role | Limitation | Next-paper leverage |
|---|---|---|---|---|
| [AgentDojo](https://agentdojo.spylab.ai/) | indirect prompt injection under tool use | dynamic agent-security eval | tool suite constrained | Core safety baseline for memory/tool poisoning |
| [AgentHarm](https://arxiv.org/abs/2410.09024) | harmful task benchmark | malicious-query resistance | static benchmark risk | Use for policy refusal layer |
| [OS-Harm](https://arxiv.org/abs/2503.04404) | harmful desktop tasks | computer-use safety | OS task coverage evolving | Bridge CUA safety and OSWorld |
| [ST-WebAgentBench](https://arxiv.org/abs/2410.06703) | web safety and trustworthiness | web policy benchmark | web-only | Use for browser-agent safety eval |
| [Adaptive attacks on indirect prompt injection defenses](https://arxiv.org/abs/2503.00061) | adaptive attacker defeats defenses | threat realism | defense-specific | Use to avoid weak prompt-injection claims |
| [OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) | MCP-specific security risks | production checklist | not a benchmark | Map tool-protocol threats to experiments |

### 4.11 Evaluation and Agent-Ops

| Work | Core mechanism | Evidence role | Limitation | Next-paper leverage |
|---|---|---|---|---|
| [AgentBench](https://arxiv.org/abs/2308.03688) | eight environments for LLM-as-agent | general benchmark anchor | older agent regimes | Use as broad sanity baseline |
| [GAIA](https://arxiv.org/abs/2311.12983) | real-world assistant tasks | deep assistant eval | not full production ops | Good high-level capability benchmark |
| [TheAgentCompany](https://arxiv.org/abs/2412.14161) | simulated office work | long-horizon workplace eval | simulation fidelity | Bridge to enterprise-agent work |
| [tau-bench](https://github.com/sierra-research/tau-bench) | tool plus policy support tasks | ops-shaped reliability | narrow domains | Good for tool-policy SLO papers |
| [tau2-bench](https://github.com/sierra-research/tau2-bench) | dual-control support benchmark | richer ops reliability | simulator fidelity | Strong substrate for Agent SLO Bench |
| [Measuring Agents in Production](https://arxiv.org/abs/2512.04123v1) | production telemetry and measurement | ops anchor | implementation details vary | Use for SLO/cost/reliability framing |
| [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296v1) | scaling laws for agent systems | scaling framework | early science | Frame compute, context, and tool-call scaling |

---

## 5. Auto-Ranked Elite Leaderboard From The Repo

Ranking heuristic: repo marker weight + repeated appearance count + paper/resource type + title relevance to agent layers. This is not a quality score; it is a triage score for what to inspect first.

| Rank | Work | Topic | Type | Repo marker | Source count | Link |
|---:|---|---|---|---|---:|---|
| 1 | A Survey of Frontiers in LLM Reasoning: Inference Scaling, Learning to Reason, and Agentic Systems | Architecture: Agent Framework | survey | recommended survey | 2 | [link](https://openreview.net/forum?id=SlsZZ25InC) |
| 2 | AI Agent Architectures for Reasoning, Planning, and Tool Calling: A Survey | Architecture: Agent Framework | survey | recommended survey | 1 | [link](https://arxiv.org/abs/2404.11584) |
| 3 | GTA: A Benchmark for General Tool Agents | Capability: Tool Use | benchmark | recommended benchmark | 1 | [link](https://arxiv.org/abs/2407.08713) |
| 4 | OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer | Application: Digital Agents | benchmark | recommended benchmark | 1 | [link](https://arxiv.org/abs/2404.07972) |
| 5 | Advances and Challenges in Foundation Agents: From Brain-Inspired Intelligence to Evolutionary, Collaborative, and Safe Systems | Architecture: Agent Framework | survey | recommended survey | 2 | [link](https://arxiv.org/abs/2504.01990) |
| 6 | MMAU: A Holistic Benchmark of Agent Capabilities Across Diverse Domains | Capability: Evaluation | benchmark | recommended benchmark | 1 | [link](https://arxiv.org/abs/2407.18961) |
| 7 | Foundations and Recent Trends in Multimodal Mobile Agents: A Survey | Application: Digital Agents | survey | recommended survey | 1 | [link](https://arxiv.org/abs/2411.02006) |
| 8 | Large Language Model based Multi-Agents: A Survey of Progress and Challenges | Application: Multi Agent | survey | recommended survey | 1 | [link](https://arxiv.org/abs/2402.01680) |
| 9 | Large Language Model-Based Agents for Software Engineering: A Survey | Application: Software Agents | survey | recommended survey | 1 | [link](https://arxiv.org/abs/2409.02977) |
| 10 | Large Language Model-Brained GUI Agents: A Survey | Application: Digital Agents | survey | recommended survey | 1 | [link](https://arxiv.org/abs/2411.18279) |
| 11 | Personal LLM Agents: Insights and Survey About the Capability, Efficiency, and Security | Application: Agentic Ai System | survey | recommended survey | 2 | [link](https://arxiv.org/abs/2401.05459) |
| 12 | Agentic Large Language Models, a survey | Architecture: Agent Framework | survey | recommended survey | 1 | [link](https://www.arxiv.org/abs/2503.23037) |
| 13 | From Reasoning to Learning: A Survey on Hypothesis Discovery and Rule Learning with Large Language Models | Application: Research Agents | survey | recommended survey | 1 | [link](https://arxiv.org/abs/2505.21935) |
| 14 | Navigating the Risks: A Survey of Security, Privacy, and Ethics Threats in LLM-Based Agents | Capability: Safety | survey | recommended survey | 1 | [link](https://arxiv.org/abs/2411.09523) |
| 15 | Reflection-Bench: Probing AI Intelligence with Reflection | Capability: Self Correction | benchmark | recommended benchmark | 1 | [link](https://arxiv.org/abs/2410.16270) |
| 16 | Levels of AGI for Operationalizing Progress on the Path to AGI | Architecture: Agent Framework | survey | recommended survey | 1 | [link](https://arxiv.org/abs/2311.02462) |
| 17 | Vision-and-Language Navigation Today and Tomorrow: A Survey in the Era of Foundation Models | Application: Embodied Agents | survey | recommended survey | 1 | [link](https://arxiv.org/abs/2407.07035) |
| 18 | From Storage to Experience: A Survey on the Evolution of LLM Agent Memory Mechanisms | README highlights | survey | survey | 6 | [link](https://www.preprints.org/manuscript/202601.0618) |
| 19 | How Far Are We from Genuinely Useful Deep Research Agents? | README highlights | recommended | recommended | 3 | [link](https://arxiv.org/abs/2512.01948v1) |
| 20 | SEA-Eval: A Benchmark for Evaluating Self-Evolving Agents Beyond Episodic Assessment | README highlights | benchmark | benchmark | 3 | [link](https://arxiv.org/abs/2604.08988) |
| 21 | SKILLFLOW: Benchmarking Lifelong Skill Discovery and Evolution for Autonomous Agents | README highlights | benchmark | benchmark | 4 | [link](https://arxiv.org/abs/2604.17308) |
| 22 | Frontier-Eng: Benchmarking Self-Evolving Agents on Real-World Engineering Tasks with Generative Optimization | README highlights | benchmark | benchmark | 3 | [link](https://arxiv.org/abs/2604.12290) |
| 23 | Measuring Agents in Production | README highlights | recommended | recommended | 3 | [link](https://arxiv.org/abs/2512.04123v1) |
| 24 | PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-agent Tasks | Application: Embodied Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2411.00081) |
| 25 | Towards a Science of Scaling Agent Systems | README highlights | recommended | recommended | 3 | [link](https://arxiv.org/abs/2512.08296v1) |
| 26 | A Rigorous Benchmark with Multidimensional Evaluation for Deep Research Agents: From Answers to Reports | Application: Deep Research Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2510.02190) |
| 27 | Benchmarking Multi-Agent LLM Architectures for Financial Document Processing: A Comparative Study of Orchestration Patterns, Cost-Accuracy Tradeoffs and Production Scaling Strategies | Application: Finance Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2603.22651) |
| 28 | Building Self-Evolving Agents via Experience-Driven Lifelong Learning: A Framework and Benchmark | Capability: Self Evolution | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2508.19005) |
| 29 | DeepResearch Bench: A Comprehensive Benchmark for Deep Research Agents | Application: Deep Research Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2506.11763) |
| 30 | EAIRiskBench: Towards Evaluating Physical Risk Awareness for Task Planning of Foundation Model-based Embodied AI Agents | Application: Embodied Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2408.04449) |
| 31 | From Web Search towards Agentic Deep Research: Incentivizing Search with Reasoning Agents | Application: Deep Research Agents | survey | survey | 2 | [link](https://www.arxiv.org/abs/2506.18959) |
| 32 | MiroEval: Benchmarking Multimodal Deep Research Agents in Process and Outcome | Application: Deep Research Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2603.28407) |
| 33 | RESEARCHRUBRICS: A Benchmark of Prompts and Rubrics For Evaluating Deep Research Agents | Application: Deep Research Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2511.07685v1) |
| 34 | SciVisAgentBench: A Benchmark for Evaluating Scientific Data Analysis and Visualization Agents | README highlights | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2603.29139) |
| 35 | SkillLearnBench: Benchmarking Continual Learning Methods for Agent Skill Generation on Real-World Tasks | README highlights | benchmark | benchmark | 3 | [link](https://arxiv.org/abs/2604.20087) |
| 36 | SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks | README highlights | benchmark | benchmark | 3 | [link](https://arxiv.org/abs/2602.12670) |
| 37 | ST-WebAgentBench: A Benchmark for Evaluating Safety and Trustworthiness in Web Agents | Capability: Safety | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2410.06703) |
| 38 | Adaptation of Agentic AI: A Survey of Post-Training, Memory, and Skills | README highlights | survey | survey | 3 | [link](https://arxiv.org/abs/2512.16301v1) |
| 39 | Agent-RewardBench: Towards a Unified Benchmark for Reward Modeling across Perception, Planning, and Safety in Real-World Multimodal Agents | Capability: Evaluation | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2506.21252) |
| 40 | Agent-SafetyBench: Evaluating the Safety of LLM Agents | Application: Embodied Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2412.14470) |
| 41 | Agentic Information Retrieval | Application: Deep Research Agents | recommended | recommended | 1 | [link](https://arxiv.org/abs/2410.09713) |
| 42 | Agentic Web: Weaving the Next Web with AI Agents | Application: Digital Agents | recommended | recommended | 1 | [link](https://arxiv.org/abs/2507.21206) |
| 43 | Automated Design of Agentic Systems | Architecture: Agent Framework | recommended | recommended | 2 | [link](https://arxiv.org/abs/2408.08435) |
| 44 | BattleAgentBench: A Benchmark for Evaluating Cooperation and Competition Capabilities of Language Models in Multi-Agent Systems | Application: Multi Agent | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2408.15971) |
| 45 | Can Deep Research Agents Find and Organize? Evaluating the Synthesis Gap with Expert Taxonomies | Application: Deep Research Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2601.12369v1) |
| 46 | CLAWSBENCH: Evaluating Capability and Safety of LLM Productivity Agents in Simulated Workspaces | Application: Enterprise Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2604.05172) |
| 47 | CONTEXTBENCH: A Benchmark for Context Retrieval in Coding Agents | Application: Software Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2602.05892) |
| 48 | DABstep: Data Agent Benchmark for Multi-step Reasoning | Application: Data Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2506.23719) |
| 49 | DeepResearchEval: An Automated Framework for Deep Research Task Construction and Agentic Evaluation | Application: Deep Research Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2601.09688v1) |
| 50 | DESIGN PRINCIPLES FOR THE CONSTRUCTION OF A BENCHMARK EVALUATING SECURITY OPERATION CAPABILITIES OF MULTI-AGENT AI SYSTEMS | Capability: Safety | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2603.28998) |
| 51 | Evaluating Large Language Models in Scientific Discovery | README highlights | benchmark | benchmark | 3 | [link](https://arxiv.org/abs/2512.15567v1) |
| 52 | Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions | Capability: Memory | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2507.05257) |
| 53 | FIRE-Bench: Evaluating Agents on the Rediscovery of Scientific Insights | README highlights | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2602.02905) |
| 54 | FlowBench: Revisiting and Benchmarking Workflow-Guided Planning for LLM-based Agents | Capability: Planning | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2406.14884) |
| 55 | InsightEval: An Expert-Curated Benchmark for Assessing Insight Discovery in LLM-Driven Data Agents | Application: Data Agents | benchmark | benchmark | 2 | [link](https://www.arxiv.org/abs/2511.22884) |
| 56 | PlanBench: An Extensible Benchmark for Evaluating Large Language Models on Planning and Reasoning about Change | Capability: Planning | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2206.10498) |
| 57 | ReportBench: Evaluating Deep Research Agents via Academic Survey Tasks | Application: Deep Research Agents | benchmark | benchmark | 1 | [link](https://www.arxiv.org/abs/2508.15804) |
| 58 | SafeAgentBench: A Benchmark for Safe Task Planning of Embodied LLM Agents | Capability: Safety | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2412.13178) |
| 59 | SoK: Agentic Skills — Beyond Tool Use in LLM Agents | README highlights | survey | survey | 3 | [link](https://arxiv.org/abs/2602.20867) |
| 60 | Toward Efficient Agents: Memory, Tool learning, and Planning | README highlights | survey | survey | 2 | [link](https://arxiv.org/abs/2601.14192v1) |
| 61 | Towards Personalized Deep Research: Benchmarks and Evaluations | Application: Deep Research Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2509.25106) |
| 62 | You Don’t Know Until You Click: Automated GUI Testing for Production-Ready Software Evaluation | Application: Digital Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2508.14104) |
| 63 | A Comprehensive Survey of Self-Evolving AI Agents | Capability: Self Evolution | survey | survey | 2 | [link](https://arxiv.org/abs/2508.07407) |
| 64 | A Comprehensive Survey on Reinforcement Learning-based Agentic Search: Foundations, Roles, Optimizations, Evaluations, and Applications | Capability: Learning | survey | survey | 2 | [link](https://arxiv.org/abs/2510.16724) |
| 65 | A Taxonomy of AgentOps for Enabling Observability of Foundation Model based Agents | Architecture: Agent Framework | recommended | recommended | 1 | [link](https://arxiv.org/abs/2411.05285) |
| 66 | A3: Android Agent Arena for Mobile GUI Agents | Application: Digital Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2501.01149) |
| 67 | AGENCYBENCH: Benchmarking the Frontiers of Autonomous Agents in 1M-Token Real-World Contexts | Application: Enterprise Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2601.11044v2) |
| 68 | Agent Skills for Large Language Models: Architecture, Acquisition, Security, and the Path Forward | README highlights | survey | survey | 3 | [link](https://arxiv.org/abs/2602.12430) |
| 69 | Agent0: Unleashing Self-Evolving Agents from Zero Data via Tool-Integrated Reasoning | Capability: Learning | paper | - | 7 | [link](https://arxiv.org/abs/2511.16043v1) |
| 70 | AgentArch: A Comprehensive Benchmark to Evaluate Agent Architectures in Enterprise | Capability: Evaluation | benchmark | benchmark | 1 | [link](https://www.arxiv.org/abs/2509.10769) |
| 71 | AGENTIF: Benchmarking Instruction Following of Large Language Models in Agentic Scenarios | Capability: Evaluation | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2505.16944) |
| 72 | AGENTREWARDBENCH: Evaluating Automatic Evaluations of Web Agent Trajectories | Capability: Evaluation | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2504.08942) |
| 73 | AIRS-Bench: a Suite of Tasks for Frontier AI Research Science Agents | README highlights | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2602.06855) |
| 74 | AJ-Bench: Benchmarking Agent-as-a-Judge for Environment-Aware Evaluation | Capability: Self Correction | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2604.18240) |
| 75 | AlphaEval: Evaluating Agents in Production | Capability: Evaluation | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2604.12162) |
| 76 | AppWorld: A Controllable World of Apps and People for Benchmarking Interactive Coding Agents | Application: Digital Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2407.18901) |
| 77 | ARE: Scaling Up Agent Environments and Evaluations | Capability: Evaluation | benchmark | benchmark | 1 | [link](http://arxiv.org/abs/2509.17158) |
| 78 | AssertBench: A Benchmark for Evaluating Self-Assertion in Large Language Models | Capability: Evaluation | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2506.11110) |
| 79 | AssetOpsBench: Benchmarking AI Agents for Task Automation in Industrial Asset Operations and Maintenance | Application: Enterprise Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2506.03828) |
| 80 | Autonomous Evaluation and Refinement of Digital Agents | Application: Digital Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2404.06474) |
| 81 | BALROG: Benchmarking Agentic LLM and VLM Reasoning On Games | Application: Embodied Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2411.13543) |
| 82 | BankerToolBench: Evaluating AI Agents in End-to-End Investment Banking Workflows | Application: Finance Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2604.11304) |
| 83 | Benchmark Test-Time Scaling of General LLM Agents | Capability: Evaluation | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2602.18998) |
| 84 | BOLAA: Benchmarking and Orchestrating LLM-augmented Autonomous Agents | Architecture: Agent Framework | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2308.05960) |
| 85 | BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents | Application: Digital Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2504.12516) |
| 86 | Charactereval: A Chinese Benchmark for Role-Playing Conversational Agent Evaluation | Capability: Profile | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2401.01275) |
| 87 | CodeAgent: Enhancing Code Generation with Tool-Integrated Agent Systems for Real-World Repo-level Coding Challenges | Capability: Tool Use | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2401.07339) |
| 88 | Deep Research Agents: A Systematic Examination And Roadmap | Application: Deep Research Agents | survey | survey | 2 | [link](https://arxiv.org/abs/2506.18096) |
| 89 | Deep Research: A Systematic Survey | README highlights | survey | survey | 3 | [link](https://arxiv.org/abs/2512.02038v1) |
| 90 | DeepResearch Bench II: Diagnosing Deep Research Agents via Rubrics from Expert Report | Application: Deep Research Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2601.08536v1) |
| 91 | DefenderBench: A Toolkit for Evaluating Language Agents in Cybersecurity Environments | Capability: Safety | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2506.00739) |
| 92 | DRBench: A Realistic Benchmark for Enterprise Deep Research | Application: Deep Research Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2510.00172) |
| 93 | EmbodiedEval: Evaluate Multimodal LLMs as Embodied Agents | Application: Embodied Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2501.11858) |
| 94 | Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents? | Application: Software Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2602.11988) |
| 95 | Evaluating Memory Structure in LLM Agents | Capability: Memory | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2602.11243) |
| 96 | Evaluation and Benchmarking of LLM Agents: A Survey | Capability: Evaluation | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2507.21504) |
| 97 | Evaluation and Benchmarking Suite for Financial Large Language Models and Agents | Application: Finance Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2602.19073) |
| 98 | Finance Agent Benchmark: Benchmarking LLMs on Real-world Financial Research Tasks | Application: Finance Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2508.00828) |
| 99 | FinVault: Benchmarking Financial Agent Safety in Execution-Grounded Environments | Application: Finance Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2601.07853v1) |
| 100 | From Comprehension to Reasoning: A Hierarchical Benchmark for Automated Financial Research Reporting | Application: Finance Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2603.19254) |
| 101 | Future of Work with AI Agents: Auditing Automation and Augmentation Potential across the U.S. Workforce | Architecture: Agent Framework | recommended | recommended | 1 | [link](https://arxiv.org/abs/2506.06576) |
| 102 | GovBench: Benchmarking LLM Agents for Real-World Data Governance Workflows | Application: Agentic Ai System | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2512.04416v1) |
| 103 | Holistic Agent Leaderboard: The Missing Infrastructure for AI Agent Evaluation | Capability: Evaluation | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2510.11977) |
| 104 | HORIZONBENCH: Long-Horizon Personalization with Evolving Preferences | README highlights | benchmark | benchmark | 3 | [link](https://arxiv.org/abs/2604.17283) |
| 105 | How2Everything: Mining the Web for How-To Procedures to Evaluate and Improve LLMs | Application: Digital Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2602.08808) |
| 106 | InfoMosaic-Bench: Evaluating Multi-Source Information Seeking in Tool-Augmented Agents | Application: Deep Research Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2510.02271) |
| 107 | LLM-based Agentic Reasoning Frameworks: A Survey from Methods to Scenarios | Architecture: Agent Framework | survey | survey | 3 | [link](https://arxiv.org/abs/2508.17692) |
| 108 | LMR-BENCH: Evaluating LLM Agent’s Ability on Reproducing Language Modeling Research | Application: Research Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2506.17335) |
| 109 | LoCoBench: A Benchmark for Long-Context Large Language Models in Complex Software Engineering | Application: Software Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2509.09614) |
| 110 | MCP-Bench: Benchmarking Tool-Using LLM Agents with Complex Real-World Tasks via MCP Servers | Capability: Tool Use | benchmark | benchmark | 1 | [link](https://www.arxiv.org/abs/2508.20453) |
| 111 | MCPEval: Automatic MCP-based Deep Evaluation for AI Agent Models | Capability: Evaluation | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2507.12806) |
| 112 | Measuring Data Science Automation: A Survey of Evaluation Tools for AI Assistants and Agents | Application: Data Agents | survey | survey | 2 | [link](https://arxiv.org/abs/2506.08800) |
| 113 | Memory in the Age of AI Agents: A Survey Forms, Functions and Dynamics | README highlights | survey | survey | 3 | [link](https://arxiv.org/abs/2512.13564v1) |
| 114 | Meta-Thinking in LLMs via Multi-Agent Reinforcement Learning: A Survey | Capability: Self Correction | survey | survey | 2 | [link](https://arxiv.org/abs/2504.14520) |
| 115 | MetaTool Benchmark for Large Language Models: Deciding Whether to Use Tools and Which to Use | Application: Api Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2310.03128) |
| 116 | MLR-Bench: Evaluating AI Agents on Open-Ended Machine Learning Research | Application: Research Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2505.19955) |
| 117 | Multi-agent Embodied AI: Advances and Future Directions | Application: Embodied Agents | survey | survey | 2 | [link](https://arxiv.org/abs/2505.05108v1) |
| 118 | On The Planning Abilities of OpenAI’s o1 Models: Feasibility, Optimality, and Generalizability | Capability: Planning | recommended | recommended | 1 | [link](https://arxiv.org/abs/2409.19924) |
| 119 | OS-Marathon: Benchmarking Computer-Use Agents on Long-Horizon Repetitive Tasks | Application: Digital Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2601.20650v1) |
| 120 | R-Judge: Benchmarking Safety Risk Awareness for LLM Agents | Capability: Safety | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2401.10019) |
| 121 | Ready Jurist One: Benchmarking Language Agents for Legal Intelligence in Dynamic Environments | Application: Agentic Ai System | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2507.04037) |
| 122 | Reinforcement Learning Foundations for Deep Research Systems: A Survey | Application: Deep Research Agents | survey | survey | 2 | [link](https://arxiv.org/abs/2509.06733) |
| 123 | RuleArena: A Benchmark for Rule-Guided Reasoning with LLMs in Real-World Scenarios | Capability: Evaluation | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2412.08972) |
| 124 | Scaling Synthetic Data Creation with 1,000,000,000 Personas | Capability: Profile | recommended | recommended | 1 | [link](https://arxiv.org/abs/2406.20094) |
| 125 | Security Challenges in AI Agent Deployment: Insights from a Large Scale Public Competition | Capability: Safety | recommended | recommended | 1 | [link](https://arxiv.org/abs/2507.20526) |
| 126 | SOP-Bench: Complex Industrial SOPs for Evaluating LLM Agents | Application: Api Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2506.08119) |
| 127 | SPA-Bench: A Comprehensive Benchmark for SmartPhone Agent Evaluation | Application: Digital Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2410.15164) |
| 128 | SWE-Bench Pro: Can AI Agents Solve Long-Horizon Software Engineering Tasks? | Application: Software Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2509.16941) |
| 129 | SWE-Skills-Bench: Do Agent Skills Actually Help in Real-World Software Engineering? | Application: Software Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2603.15401) |
| 130 | TFRBench: A Reasoning Benchmark for Evaluating Forecasting Systems | Capability: Prediction | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2604.05364) |
| 131 | The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery | Application: Research Agents | recommended | recommended | 1 | [link](https://arxiv.org/abs/2408.06292) |
| 132 | The Evolution of Tool Use in LLM Agents: From Single-Tool Call to Multi-Tool Orchestration | README highlights | survey | survey | 2 | [link](https://arxiv.org/abs/2603.22862) |
| 133 | The Evolving Role of Large Language Models in Scientific Innovation: Evaluator, Collaborator, and Scientist | Application: Research Agents | survey | survey | 2 | [link](https://www.arxiv.org/abs/2507.11810) |
| 134 | The Safety Challenge of World Models for Embodied AI Agents: A Review | Application: Embodied Agents | survey | survey | 2 | [link](https://arxiv.org/abs/2510.05865) |
| 135 | ThinkGeo : Evaluating Tool-Augmented Agents for Remote Sensing Tasks | Capability: Tool Use | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2505.23752) |
| 136 | To CoT or not to CoT? Chain-of-thought helps mainly on math and symbolic reasoning | Capability: Reasoning | recommended | recommended | 1 | [link](https://arxiv.org/abs/2409.12183) |
| 137 | ToolHop: A Query-Driven Benchmark for Evaluating Large Language Models in Multi-Hop Tool Use | Capability: Tool Use | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2501.02506) |
| 138 | ToolSandbox: A Stateful, Conversational, Interactive Evaluation Benchmark for LLM Tool Use Capabilities | Capability: Tool Use | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2408.04682) |
| 139 | Towards Adaptive ML Benchmarks: Web-Agent-Driven Construction, Domain Expansion, and Metric Optimization | Application: Data Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2509.09321) |
| 140 | TravelPlanner: A Benchmark for Real-World Planning with Language Agents | Capability: Planning | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2402.01622) |
| 141 | Tree Search for Language Model Agents | Application: Digital Agents | recommended | recommended | 1 | [link](https://arxiv.org/abs/2407.01476) |
| 142 | VeRO: An Evaluation Harness for Agents to Optimize Agents | README highlights | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2602.22480) |
| 143 | VisualWebArena: Evaluating Multimodal Agents on Realistic Visual Web Tasks | Application: Digital Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2401.13649) |
| 144 | YC-Bench: Benchmarking AI Agents for Long-Term Planning and Consistent Execution | Application: Finance Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2604.01212) |
| 145 | τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains | Capability: Tool Use | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2406.12045) |
| 146 | A Benchmark for Deep Information Synthesis | Application: Deep Research Agents | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2602.21143) |
| 147 | A Survey of AI for Materials Science: Foundation Models, LLM Agents, Datasets, and Tools | Application: Api Agents | survey | survey | 2 | [link](https://arxiv.org/abs/2506.20743) |
| 148 | A Survey of Self-Evolving Agents: On Path to Artificial Super Intelligence | Capability: Self Evolution | survey | survey | 1 | [link](https://arxiv.org/abs/2507.21046) |
| 149 | A Survey of Slow Thinking-based Reasoning LLMs using Reinforced Learning and Inference-time Scaling Law | Capability: Reasoning | survey | survey | 2 | [link](https://www.arxiv.org/abs/2505.02665) |
| 150 | Agent Benchmarks Fail Public Sector Requirements | Application: Enterprise Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2601.20617v1) |
| 151 | Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents | Capability: Safety | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2410.02644) |
| 152 | AgentBench: Evaluating LLMs as Agents | Capability: Evaluation | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2308.03688) |
| 153 | AgentBoard: An Analytical Evaluation Board of Multi-turn LLM Agents | Capability: Evaluation | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2401.13178) |
| 154 | AgentDS Technical Report: Benchmarking the Future of Human-AI Collaboration in Domain-Specific Data Science | Application: Data Agents | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2603.19005) |
| 155 | AgentGym: Evolving Large Language Model-based Agents across Diverse Environments. | Capability: Self Evolution | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2406.04151) |
| 156 | AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents | Capability: Safety | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2410.09024) |
| 157 | Agentic Reasoning for Large Language Models | README highlights | survey | survey | 2 | [link](https://arxiv.org/abs/2601.12538v1) |
| 158 | AgentIF-OneDay: A Task-level Instruction-Following Benchmark for General AI Agents in Daily Scenarios | Capability: Evaluation | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2601.20613v1) |
| 159 | AgentLongBench: A Controllable Long Benchmark For Long-Contexts Agents via Environment Rollouts | Capability: Evaluation | benchmark | benchmark | 1 | [link](https://arxiv.org/abs/2601.20730v2) |
| 160 | AGENTRX: Diagnosing AI Agent Failures from Execution Trajectories | README highlights | benchmark | benchmark | 2 | [link](https://arxiv.org/abs/2602.02475) |

---

## 6. GitHub Repo Landscape

| Repo | Role | Best use | Limitation |
|---|---|---|---|
| [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | early viral autonomous agent | historical baseline | not the production frontier |
| [LangChain](https://github.com/langchain-ai/langchain) | agent/RAG integration layer | broad integrations | wide surface area |
| [browser-use](https://github.com/browser-use/browser-use) | browser-agent SDK | web automation | web-specific |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | SOP multi-agent software company | artifact-driven teams | heavy role system |
| [OpenHands](https://github.com/All-Hands-AI/OpenHands) | open coding-agent platform | SWE agents and server patterns | heavy stack |
| [AutoGen](https://github.com/microsoft/autogen) | multi-agent framework | research prototyping | older line in transition |
| [Mem0](https://github.com/mem0ai/mem0) | memory layer | product memory | extraction/privacy risk |
| [CrewAI](https://github.com/crewAIInc/crewAI) | role-based crews | team-style workflows | design quality dominates |
| [LlamaIndex](https://github.com/run-llama/llama_index) | RAG/data context infra | retrieval-heavy agents | tuning required |
| [LangGraph](https://github.com/langchain-ai/langgraph) | stateful graph runtime | durable workflows | graph complexity |
| [Letta](https://github.com/letta-ai/letta) | memory-first stateful agents | long-lived assistants | runtime overhead |
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | academic coding-agent scaffold | SWE-bench research | code-domain focus |
| [BrowserGym](https://github.com/ServiceNow/BrowserGym) | web-agent Gym | benchmarked web agents | environment ops |
| [OSWorld](https://github.com/xlang-ai/OSWorld) | OS benchmark | desktop agents | VM flakiness/cost |
| [openpi](https://github.com/Physical-Intelligence/openpi) | VLA robot stack | robot policy fine-tuning | data/compute heavy |
| [Agent-S](https://github.com/simular-ai/Agent-S) | GUI agent | computer-use baselines | scaffold-specific |
| [tau2-bench](https://github.com/sierra-research/tau2-bench) | ops-style agent benchmark | support/tool-policy eval | simulator fidelity |

---

## 7. Cross-Cutting Findings

### 7.1 The field moved from reasoning patterns to infrastructure

In 2023, the field was ReAct, Reflexion, ToT, and AutoGPT. In 2026, the frontier is tool protocols, memory planes, stateful runtimes, safety benchmarks, GUI environments, and production telemetry.

### 7.2 Tool use is the biggest missing bridge

Memory and context work often evaluate conversation or long-document tasks. Tool-use work often evaluates single-turn function calls. The missing benchmark is procedural memory across shifting tool distributions.

### 7.3 Computer-use is the commercial frontier

Web/API agents are useful when APIs exist. Computer-use agents matter when they do not. OSWorld, BrowserGym, WorldGUI, and browser-use show the field moving from "call a tool" to "operate a computer."

### 7.4 Embodied agents need memory and skills

VLA systems like OpenVLA and pi0 show action grounding, but agent-memory and skill-library ideas are not yet deeply integrated into robotics. Voyager is the conceptual bridge.

### 7.5 RL is becoming the capability escalator

Prompted agents remain strong for research and analysis. Web, mobile, search, and coding agents increasingly use SFT/RL/post-training because tool-rich environments provide verifiable rewards.

### 7.6 Safety must move from static prompts to persistent state

AgentDojo-style indirect prompt injection becomes worse when bad instructions enter memory, skill libraries, MCP tool outputs, or self-evolving playbooks. Static-agent safety is not enough.

### 7.7 The next elite papers will be cross-layer papers

The repo is crowded inside single categories. The best next papers will join categories: memory plus tools, context plus GUI, self-evolution plus adversarial evaluation, skills plus VLA, or RL plus production telemetry.

---

## 8. Open Research Gaps and Next-Paper Ideas

| Rank | Gap | Paper idea | Evidence papers | First experiment | Strongest baseline | Risk | Publishability angle |
|---:|---|---|---|---|---|---|---|
| 1 | memory x tool-use under API shift | MemoryBench-Tool: procedural memory for tool-augmented agents under distribution shift | BFCL, ToolSandbox, ToolBench, SimpleMem, MEMRL | BFCL subset with 100/50/0 percent tool overlap and memory replay | ReAct plus no-memory, Letta/Mem0/SimpleMem | benchmark construction may dominate contribution | first benchmark that makes tool memory measurable |
| 2 | adversarial self-evolving memory | Adversarial Memory: prompt-injected recall in self-evolving agents | AgentDojo, Reflexion, SEA-Eval, Not Always Faithful Self-Evolvers | poison 0.1/1/5 percent of trajectories in memory/skill banks | clean self-evolution and static-memory baselines | hard to distinguish poisoning from normal drift | connects safety to persistent state instead of prompts only |
| 3 | GUI context engineering | Computer-Use Context Engineer: Write/Select/Compress/Isolate for OSWorld | OSWorld, WorldGUI, BrowserGym, Agent-S, Active Context Compression | ablate screenshot, DOM/accessibility tree, action history, scratchpad compression | Agent-S or browser-use baseline | VM flakiness and cost | turns context engineering into a CUA science |
| 4 | MCP quality and tool-description smells | Smelly Tools: MCP schema antipatterns and auto-repair | MCP, OWASP MCP Top 10, ToolSandbox, ToolLLM | crawl public MCP servers and classify schema/description smells | raw schemas, linted schemas, LLM-rewritten schemas | public MCP corpus quality | protocol-era software engineering paper |
| 5 | skill vs tool vs procedural memory | What Is an Agent Skill? Definition and Benchmark | SoK Agentic Skills, SKILL0, SkillsBench, SkillFlow, Voyager | compare skill files, MCP tools, and learned procedural memory on same tasks | tool-only and prompt-only baselines | definition debates | unifies 2026 skill explosion |
| 6 | multi-agent memory boundaries | MultiMemBench: shared/private/federated memory under delegation | AutoGen, MetaGPT, A2A, MASAI, MemoryAgentBench | two-agent tasks with private, shared, and federated memory | single-agent memory baseline | evaluation confounds from role design | joins multi-agent and memory frontiers |
| 7 | context strategy ablation | Which Context Quadrant Buys What? | Context Engineering 318, LoCoBench, OpenDev, BrowserGym | 2^4 Write/Select/Compress/Isolate ablation over code/web/research agents | static long context baseline | large experiment matrix | turns a taxonomy into empirical science |
| 8 | faithful self-evolution | Faithfulness in Self-Evolving Agents | Not Always Faithful Self-Evolvers, SEA-Eval, Frontier-Eng | compare stated edits, actual edits, and downstream task improvement | self-report plus execution-trace baselines | needs careful human annotation | answers whether evolving agents know what changed |
| 9 | CUA safety | CUA-RedTeam for OSWorld | OS-Harm, AgentHarm, AgentDojo, ST-WebAgentBench | inject malicious GUI/web instructions into desktop workflows | policy-only refusal and tool sandbox baselines | risk of unsafe task design | safety benchmark for computer-use era |
| 10 | agent ops | Agent SLO Bench: latency/cost/reliability alongside accuracy | Measuring Agents in Production, tau2-bench, TheAgentCompany | instrument tau2-bench/OpenHands with cost, latency, retries, rollback | accuracy-only agents | telemetry portability | production relevance beyond benchmark score |
| 11 | VLA skills | Robot Skill Memory for VLA Agents | OpenVLA, openpi, pi0, Voyager, SkillFlow | add skill library and retrieval to VLA manipulation tasks | VLA without skill memory | robot data and hardware burden | bridges agent skills to robotics |
| 12 | RL memory | Memory for RL-Trained Agents | MEMRL, Search-R1, WebDancer, Agent Lightning | add external memory replay to search/web RL agents | RL agent without external memory | credit assignment through memory | joins post-training and persistent state |

### Recommended 3-Paper Roadmap

1. **MemoryBench-Tool** - highest fit with existing memory/context work and the largest uncovered repo bridge.
2. **Adversarial Memory** - extends self-evolution into safety with strong novelty and clear threat model.
3. **Computer-Use Context Engineer** - moves context engineering into OS/browser GUI agents, where commercial demand is highest.

Together these become a coherent program: **Memory Systems for Real-World Agents**.

---

## 9. Practical Reading Order

1. **Field map:** Repo README, agent surveys, foundation-agent surveys.
2. **Inner loop:** ReAct, Reflexion, ToT, LATS, ReWOO, PlanBench.
3. **Tool layer:** Toolformer, ToolLLM, Gorilla, BFCL, ToolSandbox, MCP, A2A.
4. **Skills:** SoK Agentic Skills, SKILL0, SkillsBench, SKILLFLOW, SkillLearnBench.
5. **Memory/context:** MemGPT/Letta, SimpleMem, MEMRL, Active Context Compression, Context Engineering chapter 318.
6. **Research agents:** AI Scientist, Agent Laboratory, Deep Research survey, DeepResearch Bench, FIRE-Bench.
7. **Embodiment:** WebArena, BrowserGym, OSWorld, WorldGUI, OpenVLA, openpi, Voyager.
8. **Training:** Search-R1, WebDancer, DigiRL, GRPO/DAPO, Agent Lightning.
9. **Safety/eval:** AgentDojo, AgentHarm, OS-Harm, ST-WebAgentBench, tau2-bench, Measuring Agents in Production.
10. **Next paper design:** MemoryBench-Tool, Adversarial Memory, Computer-Use Context Engineer.

---

## 10. Research-Idea Comparison Grid

| Idea | Novelty | Feasibility | Baseline clarity | Data burden | Best venue shape |
|---|---|---|---|---|---|
| MemoryBench-Tool | high: cross-layer memory plus tools | high: can build from BFCL/ToolSandbox | clear | medium | benchmark plus ablation |
| Adversarial Memory | high: persistent prompt injection | medium-high | clear if using AgentDojo variants | medium | security benchmark plus defense |
| Computer-Use Context Engineer | high: context taxonomy in GUI world | medium | clear but costly | high | systems plus benchmark paper |
| Smelly Tools | medium-high: MCP quality is timely | high | clear | low-medium | software engineering plus security |
| What Is an Agent Skill? | medium-high: definition plus benchmark | medium | harder | medium | survey plus benchmark |
| MultiMemBench | medium-high | medium | moderate | medium | multi-agent benchmark |
| Agent SLO Bench | medium | high | clear | low-medium | production eval paper |
| Robot Skill Memory | high | low-medium | moderate | very high | robotics systems paper |

---

## 11. Complete Repo Link Atlas

This atlas preserves every deduplicated link extracted from the repo Markdown files. It is intentionally compact and expandable: use browser search inside this document for a title, arXiv ID, topic, or repo file path.

<details>
<summary><strong>Application: Agentic Ai System</strong> - `application-papers/agentic-ai-system.md` - 138 links (138 papers, 0 resources)</summary>

- [A cybersecurity AI agent selection and decision support framework](https://arxiv.org/abs/2510.01751) - paper
- [A Human-Inspired Reading Agent with Gist Memory of Very Long Contexts](https://arxiv.org/abs/2402.09727) - paper
- [A Review of Large Language Models and Autonomous Agents in Chemistry](https://arxiv.org/abs/2407.01603) - paper [survey]
- [A Survey of Large Language Models in Discipline-specific Research: Challenges, Methods and Opportunities](https://arxiv.org/abs/2507.08425) - paper [survey]
- [A Survey of Reasoning and Agentic Systems in Time Series with Large Language Models](https://arxiv.org/abs/2509.11575) - paper [survey]
- [A Survey of Reasoning in Autonomous Driving Systems: Open Challenges and Emerging Paradigms](https://arxiv.org/abs/2603.11093) - paper [survey]
- [A Survey on LLM-powered Agents for Recommender Systems](https://arxiv.org/abs/2502.10050) - paper [survey]
- [A Systematic Survey on Large Language Models for Evolutionary Optimization: From Modeling to Solving](https://arxiv.org/abs/2509.08269) - paper [survey]; sources: 2
- [A Tale of LLMs and Induced Small Proxies: Scalable Agents for Knowledge Mining](https://arxiv.org/abs/2510.01427) - paper; sources: 3
- [Agent Bain vs. Agent McKinsey: A New Text-to-SQL Benchmark for the Business Domain](https://arxiv.org/abs/2510.07309) - paper
- [Agent Exchange: Shaping the Future of AI Agent Economics](https://arxiv.org/abs/2507.03904) - paper; sources: 2
- [Agent4Edu: Generating Learner Response Data by Generative Agents for Intelligent Education Systems](https://arxiv.org/abs/2501.10332) - paper
- [AgentA/B: Automated and Scalable Web A/B Testing with Interactive LLM Agents](https://arxiv.org/abs/2504.09723) - paper; sources: 2
- [Agentic AI in Healthcare & Medicine: A Seven-Dimensional Taxonomy for Empirical Evaluation of LLM-based Agents](https://arxiv.org/abs/2602.04813) - paper [survey]
- [Agentic AI in Remote Sensing: Foundations, Taxonomy, and Emerging Systems](https://arxiv.org/abs/2601.01891) - paper
- [Agentic Business Process Management: A Research Manifesto](https://arxiv.org/abs/2603.18916) - paper
- [Agentic Digital Twins: A Taxonomy of Capabilities for Understanding Possible Futures](https://arxiv.org/abs/2601.18799) - paper [survey]
- [Agentic Generative AI for Media Content Discovery at the National Football League](https://arxiv.org/abs/2510.07297) - paper
- [Agentic LLMs in the Supply Chain: Towards Autonomous Multi-Agent Consensus-Seeking](https://arxiv.org/abs/2411.10184) - paper
- [Agentic Reasoning and Refinement through Semantic Interaction](https://arxiv.org/abs/2510.02157) - paper
- [Agentic Retrieval of Topics and Insights from Earnings Calls](https://arxiv.org/abs/2507.07906) - paper; sources: 2
- [Agentic Systems in Radiology: Design, Applications, Evaluation, and Challenges](https://arxiv.org/abs/2510.09404) - paper
- [AgentInstruct: Toward Generative Teaching with Agentic Flows](https://arxiv.org/abs/2407.03502) - paper; sources: 2
- [Agents' Room: Narrative Generation through Multi-step Collaboration](https://arxiv.org/abs/2410.02603) - paper
- [AI Agent Systems for Supply Chains: Structured Decision Prompts and Memory Retrieval](https://arxiv.org/abs/2602.05524) - paper
- [AI-Press: A Multi-Agent News Generating and Feedback Simulation System Powered by Large Language Models](https://arxiv.org/abs/2410.07561) - paper
- [AIA Forecaster: Technical Report](https://arxiv.org/abs/2511.07678v1) - paper
- [AIM-Bench: Evaluating Decision-making Biases of Agentic LLM as Inventory Manager](https://arxiv.org/abs/2508.11416) - paper [benchmark]
- [AIOpsLab: A Holistic Framework to Evaluate AI Agents for Enabling Autonomous Clouds](https://arxiv.org/abs/2501.06706) - paper
- [ALE-Bench: A Benchmark for Long-Horizon Objective-Driven Algorithm Engineering](https://arxiv.org/abs/2506.09050) - paper [benchmark]; sources: 2
- [All Roads Lead to Rome: Unveiling the Trajectory of Recommender Systems Across the LLM Era](https://arxiv.org/abs/2407.10081) - paper [survey]
- [AlphaAgents: Large Language Model based Multi-Agents for Equity Portfolio Constructions](https://arxiv.org/abs/2508.11152) - paper
- [AlphaCast: A Human Wisdom-LLM Intelligence Co-Reasoning Framework for Interactive Time Series Forecasting](https://arxiv.org/abs/2511.08947v1) - paper
- [AMEM4Rec: Leveraging Cross-User Similarity for Memory Evolution in Agentic LLM Recommenders](https://arxiv.org/abs/2602.08837) - paper; sources: 2
- [An Agentic Framework with LLMs for Solving Complex Vehicle Routing Problems](https://www.arxiv.org/abs/2510.16701) - paper
- [An Agentic Toolkit for Adaptive Information Extraction from Regulatory Documents](https://arxiv.org/abs/2509.11773) - paper
- [An Comparative Analysis about KYC on a Recommendation System Toward Agentic Recommendation System](https://arxiv.org/abs/2512.23961v1) - paper
- [Application-Driven Value Alignment in Agentic AI Systems: Survey and Perspectives](https://arxiv.org/abs/2506.09656) - paper [survey]; sources: 2
- [Artificially intelligent agents in the social and behavioral sciences: A history and outlook](https://arxiv.org/abs/2510.05743) - paper; sources: 2
- [Automating Structural Engineering Workflows with Large Language Model Agents](https://arxiv.org/abs/2510.11004) - paper
- [Automating Supply Chain Disruption Monitoring via an Agentic AI Approach](https://arxiv.org/abs/2601.09680v1) - paper; sources: 3
- [AutoPatent: A Multi-Agent Framework for Automatic Patent Generation](https://arxiv.org/abs/2412.09796) - paper
- [BannerAgency: Advertising Banner Design with Multimodal LLM Agents](https://www.arxiv.org/abs/2503.11060) - paper
- [Build, Judge, Optimize: A Blueprint for Continuous Improvement of Multi-Agent Consumer Assistants](https://arxiv.org/abs/2603.03565) - paper
- [ClinicalAgent: Clinical Trial Multi-Agent System with Large Language Model-based Reasoning](https://arxiv.org/abs/2404.14777) - paper
- [Co-Investigator AI: The Rise of Agentic AI for Smarter, Trustworthy AML Compliance Narratives](https://arxiv.org/abs/2509.08380) - paper
- [Coding Reliable LLM-based Integrated Task and Knowledge Agents with GenieWorksheets](https://arxiv.org/abs/2407.05674) - paper
- [CORTEX: Collaborative LLM Agents for High-Stakes Alert Triage](https://arxiv.org/abs/2510.00311) - paper
- [Crisis-Bench: Benchmarking Strategic Ambiguity and Reputation Management in Large Language Models](https://arxiv.org/abs/2601.05570v1) - paper; sources: 3
- [Critical Foreign Policy Decisions (CFPD)-Benchmark: Measuring Diplomatic Preferences in Large Language Models](https://arxiv.org/abs/2503.06263) - paper [benchmark]
- [CRMAgent: A Multi-Agent LLM System for E-Commerce CRM Message Template Generation](https://arxiv.org/abs/2507.08325) - paper
- [CUDA Agent: Large-Scale Agentic RL for High-Performance CUDA Kernel Generation](https://arxiv.org/abs/2602.24286) - paper
- [DataEnvGym: Data Generation Agents in Teacher Environments with Student Feedback](https://arxiv.org/abs/2410.06215) - paper
- [Decide less, communicate more: On the construct validity of end-to-end fact-checking in medicine](https://www.arxiv.org/abs/2506.20876) - paper; sources: 2
- [Developing an AI Assistant for Knowledge Management and Workforce Training in State DOTs](https://arxiv.org/abs/2603.03302) - paper
- [Digital Twin AI: Opportunities and Challenges from Large Language Models to World Models](https://arxiv.org/abs/2601.01321) - paper; sources: 2
- [Document Intelligence in the Era of Large Language Models: A Survey](https://arxiv.org/abs/2510.13366) - paper [survey]
- [Does It Tie Out? Towards Autonomous Legal Agents in Venture Capital](https://arxiv.org/abs/2512.18658v1) - paper [benchmark]
- [EHRAgent: Code Empowers Large Language Models for Few-shot Complex Tabular Reasoning on Electronic Health Records](https://arxiv.org/abs/2401.07128) - paper
- [Eliciting Problem Specifications via Large Language Models](https://arxiv.org/abs/2405.12147) - paper
- [Emotionally Intelligent Task-oriented Dialogue Systems: Architecture, Representation, and Optimisation](https://arxiv.org/abs/2507.01594) - paper; sources: 2
- [Enabling Self-Improving Agents to Learn at Test Time With Human-In-The-Loop Guidance](https://www.arxiv.org/abs/2507.17131) - paper; sources: 3
- [Enhancing Cluster Resilience: LLM-agent Based Autonomous Intelligent Cluster Diagnosis System and Evaluation Framework](https://arxiv.org/abs/2411.05349) - paper
- [Enhancing LLMs for Impression Generation in Radiology Reports through a Multi-Agent System](https://arxiv.org/abs/2412.06828) - paper
- [Enhancing LLMs for Power System Simulations: A Feedback-driven Multi-agent Framework](https://arxiv.org/abs/2411.16707) - paper
- [Evaluating Implicit Regulatory Compliance in LLM Tool Invocation via Logic-Guided Synthesis](https://arxiv.org/abs/2601.08196v1) - paper
- [Evaluating Large Language Models as Expert Annotators](https://arxiv.org/abs/2508.07827) - paper
- [Evaluating LLM Agent Collusion in Double Auctions](https://arxiv.org/abs/2507.01413) - paper; sources: 2
- [Event Extraction in Large Language Model: A Holistic Survey of Method, Modality, and Future](https://arxiv.org/abs/2512.19537v1) - paper [survey]
- [FaMA: LLM-Empowered Agentic Assistant for Consumer-to-Consumer Marketplace](https://arxiv.org/abs/2509.03890) - paper; sources: 2
- [FinAgent: An Agentic AI Framework Integrating Personal Finance and Nutrition Planning](https://arxiv.org/abs/2512.20991v1) - paper
- [From LLMs to Agents: A Comparative Evaluation of LLMs and LLM-based Agents in Security Patch Detection](https://arxiv.org/abs/2511.08060v1) - paper
- [From Topology to Trajectory: LLM-Driven World Models For Supply Chain Resilience](https://arxiv.org/abs/2604.11041) - paper; sources: 2
- [FutureX-Pro: Extending Future Prediction to High-Value Vertical Domains](https://arxiv.org/abs/2601.12259v1) - paper
- [GLARE: Agentic Reasoning for Legal Judgment Prediction](https://arxiv.org/abs/2508.16383) - paper
- [Glia: A Human-Inspired AI for Automated Systems Design and Optimization](https://arxiv.org/abs/2510.27176v3) - paper
- [GovBench: Benchmarking LLM Agents for Real-World Data Governance Workflows](https://arxiv.org/abs/2512.04416v1) - paper [benchmark]; sources: 2
- [GRAPHICBENCH: A Planning Benchmark for Graphic Design with Language Agents](https://arxiv.org/abs/2504.11571) - paper
- [HabitatAgent: An End-to-End Multi-Agent System for Housing Consultation](https://arxiv.org/abs/2604.00556) - paper; sources: 2
- [Hacking CTFs with Plain Agents](https://arxiv.org/abs/2412.02776) - paper
- [HealthFlow: A Self-Evolving AI Agent with Meta Planning for Autonomous Healthcare Research](https://arxiv.org/abs/2508.02621) - paper; sources: 3
- [Hierarchical Long-Term Semantic Memory for LinkedIn’s Hiring Agent](https://arxiv.org/abs/2604.26197) - paper; sources: 3
- [Human-Agent Collaborative Paper-to-Page Crafting for Under $0.1](https://arxiv.org/abs/2510.19600) - paper
- [Improved LLM Agents for Financial Document Question Answering](https://www.arxiv.org/abs/2506.08726) - paper; sources: 2
- [Intelligent Design 4.0: Paradigm Evolution Toward the Agentic AI Era](https://arxiv.org/abs/2506.09755) - paper; sources: 4
- [Interactive Recommendation Agent with Active User Commands](https://arxiv.org/abs/2509.21317) - paper
- [Interview-Informed Generative Agents for Product Discovery: A Validation Study](https://arxiv.org/abs/2603.29890) - paper
- [Knowledge Augmented Complex Problem Solving with Large Language Models: A Survey](https://arxiv.org/abs/2505.03418) - paper [survey]
- [Large Language Model Powered Intelligent Urban Agents: Concepts, Capabilities, and Applications](https://arxiv.org/abs/2507.00914) - paper; sources: 2
- [LegalAgentBench: Evaluating LLM Agents in Legal Domain](https://arxiv.org/abs/2412.17259) - paper
- [LLM Agents for Education: Advances and Applications](https://arxiv.org/abs/2503.11733) - paper [survey]
- [LLM Agents in Law: Taxonomy, Applications, and Challenges](https://arxiv.org/abs/2601.06216v1) - paper [survey]
- [LLM-Agent Interactions on Markets with Information Asymmetries](https://arxiv.org/abs/2603.08853) - paper
- [LLM-as-a-Prophet: Understanding Predictive Intelligence with Prophet Arena](https://arxiv.org/abs/2510.17638v2) - paper; sources: 2
- [LLM-AutoDP: Automatic Data Processing via LLM Agents for Model Fine-tuning](https://arxiv.org/abs/2601.20375) - paper
- [LLM-Based Agents for Competitive Landscape Mapping in Drug Asset Due Diligence](https://arxiv.org/abs/2508.16571) - paper
- [LLMs4All: A Review on Large Language Models for Research and Applications in Academic Disciplines](https://arxiv.org/abs/2509.19580) - paper [survey]; sources: 2
- [LongWriter: Unleashing 10,000+ Word Generation from Long Context LLMs](https://arxiv.org/abs/2408.07055) - paper
- [MAP : Multi-user Personalization with Collaborative LLM-powered Agents](https://arxiv.org/abs/2503.12757) - paper
- [Mentigo: An Intelligent Agent for Mentoring Students in the Creative Problem Solving Process](https://arxiv.org/abs/2409.14228) - paper
- [MindFlow+: A Self-Evolving Agent for E-Commerce Customer Service](https://arxiv.org/abs/2507.18884) - paper; sources: 2
- [MK2 at PBIG Competition: A Prompt Generation Solution](https://arxiv.org/abs/2507.08335) - paper; sources: 2
- [MMedAgent: Learning to Use Medical Tools with Multi-modal Agent](https://arxiv.org/abs/2407.02483) - paper
- [NEWSAGENT: Benchmarking Multimodal Agents as Journalists with Real-World Newswriting Tasks](https://arxiv.org/abs/2509.00446) - paper
- [OMS: On-the-fly, Multi-Objective, Self-Reflective Ad Keyword Generation via LLM Agent](https://arxiv.org/abs/2507.02353) - paper
- [On the Suitability of LLM-Driven Agents for Dark Pattern Audits](https://arxiv.org/abs/2603.03881) - paper
- [OptimAI: Optimization from Natural Language Using LLM-Powered AI Agents](https://arxiv.org/abs/2504.16918) - paper
- [Oversight Structures for Agentic AI in Public-Sector Organizations](https://www.arxiv.org/abs/2506.04836) - paper; sources: 2
- [Perceive, Reflect, and Plan: Designing LLM Agent for Goal-Directed City Navigation without Instructions](https://arxiv.org/abs/2408.04168) - paper
- [Personal LLM Agents: Insights and Survey About the Capability, Efficiency, and Security](https://arxiv.org/abs/2401.05459) - paper [recommended survey]; sources: 2
- [PieArena: Frontier Language Agents Achieve MBA-Level Negotiation Performance and Reveal Novel Behavioral Differences](https://arxiv.org/abs/2602.05302) - paper [benchmark]
- [Pioneer Agent: Continual Improvement of Small Language Models in Production](https://arxiv.org/abs/2604.09791) - paper
- [Ready Jurist One: Benchmarking Language Agents for Legal Intelligence in Dynamic Environments](https://arxiv.org/abs/2507.04037) - paper [benchmark]; sources: 2
- [Redefining Elderly Care with Agentic AI: Challenges and Opportunities](https://arxiv.org/abs/2507.14912) - paper
- [Report-based Recommendations for Policy Making and Agency Operations: Dataset and LLM Evaluation](https://arxiv.org/abs/2603.20287) - paper
- [Revolutionizing Bridge Operation and Maintenance with LLM-based Agents: An Overview of Applications and Insights](https://arxiv.org/abs/2407.10064) - paper
- [ShoppingBench: A Real-World Intent-Grounded Shopping Benchmark for LLM-based Agents](https://www.arxiv.org/abs/2508.04266) - paper [benchmark]
- [ShopSimulator: Evaluating and Exploring RL-Driven LLM Agent for Shopping Assistants](https://arxiv.org/abs/2601.18225) - paper [benchmark]
- [SIMAGENTS: Bridging Literature and the Universe Via A Multi-Agent Large Language Model System](https://www.arxiv.org/abs/2507.08958) - paper
- [SoMe: A Realistic Benchmark for LLM-based Social Media Agents](https://arxiv.org/abs/2512.14720) - paper
- [SparkMe: Adaptive Semi-Structured Interviewing for Qualitative Insight Discovery](https://arxiv.org/abs/2602.21136) - paper
- [STRUCTSENSE: A Task-Agnostic Agentic Framework for Structured Information Extraction with Human-In-The-Loop Evaluation and Benchmarking](https://arxiv.org/abs/2507.03674) - paper
- [SV-LLM: An Agentic Approach for SoC Security Verification using Large Language Models](https://arxiv.org/abs/2506.20415) - paper; sources: 2
- [The Anatomy of a Personal Health Agent](https://www.arxiv.org/abs/2508.20148) - paper
- [The Collaboration Paradox: Why Generative AI Requires Both Strategic Intelligence and Operational Stability in Supply Chain Management](https://www.arxiv.org/abs/2508.13942) - paper
- [The Future is Agentic: Definitions, Perspectives, and Open Challenges of Multi-Agent Recommender Systems](https://arxiv.org/abs/2507.02097) - paper
- [The Latent Space: Foundation, Evolution, Mechanism, Ability, and Outlook](https://arxiv.org/abs/2604.02029) - paper [survey]
- [Toward Personalized LLM-Powered Agents: Foundations, Evaluation, and Future Directions](https://arxiv.org/abs/2602.22680) - paper [survey]
- [Toward Verifiable Misinformation Detection: A Multi-Tool LLM Agent Framework](https://www.arxiv.org/abs/2508.03092) - paper
- [Towards a rigorous evaluation of RAG systems: the challenge of due diligence](https://www.arxiv.org/abs/2507.21753) - paper
- [Towards Next-Generation Medical Agent: How o1 is Reshaping Decision-Making in Medical Scenarios](https://arxiv.org/abs/2411.14461) - paper
- [Towards Reliable Multi-Agent Systems for Marketing Applications via Reflection, Memory, and Planning](https://arxiv.org/abs/2508.11120) - paper
- [User Simulation in the Era of Generative AI: User Modeling, Synthetic Data Generation, and System Evaluation](https://arxiv.org/abs/2501.04410) - paper
- [UXAgent: A System for Simulating Usability Testing of Web Design with LLM Agents](https://arxiv.org/abs/2504.09407) - paper; sources: 2
- [VCBench: Benchmarking LLMs in Venture Capital](https://arxiv.org/abs/2509.14448) - paper [benchmark]
- [When Nobody Around Is Real: Exploring Public Opinions and User Experiences on the Multi-Agent AI Social Platform](https://arxiv.org/abs/2601.18275) - paper; sources: 2
- [WINELL: Wikipedia Never-Ending Updating with LLM Agents](https://arxiv.org/abs/2508.03728) - paper
- [YIELD: A Large-Scale Dataset and Evaluation Framework for Information Elicitation Agents](https://arxiv.org/abs/2604.10968) - paper [benchmark]

</details>

<details>
<summary><strong>Application: Api Agents</strong> - `application-papers/api-agents.md` - 33 links (33 papers, 0 resources)</summary>

- [A Large Language Model-based multi-agent manufacturing system for intelligent shopfloor](https://arxiv.org/abs/2405.16887) - paper; sources: 2
- [A Survey of AI for Materials Science: Foundation Models, LLM Agents, Datasets, and Tools](https://arxiv.org/abs/2506.20743) - paper [survey]; sources: 2
- [A Unified Industrial Large Knowledge Model Framework in Smart Manufacturing](https://arxiv.org/abs/2312.14428) - paper
- [AgenticControl: An Automated Control Design Framework Using Large Language Models](https://www.arxiv.org/abs/2506.19160) - paper; sources: 2
- [Agents4PLC: Automating Closed-loop PLC Code Generation and Verification in Industrial Control Systems using LLM-based Agents](https://arxiv.org/abs/2410.14209) - paper
- [AI Agents in Engineering Design: A Multi-Agent Framework for Aesthetic and Aerodynamic Car Design](https://www.arxiv.org/abs/2503.23315) - paper
- [Api-bank: A benchmark for tool-augmented llms](https://arxiv.org/abs/2304.08244) - paper; sources: 2
- [AutoFlow: Automated Workflow Generation for Large Language Model Agents](https://arxiv.org/abs/2407.12821) - paper; sources: 2
- [Automating the Enterprise with Foundation Models](https://arxiv.org/abs/2405.03710) - paper
- [Autonomous Control Leveraging LLMs: An Agentic Framework for Next-Generation Industrial Automation](https://arxiv.org/abs/2507.07115) - paper
- [Autonomous Industrial Control using an Agentic Framework with Large Language Models](https://arxiv.org/abs/2411.05904) - paper
- [Control Industrial Automation System with Large Language Models](https://arxiv.org/abs/2409.18009) - paper
- [ControlAgent: Automating Control System Design via Novel Integration of LLM Agents and Domain Expertise](https://arxiv.org/abs/2410.19811) - paper
- [From Idea to Co-Creation: A Planner–Actor–Critic Framework for Agent Augmented 3D Modeling](https://www.arxiv.org/abs/2601.05016) - paper
- [GDS Agent: A Graph Algorithmic Reasoning Agent](https://arxiv.org/abs/2508.20637) - paper
- [Gorilla: Large language model connected with massive apis](https://arxiv.org/abs/2305.15334) - paper; sources: 2
- [Intent-Driven Smart Manufacturing Integrating Knowledge Graphs and Large Language Models](https://arxiv.org/abs/2602.12419) - paper; sources: 2
- [LLM-Agents Driven Automated Simulation Testing and Analysis of small Uncrewed Aerial Systems](https://arxiv.org/abs/2501.11864) - paper
- [Managing Complex Failure Analysis Workflows with LLM-based Reasoning and Acting Agents](https://arxiv.org/abs/2506.15567) - paper; sources: 2
- [MetaOpenFOAM: an LLM-based multi-agent framework for CFD](https://arxiv.org/abs/2407.21320) - paper
- [MetaTool Benchmark for Large Language Models: Deciding Whether to Use Tools and Which to Use](https://arxiv.org/abs/2310.03128) - paper [benchmark]; sources: 2
- [Multi-Agent Geospatial Copilots for Remote Sensing Workflows](https://arxiv.org/abs/2501.16254) - paper; sources: 2
- [OdysseyBench: Evaluating LLM Agents on Long-Horizon Complex Office Application Workflows](https://arxiv.org/abs/2508.09124) - paper [benchmark]
- [PHMForge: A Scenario-Driven Agentic Benchmark for Industrial Asset Lifecycle Maintenance](https://arxiv.org/abs/2604.01532) - paper [benchmark]
- [Re4: Scientific Computing Agent with Rewriting, Resolution, Review and Revision](https://arxiv.org/abs/2508.20729) - paper
- [SceneCraft: An LLM Agent for Synthesizing 3D Scene as Blender Code](https://arxiv.org/abs/2403.01248) - paper
- [SceneGenAgent: Precise Industrial Scene Generation with Coding Agent](https://arxiv.org/abs/2410.21909) - paper
- [SOP-Bench: Complex Industrial SOPs for Evaluating LLM Agents](https://arxiv.org/abs/2506.08119) - paper [benchmark]; sources: 2
- [Taskmatrix.ai: Completing tasks by connecting foundation models with millions of apis](https://arxiv.org/abs/2303.16434) - paper; sources: 2
- [Text2BIM: Generating Building Models Using a Large Language Model-based Multi-Agent Framework](https://arxiv.org/abs/2408.08054) - paper
- [Tooling or Not Tooling? The Impact of Tools on Language Agents for Chemistry Problem Solving](https://arxiv.org/abs/2411.07228v1) - paper
- [Turn Every Application into an Agent: Towards Efficient Human-Agent-Computer Interaction with API-First LLM-Based Agents](https://arxiv.org/pdf/2409.17140) - paper; sources: 2
- [WorkflowLLM: Enhancing Workflow Orchestration Capability of Large Language Models](https://arxiv.org/abs/2411.05451) - paper [recommended]

</details>

<details>
<summary><strong>Application: Data Agents</strong> - `application-papers/data-agents.md` - 91 links (91 papers, 0 resources)</summary>

- [A Multimodal Automated Interpretability Agent](https://arxiv.org/abs/2404.14394) - paper
- [A Survey of Data Agents: Emerging Paradigm or Overstated Hype?](https://arxiv.org/abs/2510.23587) - paper [survey]; sources: 2
- [A Survey on Large Language Model-based Agents for Statistics and Data Science](https://arxiv.org/abs/2412.14222) - paper [survey]
- [AGENTADA: Skill-Adaptive Data Analytics for Tailored Insight Discovery](https://arxiv.org/abs/2504.07421) - paper; sources: 2
- [AgentDS Technical Report: Benchmarking the Future of Human-AI Collaboration in Domain-Specific Data Science](https://arxiv.org/abs/2603.19005) - paper [benchmark]
- [Agentic Feature Augmentation: Unifying Selection and Generation with Teaming, Planning, and Memories](https://www.arxiv.org/abs/2505.15076) - paper; sources: 2
- [Agentic Retrieval-Augmented Generation for Time Series Analysis](https://arxiv.org/abs/2408.14484) - paper
- [Agents of Discovery](https://arxiv.org/abs/2509.08535) - paper; sources: 2
- [AIDE: AI-Driven Exploration in the Space of Code](https://arxiv.org/abs/2502.13138) - paper
- [AIRA2: Overcoming Bottlenecks in AI Research Agents](https://arxiv.org/abs/2603.26499) - paper
- [AMAP Agentic Planning Technical Report](https://arxiv.org/abs/2512.24957v1) - paper
- [An Agentic Approach to Metadata Reasoning](https://arxiv.org/abs/2604.20144) - paper
- [An LLM Agent for Automatic Geospatial Data Analysis](https://arxiv.org/abs/2410.18792) - paper
- [AutoDCWorkflow: LLM-based Data Cleaning Workflow Auto-Generation and Benchmark](https://arxiv.org/abs/2412.06724) - paper
- [AutoKaggle: A Multi-Agent Framework for Autonomous Data Science Competitions](https://arxiv.org/abs/2410.20424) - paper
- [AUTOMIND: Adaptive Knowledgeable Agent for Automated Data Science](https://arxiv.org/abs/2506.10974) - paper; sources: 2
- [AutoML-Agent: A Multi-Agent LLM Framework for Full-Pipeline AutoML](https://arxiv.org/abs/2410.02958) - paper
- [AutoML-GPT: Automatic Machine Learning with GPT](https://arxiv.org/abs/2305.02499) - paper
- [Autonomous Data Agents: A New Opportunity for Smart Data](https://arxiv.org/abs/2509.18710) - paper
- [BLADE: Benchmarking Language Model Agents for Data-Driven Science](https://arxiv.org/abs/2408.09667) - paper [benchmark]
- [Can We Predict Before Executing Machine Learning Agents?](https://arxiv.org/abs/2601.05930v1) - paper; sources: 3
- [ChatGPT as your Personal Data Scientist](https://arxiv.org/abs/2305.13657) - paper
- [DA-Code: Agent Data Science Code Generation Benchmark for Large Language Models](https://arxiv.org/abs/2410.07331) - paper [benchmark]
- [DABstep: Data Agent Benchmark for Multi-step Reasoning](https://arxiv.org/abs/2506.23719) - paper [benchmark]; sources: 2
- [DAComp: Benchmarking Data Agents across the Full Data Intelligence Lifecycle](https://arxiv.org/abs/2512.04324) - paper [benchmark]
- [DAgent: A Relational Database-Driven Data Analysis Report Generation Agent](https://arxiv.org/abs/2503.13269) - paper
- [Data Agent: A Holistic Architecture for Orchestrating Data+AI Ecosystems](https://arxiv.org/abs/2507.01599) - paper; sources: 2
- [Data Analysis in the Era of Generative AI](https://arxiv.org/abs/2409.18475) - paper [recommended]
- [Data Interpreter: An LLM Agent for Data Science](https://arxiv.org/abs/2402.18679) - paper
- [Data-Copilot: Bridging Billions of Data and Humans with Autonomous Workflow](https://arxiv.org/abs/2306.07209) - paper
- [Data-to-Dashboard: Multi-Agent LLM Framework for Insightful Visualization in Enterprise Analytics](https://arxiv.org/abs/2505.23695) - paper; sources: 2
- [DataLab: A Unified Platform for LLM-Powered Business Intelligence](https://arxiv.org/abs/2412.02205) - paper
- [DatawiseAgent: A Notebook-Centric LLM Agent Framework for Automated Data Science](https://arxiv.org/abs/2503.07044) - paper
- [DeepAnalyze: Agentic Large Language Models for Autonomous Data Science](https://arxiv.org/abs/2510.16872) - paper
- [DeepPrep: An LLM-Powered Agentic System for Autonomous Data Preparation](https://arxiv.org/abs/2602.07371) - paper
- [Doc2Chart: Intent-Driven Zero-Shot Chart Generation from Documents](https://arxiv.org/abs/2507.14819) - paper
- [DS-Agent: Automated Data Science by Empowering Large Language Models with Case-Based Reasoning](https://arxiv.org/abs/2402.17453) - paper
- [DSAEval: Evaluating Data Science Agents on a Wide Range of Real-World Data Science Problems](https://arxiv.org/abs/2601.13591v1) - paper [benchmark]
- [DSBC : Data Science task Benchmarking with Context engineering](https://arxiv.org/abs/2507.23336) - paper [benchmark]
- [DSBench: How Far Are Data Science Agents to Becoming Data Science Experts?](https://arxiv.org/abs/2409.07703) - paper [benchmark]
- [Exploring Agentic Visual Analytics: A Co-Evolutionary Framework of Roles and Workflows](https://arxiv.org/abs/2604.15813) - paper
- [Exploring LLM Agents for Cleaning Tabular Machine Learning Datasets](https://arxiv.org/abs/2503.06664) - paper
- [FACTS: Table Summarization via Offline Template Generation with Agentic Workflows](https://www.arxiv.org/abs/2510.13920) - paper
- [Figures as Interfaces: Toward LLM-Native Artifacts for Scientific Discovery](https://arxiv.org/abs/2604.08491) - paper
- [From Data to Story: Towards Automatic Animated Data Video Creation with LLM-based Multi-Agent Systems](https://arxiv.org/abs/2408.03876) - paper
- [From Facts to Insights: A Study on the Generation and Evaluation of Analytical Reports for Deciphering Earnings Calls](https://arxiv.org/abs/2410.01039) - paper; sources: 2
- [I2I-STRADA -- Information to Insights via Structured Reasoning Agent for Data Analysis](https://arxiv.org/abs/2507.17874) - paper
- [InfiAgent-DABench: Evaluating Agents on Data Analysis Tasks](https://arxiv.org/abs/2401.05507) - paper [benchmark]
- [InsightBench: Evaluating Business Analytics Agents Through Multi-Step Insight Generation](https://arxiv.org/abs/2407.06423) - paper [benchmark]
- [InsightEval: An Expert-Curated Benchmark for Assessing Insight Discovery in LLM-Driven Data Agents](https://www.arxiv.org/abs/2511.22884) - paper [benchmark]; sources: 2
- [JARVIS: A Multi-Agent Code Assistant for High-Quality EDA Script Generation](https://www.arxiv.org/abs/2505.14978) - paper; sources: 2
- [Jupybara: Operationalizing a Design Space for Actionable Data Analysis and Storytelling with LLMs](https://arxiv.org/abs/2501.16661) - paper
- [LAMBDA: A Large Model Based Data Agent](https://arxiv.org/abs/2407.17535) - paper
- [Large Language Model-based Data Science Agent: A Survey](https://www.arxiv.org/abs/2508.02744) - paper [survey]; sources: 2
- [LLM/Agent-as-Data-Analyst: A Survey](https://arxiv.org/abs/2509.23988) - paper [survey]
- [MatPlotAgent: Method and Evaluation for LLM-Based Agentic Scientific Data Visualization](https://arxiv.org/abs/2402.11453) - paper
- [MDSF: Context-Aware Multi-Dimensional Data Storytelling Framework based on Large language Model](https://arxiv.org/abs/2501.01014) - paper
- [Measuring Data Science Automation: A Survey of Evaluation Tools for AI Assistants and Agents](https://arxiv.org/abs/2506.08800) - paper [survey]; sources: 2
- [METAL: A Multi-Agent Framework for Chart Generation with Test-Time Scaling](https://arxiv.org/abs/2502.17651) - paper
- [MIRAI: Evaluating LLM Agents for Event Forecasting](https://arxiv.org/abs/2407.01231) - paper
- [ML-Agent: Reinforcing LLM Agents for Autonomous Machine Learning Engineering](https://arxiv.org/abs/2505.23723) - paper; sources: 2
- [ML-Bench: Evaluating Large Language Models and Agents for Machine Learning Tasks on Repository-Level Code](https://arxiv.org/abs/2311.09835) - paper [benchmark]
- [MLAgentBench: Evaluating Language Agents on Machine Learning Experimentation](https://arxiv.org/abs/2310.03302) - paper [benchmark]
- [MLE-bench: Evaluating Machine Learning Agents on Machine Learning Engineering](https://arxiv.org/abs/2410.07095) - paper [benchmark]
- [MLE-Dojo: Interactive Environments for Empowering LLM Agents in Machine Learning Engineering](https://arxiv.org/abs/2505.07782) - paper; sources: 2
- [MLE-STAR: Machine Learning Engineering Agent via Search and Targeted Refinement](https://www.arxiv.org/abs/2506.15692) - paper; sources: 2
- [MLZero: A Multi-Agent System for End-to-end Machine Learning Automation](https://arxiv.org/abs/2505.13941) - paper; sources: 2
- [Multi-Agent Data Visualization and Narrative Generation](https://arxiv.org/abs/2509.00481) - paper
- [OpenWebVoyager: Building Multimodal Web Agents via Iterative Real-World Exploration, Feedback and Optimization](https://arxiv.org/abs/2410.17238) - paper; sources: 2
- [OR-LLM-Agent: Automating Modeling and Solving of Operations Research Optimization Problem with Reasoning Large Language Model](https://arxiv.org/abs/2503.10009) - paper
- [SASAV: Self-Directed Agent for Scientific Analysis and Visualization](https://arxiv.org/abs/2604.03406) - paper
- [Scaling Generalist Data-Analytic Agents](https://arxiv.org/abs/2509.25084) - paper
- [SchemaAgent: A Multi-Agents Framework for Generating Relational Database Schema](https://arxiv.org/abs/2503.23886) - paper
- [SheetAgent: Towards a Generalist Agent for Spreadsheet Reasoning and Manipulation via Large Language Models](https://arxiv.org/abs/2403.03636) - paper
- [SheetMind: An End-to-End LLM-Powered Multi-Agent Framework for Spreadsheet Automation](https://www.arxiv.org/abs/2506.12339) - paper; sources: 2
- [Spatial-Agent: Agentic Geo-spatial Reasoning with Scientific Core Concepts](https://arxiv.org/abs/2601.16965) - paper
- [Spider 2.0: Evaluating Language Models on Real-World Enterprise Text-to-SQL Workflows](https://arxiv.org/abs/2411.07763) - paper [benchmark]
- [Spider2-V: How Far Are Multimodal Agents From Automating Data Science and Engineering Workflows?](https://arxiv.org/abs/2407.10956) - paper [benchmark]
- [SQLAgent: Learning to Explore Before Generating as a Data Engineer](https://arxiv.org/abs/2602.01952) - paper
- [SWE-SQL: Illuminating LLM Pathways to Solve User SQL Issues in Real-World Applications](https://www.arxiv.org/abs/2506.18951) - paper; sources: 2
- [The AI Data Scientist](https://arxiv.org/abs/2508.18113) - paper; sources: 2
- [TingIS: Real-time Risk Event Discovery from Noisy Customer Incidents at Enterprise Scale](https://arxiv.org/abs/2604.21889) - paper; sources: 3
- [Toward Autonomous Long-Horizon Engineering for ML Research](https://arxiv.org/abs/2604.13018) - paper
- [Toward Real-World Table Agents: Capabilities, Workflows, and Design Principles for LLM-based Table Intelligence](https://arxiv.org/abs/2507.10281) - paper [survey]; sources: 2
- [Toward Ultra-Long-Horizon Agentic Science: Cognitive Accumulation for Machine Learning Engineering](https://arxiv.org/abs/2601.10402v1) - paper
- [Towards Adaptive ML Benchmarks: Web-Agent-Driven Construction, Domain Expansion, and Metric Optimization](https://arxiv.org/abs/2509.09321) - paper [benchmark]
- [Towards Agentic Schema Refinement](https://arxiv.org/abs/2412.07786) - paper
- [Towards Community-Driven Agents for Machine Learning Engineering](https://arxiv.org/abs/2506.20640) - paper; sources: 2
- [Towards Human-Guided, Data-Centric LLM Co-Pilots](https://arxiv.org/abs/2501.10321) - paper
- [Towards Intelligent Urban Park Development Monitoring: LLM Agents for Multi-Modal Information Fusion and Analysis](https://arxiv.org/abs/2601.20206) - paper
- [Using Generative Agents to Create Tip Sheets for Investigative Data Reporting](https://arxiv.org/abs/2409.07286) - paper; sources: 2

</details>

<details>
<summary><strong>Application: Deep Research Agents</strong> - `application-papers/deep-research-agents.md` - 101 links (101 papers, 0 resources)</summary>

- [A Benchmark for Deep Information Synthesis](https://arxiv.org/abs/2602.21143) - paper [benchmark]; sources: 2
- [A Collaborative Multi-Agent Approach to Retrieval-Augmented Generation Across Diverse Data](https://arxiv.org/abs/2412.05838) - paper
- [A Rigorous Benchmark with Multidimensional Evaluation for Deep Research Agents: From Answers to Reports](https://arxiv.org/abs/2510.02190) - paper [benchmark]
- [A Survey on Retrieval-Augmented Text Generation for Large Language Models](https://arxiv.org/abs/2404.10981) - paper [survey]
- [A-RAG: Scaling Agentic Retrieval-Augmented Generation via Hierarchical Retrieval Interfaces](https://arxiv.org/abs/2602.03442) - paper; sources: 2
- [Agentic Aggregation for Parallel Scaling of Long-Horizon Agentic Tasks](https://arxiv.org/abs/2604.11753) - paper
- [Agentic AutoSurvey: Let LLMs Survey LLMs](https://arxiv.org/abs/2509.18661) - paper; sources: 2
- [Agentic Information Retrieval](https://arxiv.org/abs/2410.09713) - paper [recommended]
- [Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG](https://arxiv.org/abs/2501.09136) - paper [survey]
- [AgentRE: An Agent-Based Framework for Navigating Complex Information Landscapes in Relation Extraction](https://arxiv.org/abs/2409.01854) - paper
- [Analysis of Plan-based Retrieval for Grounded Text Generation](https://arxiv.org/abs/2408.10490) - paper
- [Artificial Intelligence In Patent And Market Intelligence: A New Paradigm For Technology Scouting](https://arxiv.org/abs/2507.20322) - paper
- [Auto-RAG: Autonomous Retrieval-Augmented Generation for Large Language Models](https://arxiv.org/abs/2411.19443) - paper
- [Benchmarking Deep Search over Heterogeneous Enterprise Data](https://arxiv.org/abs/2506.23139) - paper [benchmark]
- [Beyond RAG for Agent Memory: Retrieval by Decoupling and Aggregation](https://arxiv.org/abs/2602.02007) - paper; sources: 3
- [Boosting the Potential of Large Language Models with an Intelligent Information Assistant](https://arxiv.org/abs/2411.06805) - paper
- [BRIGHT: A Realistic and Challenging Benchmark for Reasoning-Intensive Retrieval](https://arxiv.org/abs/2407.12883) - paper
- [Can Deep Research Agents Find and Organize? Evaluating the Synthesis Gap with Expert Taxonomies](https://arxiv.org/abs/2601.12369v1) - paper [benchmark]
- [ChatShop: Interactive Information Seeking with Language Agents](https://arxiv.org/abs/2404.09911) - paper
- [DataSTORM: Deep Research on Large-Scale Databases using Exploratory Data Analysis and Data Storytelling](https://arxiv.org/abs/2604.06474) - paper; sources: 2
- [Deep Research Agents: A Systematic Examination And Roadmap](https://arxiv.org/abs/2506.18096) - paper [survey]; sources: 2
- [Deep Research of Deep Research: From Transformer to Agent, From AI to AI for Science](https://arxiv.org/abs/2603.28361) - paper [survey]
- [Deep Research: A Survey of Autonomous Research Agents](https://arxiv.org/abs/2508.12752) - paper [survey]
- [Deep Researcher with Test-Time Diffusion](https://www.arxiv.org/abs/2507.16075) - paper; sources: 2
- [DEEPPLANNER: Scaling Planning Capability for Deep Research Agents via Advantage Shaping](https://arxiv.org/abs/2510.12979) - paper; sources: 2
- [DeepResearch Bench II: Diagnosing Deep Research Agents via Rubrics from Expert Report](https://arxiv.org/abs/2601.08536v1) - paper [benchmark]
- [DeepResearch Bench: A Comprehensive Benchmark for Deep Research Agents](https://arxiv.org/abs/2506.11763) - paper [benchmark]; sources: 2
- [DeepResearchEval: An Automated Framework for Deep Research Task Construction and Agentic Evaluation](https://arxiv.org/abs/2601.09688v1) - paper [benchmark]
- [DeepSieve: Information Sieving via LLM-as-a-Knowledge-Router](https://arxiv.org/abs/2507.22050) - paper
- [DeepSynth-Eval: Objectively Evaluating Information Consolidation in Deep Survey Writing](https://arxiv.org/abs/2601.03540) - paper
- [DeepTRACE: Auditing Deep Research AI Systems for Tracking Reliability Across Citations and Evidence](https://arxiv.org/abs/2509.04499) - paper
- [Do We Still Need GraphRAG? Benchmarking RAG and GraphRAG for Agentic Search Systems](https://arxiv.org/abs/2604.09666) - paper [benchmark]
- [DocDancer: Towards Agentic Document-Grounded Information Seeking](https://arxiv.org/abs/2601.05163) - paper
- [DR-Venus: Towards Frontier Edge-Scale Deep Research Agents with Only 10K Open Data](https://arxiv.org/abs/2604.19859) - paper
- [DRBench: A Realistic Benchmark for Enterprise Deep Research](https://arxiv.org/abs/2510.00172) - paper [benchmark]
- [DTCRS: Dynamic Tree Construction for Recursive Summarization](https://arxiv.org/abs/2604.07012) - paper
- [Evaluating the Search Agent in a Parallel World](https://arxiv.org/abs/2603.04751) - paper [benchmark]
- [Exploring LLM-based Agents for Root Cause Analysis](https://arxiv.org/abs/2403.04123) - paper
- [FlowSearch: Advancing Deep Research with Dynamic Structured Knowledge Flow](https://arxiv.org/abs/2510.08521) - paper
- [From Web Search towards Agentic Deep Research: Incentivizing Search with Reasoning Agents](https://www.arxiv.org/abs/2506.18959) - paper [survey]; sources: 2
- [Future of Information Retrieval Research in the Age of Generative AI](https://arxiv.org/abs/2412.02043) - paper
- [General Agentic Memory Via Deep Research](https://arxiv.org/abs/2511.18423v1) - paper; sources: 3
- [GISA: A Benchmark for General Information Seeking Assistant](https://arxiv.org/abs/2602.08543) - paper [benchmark]; sources: 2
- [InfoAgent: Advancing Autonomous Information-Seeking Agents](https://arxiv.org/abs/2509.25189) - paper
- [InfoMosaic-Bench: Evaluating Multi-Source Information Seeking in Tool-Augmented Agents](https://arxiv.org/abs/2510.02271) - paper [benchmark]
- [Interaction as Intelligence: Deep Research With Human-AI Partnership](https://arxiv.org/abs/2507.15759) - paper
- [Into the Unknown Unknowns: Engaged Human Learning Through Participation in Language Model Agent Conversations](https://arxiv.org/abs/2408.15232) - paper
- [KARL: Knowledge Agents via Reinforcement Learning](https://arxiv.org/abs/2603.05218) - paper
- [LawThinker: A Deep Research Legal Agent in Dynamic Environments](https://arxiv.org/abs/2602.12056) - paper; sources: 2
- [Learning to Retrieve from Agent Trajectories](https://arxiv.org/abs/2604.04949) - paper
- [Marco DeepResearch: Unlocking Efficient Deep Research Agents via Verification-Centric Design](https://arxiv.org/abs/2603.28376) - paper
- [MDocAgent: A Multi-Modal Multi-Agent Framework for Document Understanding](https://arxiv.org/abs/2503.13964) - paper
- [MedResearcher-R1: Expert-Level Medical Deep Researcher via A Knowledge-Informed Trajectory Synthesis Framework](https://arxiv.org/abs/2508.14880) - paper
- [Mind DeepResearch Technical Report](https://arxiv.org/abs/2604.14518) - paper
- [Mind2Report: A Cognitive Deep Research Agent for Expert-Level Commercial Report Synthesis](https://www.arxiv.org/abs/2601.04879) - paper
- [Mind2Web 2: Evaluating Agentic Search with Agent-as-a-Judge](https://arxiv.org/abs/2506.21506) - paper; sources: 2
- [MindSearch: Mimicking Human Minds Elicits Deep AI Searcher](https://arxiv.org/abs/2407.20183) - paper; sources: 2
- [MiroEval: Benchmarking Multimodal Deep Research Agents in Process and Outcome](https://arxiv.org/abs/2603.28407) - paper [benchmark]
- [MMSearch-R1: Incentivizing LMMs to Search](https://arxiv.org/abs/2506.20670) - paper; sources: 2
- [Model-Document Protocol for AI Search](https://www.arxiv.org/abs/2510.25160) - paper; sources: 3
- [Nissist: An Incident Mitigation Copilot based on Troubleshooting Guides](https://arxiv.org/abs/2402.17531) - paper
- [OmniThink: Expanding Knowledge Boundaries in Machine Writing through Thinking](https://arxiv.org/abs/2501.09751) - paper
- [Open Data Synthesis for Deep Research](https://arxiv.org/abs/2509.00375) - paper
- [Open Deep Search: Democratizing Search with Open-source Reasoning Agents](https://arxiv.org/abs/2503.20201) - paper
- [OpenResearcher: A Fully Open Pipeline for Long-Horizon Deep Research Trajectory Synthesis](https://arxiv.org/abs/2603.20278) - paper
- [OpenResearcher: Unleashing AI for Accelerated Scientific Research](https://arxiv.org/abs/2408.06941) - paper
- [PaSa: An LLM Agent for Comprehensive Academic Paper Search](https://arxiv.org/abs/2501.10120) - paper; sources: 2
- [Process vs. Outcome Reward: Which is Better for Agentic RAG Reinforcement Learning](https://arxiv.org/abs/2505.14069) - paper; sources: 2
- [ProductAgent: Benchmarking Conversational Product Search Agent with Asking Clarification Questions](https://arxiv.org/abs/2407.00942) - paper
- [RAD-Bench: Evaluating Large Language Models’ Capabilities in Retrieval Augmented Dialogues](https://arxiv.org/abs/2409.12558) - paper [benchmark]
- [RE-TRAC: REcursive TRAjectory Compression for Deep Search Agents](https://arxiv.org/abs/2602.02486) - paper; sources: 2
- [REAPER: Reasoning based Retrieval Planning for Complex RAG Systems](https://arxiv.org/abs/2407.18553) - paper
- [Reinforcement Learning Foundations for Deep Research Systems: A Survey](https://arxiv.org/abs/2509.06733) - paper [survey]; sources: 2
- [ReportBench: Evaluating Deep Research Agents via Academic Survey Tasks](https://www.arxiv.org/abs/2508.15804) - paper [benchmark]
- [RESEARCHRUBRICS: A Benchmark of Prompts and Rubrics For Evaluating Deep Research Agents](https://arxiv.org/abs/2511.07685v1) - paper [benchmark]
- [Retrieval Augmented Generation (RAG) and Beyond: A Comprehensive Survey on How to Make your LLMs use External Data More Wisely](https://arxiv.org/abs/2409.14924) - paper [survey]
- [Retrieval Augmented Generation and Understanding in Vision: A Survey and New Outlook](https://arxiv.org/abs/2503.18016) - paper [survey]; sources: 2
- [Retrieve, Summarize, Plan: Advancing Multi-hop Question Answering with an Iterative Approach](https://arxiv.org/abs/2407.13101) - paper
- [Search Self-play: Pushing the Frontier of Agent Capability without Supervision](https://arxiv.org/abs/2510.18821) - paper; sources: 2
- [Search-o1: Agentic Search-Enhanced Large Reasoning Models](https://arxiv.org/abs/2501.05366) - paper
- [Self-Manager: Parallel Agent Loop for Long-form Deep Research](https://arxiv.org/abs/2601.17879) - paper
- [SFR-DeepResearch: Towards Effective Reinforcement Learning for Autonomously Reasoning Single Agents](https://arxiv.org/abs/2509.06283) - paper
- [Sibyl: Simple yet Effective Agent Framework for Complex Real-world Reasoning](https://arxiv.org/abs/2407.10718) - paper
- [SmartSearch: Process Reward-Guided Query Refinement for Search Agents](https://www.arxiv.org/abs/2601.04888) - paper
- [SSRL: Self-Search Reinforcement Learning](https://arxiv.org/abs/2508.10874v1) - paper
- [Step-DeepResearch Technical Report](https://arxiv.org/abs/2512.20491v1) - paper
- [Strategic Navigation or Stochastic Search? How Agents and Humans Reason Over Document Collections](https://arxiv.org/abs/2603.12180) - paper
- [Taxonomy of the Retrieval System Framework: Pitfalls and Paradigms](https://arxiv.org/abs/2601.20131) - paper [survey]
- [Towards Agentic RAG with Deep Reasoning: A Survey of RAG-Reasoning Systems in LLMs](https://arxiv.org/abs/2506.10408v1) - paper [survey]
- [Towards AI Search Paradigm](https://arxiv.org/abs/2506.17188) - paper [survey]; sources: 2
- [Towards Knowledgeable Deep Research: Framework and Benchmark](https://arxiv.org/abs/2604.07720) - paper
- [Towards Personalized Deep Research: Benchmarks and Evaluations](https://arxiv.org/abs/2509.25106) - paper [benchmark]
- [Towards Robust Fact-Checking: A Multi-Agent System with Advanced Evidence Retrieval](https://www.arxiv.org/abs/2506.17878) - paper; sources: 2
- [TURA: Tool-Augmented Unified Retrieval Agent for AI Search](https://www.arxiv.org/abs/2508.04604) - paper
- [UIS-DIGGER: Towards Comprehensive Research Agent Systems for Real-World Unindexed Information Seeking](https://arxiv.org/abs/2603.08117) - paper
- [Understanding DeepResearch via Reports](https://arxiv.org/abs/2510.07861) - paper
- [Universal Deep Research: Bring Your Own Model and Strategy](https://arxiv.org/abs/2509.00244) - paper
- [When to Retrieve: Teaching LLMs to Utilize Information Retrieval Effectively](https://arxiv.org/abs/2404.19705) - paper [survey]
- [WideSearch: Benchmarking Agentic Broad Info-Seeking](https://arxiv.org/abs/2508.07999) - paper [benchmark]
- [WIDESEEK-R1: Exploring Width Scaling for Broad Information Seeking via Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2602.04634) - paper; sources: 2
- [Yunque DeepResearch: A Hierarchical, Modular, and Robust Framework for Agentic Deep Research](https://arxiv.org/abs/2601.19578) - paper

</details>

<details>
<summary><strong>Application: Digital Agents</strong> - `application-papers/digital-agents.md` - 117 links (117 papers, 0 resources)</summary>

- [A real-world webagent with planning, long context understanding, and program synthesis](https://arxiv.org/abs/2307.12856) - paper
- [A Survey on (M)LLM-Based GUI Agents](https://www.arxiv.org/abs/2504.13865) - paper [survey]
- [A3: Android Agent Arena for Mobile GUI Agents](https://arxiv.org/abs/2501.01149) - paper [benchmark]
- [Agent Q: Advanced Reasoning and Learning for Autonomous AI Agents](https://arxiv.org/abs/2408.07199) - paper
- [Agent S2: A Compositional Generalist-Specialist Framework for Computer Use Agents](https://arxiv.org/abs/2504.00906) - paper
- [Agent S: An Open Agentic Framework That Uses Computers Like a Human](https://arxiv.org/abs/2410.08164) - paper
- [Agent-E: From Autonomous Web Navigation to Foundational Design Principles in Agentic Systems](https://arxiv.org/abs/2407.13032) - paper
- [Agent-Initiated Interaction in Phone UI Automation](https://arxiv.org/abs/2503.19537) - paper
- [Agentic Web: Weaving the Next Web with AI Agents](https://arxiv.org/abs/2507.21206) - paper [recommended]
- [AGENTOCCAM: A Simple Yet Strong Baseline for LLM-Based Web Agents](https://arxiv.org/abs/2410.13825) - paper
- [AgentProg: Empowering Long-Horizon GUI Agents with Program-Guided Context Management](https://arxiv.org/abs/2512.10371v1) - paper
- [AgentSynth: Scalable Task Generation for Generalist Computer-Use Agents](https://www.arxiv.org/abs/2506.14205) - paper
- [AgentTrek: Agent Trajectory Synthesis via Guiding Replay with Web Tutorials](https://arxiv.org/abs/2412.09605) - paper
- [Aguvis: Unified Pure Vision Agents for Autonomous GUI Interaction](https://arxiv.org/abs/2412.04454) - paper
- [AI Agents for Computer Use: A Review of Instruction-based Computer Control, GUI Automation, and Operator Assistants](https://arxiv.org/abs/2501.16150) - paper [survey]
- [AppAgent: Multimodal Agents as Smartphone Users](https://arxiv.org/abs/2312.13771) - paper
- [AppWorld: A Controllable World of Apps and People for Benchmarking Interactive Coding Agents](https://arxiv.org/abs/2407.18901) - paper [benchmark]
- [Are Autonomous Web Agents Good Testers?](https://arxiv.org/abs/2504.01495) - paper
- [Are LLM Agents the New RPA? A Comparative Study with RPA Across Enterprise Workflows](https://arxiv.org/abs/2509.04198) - paper
- [ARPO: End-to-End Policy Optimization for GUI Agents with Experience Replay](https://arxiv.org/abs/2505.16282) - paper
- [AssistantBench: Can Web Agents Solve Realistic and Time-Consuming Tasks?](https://arxiv.org/abs/2407.15711) - paper [benchmark]
- [AutoDroid: LLM-powered Task Automation in Android](https://arxiv.org/abs/2308.15272) - paper
- [Autonomous Evaluation and Refinement of Digital Agents](https://arxiv.org/abs/2404.06474) - paper [benchmark]; sources: 2
- [Beyond Browsing: API-Based Web Agents](https://arxiv.org/abs/2410.16464) - paper
- [Beyond Syntax: Action Semantics Learning for App Agents](https://arxiv.org/abs/2506.17697) - paper
- [BrowseComp: A Simple Yet Challenging Benchmark for Browsing Agents](https://arxiv.org/abs/2504.12516) - paper [benchmark]; sources: 2
- [BrowserAgent: Building Web Agents with Human-Inspired Web Browsing Actions](https://arxiv.org/abs/2510.10666) - paper
- [Build the web for agents, not agents for the web](https://arxiv.org/abs/2506.10953) - paper
- [CAAP: Context-Aware Action Planning Prompting to Solve Computer Tasks with Front-End UI Only](https://arxiv.org/abs/2406.06947) - paper
- [Caesar: Deep Agentic Web Exploration for Creative Answer Synthesis](https://arxiv.org/abs/2604.20855) - paper; sources: 2
- [ClawMobile: Rethinking Smartphone-Native Agentic Systems](https://arxiv.org/abs/2602.22942) - paper; sources: 2
- [CoAct-1: Computer-using Agents with Coding as Actions](https://arxiv.org/abs/2508.03923) - paper
- [Cogagent: A visual language model for gui agents](https://arxiv.org/abs/2312.08914) - paper
- [ColorAgent: Building A Robust, Personalized, and Interactive OS Agent](https://arxiv.org/abs/2510.19386) - paper
- [Computer-Use Agents as Judges for Generative User Interface](https://arxiv.org/abs/2511.15567v1) - paper
- [CRAB: Cross-environment Agent Benchmark for Multimodal Language Model Agents](https://arxiv.org/abs/2407.01511) - paper [benchmark]
- [Cradle: Empowering Foundation Agents Towards General Computer Control](https://arxiv.org/abs/2403.03186) - paper
- [CRMArena: Understanding the Capacity of LLM Agents to Perform Professional CRM Tasks in Realistic Environments](https://arxiv.org/abs/2411.02305) - paper [benchmark]; sources: 2
- [Curiosity Driven Knowledge Retrieval for Mobile Agents](https://arxiv.org/abs/2601.19306) - paper; sources: 2
- [Dark Patterns Meet GUI Agents: LLM Agent Susceptibility to Manipulative Interfaces and the Role of Human Oversight](https://www.arxiv.org/abs/2509.10723) - paper
- [Data Agents: Levels, State of the Art, and Open Problems](https://arxiv.org/abs/2602.04261) - paper [survey]
- [Efficient Agent Training for Computer Use](https://arxiv.org/abs/2505.13909) - paper; sources: 2
- [Evaluating Long-Context Reasoning in LLM-Based WebAgents](https://arxiv.org/abs/2512.04307v1) - paper
- [Experience-Driven Exploration for Efficient API-Free AI Agents](https://arxiv.org/abs/2510.15259) - paper
- [ExpSeek: Self-Triggered Experience Seeking for Web Agents](https://arxiv.org/abs/2601.08605v1) - paper; sources: 2
- [Foundations and Recent Trends in Multimodal Mobile Agents: A Survey](https://arxiv.org/abs/2411.02006) - paper [recommended survey]
- [From User Interface to Agent Interface: Efficiency Optimization of UI Representations for LLM Agents](https://arxiv.org/abs/2512.13438v1) - paper
- [Generalist Virtual Agents: A Survey on Autonomous Agents Across Digital Platforms](https://arxiv.org/abs/2411.10943) - paper [survey]
- [GPA: Learning GUI Process Automation from Demonstrations](https://arxiv.org/abs/2604.01676) - paper
- [Gpt-4v (ision) is a Generalist Web Agent, If Grounded.](https://arxiv.org/abs/2401.01614) - paper
- [Gpt-4v in wonderland: Large multimodal models for zero-shot smartphone gui navigation](https://arxiv.org/abs/2311.07562) - paper
- [GUI Agents with Foundation Models: A Comprehensive Survey](https://arxiv.org/abs/2411.04890v1) - paper [survey]
- [GUI-Actor: Coordinate-Free Visual Grounding for GUI Agents](https://arxiv.org/abs/2506.03143) - paper
- [Guiding VLM Agents with Process Rewards at Inference Time for GUI Navigation](https://arxiv.org/abs/2504.16073) - paper
- [How2Everything: Mining the Web for How-To Procedures to Evaluate and Improve LLMs](https://arxiv.org/abs/2602.08808) - paper [benchmark]; sources: 2
- [InfiGUIAgent: A Multimodal Generalist GUI Agent with Native Reasoning and Reflection](https://arxiv.org/abs/2501.04575) - paper
- [Internet of Agents: Weaving a Web of Heterogeneous Agents for Collaborative Intelligence](https://arxiv.org/abs/2407.07061) - paper
- [Just Do It!? Computer-Use Agents Exhibit Blind Goal-Directedness](https://arxiv.org/abs/2510.01670) - paper
- [Large Language Model-Brained GUI Agents: A Survey](https://arxiv.org/abs/2411.18279) - paper [recommended survey]
- [Large Language Models Can Self-Improve At Web Agent Tasks](https://arxiv.org/abs/2405.20309) - paper
- [Latent State Estimation Helps UI Agents to Reason](https://arxiv.org/abs/2405.11120) - paper
- [LLM-Powered GUI Agents in Phone Automation: Surveying Progress and Prospects](https://arxiv.org/abs/2504.19838) - paper [survey]
- [MGA: Memory-Driven GUI Agent for Observation-Centric Interaction](https://arxiv.org/abs/2510.24168) - paper; sources: 2
- [Mind2Web: Towards a Generalist Agent for the Web](https://arxiv.org/abs/2306.06070) - paper
- [MMInA: Benchmarking Multihop Multimodal Internet Agents](https://arxiv.org/abs/2404.09992) - paper [benchmark]
- [Mobile-Agent-E: Self-Evolving Mobile Assistant for Complex Tasks](https://arxiv.org/abs/2501.11733) - paper; sources: 2
- [Mobile-Agent: Autonomous Multi-Modal Mobile Device Agent with Visual Perception](https://arxiv.org/abs/2401.16158) - paper
- [Navigating the Digital World as Humans Do: Universal Visual Grounding for GUI Agents](https://arxiv.org/abs/2410.05243) - paper
- [OfficeBench: Benchmarking Language Agents across Multiple Applications for Office Automation](https://arxiv.org/abs/2407.19056) - paper [benchmark]
- [OmegaUse: Building a General-Purpose GUI Agent for Autonomous Task Execution](https://arxiv.org/abs/2601.20380v1) - paper
- [OmniParser for Pure Vision Based GUI Agent](https://arxiv.org/abs/2408.00203) - paper
- [On the Reliability of Computer Use Agents](https://arxiv.org/abs/2604.17849) - paper
- [OPENCUA: Open Foundations for Computer-Use Agents](https://arxiv.org/abs/2508.09123) - paper
- [OS Agents: A Survey on MLLM-based Agents for General Computing Devices Use](https://arxiv.org/abs/2508.04482) - paper [survey]
- [OS-ATLAS: A Foundation Action Model for Generalist GUI Agents](https://arxiv.org/abs/2410.23218) - paper
- [Os-copilot: Towards Generalist Computer Agents with Self-Improvement.](https://arxiv.org/abs/2402.07456) - paper
- [OS-Genesis: Automating GUI Agent Trajectory Construction via Reverse Task Synthesis](https://arxiv.org/abs/2412.19723) - paper
- [OS-Marathon: Benchmarking Computer-Use Agents on Long-Horizon Repetitive Tasks](https://arxiv.org/abs/2601.20650v1) - paper [benchmark]
- [OSCAR: Operating System Control via State-Aware Reasoning and Re-Planning](https://arxiv.org/abs/2410.18963) - paper
- [OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer](https://arxiv.org/abs/2404.07972) - paper [recommended benchmark]
- [PAFFA: Premeditated Actions For Fast Agents](https://arxiv.org/abs/2412.07958) - paper
- [Phi-Ground Tech Report: Advancing Perception in GUI Grounding](https://arxiv.org/abs/2507.23779) - paper
- [ProAgent: From Robotic Process Automation to Agentic Process Automation](https://arxiv.org/abs/2311.10751) - paper
- [REAL: Benchmarking Autonomous Agents on Deterministic Simulations of Real Websites](https://arxiv.org/abs/2504.11543) - paper
- [Recon-Act: A Self-Evolving Multi-Agent Browser-Use System via Web Reconnaissance, Tool Generation, and Task Execution](https://arxiv.org/abs/2509.21072) - paper; sources: 3
- [ReInAgent: A Context-Aware GUI Agent Enabling Human-in-the-Loop Mobile Task Navigation](https://arxiv.org/abs/2510.07988) - paper
- [SEAgent: Self-Evolving Computer Use Agent with Autonomous Learning from Experience](https://www.arxiv.org/abs/2508.04700) - paper; sources: 2
- [SeeClick: Harnessing GUI Grounding for Advanced Visual GUI Agents](https://arxiv.org/abs/2401.10935) - paper
- [ShowUI: One Vision-Language-Action Model for GUI Visual Agent](https://arxiv.org/abs/2411.17465) - paper
- [SPA-Bench: A Comprehensive Benchmark for SmartPhone Agent Evaluation](https://arxiv.org/abs/2410.15164) - paper [benchmark]
- [Step-GUI Technical Report](https://arxiv.org/abs/2512.15431v1) - paper
- [The Art of Building Verifiers for Computer Use Agents](https://arxiv.org/abs/2604.06240) - paper; sources: 2
- [The BrowserGym Ecosystem for Web Agent Research](https://arxiv.org/abs/2412.05467) - paper
- [The Dawn of GUI Agent: A Preliminary Case Study with Claude 3.5 Computer Use](https://arxiv.org/abs/2411.10323) - paper
- [The Unreasonable Effectiveness of Scaling Agents for Computer Use](https://arxiv.org/abs/2510.02250) - paper
- [Towards Trustworthy GUI Agents: A Survey](https://arxiv.org/abs/2503.23434) - paper [survey]
- [Tree Search for Language Model Agents](https://arxiv.org/abs/2407.01476) - paper [recommended]
- [UFO2: The Desktop AgentOS](https://arxiv.org/abs/2504.14603) - paper; sources: 2
- [UFO3: Weaving the Digital Agent Galaxy](https://arxiv.org/abs/2511.11332v1) - paper
- [Ufo: A UI-Focused Agent for Windows OS Interaction.](https://arxiv.org/abs/2402.07939) - paper
- [UI-TARS: Pioneering Automated GUI Interaction with Native Agents](https://arxiv.org/abs/2501.12326) - paper
- [UltraCUA: A Foundation Model for Computer Use Agents with Hybrid Action](https://arxiv.org/abs/2510.17790) - paper
- [Unveiling Disparities in Web Task Handling Between Human and Web Agent](https://arxiv.org/abs/2405.04497) - paper
- [VisualWebArena: Evaluating Multimodal Agents on Realistic Visual Web Tasks](https://arxiv.org/abs/2401.13649) - paper [benchmark]
- [WALT: Web Agents that Learn Tools](https://arxiv.org/abs/2510.01524) - paper
- [Web-CogReasoner: Towards Knowledge-Induced Cognitive Reasoning for Web Agents](https://www.arxiv.org/abs/2508.01858) - paper
- [WEB-SHEPHERD:Advancing PRMs for Reinforcing Web Agents](https://arxiv.org/abs/2505.15277) - paper
- [WebArena: A Realistic Web Environment for Building Autonomous Agents](https://arxiv.org/abs/2307.13854) - paper [benchmark]
- [WebExplorer: Explore and Evolve for Training Long-Horizon Web Agents](https://arxiv.org/abs/2509.06501) - paper; sources: 2
- [WebLINX: Real-World Website Navigation with Multi-Turn Dialogue](https://arxiv.org/abs/2402.05930) - paper [benchmark]
- [WebSailor: Navigating Super-human Reasoning for Web Agent](https://arxiv.org/abs/2507.02592) - paper
- [WebShop: Towards Scalable Real-World Web Interaction with Grounded Language Agents](https://arxiv.org/abs/2207.01206) - paper [benchmark]
- [When Users Change Their Mind: Evaluating Interruptible Agents in Long-Horizon Web Navigation](https://arxiv.org/abs/2604.00892) - paper
- [Windows Agent Arena: Evaluating Multi-Modal OS Agents at Scale](https://arxiv.org/abs/2409.08264) - paper [benchmark]
- [WorkArena++: Towards Compositional Planning and Reasoning-based Common Knowledge Work Tasks](https://arxiv.org/abs/2407.05291) - paper [benchmark]
- [WorkArena: How Capable Are Web Agents at Solving Common Knowledge Work Tasks?](https://arxiv.org/abs/2403.07718) - paper [benchmark]
- [You Don’t Know Until You Click: Automated GUI Testing for Production-Ready Software Evaluation](https://arxiv.org/abs/2508.14104) - paper [benchmark]

</details>

<details>
<summary><strong>Application: Embodied Agents</strong> - `application-papers/embodied-agents.md` - 58 links (56 papers, 2 resources)</summary>

- [10 Open Challenges Steering the Future of Vision-Language-Action Models](https://arxiv.org/abs/2511.05936v1) - paper [survey]
- [Vision-Language-Action Models for Robotics: A Review Towards Real-World Applications](https://vla-survey.github.io/data/paper.pdf) - resource [survey]
- [A call for embodied AI](https://arxiv.org/abs/2402.03824) - paper [survey]
- [A Survey on Game Playing Agents and Large Models: Methods, Applications, and Challenges](https://arxiv.org/abs/2403.10249) - paper [survey]
- [A Survey on Large Language Model-Based Game Agents](https://arxiv.org/abs/2404.02039) - paper [survey]
- [A Survey on Vision-Language-Action Models for Embodied AI](https://arxiv.org/abs/2405.14093) - paper [survey]
- [Agent AI: Surveying the Horizons of Multimodal Interaction](https://arxiv.org/abs/2401.03568) - paper [survey]
- [Agent-SafetyBench: Evaluating the Safety of LLM Agents](https://arxiv.org/abs/2412.14470) - paper [benchmark]; sources: 2
- [ALFWorld: Aligning Text and Embodied Environments for Interactive Learning](https://arxiv.org/abs/2010.03768) - paper [benchmark]
- [An Embodied Generalist Agent in 3D World](https://arxiv.org/abs/2311.12871) - paper
- [An Interactive Agent Foundation Model](https://arxiv.org/abs/2402.05929) - paper [survey]
- [BALROG: Benchmarking Agentic LLM and VLM Reasoning On Games](https://arxiv.org/abs/2411.13543) - paper [benchmark]
- [Building Cooperative Embodied Agents Modularly with Large Language Models](https://arxiv.org/abs/2307.02485) - paper
- [CaPo: Cooperative Plan Optimization for Efficient Embodied Multi-Agent Cooperation](https://arxiv.org/abs/2411.04679v1) - paper; sources: 2
- [Describe, Explain, Plan and Select: Interactive Planning with LLMs Enables Open-World Multi-Task Agents](https://arxiv.org/abs/2302.01560) - paper
- [EAIRiskBench: Towards Evaluating Physical Risk Awareness for Task Planning of Foundation Model-based Embodied AI Agents](https://arxiv.org/abs/2408.04449) - paper [benchmark]; sources: 2
- [EgoPlan-Bench: Benchmarking Multimodal Large Language Models for Human-Level Planning](https://arxiv.org/abs/2312.06722) - paper [benchmark]
- [Ella: Embodied Social Agents with Lifelong Memory](https://arxiv.org/abs/2506.24019) - paper; sources: 3
- [EmBARDiment: an Embodied AI Agent for Productivity in XR](https://arxiv.org/abs/2408.08158) - paper
- [Embodied AI: From LLMs to World Models](https://arxiv.org/abs/2509.20021) - paper
- [EmbodiedEval: Evaluate Multimodal LLMs as Embodied Agents](https://arxiv.org/abs/2501.11858) - paper [benchmark]
- [EnvGen: Generating and Adapting Environments via LLMs for Training Embodied Agents](https://arxiv.org/abs/2403.12014) - paper
- [F1: A Vision-Language-Action Model Bridging Understanding and Generation to Actions](https://arxiv.org/abs/2509.06951) - paper
- [From Multimodal LLMs to Generalist Embodied Agents: Methods and Lessons](https://arxiv.org/abs/2412.08442) - paper
- [Ghost in the Minecraft: Generally Capable Agents for Open-World Environments via Large Language Models with Text-based Knowledge and Memory](https://arxiv.org/abs/2305.17144) - paper
- [GRUtopia: Dream General Robots in a City at Scale](https://arxiv.org/abs/2407.10943) - paper
- [Hierarchical Auto-Organizing System for Open-Ended Multi-Agent Navigation](https://arxiv.org/abs/2403.08282) - paper
- [Improving Vision-Language-Action Model with Online Reinforcement Learning](https://www.arxiv.org/abs/2501.16664) - paper; sources: 2
- [JARVIS-1: Open-World Multi-task Agents with Memory-Augmented Multimodal Language Models](https://arxiv.org/abs/2311.05997) - paper
- [Large Language Models as Minecraft Agents](https://arxiv.org/abs/2402.08392) - paper
- [Magma: A Foundation Model for Multimodal AI Agents](https://microsoft.github.io/Magma/) - resource
- [Magma: A Foundation Model for Multimodal AI Agents](https://www.arxiv.org/abs/2502.13130) - paper
- [Mars: Situated Inductive Reasoning in an Open-World Environment](https://arxiv.org/abs/2410.08126) - paper
- [Measuring General Intelligence with Generated Games](https://arxiv.org/abs/2505.07215) - paper
- [MindForge: Empowering Embodied Agents with Theory of Mind for Lifelong Collaborative Learning](https://arxiv.org/abs/2411.12977) - paper
- [Minedojo: Building open-ended embodied agents with internet-scale knowledge](https://arxiv.org/abs/2206.08853) - paper
- [MLLM as Retriever: Interactively Learning Multimodal Retrieval for Embodied Agents](https://arxiv.org/abs/2410.03450) - paper
- [MolmoAct: Action Reasoning Models that can Reason in Space](https://arxiv.org/abs/2508.07917) - paper
- [Mp5: A multi-modal open-ended embodied system in minecraft via active perception](https://arxiv.org/abs/2312.07472) - paper
- [Mr.Steve: Instruction-Following Agents in Minecraft with What-Where-When Memory](https://arxiv.org/abs/2411.06736) - paper; sources: 2
- [Multi-agent Embodied AI: Advances and Future Directions](https://arxiv.org/abs/2505.05108v1) - paper [survey]; sources: 2
- [Navigation World Models](https://arxiv.org/abs/2412.03572) - paper
- [ODYSSEY: Empowering Agents with Open-World Skills](https://arxiv.org/abs/2407.15325) - paper
- [Optimus-1: Hybrid Multimodal Memory Empowered Agents Excel in Long-Horizon Tasks](https://arxiv.org/abs/2408.03615) - paper
- [PARTNR: A Benchmark for Planning and Reasoning in Embodied Multi-agent Tasks](https://arxiv.org/abs/2411.00081) - paper [benchmark]
- [Pokemon Red via Reinforcement Learning](https://arxiv.org/abs/2502.19920) - paper
- [S-Agents: Self-Organizing Agents in Open-Ended Environments](https://arxiv.org/abs/2402.04578) - paper
- [Scaling Instructable Agents Across Many Simulated Worlds](https://arxiv.org/abs/2404.10179) - paper
- [Seeing, Listening, Remembering, and Reasoning: A Multimodal Agent with Long-Term Memory](https://www.arxiv.org/abs/2508.09736) - paper; sources: 3
- [Self-Improving Embodied Foundation Models](https://arxiv.org/abs/2509.15155) - paper; sources: 3
- [Sotopia-RL: Reward Design for Social Intelligence](https://www.arxiv.org/abs/2508.03905) - paper
- [STEVE-1: A Generative Model for Text-to-Behavior in Minecraft](https://arxiv.org/abs/2306.00937) - paper
- [Steve-Eye: Equipping LLM-based Embodied Agents with Visual Perception in Open Worlds](https://arxiv.org/abs/2310.13255) - paper
- [TACOS: Task Agnostic COordinator of a multi-drone System](https://arxiv.org/abs/2510.01869) - paper; sources: 2
- [The Safety Challenge of World Models for Embodied AI Agents: A Review](https://arxiv.org/abs/2510.05865) - paper [survey]; sources: 2
- [Toward Versatile Embodied Agents](https://arxiv.org/abs/2508.07033) - paper
- [Vision-and-Language Navigation Today and Tomorrow: A Survey in the Era of Foundation Models](https://arxiv.org/abs/2407.07035) - paper [recommended survey]
- [Voyager: An open-ended embodied agent with large language models](https://arxiv.org/abs/2305.16291) - paper

</details>

<details>
<summary><strong>Application: Enterprise Agents</strong> - `application-papers/enterprise-agents.md` - 20 links (20 papers, 0 resources)</summary>

- [Advances in Agentic AI: Back to the Future](https://arxiv.org/abs/2512.24856) - paper
- [AGENCYBENCH: Benchmarking the Frontiers of Autonomous Agents in 1M-Token Real-World Contexts](https://arxiv.org/abs/2601.11044v2) - paper [benchmark]; sources: 2
- [Agent Benchmarks Fail Public Sector Requirements](https://arxiv.org/abs/2601.20617v1) - paper [benchmark]
- [Agentic Business Process Management Systems](https://arxiv.org/abs/2601.18833) - paper
- [AI Agents-as-Judge: Automated Assessment of Accuracy, Consistency, Completeness and Clarity for Enterprise Documents](https://arxiv.org/abs/2506.22485) - paper; sources: 2
- [AssetOpsBench: Benchmarking AI Agents for Task Automation in Industrial Asset Operations and Maintenance](https://arxiv.org/abs/2506.03828) - paper [benchmark]; sources: 2
- [Can LLMs Help You at Work? A Sandbox for Evaluating LLM Agents in Enterprise Environments](https://arxiv.org/abs/2510.27287v1) - paper
- [Chatting with your ERP: A Recipe](https://arxiv.org/abs/2507.23429) - paper
- [CI-Work: Benchmarking Contextual Integrity in Enterprise LLM Agents](https://arxiv.org/abs/2604.21308) - paper [benchmark]
- [CLAWSBENCH: Evaluating Capability and Safety of LLM Productivity Agents in Simulated Workspaces](https://arxiv.org/abs/2604.05172) - paper [benchmark]; sources: 2
- [Compliance Brain Assistant: Conversational Agentic AI for Assisting Compliance Tasks in Enterprise Environments](https://arxiv.org/abs/2507.17289) - paper; sources: 2
- [CRMWeaver: Building Powerful Business Agent via Agentic RL and Shared Memories](https://www.arxiv.org/abs/2510.25333) - paper
- [DeepRule: An Integrated Framework for Automated Business Rule Generation via Deep Predictive Modeling and Hybrid Search Optimization](https://arxiv.org/abs/2512.03607v1) - paper
- [Empowering Real-World: A Survey on the Technology, Practice, and Evaluation of LLM-driven Industry Agents](https://arxiv.org/abs/2510.17491) - paper [survey]; sources: 2
- [HR-Agent: A Task-Oriented Dialogue (TOD) LLM Agent Tailored for HR Applications](https://arxiv.org/abs/2410.11239) - paper
- [KWBench: Measuring Unprompted Problem Recognition in Knowledge Work](https://arxiv.org/abs/2604.15760) - paper [benchmark]
- [Routine: A Structural Planning Framework for LLM Agent System in Enterprise](https://arxiv.org/abs/2507.14447) - paper; sources: 2
- [SCUBA: Salesforce Computer Use Benchmark](https://arxiv.org/abs/2509.26506) - paper [benchmark]
- [Stateless Decision Memory for Enterprise AI Agents](https://arxiv.org/abs/2604.20158) - paper; sources: 3
- [Tutor CoPilot: A Human-AI Approach for Scaling Real-Time Expertise](https://arxiv.org/abs/2410.03017) - paper

</details>

<details>
<summary><strong>Application: Finance Agents</strong> - `application-papers/finance-agents.md` - 35 links (35 papers, 0 resources)</summary>

- [A Multimodal Foundation Agent for Financial Trading: Tool-Augmented, Diversified, and Generalist](https://arxiv.org/abs/2402.18485) - paper
- [Advancing ESG Intelligence: An Expert-level Agent and Comprehensive Benchmark for Sustainable Finance](https://arxiv.org/abs/2601.08676v2) - paper
- [AgentSCOPE: Evaluating Contextual Privacy Across Agentic Workflows](https://arxiv.org/abs/2603.04902) - paper [benchmark]
- [An Agentic LLM Framework for Adverse Media Screening in AML Compliance](https://arxiv.org/abs/2602.23373) - paper
- [Automated Analysis of Sustainability Reports: Using Large Language Models for the Extraction and Prediction of EU Taxonomy-Compliant KPIs](https://arxiv.org/abs/2512.24289v1) - paper
- [BankerToolBench: Evaluating AI Agents in End-to-End Investment Banking Workflows](https://arxiv.org/abs/2604.11304) - paper [benchmark]
- [Benchmarking Multi-Agent LLM Architectures for Financial Document Processing: A Comparative Study of Orchestration Patterns, Cost-Accuracy Tradeoffs and Production Scaling Strategies](https://arxiv.org/abs/2603.22651) - paper [benchmark]
- [Beyond Refusal: Probing the Limits of Agentic Self-Correction for Semantic Sensitive Information](https://arxiv.org/abs/2602.21496) - paper [survey]
- [Can LLM Agents Be CFOs? A Benchmark for Resource Allocation in Dynamic Enterprise Environments](https://arxiv.org/abs/2603.23638) - paper [benchmark]
- [Evaluating Financial Intelligence in Large Language Models: Benchmarking SuperInvesting AI with LLM Engines](https://arxiv.org/abs/2603.08704) - paper
- [Evaluation and Benchmarking Suite for Financial Large Language Models and Agents](https://arxiv.org/abs/2602.19073) - paper [benchmark]
- [Finance Agent Benchmark: Benchmarking LLMs on Real-world Financial Research Tasks](https://arxiv.org/abs/2508.00828) - paper [benchmark]
- [Finch: Benchmarking Finance & Accounting across Spreadsheet-Centric Enterprise Workflows](https://arxiv.org/abs/2512.13168v1) - paper [benchmark]
- [FinDebate: Multi-Agent Collaborative Intelligence for Financial Analysis](https://arxiv.org/abs/2509.17395) - paper
- [FINDEEPFORECAST: A Live Multi-Agent System for Benchmarking Deep Research Agents in Financial Forecasting](https://www.arxiv.org/abs/2601.05039) - paper
- [FinDeepResearch: Evaluating Deep Research Agents in Rigorous Financial Analysis](https://www.arxiv.org/abs/2510.13936) - paper
- [FinDKG: Dynamic Knowledge Graphs with Large Language Models for Detecting Global Trends in Financial Markets](https://arxiv.org/abs/2407.10909) - paper
- [FinKario: Event-Enhanced Automated Construction of Financial Knowledge Graph](https://arxiv.org/abs/2508.00961) - paper
- [FinReflectKG: Agentic Construction and Evaluation of Financial Knowledge Graphs](https://arxiv.org/abs/2508.17906) - paper
- [FinReporting: An Agentic Workflow for Localized Reporting of Cross-Jurisdiction Financial Disclosures](https://arxiv.org/abs/2604.05966) - paper
- [FinRipple: Aligning Large Language Models with Financial Market for Event Ripple Effect Awareness](https://arxiv.org/abs/2505.23826) - paper
- [FinToolBench: Evaluating LLM Agents for Real-World Financial Tool Use](https://arxiv.org/abs/2603.08262) - paper
- [FinVault: Benchmarking Financial Agent Safety in Execution-Grounded Environments](https://arxiv.org/abs/2601.07853v1) - paper [benchmark]
- [From Comprehension to Reasoning: A Hierarchical Benchmark for Automated Financial Research Reporting](https://arxiv.org/abs/2603.19254) - paper [benchmark]
- [Generative AI for Analysts](https://arxiv.org/abs/2512.19705v1) - paper
- [GuruAgents: Emulating Wise Investors with Prompt-Guided LLM Agents](https://arxiv.org/abs/2510.01664) - paper
- [Learning to Aggregate Zero-Shot LLM Agents for Corporate Disclosure Classification](https://arxiv.org/abs/2603.20965) - paper
- [LLM-based Triplet Extraction from Financial Reports](https://arxiv.org/abs/2602.11886) - paper
- [Modeling and Detecting Company Risks from News](https://arxiv.org/abs/2508.10927v1) - paper
- [OntoMetric: An Ontology-Driven LLM-Assisted Framework for Automated ESG Metric Knowledge Graph Generation](https://arxiv.org/abs/2512.01289) - paper
- [StockMem: An Event-Reflection Memory Framework for Stock Forecasting](https://arxiv.org/abs/2512.02720) - paper
- [Taxonomy-Aligned Risk Extraction from 10-K Filings with Autonomous Improvement Using LLMs](https://arxiv.org/abs/2601.15247v1) - paper
- [Towards Robust Real-World Spreadsheet Understanding with Multi-Agent Multi-Format Reasoning](https://arxiv.org/abs/2604.12282) - paper
- [When AI Agents Collude Online: Financial Fraud Risks by Collaborative LLM Agents on Social Platforms](https://arxiv.org/abs/2511.06448v1) - paper
- [YC-Bench: Benchmarking AI Agents for Long-Term Planning and Consistent Execution](https://arxiv.org/abs/2604.01212) - paper [benchmark]

</details>

<details>
<summary><strong>Application: Multi Agent</strong> - `application-papers/multi-agent.md` - 126 links (126 papers, 0 resources)</summary>

- [360°REA: Towards A Reusable Experience Accumulation with 360° Assessment for Multi-Agent System](https://arxiv.org/abs/2404.05569) - paper
- [A Comprehensive Survey on Multi-Agent Cooperative Decision-Making: Scenarios, Approaches, Challenges and Perspectives](https://arxiv.org/abs/2503.13415) - paper [survey]
- [A survey of multi-agent geosimulation methodologies: from ABM to LLM](https://arxiv.org/abs/2507.23694) - paper [survey]
- [A Survey on Large Language Model-Based Social Agents in Game-Theoretic Scenarios](https://arxiv.org/abs/2412.03920) - paper [survey]
- [A Survey on Multi-Generative Agent System: Recent Advances and New Frontiers](https://arxiv.org/abs/2412.17481) - paper [survey]
- [Adaptive Human-Agent Teaming: A Review of Empirical Studies from the Process Dynamics Perspective](https://arxiv.org/abs/2504.10918) - paper [survey]; sources: 2
- [Agent Hospital: A Simulacrum of Hospital with Evolvable Medical Agents](https://arxiv.org/abs/2405.02957) - paper
- [Agent-to-Agent Theory of Mind: Testing Interlocutor Awareness among Large Language Models](https://arxiv.org/abs/2506.22957) - paper; sources: 2
- [AgentClinic: A multimodal agent benchmark to evaluate AI in simulated clinical environments](https://arxiv.org/abs/2405.07960) - paper; sources: 2
- [AgentCoord: Visually Exploring Coordination Strategy for LLM-based Multi-Agent Collaboration](https://arxiv.org/abs/2404.11943) - paper
- [AGENTSNET: Coordination and Collaborative Reasoning in Multi-Agent LLMs](https://arxiv.org/abs/2507.08616) - paper
- [AgentSociety: Large-Scale Simulation of LLM-Driven Generative Agents Advances Understanding of Human Behaviors and Society](https://www.arxiv.org/abs/2502.08691) - paper
- [AI Agent Behavioral Science](https://arxiv.org/abs/2506.06366) - paper
- [AUTOGEN STUDIO: A No-Code Developer Tool for Building and Debugging Multi-Agent Systems](https://arxiv.org/abs/2408.15247) - paper
- [Automated Social Science: Language Models as Scientist and Subjects](https://arxiv.org/abs/2404.11794) - paper
- [Autonomous Agents for Collaborative Task under Information Asymmetry](https://arxiv.org/abs/2406.14928) - paper
- [BattleAgentBench: A Benchmark for Evaluating Cooperation and Competition Capabilities of Language Models in Multi-Agent Systems](https://arxiv.org/abs/2408.15971) - paper [benchmark]
- [Beyond Human Translation: Harnessing Multi-Agent Collaboration for Translating Ultra-Long Literary Texts](https://arxiv.org/abs/2405.11804) - paper
- [Beyond Self-Talk: A Communication-Centric Survey of LLM-Based Multi-Agent Systems](https://arxiv.org/abs/2502.14321) - paper [survey]
- [Beyond Static Testbeds: An Interaction-Centric Agent Simulation Platform for Dynamic Recommender Systems](https://aclanthology.org/2025.emnlp-main.956) - paper
- [Can LLM Agents Really Debate? A Controlled Study of Multi-Agent Debate in Logical Reasoning](https://arxiv.org/abs/2511.07784v1) - paper
- [Can LLMs Beat Humans in Debating? A Dynamic Multi-agent Framework for Competitive Debate](https://arxiv.org/abs/2408.04472) - paper
- [ChatDev: Communicative Agents for Software Development](https://arxiv.org/abs/2307.07924) - paper
- [Commercial Persuasion in AI-Mediated Conversations](https://arxiv.org/abs/2604.04263) - paper
- [Confidence Calibration and Rationalization for LLMs via Multi-Agent Deliberation](https://arxiv.org/abs/2404.09127) - paper
- [Contemporary Agent Technology: LLM-Driven Advancements vs Classic Multi-Agent Systems](https://arxiv.org/abs/2509.02515) - paper
- [Controlling Large Language Model-based Agents for Large-Scale Decision-Making: An Actor-Critic Approach](https://arxiv.org/abs/2311.13884) - paper
- [Cooperate or Collapse: Emergence of Sustainability Behaviors in a Society of LLM Agents](https://arxiv.org/abs/2404.16698) - paper
- [Corex: Pushing the Boundaries of Complex Reasoning through Multi-Model Collaboration](https://arxiv.org/abs/2310.00280) - paper
- [Creativity in LLM-based Multi-Agent Systems: A Survey](https://www.arxiv.org/abs/2505.21116) - paper [survey]; sources: 2
- [CREW-WILDFIRE: Benchmarking Agentic Multi-Agent Collaborations at Scale](https://arxiv.org/abs/2507.05178) - paper; sources: 2
- [CrowdAgent: Multi-Agent Managed Multi-Source Annotation System](https://arxiv.org/abs/2509.14030) - paper
- [DARD: A Multi-Agent Approach for Task-Oriented Dialog Systems](https://arxiv.org/abs/2411.00427) - paper
- [DebUnc: Mitigating Hallucinations in Large Language Model Agent Communication with Uncertainty Estimations](https://arxiv.org/abs/2407.06426) - paper
- [Democracy-in-Silico: Institutional Design as Alignment in AI-Governed Polities](https://arxiv.org/abs/2508.19562) - paper
- [Do Agents Repair When Challenged — or Just Reply? Challenge, Repair, and Public Correction in a Deployed Agent Forum](https://arxiv.org/abs/2604.00518) - paper
- [Don’t Make the LLM Read the Graph: Make the Graph Think Architectural Integration of Belief Graphs for Multi-Agent LLM Reasoning](https://arxiv.org/abs/2604.23057) - paper
- [Efficient Multi-Agent Collaboration with Tool Use for Online Planning in Complex Table Question Answering](https://arxiv.org/abs/2412.20145) - paper
- [Emergent Coordinated Behaviors in Networked LLM Agents: Modeling the Strategic Dynamics of Information Operations](https://arxiv.org/abs/2510.25003v1) - paper
- [Emergent Social Intelligence Risks in Generative Multi-Agent Systems](https://arxiv.org/abs/2603.27771) - paper; sources: 2
- [Encouraging Divergent Thinking in Large Language Models through Multi-Agent Debate](https://arxiv.org/abs/2305.19118) - paper
- [Enhancing COBOL Code Explanations: A Multi-Agents Approach Using Large Language Models](https://arxiv.org/abs/2507.02182) - paper; sources: 3
- [Evaluating Collective Behaviour of Hundreds of LLM Agents](https://arxiv.org/abs/2602.16662) - paper; sources: 2
- [Facilitating Multi-Role and Multi-Behavior Collaboration of Large Language Models for Online Job Seeking and Recruiting](https://arxiv.org/abs/2405.18113) - paper
- [Flow-of-Action: SOP Enhanced LLM-Based Multi-Agent System for Root Cause Analysis](https://www.arxiv.org/abs/2502.08224) - paper
- [Focus Agent: LLM-Powered Virtual Focus Group](https://arxiv.org/abs/2409.01907) - paper
- [Foundation Model Self-Play: Open-Ended Strategy Innovation via Foundation Models](https://arxiv.org/abs/2507.06466) - paper; sources: 3
- [From Individual to Society: A Survey on Social Simulation Driven by Large Language Model-based Agents](https://arxiv.org/abs/2412.03563) - paper [survey]
- [Generative agents: Interactive simulacra of human behavior](https://arxiv.org/abs/2304.03442) - paper
- [GENMAC: Compositional Text-to-Video Generation with Multi-Agent Collaboration](https://arxiv.org/abs/2412.04440) - paper
- [GenSim: A General Social Simulation Platform with Large Language Model Based Agents](https://arxiv.org/abs/2410.04360) - paper
- [HOLLMWOOD: Unleashing the Creativity of Large Language Models in Screenwriting via Role Playing](https://arxiv.org/abs/2406.11683) - paper
- [Humanoid Agents: Platform for Simulating Human-like Generative Agents](https://arxiv.org/abs/2310.05418) - paper
- [Hypothetical Minds: Scaffolding Theory of Mind for Multi-Agent Tasks with Large Language Models](https://arxiv.org/abs/2407.07086) - paper
- [Implementing surrogate goals for safer bargaining in LLM-based agents](https://arxiv.org/abs/2604.04341) - paper
- [Integrating LLM in Agent-Based Social Simulation: Opportunities and Challenges](https://arxiv.org/abs/2507.19364) - paper [survey]
- [Interaction Theater: A case of LLM Agents Interacting at Scale](https://arxiv.org/abs/2602.20059) - paper
- [Large Language Model based Multi-Agents: A Survey of Progress and Challenges](https://arxiv.org/abs/2402.01680) - paper [recommended survey]
- [Large Language Model for Participatory Urban Planning](https://arxiv.org/abs/2402.17161) - paper
- [Large Language Model-based Human-Agent Collaboration for Complex Task Solving](https://arxiv.org/abs/2402.12914) - paper
- [Large Language Models for Agent-Based Modelling: Current and possible uses across the modelling cycle](https://arxiv.org/abs/2507.05723) - paper [survey]; sources: 2
- [LIFELONG SOTOPIA: Evaluating Social Intelligence of Language Agents Over Lifelong Social Interactions](https://www.arxiv.org/abs/2506.12666) - paper
- [LLM Discussion: Enhancing the Creativity of Large Language Models via Discussion Framework and Role-Play](https://arxiv.org/abs/2405.06373) - paper
- [LLM Economist: Large Population Models and Mechanism Design in Multi-Agent Generative Simulacra](https://arxiv.org/abs/2507.15815) - paper; sources: 2
- [LLM experiments with simulation: Large Language Model Multi-Agent System for Process Simulation Parametrization in Digital Twins](https://arxiv.org/abs/2405.18092) - paper
- [LLM Multi-Agent Systems: Challenges and Open Problems](https://arxiv.org/abs/2402.03578) - paper [survey]
- [LLM-Based Cooperative Agents using Information Relevance and Plan Validation](https://arxiv.org/abs/2405.16751) - paper
- [LLM-Based Social Simulations Require a Boundary](https://www.arxiv.org/abs/2506.19806) - paper
- [LLM-empowered Agents Simulation Framework for Scenario Generation in Service Ecosystem Governance Social World Models](https://arxiv.org/abs/2509.01441) - paper; sources: 3
- [LMAgent: A Large-scale Multimodal Agents Society for Multi-user Simulation](https://arxiv.org/abs/2412.09237) - paper
- [MALLM: Multi-Agent Large Language Models Framework](https://arxiv.org/abs/2509.11656) - paper
- [MapCoder: Multi-Agent Code Generation for Competitive Problem Solving](https://arxiv.org/abs/2405.11403) - paper
- [MARCO: Multi-Agent Real-time Chat Orchestration](https://arxiv.org/abs/2410.21784) - paper
- [MASCA: LLM based-Multi Agents System for Credit Assessment](https://arxiv.org/abs/2507.22758) - paper
- [MedAgents: Large Language Models as Collaborators for Zero-shot Medical Reasoning](https://arxiv.org/abs/2311.10537) - paper
- [MEDCO: Medical Education Copilots Based on A Multi-Agent Framework](https://arxiv.org/abs/2408.12496) - paper
- [MetaAgents: Simulating Interactions of Human Behaviors for LLM-based Task-oriented Coordination via Collaborative Generative Agents](https://arxiv.org/abs/2310.06500) - paper
- [MindAgent: Emergent Gaming Interaction](https://arxiv.org/abs/2309.09971) - paper
- [Minstrel: Structural Prompt Generation with Multi-Agents Coordination for Non-AI Experts](https://arxiv.org/abs/2409.13449) - paper
- [Molt Dynamics: Emergent Social Phenomena in Autonomous AI Agent Populations](https://arxiv.org/abs/2603.03555) - paper
- [MorphAgent: Empowering Agents Through Self-Evolving Profiles and Decentralized Collaboration](https://arxiv.org/abs/2410.15048) - paper
- [Multi-Agent Collaboration Mechanisms: A Survey of LLMs](https://arxiv.org/abs/2501.06322) - paper [survey]
- [Multi-Agent Collaborative Data Selection for Efficient LLM Pretraining](https://arxiv.org/abs/2410.08102) - paper
- [Multi-Agent Large Language Models for Conversational Task-Solving](https://arxiv.org/abs/2410.22932) - paper
- [Multi-Agent Risks from Advanced AI](https://arxiv.org/abs/2502.14143) - paper [survey]
- [MuMA-ToM: Multi-modal Multi-Agent Theory of Mind](https://arxiv.org/abs/2408.12574) - paper
- [Noise, Adaptation, and Strategy: Assessing LLM Fidelity in Decision-Making](https://www.arxiv.org/abs/2508.15926) - paper; sources: 2
- [OASIS: Open Agents Social Interaction Simulations on One Million Agents](https://arxiv.org/abs/2411.11581) - paper
- [On Generative Agents in Recommendation](https://arxiv.org/abs/2310.10108) - paper
- [On the limits of agency in agent-based models](https://arxiv.org/abs/2409.10568) - paper
- [OneKE: A Dockerized Schema-Guided LLM Agent-based Knowledge Extraction System](https://arxiv.org/abs/2412.20005) - paper
- [Persuasion Games with Large Language Models](https://arxiv.org/abs/2408.15879) - paper
- [Position: AI Agents Are Not (Yet) a Panacea for Social Simulation](https://arxiv.org/abs/2603.00113) - paper
- [Position: Towards a Responsible LLM-empowered Multi-Agent Systems](https://arxiv.org/abs/2502.01714) - paper
- [Proagent: Building proactive cooperative ai with large language models](https://arxiv.org/abs/2308.11339) - paper
- [Project Sid: Many-agent simulations toward AI civilization](https://arxiv.org/abs/2411.00114) - paper
- [Rethinking the Bounds of LLM Reasoning: Are Multi-Agent Discussions the Key?](https://arxiv.org/abs/2402.18272) - paper
- [Revisiting Multi-Agent Debate as Test-Time Scaling: A Systematic Study of Conditional Effectiveness](https://www.arxiv.org/abs/2505.22960) - paper; sources: 2
- [RGD: Multi-LLM Based Agent Debugger via Refinement and Generation Guidance](https://arxiv.org/abs/2410.01242) - paper
- [ROMAS: A Role-Based Multi-Agent System for Database monitoring and Planning](https://arxiv.org/abs/2412.13520) - paper
- [Scaling Large-Language-Model-based Multi-Agent Collaboration](https://arxiv.org/abs/2406.07155) - paper
- [Seeker: Towards Exception Safety Code Generation with Intermediate Language Agents Framework](https://arxiv.org/abs/2412.11713) - paper
- [Sell More, Play Less: Benchmarking LLM Realistic Selling Skill](https://arxiv.org/abs/2604.07054) - paper [benchmark]
- [Should we be going MAD? A Look at Multi-Agent Debate Strategies for LLMs](https://arxiv.org/abs/2311.17371) - paper
- [Simulating Dispute Mediation with LLM-Based Agents for Legal Research](https://arxiv.org/abs/2509.06586) - paper
- [SimWorld: AnOpen-ended Realistic Simulator for AutonomousAgents in Physical and Social Worlds](https://arxiv.org/abs/2512.01078v1) - paper
- [SocioVerse: A World Model for Social Simulation Powered by LLM Agents and A Pool of 10 Million Real-World Users](https://arxiv.org/abs/2504.10157) - paper
- [SOTOPIA-S4: a user-friendly system for flexible, customizable, and large-scale social simulation](https://www.arxiv.org/abs/2504.16122) - paper
- [SOTOPIA: Interactive Evaluation for Social Intelligence in Language Agents](https://arxiv.org/abs/2310.11667) - paper [benchmark]
- [Stay Focused: Problem Drift in Multi-Agent Debate](https://arxiv.org/abs/2502.19559) - paper
- [The Collaboration Gap](https://arxiv.org/abs/2511.02687v1) - paper
- [The Wisdom of Partisan Crowds: Comparing Collective Intelligence in Humans and LLM-based Agents](https://arxiv.org/abs/2311.09665) - paper
- [ToM-agent: Large Language Models as Theory of Mind Aware Generative Agents with Counterfactual Reflection](https://arxiv.org/abs/2501.15355) - paper
- [Towards Cognitive Synergy in LLM-Based Multi-Agent Systems: Integrating Theory of Mind and Critical Evaluation](https://arxiv.org/abs/2507.21969) - paper
- [Towards Multi-Agent Reasoning Systems for Collaborative Expertise Delegation: An Exploratory Design Study](https://www.arxiv.org/abs/2505.07313) - paper; sources: 2
- [Towards Rationality in Language and Multimodal Agents: A Survey](https://arxiv.org/abs/2406.00252) - paper [survey]
- [Towards Universal Urban Patterns-of-Life Simulation](https://arxiv.org/abs/2601.22099v1) - paper
- [Two Heads are Better Than One: Test-time Scaling of Multi-agent Collaborative Reasoning](https://arxiv.org/abs/2504.09772) - paper
- [Unleashing the Emergent Cognitive Synergy in Large Language Models: A Task-Solving Agent through Multi-Persona Self-Collaboration](https://arxiv.org/abs/2307.05300) - paper
- [User Behavior Simulation with Large Language Model based Agents](https://arxiv.org/abs/2306.02552) - paper
- [Validating Generative Agent-Based Models for Logistics and Supply Chain Management Research](https://www.arxiv.org/abs/2508.20234) - paper
- [We Need Strong Preconditions For Using Simulations In Policy](https://arxiv.org/abs/2604.07838) - paper
- [What Would an LLM Do? Evaluating Policymaking Capabilities of Large Language Models](https://arxiv.org/abs/2509.03827v1) - paper; sources: 2
- [WhatIf: Interactive Exploration of LLM-Powered Social Simulations for Policy Reasoning](https://arxiv.org/abs/2604.17615) - paper; sources: 2
- [Which Agent Causes Task Failures and When? On Automated Failure Attribution of LLM Multi-Agent Systems](https://www.arxiv.org/abs/2505.00212) - paper; sources: 2
- [Why Do Multi-Agent LLM Systems Fail?](https://arxiv.org/abs/2503.13657) - paper

</details>

<details>
<summary><strong>Application: Research Agents</strong> - `application-papers/research-agents.md` - 106 links (102 papers, 4 resources)</summary>

- [34 Examples of LLM Applications in Materials Science and Chemistry: Towards Automation, Assistants, Agents, and Accelerated Scientific Discovery](https://arxiv.org/abs/2505.03049) - paper; sources: 2
- [A Survey of AI Scientists](https://arxiv.org/abs/2510.23045) - paper [survey]
- [AAAR-1.0: Assessing AI's Potential to Assist Research](https://arxiv.org/abs/2410.22394) - paper [benchmark]
- [Accelerating Scientific Discovery with Autonomous Goal-evolving Agents (SAGA)](https://arxiv.org/abs/2512.21782) - paper; sources: 2
- [Accepted with Minor Revisions: Value of AI-Assisted Scientific Writing](https://arxiv.org/abs/2511.12529) - paper
- [Agent Laboratory: Using LLM Agents as Research Assistants](https://arxiv.org/abs/2501.04227) - paper
- [AgentRxiv: Towards Collaborative Autonomous Research](https://arxiv.org/abs/2503.18102) - paper
- [AI and the Future of Academic Peer Review](https://arxiv.org/abs/2509.14189) - paper
- [AI Research Agents for Machine Learning: Search, Exploration, and Generalization in MLE-bench](https://arxiv.org/abs/2507.02554) - paper; sources: 2
- [AI Scientists Fail Without Strong Implementation Capability](https://arxiv.org/abs/2506.01372) - paper
- [AI scientists produce results without reasoning scientifically](https://arxiv.org/abs/2604.18805) - paper; sources: 2
- [AI Urban Scientist: Multi-Agent Collaborative Automation for Urban Research](https://arxiv.org/abs/2512.07849) - paper
- [AI-Researcher: Autonomous Scientific Innovation](https://arxiv.org/abs/2505.18705) - paper
- [aiXiv: A Next-Generation Open Access Ecosystem for Scientific Discovery Generated by AI Scientists](https://arxiv.org/abs/2508.15126) - paper
- [AlphaGo Moment for Model Architecture Discovery](https://arxiv.org/abs/2507.18074) - paper
- [ALPHALAB: Autonomous Multi-Agent Research Across Optimization Domains with Frontier LLMs](https://arxiv.org/abs/2604.08590) - paper
- [AlphaResearch: Accelerating New Algorithm Discovery with Language Models](https://arxiv.org/abs/2511.08522v1) - paper; sources: 2
- [Autonomous Agents for Scientific Discovery: Orchestrating Scientists, Language, Code, and Physics](https://arxiv.org/abs/2510.09901) - paper
- [Autonomous LLM-driven research from data to human-verifiable research papers](https://arxiv.org/abs/2404.17605) - paper
- [AutoSOTA: An End-to-End Automated Research System for State-of-the-Art AI Model Discovery](https://arxiv.org/abs/2604.05550) - paper; sources: 2
- [BadScientist: Can a Research Agent Write Convincing but Unsound Papers that Fool LLM Reviewers?](https://arxiv.org/abs/2510.18003) - paper; sources: 2
- [Benchmarking Autonomy in Scientific Experiments: A Hierarchical Taxonomy for Autonomous Large-Scale Facilities](https://arxiv.org/abs/2601.06978v1) - paper
- [BIODISCO: Multi-agent hypothesis generation with dual-mode evidence, iterative feedback and temporal evaluation](https://www.arxiv.org/abs/2508.01285) - paper; sources: 2
- [Bohrium + SciMaster: Building the Infrastructure and Ecosystem for Agentic Science at Scale](https://arxiv.org/abs/2512.20469v1) - paper
- [Can LLMs Generate Novel Research Ideas? A Large-Scale Human Study with 100+ NLP Researchers](https://arxiv.org/abs/2409.04109) - paper
- [Chain of Ideas: Revolutionizing Research in Novel Idea Development with LLM Agents](https://arxiv.org/abs/2410.13185) - paper
- [CODESCIENTIST: End-to-End Semi-Automated Scientific Discovery with Code-based Experimentation](https://allenai.org/blog/codescientist) - resource
- [CODESCIENTIST: End-to-End Semi-Automated Scientific Discovery with Code-based Experimentation](https://arxiv.org/abs/2503.22708) - paper
- [Collaborative Evolving Strategy for Automatic Data-Centric Development](https://arxiv.org/abs/2407.18690) - paper
- [COMPOSITE-STEM: 70 expert-curated agentic tasks across Physics, Biology, Chemistry, and Math](https://arxiv.org/abs/2604.09836) - paper [benchmark]
- [CRISPR-GPT: An LLM Agent for Automated Design of Gene-Editing Experiments](https://arxiv.org/abs/2404.18021) - paper
- [DIAGPaper: Diagnosing Valid and Specific Weaknesses in Scientific Papers via Multi-Agent Reasoning](https://arxiv.org/abs/2601.07611v1) - paper
- [DOLPHIN: Closed-loop Open-ended Auto-research through Thinking, Practice, and Feedback](https://arxiv.org/abs/2501.03916) - paper
- [DrugAgent: Automating AI-aided Drug Discovery Programming through LLM Multi-Agent Collaboration](https://arxiv.org/abs/2411.15692) - paper
- [dZiner: Rational Inverse Design of Materials with AI Agent](https://arxiv.org/abs/2410.03963) - paper
- [Expert-Guided LLM Reasoning for Battery Discovery: From AI-Driven Hypothesis to Synthesis and Characterization](https://arxiv.org/abs/2507.16110) - paper; sources: 2
- [Exploring Design of Multi-Agent LLM Dialogues for Research Ideation](https://arxiv.org/abs/2507.08350) - paper
- [From AI for Science to Agentic Science: A Survey on Autonomous Scientific Discovery](https://arxiv.org/abs/2508.14111) - paper [survey]; sources: 2
- [From Automation to Autonomy: A Survey on Large Language Models in Scientific Discovery](https://arxiv.org/abs/2505.13259) - paper [survey]; sources: 2
- [From Reasoning to Learning: A Survey on Hypothesis Discovery and Rule Learning with Large Language Models](https://arxiv.org/abs/2505.21935) - paper [recommended survey]
- [From Research Question to Scientific Workflow: Leveraging Agentic AI for Science Automation](https://arxiv.org/abs/2604.21910) - paper
- [GenoMAS: A Multi-Agent Framework for Scientific Discovery via Code-Driven Gene Expression Analysis](https://arxiv.org/abs/2507.21035) - paper
- [GIS Copilot: Towards an Autonomous GIS Agent for Spatial Analysis](https://arxiv.org/abs/2411.03205) - paper
- [How Far Are AI Scientists from Changing the World?](https://arxiv.org/abs/2507.23276) - paper [survey]
- [Idea2Plan: Exploring AI-Powered Research Planning](https://www.arxiv.org/abs/2510.24891) - paper; sources: 3
- [Idea2Story: An Automated Pipeline for Transforming Research Concepts into Complete Scientific Narratives](https://arxiv.org/abs/2601.20833) - paper; sources: 2
- [Improving Research Idea Generation Through Data: An Empirical Investigation in Social Science](https://arxiv.org/abs/2505.21396) - paper
- [K-Dense Analyst: Towards Fully Automated Scientific Analysis](https://arxiv.org/abs/2508.07043) - paper; sources: 2
- [Large Language Models as Innovators: A Framework to Leverage Latent Space Exploration for Novelty Discovery](https://arxiv.org/abs/2507.13874) - paper; sources: 2
- [Large Language Models for Scientific Idea Generation: A Creativity-Centered Survey](https://arxiv.org/abs/2511.07448v1) - paper [survey]; sources: 2
- [Large-Scale Multi-dimensional Knowledge Profiling of Scientific Literature](https://arxiv.org/abs/2601.15170v1) - paper
- [LimAgents: Multi-Agent LLMs for Generating Research Limitations](https://arxiv.org/abs/2601.11578v1) - paper
- [LLaMP: Large Language Model Made Powerful for High-Fidelity Materials Knowledge Retrieval and Distillation](https://arxiv.org/abs/2401.17244) - paper
- [LLM-REVal: Can We Trust LLM Reviewers Yet?](https://arxiv.org/abs/2510.12367) - paper; sources: 2
- [LLM4SR: A Survey on Large Language Models for Scientific Research](https://arxiv.org/abs/2501.04306) - paper [survey]
- [LLMs Assist NLP Researchers: Critique Paper (Meta-)Reviewing](https://arxiv.org/abs/2406.16253) - paper
- [LMR-BENCH: Evaluating LLM Agent’s Ability on Reproducing Language Modeling Research](https://arxiv.org/abs/2506.17335) - paper [benchmark]
- [Mathematical discoveries from program search with large language models](https://www.nature.com/articles/s41586-023-06924-6) - resource
- [MirrorMind: Empowering OmniScientist with the Expert Perspectives and Collective Knowledge of Human Scientists](https://arxiv.org/abs/2511.16997) - paper; sources: 2
- [MLR-Bench: Evaluating AI Agents on Open-Ended Machine Learning Research](https://arxiv.org/abs/2505.19955) - paper [benchmark]
- [MLR-Copilot: Autonomous Machine Learning Research Based on Large Language Model Agents](https://arxiv.org/abs/2408.14033) - paper
- [Multi-Agent Taskforce Collaboration: Self-Correction of Compounding Errors in Long-Form Literature Review Generation](https://www.arxiv.org/abs/2508.04306) - paper
- [Omakase: proactive assistance with actionable suggestions for evolving scientific research projects](https://arxiv.org/abs/2604.08898) - paper
- [OmniScientist: Toward a Co-evolving Ecosystem of Human and AI Scientists](https://arxiv.org/abs/2511.16931v1) - paper; sources: 3
- [Open Source Planning & Control System with Language Agents for Autonomous Scientific Discovery](https://arxiv.org/abs/2507.07257) - paper
- [Open-ended Scientific Discovery via Bayesian Surprise](https://arxiv.org/abs/2507.00310) - paper; sources: 2
- [OpenLens AI: Fully Autonomous Research Agent for Health Informatics](https://arxiv.org/abs/2509.14778) - paper
- [Paper2Agent: Reimagining Research Papers As Interactive and Reliable AI Agents](https://arxiv.org/abs/2509.06917) - paper
- [Paper2Code: Automating Code Generation from Scientific Papers in Machine Learning](https://arxiv.org/abs/2504.17192) - paper
- [PaperBanana: Automating Academic Illustration for AI Scientists](https://arxiv.org/abs/2601.23265) - paper
- [PaperBench: Evaluating AI’s Ability to Replicate AI Research](https://arxiv.org/abs/2504.01848) - paper
- [PaperOrchestra: A Multi-Agent Framework for Automated AI Research Paper Writing](https://arxiv.org/abs/2604.05018) - paper
- [PiFlow: Principle-aware Scientific Discovery with Multi-Agent Collaboration](https://arxiv.org/abs/2505.15047) - paper; sources: 2
- [PosterGen: Aesthetic-Aware Paper-to-Poster Generation via Multi-Agent LLMs](https://arxiv.org/abs/2508.17188) - paper
- [PreScience: A Benchmark for Forecasting Scientific Contributions](https://arxiv.org/abs/2602.20459) - paper; sources: 2
- [Prioritizing Safeguarding Over Autonomy: Risks of LLM Agents for Science](https://arxiv.org/abs/2402.04247) - paper
- [Probing Scientific General Intelligence of LLMs with Scientist-Aligned Workflows](https://arxiv.org/abs/2512.16969v1) - paper
- [R&D-Agent: Automating Data-Driven AI Solution Building Through LLM-Powered Automated Research, Development, and Evolution](https://arxiv.org/abs/2505.14738) - paper; sources: 2
- [ResearchAgent: Iterative Research Idea Generation over Scientific Literature with Large Language Models](https://arxiv.org/abs/2404.07738) - paper
- [ReviewAgents: Bridging the Gap Between Human and AI-Generated Paper Reviews](https://arxiv.org/abs/2503.08506) - paper
- [REVIEWGROUNDER: Improving Review Substantiveness with Rubric-Guided, Tool-Integrated Agents](https://arxiv.org/abs/2604.14261) - paper
- [REXBENCH: Can coding agents autonomously implement AI research extensions?](https://arxiv.org/abs/2506.22598) - paper
- [Safety is Essential for Responsible Open-Ended Systems](https://arxiv.org/abs/2502.04512) - paper; sources: 2
- [SciAgents: Automating Scientific Discovery through Multi-Agent Intelligent Graph Reasoning](https://arxiv.org/abs/2409.05556) - paper
- [ScienceAgentBench: Toward Rigorous Assessment of Language Agents for Data-Driven Scientific Discovery](https://arxiv.org/abs/2410.05080) - paper [benchmark]
- [Scientific Algorithm Discovery by Augmenting AlphaEvolve with Deep Research](https://arxiv.org/abs/2510.06056) - paper; sources: 3
- [SCINETBENCH: A Relation-Aware Benchmark for Scientific Literature Retrieval Agents](https://arxiv.org/abs/2601.03260v1) - paper
- [SciSage: A Multi-Agent Framework for High-Quality Scientific Survey Generation](https://arxiv.org/abs/2506.12689) - paper
- [SCIVER: Evaluating Foundation Models for Multimodal Scientific Claim Verification](https://arxiv.org/abs/2506.15569) - paper [benchmark]
- [Spacer: Towards Engineered Scientific Inspiration](https://arxiv.org/abs/2508.17661) - paper; sources: 2
- [SR-Scientist: Scientific Equation Discovery With Agentic AI](https://arxiv.org/abs/2510.11661) - paper
- [Table-Text Alignment: Explaining Claim Verification Against Tables in Scientific Papers](https://arxiv.org/abs/2506.10486) - paper [benchmark]
- [The AI Scientist-v2: Workshop-Level Automated Scientific Discovery via Agentic Tree Search](https://arxiv.org/abs/2504.08066) - paper; sources: 2
- [The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery](https://arxiv.org/abs/2408.06292) - paper [recommended]
- [The Evolving Role of Large Language Models in Scientific Innovation: Evaluator, Collaborator, and Scientist](https://www.arxiv.org/abs/2507.11810) - paper [survey]; sources: 2
- [The Need for Verification in AI-Driven Scientific Discovery](https://arxiv.org/abs/2509.01398) - paper; sources: 2
- [The Virtual Lab: AI Agents Design New SARS-CoV-2 Nanobodies with Experimental Validation](https://www.biorxiv.org/content/10.1101/2024.11.11.623004v1) - resource
- [Toward a Team of AI-Made Scientists for Scientific Discovery from Gene Expression Data](https://arxiv.org/abs/2402.12391) - paper
- [Towards AI-Supported Research: a Vision of the TIB AIssistant](https://arxiv.org/abs/2512.16447) - paper
- [Towards an AI co-scientist](https://research.google/blog/accelerating-scientific-breakthroughs-with-an-ai-co-scientist/) - resource
- [Towards Data-Centric Automatic R&D](https://arxiv.org/abs/2404.11276) - paper [benchmark]
- [Towards Execution-Grounded Automated AI Research](https://arxiv.org/abs/2601.14525v1) - paper
- [Towards Scientific Intelligence: A Survey of LLM-based Scientific Agents](https://arxiv.org/abs/2503.24047) - paper [survey]
- [TusoAI: Agentic Optimization for Scientific Methods](https://arxiv.org/abs/2509.23986) - paper; sources: 2
- [Two Heads Are Better Than One: A Multi-Agent System Has the Potential to Improve Scientific Idea Generation](https://arxiv.org/abs/2410.09403) - paper
- [Why LLMs Aren’t Scientists Yet: Lessons from Four Autonomous Research Attempts](https://www.arxiv.org/abs/2601.03315) - paper

</details>

<details>
<summary><strong>Application: Software Agents</strong> - `application-papers/software-agents.md` - 71 links (71 papers, 0 resources)</summary>

- [A Comprehensive Survey of AI-Driven Advancements and Techniques in Automated Program Repair and Code Generation](https://arxiv.org/abs/2411.07586) - paper [survey]
- [A Survey of LLM-based Automated Program Repair: Taxonomies, Design Paradigms, and Applications](https://arxiv.org/abs/2506.23749) - paper [survey]
- [A Survey of Vibe Coding with Large Language Models](https://arxiv.org/abs/2510.12399) - paper [survey]
- [A Survey on Code Generation with LLM-based Agents](https://arxiv.org/html/2508.00083v1) - paper [survey]
- [Agent READMEs: An Empirical Study of Context Files for Agentic Coding](https://arxiv.org/abs/2511.12884v1) - paper
- [Agent-RLVR: Training Software Engineering Agents via Guidance and Environment Rewards](https://arxiv.org/abs/2506.11425) - paper
- [Agentic Refactoring: An Empirical Study of AI Coding Agents](https://arxiv.org/abs/2511.04824v1) - paper
- [Agentic Software Engineering: Foundational Pillars and a Research Roadmap](https://arxiv.org/abs/2509.06216) - paper
- [Agents in Software Engineering: Survey, Landscape, and Vision](https://arxiv.org/abs/2409.09030) - paper [survey]
- [An Empirical Study on LLM-based Agents for Automated Bug Fixing](https://arxiv.org/abs/2411.10213) - paper [survey]
- [AutoCodeRover: Autonomous Program Improvement](https://arxiv.org/abs/2404.05427) - paper
- [BUGSCOPE: LEARN TO FIND BUGS LIKE HUMAN](https://arxiv.org/abs/2507.15671) - paper
- [Can Agents Fix Agent Issues?](https://arxiv.org/abs/2505.20749) - paper; sources: 2
- [Challenges and Paths Towards AI for Software Engineering](https://arxiv.org/abs/2503.22625) - paper [survey]; sources: 2
- [Co-Evolving LLM Coder and Unit Tester via Reinforcement Learning](https://arxiv.org/abs/2506.03136) - paper; sources: 2
- [Code Aesthetics with Agentic Reward Feedback](https://arxiv.org/abs/2510.23272) - paper
- [Code Researcher: Deep Research Agent for Large Systems Code and Commit History](https://arxiv.org/abs/2506.11060) - paper
- [Code to Think, Think to Code: A Survey on Code-Enhanced Reasoning and Reasoning-Driven Code Intelligence in LLMs](https://arxiv.org/abs/2502.19411) - paper [survey]; sources: 2
- [CODETASTE: Can LLMs Generate Human-Level Code Refactorings?](https://arxiv.org/abs/2603.04177) - paper
- [Confucius Code Agent: An Open-sourced AI Software Engineer at Industrial Scale](https://arxiv.org/abs/2512.10398v1) - paper
- [Confucius Code Agent: Scalable Agent Scaffolding for Real-World Codebases](https://arxiv.org/abs/2512.10398) - paper
- [CONTEXTBENCH: A Benchmark for Context Retrieval in Coding Agents](https://arxiv.org/abs/2602.05892) - paper [benchmark]
- [CR-Bench: Evaluating the Real-World Utility of AI Code Review Agents](https://arxiv.org/abs/2603.11078) - paper [benchmark]
- [DeepCode: Open Agentic Coding](https://arxiv.org/abs/2512.07921v1) - paper
- [Devstral: Fine-tuning Language Models for Coding Agent Applications](https://arxiv.org/abs/2509.25193) - paper
- [Diversity Empowers Intelligence: Integrating Expertise of Software Engineering Agents](https://arxiv.org/abs/2408.07060) - paper
- [DocAgent: A Multi-Agent System for Automated Code Documentation Generation](https://arxiv.org/abs/2504.08725) - paper
- [Evaluating AGENTS.md: Are Repository-Level Context Files Helpful for Coding Agents?](https://arxiv.org/abs/2602.11988) - paper [benchmark]
- [From LLMs to LLM-based Agents for Software Engineering: A Survey of Current, Challenges and Future](https://arxiv.org/abs/2408.02479) - paper [survey]
- [How Does LLM Reasoning Work for Code? A Survey and a Call to Action](https://arxiv.org/abs/2506.13932) - paper [survey]
- [Human-In-the-Loop Software Development Agents](https://arxiv.org/abs/2411.12924) - paper
- [HyperAgent: Generalist Software Engineering Agents to Solve Coding Tasks at Scale](https://arxiv.org/abs/2409.16299) - paper
- [Improving Code Localization with Repository Memory](https://arxiv.org/abs/2510.01003) - paper; sources: 2
- [Is Vibe Coding Safe? Benchmarking Vulnerability of Agent-Generated Code in Real-World Tasks](https://arxiv.org/abs/2512.03262v1) - paper; sources: 2
- [Knowledge-Based Multi-Agent Framework for Automated Software Architecture Design](https://arxiv.org/abs/2503.20536) - paper
- [Large Language Model-Based Agents for Software Engineering: A Survey](https://arxiv.org/abs/2409.02977) - paper [recommended survey]
- [Lingma SWE-GPT: An Open Development-Process-Centric Language Model for Automated Software Improvement](https://arxiv.org/abs/2411.00622) - paper
- [LoCoBench-Agent: An Interactive Benchmark for LLM Agents in Long-Context Software Engineering](https://arxiv.org/abs/2511.13998v1) - paper; sources: 4
- [LoCoBench: A Benchmark for Long-Context Large Language Models in Complex Software Engineering](https://arxiv.org/abs/2509.09614) - paper [benchmark]; sources: 2
- [MAGIS: LLM-Based Multi-Agent Framework for GitHub Issue Resolution](https://arxiv.org/abs/2403.17927) - paper
- [MARE: Multi-Agents Collaboration Framework for Requirements Engineering](https://arxiv.org/abs/2405.03256) - paper
- [On the Use of Agentic Coding: An Empirical Study of Pull Requests on GitHub](https://arxiv.org/abs/2509.14745) - paper
- [OpenCodeInterpreter: Integrating Code Generation with Execution and Refinement](https://arxiv.org/abs/2402.14658) - paper
- [OpenHands: An Open Platform for AI Software Developers as Generalist Agents](https://arxiv.org/abs/2407.16741) - paper
- [Process-Centric Analysis of Agentic Software Systems](https://arxiv.org/abs/2512.02393) - paper
- [RepairAgent: An Autonomous, LLM-Based Agent for Program Repair](https://arxiv.org/abs/2403.17134) - paper
- [Rethinking Autonomy: Preventing Failures in AI-Driven Software Engineering](https://arxiv.org/abs/2508.11824) - paper
- [ReVeal: Self-Evolving Code Agents via Iterative Generation-Verification](https://arxiv.org/abs/2506.11442) - paper; sources: 2
- [SHIELDA: Structured Handling of Exceptions in LLM-Driven Agentic Workflows](https://arxiv.org/abs/2508.07935) - paper
- [SWE-Agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793) - paper
- [SWE-bench Goes Live!](https://www.arxiv.org/abs/2505.23419) - paper [benchmark]
- [SWE-Bench Pro: Can AI Agents Solve Long-Horizon Software Engineering Tasks?](https://arxiv.org/abs/2509.16941) - paper [benchmark]; sources: 2
- [SWE-Bench+: Enhanced Coding Benchmark for LLMs](https://arxiv.org/abs/2410.06992) - paper [benchmark]
- [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770) - paper [benchmark]
- [SWE-chat: Coding Agent Interactions From Real Users in the Wild](https://arxiv.org/abs/2604.20779) - paper
- [SWE-EVO: Benchmarking Coding Agents in Long-Horizon Software Evolution Scenarios](https://www.arxiv.org/abs/2512.18470) - paper; sources: 2
- [SWE-Factory: Your Automated Factory for Issue Resolution Training Data and Evaluation Benchmarks](https://arxiv.org/abs/2506.10954v1) - paper
- [SWE-Fixer: Training Open-Source LLMs for Effective and Efficient GitHub Issue Resolution](https://arxiv.org/abs/2501.05040) - paper
- [SWE-QA: Can Language Models Answer Repository-level Code Questions?](https://arxiv.org/abs/2509.14635) - paper; sources: 2
- [SWE-Skills-Bench: Do Agent Skills Actually Help in Real-World Software Engineering?](https://arxiv.org/abs/2603.15401) - paper [benchmark]
- [The OpenHands Software Agent SDK: A Composable and Extensible Foundation for Production Agents](https://arxiv.org/abs/2511.03690v1) - paper
- [Tool-integrated Reinforcement Learning for Repo Deep Search](https://www.arxiv.org/abs/2508.03012) - paper
- [Toward Training Superintelligent Software Agents through Self-Play SWE-RL](https://arxiv.org/abs/2512.18552v1) - paper; sources: 2
- [Towards Advancing Code Generation with Large Language Models: A Research Roadmap](https://arxiv.org/abs/2501.11354) - paper
- [Trae Agent: An LLM-based Agent for Software Engineering with Test-time Scaling](https://arxiv.org/abs/2507.23370) - paper
- [Training Software Engineering Agents and Verifiers with SWE-Gym](https://arxiv.org/abs/2412.21139) - paper
- [Understanding Code Agent Behaviour: An Empirical Study of Success and Failure Trajectories](https://arxiv.org/abs/2511.00197v1) - paper
- [Understanding Software Engineering Agents Through the Lens of Traceability: An Empirical Study](https://www.arxiv.org/abs/2506.08311) - paper
- [Vibe Coding vs. Agentic Coding: Fundamentals and Practical Implications of Agentic AI](https://arxiv.org/abs/2505.19443) - paper; sources: 2
- [VulAgent: A Hypothesis Validation-Based Multi-Agent System for Software Vulnerability Detection](https://arxiv.org/abs/2509.11523) - paper; sources: 3
- [Yet Even Less Is Even Better For Agentic, Reasoning, and Coding LLMs](https://arxiv.org/abs/2604.00824) - paper

</details>

<details>
<summary><strong>Architecture: Agent Framework</strong> - `agent-frameworks/agent-framework.md` - 207 links (204 papers, 3 resources)</summary>

- [A Call for Collaborative Intelligence: Why Human-Agent Systems Should Precede AI Autonomy](https://arxiv.org/abs/2506.09420) - paper
- [A Multi-Agent Framework for Stateful Inference-Time Search](https://arxiv.org/abs/2510.07147) - paper; sources: 3
- [A Multimodal Social Agent](https://arxiv.org/abs/2501.06189) - paper
- [A Survey of AI Agent Protocols](https://arxiv.org/abs/2504.16736) - paper [survey]; sources: 2
- [A Survey of Context Engineering for Large Language Models](https://arxiv.org/abs/2507.13334) - paper [survey]; sources: 2
- [A Survey of Frontiers in LLM Reasoning: Inference Scaling, Learning to Reason, and Agentic Systems](https://openreview.net/forum?id=SlsZZ25InC) - paper [recommended survey]; sources: 2
- [A Survey on Agentic Service Ecosystems: Measurement, Analysis, and Optimization](https://arxiv.org/abs/2508.07343) - paper [survey]
- [A Survey on AgentOps: Categorization, Challenges, and Future Directions](https://www.arxiv.org/abs/2508.02121) - paper [survey]
- [A Survey on Large Language Model based Autonomous Agents](https://arxiv.org/abs/2308.11432) - paper [survey]
- [A Survey on Large Language Model based Human-Agent Systems](https://arxiv.org/abs/2505.00753) - paper [survey]; sources: 2
- [A survey on LLM‑based multi‑agent systems: workflow, infrastructure, and challenges](https://link.springer.com/article/10.1007/s44336-024-00009-2) - resource [survey]
- [A Taxonomy of AgentOps for Enabling Observability of Foundation Model based Agents](https://arxiv.org/abs/2411.05285) - paper [recommended]
- [Advances and Challenges in Foundation Agents: From Brain-Inspired Intelligence to Evolutionary, Collaborative, and Safe Systems](https://arxiv.org/abs/2504.01990) - paper [recommended survey]; sources: 2
- [Aegis: Taxonomy and Optimizations for Overcoming Agent-Environment Failures in LLM Agents](https://arxiv.org/abs/2508.19504) - paper
- [AFlow: Automating Agentic Workflow Generation](https://arxiv.org/abs/2410.10762) - paper; sources: 2
- [Agency Is Frame-Dependent](https://arxiv.org/abs/2502.04403) - paper
- [Agent Design Pattern Catalogue: A Collection of Architectural Patterns for Foundation Model based Agents](https://arxiv.org/abs/2405.10467) - paper [survey]
- [Agent Lightning: Train ANY AI Agents with Reinforcement Learning](https://arxiv.org/abs/2508.03680) - paper
- [Agent-Environment Alignment via Automated Interface Generation](https://arxiv.org/abs/2505.21055) - paper
- [Agent-in-the-Loop: A Data Flywheel for Continuous Improvement in LLM-based Customer Support](https://arxiv.org/abs/2510.06674) - paper
- [AgentBay: A Hybrid Interaction Sandbox for Seamless Human-AI Intervention in Agentic Systems](https://arxiv.org/abs/2512.04367v1) - paper
- [AgentCompass: Towards Reliable Evaluation of Agentic Workflows in Production](https://arxiv.org/abs/2509.14647) - paper
- [Agentic AI and Multiagentic: Are We Reinventing the Wheel?](https://arxiv.org/abs/2506.01463) - paper
- [Agentic AI: A Comprehensive Survey of Architectures, Applications, and Future Directions](https://arxiv.org/abs/2510.25445v1) - paper [survey]
- [Agentic Design Patterns: A System-Theoretic Framework](https://arxiv.org/abs/2601.19752) - paper [survey]
- [Agentic Large Language Models, a survey](https://www.arxiv.org/abs/2503.23037) - paper [recommended survey]
- [Agentic Lybic: Multi-Agent Execution System with Tiered Reasoning and Orchestration](https://arxiv.org/abs/2509.11067) - paper
- [Agentic Reasoning: Reasoning LLMs with Tools for the Deep Research](https://arxiv.org/abs/2502.04644) - paper
- [Agentic Services Computing](https://arxiv.org/abs/2509.24380) - paper; sources: 2
- [Agentic Systems: A Guide to Transforming Industries with Vertical AI Agents](https://arxiv.org/abs/2501.00881) - paper
- [AgentKit: Flow Engineering with Graphs, not Coding](https://arxiv.org/abs/2404.11483) - paper
- [AgentNet: Decentralized Evolutionary Coordination for LLM-based Multi-Agent Systems](https://arxiv.org/abs/2504.00587) - paper
- [AgentOCR: Reimagining Agent History via Optical Self-Compression](https://arxiv.org/abs/2601.04786) - paper
- [AgentOrchestra: A Hierarchical Multi-Agent Framework for General-Purpose Task Solving](https://www.arxiv.org/abs/2506.12508) - paper; sources: 2
- [AgenTracer: Who Is Inducing Failure in the LLM Agentic Systems?](https://arxiv.org/abs/2509.03312) - paper; sources: 2
- [Agents Are Not Enough](https://arxiv.org/html/2412.16241v1) - paper
- [Agents Thinking Fast and Slow: A Talker-Reasoner Architecture](https://arxiv.org/abs/2410.08328) - paper
- [Agents: An Open-source Framework for Autonomous Language Agents](https://arxiv.org/abs/2309.07870) - paper
- [AgentScope 1.0: A Developer-Centric Framework for Building Agentic Applications](https://arxiv.org/abs/2508.16279) - paper
- [AgentSquare: Automatic LLM Agent Search in Modular Design Space](https://arxiv.org/abs/2410.06153) - paper; sources: 2
- [AgentVerse: Facilitating Multi-Agent Collaboration and Exploring Emergent Behaviors](https://arxiv.org/abs/2308.10848) - paper; sources: 2
- [AGILE: A Novel Framework of LLM Agents](https://arxiv.org/abs/2405.14751) - paper
- [AI & Human Co-Improvement for Safer Co-Superintelligence](https://arxiv.org/abs/2512.05356v1) - paper
- [AI Agent Architectures for Reasoning, Planning, and Tool Calling: A Survey](https://arxiv.org/abs/2404.11584) - paper [recommended survey]
- [AI Agent Systems: Architectures, Applications, and Evaluation](https://arxiv.org/abs/2601.01743) - paper [survey]
- [AI Agents vs. Agentic AI: A Conceptual Taxonomy, Applications and Challenges](https://arxiv.org/abs/2505.10468v1) - paper [survey]
- [AI Compute Architecture and Evolution Trends](https://arxiv.org/abs/2508.21394) - paper
- [AI Governance through Markets](https://arxiv.org/abs/2501.17755) - paper
- [AI Must Embrace Specialization via Superhuman Adaptable Intelligence](https://arxiv.org/abs/2602.23643) - paper
- [AI2Apps: A Visual IDE for Building LLM-based AI Agent Applications](https://arxiv.org/abs/2404.04902) - paper
- [Aime: Towards Fully-Autonomous Multi-Agent Framework](https://arxiv.org/abs/2507.11988) - paper; sources: 2
- [Aligning Generalisation Between Humans and Machines](https://arxiv.org/abs/2411.15626) - paper
- [Aligning LLM Agents by Learning Latent Preference from User Edits](https://arxiv.org/abs/2404.15269) - paper
- [AN ALTERNATE AGENTIC AI ARCHITECTURE(IT’S ABOUT THE DATA)](https://arxiv.org/abs/2604.21413) - paper
- [An Alternative Trajectory for Generative AI](https://arxiv.org/abs/2603.14147) - paper; sources: 2
- [An Empirical Study of Agent Developer Practices in AI Agent Frameworks](https://arxiv.org/abs/2512.01939v1) - paper
- [An Evaluation-Driven Approach to Designing LLM Agents: Process and Architecture](https://www.arxiv.org/abs/2411.13768) - paper
- [An In-depth Survey of Large Language Model-based Artificial Intelligence Agents](https://arxiv.org/abs/2309.14365) - paper [survey]
- [Analyzing Information Sharing and Coordination in Multi-Agent Planning](https://arxiv.org/abs/2508.12981) - paper
- [API Agents vs. GUI Agents: Divergence and Convergence](https://arxiv.org/abs/2503.11069) - paper
- [Architecting AgentOps Needs ℂℍ𝔸ℕ𝔾𝔼](https://arxiv.org/abs/2601.06456v1) - paper
- [Architecting AgentOS: From Token-Level Context to Emergent System-Level Intelligence](https://arxiv.org/abs/2602.20934) - paper
- [Assessing and Verifying Task Utility in LLM-Powered Applications](https://arxiv.org/abs/2405.02178) - paper
- [Asynchronous Tool Usage for Real-Time Agents](https://arxiv.org/abs/2410.21620) - paper
- [Authenticated Delegation and Authorized AI Agents](https://www.arxiv.org/abs/2501.09674) - paper
- [AutoAgent: A Fully-Automated and Zero-Code Framework for LLM Agents](https://arxiv.org/abs/2502.05957) - paper
- [AutoAgents: A Framework for Automatic Agent Generation](https://arxiv.org/abs/2309.17288) - paper
- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155) - paper; sources: 2
- [Autogenesis: A Self-Evolving Agent Protocol](https://arxiv.org/abs/2604.15034) - paper
- [Automated Design of Agentic Systems](https://arxiv.org/abs/2408.08435) - paper [recommended]; sources: 2
- [Because we have LLMs, we Can and Should Pursue Agentic Interpretability](https://www.arxiv.org/abs/2506.12152) - paper
- [Beyond Autocomplete: Designing CopilotLens Towards Transparent and Explainable AI Coding Agents](https://arxiv.org/abs/2506.20062) - paper; sources: 2
- [Beyond Pipelines: A Survey of the Paradigm Shift toward Model-Native Agentic AI](https://arxiv.org/abs/2510.16720) - paper [survey]; sources: 2
- [BMW Agents - A Framework For Task Automation Through Multi-Agent Collaboration](https://arxiv.org/abs/2406.20041) - paper; sources: 2
- [BOLAA: Benchmarking and Orchestrating LLM-augmented Autonomous Agents](https://arxiv.org/abs/2308.05960) - paper [benchmark]; sources: 2
- [Building Machines that Learn and Think with People](https://arxiv.org/abs/2408.03943) - paper [survey]
- [CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society](https://arxiv.org/abs/2303.17760) - paper; sources: 2
- [Can Small Agent Collaboration Beat a Single Big LLM?](https://arxiv.org/abs/2601.11327v1) - paper
- [Challenges in Human-Agent Communication](https://www.microsoft.com/en-us/research/publication/human-agent-interaction-challenges/) - resource [recommended]
- [Coalitions of Large Language Models Increase the Robustness of AI Agents](https://arxiv.org/abs/2408.01380) - paper
- [Cognitive Architectures for Language Agents](https://arxiv.org/abs/2309.02427) - paper
- [Cognitive Kernel: An Open-source Agent System towards Generalist Autopilots](https://arxiv.org/abs/2409.10277) - paper
- [Compound AI Systems Optimization: A Survey of Methods, Challenges, and Future Directions](https://www.arxiv.org/abs/2506.08234) - paper [survey]
- [Context Engineering 2.0: The Context of Context Engineering](https://arxiv.org/abs/2510.26493v1) - paper [survey]; sources: 3
- [Converging Paradigms: The Synergy of Symbolic and Connectionist AI in LLM-Empowered Autonomous Agents](https://arxiv.org/abs/2407.08516) - paper [survey]
- [Deconstructing Human-AI Collaboration: Agency, Interaction, and Adaptation](https://arxiv.org/abs/2404.12056) - paper
- [DeepAgent: A General Reasoning Agent with Scalable Toolsets](https://arxiv.org/abs/2510.21618) - paper
- [Detecting Silent Failures in Multi-Agentic AI Trajectories](https://arxiv.org/abs/2511.04032v1) - paper; sources: 2
- [Difficulty-Aware Agent Orchestration in LLM-Powered Workflows](https://arxiv.org/abs/2509.11079) - paper
- [DoVer: Intervention-Driven Auto Debugging for LLM Multi-Agent Systems](https://arxiv.org/abs/2512.06749v2) - paper
- [Enhancing LLM Reasoning with Multi-Path Collaborative Reactive and Reflection agents](https://arxiv.org/abs/2501.00430) - paper
- [Everything is Context: Agentic File System Abstraction for Context Engineering](https://arxiv.org/abs/2512.05470v1) - paper
- [EvoAgent: Agent Autonomous Evolution with Continual World Model for Long-Horizon Tasks](https://arxiv.org/abs/2502.05907) - paper; sources: 2
- [EvoAgentX: An Automated Framework for Evolving Agentic Workflows](http://arxiv.org/abs/2507.03616) - paper; sources: 2
- [EvoFlow: Evolving Diverse Agentic Workflows On The Fly](https://arxiv.org/abs/2502.07373) - paper; sources: 2
- [Exploring Advanced LLM Multi-Agent Systems Based on Blackboard Architecture](https://arxiv.org/abs/2507.01701) - paper; sources: 2
- [Exploring Large Language Model based Intelligent Agents: Definitions, Methods, and Prospects](https://arxiv.org/abs/2401.03428) - paper [survey]
- [Federation of Agents: A Semantics-Aware Communication Fabric for Large-Scale Agentic AI](https://arxiv.org/abs/2509.20175) - paper
- [FEDERATION OVER TEXT: INSIGHT SHARING FOR MULTI-AGENT REASONING](https://arxiv.org/abs/2604.16778) - paper
- [Fetch.ai: An Architecture for Modern Multi-Agent Systems](https://www.arxiv.org/abs/2510.18699) - paper
- [FLOWAGENT: Achieving Compliance and Flexibility for Workflow Agents](https://arxiv.org/abs/2502.14345) - paper
- [FlowReasoner: Reinforcing Query-Level Meta-Agents](https://arxiv.org/abs/2504.15257) - paper; sources: 3
- [From Code Foundation Models to Agents and Applications: A Practical Guide to Code Intelligence](https://arxiv.org/abs/2511.18538v1) - paper [survey]; sources: 2
- [From Conversation to Orchestration: HCI Challenges and Opportunities in Interactive Multi-Agentic Systems](https://arxiv.org/abs/2506.20091) - paper
- [From Craft to Constitution: A Governance-First Paradigm for Principled Agent Engineering](https://www.arxiv.org/abs/2510.13857) - paper
- [From Digital Distrust to Codified Honesty: Experimental Evidence on Generative AI in Credence Goods Markets](https://arxiv.org/abs/2509.06069) - paper
- [From LLM Reasoning to Autonomous AI Agents: A Comprehensive Review](https://arxiv.org/abs/2504.19678) - paper [survey]
- [From Static Templates to Dynamic Runtime Graphs: A Survey of Workflow Optimization for LLM Agents](https://arxiv.org/abs/2603.22386) - paper [survey]
- [FS-Researcher: Test-Time Scaling for Long-Horizon Research Tasks with File-System-Based Agents](https://arxiv.org/abs/2602.01566) - paper
- [Future of Work with AI Agents: Auditing Automation and Augmentation Potential across the U.S. Workforce](https://arxiv.org/abs/2506.06576) - paper [recommended]
- [GEMS: Agent-Native Multimodal Generation with Memory and Skills](https://arxiv.org/abs/2603.28088) - paper
- [Generalizability of Large Language Model-Based Agents: A Comprehensive Survey](https://arxiv.org/abs/2509.16330) - paper [survey]
- [Generative to Agentic AI: Survey, Conceptualization, and Challenges](https://arxiv.org/abs/2504.18875) - paper [survey]
- [Graphs Meet AI Agents: Taxonomy, Progress, and Future Opportunities](https://arxiv.org/abs/2506.18019) - paper [survey]
- [Gödel Agent: A Self-Referential Agent Framework for Recursive Self-Improvement](https://arxiv.org/abs/2410.04444) - paper; sources: 2
- [HADA: Human-AI Agent Decision Alignment Architecture](https://arxiv.org/abs/2506.04253) - paper
- [HAI-Eval: Measuring Human-AI Synergy in Collaborative Coding](https://arxiv.org/abs/2512.04111v1) - paper; sources: 2
- [How AI Impacts Skill Formation](https://arxiv.org/abs/2601.20245) - paper
- [How Far Are We From AGI?](https://arxiv.org/abs/2405.10313) - paper [survey]
- [Hugginggpt: Solving ai tasks with chat-gpt and its friends in huggingface](https://arxiv.org/abs/2303.17580) - paper
- [Human-Centered LLM-Agent User Interface: A Position Paper](https://arxiv.org/abs/2405.13050) - paper
- [Illuminating LLM Coding Agents: Visual Analytics for Deeper Understanding and Enhancement](https://arxiv.org/abs/2508.12555) - paper
- [Improving Language Agents through BREW](https://arxiv.org/abs/2511.20297v1) - paper; sources: 3
- [Inefficiencies of Meta Agents for Agent Design](https://arxiv.org/abs/2510.06711) - paper; sources: 3
- [Infant Agent: A Tool-Integrated, Logic-Driven Agent with Cost-Effective API Usage](https://arxiv.org/abs/2411.01114) - paper
- [Intelligent Agents with Emotional Intelligence: Current Trends, Challenges, and Future Prospects](https://arxiv.org/abs/2511.20657v1) - paper [survey]
- [JoyAgents-R1: Joint Evolution Dynamics for Versatile Multi-LLM Agents with Reinforcement Learning](https://arxiv.org/abs/2506.19846) - paper; sources: 2
- [Language Model Teams as Distributed Systems](https://arxiv.org/abs/2603.12229) - paper
- [Large Language Model Agent: A Survey on Methodology, Applications and Challenges](https://arxiv.org/abs/2503.21460) - paper [survey]
- [Large language models for artificial general intelligence (AGI): A survey of foundational principles and approaches](https://arxiv.org/abs/2501.03151) - paper
- [Latent Collaboration in Multi-Agent Systems](https://arxiv.org/abs/2511.20639v1) - paper
- [Learning to Orchestrate Agents in Natural Language with the Conductor](https://arxiv.org/abs/2512.04388v1) - paper
- [Let It Flow: Agentic Crafting on Rock and Roll, Building the ROME Model within an Open Agentic Learning Ecosystem](https://arxiv.org/abs/2512.24873v1) - paper
- [Levels of AGI for Operationalizing Progress on the Path to AGI](https://arxiv.org/abs/2311.02462) - paper [recommended survey]
- [LLM Agents Are the Antidote to Walled Gardens](https://arxiv.org/abs/2506.23978) - paper; sources: 2
- [LLM-based Agentic Reasoning Frameworks: A Survey from Methods to Scenarios](https://arxiv.org/abs/2508.17692) - paper [survey]; sources: 3
- [LLM-based Multi-Agent Blackboard System for Information Discovery in Data Science](https://arxiv.org/abs/2510.01285) - paper; sources: 2
- [LLMs Meet Multimodal Generation and Editing: A Survey](https://arxiv.org/abs/2405.19334) - paper [survey]
- [Magentic Marketplace: An Open-Source Environment for Studying Agentic Markets](https://arxiv.org/abs/2510.25779) - paper; sources: 2
- [Magentic-One: A Generalist Multi-Agent System for Solving Complex Tasks](https://arxiv.org/abs/2411.04468) - paper; sources: 2
- [Making Sense of AI Agents Hype: Adoption, Architectures, and Takeaways from Practitioners](https://arxiv.org/abs/2604.00189) - paper
- [MAS^2: Self-Generative, Self-Configuring, Self-Rectifying Multi-Agent Systems](https://arxiv.org/abs/2509.24323) - paper; sources: 4
- [MegaAgent: A Practical Framework for Autonomous Cooperation in Large-Scale LLM Agent Systems](https://arxiv.org/abs/2408.09955) - paper; sources: 2
- [MetaAgent: Automatically Constructing Multi-Agent Systems Based on Finite State Machines](https://arxiv.org/abs/2507.22606) - paper
- [Metacognition for Unknown Situations and Environments (MUSE)](https://arxiv.org/abs/2411.13537) - paper
- [MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework](https://arxiv.org/abs/2308.00352) - paper; sources: 2
- [Monitoring Monitorability](https://arxiv.org/abs/2512.18311v1) - paper
- [MOSS: Enabling Code-Driven Evolution and Context Management for AI Agents](https://arxiv.org/abs/2409.16120) - paper; sources: 2
- [Multi-agent Architecture Search via Agentic Supernet](https://arxiv.org/abs/2502.04180) - paper; sources: 2
- [Multi-Agent Collaboration via Evolving Orchestration](https://www.arxiv.org/abs/2505.19591) - paper; sources: 3
- [Multi-Agent Design: Optimizing Agents with Better Prompts and Topologies](https://arxiv.org/abs/2502.02533) - paper
- [OAgents: An Empirical Study of Building Effective Agents](https://www.arxiv.org/abs/2506.15741) - paper
- [On the Dynamics of Multi-Agent LLM Communities Driven by Value Diversity](https://arxiv.org/abs/2512.10665) - paper
- [Open-Endedness is Essential for Artificial Superhuman Intelligence](https://arxiv.org/abs/2406.04268) - paper
- [OpenAgents: An Open Platform for Language Agents in the Wild](https://arxiv.org/abs/2310.10634) - paper
- [OpenAGI: When llm meets domain experts](https://arxiv.org/abs/2304.04370) - paper
- [Optimizing Sequential Multi-Step Tasks with Parallel LLM Agents](https://arxiv.org/abs/2507.08944) - paper
- [Orchestrating Agents and Data for Enterprise: A Blueprint Architecture for Compound AI](https://arxiv.org/abs/2504.08148) - paper
- [Orchestrator: Active Inference for Multi-Agent Systems in Long-Horizon Tasks](https://arxiv.org/abs/2509.05651) - paper; sources: 2
- [Perspectra: Choosing Your Experts Enhances Critical Thinking in Multi-Agent Research Ideation](https://arxiv.org/abs/2509.20553) - paper
- [PLAN-AND-ACT: Improving Planning of Agents for Long-Horizon Tasks](https://arxiv.org/abs/2503.09572) - paper
- [PoAct: Policy and Action Dual-Control Agent for Generalized Applications](https://arxiv.org/abs/2501.07054) - paper
- [Position: Foundation Agents as the Paradigm Shift for Decision Making](https://arxiv.org/abs/2405.17009) - paper [survey]
- [PRACT: Optimizing Principled Reasoning and Acting of LLM Agent](https://arxiv.org/abs/2410.18528) - paper
- [Practical Considerations for Agentic LLM Systems](https://arxiv.org/abs/2412.04093) - paper
- [Practices for Governing Agentic AI Systems](https://openai.com/index/practices-for-governing-agentic-ai-systems/) - resource [recommended survey]
- [PreAct: Predicting Future in ReAct Enhances Agent’s Planning Ability](https://arxiv.org/abs/2402.11534) - paper
- [ProactiveVA: Proactive Visual Analytics with LLM-Based UI Agent](https://www.arxiv.org/abs/2507.18165) - paper
- [ProAgentBench: Evaluating LLM Agents for Proactive Assistance with Real-World Data](https://arxiv.org/abs/2602.04482) - paper [benchmark]
- [Recursive Multi-Agent Systems](https://arxiv.org/abs/2604.25917) - paper
- [Rethinking Testing for LLM Applications: Characteristics, Challenges, and a Lightweight Interaction Protocol](https://arxiv.org/abs/2508.20737) - paper
- [Rethinking the Value of Multi-Agent Workflow: A Strong Single Agent Baseline](https://arxiv.org/abs/2601.12307v1) - paper
- [Sculptor: Empowering LLMs with Cognitive Agency via Active Context Management](https://arxiv.org/abs/2508.04664) - paper
- [SemaClaw: A Step Towards General-Purpose Personal AI Agents through Harness Engineering](https://arxiv.org/abs/2604.11548) - paper; sources: 2
- [SHAPR: Operationalising Human–AI Collaborative Research Through Structured Knowledge Generation](https://arxiv.org/abs/2602.12443) - paper; sources: 2
- [SIMURA: Towards General Goal-Oriented Agent via Simulative Reasoning Architecture with LLM-Based World Model](https://arxiv.org/abs/2507.23773) - paper
- [Solving Context Window Overflow in AI Agents](https://www.arxiv.org/abs/2511.22729) - paper
- [SOP-Agent: Empower General Purpose AI Agent with Domain-Specific SOPs](https://arxiv.org/abs/2501.09316) - paper
- [Specifications: The missing link to making the development of LLM systems an engineering discipline](https://arxiv.org/abs/2412.05299) - paper
- [Survey on Large Language Model-Enhanced Reinforcement Learning: Concept, Taxonomy, and Methods](https://arxiv.org/abs/2404.00282) - paper [survey]
- [SwarmAgentic: Towards Fully Automated Agentic System Generation via Swarm Intelligence](https://arxiv.org/abs/2506.15672) - paper; sources: 2
- [Synergizing Logical Reasoning, Knowledge Management and Collaboration in Multi-Agent LLM System](https://arxiv.org/abs/2507.02170) - paper
- [TalkToAgent: A Human-centric Explanation of Reinforcement Learning Agents with Large Language Models](https://arxiv.org/abs/2509.04809) - paper
- [TaskWeaver: A Code-First Agent Framework](https://arxiv.org/abs/2311.17541) - paper
- [Terminal Agents Suffice for Enterprise Automation](https://arxiv.org/abs/2604.00073) - paper
- [The Art of Tool Interface Design](https://arxiv.org/abs/2503.21036) - paper
- [The Era of Agentic Organization: Learning to Organize with Language Models](https://arxiv.org/abs/2510.26658) - paper; sources: 2
- [The FM Agent](https://arxiv.org/abs/2510.26144v1) - paper; sources: 3
- [The Prompt Report: A Systematic Survey of Prompting Techniques](https://arxiv.org/abs/2406.06608) - paper [survey]
- [The Real Barrier to LLM Agent Usability is Agentic ROI](https://www.arxiv.org/abs/2505.17767) - paper; sources: 2
- [The Rise and Potential of Large Language Model Based Agents: A Survey](https://arxiv.org/abs/2309.07864) - paper [survey]
- [Time-Scaling Is What Agents Need Now](https://arxiv.org/abs/2601.02714) - paper; sources: 3
- [Toward Super Agent System with Hybrid AI Router](https://arxiv.org/abs/2504.10519) - paper; sources: 2
- [Towards Artificial Intelligence Research Assistant for Expert-Involved Learning](https://arxiv.org/abs/2505.04638) - paper; sources: 2
- [Towards better Human-Agent Alignment: Assessing Task Utility in LLM-Powered Applications](https://arxiv.org/abs/2402.09015) - paper
- [Transforming Agency. On the mode of existence of Large Language Models](https://arxiv.org/abs/2407.10735) - paper
- [Triadic Fusion of Cognitive, Functional, and Causal Dimensions for Explainable LLMs: The TAXAL Framework](https://www.arxiv.org/abs/2509.05199) - paper
- [TUMIX: Multi-Agent Test-Time Scaling with Tool-Use Mixture](https://arxiv.org/abs/2510.01279) - paper; sources: 2
- [VipAct: Visual-Perception Enhancement via Specialized VLM Agent Collaboration and Tool-use](https://arxiv.org/abs/2410.16400) - paper
- [Virtual Agent Economies](https://arxiv.org/abs/2509.10147) - paper
- [Weak-for-Strong:Training Weak Meta-Agent to Harness Strong Executors](https://arxiv.org/abs/2504.04785) - paper; sources: 2
- [What Do LLM Agents Do When Left Alone? Evidence of Spontaneous Meta-Cognitive Patterns](https://arxiv.org/abs/2509.21224) - paper
- [What Limits Agentic Systems Efficiency?](https://www.arxiv.org/abs/2510.16276) - paper
- [When ‘Better’ Prompts Hurt: Evaluation-Driven Iteration for LLM Applications](https://arxiv.org/abs/2601.22025v1) - paper
- [Where LLM Agents Fail and How They Can Learn From Failures](https://arxiv.org/abs/2509.25370) - paper; sources: 2
- [WorkTeam: Constructing Workflows from Natural Language with Multi-Agents](https://arxiv.org/abs/2503.22473) - paper
- [xLAM: A Family of Large Action Models to Empower AI Agent Systems](https://arxiv.org/abs/2409.03215) - paper

</details>

<details>
<summary><strong>Capability: Environment</strong> - `capability-papers/environment.md` - 32 links (32 papers, 0 resources)</summary>

- [Agent World Model: Infinity Synthetic Environments for Agentic Reinforcement Learning](https://arxiv.org/abs/2602.10090) - paper
- [Agentic Harness Engineering: Observability-Driven Automatic Evolution of Coding-Agent Harnesses](https://arxiv.org/abs/2604.25850) - paper
- [Aligning Agentic World Models via Knowledgeable Experience Learning](https://arxiv.org/abs/2601.13247v1) - paper
- [Assessing model error in counterfactual worlds](https://www.arxiv.org/abs/2512.00836) - paper
- [AutoHarness: improving LLM agents by automatically synthesizing a code harness](https://arxiv.org/abs/2603.03329) - paper
- [Better World Models Can Lead to Better Post-Training Performance](https://arxiv.org/abs/2512.03400) - paper
- [Beyond Generative AI: World Models for Clinical Prediction, Counterfactuals, and Planning](https://arxiv.org/abs/2511.16333) - paper
- [Beyond World Models: Rethinking Understanding in AI Models](https://arxiv.org/abs/2511.12239) - paper
- [ClawEnvKit: Automatic Environment Generation for Claw-Like Agents](https://arxiv.org/abs/2604.18543) - paper
- [Cortex 2.0: Grounding World Models in Real-World Industrial Deployment](https://arxiv.org/abs/2604.20246) - paper
- [Current Agents Fail to Leverage World Model as Tool for Foresight](https://arxiv.org/abs/2601.03905v2) - paper
- [Environment Maps: Structured Environmental Representations for Long-Horizon Agents](https://arxiv.org/abs/2603.23610) - paper
- [Externalization in LLM Agents: A Unified Review of Memory, Skills, Protocols and Harness Engineering](https://arxiv.org/abs/2604.08224) - paper [survey]
- [From Pixels to Digital Agents: An Empirical Study on the Taxonomy and Technological Trends of Reinforcement Learning Environments](https://arxiv.org/abs/2603.23964) - paper [survey]
- [From Word to World: Can Large Language Models be Implicit Text-based World Models?](https://arxiv.org/abs/2512.18832v1) - paper; sources: 2
- [Generative World Renderer](https://arxiv.org/abs/2604.02329) - paper
- [Imagine-then-Plan: Agent Learning from Adaptive Lookahead with World Models](https://arxiv.org/abs/2601.08955v1) - paper; sources: 3
- [Learning Latent Action World Models In The Wild](https://arxiv.org/abs/2601.05230) - paper
- [Meta-Harness: End-to-End Optimization of Model Harnesses](https://arxiv.org/abs/2603.28052) - paper
- [Natural-Language Agent Harnesses](https://arxiv.org/abs/2603.25723) - paper
- [Neural Computers](https://arxiv.org/abs/2604.06425) - paper
- [Nex-N1: Agentic Models Trained via a Unified Ecosystem for Large-Scale Environment Construction](https://arxiv.org/abs/2512.04987v1) - paper
- [Omni-WorldBench: Towards a Comprehensive Interaction-Centric Evaluation for World Models](https://arxiv.org/abs/2603.22212) - paper [benchmark]
- [On Memory: A comparison of memory mechanisms in world models](https://arxiv.org/abs/2512.06983) - paper; sources: 2
- [OpenWorldLib: A Unified Codebase and Definition of Advanced World Models](https://arxiv.org/abs/2604.04707) - paper
- [Toward Agentic Environments: GenAI and the Convergence of AI, Sustainability, and Human-Centric Spaces](https://arxiv.org/abs/2512.15787) - paper
- [Training Agents Inside of Scalable World Models](https://arxiv.org/abs/2509.24527) - paper
- [Web World Models](https://arxiv.org/abs/2512.23676) - paper
- [What Do LLMAgents Know About Their World? Task2Quiz: A Paradigm for Studying Environment Understanding](https://arxiv.org/abs/2601.09503v1) - paper
- [Why AI systems don’t learn and what to do about it: Lessons on autonomous learning from cognitive science](https://arxiv.org/abs/2603.15381) - paper
- [World Craft: Agentic Framework to Create Visualizable Worlds via Text](https://arxiv.org/abs/2601.09150v1) - paper
- [World Models as an Intermediary between Agents and the Real World](https://arxiv.org/abs/2602.00785) - paper

</details>

<details>
<summary><strong>Capability: Evaluation</strong> - `capability-papers/evaluation.md` - 67 links (66 papers, 1 resources)</summary>

- [$OneMillion-Bench: How Far are Language Agents from Human Experts?](https://arxiv.org/abs/2603.07980) - paper [benchmark]
- [A Survey of Useful LLM Evaluation](https://arxiv.org/abs/2406.00936) - paper [survey]
- [A Survey on Evaluation of Multimodal Large Language Models](https://arxiv.org/abs/2408.15769) - paper [survey]
- [Active Evaluation of General Agents: Problem Definition and Comparison of Baseline Algorithms](https://arxiv.org/abs/2601.07651v1) - paper
- [Agent-RewardBench: Towards a Unified Benchmark for Reward Modeling across Perception, Planning, and Safety in Real-World Multimodal Agents](https://arxiv.org/abs/2506.21252) - paper [benchmark]
- [AgentArch: A Comprehensive Benchmark to Evaluate Agent Architectures in Enterprise](https://www.arxiv.org/abs/2509.10769) - paper [benchmark]
- [AgentBench: Evaluating LLMs as Agents](https://arxiv.org/abs/2308.03688) - paper [benchmark]
- [AgentBoard: An Analytical Evaluation Board of Multi-turn LLM Agents](https://arxiv.org/abs/2401.13178) - paper [benchmark]
- [AgentIF-OneDay: A Task-level Instruction-Following Benchmark for General AI Agents in Daily Scenarios](https://arxiv.org/abs/2601.20613v1) - paper [benchmark]
- [AGENTIF: Benchmarking Instruction Following of Large Language Models in Agentic Scenarios](https://arxiv.org/abs/2505.16944) - paper [benchmark]; sources: 2
- [AgentLens: Visual Analysis for Agent Behaviors in LLM-based Autonomous Systems](https://arxiv.org/abs/2402.08995) - paper [benchmark]
- [AgentLongBench: A Controllable Long Benchmark For Long-Contexts Agents via Environment Rollouts](https://arxiv.org/abs/2601.20730v2) - paper [benchmark]
- [AGENTREWARDBENCH: Evaluating Automatic Evaluations of Web Agent Trajectories](https://arxiv.org/abs/2504.08942) - paper [benchmark]
- [AI Agents That Matter](https://arxiv.org/abs/2407.01502) - paper
- [AlphaEval: Evaluating Agents in Production](https://arxiv.org/abs/2604.12162) - paper [benchmark]
- [ARE: Scaling Up Agent Environments and Evaluations](http://arxiv.org/abs/2509.17158) - paper [benchmark]
- [AssertBench: A Benchmark for Evaluating Self-Assertion in Large Language Models](https://arxiv.org/abs/2506.11110) - paper [benchmark]
- [Automating Benchmark Design](https://www.arxiv.org/abs/2510.25039) - paper; sources: 2
- [BENCHAGENTS: Automated Benchmark Creation with Agent Interaction](https://arxiv.org/abs/2410.22584) - paper [benchmark]
- [Benchmark Test-Time Scaling of General LLM Agents](https://arxiv.org/abs/2602.18998) - paper [benchmark]
- [Benchmarking LLMs’ Swarm intelligence](https://www.arxiv.org/abs/2505.04364) - paper [benchmark]; sources: 2
- [CLEAR: Error Analysis via LLM-as-a-Judge Made Easy](https://arxiv.org/abs/2507.18392) - paper [benchmark]; sources: 2
- [Do Large Language Models Know What They Are Capable Of?](https://arxiv.org/abs/2512.24661v1) - paper
- [Efficient Agents: Building Effective Agents While Reducing Cost](https://www.arxiv.org/abs/2508.02694) - paper
- [EscapeBench: Pushing Language Models to Think Outside the Box](https://arxiv.org/abs/2412.13549) - paper [benchmark]
- [Evaluating Language-Model Agents on Realistic Autonomous Tasks](https://arxiv.org/abs/2312.11671) - paper [benchmark]
- [Evaluating LLM-based Agents for Multi-Turn Conversations: A Survey](https://arxiv.org/abs/2503.22458) - paper [survey]
- [Evaluating World Models with LLM for Decision Making](https://arxiv.org/abs/2411.08794) - paper
- [Evaluation and Benchmarking of LLM Agents: A Survey](https://arxiv.org/abs/2507.21504) - paper [benchmark]
- [Evaluation of OpenAI o1: Opportunities and Challenges of AGI](https://arxiv.org/abs/2409.18486) - paper [benchmark]
- [Exploring Autonomous Agents: A Closer Look at Why They Fail When Completing Tasks](https://arxiv.org/abs/2508.13143) - paper
- [Exploring Prosocial Irrationality for LLM Agents: A Social Cognition View](https://arxiv.org/abs/2405.14744) - paper [benchmark]
- [FutureX: An Advanced Live Benchmark for LLM Agents in Future Prediction](https://arxiv.org/abs/2508.11987) - paper [benchmark]
- [Gaia2: Benchmarking LLM Agents on Dynamic and Asynchronous Environments](https://arxiv.org/abs/2602.11964) - paper [benchmark]
- [GAIA: A Benchmark for General AI Assistants](https://arxiv.org/abs/2311.12983) - paper [benchmark]
- [GDPval: Evaluating AI Model Performance on Real-World Economically Valuable Tasks](https://openai.com/index/gdpval/) - resource [benchmark]
- [Hallucination of Multimodal Large Language Models: A Survey](https://arxiv.org/abs/2404.18930) - paper [survey]
- [Holistic Agent Leaderboard: The Missing Infrastructure for AI Agent Evaluation](https://arxiv.org/abs/2510.11977) - paper [benchmark]; sources: 2
- [How are AI agents used? Evidence from 177,000 MCP tools](https://arxiv.org/abs/2603.23802) - paper
- [How Can Input Reformulation Improve Tool Usage Accuracy in a Complex Dynamic Environment? A Study on τ-bench](https://arxiv.org/abs/2508.20931) - paper; sources: 2
- [HumanAgencyBench: Scalable Evaluation of Human Agency Support in AI Assistants](https://arxiv.org/abs/2509.08494) - paper [benchmark]
- [JADE: Expert-Grounded Dynamic Evaluation for Open-Ended Professional Tasks](https://arxiv.org/abs/2602.06486) - paper [benchmark]
- [JudgeAgent: Dynamically Evaluate LLMs with Agent-as-Interviewer](https://arxiv.org/abs/2509.02097) - paper
- [LiveClawBench: Benchmarking LLM Agents on Complex, Real-World Assistant Tasks](https://arxiv.org/abs/2604.13072) - paper [benchmark]
- [MAgIC: Investigation of Large Language Model Powered Multi-Agent in Cognition, Adaptability, Rationality and Collaboration](https://arxiv.org/abs/2311.08562) - paper [benchmark]
- [ManagerBench: Evaluating the Safety-Pragmatism Trade-off in Autonomous LLMs](https://arxiv.org/abs/2510.00857) - paper [benchmark]
- [MCPEval: Automatic MCP-based Deep Evaluation for AI Agent Models](https://arxiv.org/abs/2507.12806) - paper [benchmark]; sources: 2
- [Measuring AI Ability to Complete Long Tasks](https://arxiv.org/abs/2503.14499) - paper [benchmark]
- [MISR: Measuring Instrumental Self-Reasoning in Frontier Models](https://arxiv.org/abs/2412.03904) - paper
- [MMAU: A Holistic Benchmark of Agent Capabilities Across Diverse Domains](https://arxiv.org/abs/2407.18961) - paper [recommended benchmark]
- [On Path to Multimodal Generalist: General-Level and General-Bench](https://arxiv.org/abs/2505.04620) - paper [benchmark]
- [Rationality Check! Benchmarking the Rationality of Large Language Models](https://arxiv.org/abs/2509.14546) - paper [benchmark]
- [RuleArena: A Benchmark for Rule-Guided Reasoning with LLMs in Real-World Scenarios](https://arxiv.org/abs/2412.08972) - paper [benchmark]
- [Scaling Laws for Economic Productivity:Experimental Evidence in LLM-Assisted Consulting, Data Analyst, and Management Tasks](https://arxiv.org/abs/2512.21316v1) - paper
- [Sentient Agent as a Judge: Evaluating Higher-Order Social Cognition in Large Language Models](https://arxiv.org/abs/2505.02847) - paper [benchmark]
- [SmartPlay: A Benchmark for LLMs as Intelligent Agents](https://arxiv.org/abs/2310.01557) - paper [benchmark]
- [Survey on Evaluation of LLM-based Agents](https://arxiv.org/abs/2503.16416) - paper [survey]
- [The AdoptionandUsageof AIAgents: Early EvidencefromPerplexity∗](https://arxiv.org/abs/2512.07828v2) - paper
- [The BiGGen Bench: A Principled Benchmark for Fine-grained Evaluation of Language Models with Language Models](https://arxiv.org/abs/2406.05761) - paper [benchmark]
- [The Hierarchy of Agentic Capabilities: Evaluating Frontier Models on Realistic RL Environments](https://arxiv.org/abs/2601.09032v1) - paper
- [The Imperative of Conversation Analysis in the Era of LLMs: A Survey of Tasks, Techniques, and Trends](https://arxiv.org/abs/2409.14195) - paper [survey]
- [TheAgentCompany: Benchmarking LLM Agents on Consequential Real World Tasks](https://arxiv.org/abs/2412.14161) - paper [benchmark]
- [UQ: Assessing Language Models on Unsolved Questions](https://arxiv.org/abs/2508.17580) - paper [benchmark]
- [UserBench: An Interactive Gym Environment for User-Centric Agents](https://arxiv.org/abs/2507.22034) - paper [benchmark]
- [VisualAgentBench: Towards Large Multimodal Models as Visual Foundation Agents](https://arxiv.org/abs/2408.06327) - paper [benchmark]
- [Writing as a testbed for open ended agents](https://arxiv.org/abs/2503.19711) - paper [benchmark]
- [WritingBench: A Comprehensive Benchmark for Generative Writing](https://arxiv.org/abs/2503.05244) - paper [benchmark]

</details>

<details>
<summary><strong>Capability: Ideation</strong> - `capability-papers/ideation.md` - 24 links (24 papers, 0 resources)</summary>

- [Agent Ideate: A Framework for Product Idea Generation from Patents Using Agentic AI](https://arxiv.org/abs/2507.01717) - paper; sources: 2
- [Can LLMs Identify Tax Abuse?](https://www.arxiv.org/abs/2508.20097) - paper
- [Collective Critics for Creative Story Generation](https://arxiv.org/abs/2410.02428) - paper
- [Combinatorial Creativity: A New Frontier in Generalization Abilities](https://arxiv.org/abs/2509.21043v4) - paper
- [CreAgentive: An Agent Workflow Driven Multi-Category Creative Generation Engine](https://arxiv.org/abs/2509.26461) - paper
- [CREATE: Testing LLMs for Associative Creativity](https://arxiv.org/abs/2603.09970) - paper
- [CreativityPrism: A Holistic Benchmark for Large Language Model Creativity](https://arxiv.org/abs/2510.20091v1) - paper
- [CRESOWLVE: Benchmarking Creative Problem-Solving Over Real-World Knowledge On the Creativity of AI Agents](https://arxiv.org/abs/2604.03374) - paper [benchmark]
- [Deep Ideation: Designing LLM Agents to Generate Novel Research Ideas on Scientific Concept Network](https://arxiv.org/abs/2511.02238v1) - paper
- [Directional Alignment and Narrative Agency in Human–LLM Co-Writing](https://arxiv.org/abs/2604.23676) - paper
- [Discovering Differences in Strategic Behavior Between Humans and LLMs](https://arxiv.org/abs/2602.10324) - paper; sources: 2
- [Divergent-Convergent Thinking in Large Language Models for Creative Problem Generation](https://arxiv.org/abs/2512.23601v1) - paper
- [Evaluating Generalization Capabilities of LLM-Based Agents in Mixed-Motive Scenarios Using Concordia](https://arxiv.org/abs/2512.03318v1) - paper
- [Evolve to Inspire: Novelty Search for Diverse Image Generation](https://arxiv.org/abs/2511.00686v1) - paper
- [FlexMind: Supporting Deeper Creative Thinking with LLMs](https://arxiv.org/abs/2509.21685v2) - paper
- [Heaven-Sent or Hell-Bent? Benchmarking the Intelligence and Defectiveness of LLM Hallucinations](https://www.arxiv.org/abs/2512.21635) - paper
- [InnoGym: Benchmarking the Innovation Potential of AI Agents](https://arxiv.org/abs/2512.01822v1) - paper [benchmark]
- [Language Models Do Not Follow Occam’s Razor: A Benchmark for Inductive and Abductive Reasoning](https://arxiv.org/abs/2509.03345) - paper; sources: 2
- [LLMs as Strategic Actors: Behavioral Alignment, Risk Calibration, and Argumentation Framing in Geopolitical Simulations](https://arxiv.org/abs/2603.02128) - paper
- [ODYSSEYARENA: Benchmarking Large Language Models For Long-Horizon, Active and Inductive Interactions](https://arxiv.org/abs/2602.05843) - paper [benchmark]; sources: 2
- [Oogiri-Master: Benchmarking Humor Understanding via Oogiri](https://arxiv.org/abs/2512.21494) - paper
- [Tackling One Health Risks: How Large Language Models are leveraged for Risk Negotiation and Consensus-building](https://arxiv.org/abs/2509.09906) - paper; sources: 2
- [Toward Systems Foundations for Agentic Exploration](https://arxiv.org/abs/2510.05556) - paper
- [Wiring the ‘Why’: A Unified Taxonomy and Survey of Abductive Reasoning in LLMs](https://arxiv.org/abs/2604.08016) - paper [survey]

</details>

<details>
<summary><strong>Capability: Knowledge</strong> - `capability-papers/knowledge.md` - 8 links (8 papers, 0 resources)</summary>

- [A survey of knowledge organization systems of research fields: Resources and challenges](https://arxiv.org/abs/2409.04432) - paper
- [Development of Ontological Knowledge Bases by Leveraging Large Language Models](https://arxiv.org/abs/2601.10436) - paper
- [From Prompt to Graph: Comparing LLM-Based Information Extraction Strategies in Domain-Specific Ontology Development](https://arxiv.org/abs/2602.00699) - paper
- [Generative Ontology: When Structured Knowledge Learns to Create](https://arxiv.org/abs/2602.05636) - paper
- [Integrating Graphs, Large Language Models, and Agents: Reasoning and Retrieval](https://arxiv.org/abs/2604.15951) - paper
- [LARGE CAUSAL MODELS FROM LARGE LANGUAGE MODELS](https://arxiv.org/abs/2512.07796) - paper
- [LLM-Driven Ontology Construction for Enterprise Knowledge Graphs](https://arxiv.org/abs/2602.01276) - paper
- [RepoDoc: A Knowledge Graph-Based Framework to Automatic Documentation Generation and Incremental Updates](https://arxiv.org/abs/2604.26523v1) - paper; sources: 2

</details>

<details>
<summary><strong>Capability: Learning</strong> - `capability-papers/learning.md` - 93 links (92 papers, 1 resources)</summary>

- [A Comprehensive Survey on Reinforcement Learning-based Agentic Search: Foundations, Roles, Optimizations, Evaluations, and Applications](https://arxiv.org/abs/2510.16724) - paper [survey]; sources: 2
- [A Subgoal-driven Framework for Improving Long-Horizon LLM Agents](https://arxiv.org/abs/2603.19685) - paper; sources: 2
- [A Survey on Vision-Language-Action Models: An Action Tokenization Perspective](https://arxiv.org/abs/2507.01925) - paper [survey]
- [Advanced Tool Learning and Selection System (ATLASS): A Closed-Loop Framework Using LLM](https://arxiv.org/abs/2503.12434) - paper; sources: 2
- [Agent Data Protocol: Unifying Datasets for Diverse, Effective Fine-tuning of LLM Agents](https://arxiv.org/abs/2510.24702) - paper
- [Agent Learning via Early Experience](https://arxiv.org/abs/2510.08558) - paper; sources: 2
- [Agent Lumos: Unified and Modular Training for Open-Source Language Agents](https://arxiv.org/abs/2311.05657) - paper
- [Agent-FLAN: Designing Data and Methods of Effective Agent Tuning for Large Language Models](https://arxiv.org/abs/2403.12881) - paper
- [Agent-R: Training Language Model Agents to Reflect via Iterative Self-Training](https://arxiv.org/abs/2501.11425) - paper
- [Agent0: Unleashing Self-Evolving Agents from Zero Data via Tool-Integrated Reasoning](https://arxiv.org/abs/2511.16043v1) - paper; sources: 7
- [AgentBank: Towards Generalized LLM Agents via Fine-Tuning on 50000+ Interaction Trajectories](https://arxiv.org/abs/2410.07706) - paper
- [AgentCPM-Explore: Realizing Long-Horizon Deep Exploration for Edge-Scale Agents](https://arxiv.org/abs/2602.06485) - paper
- [AgentGym-RL:Training LLM Agents for Long-Horizon Decision Making through Multi-Turn Reinforcement Learning](https://arxiv.org/abs/2509.08755) - paper
- [Agentic Critical Training](https://arxiv.org/abs/2603.08706) - paper
- [Agentic Reinforced Policy Optimization](https://arxiv.org/abs/2507.19849) - paper
- [AgentOhana: Design Unified Data and Training Pipeline for Effective Agent Learning](https://arxiv.org/abs/2402.15506) - paper
- [AgentRefine: Enhancing Agent Generalization through Refinement Tuning](https://arxiv.org/abs/2501.01702) - paper
- [AgentTuning: Enabling Generalized Agent Abilities for LLMs](https://arxiv.org/abs/2310.12823) - paper
- [APIGen-MT: Agentic PIpeline for Multi-Turn Data Generation via Simulated Agent-Human Interplay](https://arxiv.org/abs/2504.03601) - paper
- [ATLAS: Agent Tuning via Learning Critical Steps](https://arxiv.org/abs/2503.02197) - paper
- [AutoEnv: Automated Environments for Measuring Cross-Environment Agent Learning](https://arxiv.org/abs/2511.19304v1) - paper
- [Bridging the Capability Gap: Harmonizing Multi-Agent Systems via Joint Alignment Tuning](https://arxiv.org/abs/2509.09629) - paper
- [CAMPHOR: Collaborative Agents for Multi-input Planning and High-Order Reasoning On Device](https://arxiv.org/abs/2410.09407) - paper
- [Chain-of-Agents: End-to-End Agent Foundation Models via Multi-Agent Distillation and Agentic RL](https://www.arxiv.org/abs/2508.13167) - paper
- [CoEvolve: Training LLM Agents via Agent-Data Mutual Evolution](https://arxiv.org/abs/2604.15840) - paper
- [Command A: An Enterprise-Ready Large Language Model](https://arxiv.org/abs/2504.00698) - paper
- [Deep Self-Evolving Reasoning](https://arxiv.org/abs/2510.17498) - paper; sources: 3
- [Demystifying Reinforcement Learning for Long-Horizon Tool-Using Agents: A Comprehensive Recipe](https://arxiv.org/abs/2603.21972) - paper
- [Distilling LLM Agent into Small Models with Retrieval and Code Tools](https://www.arxiv.org/abs/2505.17612) - paper
- [Don’t Just Fine-tune the Agent, Tune the Environment](https://arxiv.org/abs/2510.10197) - paper; sources: 2
- [EvolveR: Self-Evolving LLM Agents through an Experience-Driven Lifecycle](https://www.arxiv.org/abs/2510.16079) - paper; sources: 2
- [Experiential Reinforcement Learning](https://arxiv.org/abs/2602.13949) - paper
- [Exploring Expert Failures Improves LLM Agent Tuning](https://arxiv.org/abs/2504.13145) - paper; sources: 2
- [FireAct: Toward Language Agent Fine-tuning](https://arxiv.org/abs/2310.05915) - paper
- [From AI Assistant to AI Scientist: Autonomous Discovery of LLM-RL Algorithms with LLM Agents](https://arxiv.org/abs/2603.23951) - paper
- [GEM: A Gym for Agentic LLMs](https://arxiv.org/abs/2510.01051) - paper
- [Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing](https://arxiv.org/abs/2602.04837) - paper; sources: 2
- [Harnessing Uncertainty: Entropy-Modulated Policy Gradients for Long-Horizon LLM Agents](https://arxiv.org/abs/2509.09265) - paper
- [HUSKY: A Unified, Open-Source Language Agent for Multi-Step Reasoning](https://arxiv.org/abs/2406.06469) - paper
- [In-the-Flow Agentic System Optimization for Effective Planning and Tool Use](https://arxiv.org/abs/2510.05592) - paper
- [Iterative Trajectory Exploration for Multimodal Agents](https://arxiv.org/abs/2504.21561) - paper; sources: 2
- [Knowledge is Not Enough: Injecting RL Skills for Continual Adaptation](https://arxiv.org/abs/2601.11258v1) - paper
- [Knowledge Mechanisms in Large Language Models: A Survey and Perspective](https://arxiv.org/abs/2407.15017) - paper [recommended]
- [L0: Reinforcement Learning to Become General Agents](https://arxiv.org/abs/2506.23667) - paper
- [Large Action Models: From Inception to Implementation](https://arxiv.org/abs/2412.10047) - paper
- [Learn to Memorize: Optimizing LLM-based Agents with Adaptive Memory Framework](https://arxiv.org/abs/2508.16629) - paper; sources: 3
- [Learn-by-interact: A Data-Centric Framework for Self-Adaptive Agents in Realistic Environments](https://arxiv.org/abs/2501.10893) - paper
- [Learning From Failure: Integrating Negative Examples when Fine-tuning Large Language Models as Agents](https://arxiv.org/abs/2402.11651) - paper
- [Learning Personalized Agents from Human Feedback](https://arxiv.org/abs/2602.16173) - paper
- [Learning to Reason in 13 Parameters](https://arxiv.org/abs/2602.04118) - paper
- [Lemur: Harmonizing Natural Language and Code for Language Agents](https://arxiv.org/abs/2310.06830) - paper
- [LIMI: Less is More for Agency](https://arxiv.org/abs/2509.17567) - paper; sources: 2
- [LLMs are Greedy Agents: Effects of RL Fine-tuning on Decision-Making Abilities](https://arxiv.org/abs/2504.16078) - paper; sources: 2
- [MALT: Improving Reasoning with Multi-Agent LLM Training](https://arxiv.org/abs/2412.01928) - paper
- [MARFT: Multi-Agent Reinforcement Fine-Tuning](https://arxiv.org/abs/2504.16129) - paper
- [MemAgent: Reshaping Long-Context LLM with Multi-Conv RL-based Memory Agent](https://arxiv.org/abs/2507.02259) - paper; sources: 2
- [Multi-modal Agent Tuning: Building a VLM-Driven Agent for Efficient Tool Usage](https://arxiv.org/abs/2412.15606) - paper
- [Online Process Reward Learning for Agentic Reinforcement Learning](https://arxiv.org/abs/2509.19199) - paper; sources: 2
- [PivotRL: High Accuracy Agentic Post-Training at Low Compute Cost](https://arxiv.org/abs/2603.21383) - paper
- [POPE: Learning to Reason on Hard Problems via Privileged On-Policy Exploration](https://arxiv.org/abs/2601.18779) - paper; sources: 2
- [RE-Adapt: Reverse Engineered Adaptation of Large Language Models](https://arxiv.org/abs/2405.15007) - paper
- [Reasoning-Aware GRPO using Process Mining](https://arxiv.org/abs/2510.25065) - paper
- [ReMA: Learning to Meta-think for LLMs with Multi-Agent Reinforcement Learning](https://arxiv.org/abs/2503.09501) - paper
- [repo](https://github.com/lupantech/AgentFlow) - resource
- [RRO: LLM Agent Optimization Through Rising Reward Trajectories](https://arxiv.org/abs/2505.20737) - paper
- [rStar2-Agent: Agentic Reasoning Technical Report](https://www.arxiv.org/abs/2508.20722) - paper; sources: 2
- [Satori: Reinforcement Learning with Chain-of-Action-Thought Enhances LLM Reasoning via Autoregressive Search](https://arxiv.org/abs/2502.02508) - paper
- [Scaling Agent Learning via Experience Synthesis](https://arxiv.org/abs/2511.03773v2) - paper; sources: 2
- [Scaling Agentic Capabilities, Not Context: Efficient Reinforcement Finetuning for Large Toolspaces](https://arxiv.org/abs/2603.06713) - paper
- [Scaling Agents via Continual Pre-training](https://arxiv.org/abs/2509.13310) - paper; sources: 2
- [Self-Improving VLM Judges Without Human Annotations](https://arxiv.org/abs/2512.05145v1) - paper
- [SELF-TUNING: Instructing LLMs to Effectively Acquire New Knowledge through Self-Teaching](https://arxiv.org/abs/2406.06326) - paper
- [SIMUAGENT: An LLM-Based Simulink Modeling Assistant Enhanced with Reinforcement Learning](https://arxiv.org/abs/2601.05187) - paper
- [Simulating Environments with Reasoning Models for Agent Training](https://arxiv.org/abs/2511.01824v1) - paper; sources: 2
- [Small Language Models are the Future of Agentic AI](https://arxiv.org/abs/2506.02153) - paper
- [Spark: Strategic Policy-Aware Exploration via Dynamic Branching for Long-Horizon Agentic Learning](https://arxiv.org/abs/2601.20209) - paper; sources: 2
- [Spend Less, Reason Better: Budget-Aware Value Tree Search for LLM Agents](https://arxiv.org/abs/2603.12634) - paper
- [TACO: Learning Multi-modal Action Models with Synthetic Chains-of-Thought-and-Action](https://arxiv.org/abs/2412.05479) - paper
- [TaskCraft: Automated Generation of Agentic Tasks](https://www.arxiv.org/abs/2506.10055) - paper
- [The Landscape of Agentic Reinforcement Learning for LLMs: A Survey](https://arxiv.org/abs/2509.02547) - paper [survey]; sources: 2
- [The Llama 3 Herd of Models](https://arxiv.org/abs/2407.21783) - paper
- [Thinking LLMs: General Instruction Following with Thought Generation](https://arxiv.org/abs/2410.10630) - paper
- [ToolBrain: A Flexible Reinforcement Learning Framework for Agentic Tools](https://arxiv.org/abs/2510.00023) - paper; sources: 2
- [Towards Scalable Automated Alignment of LLMs: A Survey](https://arxiv.org/abs/2406.01252) - paper [survey]
- [Towards Unified Alignment Between Agents, Humans, and Environment](https://arxiv.org/abs/2402.07744) - paper
- [TPTU-v2: Boosting Task Planning and Tool Usage of Large Language Model-based Agents in Real-world Systems](https://arxiv.org/abs/2311.11315) - paper
- [Training a Generally Curious Agent](https://arxiv.org/abs/2502.17543) - paper
- [Training Agents with Weakly Supervised Feedback from Large Language Models](https://arxiv.org/abs/2411.19547) - paper
- [Training AI Co-Scientists Using Rubric Rewards](https://arxiv.org/abs/2512.23707) - paper
- [Tree Search for LLM Agent Reinforcement Learning](https://arxiv.org/abs/2509.21240) - paper; sources: 2
- [Trial and Error: Exploration-Based Trajectory Optimization for LLM Agents](https://arxiv.org/abs/2403.02502) - paper
- [Vision-Language-Action Models: Concepts, Progress, Applications and Challenges](https://www.arxiv.org/abs/2505.04769) - paper [survey]; sources: 2
- [VisPlay: Self-Evolving Vision-Language Models from Images](https://arxiv.org/abs/2511.15661v2) - paper; sources: 4

</details>

<details>
<summary><strong>Capability: Memory</strong> - `capability-papers/memory.md` - 89 links (88 papers, 1 resources)</summary>

- [A Plan Reuse Mechanism for LLM-Driven Agent](https://arxiv.org/abs/2512.21309v1) - paper
- [A Practical Memory Injection Attack against LLM Agents](https://arxiv.org/abs/2503.03704) - paper; sources: 2
- [A Survey on the Memory Mechanism of Large Language Model based Agents](https://arxiv.org/abs/2404.13501) - paper [survey]
- [A-MEM: Agentic Memory for LLM Agents](https://arxiv.org/abs/2502.12110) - paper
- [ACON: Optimizing Context Compression for Long-horizon LLM Agents](https://arxiv.org/abs/2510.00615) - paper; sources: 2
- [AGENT KB: Leveraging Cross-Domain Experience for Agentic Problem Solving](https://arxiv.org/abs/2507.06229) - paper
- [Agent Workflow Memory](https://arxiv.org/abs/2409.07429) - paper
- [AgentFold: Long-Horizon Web Agents with Proactive Context Management](https://arxiv.org/abs/2510.24699) - paper; sources: 2
- [AgenticAKM : Enroute to Agentic Architecture Knowledge Management](https://arxiv.org/abs/2602.04445) - paper
- [AI-native Memory 2.0: Second Me](http://www.arxiv.org/abs/2503.08102) - paper
- [AI-native Memory: A Pathway from LLMs Towards AGI](https://arxiv.org/abs/2406.18312) - paper
- [Anatomy of Agentic Memory: Taxonomy and Empirical Analysis of Evaluation and System Limitations](https://arxiv.org/abs/2602.19320) - paper
- [ArcMemo: Abstract Reasoning Composition with Lifelong LLM Memory](https://arxiv.org/abs/2509.04439) - paper; sources: 2
- [Artifacts as Memory Beyond the Agent Boundary](https://arxiv.org/abs/2604.08756) - paper; sources: 2
- [AUGUSTUS: An LLM-Driven Multimodal Agent System with Contextualized User Memory](https://arxiv.org/abs/2510.15261) - paper
- [Beyond the Context Window: A Cost-Performance Analysis of Fact-Based Memory vs. Long-Context LLMs for Persistent Agents](https://arxiv.org/abs/2603.04814) - paper; sources: 2
- [ChemAgent: Self-updating Library in Large Language Models Improves Chemical Reasoning](https://arxiv.org/abs/2501.06590) - paper
- [Coarse-to-Fine Grounded Memory for LLM Agent Planning](https://arxiv.org/abs/2508.15305) - paper; sources: 2
- [CodeMem: Architecting Reproducible Agents via Dynamic MCP and Procedural Memory](https://arxiv.org/abs/2512.15813v1) - paper
- [Contextual Agentic Memory is a Memo, Not True Memory](https://arxiv.org/abs/2604.27707) - paper; sources: 2
- [Episodic Memory in Agentic Frameworks: Suggesting Next Tasks](https://arxiv.org/abs/2511.17775v1) - paper; sources: 2
- [Evaluating Long-Term Memory for Long-Context Question Answering](https://arxiv.org/abs/2510.23730) - paper
- [Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions](https://arxiv.org/abs/2507.05257) - paper [benchmark]; sources: 2
- [Evaluating Memory Structure in LLM Agents](https://arxiv.org/abs/2602.11243) - paper [benchmark]
- [Evaluating Very Long-Term Conversational Memory of LLM Agents](https://arxiv.org/abs/2402.17753) - paper
- [From Human Memory to AI Memory: A Survey on Memory Mechanisms in the Era of LLMs](https://arxiv.org/abs/2504.15965) - paper [survey]
- [GAM: Hierarchical Graph-based Agentic Memory for LLM Agents](https://arxiv.org/abs/2604.12285) - paper; sources: 2
- [Get Experience from Practice: LLM Agents with Record & Replay](https://arxiv.org/abs/2505.17716) - paper
- [Governing Evolving Memory in LLM Agents: Risks, Mechanisms, and the Stability and Safety Governed Memory (SSGM) Framework](https://arxiv.org/abs/2603.11768) - paper; sources: 3
- [Graph-based Agent Memory: Taxonomy, Techniques, and Applications](https://arxiv.org/abs/2602.05665) - paper [survey]
- [H-MEM: Hierarchical Memory for High-Efficiency Long-Term Reasoning in LLM Agents](https://www.arxiv.org/abs/2507.22925) - paper
- [HaluMem: Evaluating Hallucinations in Memory Systems of Agents](https://arxiv.org/abs/2511.03506v2) - paper
- [HiAgent: Hierarchical Working Memory Management for Solving Long-Horizon Agent Tasks with Large Language Models](https://arxiv.org/abs/2408.09559) - paper
- [Hindsight is 20/20: Building Agent Memory that Retains, Recalls, and Reflects](https://arxiv.org/abs/2512.12818v1) - paper
- [InfMem: Learning System-2 Memory Control for Long-Context Agent](https://arxiv.org/abs/2602.02704) - paper
- [LatentMem: Customizing Latent Memory for Multi-Agent Systems](https://arxiv.org/abs/2602.03036) - paper
- [Learning to Remember: End-to-End Training of Memory Agents for Long-Context Reasoning](https://arxiv.org/abs/2602.18493) - paper
- [LiCoMemory: Lightweight and Cognitive Agentic Memory for Efficient Long-Term Reasoning](https://arxiv.org/abs/2511.01448v1) - paper
- [LLM-dCache: Improving Tool-Augmented LLMs with GPT-Driven Localized Data Caching](https://arxiv.org/abs/2406.06799) - paper
- [Long Term Memory : The Foundation of AI Self-Evolution](https://arxiv.org/abs/2410.15665) - paper
- [Mem-α: Learning Memory Construction via Reinforcement Learning](https://arxiv.org/abs/2509.25911) - paper
- [Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory](https://arxiv.org/abs/2504.19413) - paper; sources: 2
- [MEM1: Learning to Synergize Memory and Reasoning for Efficient Long-Horizon Agents](https://www.arxiv.org/abs/2506.15841) - paper
- [MemBench: Towards More Comprehensive Evaluation on the Memory of LLM-based Agents](https://arxiv.org/abs/2506.21605) - paper
- [Memento: Fine-tuning LLM Agents without Fine-tuning LLMs](https://www.arxiv.org/abs/2508.16153) - paper; sources: 2
- [MemFly: On-the-Fly Memory Optimization via Information Bottleneck](https://arxiv.org/abs/2602.07885) - paper
- [MemGen: Weaving Generative Latent Memory for Self-Evolving Agents](https://arxiv.org/abs/2509.24704) - paper; sources: 2
- [MemGPT: Towards LLMs as Operating Systems](https://arxiv.org/abs/2310.08560) - paper
- [MemInsight: Autonomous Memory Augmentation for LLM Agents](https://arxiv.org/abs/2503.21760) - paper
- [Memory as Action: Autonomous Context Curation for Long-Horizon Agentic Tasks](https://arxiv.org/abs/2510.12635) - paper; sources: 2
- [Memory in the LLM Era: Modular Architectures and Strategies in a Unified Framework](https://arxiv.org/abs/2604.01707) - paper [survey]; sources: 2
- [Memory Intelligence Agent](https://arxiv.org/abs/2604.04503) - paper; sources: 2
- [Memory Sharing for Large Language Model based Agents](https://arxiv.org/abs/2404.09982) - paper
- [Memory Transfer Learning: How Memories are Transferred Across Domains in Coding Agents](https://arxiv.org/abs/2604.14004) - paper; sources: 2
- [Memory-Augmented Agent Training for Business Document Understanding](https://arxiv.org/abs/2412.15274) - paper
- [Memory-R1: Enhancing Large Language Model Agents to Manage and Utilize Memories via Reinforcement Learning](https://arxiv.org/abs/2508.19828) - paper; sources: 2
- [Memorybank: Enhancing large language models with long-term memory](https://arxiv.org/abs/2305.10250) - paper
- [MemOS: A Memory OS for AI System](https://arxiv.org/abs/2507.03724) - paper; sources: 2
- [MemOS: An Operating System for Memory-Augmented Generation (MAG) in Large Language Models (Short Version)](https://arxiv.org/abs/2505.22101) - paper; sources: 2
- [Memp: Exploring Agent Procedural Memory](https://www.arxiv.org/abs/2508.06433) - paper; sources: 2
- [MemTool: Optimizing Short-Term Memory Management for Dynamic Tool Calling in LLM Agent Multi-Turn Conversations](https://arxiv.org/abs/2507.21428) - paper; sources: 2
- [MEMTRACK: Evaluating Long-Term Memory and State Tracking in Multi-Platform Dynamic Agent Environments](https://arxiv.org/abs/2510.01353) - paper
- [Meta-Memory: Retrieving and Integrating Semantic-Spatial Memories for Robot Spatial Reasoning](https://arxiv.org/abs/2509.20754) - paper
- [MIRIX: Multi-Agent Memory System for LLM-Based Agents](https://arxiv.org/abs/2507.07957) - paper; sources: 2
- [Nemori: Self-Organizing Agent Memory Inspired by Cognitive Science](https://arxiv.org/abs/2508.03341) - paper; sources: 2
- [O-Mem: Omni Memory System for Personalized, Long Horizon, Self-Evolving Agents](https://arxiv.org/abs/2511.13593v2) - paper
- [OCR-Memory: Optical Context Retrieval for Long-Horizon Agent Memory](https://arxiv.org/abs/2604.26622) - paper; sources: 2
- [OMNI-SIMPLEMEM: Autoresearch-Guided Discovery of Lifelong Multimodal Agent Memory](https://arxiv.org/abs/2604.01007) - paper; sources: 2
- [On the Structural Memory of LLM Agents](https://arxiv.org/abs/2412.15266) - paper
- [PASK: Toward Intent-Aware Proactive Agents with Long-Term Memory](https://arxiv.org/abs/2604.08000) - paper; sources: 2
- [Position: Episodic Memory is the Missing Piece for Long-Term LLM Agents](https://arxiv.org/abs/2502.06975) - paper
- [Procedural Knowledge Improves Agentic LLM Workflows](https://arxiv.org/abs/2511.07568v1) - paper
- [RAP: Retrieval-Augmented Planning with Contextual Memory for Multimodal LLM Agents](https://arxiv.org/abs/2402.03610) - paper
- [RAT: Retrieval Augmented Thoughts Elicit Context-Aware Reasoning in Long-Horizon Generation](https://arxiv.org/abs/2403.05313) - paper
- [ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory](https://arxiv.org/abs/2509.25140) - paper; sources: 3
- [ReSum: Unlocking Long-Horizon Search Intelligence via Context Summarization](https://arxiv.org/abs/2509.13313) - paper; sources: 3
- [Rethinking Knowledge Distillation in Collaborative Machine Learning: Memory, Knowledge, and Their Interactions](https://arxiv.org/abs/2512.19972v1) - paper [survey]
- [Rethinking Memory Mechanisms of Foundation Agents in the Second Half: A Survey](https://arxiv.org/abs/2602.06052) - paper [survey]
- [REX: Rapid Exploration and eXploitation for AI Agents](https://arxiv.org/abs/2307.08962) - paper
- [Self-evolving Agents with Reflective and Memory-Augmented Abilities](https://arxiv.org/abs/2409.00872) - paper
- [StructMem: Structured Memory for Long-Horizon Behavior in LLMs](https://arxiv.org/abs/2604.21748) - paper; sources: 2
- [Structured Context Engineering for File-Native Agentic Systems](https://arxiv.org/abs/2602.05447) - paper
- [Synthesizing Procedural Memory: Challenges and Architectures in Automated Workflow Generation](https://arxiv.org/abs/2512.20278v1) - paper
- [TapeAgents: A Holistic Framework for Agent Development and Optimization](https://llmagents-learning.org/assets/tapeagents.pdf) - resource
- [The Landscape of Memorization in LLMs: Mechanisms, Measurement, and Mitigation](https://arxiv.org/abs/2507.05578) - paper
- [To Know is to Construct: Schema-Constrained Generation for Agent Memory](https://arxiv.org/abs/2604.20117) - paper; sources: 2
- [Towards Autonomous Memory Agents](https://arxiv.org/abs/2602.22406) - paper
- [When to Forget: A Memory Governance Primitive](https://arxiv.org/abs/2604.12007) - paper; sources: 2
- [When to Memorize and When to Stop: Gated Recurrent Memory for Long-Context Reasoning](https://arxiv.org/abs/2602.10560) - paper

</details>

<details>
<summary><strong>Capability: Perception</strong> - `capability-papers/perception.md` - 35 links (35 papers, 0 resources)</summary>

- [Adaptive Video Understanding Agent: Enhancing efficiency with dynamic frame sampling and feedback-driven reasoning](https://arxiv.org/abs/2410.20252) - paper
- [Are Long-LLMs A Necessity For Long-Context Tasks?](https://arxiv.org/abs/2405.15318) - paper
- [Ask-before-Plan: Proactive Language Agents for Real-World Planning](https://arxiv.org/abs/2406.12639) - paper; sources: 2
- [BABILong: Testing the Limits of LLMs with Long Context Reasoning-in-a-Haystack](https://arxiv.org/abs/2406.10149) - paper
- [Can Long-Context Language Models Subsume Retrieval, RAG, SQL, and More?](https://arxiv.org/abs/2406.13121) - paper
- [Chain of Agents: Large Language Models Collaborating on Long-Context Tasks](https://arxiv.org/abs/2406.02818) - paper
- [CharXiv: Charting Gaps in Realistic Chart Understanding in Multimodal LLMs](https://arxiv.org/abs/2406.18521) - paper
- [CinePile: A Long Video Question Answering Dataset and Benchmark](https://arxiv.org/abs/2405.08813) - paper
- [Communicate-Predict-Act: Evaluating Social Intelligence of Agents](https://arxiv.org/abs/2604.08727) - paper
- [DrVideo: Document Retrieval Based Long Video Understanding](https://arxiv.org/abs/2406.12846) - paper
- [Elements of World Knowledge (EWOK): A cognition-inspired framework for evaluating basic world knowledge in language models](https://arxiv.org/abs/2405.09605) - paper [benchmark]
- [Gemini 1.5: Unlocking multimodal understanding across millions of tokens of context](https://arxiv.org/abs/2403.05530) - paper
- [Hello Again! LLM-powered Personalized Agent for Long-term Dialogue](https://arxiv.org/abs/2406.05925) - paper
- [How Well Does GPT-4o Understand Vision? Evaluating Multimodal Foundation Models on Standard Computer Vision Tasks](https://arxiv.org/abs/2507.01955) - paper
- [In-Context Learning with Long-Context Models: An In-Depth Exploration](https://arxiv.org/abs/2405.00200) - paper
- [IntentGPT: Few-shot Intent Discovery with Large Language Models](https://arxiv.org/abs/2411.10670) - paper
- [L3GO: Language Agents with Chain-of-3D-Thoughts for Generating Unconventional Objects](https://arxiv.org/abs/2402.09052) - paper
- [Leave No Document Behind: Benchmarking Long-Context LLMs with Extended Multi-Doc QA](https://arxiv.org/abs/2406.17419) - paper
- [Let's (not) just put things in Context: Test-Time Training for Long-Context LLMs](https://arxiv.org/abs/2512.13898v1) - paper
- [LLM In-Context Recall is Prompt Dependent](https://arxiv.org/abs/2404.08865) - paper
- [Logics-Parsing Technical Report](https://arxiv.org/abs/2509.19760) - paper
- [LongDA: Benchmarking LLM Agents for Long-Document Data Analysis](https://www.arxiv.org/abs/2601.02598) - paper
- [M-Longdoc: A Benchmark For Multimodal Super-Long Document Understanding And A Retrieval-Aware Tuning Framework](https://arxiv.org/abs/2411.06176) - paper [benchmark]
- [Many-Shot In-Context Learning](https://arxiv.org/abs/2404.11018) - paper
- [Many-Shot In-Context Learning in Multimodal Foundation Models](https://arxiv.org/abs/2405.09798) - paper
- [Multimodal Needle in a Haystack: Benchmarking Long-Context Capability of Multimodal Large Language Models](https://arxiv.org/abs/2406.11230) - paper
- [Needle In A Multimodal Haystack](https://arxiv.org/abs/2406.07230) - paper
- [Needle Threading: Can LLMs Follow Threads through Near-Million-Scale Haystacks?](https://arxiv.org/abs/2411.05000) - paper
- [PCA-Bench: Evaluating Multimodal Large Language Models in Perception-Cognition-Action Chain](https://arxiv.org/abs/2402.15527) - paper [benchmark]
- [Scaling Long-Horizon LLM Agent via Context-Folding](https://arxiv.org/abs/2510.11967) - paper
- [Summary of a Haystack: A Challenge to Long-Context LLMs and RAG Systems](https://arxiv.org/abs/2407.01370) - paper
- [The World Leaks the Future: Harness Evolution for Future Prediction Agents](https://arxiv.org/abs/2604.15719) - paper
- [Video as the New Language for Real-World Decision Making](https://arxiv.org/abs/2402.17139) - paper
- [Video-MME: The First-Ever Comprehensive Evaluation Benchmark of Multi-modal LLMs in Video Analysis](https://arxiv.org/abs/2405.21075) - paper
- [World Models That Know When They Don’t Know: Controllable Video Generation with Calibrated Uncertainty](https://arxiv.org/abs/2512.05927v1) - paper

</details>

<details>
<summary><strong>Capability: Planning</strong> - `capability-papers/planning.md` - 43 links (43 papers, 0 resources)</summary>

- [A Goal Without a Plan Is Just a Wish: Efficient and Effective Global Planner Training for Long-Horizon Agent Tasks](https://arxiv.org/abs/2510.05608) - paper
- [A Human-Like Reasoning Framework for Multi-Phases Planning Task with Large Language Models](https://arxiv.org/abs/2405.18208) - paper
- [Agent Planning with World Knowledge Model](https://arxiv.org/abs/2405.14205) - paper
- [AgentGen: Enhancing Planning Abilities for Large Language Model based Agent via Environment and Task Generation](https://arxiv.org/abs/2408.00764) - paper
- [AutoGPT+P: Affordance-Based Task Planning with Large Language Models](https://arxiv.org/abs/2402.10778) - paper
- [Benchmarking Agentic Workflow Generation](https://arxiv.org/abs/2410.07869) - paper [benchmark]
- [Can Large Language Models be Good Path Planners? A Benchmark and Investigation on Spatial-temporal Reasoning](https://arxiv.org/abs/2310.03249) - paper
- [Can We Rely on LLM Agents to Draft Long-Horizon Plans? Let’s Take TravelPlanner as an Example](https://arxiv.org/abs/2408.06318) - paper
- [Chain of Thoughtlessness: An Analysis of CoT in Planning](https://arxiv.org/abs/2405.04776) - paper
- [CoAct: A Global-Local Hierarchy for Autonomous Agent Collaboration](https://arxiv.org/abs/2406.13381) - paper
- [Conversational Planning for Personal Plans](https://arxiv.org/abs/2502.19500) - paper
- [Diffusion Model for Planning: A Systematic Literature Review](https://arxiv.org/abs/2408.10266) - paper [survey]
- [Empowering LLMs with Parameterized Skills for Adversarial Long-Horizon Planning](https://arxiv.org/abs/2509.13127) - paper; sources: 3
- [FlowBench: Revisiting and Benchmarking Workflow-Guided Planning for LLM-based Agents](https://arxiv.org/abs/2406.14884) - paper [benchmark]
- [From Plan to Action: How Well Do Agents Follow the Plan?](https://arxiv.org/abs/2604.12147) - paper
- [From Reasoning to Super-Intelligence: A Search-Theoretic Perspective](https://arxiv.org/abs/2507.15865) - paper; sources: 2
- [Graph-enhanced Large Language Models in Asynchronous Plan Reasoning](https://arxiv.org/abs/2402.02805) - paper
- [KnowAgent: Knowledge-Augmented Planning for LLM-Based Agents](https://arxiv.org/abs/2403.03101) - paper
- [Large Language Models as Planning Domain Generators](https://arxiv.org/abs/2405.06650) - paper
- [Large Language Models for Planning: A Comprehensive and Systematic Survey](https://arxiv.org/abs/2505.19683) - paper [survey]
- [LLM+P: Empowering Large Language Models with Optimal Planning Proficiency](https://arxiv.org/abs/2304.11477) - paper
- [LLMs Can’t Plan, But Can Help Planning in LLM-Modulo Frameworks](https://arxiv.org/abs/2402.01817) - paper
- [LLMs Still Can't Plan; Can LRMs? A Preliminary Evaluation of OpenAI's o1 on PlanBench](https://arxiv.org/abs/2409.13373) - paper
- [MagicAgent: Towards Generalized Agent Planning](https://arxiv.org/abs/2602.19000) - paper
- [Meta-Task Planning for Language Agents](https://arxiv.org/abs/2405.16510) - paper
- [NATURAL PLAN: Benchmarking LLMs on Natural Language Planning](https://arxiv.org/abs/2406.04520) - paper [benchmark]
- [Octo-Planner: On-Device Language Model for Planner-Action Agents](https://arxiv.org/abs/2406.18082) - paper
- [On The Planning Abilities of OpenAI’s o1 Models: Feasibility, Optimality, and Generalizability](https://arxiv.org/abs/2409.19924) - paper [recommended]
- [Plan-and-solve prompting: Improving zero-shot chain-of-thought reasoning by large language models](https://arxiv.org/abs/2305.04091) - paper
- [PlanBench: An Extensible Benchmark for Evaluating Large Language Models on Planning and Reasoning about Change](https://arxiv.org/abs/2206.10498) - paper [benchmark]
- [PlanGEN: A Multi-Agent Framework for Generating Planning and Reasoning Trajectories for Complex Problem Solving](https://arxiv.org/abs/2502.16111) - paper
- [PlanGenLLMs: A Modern Survey of LLM Planning Capabilities](https://arxiv.org/abs/2502.11221) - paper [survey]
- [Planning in Strawberry Fields: Evaluating and Improving the Planning and Scheduling Capabilities of LRM o1](https://arxiv.org/abs/2410.02162) - paper
- [Planning in the Dark: LLM-Symbolic Planning Pipeline without Experts](https://arxiv.org/abs/2409.15915) - paper
- [Planning with Large Language Models for Conversational Agents](https://arxiv.org/abs/2407.03884) - paper
- [Reasoning with Language Model is Planning with World Model](https://arxiv.org/abs/2305.14992) - paper
- [Rewoo: Decoupling reasoning from observations for efficient augmented language models](https://arxiv.org/abs/2305.18323) - paper
- [SelfGoal: Your Language Agents Already Know How to Achieve High-Level Goals](https://arxiv.org/abs/2406.04784) - paper
- [Sub-goal Distillation: A Method to Improve Small Language Agents](https://arxiv.org/abs/2405.02749) - paper
- [System-1.x: Learning to Balance Fast and Slow Planning with Language Models](https://arxiv.org/abs/2407.14414) - paper
- [Testing and Understanding Erroneous Planning in LLM Agents through Synthesized User Inputs](https://arxiv.org/abs/2404.17833) - paper
- [TravelPlanner: A Benchmark for Real-World Planning with Language Agents](https://arxiv.org/abs/2402.01622) - paper [benchmark]
- [Understanding the planning of LLM agents: A survey](https://arxiv.org/abs/2402.02716) - paper [survey]

</details>

<details>
<summary><strong>Capability: Prediction</strong> - `capability-papers/prediction.md` - 10 links (10 papers, 0 resources)</summary>

- [Automating Forecasting Question Generation and Resolution for AI Evaluation](https://arxiv.org/abs/2601.22444) - paper; sources: 2
- [Foresight Optimization for Strategic Reasoning in Large Language Models](https://arxiv.org/abs/2604.13592) - paper
- [Improving Clinical Diagnosis with Counterfactual Multi-Agent Reasoning](https://arxiv.org/abs/2603.27820) - paper
- [Learning Next Action Predictors from Human-Computer Interaction](https://arxiv.org/abs/2603.05923) - paper
- [MAXS: Meta-Adaptive Exploration with LLM Agents](https://arxiv.org/abs/2601.09259v1) - paper; sources: 4
- [ProAct: Agentic Lookahead in Interactive Environments](https://arxiv.org/abs/2602.05327) - paper; sources: 2
- [Rethinking the Role of LLMs in Time Series Forecasting](https://arxiv.org/abs/2602.14744) - paper
- [Simulated Ignorance Fails: A Systematic Study of LLM Behaviors on Forecasting Problems Before Model Knowledge Cutoff](https://arxiv.org/abs/2601.13717) - paper
- [TFRBench: A Reasoning Benchmark for Evaluating Forecasting Systems](https://arxiv.org/abs/2604.05364) - paper [benchmark]
- [ThinkTank-ME: A Multi-Expert Framework for Middle East Event Forecasting](https://arxiv.org/abs/2601.17065) - paper

</details>

<details>
<summary><strong>Capability: Profile</strong> - `capability-papers/profile.md` - 36 links (36 papers, 0 resources)</summary>

- [AgentSense: Benchmarking Social Intelligence of Language Agents through Interactive Scenarios](https://arxiv.org/abs/2410.19346) - paper [benchmark]
- [Are LLM Agents Behaviorally Coherent? Latent Profiles for Social Simulation](https://arxiv.org/abs/2509.03736) - paper
- [CharacterBox: Evaluating the Role-Playing Capabilities of LLMs in Text-Based Virtual Worlds](https://arxiv.org/abs/2412.05631) - paper
- [Charactereval: A Chinese Benchmark for Role-Playing Conversational Agent Evaluation](https://arxiv.org/abs/2401.01275) - paper [benchmark]
- [Characteristic AI Agents via Large Language Models](https://arxiv.org/abs/2403.12368) - paper [benchmark]
- [Do Role-Playing Agents Practice What They Preach? Belief-Behavior Consistency in LLM-Based Simulations of Human Trust](https://arxiv.org/abs/2507.02197) - paper; sources: 2
- [ExpertPrompting: Instructing Large Language Models to be Distinguished Experts](https://arxiv.org/abs/2305.14688) - paper
- [Exploring Collaboration Mechanisms for LLM Agents: A Social Psychology View](https://arxiv.org/abs/2310.02124) - paper
- [From Persona to Personalization: A Survey on Role-Playing Language Agents](https://arxiv.org/abs/2404.18231) - paper [survey]
- [Generative Agent Simulations of 1,000 People](https://arxiv.org/abs/2411.10109) - paper
- [How Emotion Shapes the Behavior of LLMs and Agents: A Mechanistic Study](https://arxiv.org/abs/2604.00005) - paper
- [HugAgent: Evaluating LLMs in Simulating Human-Like Individual Reasoning](https://arxiv.org/abs/2510.15144) - paper
- [Humanizing LLMs: A Survey of Psychological Measurements with Tools, Datasets, and Human-Agent Applications](https://arxiv.org/abs/2505.00049) - paper; sources: 2
- [Large Language Models Pass the Turing Test](https://arxiv.org/abs/2503.23674) - paper
- [Multi-Agent-as-Judge: Aligning LLM-Agent-Based Automated Evaluation with Multi-Dimensional Human Evaluation](https://arxiv.org/abs/2507.21028) - paper; sources: 2
- [Multi-expert Prompting Improves Reliability, Safety and Usefulness of Large Language Models](https://arxiv.org/abs/2411.00492) - paper
- [Multi-User Large Language Model Agents](https://arxiv.org/abs/2604.08567) - paper
- [NegotiationToM: A Benchmark for Stress-testing Machine Theory of Mind on Negotiation Surrounding](https://arxiv.org/abs/2404.13627) - paper [benchmark]
- [PAARS: Persona Aligned Agentic Retail Shoppers](https://www.arxiv.org/abs/2503.24228) - paper
- [Persona Vectors: Monitoring and Controlling Character Traits in Language Models](https://arxiv.org/abs/2507.21509) - paper
- [PersonaGym: Evaluating Persona Agents and LLMs](https://arxiv.org/abs/2407.18416) - paper
- [Personality Traits in Large Language Models](https://arxiv.org/abs/2307.00184) - paper
- [PersonaLLM: Investigating the Ability of Large Language Models to Express Personality Traits](https://arxiv.org/abs/2305.02547) - paper
- [PersonaRAG: Enhancing Retrieval-Augmented Generation Systems with User-Centric Agents](https://arxiv.org/abs/2407.09394) - paper
- [PingPong: A Benchmark for Role-Playing Language Models with User Emulation and Multi-Model Evaluation](https://arxiv.org/abs/2409.06820) - paper
- [Psychologically Enhanced AI Agents](https://arxiv.org/abs/2509.04343) - paper
- [PsyPlay: Personality-Infused Role-Playing Conversational Agents](https://arxiv.org/abs/2502.03821) - paper
- [Role-Play with Large Language Models](https://arxiv.org/abs/2305.16367) - paper
- [RoleLLM: Benchmarking, Eliciting, and Enhancing Role-Playing Abilities of Large Language Models](https://arxiv.org/abs/2310.00746) - paper
- [Scaling Synthetic Data Creation with 1,000,000,000 Personas](https://arxiv.org/abs/2406.20094) - paper [recommended]
- [Simulating Human-like Daily Activities with Desire-driven Autonomy](https://arxiv.org/abs/2412.06435) - paper
- [Test-Time-Matching: Decouple Personality, Memory, and Linguistic Style in LLM-based Role-Playing Language Agent](https://arxiv.org/abs/2507.16799) - paper
- [The Oscars of AI Theater: A Survey on Role-Playing with Language Models](https://arxiv.org/abs/2407.11484) - paper [survey]
- [TinyTroupe: An LLM-powered Multiagent Persona Simulation Toolkit](https://arxiv.org/abs/2507.09788) - paper
- [Too Human to Model: The Uncanny Valley of LLMs in Social Simulation](https://arxiv.org/abs/2507.06310) - paper; sources: 2
- [Two Tales of Persona in LLMs: A Survey of Role-Playing and Personalization](https://arxiv.org/abs/2406.01171) - paper [survey]

</details>

<details>
<summary><strong>Capability: Reasoning</strong> - `capability-papers/reasoning.md` - 83 links (83 papers, 0 resources)</summary>

- [A Decomposition Perspective to Long-context Reasoning for LLMs](https://arxiv.org/abs/2604.07981) - paper
- [A Survey of Reasoning with Foundation Models](https://arxiv.org/abs/2312.11562) - paper [survey]
- [A Survey of Slow Thinking-based Reasoning LLMs using Reinforced Learning and Inference-time Scaling Law](https://www.arxiv.org/abs/2505.02665) - paper [survey]; sources: 2
- [Absolute Zero: Reinforced Self-play Reasoning with Zero Data](https://www.arxiv.org/abs/2505.03335) - paper; sources: 2
- [Adaptive Rectification Sampling for Test-Time Compute Scaling](https://arxiv.org/abs/2504.01317) - paper; sources: 2
- [AutoAct: Automatic Agent Learning from Scratch for QA via Self-Planning](https://arxiv.org/abs/2401.05268) - paper
- [AutoGuide: Automated Generation and Selection of State-Aware Guidelines for Large Language Model Agents](https://arxiv.org/abs/2403.08978) - paper
- [Beyond Chain-of-Thought: A Survey of Chain-of-X Paradigms for LLMs](https://arxiv.org/abs/2404.15676) - paper [survey]
- [Can Small Language Models Help Large Language Models Reason Better?: LM-Guided Chain-of-Thought](https://arxiv.org/abs/2404.03414) - paper
- [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903) - paper
- [CoRT: Code-integrated Reasoning within Thinking](https://arxiv.org/abs/2506.09820) - paper; sources: 2
- [DEBATE, TRAIN, EVOLVE: Self-Evolution of Language Model Reasoning](https://arxiv.org/abs/2505.15734) - paper; sources: 2
- [Decocted Experience Improves Test-Time Inference in LLM Agents](https://arxiv.org/abs/2604.04373) - paper
- [DeepSeek-R1 Thoughtology: Let’s <think> about LLM reasoning](https://arxiv.org/abs/2504.07128) - paper [survey]
- [Dual Engines of Thoughts: A Depth-Breadth Integration Framework for Open-Ended Analysis](https://arxiv.org/abs/2504.07872) - paper; sources: 2
- [ExpeL: LLM Agents Are Experiential Learners](https://arxiv.org/abs/2308.10144) - paper
- [Exploring the Reasoning Abilities of Multimodal Large Language Models (MLLMs): A Comprehensive Survey on Emerging Trends in Multimodal Reasoning](https://arxiv.org/abs/2401.06805) - paper [survey]
- [Faithful Logical Reasoning via Symbolic Chain-of-Thought](https://arxiv.org/abs/2405.18357) - paper
- [From Explicit CoT to Implicit CoT: Learning to Internalize CoT Step by Step](https://arxiv.org/abs/2405.14838) - paper
- [From LLM to Conversational Agent: A Memory Enhanced Architecture with Fine-Tuning of Large Language Models.](https://arxiv.org/abs/2401.02777) - paper
- [Graph of Thoughts: Solving Elaborate Problems with Large Language Models](https://arxiv.org/abs/2308.09687) - paper
- [Grokked Transformers are Implicit Reasoners: A Mechanistic Journey to the Edge of Generalization](https://arxiv.org/abs/2405.15071) - paper
- [Imagining and building wise machines: The centrality of AI metacognition](https://arxiv.org/abs/2411.02478) - paper
- [Improving LLM Reasoning with Multi-Agent Tree-of-Thought Validator Agent](https://arxiv.org/abs/2409.11527) - paper
- [Inference Scaling for Long-Context Retrieval Augmented Generation](https://arxiv.org/abs/2410.04343) - paper
- [Inference-Time Scaling for Complex Tasks: Where We Stand and What Lies Ahead](https://arxiv.org/abs/2504.00294v1) - paper [survey]; sources: 2
- [Inference-Time Scaling for Generalist Reward Modeling](https://arxiv.org/abs/2504.02495) - paper; sources: 2
- [Iteration of Thought: Leveraging Inner Dialogue for Autonomous Large Language Model Reasoning](https://arxiv.org/abs/2409.12618) - paper
- [Just-In-Time Reinforcement Learning: Continual Learning in LLM Agents Without Gradient Updates](https://arxiv.org/abs/2601.18510) - paper
- [Language Agent Tree Search Unifies Reasoning Acting and Planning in Language Models](https://arxiv.org/abs/2310.04406) - paper
- [Language Models, Agent Models, and World Models: The LAW for Machine Reasoning and Planning](https://arxiv.org/abs/2312.05230) - paper
- [Large Reasoning Models in Agent Scenarios: Exploring the Necessity of Reasoning Capabilities](https://arxiv.org/abs/2503.11074) - paper
- [Laser: Governing Long-Horizon Agentic Search via Structured Protocol and Context Register](https://arxiv.org/abs/2512.20458v1) - paper
- [Least-to-most prompting enables complex reasoning in large language models](https://arxiv.org/abs/2205.10625) - paper
- [LLaVA-CoT: Let Vision Language Models Reason Step-by-Step](https://arxiv.org/abs/2411.10440) - paper
- [LLMs as Strategic Agents: Beliefs, Best Response Behavior, and Emergent Heuristics](https://arxiv.org/abs/2510.10813) - paper
- [LOGICGAME: Benchmarking Rule-Based Reasoning Abilities of Large Language Models](https://arxiv.org/abs/2408.15778) - paper [benchmark]
- [Long-horizon Reasoning Agent for Olympiad-Level Mathematical Problem Solving](https://arxiv.org/abs/2512.10739) - paper
- [MAgICoRe: Multi-Agent, Iterative, Coarse-to-Fine Refinement for Reasoning](https://arxiv.org/abs/2409.12147) - paper
- [MARPLE: A Benchmark for Long-Horizon Inference](https://arxiv.org/abs/2410.01926) - paper [benchmark]
- [Mind's Eye of LLMs: Visualization-of-Thought: Elicits Spatial Reasoning in Large Language Models](https://arxiv.org/abs/2404.03622) - paper
- [Model-First Reasoning LLM Agents: Reducing Hallucinations through Explicit Problem Modeling](https://arxiv.org/abs/2512.14474) - paper
- [Mutual Reasoning Makes Smaller LLMs Stronger Problem-Solvers](https://arxiv.org/abs/2408.06195) - paper
- [OpenSIR: Open-Ended Self-Improving Reasoner](https://arxiv.org/abs/2511.00602v1) - paper
- [Perception, Reason, Think, and Plan: A Survey on Large Multimodal Reasoning Models](https://arxiv.org/abs/2505.04921v1) - paper [survey]; sources: 2
- [ProRefine: Inference-time Prompt Refinement with Textual Feedback](https://www.arxiv.org/abs/2506.05305) - paper; sources: 2
- [R3: Robust Rubric-Agnostic Reward Models](https://arxiv.org/abs/2505.13388) - paper; sources: 2
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) - paper
- [Reasoning Models Can Be Effective Without Thinking](https://arxiv.org/abs/2504.09858) - paper
- [Recursive Language Models](https://arxiv.org/abs/2512.24601) - paper
- [Refine-n-Judge: Curating High-Quality Preference Chains for LLM-Fine-Tuning](https://www.arxiv.org/abs/2508.01543) - paper; sources: 2
- [Reinforcing General Reasoning without Verifiers](https://arxiv.org/abs/2505.21493) - paper
- [Reward Reasoning Model](https://arxiv.org/abs/2505.14674) - paper; sources: 2
- [RM-R1: Reward Modeling as Reasoning](https://arxiv.org/abs/2505.02387) - paper; sources: 2
- [Scaling Test-time Compute for LLM Agents](https://arxiv.org/abs/2506.12928) - paper
- [Self-consistency improves chain of thought reasoning in language models](https://arxiv.org/abs/2203.11171) - paper
- [Self-Discover: Large Language Models Self-Compose Reasoning Structures](https://arxiv.org/abs/2402.03620) - paper
- [Self-Improving LLM Agents at Test-Time](https://arxiv.org/abs/2510.07841) - paper; sources: 2
- [Self-Questioning Language Models](https://arxiv.org/abs//2508.03682) - paper
- [Solving a Million-Step LLM Task with Zero Errors](https://arxiv.org/abs/2511.09030v1) - paper
- [SQL-R1: Training Natural Language to SQL Reasoning Model By Reinforcement Learning](https://arxiv.org/abs/2504.08600) - paper
- [Steering Large Language Models between Code Execution and Textual Reasoning](https://arxiv.org/abs/2410.03524) - paper
- [Table-R1: Inference-Time Scaling for Table Reasoning](https://www.arxiv.org/abs/2505.23621) - paper; sources: 2
- [Test of Time: A Benchmark for Evaluating LLMs on Temporal Reasoning](https://arxiv.org/abs/2406.09170) - paper
- [Test-time Computing: from System-1 Thinking to System-2 Thinking](https://arxiv.org/abs/2501.02497) - paper [survey]
- [Test-Time Scaling in Reasoning Models Is Not Effective for Knowledge-Intensive Tasks Yet](https://arxiv.org/abs/2509.06861) - paper
- [The Art of Scaling Test-Time Compute for Large Language Models](https://arxiv.org/abs/2512.02008v1) - paper
- [The Illusion of Diminishing Returns: Measuring Long Horizon Execution in LLMs](https://arxiv.org/abs/2509.09677) - paper; sources: 2
- [The Long-Horizon Task Mirage? Diagnosing Where and Why Agentic Systems Break](https://arxiv.org/abs/2604.11978) - paper
- [The Majority is not always right: RL training for solution aggregation](https://arxiv.org/abs/2509.06870) - paper
- [The PokeAgent Challenge: Competitive and Long-Context Learning at Scale](https://arxiv.org/abs/2603.15563) - paper [benchmark]
- [The Relationship Between Reasoning and Performance in Large Language Models -- o3 (mini) Thinks Harder, Not Longer](https://arxiv.org/abs/2502.15631) - paper
- [Think Deep, Think Fast: Investigating Efficiency of Verifier-free Inference-time-scaling Methods](https://arxiv.org/abs/2504.14047) - paper
- [Thinking vs. Doing: Agents that Reason by Scaling Test-Time Interaction](https://www.arxiv.org/abs/2506.07976) - paper
- [To Code, or Not To Code? Exploring Impact of Code in Pre-training](https://arxiv.org/abs/2408.10914) - paper
- [To CoT or not to CoT? Chain-of-thought helps mainly on math and symbolic reasoning](https://arxiv.org/abs/2409.12183) - paper [recommended]
- [Toward Self-Improvement of LLMs via Imagination, Searching, and Criticizing](https://arxiv.org/abs/2404.12253) - paper
- [Towards System 2 Reasoning in LLMs: Learning How to Think With Meta Chain-of-Thought](https://arxiv.org/abs/2501.04682) - paper
- [Tree of thoughts: Deliberate problem solving with large language models](https://arxiv.org/abs/2305.10601) - paper
- [Uncertainty of Thoughts: Uncertainty-Aware Planning Enhances Information Seeking in Large Language Models](https://arxiv.org/abs/2402.03271) - paper
- [Understanding the Thinking Process of Reasoning Models: A Perspective from Schoenfeld’s Episode Theory](https://arxiv.org/abs/2509.14662) - paper
- [Universe of Thoughts: Enabling Creative Reasoning with Large Language Models](https://arxiv.org/abs/2511.20471v2) - paper
- [What, How, Where, and How Well? A Survey on Test-Time Scaling in Large Language Models](https://arxiv.org/abs/2503.24235) - paper [survey]

</details>

<details>
<summary><strong>Capability: Safety</strong> - `capability-papers/safety.md` - 75 links (75 papers, 0 resources)</summary>

- [A Mechanism-Based Approach to Mitigating Harms from Persuasive Generative AI](https://arxiv.org/abs/2404.15058) - paper
- [A Survey on Autonomy-Induced Security Risks in Large Model-Based Agents](https://arxiv.org/abs/2506.23844) - paper [survey]; sources: 2
- [A Survey on Trustworthy LLM Agents: Threats and Countermeasures](https://arxiv.org/abs/2503.09648) - paper [survey]
- [Agent Security Bench (ASB): Formalizing and Benchmarking Attacks and Defenses in LLM-based Agents](https://arxiv.org/abs/2410.02644) - paper [benchmark]
- [Agent Smith: A Single Image Can Jailbreak One Million Multimodal LLM Agents Exponentially Fast](https://arxiv.org/abs/2402.08567) - paper
- [AgentAuditor: Human-Level Safety and Security Evaluation for LLM Agents](https://arxiv.org/abs/2506.00641) - paper
- [AgentHarm: A Benchmark for Measuring Harmfulness of LLM Agents](https://arxiv.org/abs/2410.09024) - paper [benchmark]
- [Agentic Misalignment: How LLMs Could Be Insider Threats](https://arxiv.org/abs/2510.05179) - paper
- [AgentMisalignment: Measuring the Propensity for Misaligned Behaviour in LLM-Based Agents](https://arxiv.org/abs/2506.04018) - paper
- [AGENTPOISON: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases](https://arxiv.org/abs/2407.12784) - paper
- [Agents of Chaos](https://arxiv.org/abs/2602.20021) - paper
- [AI Agent Traps](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6372438) - paper
- [AirGapAgent: Protecting Privacy-Conscious Conversational Agents](https://arxiv.org/abs/2405.05175) - paper
- [AprielGuard](https://arxiv.org/abs/2512.20293v1) - paper
- [ATHENA: Safe Autonomous Agents with Verbal Contrastive Learning](https://arxiv.org/abs/2408.11021) - paper
- [Attacking Vision-Language Computer Agents via Pop-ups](https://arxiv.org/abs/2411.02391) - paper
- [AutoPenBench: Benchmarking Generative Agents for Penetration Testing](https://arxiv.org/abs/2410.03225) - paper [benchmark]
- [Context is Key for Agent Security](https://arxiv.org/abs/2501.17070) - paper
- [DefenderBench: A Toolkit for Evaluating Language Agents in Cybersecurity Environments](https://arxiv.org/abs/2506.00739) - paper [benchmark]
- [DESIGN PRINCIPLES FOR THE CONSTRUCTION OF A BENCHMARK EVALUATING SECURITY OPERATION CAPABILITIES OF MULTI-AGENT AI SYSTEMS](https://arxiv.org/abs/2603.28998) - paper [benchmark]
- [Distributional AGI Safety](https://arxiv.org/abs/2512.16856v1) - paper
- [Dive into the Agent Matrix: A Realistic Evaluation of Self-Replication Risk in LLM Agents](https://arxiv.org/abs/2509.25302) - paper
- [Dynamic Cyber Ranges](https://arxiv.org/abs/2604.24184) - paper
- [EcomBench: Towards Holistic Evaluation of Foundation Agents in E-commerce](https://arxiv.org/abs/2512.08868v2) - paper
- [Emergent Strategic Reasoning Risks in AI: A Taxonomy-Driven Evaluation Framework](https://arxiv.org/abs/2604.22119) - paper
- [Foundational Challenges in Assuring Alignment and Safety of Large Language Models](https://arxiv.org/abs/2404.09932) - paper
- [From Prompt Injections to Protocol Exploits: Threats in LLM-Powered AI Agents Workflows](https://arxiv.org/abs/2506.23260) - paper [survey]
- [From Thinker to Society: Security in Hierarchical Autonomy Evolution of AI Agents](https://arxiv.org/abs/2603.07496) - paper
- [Frontier AI Risk Management Framework in Practice: A Risk Analysis Technical Report](https://arxiv.org/abs/2507.16534) - paper [survey]
- [GAF-Guard: An Agentic Framework for Risk Management and Governance in Large Language Models](https://arxiv.org/abs/2507.02986) - paper
- [GoEX: Perspectives and Designs Towards a Runtime for Autonomous LLM Applications](https://arxiv.org/abs/2404.06921) - paper
- [Governance Architecture for Autonomous Agent Systems: Threats, Framework, and Engineering Practice](https://arxiv.org/abs/2603.07191) - paper
- [GPT in Sheep's Clothing: The Risk of Customized GPTs](https://arxiv.org/abs/2401.09075) - paper
- [GuardAgent: Safeguard LLM Agents by a Guard Agent via Knowledge-Enabled Reasoning](https://arxiv.org/abs/2406.09187) - paper
- [Hackers or Hallucinators? A Comprehensive Analysis of LLM-Based Automated Penetration Testing](https://arxiv.org/abs/2604.05719) - paper
- [HAICOSYSTEM: An Ecosystem for Sandboxing Safety Risks in Human-AI Interactions](https://arxiv.org/abs/2409.16427) - paper
- [Helpful Agent Meets Deceptive Judge: Understanding Vulnerabilities in Agentic Workflows](https://arxiv.org/abs/2506.03332) - paper
- [How to evaluate control measures for LLM agents? A trajectory from today to superintelligence](https://arxiv.org/abs/2504.05259) - paper
- [Insured Agents: A Decentralized Trust Insurance Mechanism for Agentic Economy](https://arxiv.org/abs/2512.08737v1) - paper
- [Know Your Limits: A Survey of Abstention in Large Language Models](https://arxiv.org/abs/2407.18418v2) - paper [survey]
- [LLM-based Agents Suffer from Hallucinations: A Survey of Taxonomy, Methods, and Directions](https://arxiv.org/abs/2509.18970) - paper [survey]; sources: 2
- [MultiAgent Collaboration Attack: Investigating Adversarial Attacks in Large Language Model Collaborations via Debate](https://arxiv.org/abs/2406.14711) - paper
- [Multimodal Situational Safety](https://arxiv.org/abs/2410.06172) - paper
- [Navigating the Risks: A Survey of Security, Privacy, and Ethics Threats in LLM-Based Agents](https://arxiv.org/abs/2411.09523) - paper [recommended survey]
- [R-Judge: Benchmarking Safety Risk Awareness for LLM Agents](https://arxiv.org/abs/2401.10019) - paper [benchmark]
- [Reliable Weak-to-Strong Monitoring of LLM Agents](https://arxiv.org/abs/2508.19461) - paper
- [Reward Hacking in the Era of Large Models: Mechanisms, Emergent Misalignment, Challenges](https://arxiv.org/abs/2604.13602) - paper
- [SABER: Small Actions, Big Errors - Safeguarding Mutating Steps in LLM Agents](https://arxiv.org/abs/2512.07850v1) - paper
- [SafeAgentBench: A Benchmark for Safe Task Planning of Embodied LLM Agents](https://arxiv.org/abs/2412.13178) - paper [benchmark]
- [SafeEvalAgent: Toward Agentic and Self-Evolving Safety Evaluation of LLMs](https://arxiv.org/abs/2509.26100) - paper; sources: 2
- [Safeguarding AI Agents: Developing and Analyzing Safety Architectures](https://arxiv.org/abs/2409.03793) - paper
- [Sample, Predict, then Proceed:Self-Verification Sampling for Tool Use of LLMs](https://arxiv.org/abs/2506.02918) - paper
- [Search-Time Data Contamination](https://www.arxiv.org/abs/2508.13180) - paper
- [Security Challenges in AI Agent Deployment: Insights from a Large Scale Public Competition](https://arxiv.org/abs/2507.20526) - paper [recommended]
- [Security, privacy, and agentic AI in a regulatory view: From definitions and distinctions to provisions and reflections](https://arxiv.org/abs/2603.18914) - paper
- [Self-adaptive Dataset Construction for Real-World Multimodal Safety Scenarios](https://www.arxiv.org/abs/2509.04403) - paper
- [SHADE-Arena: Evaluating Sabotage and Monitoring in LLM Agents](https://www.arxiv.org/abs/2506.15740) - paper [benchmark]
- [Socio-technical aspects of Agentic AI](https://arxiv.org/abs/2601.06064v1) - paper
- [ST-WebAgentBench: A Benchmark for Evaluating Safety and Trustworthiness in Web Agents](https://arxiv.org/abs/2410.06703) - paper [benchmark]
- [Systematic Capability Benchmarking of Frontier Large Language Models for Offensive Cyber Tasks](https://arxiv.org/abs/2604.17159) - paper [benchmark]
- [Systemic Risks of Interacting AI](https://arxiv.org/abs/2512.17793v1) - paper
- [The Emerged Security and Privacy of LLM Agent: A Survey with Case Studies](https://arxiv.org/abs/2407.19354) - paper [survey]
- [The Ethics of Advanced AI Assistants](https://arxiv.org/abs/2404.16244) - paper [survey]
- [The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions](https://arxiv.org/abs/2404.13208) - paper
- [Towards Action Hijacking of Large Language Model-based Agent](https://arxiv.org/abs/2412.10807) - paper
- [Towards Cybersecurity Superintelligence: from AI-guided humans to human-guided AI](https://arxiv.org/abs/2601.14614) - paper
- [Towards Enforcing Company Policy Adherence in Agentic Workflows](https://arxiv.org/abs/2507.16459) - paper; sources: 2
- [Towards Guaranteed Safe AI: A Framework for Ensuring Robust and Reliable AI Systems](https://arxiv.org/abs/2405.06624) - paper
- [TRiSM for Agentic AI: A Review of Trust, Risk, and Security Management in LLM-based Agentic Multi-Agent Systems](http://arxiv.org/abs/2506.04133) - paper
- [TrustAgent: Towards Safe and Trustworthy LLM-based Agents](https://arxiv.org/abs/2402.01586) - paper
- [Uncovering Security Threats and Architecting Defenses in Autonomous Agents: A Case Study of OpenClaw](https://arxiv.org/abs/2603.12644) - paper
- [Watch Out for Your Agents! Investigating Backdoor Threats to LLM-Based Agents](https://arxiv.org/abs/2402.11208) - paper
- [When Hallucination Costs Millions: Benchmarking AI Agents in High-Stakes Adversarial Financial Markets](https://arxiv.org/abs/2510.00332) - paper
- [World Models: The Safety Perspective](https://arxiv.org/abs/2411.07690) - paper [survey]
- [ZOMBIE AGENTS: Persistent Control of Self-Evolving LLM Agents via Self-Reinforcing Injections](https://arxiv.org/abs/2602.15654) - paper

</details>

<details>
<summary><strong>Capability: Search</strong> - `capability-papers/search.md` - 4 links (4 papers, 0 resources)</summary>

- [AdaExplore: Failure-Driven Adaptation and Diversity-Preserving Search for Efficient Kernel Generation](https://arxiv.org/abs/2604.16625) - paper
- [Advancing Automated Algorithm Design via Evolutionary Stagewise Design with LLMs](https://arxiv.org/abs/2603.07970) - paper
- [Beyond Stochastic Exploration: What Makes Training Data Valuable for Agentic Search](https://arxiv.org/abs/2604.08124) - paper
- [Expanding LLM Agent Boundaries with Strategy-Guided Exploration](https://arxiv.org/abs/2603.02045) - paper

</details>

<details>
<summary><strong>Capability: Self Correction</strong> - `capability-papers/self-correction.md` - 55 links (55 papers, 0 resources)</summary>

- [A Survey of Process Reward Models: From Outcome Signals to Process Supervisions for Large Language Models](https://arxiv.org/abs/2510.08049) - paper [survey]
- [A Survey on Agent-as-a-Judge](https://arxiv.org/abs/2601.05111v1) - paper
- [Agent-as-a-Judge: Evaluate Agents with Agents](https://arxiv.org/abs/2410.10934) - paper
- [Agentic Knowledgeable Self-awareness](https://arxiv.org/abs/2504.03553) - paper
- [AJ-Bench: Benchmarking Agent-as-a-Judge for Environment-Aware Evaluation](https://arxiv.org/abs/2604.18240) - paper [benchmark]
- [An Empirical Study on Self-correcting Large Language Models for Data Science Code Generation](https://arxiv.org/abs/2408.15658) - paper
- [Auto-Eval Judge: Towards a General Agentic Framework for Task Completion Evaluation](https://www.arxiv.org/abs/2508.05508) - paper [benchmark]
- [AutoLibra: Agent Metric Induction from Open-Ended Feedback](https://arxiv.org/abs/2505.02820) - paper; sources: 2
- [Automatically Correcting Large Language Models: Surveying the landscape of diverse self-correction strategies](https://arxiv.org/abs/2308.03188) - paper [survey]
- [CompassVerifier: A Unified and Robust Verifier for LLMs Evaluation and Outcome Reward](https://arxiv.org/abs/2508.03686) - paper [benchmark]
- [Confidence Matters: Revisiting Intrinsic Self-Correction Capabilities of Large Language Models](https://arxiv.org/abs/2402.12563) - paper
- [CoT Rerailer: Enhancing the Reliability of Large Language Models in Complex Reasoning Tasks through Error Detection and Correction](https://arxiv.org/abs/2408.13940) - paper
- [CRITIC: Large Language Models Can Self-Correct with Tool-Interactive Critiquing](https://arxiv.org/abs/2305.11738) - paper
- [Devil's Advocate: Anticipatory Reflection for LLM Agents](https://arxiv.org/abs/2405.16334) - paper; sources: 2
- [Direct-Inverse Prompting: Analyzing LLMs’ Discriminative Capacity in Self-Improving Generation](https://arxiv.org/abs/2407.11017) - paper
- [From Generation to Judgment: Opportunities and Challenges of LLM-as-a-judge](https://arxiv.org/abs/2411.16594) - paper
- [If LLM Is the Wizard, Then Code Is the Wand: A Survey on How Code Empowers Large Language Models to Serve as Intelligent Agents](https://arxiv.org/abs/2401.00812) - paper
- [Incentivizing LLMs to Self-Verify Their Answers](https://arxiv.org/abs/2506.01369) - paper
- [Internal Consistency and Self-Feedback in Large Language Models: A Survey](https://arxiv.org/abs/2407.14507) - paper [survey]
- [Judge Reliability Harness: Stress Testing the Reliability of LLM Judges](https://arxiv.org/abs/2603.05399) - paper
- [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) - paper
- [Learning to Plan & Reason for Evaluation with Thinking-LLM-as-a-Judge](https://arxiv.org/abs/2501.18099) - paper
- [Leveraging LLMs as Meta-Judges: A Multi-Agent Framework for Evaluating LLM Judgments](https://www.arxiv.org/abs/2504.17087) - paper
- [LLF-Bench: Benchmark for Interactive Learning from Language Feedback](https://arxiv.org/abs/2312.06853) - paper [benchmark]
- [LLM Self-Correction with DeCRIM: Decompose, Critique, and Refine for Enhanced Following of Instructions with Multiple Constraints](https://arxiv.org/abs/2410.06458) - paper
- [Loong: Synthesize Long Chain-of-Thoughts at Scale through Verifiers](https://www.arxiv.org/abs/2509.03059) - paper
- [Luban: Building Open-Ended Creative Agents via Autonomous Embodied Verification](https://arxiv.org/abs/2405.15414) - paper
- [Meta-Reflection: A Feedback-Free Reflection Learning Framework](https://arxiv.org/abs/2412.13781) - paper
- [Meta-Thinking in LLMs via Multi-Agent Reinforcement Learning: A Survey](https://arxiv.org/abs/2504.14520) - paper [survey]; sources: 2
- [Multi-Agent Verification: Scaling Test-Time Compute with Multiple Verifiers](https://arxiv.org/abs/2502.20379) - paper
- [On the Self-Verification Limitations of Large Language Models on Reasoning and Planning Tasks](https://arxiv.org/abs/2402.08115) - paper
- [Online Rubrics Elicitation from Pairwise Comparisons](https://arxiv.org/abs/2510.07284) - paper
- [OPV: Outcome-based Process Verifier for Efficient Long Chain-of-Thought Verification](https://arxiv.org/abs/2512.10756) - paper
- [RealCritic: Towards Effectiveness-Driven Evaluation of Language Model Critiques](https://arxiv.org/abs/2501.14492) - paper [benchmark]
- [RefineBench: Evaluating Refinement Capability of Language Models via Checklists](https://arxiv.org/abs/2511.22173v1) - paper [benchmark]
- [ReflAct: World-Grounded Decision Making in LLM Agents via Goal-State Reflection](https://arxiv.org/abs/2505.15182) - paper
- [Reflect, Retry, Reward:Self-Improving LLMs via Reinforcement Learning](https://arxiv.org/abs/2505.24726) - paper
- [Reflection-Bench: Probing AI Intelligence with Reflection](https://arxiv.org/abs/2410.16270) - paper [recommended benchmark]
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) - paper
- [Retrieving, Rethinking and Revising: The Chain-of-Verification Can Improve Retrieval Augmented Generation](https://arxiv.org/abs/2410.05801) - paper
- [Review, Refine, Repeat: Understanding Iterative Decoding of AI Agents with Dynamic Evaluation and Selection](https://arxiv.org/abs/2504.01931) - paper; sources: 2
- [Rubrics as Rewards: Reinforcement Learning Beyond Verifiable Domains](https://arxiv.org/abs/2507.17746) - paper
- [SAMULE: Self-Learning Agents Enhanced by Multi-level Reflection](https://arxiv.org/abs/2509.20562) - paper
- [Self-critiquing models for assisting human evaluators](https://arxiv.org/abs/2206.05802) - paper
- [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) - paper
- [Self-Reflection in LLM Agents: Effects on Problem-Solving Performance](https://arxiv.org/abs/2405.06682) - paper
- [SmartSnap: Proactive Evidence Seeking for Self-Verifying Agents](https://arxiv.org/abs/2512.22322v1) - paper
- [T1: Tool-integrated Self-verification for Test-time Compute Scaling in Small Language Models](https://arxiv.org/abs/2504.04718) - paper
- [Teaching Large Language Models to Self-Debug](https://arxiv.org/abs/2304.05128) - paper
- [The ART of LLM Refinement: Ask, Refine, and Trust](https://arxiv.org/abs/2311.07961) - paper
- [Towards Uncertainty-Aware Language Agent](https://arxiv.org/abs/2401.14016) - paper
- [Understanding the Dark Side of LLMs’ Intrinsic Self-Correction](https://arxiv.org/abs/2412.14959) - paper
- [When AIs Judge AIs: The Rise of Agent-as-a-Judge Evaluation for LLMs](https://arxiv.org/abs/2508.02994) - paper [survey]
- [When Can LLMs Actually Correct Their Own Mistakes? A Critical Survey of Self-Correction of LLMs](https://arxiv.org/abs/2406.01297) - paper [survey]
- [Who’s Your Judge? On the Detectability of LLM-Generated Judgments](https://arxiv.org/abs/2509.25154) - paper

</details>

<details>
<summary><strong>Capability: Self Evolution</strong> - `capability-papers/self-evolution.md` - 71 links (70 papers, 1 resources)</summary>

- [A Comprehensive Survey of Self-Evolving AI Agents](https://arxiv.org/abs/2508.07407) - paper [survey]; sources: 2
- [A Self-Improving Coding Agent](https://arxiv.org/abs/2504.15228) - paper; sources: 2
- [A Survey of Self-Evolving Agents: On Path to Artificial Super Intelligence](https://arxiv.org/abs/2507.21046) - paper [survey]
- [A Survey on Self-Evolution of Large Language Models](https://arxiv.org/abs/2404.14387) - paper [survey]
- [A Systematic Survey of Automatic Prompt Optimization Techniques](https://arxiv.org/abs/2502.16923) - paper [survey]
- [A2Flow: Automating Agentic Workflow Generation via Self-Adaptive Abstraction Operators](https://arxiv.org/abs/2511.20693v1) - paper; sources: 2
- [AgentEvolver: Towards Efficient Self-Evolving Agent System](https://arxiv.org/abs/2511.10395v1) - paper; sources: 2
- [AgentGym: Evolving Large Language Model-based Agents across Diverse Environments.](https://arxiv.org/abs/2406.04151) - paper [benchmark]
- [Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models](https://arxiv.org/abs/2510.04618) - paper; sources: 2
- [Agents of Change:Self-Evolving LLM Agents for Strategic Planning](https://arxiv.org/abs/2506.04651) - paper
- [Agent²: An Agent-Generates-Agent Framework for Reinforcement Learning Automation](https://arxiv.org/abs/2509.13368) - paper; sources: 2
- [ALITA-G: Self-Evolving Generative Agent for Agent Generation](https://arxiv.org/abs/2510.23601) - paper
- [Alita: Generalist Agent Enabling Scalable Agentic Reasoning with Minimal Predefinition and Maximal Self-Evolution](https://arxiv.org/abs/2505.20286) - paper; sources: 2
- [Alloy: Generating Reusable Agent Workflows from User Demonstration](https://arxiv.org/abs/2510.10049) - paper
- [AlphaApollo: Orchestrating Foundation Models and Professional Tools into a Self-Evolving System for Deep Agentic Reasoning](https://arxiv.org/abs/2510.06261) - paper; sources: 2
- [AlphaEvolve: A coding agent for scientific and algorithmic discovery](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) - resource; sources: 2
- [Automatic Prompt Optimization via Heuristic Search: A Survey](https://arxiv.org/abs/2502.18746) - paper [survey]
- [AvaTaR: Optimizing LLM Agents for Tool Usage via Contrastive Reasoning](https://arxiv.org/abs/2406.11200) - paper
- [Buffer of Thoughts: Thought-Augmented Reasoning with Large Language Models](https://arxiv.org/abs/2406.04271) - paper
- [Building Self-Evolving Agents via Experience-Driven Lifelong Learning: A Framework and Benchmark](https://arxiv.org/abs/2508.19005) - paper [benchmark]; sources: 2
- [CASCADE: Cumulative Agentic Skill Creation through Autonomous Development and Evolution](https://arxiv.org/abs/2512.23880v1) - paper
- [CodeEvolve: An Open Source Evolutionary Coding Agent for Algorithm Discovery and Optimization](https://arxiv.org/abs/2510.14150) - paper
- [CoMAS: Co-Evolving Multi-Agent Systems via Interaction Rewards](https://arxiv.org/abs/2510.08529) - paper
- [Darwin Gödel Machine:Open-Ended Evolution of Self-Improving Agents](https://arxiv.org/abs/2505.22954) - paper; sources: 2
- [Divide, Optimize, Merge: Fine-Grained LLM Agent Optimization at Scale](https://arxiv.org/abs/2505.03973) - paper
- [Evo-Memory: Benchmarking LLM Agent Test-time Learning with Self-Evolving Memory](https://arxiv.org/abs/2511.20857v1) - paper; sources: 2
- [EVOAGENT: Towards Automatic Multi-Agent Generation via Evolutionary Algorithms](https://arxiv.org/abs/2406.14228) - paper
- [Evolution without an Oracle: Driving Effective Evolution with LLM Judges](https://arxiv.org/abs/2511.19489v1) - paper; sources: 2
- [EvolveSearch: An Iterative Self-Evolving Search Agent](https://arxiv.org/abs/2505.22501) - paper; sources: 4
- [Evolving Prompts In-Context: An Open-ended, Self-replicating Perspective](https://arxiv.org/abs/2506.17930) - paper
- [EvoX: Meta-Evolution for Automated Discovery](https://arxiv.org/abs/2602.23413) - paper
- [FLEX: Continuous Agent Evolution via Forward Learning from Experience](https://arxiv.org/abs/2511.06449v1) - paper; sources: 2
- [From Exploration to Mastery: Enabling LLMs to Master Tools via Self-Driven Interactions](https://arxiv.org/abs/2410.08197) - paper; sources: 2
- [GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning](https://arxiv.org/abs/2507.19457) - paper
- [GigaEvo: An Open Source Optimization Framework Powered By LLMs And Evolution Algorithms](https://arxiv.org/abs/2511.17592v1) - paper; sources: 2
- [HERAKLES: Hierarchical Skill Compilation for Open-ended LLM Agents](https://arxiv.org/abs/2508.14751v1) - paper; sources: 2
- [In Prospect and Retrospect: Reflective Memory Management for Long-term Personalized Dialogue Agents](https://arxiv.org/abs/2503.08026) - paper
- [Learning on the Job: An Experience-Driven, Self-Evolving Agent for Long-Horizon Tasks](https://arxiv.org/abs/2510.08002) - paper; sources: 2
- [Lifelong Learning of Large Language Model based Agents: A Roadmap](https://arxiv.org/abs/2501.07278) - paper
- [LLM Agents Beyond Utility: An Open-Ended Perspective](https://arxiv.org/abs/2510.14548) - paper; sources: 2
- [Local Prompt Optimization](https://arxiv.org/abs/2504.20355) - paper; sources: 2
- [MAGIC: Generating Self-Correction Guideline for In-Context Text-to-SQL](https://arxiv.org/abs/2406.12692) - paper
- [MARS: Memory-Enhanced Agents with Reflective Self-improvement](https://arxiv.org/abs/2503.19271) - paper
- [Meta-Design Matters:A Self-Design Multi-Agent System](http://arxiv.org/abs/2505.14996) - paper; sources: 2
- [Multi-Agent Evolve: LLM Self-Improve through Co-evolution](https://arxiv.org/abs/2510.23595) - paper
- [Offline Training of Language Model Agents with Functions as Learnable Weights](https://arxiv.org/abs/2402.11359) - paper; sources: 2
- [Position: Agentic Evolution is the Path to Evolving LLMs](https://arxiv.org/abs/2602.00359) - paper; sources: 2
- [Position: Truly Self-Improving Agents Require Intrinsic Metacognitive Learning](https://arxiv.org/abs/2506.05109) - paper
- [Real-Time Reasoning Agents in Evolving Environments](https://arxiv.org/abs/2511.04898v1) - paper; sources: 2
- [REPROMPT: Planning by Automatic Prompt Engineering for Large Language Models Agents](https://arxiv.org/abs/2406.11132) - paper
- [Rethinking Agent Design: From Top-Down Workflows to Bottom-Up Skill Evolution](https://arxiv.org/abs/2505.17673) - paper; sources: 2
- [Revisiting Prompt Optimization with Large Reasoning Models—A Case Study on Event Extraction](https://arxiv.org/abs/2504.07357) - paper; sources: 2
- [Scaling Environments for LLM Agents in the Era of Learning from Interaction: A Survey](https://arxiv.org/abs/2511.09586v1) - paper [survey]; sources: 2
- [SE-Agent: Self-Evolution Trajectory Optimization in Multi-Step Reasoning with LLM-Based Agents](https://arxiv.org/abs/2508.02085) - paper; sources: 2
- [Self Rewarding Self Improving](https://www.arxiv.org/abs/2505.08827) - paper; sources: 2
- [Self-Challenging Language Model Agents](https://arxiv.org/abs/2506.01716) - paper
- [Self-Generated In-Context Examples Improve LLM Agents for Sequential Decision-Making Tasks](https://www.arxiv.org/abs/2505.00234) - paper; sources: 2
- [SEW: Self-Evolving Agentic Workflows for Automated Code Generation](https://arxiv.org/abs/2505.18646) - paper; sources: 2
- [ShinkaEvolve: Towards Open-Ended And Sample-Efficient Program Evolution](https://arxiv.org/abs/2509.19349) - paper; sources: 2
- [Skill Discovery for Software Scripting Automation via Offline Simulations with LLMs](https://arxiv.org/abs/2504.20406) - paper; sources: 3
- [SkillWeaver: Web Agents can Self-Improve by Discovering and Honing Skills](https://arxiv.org/abs/2504.07079) - paper; sources: 2
- [Symbolic Learning Enables Self-Evolving Agents](https://arxiv.org/abs/2406.18532) - paper
- [System Prompt Optimization with Meta-Learning](https://www.arxiv.org/abs/2505.09666) - paper
- [The Future of Continual Learning in the Era of Foundation Models: Three Key Directions](https://arxiv.org/abs/2506.03320) - paper [survey]
- [ThetaEvolve: Test-time Learning on Open Problems](https://arxiv.org/abs/2511.23473v1) - paper; sources: 2
- [Toward Effective Tool-Integrated Reasoning via Self-Evolved Preference Learning](https://arxiv.org/abs/2509.23285) - paper; sources: 2
- [Toward Evaluative Thinking: Meta Policy Optimization with Evolving Reward Models](https://arxiv.org/abs/2504.20157) - paper; sources: 2
- [Towards Agentic Self-Learning LLMs in Search Environment](https://www.arxiv.org/abs/2510.14253) - paper
- [Towards General Agentic Intelligence via Environment Scaling](https://arxiv.org/abs/2509.13311) - paper; sources: 2
- [Unifying Tree Search Algorithm and Reward Design for LLM Reasoning: A Survey](https://arxiv.org/abs/2510.09988) - paper [survey]; sources: 2
- [Your Agent May Misevolve: Emergent Risks in Self-evolving LLM Agents](https://arxiv.org/abs/2509.26354) - paper; sources: 2

</details>

<details>
<summary><strong>Capability: Tool Use</strong> - `capability-papers/tool-use.md` - 70 links (70 papers, 0 resources)</summary>

- [MCP-Universe: Benchmarking Large Language Models with Real-World Model Context Protocol Servers](https://arxiv.org/abs/2508.14704) - paper [benchmark]
- [A Framework for Testing and Adapting REST APIs as LLM Tools](https://arxiv.org/abs/2504.15546) - paper
- [ACEBench: Who Wins the Match Point in Tool Learning?](https://arxiv.org/abs/2501.12851v1) - paper [benchmark]
- [Agent RL Scaling Law: Spontaneous Code Execution for Mathematical Problem Solving](https://arxiv.org/abs/2505.07773) - paper; sources: 2
- [Agentic Reasoning and Tool Integration for LLMs via Reinforcement Learning](https://www.arxiv.org/abs/2505.01441) - paper; sources: 2
- [An Empirical Study on Reinforcement Learning for Reasoning-Search Interleaved LLM Agents](https://www.arxiv.org/abs/2505.15117) - paper; sources: 2
- [An LLM Compiler for Parallel Function Calling](https://arxiv.org/abs/2312.04511) - paper
- [AnyTool: Self-Reflective, Hierarchical Agents for Large-Scale API Calls](https://arxiv.org/abs/2402.04253) - paper
- [ART: Automatic multi-step reasoning and tool-use for large language models](https://arxiv.org/abs/2303.09014) - paper
- [AutoSkill: Experience-Driven Lifelong Learning via Skill Self-Evolution](https://arxiv.org/abs/2603.01145) - paper; sources: 2
- [Beyond Perfect APIs: A Comprehensive Evaluation of LLM Agents Under Real-World API Complexity](https://arxiv.org/abs/2601.00268) - paper
- [BigCodeBench: Benchmarking Code Generation with Diverse Function Calls and Complex Instructions](https://arxiv.org/abs/2406.15877) - paper [benchmark]
- [Chain-of-Tools: Utilizing Massive Unseen Tools in the CoT Reasoning of Frozen Language Models](https://www.arxiv.org/abs/2503.16779) - paper
- [Chameleon: Plug-and-Play Compositional Reasoning with Large Language Models](https://arxiv.org/abs/2304.09842) - paper
- [CIBench: Evaluating Your LLMs with a Code Interpreter Plugin](https://arxiv.org/abs/2407.10499) - paper [benchmark]
- [CodeAgent: Enhancing Code Generation with Tool-Integrated Agent Systems for Real-World Repo-level Coding Challenges](https://arxiv.org/abs/2401.07339) - paper [benchmark]
- [CRAFT: Customizing LLMs by Creating and Retrieving from Specialized Toolsets](https://arxiv.org/abs/2309.17428) - paper
- [CREATOR: Tool Creation for Disentangling Abstract and Concrete Reasoning of Large Language Models](https://arxiv.org/abs/2305.14318) - paper
- [Distilling Tool Knowledge into Language Models via Back-Translated Traces](https://www.arxiv.org/abs/2506.19171) - paper
- [DynaSaur : Large Language Agents Beyond Predefined Actions](https://arxiv.org/abs/2411.01747) - paper
- [EASYTOOL: Enhancing LLM-Based Agents with Concise Tool Instruction](https://arxiv.org/abs/2401.06201) - paper
- [Executable Code Actions Elicit Better LLM Agents](https://arxiv.org/abs/2402.01030) - paper
- [Failure Makes the Agent Stronger: Enhancing Accuracy through Structured Reflection for Reliable Tool Interactions](https://arxiv.org/abs/2509.18847) - paper
- [Granite-Function Calling Model: Introducing Function Calling Abilities via Multi-task Learning of Granular Tasks](https://arxiv.org/abs/2407.00121) - paper
- [GTA: A Benchmark for General Tool Agents](https://arxiv.org/abs/2407.08713) - paper [recommended benchmark]
- [Incentivizing Agentic Reasoning in LLM Judges via Tool-Integrated Reinforcement Learning](https://arxiv.org/abs/2510.23038) - paper
- [Inducing Programmatic Skills for Agentic Tasks](https://arxiv.org/abs/2504.06821) - paper; sources: 2
- [Knowledge Navigator: LLM-guided Browsing Framework for Exploratory Search in Scientific Literature](https://arxiv.org/abs/2408.15836) - paper
- [Large language models as tool makers](https://arxiv.org/abs/2305.17126) - paper
- [LiveMCPBench: Can Agents Navigate an Ocean of MCP Tools?](https://arxiv.org/abs/2508.01780) - paper [benchmark]
- [LLM Agents Making Agent Tools](https://arxiv.org/abs/2502.11705) - paper
- [LLMs in the Imaginarium: Tool Learning through Simulated Trial and Error](https://arxiv.org/abs/2403.04746) - paper
- [Making REST APIs Agent-Ready: From OpenAPI to Model Context Protocol Servers for Tool-Augmented LLMs](https://www.arxiv.org/abs/2507.16044) - paper; sources: 2
- [MCP-AgentBench: Evaluating Real-World Language Agent Performance with MCP-Mediated Tools](https://arxiv.org/abs/2509.09734) - paper
- [MCP-Bench: Benchmarking Tool-Using LLM Agents with Complex Real-World Tasks via MCP Servers](https://www.arxiv.org/abs/2508.20453) - paper [benchmark]
- [MCPMark: A Benchmark for Stress-Testing Realistic and Comprehensive MCP Use](https://arxiv.org/abs/2509.24002) - paper [benchmark]
- [MIRROR: Multi-agent Intra- and Inter-Reflection for Optimized Reasoning in Tool Learning](https://arxiv.org/abs/2505.20670) - paper; sources: 2
- [MRKL Systems: A modular, neuro-symbolic architecture that combines large language models, external knowledge sources and discrete reasoning](https://arxiv.org/abs/2205.00445) - paper
- [Nemotron-Research-Tool-N1: Exploring Tool-Using Language Models with Reinforced Reasoning](https://arxiv.org/abs/2505.00024) - paper; sources: 2
- [OctoTools: An Agentic Framework with Extensible Tools for Complex Reasoning](https://arxiv.org/abs/2502.11271) - paper
- [On the Robustness of Agentic Function Calling](https://arxiv.org/abs/2504.00914) - paper
- [OTC: Optimal Tool Calls via Reinforcement Learning](https://arxiv.org/abs/2504.14870) - paper; sources: 2
- [PAL: Program-aided Language Models](https://arxiv.org/abs/2311.09553) - paper
- [Re-Invoke: Tool Invocation Rewriting for Zero-Shot Tool Retrieval](https://arxiv.org/abs/2408.01875) - paper
- [Reinforced Internal-External Knowledge Synergistic Reasoning for Efficient Adaptive Search Agent](https://www.arxiv.org/abs/2505.07596) - paper; sources: 2
- [ReTool: Reinforcement Learning for Strategic Tool Use in LLMs](https://arxiv.org/abs/2504.11536) - paper
- [SkillCraft: Can LLM Agents Learn to Use Tools Skillfully?](https://arxiv.org/abs/2603.00718) - paper; sources: 2
- [SkillNet: Create, Evaluate, and Connect AI Skills](https://arxiv.org/abs/2603.04448) - paper; sources: 2
- [SMART: Self-Aware Agent for Tool Overuse Mitigation](https://arxiv.org/abs/2502.11435) - paper
- [Talm: Tool augmented language models](https://arxiv.org/abs/2205.12255) - paper
- [TheMCPCompany: Creating General-purpose Agents with Task-specific Tools](https://arxiv.org/abs/2510.19286) - paper
- [ThinkGeo : Evaluating Tool-Augmented Agents for Remote Sensing Tasks](https://arxiv.org/abs/2505.23752) - paper [benchmark]
- [Tool Documentation Enables Zero-Shot Tool-Usage with Large Language Models](https://arxiv.org/abs/2308.00675) - paper
- [Tool Learning with Large Language Models: A Survey](https://arxiv.org/abs/2405.17935) - paper [survey]
- [Tool-Star: Empowering LLM-Brained Multi-Tool Reasoner via Reinforcement Learning](https://arxiv.org/abs/2505.16410) - paper; sources: 2
- [ToolACE: Winning the Points of LLM Function Calling](https://arxiv.org/abs/2409.00920) - paper
- [Toolformer: Language models can teach themselves to use tools](https://arxiv.org/abs/2302.04761) - paper
- [ToolFuzz - Automated Agent Tool Testing](https://arxiv.org/abs/2503.04479) - paper
- [ToolHop: A Query-Driven Benchmark for Evaluating Large Language Models in Multi-Hop Tool Use](https://arxiv.org/abs/2501.02506) - paper [benchmark]
- [ToolLibGen: Scalable Automatic Tool Creation and Aggregation for LLM Reasoning](https://arxiv.org/abs/2510.07768) - paper
- [ToolLLM: Facilitating Large Language Models to Master 16000+ Real-World APIs.](https://arxiv.org/abs/2307.16789) - paper [benchmark]
- [ToolRL: Reward is All Tool Learning Needs](https://arxiv.org/abs/2504.13958) - paper; sources: 2
- [ToolSandbox: A Stateful, Conversational, Interactive Evaluation Benchmark for LLM Tool Use Capabilities](https://arxiv.org/abs/2408.04682) - paper [benchmark]
- [ToRA: A Tool-Integrated Reasoning Agent for Mathematical Problem Solving](https://arxiv.org/abs/2309.17452) - paper
- [Tulip Agent: Enabling LLM-Based Agents to Solve Tasks Using Large Tool Libraries](https://arxiv.org/abs/2407.21778) - paper
- [Understanding Tool-Integrated Reasoning](https://arxiv.org/abs/2508.19201) - paper
- [VisualToolAgent (VisTA): A Reinforcement Learning Framework for Visual Tool Selection](https://www.arxiv.org/abs/2505.20289) - paper; sources: 2
- [WebThinker: Empowering Large Reasoning Models with Deep Research Capability](https://arxiv.org/abs/2504.21776) - paper
- [WORLDAPIS: The World Is Worth How Many APIs? A Thought Experiment](https://arxiv.org/abs/2407.07778) - paper
- [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045) - paper [benchmark]

</details>

<details>
<summary><strong>Lecture: 2025_Trend</strong> - `lectures/2025_trend.md` - 4 links (3 papers, 1 resources)</summary>

- [MARK: Memory Augmented Refinement of Knowledge](https://arxiv.org/abs/2505.05177) - paper
- [MemEngine: A Unified and Modular Library for Developing Advanced Memory of LLM-based Agents](https://www.arxiv.org/abs/2505.02099) - paper
- [Rethinking Memory in AI: Taxonomy, Operations, Topics, and Future Directions](https://arxiv.org/abs/2505.00675) - paper [survey]
- [Welcome to the Era of Experience](https://storage.googleapis.com/deepmind-media/Era-of-Experience%20/The%20Era%20of%20Experience%20Paper.pdf) - resource; sources: 2

</details>

<details>
<summary><strong>Lecture: Tutorial Lecture</strong> - `lectures/tutorial-lecture.md` - 32 links (1 papers, 31 resources)</summary>

- [A practical guide to building agents](https://cdn.openai.com/business-guides-and-resources/a-practical-guide-to-building-agents.pdf) - resource
- [Advancing Natural Language Interfaces with Language Models as Agents](https://docs.google.com/presentation/d/1wiEMUclKUjxhcPhFigqwOwyA8GacNc9eHIuRXa2nxQw/edit?usp=sharing) - resource
- [Advancing Natural Language Interfaces with Language Models as Agents](https://taoyds.github.io/) - resource; sources: 2
- [Agentic Design Patterns(Part1-5)](https://www.deeplearning.ai/the-batch/how-agents-can-improve-llm-performance/) - resource
- [AI-Agentic-Design-Patterns-with-AutoGen](https://github.com/ksm26/AI-Agentic-Design-Patterns-with-AutoGen) - resource
- [AIエージェントを現場に導入する目線とは](https://speakerdeck.com/masahiro_nishimi/aiezientowoxian-chang-nidao-ru-surumu-xian-toha) - resource
- [Artificial Intelligence Index Report 2025](https://arxiv.org/pdf/2504.07139) - paper
- [Awesome LLM Apps](https://github.com/Shubhamsaboo/awesome-llm-apps/tree/main) - resource
- [GenAI_Agents](https://github.com/NirDiamant/GenAI_Agents) - resource
- [Generalist Multimodal Models](https://multimodalagentai.github.io/files/YongJaeLee_CVPR2024_Tutorial_GeneralistAgentAI.pdf) - resource
- [ICLR2024 LLMエージェントの研究動向](https://speakerdeck.com/masatoto/iclr2024-llmezientonoyan-jiu-dong-xiang) - resource
- [langgraph-agents-with-amazon-bedrock](https://github.com/aws-samples/langgraph-agents-with-amazon-bedrock) - resource
- [Language Agents: Foundations, Prospects, and Risks](https://language-agent-tutorial.github.io/) - resource
- [Language Agents: Foundations, Prospects, and Risks](https://ysu1989.github.io/resources/language_agents_YuSu_2024.pdf) - resource
- [Language Models meet World Models (and Agent Models)](https://drive.google.com/file/d/1jPS_MfAQQKIhMfx9B--0loePank9zMLs/view) - resource
- [Language Models meet World Models (and Agent Models)](https://sites.google.com/view/aaai2024worldmodel/home) - resource
- [Language-based AI Agents and Large Action Models](https://multimodalagentai.github.io/) - resource; sources: 2
- [Language-based AI Agents and Large Action Models](https://multimodalagentai.github.io/files/JuanCarlosNiebles_CVPR2024_Tutorial_GeneralistAgentAI.pdf) - resource
- [Large Language Model Agents (MOOC)](https://rdi.berkeley.edu/llm-agents-mooc/slides/llm_agent_history.pdf) - resource
- [Large Language Model Agents (MOOC)](https://rdi.berkeley.edu/llm-agents/f24) - resource
- [LLM Powered Autonomous Agents(Lil'Log)](https://lilianweng.github.io/posts/2023-06-23-agent/) - resource
- [LLMマルチエージェントを俯瞰する](https://speakerdeck.com/masatoto/llmmarutiezientowofu-kan-suru) - resource
- [Neuro-Symbolic Approaches: Large Language Models + Tool Use](https://wenting-zhao.github.io/complex-reasoning-tutorial/slides/6.pdf) - resource
- [On the role of Large Language Models in Planning](https://www.dropbox.com/scl/fi/0q1m06kuivptk2s5lj7w2/AAAI24-llm-tutorial-rao.pdf?rlkey=xodqr06pf0qnoz82j2ljypgmd&e=1&dl=0) - resource
- [On the role of Large Language Models in Planning](https://yochan-lab.github.io/tutorial/ICML-2024/index.html) - resource
- [Overview and Introcution to LLM Tool Use and Agents (Agent Workshop@CMU)](https://cmu-agent-workshop.github.io/) - resource
- [Overview and Introcution to LLM Tool Use and Agents (Agent Workshop@CMU)](https://cmu-agent-workshop.github.io/cmu-agent-workshop-2024-tutorial.pdf) - resource
- [いまこそ学ぶLLMベースのAIエージェント入門―基本的なしくみ／開発ツール／有名なOSSや論文の紹介](https://speakerdeck.com/os1ma/imakosoxue-bullmbesunoaiezientoru-men-ji-ben-de-nasikumi-slash-kai-fa-turu-slash-you-ming-naossyalun-wen-noshao-jie) - resource
- [コード生成を伴うLLMエージェント - 2024.07.18 Tokyo AI](https://speakerdeck.com/smiyawaki0820/kodosheng-cheng-woban-u-llm-eziento-2024-dot-07-dot-18-tokyo-ai) - resource
- [ヘルプデスクの事例で学ぶAIエージェント](https://speakerdeck.com/masatoto/herupudesukunoshi-li-dexue-buaieziento) - resource
- [マルチモーダル / AI Agent / LLMOps 3つの技術トレンドで理解するLLMの今後の展望](https://speakerdeck.com/hirosatogamo/llmops-3tunoji-shu-torendodeli-jie-surullmnojin-hou-nozhan-wang) - resource
- [生成AIエージェントの現状を俯瞰する](https://speakerdeck.com/isidaitc/sheng-cheng-aiezientonoxian-zhuang-wofu-kan-suru) - resource

</details>

<details>
<summary><strong>README highlights</strong> - `README.md` - 194 links (149 papers, 45 resources)</summary>

- [2025 Highlights: 04/25 to 12/25](https://github.com/masamasa59/ai-agent-papers/blob/main/lectures/2025_trend.md) - resource
- [A Self-Evolving Framework for Efficient Terminal Agents via Observational Context Compression](https://arxiv.org/abs/2604.19572) - paper; sources: 3
- [A Visionary Look at Vibe Researching](https://arxiv.org/abs/2604.00945) - paper; sources: 2
- [Accelerating Scientific Research with Gemini: Case Studies and Common Techniques](https://arxiv.org/abs/2602.03837) - paper; sources: 2
- [Active Context Compression: Autonomous Memory Management in LLM Agents](https://arxiv.org/abs/2601.07190v1) - paper; sources: 3
- [Adaptation of Agentic AI: A Survey of Post-Training, Memory, and Skills](https://arxiv.org/abs/2512.16301v1) - paper [survey]; sources: 3
- [AdaptEvolve: Improving Efficiency of Evolutionary AI Agents through Adaptive Model Selection](https://arxiv.org/abs/2602.11931) - paper; sources: 2
- [AEL: Agent Evolving Learning for Open-Ended Environments](https://arxiv.org/abs/2604.21725) - paper; sources: 4
- [Agent Evaluation](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/evaluation.md) - resource
- [Agent Skills for Large Language Models: Architecture, Acquisition, Security, and the Path Forward](https://arxiv.org/abs/2602.12430) - paper [survey]; sources: 3
- [Agent Skills: A Data-Driven Analysis of Claude Skills for Extending Large Language Model Functionality](https://arxiv.org/abs/2602.08004) - paper; sources: 4
- [Agent Tuning](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/learning.md) - resource
- [Agent-Ops](https://github.com/masamasa59/ai-agent-papers/blob/main/agent-frameworks/agent-framework.md#agent-ops--ux) - resource
- [Agent-World: Scaling Real-World Environment Synthesis for Evolving General Agent Intelligence](https://arxiv.org/abs/2604.18292) - paper; sources: 4
- [AgentFactory: A Self-Evolving Framework Through Executable Subagent Accumulation and Reuse](https://arxiv.org/abs/2603.18000) - paper; sources: 3
- [Agentic AI and Machine Learning for Accelerated Materials Discovery and Applications](https://arxiv.org/abs/2601.09027) - paper; sources: 3
- [Agentic AI and the next intelligence explosion](https://arxiv.org/abs/2603.20639) - paper; sources: 2
- [Agentic AI Systems](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/agentic-ai-system.md) - resource
- [Agentic Memory: Learning Unified Long-Term and Short-Term Memory Management for Large Language Model Agents](https://arxiv.org/abs/2601.01885) - paper; sources: 4
- [Agentic Reasoning for Large Language Models](https://arxiv.org/abs/2601.12538v1) - paper [survey]; sources: 2
- [Agentic Scientific Simulation: Execution-Grounded Model Construction and Reconstruction](https://arxiv.org/abs/2603.00214) - paper; sources: 2
- [AGENTRX: Diagnosing AI Agent Failures from Execution Trajectories](https://arxiv.org/abs/2602.02475) - paper [benchmark]; sources: 2
- [AIRS-Bench: a Suite of Tasks for Frontier AI Research Science Agents](https://arxiv.org/abs/2602.06855) - paper [benchmark]; sources: 2
- [An Empirical Study of Interaction Smells in Multi-Turn Human-LLM Collaborative Code Generation](https://arxiv.org/abs/2603.09701) - paper; sources: 2
- [AORCHESTRA: Automating Sub-Agent Creation for Agentic Orchestration](https://arxiv.org/abs/2602.03786) - paper; sources: 3
- [API Agents](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/api-agents.md) - resource
- [Are We All Using Agents the Same Way? An Empirical Study of Core and Peripheral Developers’ Use of Coding Agents](https://arxiv.org/abs/2601.20106) - paper; sources: 2
- [Argumentative Human-AI Decision-Making: Toward AI Agents That Reason With Us, Not For Us](https://arxiv.org/abs/2603.15946) - paper; sources: 2
- [ASI-Evolve: AI Accelerates AI](https://arxiv.org/abs/2603.29640) - paper; sources: 3
- [Ask or Assume? Uncertainty-Aware Clarification-Seeking in Coding Agents](https://arxiv.org/abs/2603.26233) - paper; sources: 2
- [AtomMem : Learnable Dynamic Agentic Memory with Atomic Memory Operation](https://arxiv.org/abs/2601.08323v1) - paper; sources: 3
- [Auto Researching, not hyperparameter tuning: Convergence Analysis of 10,000 LLM-Guided ML Experiments](https://arxiv.org/abs/2603.15916) - paper; sources: 2
- [AutoAgent: Evolving Cognition and Elastic Memory Orchestration for Adaptive Agents](https://arxiv.org/abs/2603.09716) - paper; sources: 5
- [AutoRefine: From Trajectories to Reusable Expertise for Continual LLM Agent Refinement](https://arxiv.org/abs/2601.22758) - paper; sources: 3
- [Awesome LLM agents](https://github.com/kaushikb11/awesome-llm-agents) - resource
- [Awesome LLM-Powered Agent](https://github.com/hyp1231/awesome-llm-powered-agent/) - resource
- [AwesomeLit: Towards Hypothesis Generation with Agent-Supported Literature Research](https://arxiv.org/abs/2603.22648) - paper; sources: 2
- [Beyond Bug Fixes: An Empirical Investigation of Post-Merge Code Quality Issues in Agent-Generated Pull Requests](https://arxiv.org/abs/2601.20109) - paper; sources: 2
- [Beyond Static Tools: Test-Time Tool Evolution for Scientific Reasoning](https://arxiv.org/abs/2601.07641v1) - paper; sources: 3
- [Beyond Training: Enabling Self-Evolution of Agents with MOBIMEM](https://arxiv.org/abs/2512.15784v1) - paper; sources: 4
- [BILEVEL OPTIMIZATION OF AGENT SKILLS VIA MONTE CARLO TREE SEARCH](https://arxiv.org/abs/2604.15709) - paper; sources: 6
- [Building Effective AI Coding Agents for the Terminal: Scaffolding, Harness, Context Engineering, and Lessons Learned](https://arxiv.org/abs/2603.05344) - paper; sources: 3
- [Can Agentic AI Match the Performance of Human Data Scientists?](https://arxiv.org/abs/2512.20959v1) - paper; sources: 3
- [Can AI Scientist Agents Learn from Lab-in-the-Loop Feedback? Evidence from Iterative Perturbation Discovery](https://arxiv.org/abs/2603.26177) - paper; sources: 2
- [Co-Evolving LLM Decision and Skill Bank Agents for Long-Horizon Tasks](https://arxiv.org/abs/2604.20987) - paper; sources: 6
- [Controllable Memory Usage: Balancing Anchoring and Innovation in Long-Term Human-Agent Interaction](https://arxiv.org/abs/2601.05107) - paper; sources: 3
- [Controlled Self-Evolution for Algorithmic Code Optimization](https://arxiv.org/abs/2601.07348v4) - paper; sources: 3
- [CORAL: Towards Autonomous Multi-Agent Evolution for Open-Ended Discovery](https://arxiv.org/abs/2604.01658) - paper; sources: 4
- [Data Agents](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/data-agents.md) - resource
- [Deep Research Agents](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/deep-research-agents.md) - resource
- [Deep research Trends Report (JA)](https://github.com/masamasa59/ai-agent-papers/blob/main/newsletters/feb_2026/deep_research.md) - resource
- [Deep Research: A Systematic Survey](https://arxiv.org/abs/2512.02038v1) - paper [survey]; sources: 3
- [DeepInnovator: Triggering the Innovative Capabilities of LLMs](https://arxiv.org/abs/2602.18920) - paper; sources: 2
- [DeepXiv-SDK: An Agentic Data Interface for Scientific Literature](https://arxiv.org/abs/2603.00084) - paper; sources: 2
- [DeltaEvolve: Accelerating Scientific Discovery through Momentum-Driven Evolution](https://arxiv.org/abs/2602.02919) - paper; sources: 2
- [Digital Agents](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/digital-agents.md) - resource
- [Discovering Novel LLM Experts via Task-Capability Convolution](https://arxiv.org/abs/2604.14969) - paper; sources: 3
- [Embodied Agents](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/embodied-agents.md) - resource
- [Empirical-MCTS: Continuous Agent Evolution via Dual-Experience Monte Carlo Tree Search](https://arxiv.org/abs/2602.04248) - paper; sources: 3
- [Enterprise Agents](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/enterprise-agents.md) - resource
- [Environment](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/environment.md) - resource
- [Evaluating Large Language Models in Scientific Discovery](https://arxiv.org/abs/2512.15567v1) - paper [benchmark]; sources: 3
- [EVOAGENT: AN EVOLVABLE AGENT FRAMEWORK WITH SKILL LEARNING AND MULTI-AGENT DELEGATION](https://arxiv.org/abs/2604.20133) - paper; sources: 6
- [Evolutionary System Prompt Learning can Facilitate Reinforcement Learning for LLMs](https://arxiv.org/abs/2602.14697) - paper; sources: 2
- [Evolving Deception: When Agents Evolve, Deception Wins](https://arxiv.org/abs/2603.05872) - paper; sources: 4
- [Evolving Excellence: Automated Optimization of LLM-based Agents](https://arxiv.org/abs/2512.09108v1) - paper; sources: 3
- [EvoRoute: Experience-Driven Self-Routing LLM Agent Systems](https://arxiv.org/abs/2601.02695) - paper; sources: 3
- [EvoScientist: Towards Multi-Agent Evolving AI Scientists for End-to-End Scientific Discovery](https://arxiv.org/abs/2603.08127) - paper; sources: 5
- [EvoSkill: Automated Skill Discovery for Multi-Agent Systems](https://arxiv.org/abs/2603.02766) - paper; sources: 5
- [EvoSkills: Self-Evolving Agent Skills via Co-Evolutionary Verification](https://arxiv.org/abs/2604.01687) - paper; sources: 6
- [EVOSPARK: Endogenous Interactive Agent Societies for Unified Long-Horizon Narrative Evolution](https://arxiv.org/abs/2604.12776) - paper; sources: 3
- [Experience Compression Spectrum: Unifying Memory, Skills, and Rules in LLM Agents](https://arxiv.org/abs/2604.15877) - paper; sources: 4
- [Experiential Reflective Learning for Self-Improving LLM Agents](https://arxiv.org/abs/2603.24639) - paper; sources: 3
- [Financial Agents](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/finance-agents.md) - resource
- [Fine-Mem: Fine-Grained Feedback Alignment for Long-Horizon Memory Management](https://arxiv.org/abs/2601.08435v1) - paper; sources: 3
- [FIRE-Bench: Evaluating Agents on the Rediscovery of Scientific Insights](https://arxiv.org/abs/2602.02905) - paper [benchmark]; sources: 2
- [FlowPIE: Test-Time Scientific Idea Evolution with Flow-Guided Literature Exploration](https://arxiv.org/abs/2603.29557) - paper; sources: 3
- [From Human-Human Collaboration to Human-Agent Collaboration: A Vision, Design Philosophy, and an Empirical Framework for Achieving Successful Partnerships Between Humans and LLM Agents](https://arxiv.org/abs/2602.05987) - paper; sources: 2
- [From Skill Text to Skill Structure: The Scheduling-Structural-Logical Representation for Agent Skills](https://arxiv.org/abs/2604.24026) - paper; sources: 3
- [From Storage to Experience: A Survey on the Evolution of LLM Agent Memory Mechanisms](https://www.preprints.org/manuscript/202601.0618) - paper [survey]; sources: 6
- [Frontier-Eng: Benchmarking Self-Evolving Agents on Real-World Engineering Tasks with Generative Optimization](https://arxiv.org/abs/2604.12290) - paper [benchmark]; sources: 3
- [Generating Literature-Driven Scientific Theories at Scale](https://arxiv.org/abs/2601.16282) - paper; sources: 4
- [Grounding LLMs in Scientific Discovery via Embodied Actions](https://arxiv.org/abs/2602.20639) - paper; sources: 2
- [GUI Agents](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/digital-agents.md#computer-controlled-app-based-agents) - resource
- [Guided Self-Evolving LLMs with Minimal Human Supervision](https://arxiv.org/abs/2512.02472v1) - paper; sources: 3
- [HLER: Human-in-the-Loop Economic Research via Multi-Agent Pipelines for Empirical Discovery](https://arxiv.org/abs/2603.07444) - paper; sources: 2
- [HORIZONBENCH: Long-Horizon Personalization with Evolving Preferences](https://arxiv.org/abs/2604.17283) - paper [benchmark]; sources: 3
- [How do Agents Refactor: An Empirical Study](https://arxiv.org/abs/2601.20160) - paper; sources: 2
- [How Far Are We from Genuinely Useful Deep Research Agents?](https://arxiv.org/abs/2512.01948v1) - paper [recommended]; sources: 3
- [How Well Do Agentic Skills Work in the Wild: Benchmarking LLM Skill Usage in Realistic Settings](https://arxiv.org/abs/2604.04323) - paper; sources: 3
- [Human-Data Interaction, Exploration, and Visualization in the AI Era: Challenges and Opportunities](https://arxiv.org/abs/2603.05542) - paper; sources: 3
- [HyperAgents](https://arxiv.org/abs/2603.19461) - paper; sources: 3
- [Ideation](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/ideation.md) - resource
- [Ideation Trends Report (JA)](https://github.com/masamasa59/ai-agent-papers/blob/main/newsletters/feb_2026/ideation_trends.md) - resource
- [Improved Bug Localization with AI Agents Leveraging Hypothesis and Dynamic Cognition](https://arxiv.org/abs/2601.12522v1) - paper; sources: 4
- [Inference-Time Scaling of Verification: Self-Evolving Deep Research Agents via Test-Time Rubric-Guided Verification](https://arxiv.org/abs/2601.15808) - paper; sources: 4
- [Inside Out: Evolving User-Centric Core Memory Trees for Long-Term Personalized Dialogue Systems](https://arxiv.org/abs/2601.05171) - paper; sources: 3
- [Insight Agents: An LLM-Based Multi-Agent System for Data Insights](https://arxiv.org/abs/2601.20048) - paper; sources: 3
- [Intelligent AI Delegation](https://arxiv.org/abs/2602.11865) - paper; sources: 2
- [InterDeepResearch: Enabling Human-Agent Collaborative Information Seeking through Interactive Deep Research](https://arxiv.org/abs/2603.12608) - paper; sources: 3
- [Invisible Failures in Human–AI Interactions](https://arxiv.org/abs/2603.15423) - paper; sources: 2
- [IV Co-Scientist: Multi-Agent LLM Framework for Causal Instrumental Variable Discovery](https://arxiv.org/abs/2602.07943) - paper; sources: 2
- [JENIUS AGENT: Towards Experience-Driven Accuracy Optimization in Real-World Scenarios](https://arxiv.org/abs/2601.01857) - paper; sources: 3
- [Large Language Model Agents Are Not Always Faithful Self-Evolvers](https://arxiv.org/abs/2601.22436) - paper; sources: 3
- [Learn Like Humans: Use Meta-cognitive Reflection for Efficient Self-Improvement](https://arxiv.org/abs/2601.11974v1) - paper; sources: 3
- [Learning to Discover at Test Time](https://arxiv.org/abs/2601.16175) - paper; sources: 3
- [Live-Evo: Online Evolution of Agentic Memory from Continuous Feedback](https://arxiv.org/abs/2602.02369) - paper; sources: 3
- [LLM Agents Papers](https://github.com/zjunlp/LLMAgentPapers) - resource
- [LLM Review: Enhancing Creative Writing via Blind Peer Review Feedback](https://arxiv.org/abs/2601.08003v1) - paper; sources: 2
- [LLM-in-Sandbox Elicits General Agentic Intelligence](https://arxiv.org/abs/2601.16206v1) - paper; sources: 2
- [MAD](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/multi-agent.md#mad) - resource
- [Measuring Agents in Production](https://arxiv.org/abs/2512.04123v1) - paper [recommended]; sources: 3
- [MemEvolve: Meta-Evolution of Agent Memory Systems](https://arxiv.org/abs/2512.18746v1) - paper; sources: 4
- [MemoBrain: Executive Memory as an Agentic Brain for Reasoning](https://arxiv.org/abs/2601.08079v1) - paper; sources: 3
- [Memory](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/memory.md) - resource
- [Memory in the Age of AI Agents: A Survey Forms, Functions and Dynamics](https://arxiv.org/abs/2512.13564v1) - paper [survey]; sources: 3
- [Memory Matters More: Event-Centric Memory as a Logic Map for Agent Searching and Reasoning](https://www.arxiv.org/abs/2601.04726) - paper; sources: 3
- [Memory Trends Report (JA)](https://github.com/masamasa59/ai-agent-papers/blob/main/newsletters/jan_2026/memory_trends.md) - resource
- [MEMRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory](https://arxiv.org/abs/2601.03192) - paper; sources: 6
- [MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents](https://arxiv.org/abs/2602.02474) - paper; sources: 3
- [MetaClaw: Just Talk -- An Agent That Meta-Learns and Evolves in the Wild](https://arxiv.org/abs/2603.17187) - paper; sources: 5
- [MineNPC-Task: Task Suite for Memory-Aware Minecraft Agents](https://arxiv.org/abs/2601.05215) - paper; sources: 3
- [Mobile Agents](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/digital-agents.md#mobile-based-agents) - resource
- [Multi-Agent](https://github.com/masamasa59/ai-agent-papers/blob/main/agent-frameworks/agent-framework.md#multi-agents) - resource
- [Multi-Agents](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/multi-agent.md) - resource
- [OpenClaw-RL: Train Any Agent Simply by Talking](https://arxiv.org/abs/2603.10165) - paper; sources: 2
- [OpenNovelty: An LLM-powered Agentic System for Verifiable Scholarly Novelty Assessment](https://www.arxiv.org/abs/2601.01576) - paper; sources: 4
- [Optimizing Agentic Workflows using Meta-tools](https://arxiv.org/abs/2601.22037v1) - paper; sources: 4
- [PACEvolve: Enabling Long-Horizon Progress-Aware Consistent Evolution](https://arxiv.org/abs/2601.10657v1) - paper; sources: 6
- [Perception](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/perception.md) - resource
- [Planning](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/planning.md) - resource
- [PolicyBank: Evolving Policy Understanding for LLM Agents](https://arxiv.org/abs/2604.15505) - paper; sources: 3
- [Prediction Trends Report (JA)](https://github.com/masamasa59/ai-agent-papers/blob/main/newsletters/feb_2026/prediction_trends.md) - resource
- [Prism: An Evolutionary Memory Substrate for Multi-Agent Open-Ended Discovery](https://arxiv.org/abs/2604.19795) - paper; sources: 6
- [Probing the Future of Meta-Analysis: Eliciting Design Principles via an Agentic Research IDE](https://arxiv.org/abs/2601.18239) - paper; sources: 2
- [Problem Solving](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/multi-agent.md#problem-solving) - resource
- [Profile](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/profile.md) - resource
- [Progressive Ideation using an Agentic AI Framework for Human-AI Co-Creation](https://arxiv.org/abs/2601.00475) - paper; sources: 3
- [Proof of Time: A Benchmark for Evaluating Scientific Idea Judgments](https://arxiv.org/abs/2601.07606v1) - paper; sources: 3
- [Reasoning](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/reasoning.md) - resource
- [Red Skills or Blue Skills? A Dive Into Skills Published on ClawHub](https://arxiv.org/abs/2604.13064) - paper; sources: 3
- [Reinforcement Learning for Self-Improving Agent with Skill Library](https://arxiv.org/abs/2512.17102v1) - paper; sources: 3
- [Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution](https://arxiv.org/abs/2512.10696) - paper; sources: 4
- [Research Agents](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/research-agents.md) - resource
- [Rethinking the AI Scientist: Interactive Multi-Agent Workflows for Scientific Discovery](https://www.arxiv.org/abs/2601.12542) - paper; sources: 4
- [Safety](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/safety.md) - resource
- [Sci-Reasoning: A Dataset Decoding AI Innovation Patterns](https://arxiv.org/abs/2601.04577v1) - paper; sources: 4
- [SciVisAgentBench: A Benchmark for Evaluating Scientific Data Analysis and Visualization Agents](https://arxiv.org/abs/2603.29139) - paper [benchmark]; sources: 2
- [SCOPE: Prompt Evolution for Enhancing Agent Effectiveness](https://arxiv.org/abs/2512.15374v1) - paper; sources: 3
- [SEA-Eval: A Benchmark for Evaluating Self-Evolving Agents Beyond Episodic Assessment](https://arxiv.org/abs/2604.08988) - paper [benchmark]; sources: 3
- [Search](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/search.md) - resource
- [Self-Consolidation for Self-Evolving Agents](https://arxiv.org/abs/2602.01966) - paper; sources: 2
- [Self-Correction](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/self-correction.md) - resource
- [Self-Evolution](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/self-evolution.md#self-evolution-self-improvement) - resource
- [Self-Evolution Trends Report (JA)](https://github.com/masamasa59/ai-agent-papers/blob/main/newsletters/jan_2026/self_evolution_trends.md) - resource
- [Self-Evolving LLM Memory Extraction Across Heterogeneous Tasks](https://arxiv.org/abs/2604.11610) - paper; sources: 5
- [Self-Evolving Multi-Agent Framework for Efficient Decision Making in Real-Time Strategy Scenarios](https://arxiv.org/abs/2603.23875) - paper; sources: 3
- [SERA: Soft-Verified Efficient Repository Agents](https://arxiv.org/abs/2601.20789v1) - paper; sources: 2
- [SimpleMem: Efficient Lifelong Memory for LLM Agents](https://arxiv.org/abs/2601.02553) - paper; sources: 3
- [Single-Agent](https://github.com/masamasa59/ai-agent-papers/blob/main/agent-frameworks/agent-framework.md#single-agents) - resource
- [Skill Retrieval Augmentation for Agentic AI](https://arxiv.org/abs/2604.24594) - paper; sources: 3
- [SKILL0: In-Context Agentic Reinforcement Learning for Skill Internalization](https://arxiv.org/abs/2604.02268) - paper; sources: 3
- [SkillClaw: Let Skills Evolve Collectively with Agentic Evolver](https://arxiv.org/abs/2604.08377) - paper; sources: 6
- [SKILLFLOW: Benchmarking Lifelong Skill Discovery and Evolution for Autonomous Agents](https://arxiv.org/abs/2604.17308) - paper [benchmark]; sources: 4
- [SkillLearnBench: Benchmarking Continual Learning Methods for Agent Skill Generation on Real-World Tasks](https://arxiv.org/abs/2604.20087) - paper [benchmark]; sources: 3
- [SKILLRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning](https://arxiv.org/abs/2602.08234) - paper; sources: 4
- [Skills Trends Report (JA)](https://github.com/masamasa59/ai-agent-papers/blob/main/newsletters/feb_2026/skills.md) - resource
- [SkillsBench: Benchmarking How Well Agent Skills Work Across Diverse Tasks](https://arxiv.org/abs/2602.12670) - paper [benchmark]; sources: 3
- [SkillX: Automatically Constructing Skill Knowledge Bases for Agents](https://arxiv.org/abs/2604.04804) - paper; sources: 6
- [Software Agents](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/software-agents.md) - resource
- [SoK: Agentic Skills — Beyond Tool Use in LLM Agents](https://arxiv.org/abs/2602.20867) - paper [survey]; sources: 3
- [Strategic Self-Improvement for Competitive Agents in AI Labour Markets](https://arxiv.org/abs/2512.04988v1) - paper; sources: 3
- [Structured Episodic Event Memory](https://arxiv.org/abs/2601.06411v1) - paper; sources: 3
- [SuS: Strategy-aware Surprise for Intrinsic Exploration](https://arxiv.org/abs/2601.10349v1) - paper; sources: 3
- [The AI Hippocampus: How Far are We From Human Memory?](https://arxiv.org/abs/2601.09113v1) - paper; sources: 3
- [The Evolution of Tool Use in LLM Agents: From Single-Tool Call to Multi-Tool Orchestration](https://arxiv.org/abs/2603.22862) - paper [survey]; sources: 2
- [The Next Paradigm Is User-Centric Agent, Not Platform-Centric Service](https://arxiv.org/abs/2602.15682) - paper; sources: 2
- [To Retrieve or To Think? An Agentic Approach for Context Evolution](https://arxiv.org/abs/2601.08747v2) - paper; sources: 3
- [Tool Use & Skills](https://github.com/masamasa59/ai-agent-papers/blob/main/capability-papers/tool-use.md) - resource
- [Toward Efficient Agents: Memory, Tool learning, and Planning](https://arxiv.org/abs/2601.14192v1) - paper [survey]; sources: 2
- [Towards a Science of Collective AI: LLM-based Multi-Agent Systems Need a Transition from Blind Trial-and-Error to Rigorous Science](https://arxiv.org/abs/2602.05289) - paper [survey]; sources: 2
- [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296v1) - paper [recommended]; sources: 3
- [Training LLM Agents for Spontaneous, Reward-Free Self-Evolution via World Knowledge Exploration](https://arxiv.org/abs/2604.18131) - paper; sources: 4
- [Trajectory-Informed Memory Generation for Self-Improving Agent Systems](https://arxiv.org/abs/2603.10600) - paper; sources: 5
- [Tutorial & Lecture](https://github.com/masamasa59/ai-agent-papers/blob/main/lectures/tutorial-lecture.md) - resource
- [VeRO: An Evaluation Harness for Agents to Optimize Agents](https://arxiv.org/abs/2602.22480) - paper [benchmark]; sources: 2
- [VILLA: Versatile Information Retrieval From Scientific Literature Using Large LAnguage Models](https://arxiv.org/abs/2603.23849) - paper; sources: 2
- [ViviDoc: Generating Interactive Documents through Human-Agent Collaboration](https://arxiv.org/abs/2603.01912) - paper; sources: 2
- [Web Agents](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/digital-agents.md#web-based-agents) - resource
- [Who Owns Creativity and Who Does the Work? Trade-offs in LLM-Supported Research Ideation](https://arxiv.org/abs/2601.12152v1) - paper; sources: 4
- [Who Writes the Docs in SE 3.0? Agent vs. Human Documentation Pull Requests](https://arxiv.org/abs/2601.20171) - paper; sources: 2
- [WISE-Flow: Workflow-Induced Structured Experience for Self-Evolving Conversational Service Agents](https://arxiv.org/abs/2601.08158v1) - paper; sources: 3
- [World Simulation](https://github.com/masamasa59/ai-agent-papers/blob/main/application-papers/multi-agent.md#world-simulation) - resource
- [Yunjue Agent Tech Report: A Fully Reproducible, Zero-Start In-Situ Self-Evolving Agent System for Open-Ended Tasks](https://arxiv.org/abs/2601.18226) - paper; sources: 3

</details>

---

## 12. Sources

- [masamasa59/ai-agent-papers](https://github.com/masamasa59/ai-agent-papers)
- Local checkout used for extraction: `repos/ai-agent-papers`
- Machine-readable extraction cache: `research/ai-agent-papers-link-extract.json`
- The complete extracted source list appears in Section 11, grouped by repo file and topic.

---

## 13. Final Takeaways

1. **AI Agents are now a stack, not a prompt pattern.**
2. **The repo spine is much larger than the README highlights: it contributes more than two thousand deduplicated paper/resource links across capabilities, architectures, applications, lectures, and newsletters.**
3. **The elite frontier is cross-layer: memory plus tools, context plus GUI, self-evolution plus safety, skills plus robotics, RL plus agent ops.**
4. **The most publishable next step is not another broad survey. It is a benchmark/system that joins memory, tools, and context engineering under distribution shift.**
5. **The recommended roadmap is MemoryBench-Tool, Adversarial Memory, then Computer-Use Context Engineer.**
