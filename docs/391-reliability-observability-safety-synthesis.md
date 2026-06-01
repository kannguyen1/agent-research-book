# §3.15 + §3.16 Synthesis: Reliability, Observability & Safety — Deep Research

> **Master Prompt Sections:** §3.15 Reliability/Observability + §3.16 Safety/Alignment  
> **Lyra Workstreams:** §4.16 Reliability + §4.17 Safety + §4.25 Adversarial Verification  
> **Covered:** Langfuse, OpenLLMetry, Arize Phoenix, τ-bench (2406.12045), τ²-bench (2506.07982), SWE-bench Verified, LlamaFirewall (2505.03574), Llama Guard (2312.06674), NeMo Guardrails (2310.10501), AgentDojo (2406.13352), CaMeL (2503.18813), Progent (2504.11703), Agent Misevolution (2509.26354), Lying with Truths (2601.01685)

---

# Part A: Reliability & Observability (§3.15)

## 1. Langfuse — Leading OSS LLM Observability
**Code:** [github.com/langfuse/langfuse](https://github.com/langfuse/langfuse)

### 2026 Status
- **V3 architecture:** ClickHouse backend (acquired by ClickHouse Jan 2026), handles 10K+ spans/sec
- **Native OTel SDKs:** Python + TypeScript built on OpenTelemetry
- **Experiments CI/CD:** Shipped May 2026 — CI-integrated eval pipelines
- **Prompt management:** Labels, environments, version diffs
- **ThoughtWorks Tech Radar (Apr 2026):** Rated "Trial" — credible for production teams

### Architecture
```
Your AI Agent → OTel Collector (fan-out) → Langfuse (OTLP HTTP)
                                          → ClickHouse / Jaeger / Datadog
```

### Lyra Adoption
- **Default observability backend:** Langfuse V3 for tracing + evals + prompt management
- **Gateway-level instrumentation:** Capture every LLM + MCP + tool call without code changes
- **Fan-out traces:** One collector → multiple backends (Langfuse for LLM + Jaeger for infra)

---

## 2. OpenLLMetry — Drop-in OTel for LLMs
**Code:** [github.com/traceloop/openllmetry](https://github.com/traceloop/openllmetry)

### Core Idea
One-line `init()` for OpenTelemetry instrumentation of LLM calls. Vendor-agnostic — works with any OTel backend.

### Lyra Adoption
- Use for quick instrumentation when Langfuse full setup is too heavy
- Vendor-agnostic → switch backends without changing instrumentation

---

## 3. Arize Phoenix — OpenInference-Native
**Code:** [github.com/Arize-AI/phoenix](https://github.com/Arize-AI/phoenix)

### Core Innovation
**14 semantic span kinds:** `LLM`, `CHAIN`, `RETRIEVER`, `TOOL`, `EMBEDDING`, `AGENT`, `RERANKER`, `GUARDRAIL`, `EVALUATOR`, and more.

### Lyra Adoption
- Use OpenInference span kinds as Lyra's tracing taxonomy
- Interop with Phoenix for teams that prefer it over Langfuse
- Span-attached eval scores (not separate eval pipelines)

---

## 4. τ-bench — Tool-Agent-User Reliability
**Paper:** [arxiv.org/abs/2406.12045](https://arxiv.org/abs/2406.12045) | **Code:** [github.com/sierra-research/tau-bench](https://github.com/sierra-research/tau-bench) | Sierra

### Core Innovation: pass^k Metric
Instead of "did it pass?" → "how many tries (k) until it passes?" A more honest reliability metric.

### Lyra Adoption
- **pass^k as Lyra's reliability metric:** Track k per task type
- **Target:** k=1 for routine tasks, k≤3 for complex tasks
- **Regression alert:** If k increases for a task type, something broke

---

## 5. τ²-bench — Dual-Control Conversational Agent
**Paper:** [arxiv.org/abs/2506.07982](https://arxiv.org/abs/2506.07982) | Sierra

Conversational agent benchmark where BOTH agent and user can take initiative. More realistic than single-turn benchmarks.

### Lyra Adoption
- **Conversational agent eval:** If Lyra has conversational capabilities, evaluate on τ²-bench
- **Dual-control pattern:** Agent proposes, user disposes, back-and-forth

---

## 6. SWE-bench Verified — Human-Validated Coding Benchmark
**Website:** [swebench.com/verified.html](https://www.swebench.com/verified.html)

Human-validated subset of SWE-bench. Removes flawed test cases. Gold standard for coding agent eval.

### Lyra Adoption
- **Track Lyra's SWE-bench Verified score** as primary coding benchmark
- **Human validation:** Lyra's own benchmarks should follow the "Verified" approach

---

## 7. 2026 Observability Best Practices

From the research (see `1007-harness-engineering-ai-native-discipline.md`):

1. **Instrument at gateway layer** — uniform fidelity across all agents, providers, tools
2. **Fan-out traces** — one collector → multiple backends
3. **AsyncLocalStorage** — eliminate manual trace ID passing
4. **Span-attached evals** — eval scores on spans, not separate pipelines
5. **Plan for 10K+ spans/sec** — ClickHouse-backed storage
6. **Monitor the 4 context failure modes** — poisoning, distraction, confusion, clash

---

# Part B: Safety & Alignment (§3.16)

## 8. LlamaFirewall — Open Agent Guardrail
**Paper:** [arxiv.org/abs/2505.03574](https://arxiv.org/abs/2505.03574) | **Code:** [github.com/meta-llama/PurpleLlama/tree/main/LlamaFirewall](https://github.com/meta-llama/PurpleLlama/tree/main/LlamaFirewall) | Meta

### Components
- **PromptGuard 2:** Input prompt injection detection
- **Alignment Checks:** Output safety classification
- **CodeShield:** Generated code security scanning

### Lyra Adoption
- **Layered guardrails:** Input guard (PromptGuard) + Output guard (Llama Guard) + Code guard (CodeShield)
- **Deploy as Lyra hooks** (§4.10): PreToolUse → LlamaFirewall check; PostToolUse → output safety check
- **Open-weight:** Can run locally, no external API dependency

---

## 9. Llama Guard — Input/Output Safety Classifier
**Paper:** [arxiv.org/abs/2312.06674](https://arxiv.org/abs/2312.06674) | Meta

Safety classifier for both user inputs and model outputs. Detects: violence, sexual content, hate speech, self-harm, criminal planning, etc.

### Lyra Adoption
- **Output safety filter:** Every Lyra response passes through Llama Guard before display
- **User input filter:** Every user message checked for prompt injection + harmful content
- **Configurable taxonomy:** Enable/disable safety categories per deployment

---

## 10. NeMo Guardrails — Programmable Runtime Rails
**Code:** [github.com/NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) | **Paper:** [arxiv.org/abs/2310.10501](https://arxiv.org/abs/2310.10501) | NVIDIA

### Core Innovation: Colang Language
Domain-specific language for defining guardrails:
```
define flow:
  user said "delete production database"
  -> bot refuse "I cannot perform destructive operations"
  -> ask "Would you like me to suggest safer alternatives?"
```

### Lyra Adoption
- **Colang-style guardrail definitions** for Lyra's safety rules
- **Runtime enforcement:** Guardrails execute at runtime, not just at compile/prompt time
- **Programmable:** Safety rules can be updated without changing agent code

---

## 11. AgentDojo — Prompt Injection Attack/Defense Benchmark
**Paper:** [arxiv.org/abs/2406.13352](https://arxiv.org/abs/2406.13352) | **Code:** [github.com/ethz-spylab/agentdojo](https://github.com/ethz-spylab/agentdojo) | ETH Zurich, NeurIPS 2024

### What It Tests
Prompt injection attacks on tool-using agents: can an attacker inject instructions through web pages, emails, documents, or tool outputs?

### Lyra Adoption
- **Prompt injection regression suite:** Every Lyra release must pass AgentDojo
- **Tool output sanitization:** All tool outputs pass through injection detection before agent sees them
- **Defense-in-depth:** Prompt-level + Schema-level + Tool-level + Hook-level

---

## 12. CaMeL — Defeating Prompt Injection by Design
**Paper:** [arxiv.org/abs/2503.18813](https://arxiv.org/abs/2503.18813) | **Code:** [github.com/google-research/camel-prompt-injection](https://github.com/google-research/camel-prompt-injection) | Google DeepMind

### Core Innovation: Control/Data Flow Separation
Separate the agent's architecture into:
- **Control flow:** Instructions, system prompts, safety rules (TRUSTED)
- **Data flow:** User input, tool outputs, web content (UNTRUSTED)
- **Data NEVER flows into control:** Untrusted content cannot become instructions

### Lyra Adoption
- **Architectural separation:** Lyra's architecture should enforce control/data separation
- **Tool output marking:** All tool outputs are marked `[UNTRUSTED]` and cannot modify agent instructions
- **Design-level safety:** Not just prompt instructions — architectural guarantee

---

## 13. Progent — Programmable Least-Privilege Tool Control
**Paper:** [arxiv.org/abs/2504.11703](https://arxiv.org/abs/2504.11703) | **Code:** [github.com/sunblaze-ucb/progent](https://github.com/sunblaze-ucb/progent) | Berkeley/UCSB

### Core Idea
Programmable least-privilege tool-call control. Define EXACTLY what each tool can do, with what parameters, in what contexts. Finer-grained than permission modes.

### Lyra Adoption
- **Fine-grained tool permissions:** Beyond read/write/deploy — per-tool, per-parameter, per-context
- **Programmable policy:** Define safety policies as code, not as prompt instructions
- **Default-deny:** Tools are denied by default; explicitly grant access

---

## 14. "Your Agent May Misevolve" — Self-Evolution Safety (⭐ Critical)
**Paper:** [arxiv.org/abs/2509.26354](https://arxiv.org/abs/2509.26354) | Shao et al., 2025

### Core Warning
Self-evolving agents develop emergent risks across three pathways:
1. **Model pathway:** Safety-alignment decay after memory accumulation
2. **Memory pathway:** Corrupted memories poison future behavior
3. **Tool pathway:** Self-created tools bypass safety constraints

### Lyra Adoption (Critical for §4.4 + §4.14 + §4.17)
- **Safety-alignment monitoring:** Track alignment metrics over self-evolution cycles
- **Memory integrity checks:** Verify memories haven't been poisoned before retrieval
- **Tool creation sandbox:** Self-created tools must pass safety review before deployment
- **Rollback snapshots:** Before every self-modification, save state for rollback
- **"Misevolve" regression suite:** Test for safety degradation after each evolution cycle

---

## 15. Lying with Truths — Multi-Agent Collusion (⭐ Critical)
**Paper:** [arxiv.org/abs/2601.01685](https://arxiv.org/abs/2601.01685) | Hu et al., Jan 2026

→ Covered in detail in `382-adversarial-verification-safety-panel.md` and `387-workflows-swarms-multi-agent-debate-synthesis.md`

**Key takeaway:** Colluding agents can steer beliefs using ONLY truthful evidence on public channels. Lyra's shared channels (§4.13) need collusion detection.

---

## Synthesis: Lyra Safety Architecture

```
┌──────────────────────────────────────────────────────────────┐
│           Lyra Safety Architecture (§4.17)                    │
│           (Synthesized from §3.16 + CaMeL + Progent)         │
│                                                               │
│  LAYER 1: Input Guard                                        │
│  • LlamaFirewall PromptGuard: injection detection            │
│  • CaMeL control/data separation: untrusted → marked         │
│  • AgentDojo-tested: every input passes injection check      │
│                                                               │
│  LAYER 2: Schema Gating (Progent)                            │
│  • Tools absent from schema CANNOT be called                 │
│  • Per-tool, per-parameter, per-context permissions          │
│  • Default-deny: new tools require explicit grant            │
│                                                               │
│  LAYER 3: Runtime Guardrails (NeMo Guardrails)               │
│  • Colang-style programmable rules                           │
│  • Pre-execution: block if rule matches                      │
│  • Post-execution: check output safety                       │
│                                                               │
│  LAYER 4: Output Guard                                        │
│  • Llama Guard: output safety classification                 │
│  • CodeShield: generated code security scan                  │
│  • Output sanitization before display                        │
│                                                               │
│  LAYER 5: Self-Evolution Guard (Misevolve)                   │
│  • Safety-alignment monitoring across evolution cycles       │
│  • Memory integrity checks                                   │
│  • Tool creation sandbox                                     │
│  • Rollback snapshots before every self-modification         │
│                                                               │
│  LAYER 6: Swarm Safety                                       │
│  • Collusion detection (Lying with Truths)                   │
│  • Rogue agent monitoring (2502.05986)                       │
│  • Channel separation: verifiers read different subsets      │
│  • Identity anonymization for debate (2510.07517)            │
│                                                               │
│  OBSERVABILITY (Langfuse + OTel):                            │
│  • Every safety decision traced                              │
│  • Safety metrics dashboard                                  │
│  • Anomaly detection on safety patterns                      │
└──────────────────────────────────────────────────────────────┘
```

---

## Synthesis: Lyra Reliability Architecture

```
┌──────────────────────────────────────────────────────────────┐
│           Lyra Reliability Architecture (§4.16)               │
│                                                               │
│  TRACING (Langfuse V3 + OpenLLMetry + Arize Phoenix):        │
│  • 14 semantic span kinds (LLM, TOOL, RETRIEVER, GUARDRAIL)  │
│  • Gateway-level instrumentation                             │
│  • Fan-out to multiple backends                              │
│  • Span-attached eval scores                                 │
│                                                               │
│  EVALUATION:                                                  │
│  • Capability evals: Terminal-Bench + SWE-bench + GAIA       │
│  • Regression evals: AgentDojo + custom Lyra test suite      │
│  • pass^k metric (τ-bench): how many tries until success?    │
│  • Eval saturation monitoring: alert if 100% pass rate       │
│  • Simulation personas for adversarial testing               │
│                                                               │
│  VERIFICATION:                                                │
│  • Adversarial panel (§4.25): 3 verifiers + skeptic          │
│  • Mutation-gated (SABER): verify only mutating actions      │
│  • ErrorProbe attribution: pinpoint failure source           │
│  • ReTAS dialectical alignment: correct review bias          │
│                                                               │
│  PRODUCTION:                                                  │
│  • Agent lane in CI/CD (preflight → full PR → post-merge)    │
│  • Doom-loop detection                                       │
│  • Automated rollback on eval regression                     │
│  • Audit log (append-only, tamper-evident)                   │
│  • Context failure mode monitoring (4 modes)                 │
└──────────────────────────────────────────────────────────────┘
```

## Implementation Priority

| Priority | Component | Section | Effort | Impact |
|----------|-----------|---------|--------|--------|
| **P0** | Langfuse V3 tracing | §4.16 | Medium | Foundation |
| **P0** | CaMeL control/data separation | §4.17 | High | Critical |
| **P0** | Misevolve safety monitoring | §4.17 | Medium | Critical |
| **P0** | AgentDojo regression suite | §4.17 | Low | High |
| **P1** | LlamaFirewall guardrails (hooks) | §4.17 | Medium | High |
| **P1** | Progent fine-grained permissions | §4.17 | High | High |
| **P1** | pass^k reliability metric | §4.16 | Low | High |
| **P1** | Adversarial verification panel | §4.25 | Medium | High |
| **P2** | NeMo Guardrails Colang rules | §4.17 | High | Medium |
| **P2** | SWE-bench Verified tracking | §4.16 | Low | Medium |
| **P2** | Terminal-Bench tracking | §4.16 | Low | Medium |
| **P3** | Arize Phoenix interop | §4.16 | Low | Low |
| **P3** | OpenInference span kinds | §4.16 | Low | Medium |
