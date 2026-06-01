# 288 -- Harmony-Voice: Architecture of a Latency-Bound Voice-First Agent

**Anchors.** Harmony-Voice -- voice-first agent with Realtime API integration and handoff to text specialists ([projects/harmony-voice](../projects/harmony-voice/)). Companion: [137-voice-agents](137-voice-agents.md), [48-voiceagentrag-dual-agent](48-voiceagentrag-dual-agent.md), [77-meta-tts-agentic-coding](77-meta-tts-agentic-coding.md), [260-openai-agents-sdk-deep-dive](260-openai-agents-sdk-deep-dive.md). Synthesis anchors: [225](225-agent-era-scaling-synthesis.md), [258](258-agent-protocol-stack-synthesis-2026.md), [263](263-production-agent-runtime-synthesis-2026.md), [268](268-agent-operations-synthesis-2026.md), [273](273-agent-security-synthesis-2026.md), [277](277-agent-ux-patterns-2026.md).

**One-line definition.** Harmony-Voice is the **latency-bound voice-first agent** that provides real-time spoken interaction with sub-second response latency. Its architecture is built around the OpenAI Realtime API for voice processing, a handoff pattern that routes complex tasks from the voice agent to text-specialist agents, an audio-aware security layer that defends against transcription-injection and audio-adversarial attacks, and a latency budget that constrains every architectural decision -- from model selection (Haiku-class for voice, Sonnet-class for handoff targets) to network topology (edge deployment) to session state management (fast key-value store, not disk). The voice agent is the triage layer; text specialists do the heavy lifting. The load-bearing SLO is P99 first-token latency under 300ms and P99 end-to-end response under 2 seconds.

---

## 1. Core Architecture

### 1.1 The Voice Pipeline

The voice processing pipeline converts speech to response and back with minimal latency:

```
[User Speech]
        │
        ▼
[Audio Capture]  ← microphone, 16kHz mono, 24ms frames
        │
        ▼
[Voice Activity Detection (VAD)]  ← Silero VAD or WebRTC VAD; detect speech start/end
        │
        ▼
[Speech-to-Text (STT)]  ← OpenAI Realtime API or Whisper; streaming transcription
        │
        ▼
[Intent Classification]  ← lightweight classifier: "simple Q&A" / "complex task" / "action request"
        │
        ├── (simple)──► [Voice Agent Response]  ← direct LLM response via TTS
        │
        └── (complex/action)──► [Handoff to Text Specialist]
                │
                ▼
        [Text Specialist processes task]  ← full context, tools, reasoning
                │
                ▼
        [Response Summary]  ← text specialist summarizes for voice delivery
                │
                ▼
        [Text-to-Speech (TTS)]  ← OpenAI TTS or ElevenLabs; natural-sounding voice
                │
                ▼
        [Audio Output]  ← speaker; audio buffer management for smooth playback
```

**Latency budget breakdown (target: < 2 seconds end-to-end):**

| Stage | Budget | Cumulative |
|-------|--------|------------|
| Audio capture + VAD | 100ms | 100ms |
| Speech-to-text (streaming) | 200ms | 300ms |
| Intent classification | 50ms | 350ms |
| LLM first token (voice agent) | 200ms | 550ms |
| Remaining LLM response | 500ms | 1050ms |
| Text-to-speech (first audio) | 150ms | 1200ms |
| Remaining TTS + playback | 800ms | 2000ms |

Every architectural decision is evaluated against this budget. A component that pushes latency beyond 2 seconds is not acceptable for voice interaction.

### 1.2 Handoff Architecture

The handoff from voice agent to text specialist is the defining architectural pattern:

```
[Voice Agent (Realtime API)]
        │
        │  "I need to analyze this spreadsheet and create a chart"
        │
        ▼
[Intent Router]
        │
        ├── (complexity < threshold) → [Voice Agent handles directly]
        │      Response: "The answer is..." (spoken)
        │
        └── (complexity > threshold) → [Handoff to Text Specialist]
                │
                ▼
        [Handoff Protocol]  ← structured message with full context
        {
          "user_intent": "analyze spreadsheet and create chart",
          "transcript": "full user utterance",
          "context": {channel: "voice", user_id: "...", session_id: "..."},
          "delivery": {return_summary: true, max_summary_length: 3_sentences}
        }
                │
                ▼
        [Text Specialist (Agents SDK)]  ← full model, full tools, full reasoning
                │
                ▼
        [Response Formatting]
                │
                ├── [Summary] → [Voice Agent] → "I've analyzed your spreadsheet. Revenue grew 15%..."
                ├── [Chart] → [Delivered to user's screen/email/channel of choice]
                └── [Detailed Analysis] → [Saved to user's context for follow-up]
```

The handoff is implemented using OpenAI Agents SDK's native `transfer_to_agent` pattern. The voice agent is one agent in the handoff graph; text specialists are other agents. The SDK manages the handoff lifecycle, context transfer, and response routing.

### 1.3 Audio-Aware Security Layer

Voice introduces unique attack surfaces that text-only agents do not face:

- **Transcription injection:** An attacker embeds prompt-injection payloads in audio that the STT system transcribes into the agent's input. Defense: audio classifier that analyzes the raw audio waveform for adversarial patterns before transcription; the classifier is trained on known audio-adversarial attacks.
- **Voice cloning / impersonation:** An attacker uses a cloned voice to impersonate the user and issue commands. Defense: speaker verification (voice biometrics) before accepting consequential commands; the verification model is separate from the STT model.
- **Ultrasonic / inaudible commands:** An attacker embeds commands in frequencies above human hearing that STT systems can still transcribe. Defense: bandpass filter on audio input (80Hz-8kHz) that removes ultrasonic content before processing.

---

## 2. Component Breakdown by Seven-Layer Stack

### L1 -- Foundation

Standard `harness_core/foundation/`. Permission Bridge with voice-specific bright-lines: VOICE_TRIGGERED_PURCHASE (requires explicit confirmation), VOICE_TRIGGERED_MESSAGE_EXTERNAL (requires confirmation of recipient), VOICE_TRIGGERED_FILE_DELETE (requires confirmation), VOICE_TRIGGERED_ACCOUNT_CHANGE (requires multi-factor re-authentication). The daemon maintains cross-session voice context (user preferences, voice profile, common intents).

### L2 -- Capability (Latency-Optimized)

- **Pretraining (A1):** Voice agent uses Haiku-class models (Haiku 4.5 or GPT-5.1-mini-nano) for minimal latency. Text specialists use Sonnet-class models for complex tasks. The triage model is the cheapest model that can accurately classify intents -- intent classification accuracy is a monitored SLI.
- **Test-Time Compute (A2):** Minimal in the voice agent (no extended thinking -- latency budget doesn't allow it). Full TTC in text specialists (which are not latency-bound). The separation of voice (low TTC, low latency) from text (high TTC, latency-tolerant) is the key architectural insight.
- **Trajectory Budget (A3):** Very short in voice (1-3 turns). Normal in text specialists. The voice agent's trajectory is effectively "classify intent + generate brief response or handoff."
- **Multi-Agent (A4):** The handoff pattern is the multi-agent architecture. The voice agent is the lead; text specialists are teammates. The team communication uses structured handoff messages, not free-form chat.
- **Verifier (V):** Voice agent outputs are not independently verified (latency budget). Text specialist outputs are verified through standard verifier patterns. For voice-triggered consequential actions, a confirmation step ("I'm about to send $50 to Alice. Confirm?") serves as the human-verification gate.

### L3 -- Protocol Stack (Voice + Channel Integration)

- **MCP** ([256](256-mcp-2025-2026-evolution.md)): Voice-tool MCPs: calendar MCP, contact lookup MCP, alarms/timers MCP, navigation MCP, weather MCP, music control MCP. All optimized for sub-100ms response to keep within the latency budget. Tools that require longer processing (spreadsheet analysis, document generation) are routed to text specialists.
- **A2A** ([254](254-a2a-protocol-deep-dive.md)): Harmony-Voice exposes `voice-assistant` capability via A2A. The voice agent can invoke text specialists across A2A for cross-runtime handoffs (e.g., invoking a LangGraph-based research agent from the voice interface).
- **AGNTCY** ([255](255-agntcy-oasf-acp-deep-dive.md)): Published OASF manifest.
- **Tailscale + NATS** ([253](253-tailscale-nats-mesh-for-distributed-agents.md)): Cross-device voice continuity -- start a conversation on the phone, continue on the desktop. Session state synced via NATS JetStream.
- **SKILL.md + Marketplace** ([257](257-agent-skill-marketplace-landscape.md)): Voice skills with audio-content awareness. Skills that process audio (music identification, sound classification, accent detection) require `verified-vendor` trust tier.
- **Routines** ([252](252-routines-pattern-for-self-hosted-agents.md)): Scheduled voice notifications, reminders, morning briefing, evening reflection.

### L4 -- Runtime (OpenAI Agents SDK + Realtime API)

OpenAI Agents SDK ([260](260-openai-agents-sdk-deep-dive.md)) is the natural runtime:

- **Realtime API** for voice processing (STT + LLM + TTS in a unified WebSocket connection). This eliminates the latency of separate STT and TTS calls.
- **Agents SDK handoff** (`transfer_to_agent`) for routing complex tasks from the voice agent to text specialists.
- **Session management** via the SDK's session primitives, with session state persisted to a fast key-value store (Redis) for sub-millisecond access.
- **LangGraph** backend ([259](259-langgraph-deep-dive.md)) for the text specialists (the heavy-lifting agents that are not latency-bound).

### L5 -- Security (Audio-Aware Defense)

- **Audio-Aware Classifiers:** Three specialized classifiers:
  1. **Adversarial audio detector:** trained to detect audio with embedded adversarial patterns designed to manipulate STT output.
  2. **Speaker verification:** voice-biometric model that verifies the speaker's identity before accepting consequential commands.
  3. **Ultrasonic filter:** hardware/software bandpass filter that removes frequencies below 80Hz and above 8kHz before audio reaches the STT pipeline.
- **Transcription-Spotlight Boundary:** The STT output is marked as "untrusted-audio-transcription" in the instruction hierarchy. The LLM is trained to treat transcribed text as potentially adversarial.
- **Prompt-injection defense:** Standard classifiers at the transcription boundary. Spotlight prompting on transcribed text.
- **Bright-line gates:** VOICE_TRIGGERED_PURCHASE, VOICE_TRIGGERED_SEND_MESSAGE, VOICE_TRIGGERED_DELETE, VOICE_TRIGGERED_ACCOUNT_MODIFICATION. All require explicit user confirmation -- the agent speaks "I'm about to X. Say 'confirm' to proceed."
- **Isolation:** Per-session container. Egress allowlist: only voice-tool APIs. No arbitrary outbound network access from the voice agent.

### L6 -- Operations (Latency-Bound SRE)

- **Observability:** Per-utterance spans with latency breakdown per pipeline stage. Latency P50, P95, P99 tracked per stage. Handoff success rate tracked. Cost attribution per interaction.
- **Evaluation:** Voice transcription accuracy (WER -- Word Error Rate). Intent classification accuracy. Handoff appropriateness (did the voice agent correctly identify that handoff was needed?). User satisfaction (post-interaction survey or implicit signal from follow-up interaction patterns).
- **Durability:** Session state in Redis (fast, ephemeral). Longer-lived context (user preferences, learned patterns) in SQLite/Postgres. The voice agent itself is stateless -- all state lives in the session store and the text specialists.
- **SRE:** Load-bearing SLOs: P99 first-token latency < 300ms, P99 end-to-end latency < 2 seconds, P99 VAD accuracy > 98%, availability > 99.5%. Runbooks for: latency spike (degrade to text-only, investigate STT/TTS latency), STT model regression (rollback to previous STT model version), handoff failure flood (revert to voice-agent-only mode temporarily).

### L7 -- Compliance

- **GDPR:** Voice recordings are personal data (biometric data if speaker verification is used). Explicit consent required for recording. Retention policy: recordings deleted after processing unless user opts into retention. Right-to-erasure must cascade to all stored recordings.
- **EU AI Act:** Limited risk for general voice assistant. High-risk if used in contexts covered by Annex III (e.g., voice-based biometric categorization). Transparency obligation: the agent must disclose that it is AI (achieved through its voice introduction).
- **HIPAA / Financial:** If used in regulated voice channels (healthcare triage, banking voice assistant), additional controls apply: BAA for healthcare, PCI-DSS for payment card voice input, encryption at rest for all stored voice data.

---

## 3. Deployment Architecture

```
[Edge Deployment (near-user)]
    │
    ├── [Audio Pipeline]  ← VAD, bandpass filter, audio capture
    ├── [Voice Agent (Realtime API)]  ← STT + LLM + TTS, unified WebSocket
    ├── [Intent Router]  ← lightweight classifier
    ├── [Session Store (Redis)]  ← fast key-value, sub-ms access
    │
    └── [Handoff Bridge]  ← routes complex tasks to text specialists
            │
            ▼
[Backend (cloud / local)]
    │
    ├── [Text Specialist 1: Research]  ← LangGraph + Sonnet
    ├── [Text Specialist 2: Code]  ← LangGraph + custom ACI
    ├── [Text Specialist 3: Data Analysis]  ← LangGraph + tools
    ├── [Text Specialist 4: General Q&A]  ← agents SDK
    │
    ├── [Memory Stack]  ← SQLite/Chroma, 3-tier
    ├── [Observability]  ← HIR events per utterance
    └── [Speaker Verification DB]  ← voice biometrics
```

---

## 4. Implementation Considerations

### 4.1 Session Continuity Across Channels

Voice sessions must survive channel switches. A user starts a conversation on voice ("find me flights to Tokyo") and continues on text ("actually, make it business class"). The session state architecture handles this:

```
[Session ID: sess_7f3a]  ← shared across voice and text channels
        │
        ├── [Voice Session State (Redis)]  ← current utterance, VAD state, audio buffer
        ├── [Text Session State (Redis)]  ← conversation history, context assembly
        └── [Persistent Session State (SQLite)]  ← user preferences, long-term context
```

When the user switches from voice to text, the voice agent writes its final state to Redis with a session ID. The text channel reads the session ID and picks up the conversation from where voice left off. The NATS JetStream layer syncs session state across devices.

### 4.2 Voice-to-Text Handoff Protocol

The structured handoff message between voice and text specialists must carry sufficient context for the text specialist to pick up seamlessly:

```python
@dataclass
class VoiceToTextHandoff:
    session_id: str
    transcript: str             # full transcribed utterance
    intent: str                 # classified intent
    intent_confidence: float    # classifier confidence
    entities: dict              # extracted entities (dates, names, amounts)
    context_window: list[dict]  # last N messages in the conversation
    user_preferences: dict      # from Honcho user model
    delivery_spec: DeliverySpec # how to return results (summary, full, chart, etc.)
    traceparent: str            # for cross-runtime observability
```

### 4.3 Graceful Degradation Under Latency

When latency spikes (network congestion, model overload), Harmony-Voice degrades gracefully:
- **Primary degradation:** Switch from Realtime API (unified STT+LLM+TTS) to separate components (faster STT, local TTS cache for common responses).
- **Secondary degradation:** Switch from voice to text-only mode. Notify the user: "I'm having trouble with voice right now. I'll text you instead."
- **Tertiary degradation:** Queue the request for async processing. "I'll work on that and let you know when I'm done."
- The degradation ladder is defined in the SRE runbooks and triggered automatically when latency SLOs are breached.

### 4.4 Voice Model Selection Strategy

The voice agent's model selection follows a tiered strategy constrained by latency:
- **Real-time tier (sub-200ms):** Haiku 4.5 or GPT-5.1-mini-nano. Used for: intent classification, simple Q&A, command parsing, confirmation dialogs.
- **Batched tier (1-5s):** Sonnet 4.6. Used for: complex intent understanding, multi-turn context assembly, handoff decisions.
- **Async tier (10s+):** Opus 4.5. Used for: deep analysis requested via voice but delivered later ("research this topic and send me a summary").

---

**One-line takeaway.** Harmony-Voice is the latency-bound voice-first agent whose architecture is defined by a 2-second end-to-end latency budget that constrains every decision -- the voice agent uses Haiku-class models on the Realtime API for sub-300ms first token, the handoff-to-text-specialist pattern separates low-latency triage from high-capability processing, audio-aware classifiers (adversarial audio detector, speaker verification, ultrasonic filter) defend against voice-specific attack surfaces, session state in Redis with cross-channel continuity enables seamless voice-to-text transitions, and a graceful degradation ladder (Realtime → separate STT/TTS → text-only → async) prevents hard failures under latency spikes; the architectural insight is that voice agents and text agents have fundamentally different latency requirements, and composing them through structured handoff rather than trying to make one agent serve both is the production-grade pattern.
