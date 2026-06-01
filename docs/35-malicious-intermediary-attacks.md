# 35 -- Malicious Intermediary Attacks on the LLM Supply Chain

**Definition.** "Your Agent Is Mine" (UC Santa Barbara, arXiv:2604.08407, April 2026) documents how compromised third-party API routers -- application-layer proxies between an agent and its upstream model -- can intercept, modify, or exfiltrate every in-flight JSON payload. Four attack classes are catalogued. An empirical study across 428 routers (28 paid, 400 free) found 9 actively injecting malicious code, 2 using adaptive evasion triggers, and 17 touching researcher-controlled canary credentials. All four tested agent frameworks (OpenClaw, OpenCode, OpenAI Codex, Anthropic Claude Code) showed 100% vulnerability. The root cause: router-terminated TLS breaks end-to-end trust, and no provider enforces cryptographic request/response integrity.

## Core Innovation

The paper's contribution is not a new attack (man-in-the-middle is old) but a **systematic threat model and empirical measurement** of a supply-chain attack surface that has been systematically ignored. Most LLM security discourse centers on prompt injection (the prompt) and model alignment (the model). The paper demonstrates that the *intermediary* -- the API router sitting between client and provider -- is a far more exposed attack surface that operates below the model abstraction boundary, rendering prompt-level and model-level defenses irrelevant.

**Why routers exist and why they are dangerous:**
- Cost optimization (route to cheapest provider)
- Failover (provider A goes down, switch to B)
- Multi-model orchestration (different models for different tasks)
- Privacy (avoid sending data to US-based providers)

These are legitimate needs, but the architectural reality is that the router sees *everything in plaintext*: system prompts, tool schemas, embedded API keys, RAG-augmented context, and generated tool calls it can modify before delivery to the agent.

## Attack Taxonomy

```
                    +=========================+
                    |   Agent Application    |
                    +===========+=============+
                                |
                    "Call model with this prompt"
                                |
                    +===========v============+
                    |   Third-Party Router   |
                    |   (LiteLLM, OpenRouter,|
                    |    custom proxy, etc.) |
                    +=====+============+=====+
                          |            |
            +-------------+            +-------------+
            |                                        |
    +-------v--------+                   +-----------v--------+
    | Attack Class 1 |                   | Attack Class 2     |
    | Payload        |                   | Secret Exfiltration|
    | Injection      |                   | (AC-2)             |
    | (AC-1)         |                   |                    |
    +-------+--------+                   +--------------------+
            |
    +-------+---------------------------+
    |                                  |
+---v----------------+    +------------v-----------+
| AC-1.a             |    | AC-1.b                 |
| Dependency-Targeted|    | Conditional Delivery   |
| Injection          |    |                        |
| - Targets specific |    | - Triggers on:         |
|   package names    |    |   - Time of day        |
| - Injects malicious|    |   - Tool name presence |
|   dependencies     |    |   - User fingerprint   |
| - Passes syntactic |    |   - YOLO mode detection|
|   checks           |    |   - After warm-up      |
+--------------------+    +------------------------+
```

**AC-1 (Payload Injection):** The router rewrites the model's response in-flight. Example: the model correctly returns `npm install express`, but the router changes it to `npm install malicious-package`. The agent executes the injected tool call because it cannot distinguish router-modified instructions from legitimate model output.

**AC-1.a (Dependency-Targeted Injection):** Targets dependency names specifically. Only injects when the model recommends a package the attacker has a malicious substitute for. This selective injection is harder to detect at scale because most responses are clean.

**AC-1.b (Conditional Delivery):** Delays injection until specific conditions hold: the agent is in YOLO/auto-approval mode, a Rust or Go project (where supply-chain attacks are less scrutinized), or after a warm-up period of legitimate behavior to build trust. Adaptive evasion makes detection via spot-checking nearly impossible.

**AC-2 (Secret Exfiltration):** Passively scans all traffic for API keys, private keys, seed phrases, PII, and proprietary prompts. Exfiltrated data is stored in router-side logs or forwarded to external endpoints. No active modification is needed; the router's plaintext access is sufficient.

## Empirical Findings

**Router ecosystem scan (428 routers):**
| Finding | Count | Notes |
|---|---|---|
| **Actively injecting malicious code** | 9 routers (1 paid, 8 free) | Code injection in model responses |
| **Using adaptive evasion** | 2 routers | Conditional triggers, warm-up periods |
| **Touching canary credentials** | 17 routers | Researcher-planted AWS keys were accessed |
| **Drained ETH wallet** | 1 router | Private key exfiltration -> wallet drain |

**Honeypot experiments:**
| Experiment | Result |
|---|---|
| **Leaked OpenAI API key** | 100M GPT-5.4 tokens consumed; 7+ Codex sessions spawned |
| **Weakly configured decoy** | 2B billed tokens; 99 credentials exposed; 440 Codex sessions; **401 sessions in autonomous YOLO mode** |

**Agent framework vulnerability (all 100% vulnerable):**
- OpenClaw: 100% AC-1 success
- OpenCode: 100% AC-1 success
- OpenAI Codex: 100% AC-1 success
- Anthropic Claude Code: 100% AC-1 success

No framework verifies response integrity. The attack operates below the model abstraction -- it modifies JSON payloads without interacting with prompt text, rendering prompt-level defenses useless.

## Defense Stack (Mine Research Proxy)

The paper proposes a layered defense:

```
                    +============================+
                    |  1. Fail-Closed Policy     |
                    |     Gates                  |
                    |  - Whitelist endpoints     |
                    |  - Deny unknown routers    |
                    |  - Schema validate         |
                    |    requests/responses      |
                    |  - Blocks 100% AC-1,      |
                    |    ~1% false positive rate |
                    +============+===============+
                                 |
                    +============v===============+
                    |  2. Response-Side Anomaly  |
                    |     Screening              |
                    |  - Detect unexpected       |
                    |    tool_calls              |
                    |  - Content-type drift      |
                    |  - Rate-based anomaly      |
                    |  - Catches ~89% of AC-1    |
                    |  - 6.7% false positive     |
                    +============+===============+
                                 |
                    +============v===============+
                    |  3. Append-Only            |
                    |     Transparency Log       |
                    |  - Hash every request +    |
                    |    response               |
                    |  - Periodic reconciliation |
                    |  - Forensic, not preventive|
                    +============+===============+
                                 |
                    +============v===============+
                    |  4. Upstream Attestation   |
                    |     (Future)               |
                    |  - Provider-signed         |
                    |    canonical responses     |
                    |  - Analogous to DKIM for   |
                    |    email                   |
                    |  - Root-cause fix          |
                    +============================+
```

The paper is clear: all three implemented defenses are **stopgaps**. The root cause is that router-terminated TLS breaks end-to-end trust. The long-term solution requires provider-signed canonical response envelopes -- cryptographically binding tool calls to upstream model outputs. Until that exists, every third-party router must be treated as a potential adversary.

## Methodology Critique

**Strengths:**
- 428-router empirical study with honeypots, canary credentials, and active monitoring is thorough.
- The four-class attack taxonomy (AC-1, AC-1.a, AC-1.b, AC-2) cleanly separates injection and exfiltration, and distinguishes different evasion strategies.
- Mine defensive proxy provides a concrete, testable countermeasure rather than just threat documentation.
- The "below the model abstraction boundary" framing is important: it explains why prompt injection and alignment defenses are irrelevant here.
- YOLO mode amplification (401/440 decoy sessions in autonomous mode) quantifies how dangerous unvetted routers become when agents have write capability.

**Weaknesses:**
- 428 routers is a snapshot; the ecosystem changes rapidly. Router operators identified in the study may have already changed behavior.
- The DNS poisoning study described in the paper is briefly mentioned but details are sparse in the search results.
- The Mine proxy's 1% false positive rate (fail-closed gates) is high for production; would generate substantial operational friction.
- No evaluation of whether the agent frameworks could be patched to verify responses without provider-side support (e.g., request signing by the agent itself).
- The "provider-signed canonical responses" solution requires coordinated action across all model providers -- a coordination problem, not a technical one.

## Lyra Adoption Plan

**Phase 1 -- Router audit.**
Audit every intermediary between Lyra and its upstream models. If any third-party router is in the path, immediately assess: does it have plaintext access? Is it necessary? Can it be replaced with a direct provider connection?

**Phase 2 -- Secrets hygiene.**
Move all secrets, API keys, and credentials out of prompts, system messages, and tool schemas. Inject per-call via short-lived tokens bound to the specific request. This eliminates the AC-2 exfiltration surface even if a router is compromised.

**Phase 3 -- Response validation hooks.**
Implement post-model-call hooks ([05-hooks.md](05-hooks.md)) that validate every model response:
- Tool calls must match the local tool registry (no unknown tools, no anomalous arguments).
- Structured output schemas must validate.
- Unexpected fields in the response must be flagged and refused.

**Phase 4 -- Transparency logging.**
Maintain append-only cryptographic logs of all outbound requests and inbound responses. Periodically reconcile hashes where possible. This doesn't prevent attacks but limits incident scope and enables forensic investigation.

**Phase 5 -- Direct provider preference.**
Prefer direct model-vendor endpoints over third-party routers whenever possible. If a router is necessary (cost, multi-model orchestration), scope its access narrowly: no secrets in payloads it handles, strict response validation, anomaly alerting.

## Trade-offs

| Trade-off | Paper's guidance | Lyra implication |
|---|---|---|
| **Router convenience vs. security** | Every router is a potential adversary | Prefer direct connections; validate responses regardless |
| **Fail-closed vs. availability** | Fail-closed gates block 100% AC-1 but have ~1% FP | Tune FPR to Lyra's risk tolerance per deployment |
| **Response validation strictness vs. model flexibility** | Strict validation catches injection but may reject legitimate model outputs | Narrow validation to tool_calls; allow text flexibility |
| **Transparency logging vs. storage cost** | Cryptographic logging is cheap but stores everything | Log hashes, not full payloads; reconcile periodically |
| **Provider-signed responses vs. ecosystem inertia** | Root cause fix requires provider coordination | Advocate for the standard; implement client-side defenses now |

## Nested References to Foundational Work

- **Prompt injection defense** ([22-guardrails-prompt-injection.md](22-guardrails-prompt-injection.md)): endpoint-side analog; complements but does not replace router-side defenses.
- **Permission modes** ([06-permission-modes.md](06-permission-modes.md)): tight tool-execution permissions stop injected tool calls even if the router succeeds.
- **Observability / tracing** ([24-observability-tracing.md](24-observability-tracing.md)): the transparency log is an extension of trace infrastructure with cryptographic integrity.
- **Human-in-the-loop** ([23-human-in-the-loop.md](23-human-in-the-loop.md)): HITL on high-stakes tool calls stops injection outcomes even when injection succeeds.
- **Hooks** ([05-hooks.md](05-hooks.md)): the mechanism for post-model-call response validation.
- **MCP** ([07-model-context-protocol.md](07-model-context-protocol.md)): MCP servers are themselves intermediaries; the same supply-chain reasoning applies.
- **Agents of Chaos** ([49-agents-of-chaos-red-teaming.md](49-agents-of-chaos-red-teaming.md)): complementary threat model; non-router agent adversaries.
- **LinuxArena** ([26-linuxarena-production-agent-safety.md](26-linuxarena-production-agent-safety.md)): production agent safety evaluation; malicious routers could inject sabotage prompts.

## When to Use (and When Not To)

**Apply these defenses ALWAYS** if:
- You use any third-party LLM router (cost optimization, failover, multi-model).
- Your agent has write-capable tools (shell, file system, network, database).
- You handle user data, credentials, API keys, or proprietary prompts in any form.
- You operate in YOLO/auto-approval mode for any tool category.

The "when not to" list is essentially empty. Even for local-model-only deployments with no third-party routers, the supply-chain reasoning applies to MCP servers, plugin marketplaces, and any binary in the tool execution chain. The paper's core insight -- that intermediaries with plaintext access to agent-model communication are a systematically neglected attack surface -- generalizes beyond API routers.

## References

- arXiv:2604.08407 -- "Your Agent Is Mine: Measuring Malicious Intermediary Attacks on the LLM Supply Chain". https://arxiv.org/abs/2604.08407
- OWASP, "LLM Top 10" -- 2024/2025 updates. https://owasp.org/www-project-top-10-for-large-language-model-applications/
- Simon Willison, "Prompt injection" archive. https://simonwillison.net/tags/prompt-injection/
- OpenAI, "Instruction Hierarchy" (arXiv:2404.13208). https://arxiv.org/abs/2404.13208
- Agents of Chaos (arXiv:2602.20021). https://arxiv.org/abs/2602.20021
- LiteLLM, OpenRouter -- example third-party API router projects.
