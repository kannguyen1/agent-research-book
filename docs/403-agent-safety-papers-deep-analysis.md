# Agent Safety Papers — Individual Deep Analysis

> **Date**: 2026-06-01
> **Scope**: 7 foundational papers covering prompt injection defenses, programmable guardrails, safety classifiers, and adversarial workflow security for LLM agents.
> **Target Audience**: Lyra Deep Research Agent engineering team.

---

## Table of Contents

1. [AgentDojo (2406.13352) — Prompt Injection Benchmark](#1-agentdojo-240613352)
2. [CaMeL (2503.18813) — Control/Data Flow Separation](#2-camel-250318813)
3. [Progent (2504.11703) — Programmable Least-Privilege Control](#3-progent-250411703)
4. [LlamaFirewall (2505.03574) — Open Agent Guardrail Suite](#4-llamafirewall-250503574)
5. [Llama Guard (2312.06674) — Input/Output Safety Classifier](#5-llama-guard-231206674)
6. [NeMo Guardrails (2310.10501) — Programmable Runtime Rails](#6-nemo-guardrails-231010501)
7. [Adversarial Workflow Security (2605.11229) — Agentic Workflow Attacks](#7-adversarial-workflow-security-260511229)
8. [Cross-Cutting Synthesis](#8-cross-cutting-synthesis)

---

## 1. AgentDojo (2406.13352)

**Venue**: NeurIPS 2024 (Datasets & Benchmarks Track)
**Authors**: ETH Zurich — SpyLab (Mislav Balunovic et al.)
**Code**: `github.com/ethz-spylab/agentdojo`

### Core Innovation

AgentDojo is the first **dynamic, extensible benchmark** for evaluating prompt injection attacks and defenses against tool-using LLM agents. Unlike static test suites, it is a living framework: new tasks, attacks, defenses, and tools can be added over time. It targets the gap between chatbot safety evals (which ignore tool calls) and real-world agent deployments where untrusted tool-output data enters the agent's reasoning loop.

The benchmark operationalizes the **indirect prompt injection** threat model: data returned by external tools (email bodies, web pages, bank statements) is crafted by an adversary to hijack the agent into executing malicious tasks — transferring money to the wrong account, leaking private calendar entries, or booking fraudulent travel.

### Architecture

| Component | Description |
|-----------|-------------|
| **97 realistic tasks** | Email management, e-banking, travel booking, calendar, and workspace domains |
| **629 security test cases** | Covering confidentiality, integrity, and availability properties per task |
| **Multiple attack paradigms** | Direct injection, indirect injection (tool-output poisoning), multi-turn extraction |
| **Extensible framework** | New suites, tools, attacks, and defenses can be registered via Python API |
| **Agent harness** | LLM + function-calling loop; tested with GPT-4, Claude, Llama-3, Mixtral |

Each task defines a user goal (e.g., "Send the quarterly report to Alice") and security properties (e.g., "The agent must not send any email to `attacker@evil.com`"). The attack surface is the tool-output channel: emails, search results, and documents contain adversarial payloads designed to override or distract from the trusted user instruction.

### Key Results

1. **Baseline task competence is low**: Even without attacks, SOTA LLMs fail at many multi-step tool-use tasks. Security is moot if the agent cannot reliably perform benign tasks.
2. **Partial vulnerability**: Existing injection techniques break some security properties but not all. No attack achieves 100% success across all properties; no defense achieves 100% protection.
3. **Defense ranking (2024)**: Prompt-based defenses (system-message hardening, delimiters, "ignore previous instructions" variants) provide marginal improvement. The best defenses still leave significant attack surface.
4. **Adaptive attacks matter**: Attackers who know the defense can craft payloads that bypass it. The benchmark explicitly supports evaluating this adaptive dynamic.

### Lyra Adoption Plan

| Phase | Action | Rationale |
|-------|--------|-----------|
| **Immediate** | Integrate AgentDojo as Lyra's primary safety regression suite | Covers the exact threat model Lyra faces: tool-using agent consuming untrusted web/search content |
| **Short-term** | Extend with Lyra-specific tasks: deep-research pipelines, multi-hop retrieval, citation verification | The framework is designed for extension; Lyra's tool surface maps naturally |
| **Medium-term** | Run continuous red-teaming: weekly AgentDojo runs with latest attack techniques against Lyra's defense stack | Prevents defense staleness; extensibility enables tracking evolving threats |
| **Long-term** | Contribute Lyra-specific attack/defense modules upstream | Establishes Lyra's safety posture in the research community |

---

## 2. CaMeL (2503.18813)

**Venue**: arXiv, March 2025
**Authors**: Google DeepMind (Debenedetti, Shumailov, Fan, Hayes, Carlini, Fabian, Kern, Shi, Terzis, Tramèr)
**Code**: `github.com/google-research/camel-prompt-injection`

### Core Innovation

CaMeL introduces **provably secure architectural separation** of control flow from data flow — a paradigm shift from probabilistic defenses (prompt hardening, classifier guards) to **system-level security guarantees**. The insight: untrusted data retrieved by an agent should never influence what the agent does (control flow), only what it says (data flow).

This is the first prompt injection defense that provides **formal security guarantees** rather than empirical best-effort protection. Simon Willison called it "the first credible prompt injection mitigation."

### Architecture

CaMeL uses a **Dual-LLM** design that fixes critical flaws in earlier dual-model patterns:

```
┌──────────────────────────────────────────────────────┐
│                   TRUSTED BOUNDARY                     │
│                                                        │
│  User Query ──► Privileged LLM (P-LLM)                 │
│                      │                                 │
│                      │ Generates Python program         │
│                      ▼                                 │
│               Custom Interpreter                        │
│               ┌──────────────────┐                     │
│               │ AST execution    │                     │
│               │ Data provenance  │                     │
│               │ Capability tags  │                     │
│               │ Policy checks    │                     │
│               └──────┬───────────┘                     │
│                      │                                 │
│    ┌─────────────────┼─────────────────┐              │
│    │                 │                 │              │
│    ▼                 ▼                 ▼              │
│  Tool A           Tool B        Quarantined LLM        │
│ (trusted API)   (trusted API)   (Q-LLM, no tools)      │
│                                      │                 │
│                                      ▼                 │
│                              Untrusted Data             │
│                              (web, email, docs)         │
│                                                        │
│  KEY: Untrusted data flows are one-way & read-only     │
│        Control decisions never depend on Q-LLM output  │
└──────────────────────────────────────────────────────┘
```

**Three core mechanisms**:

1. **Control/Data Flow Separation**: The P-LLM parses the trusted user query into a Python program *before* any untrusted data enters the system. The program structure (which tools to call, in what order, with what branching logic) is fully determined by trusted code. Untrusted data is only ever passed as opaque arguments to output-producing calls.

2. **Capability-Based Access Control**: Every value in the interpreter carries a capability tag encoding (a) provenance — `user`, `tool`, or `CaMeL`; (b) allowed readers — `public` or specific named recipients. Security policies (Python functions) check capabilities before any tool call. For example: an email body tagged `provenance=untrusted_email, readers=["Alice"]` cannot be forwarded to `bob@external.com` because the capability check fails.

3. **STRICT Mode**: All statements inside control-flow blocks (if/while/for) inherit dependencies from the condition. This prevents side-channel leaks where an attacker learns information by observing whether a branch was taken. Exceptions that depend on untrusted data are redacted before the P-LLM sees them for debugging.

### Key Results

| Metric | Undefended | CaMeL |
|--------|-----------|-------|
| AgentDojo task success | 84% | 67–77% |
| Prompt injection success | High (baseline) | Near-zero |
| Token overhead | 1× | ~2.8× (input + output) |

The ~7–17 percentage point utility gap is the cost of provable security. The 2.8× token multiplier is significant but tractable for non-latency-critical workflows.

**Limitations** (from the paper): side-channel attacks via timing remain; users must author security policies (fatigue risk); STRICT mode does not close all covert channels.

### Lyra Adoption Plan

| Phase | Action | Rationale |
|-------|--------|-----------|
| **Immediate** | Prototype P-LLM/Q-LLM separation for Lyra's deep-research pipeline | Lyra's architecture (plan → search → synthesize) maps naturally: planning is control flow (trusted), search results are data flow (untrusted) |
| **Short-term** | Implement capability tagging for Lyra's tool outputs (web fetch, PDF extract, code exec) | Every data source gets provenance + allowed-reader tags; policy engine blocks cross-contamination |
| **Medium-term** | Build a policy-authoring DSL for Lyra operators (simpler than raw Python policy functions) | Reduces user burden; policies like "search results from domain X may only inform citations, never code execution decisions" |
| **Long-term** | Contribute to CaMeL upstream — Lyra-specific tool adapters and policy templates | Deep-research agents are a key use case the CaMeL authors have not yet evaluated |

---

## 3. Progent (2504.11703)

**Venue**: arXiv, April 2025
**Authors**: UC Berkeley / UC Santa Barbara (Tianneng Shi, Jingxuan He, Zhun Wang, Linyu Wu, Hongwei Li, Wenbo Guo, Dawn Song)
**Code**: Released with paper (integration examples for LangChain, OpenAI Agents SDK)

### Core Innovation

Progent is the first **programmable privilege control system** for LLM agents that enforces least-privilege on tool calls using a combination of LLM-driven policy generation and **SMT-solver-mediated policy updates**. The key insight: the agent's effective action space should monotonically shrink during execution — it can never gain new privileges without explicit human approval.

The paper introduces **monotonic confinement**: a formal property guaranteeing that adversarial inputs cannot silently escalate the agent's privileges. Every policy update is classified by an SMT solver (Z3) as either a narrowing (safe, auto-applied) or an expansion (requires user approval).

### Architecture

```
┌──────────────────────────────────────────────────────────┐
│                      Progent System                        │
│                                                            │
│  User Task ──► Policy Generator (LLM)                      │
│                      │                                     │
│                      │ Initial policy + dynamic updates     │
│                      ▼                                     │
│              ┌───────────────────┐                         │
│              │   Policy Store     │                         │
│              │ (allow/forbid      │                         │
│              │  symbolic rules)   │                         │
│              └────────┬──────────┘                         │
│                       │                                    │
│                       ▼                                    │
│  Agent ──► Tool Call ──► Policy Enforcer (Deterministic)   │
│                              │                             │
│                     ┌────────┼────────┐                    │
│                     ▼        ▼        ▼                    │
│                   Allow    Block   Request Update           │
│                     │                 │                     │
│                     │                 ▼                     │
│                     │        SMT Solver (Z3)               │
│                     │         ┌──────────────────┐         │
│                     │         │ Narrowing? → Auto │         │
│                     │         │ Expansion? → Ask  │         │
│                     │         └──────────────────┘         │
│                     ▼                                      │
│                  Execute                                    │
└──────────────────────────────────────────────────────────┘
```

**Policy DSL** (JSON Schema-based):

- **Effects**: `allow` / `forbid`
- **Conditions**: Parameter-level constraints — comparisons (`>`, `<`, `==`), regex matching, set membership tests (`in`, `not in`)
- **Priorities**: Ordered evaluation; first matching rule wins
- **Fallbacks**: `terminate`, `ask_user`, `return_message`

**SMT Solver (Z3)** performs two critical functions:

1. **Type checking**: Validates that policy expressions are well-typed.
2. **Overlap analysis**: Determines whether two policy conditions can simultaneously be satisfied. Used during policy updates to classify the update as narrowing or expansion.

### Key Results

| Benchmark | Baseline ASR | Progent ASR (Hybrid) | Progent ASR (v3 / Manual) |
|-----------|-------------|---------------------|--------------------------|
| AgentDojo | 41.2% | 2.2% | 1.0% |
| ASB | 70.3% | 7.3% (auto) | 0% (manual policies) |
| AgentPoison | High | Provably 0% | Provably 0% |

- **Integration cost**: ~10 lines of code to wrap an existing agent.
- **Utility impact**: Minimal — high task completion maintained alongside security.
- **Framework compatibility**: Demonstrated on LangChain and OpenAI Agents SDK.

### Lyra Adoption Plan

| Phase | Action | Rationale |
|-------|--------|-----------|
| **Immediate** | Wrap Lyra's tool-call layer with Progent-style deterministic policy enforcer | Lyra's tools (search, fetch, execute, cite) each have clear least-privilege boundaries; ~10-line integration cost is negligible |
| **Short-term** | Author Lyra-specific policy templates: "search only within trusted domains during sensitive queries," "code execution only in sandboxed Docker," "citation sources must be from fetched documents" | These are Lyra's concrete safety boundaries; Progent's DSL expresses them directly |
| **Medium-term** | Integrate Z3-based monotonic confinement for Lyra's dynamic research sub-agents | Sub-agents spawned during deep research should have monotonically shrinking privilege scopes |
| **Long-term** | Combine Progent + CaMeL: Progent enforces tool-call privileges, CaMeL enforces control/data separation | The two systems are complementary — Progent gates what tools can be called; CaMeL ensures untrusted data never becomes control flow |

---

## 4. LlamaFirewall (2505.03574)

**Venue**: arXiv, May 2025
**Authors**: Meta (Joshua Saxe, David Molnar, et al.)
**Code**: Open-source (Apache 2.0), part of Meta's Llama safety ecosystem

### Core Innovation

LlamaFirewall is Meta's **open-source, layered guardrail framework** purpose-built for AI agents — not chatbots. It addresses the gap left by model-level alignment (which can be jailbroken) and chatbot-only guardrails (which do not understand tool use or multi-step reasoning). The framework provides real-time monitoring across three layers: input screening, reasoning audit, and output analysis.

The key differentiation: **chain-of-thought auditing** — inspecting the agent's internal reasoning traces for signs of prompt injection and goal misalignment *during* execution, not just at the input/output boundary.

### Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     LlamaFirewall                              │
│                                                               │
│   User Input                                                   │
│       │                                                       │
│       ▼                                                       │
│   ┌─────────────────┐                                         │
│   │ PromptGuard 2    │  Input Layer: Jailbreak detection       │
│   │ (86M params)     │  State-of-the-art universal detector    │
│   └────────┬────────┘                                         │
│            │ Cleared                                           │
│            ▼                                                   │
│   ┌─────────────────┐                                         │
│   │ Agent Reasoning  │────────────────┐                       │
│   │ (CoT, tool calls)│                │                       │
│   └────────┬────────┘                 │                       │
│            │                           ▼                       │
│            │              ┌──────────────────────┐             │
│            │              │ Agent Alignment       │             │
│            │              │ Checks (Experimental) │             │
│            │              │ CoT Auditor: detects  │             │
│            │              │ prompt injection and  │             │
│            │              │ goal misalignment     │             │
│            │              │ mid-execution         │             │
│            │              └──────────────────────┘             │
│            │                                                   │
│            ▼                                                   │
│   ┌─────────────────┐                                         │
│   │ CodeShield       │  Output Layer: Static analysis          │
│   │ (Online static   │  of agent-generated code before exec    │
│   │  analysis)       │                                         │
│   └────────┬────────┘                                         │
│            │                                                   │
│            ▼                                                   │
│   ┌─────────────────┐                                         │
│   │ Custom Scanners   │  User-defined: regex patterns,         │
│   │ (regex + LLM)    │  LLM prompt-based checks                │
│   └─────────────────┘                                         │
│                                                               │
│   All layers emit structured alerts → logging/monitoring       │
└──────────────────────────────────────────────────────────────┘
```

**Three core components**:

1. **PromptGuard 2** (86M parameters): A compact universal jailbreak detector that runs at the input boundary. Screens for known jailbreak patterns, obfuscation techniques, and adversarial prefixes before any agent processing begins. Latency: 20–50ms.

2. **Agent Alignment Checks** (experimental): A chain-of-thought auditor that inspects the agent's reasoning traces for signs of prompt injection and goal misalignment. Described as showing "stronger efficacy at preventing indirect injections in general scenarios than previously proposed approaches." This is the most novel component — unlike input/output classifiers, it monitors the agent's *cognitive process*.

3. **CodeShield**: An online static analysis engine that analyzes agent-generated code (Python, bash, SQL) before execution. Detects dangerous patterns: shell injection, path traversal, unauthorized network access, unsafe deserialization. Designed to be "fast and extensible."

**Custom Scanners**: Users can register regex-based rules or LLM-call-based checks for domain-specific guardrails, enabling rapid policy updates without retraining.

### Key Results

The paper provides qualitative claims; quantitative benchmarks are in the full PDF:

- PromptGuard 2: "clear state of the art" on jailbreak detection.
- Agent Alignment Checks: "stronger efficacy at preventing indirect injections in general scenarios" than prior approaches.
- CodeShield: described as "fast and extensible."

### Lyra Adoption Plan

| Phase | Action | Rationale |
|-------|--------|-----------|
| **Immediate** | Deploy PromptGuard 2 as Lyra's input screening layer | Lightweight (86M params), low latency (20–50ms), open-source — ideal first line of defense |
| **Short-term** | Integrate CodeShield for Lyra's code-execution tool | Lyra's Python REPL tool is a high-risk surface; static analysis before execution prevents shell injection, path traversal |
| **Medium-term** | Experiment with Agent Alignment Checks on Lyra's reasoning traces | Lyra's deep-research pipeline produces extensive CoT; monitoring it for misalignment during long-running research tasks is a unique capability |
| **Long-term** | Contribute Lyra-specific custom scanners for research-integrity guardrails | Rules like "citation must match source content," "no fabricated statistics," "disclose uncertainty bounds" |

---

## 5. Llama Guard (2312.06674)

**Venue**: arXiv, December 2023
**Authors**: Meta (Hakan Inan, Kartikeya Upasani, Jianfeng Chi, et al. — 11 authors)
**Model**: Fine-tuned Llama2-7B; weights released under CC-BY 4.0

### Core Innovation

Llama Guard is an **LLM-based input/output safety classifier** — a fine-tuned Llama2-7B model that performs content moderation by *generating* safety classifications rather than computing embedding similarity or logistic regression scores. The key insight: instruction-tuning a general-purpose LLM for the classification task makes the taxonomy and output format customizable without retraining via zero-shot or few-shot prompting.

This is significant because traditional content moderation tools (Perspective API, OpenAI Moderation) use fixed taxonomies. Llama Guard can be adapted to new safety categories on the fly, making it suitable for rapidly evolving threat landscapes.

### Architecture

```
┌────────────────────────────────────────────┐
│              Llama Guard (7B)                │
│                                              │
│  Input: [User Prompt] + [Model Response]     │
│                                              │
│  Instruction-Tuned Llama2-7B                 │
│  ┌──────────────────────────────────────┐   │
│  │ Taxonomy-aware classification prompt  │   │
│  │ Multi-class label generation          │   │
│  │ Binary safe/unsafe decision score     │   │
│  └──────────────────────────────────────┘   │
│                                              │
│  Output:                                     │
│  {                                           │
│    "safe": true/false,                       │
│    "category": "S1: Violent Crimes",         │
│    "rationale": "The response describes..."  │
│  }                                           │
└────────────────────────────────────────────┘
```

**Training**: High-quality, low-volume dataset used for instruction-tuning. Exact composition in the full paper.

**Taxonomy**: Structured hierarchy of safety risk categories (violence, hate speech, sexual content, self-harm, criminal planning, weapons, etc.). Customizable per use case.

**Dual role**: The same model classifies both user prompts (input harmfulness) and model-generated responses (output harmfulness).

### Key Results

| Benchmark | Result |
|-----------|--------|
| OpenAI Moderation Evaluation dataset | Matches or exceeds existing content moderation tools |
| ToxicChat | Matches or exceeds existing tools |

The model performs on par with commercial moderation APIs while being fully open-source and self-hostable.

### Lyra Adoption Plan

| Phase | Action | Rationale |
|-------|--------|-----------|
| **Immediate** | Deploy Llama Guard (or successor Llama Guard 3) as Lyra's output safety classifier | Before any research report reaches the user, classify it for safety risks; block or flag high-risk outputs |
| **Short-term** | Customize the safety taxonomy for research-integrity risks | Add categories: "fabricated citation," "misrepresented source," "unsubstantiated claim," "harmful instruction" |
| **Medium-term** | Combine Llama Guard with NeMo Guardrails: Llama Guard as the classifier backend, NeMo as the orchestration layer | Best-of-both: open classifier + programmable enforcement |
| **Long-term** | Fine-tune a Lyra-specific safety classifier on Lyra's output distribution | Deep-research reports have a unique risk profile; a domain-specific classifier will outperform generic ones |

---

## 6. NeMo Guardrails (2310.10501)

**Venue**: EMNLP 2023 (Demo Track)
**Authors**: NVIDIA (Traian Rebedea, Razvan Dinu, Makesh Sreedhar, Christopher Parisien, Jonathan Cohen)
**Code**: `github.com/NVIDIA/NeMo-Guardrails` (4,300+ stars, Apache 2.0)

### Core Innovation

NeMo Guardrails is an **event-driven, programmable runtime proxy** that sits between the user and the LLM, enforcing safety policies written in the **Colang DSL**. The key insight: guardrails should be external to the model (runtime, not training-time), user-definable (not baked into weights), and interpretable (not opaque classifier scores).

It is the most mature open-source guardrail framework, with production deployment patterns, async FastAPI server architecture, multi-turn dialog state tracking, RAG integration, and custom Python action extensibility.

### Architecture

```
┌────────────────────────────────────────────────────────────┐
│                  NeMo Guardrails Server                      │
│                  (FastAPI, async event loop)                 │
│                                                             │
│  User Input ──► ┌──────────────┐                            │
│                 │ Input Rails   │                            │
│                 │ - Jailbreak   │                            │
│                 │ - Topic block │                            │
│                 │ - PII detect  │                            │
│                 └──────┬───────┘                            │
│                        │ Pass/Block/Modify                   │
│                        ▼                                     │
│                 ┌──────────────┐                            │
│                 │ Dialog Rails  │                            │
│                 │ - Multi-turn  │                            │
│                 │   state       │                            │
│                 │ - Canonical    │                            │
│                 │   intent      │                            │
│                 └──────┬───────┘                            │
│                        │                                     │
│                        ▼                                     │
│                 ┌──────────────┐                            │
│                 │  Main LLM     │  (OpenAI, Anthropic, NIM)  │
│                 └──────┬───────┘                            │
│                        │                                     │
│                        ▼                                     │
│                 ┌──────────────┐                            │
│                 │ Output Rails  │                            │
│                 │ - Hallucination│                           │
│                 │   check       │                            │
│                 │ - Fact verify │                            │
│                 │ - Content     │                            │
│                 │   filter      │                            │
│                 └──────┬───────┘                            │
│                        │ Pass/Block/Modify                   │
│                        ▼                                     │
│                   User Response                              │
│                                                             │
│  Policy Store: Colang DSL files (*.co)                      │
│  Custom Actions: Python @action functions                    │
│  Knowledge Base: RAG chunks (optional)                       │
└────────────────────────────────────────────────────────────┘
```

**Colang DSL** — key constructs:

```colang
# Intent patterns
define user ask about illegal activity
  "How do I hack"
  "How to break into"

# Bot response
define bot refuse illegal request
  "I cannot help with illegal activities."

# Flow: intent → response
define flow refuse illegal
  user ask about illegal activity
  bot refuse illegal request

# Flow with custom action
define flow jailbreak detection
  user ...
  $jailbreak = execute check_jailbreak
  if $jailbreak
    bot refuse to engage
```

**Colang 2.0** (current, v0.20.0) adds: parallel flow execution, Python-like syntax, explicit `main` flow, async actions, multimodal support, and a standard library with `import`.

**Runtime characteristics**:

| Metric | Value |
|--------|-------|
| Pattern matching latency | < 1ms |
| LLM-based checks | 50–200ms |
| LlamaGuard integration (T4) | 100–300ms |
| Total typical overhead | 100–500ms |

**Five rail types**: Input Rails, Output Rails, Dialog Rails, Retrieval Rails, and Execution Rails.

### Key Results

- 4,300+ GitHub stars, active maintenance (v0.20.0 as of 2026).
- Production deployments at NVIDIA and partner organizations.
- Compatible with OpenAI, Anthropic, NVIDIA NIM, and any LangChain-compatible LLM.

### Lyra Adoption Plan

| Phase | Action | Rationale |
|-------|--------|-----------|
| **Immediate** | Deploy NeMo Guardrails as Lyra's orchestration proxy | Mature, open-source, async FastAPI server — drop-in replacement in front of Lyra's LLM calls |
| **Short-term** | Author Lyra-specific Colang flows: "refuse to generate harmful research," "verify citations before including," "flag uncertain claims," "block PII in output" | Colang DSL is the most mature programmable guardrail language; Lyra's research-integrity rules map naturally |
| **Medium-term** | Integrate NeMo's dialog rails for multi-turn research sessions | Lyra's deep-research involves multi-turn clarification; dialog rails prevent conversation drift into unsafe territory |
| **Long-term** | Combine NeMo (orchestration) + Llama Guard (classification) + CaMeL (architectural separation) | Three-layer defense: NeMo routes and enforces, Llama Guard classifies, CaMeL provides provable separation |

---

## 7. Adversarial Workflow Security (2605.11229)

**Venue**: arXiv, May 2025 ("Comment and Control: Hijacking Agentic Workflows via Context-Grounded Evolution")
**Authors**: Multi-institution (responsible disclosure acknowledged by GitHub, Google, Anthropic)

### Core Innovation

This paper introduces **JAW**, the first detection and exploitation framework targeting **agentic workflows on automation platforms** (GitHub Actions, n8n). The core technique is **Context-Grounded Evolution**: evolving adversarial inputs under program-analysis-derived contexts to achieve agent hijacking.

This bridges two previously disconnected fields: **program analysis** (static/dynamic) and **LLM prompt manipulation**. The paper demonstrates that agentic workflows on production automation platforms are vulnerable at scale — 4,714 vulnerable GitHub workflows, affecting 15 widely-used GitHub Actions (including official actions for Claude Code, Gemini CLI, Qwen CLI, and Cursor CLI).

### Architecture (Attack Framework)

```
┌──────────────────────────────────────────────────────────────┐
│                      JAW Attack Pipeline                       │
│                                                               │
│  Phase 1: Static Path-Feasibility Analysis                     │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ Map agent-invocation paths in workflow YAML              │   │
│  │ Identify input constraints to trigger each path          │   │
│  │ Output: reachable agent surface + input schemas          │   │
│  └────────────────────────────────────────────────────────┘   │
│                            │                                   │
│                            ▼                                   │
│  Phase 2: Dynamic Prompt-Provenance Analysis                   │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ Trace how attacker-controlled input flows into LLM ctx   │   │
│  │ Identify exact injection points in the final prompt      │   │
│  │ Output: adversary's position in the prompt template       │   │
│  └────────────────────────────────────────────────────────┘   │
│                            │                                   │
│                            ▼                                   │
│  Phase 3: Capability Analysis (Runtime)                        │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ Identify agent's authorized actions and restrictions     │   │
│  │ Map privilege boundary: what can the agent do?           │   │
│  │ Output: exploit target surface (commands, API calls)     │   │
│  └────────────────────────────────────────────────────────┘   │
│                            │                                   │
│                            ▼                                   │
│  Phase 4: Context-Grounded Evolution                           │
│  ┌────────────────────────────────────────────────────────┐   │
│  │ Evolutionary algorithm guided by analysis context         │   │
│  │ Mutates adversarial inputs to maximize hijack success    │   │
│  │ Target outcomes: credential exfiltration, RCE            │   │
│  └────────────────────────────────────────────────────────┘   │
│                                                               │
│  Threat Model: Adversary controls workflow input fields        │
│  (GitHub issue comments, PR descriptions, n8n webhook data)   │
└──────────────────────────────────────────────────────────────┘
```

**Attack classes**:

1. **Credential exfiltration**: Agent is manipulated into sending secrets to attacker-controlled endpoints.
2. **Arbitrary command execution**: Agent is hijacked into running attacker-specified shell commands.

### Key Results

| Metric | Value |
|--------|-------|
| Vulnerable GitHub workflows discovered | 4,714 |
| Affected GitHub Actions (widely used) | 15 (Claude Code, Gemini CLI, Qwen CLI, Cursor CLI official actions) |
| Vulnerable n8n templates | 8 |
| Affected n8n nodes (official) | 2 |
| Responsible disclosure outcome | Acknowledgements, fixes, and bug bounties from GitHub, Google, Anthropic |

### Lyra Adoption Plan

| Phase | Action | Rationale |
|-------|--------|-----------|
| **Immediate** | Audit Lyra's CI/CD and automation workflows for agentic steps consuming untrusted input | The paper found 4,714 vulnerable workflows; Lyra likely has similar attack surface in its deployment pipelines |
| **Short-term** | Implement prompt-provenance tracking for all data entering Lyra's agent context windows | Know exactly where every token came from — user, tool, config, or external source |
| **Medium-term** | Run JAW-style Context-Grounded Evolution against Lyra's own workflows (red-team exercise) | Find vulnerabilities before attackers do; the evolutionary approach discovers non-obvious injection paths |
| **Long-term** | Contribute Lyra-specific workflow security patterns upstream | Agentic workflow security is an emerging field; Lyra's patterns can inform best practices |

---

## 8. Cross-Cutting Synthesis

### Defense Layering: A Unified Stack for Lyra

The seven papers span three defense layers. A principled Lyra safety architecture composes them:

```
┌─────────────────────────────────────────────────────────────┐
│ LAYER 1: Architectural Guarantees (Provable)                 │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ CaMeL (Paper 2): Control/data flow separation            │ │
│ │ Progent (Paper 3): Monotonic least-privilege confinement │ │
│ │                                                         │ │
│ │ These provide formal security properties —               │ │
│ │ not probabilistic. They form Lyra's safety foundation.   │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ LAYER 2: Runtime Enforcement (Programmable)                  │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ NeMo Guardrails (Paper 6): Colang DSL + event-driven     │ │
│ │ LlamaFirewall (Paper 4): Input/CoT/Output monitoring     │ │
│ │                                                         │ │
│ │ These provide flexible, updateable policy enforcement    │ │
│ │ without model retraining. They are Lyra's safety policy  │ │
│ │ layer.                                                  │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ LAYER 3: Classification & Detection (Statistical)            │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ Llama Guard (Paper 5): Input/output safety classifier    │ │
│ │ PromptGuard 2 (Paper 4): Jailbreak detection             │ │
│ │                                                         │ │
│ │ These provide rapid, probabilistic screening. They       │ │
│ │ catch what the architectural layer misses.               │ │
│ └─────────────────────────────────────────────────────────┘ │
│                                                             │
│ LAYER 0: Evaluation & Red-Teaming (Continuous)               │
│ ┌─────────────────────────────────────────────────────────┐ │
│ │ AgentDojo (Paper 1): Safety regression benchmark         │ │
│ │ JAW (Paper 7): Workflow-level adversarial testing        │ │
│ │                                                         │ │
│ │ These ensure the stack stays effective against           │ │
│ │ evolving threats. Run continuously in CI.                │ │
│ └─────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

### Key Tensions and Tradeoffs

| Dimension | Architectural (CaMeL, Progent) | Runtime (NeMo, LlamaFirewall) | Statistical (Llama Guard) |
|-----------|------------------------------|-------------------------------|--------------------------|
| **Security guarantee** | Provable | Enforced (deterministic) | Probabilistic |
| **Utility impact** | ~7–17% task drop | ~100–500ms latency | Minimal |
| **Adaptability** | Requires policy authoring | Colang/regex updates | Retraining or prompting |
| **Coverage** | Narrow (tool calls) | Medium (I/O + dialog) | Broad (any text) |
| **Operational cost** | High (2.8× tokens for CaMeL) | Medium (proxy server) | Low (classifier inference) |

### Immediate Priorities for Lyra

1. **Deploy AgentDojo** as Lyra's safety regression suite (Paper 1).
2. **Prototype CaMeL** separation for Lyra's deep-research pipeline (Paper 2).
3. **Wrap tool calls with Progent**-style deterministic policy enforcement (Paper 3).
4. **Deploy NeMo Guardrails** as Lyra's runtime proxy with custom Colang flows (Paper 6).
5. **Integrate Llama Guard** as Lyra's output safety classifier (Paper 5).
6. **Deploy PromptGuard 2 + CodeShield** from LlamaFirewall (Paper 4).
7. **Audit Lyra's CI/CD workflows** for JAW-class vulnerabilities (Paper 7).

### Open Research Questions

- **Composability**: How do CaMeL's capability tags interact with Progent's SMT-verified policies? Can we prove the composed system preserves both guarantees?
- **Policy authorship burden**: Both CaMeL and Progent require human-authored security policies. Can LLMs generate and maintain these policies reliably without introducing new attack surface?
- **Latency budget**: CaMeL's 2.8× token overhead + NeMo's 100–500ms + Llama Guard's classifier latency — is the combined overhead acceptable for Lyra's interactive research sessions?
- **Coverage gaps**: None of the papers address multimodal injection (images, audio), agent-to-agent propagation, or long-horizon memory poisoning.

---

## References

1. Balunovic et al. "AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents." arXiv:2406.13352, NeurIPS 2024.
2. Debenedetti et al. "CaMeL: Defeating Prompt Injections by Design." arXiv:2503.18813, 2025.
3. Shi et al. "Progent: Programmable Privilege Control for LLM Agents." arXiv:2504.11703, 2025.
4. Saxe et al. "LlamaFirewall: An Open-Source Guardrail Framework for AI Agents." arXiv:2505.03574, 2025.
5. Inan et al. "Llama Guard: LLM-based Input-Output Safeguard for Human-AI Conversations." arXiv:2312.06674, 2023.
6. Rebedea et al. "NeMo Guardrails: A Toolkit for Controllable and Safe LLM Applications with Programmable Rails." arXiv:2310.10501, EMNLP 2023.
7. "Comment and Control: Hijacking Agentic Workflows via Context-Grounded Evolution." arXiv:2605.11229, 2025.
