# §3.13 Synthesis: Voice & Audio Agents — Deep Research

> **Master Prompt Section:** §3.13 | **Lyra Workstream:** §4.18 Voice Mode (⭐ Flagship)  
> **Covered:** Pipecat, LiveKit Agents, TEN Framework, Smart Turn, Silero VAD, Moshi (2410.00037), CSM/Sesame, OpenAI Realtime API, Kokoro TTS, Orpheus TTS, NVIDIA Parakeet/Canary, Whisper, Open ASR Leaderboard (2510.06961), Full-Duplex-Bench v1 (2503.04721) & v3 (2604.04847), τ-Voice (2603.13686)

---

## 1. Voice Pipeline Architecture (Reference Stack)

```
┌──────────────────────────────────────────────────────────────┐
│              Voice Agent Pipeline                             │
│                                                               │
│  INPUT: Microphone audio                                      │
│       │                                                       │
│       ▼                                                       │
│  ┌──────────┐                                                │
│  │   VAD    │  Voice Activity Detection                       │
│  │  Silero  │  "Is someone speaking right now?"              │
│  └────┬─────┘                                                │
│       │ speech detected                                       │
│       ▼                                                       │
│  ┌──────────┐                                                │
│  │   STT    │  Speech-to-Text                                 │
│  │  Whisper │  Audio → Text                                   │
│  └────┬─────┘                                                │
│       │ transcribed text                                      │
│       ▼                                                       │
│  ┌──────────┐                                                │
│  │  Agent   │  Lyra's core agent loop                         │
│  │  Lyra    │  Text → Reasoning → Text Response               │
│  └────┬─────┘                                                │
│       │ response text                                         │
│       ▼                                                       │
│  ┌──────────┐                                                │
│  │   TTS    │  Text-to-Speech                                 │
│  │  Kokoro  │  Text → Audio                                   │
│  └────┬─────┘                                                │
│       │ audio response                                        │
│       ▼                                                       │
│  OUTPUT: Speaker audio                                        │
│                                                               │
│  TURN-TAKING (Smart Turn):                                    │
│  • Semantic turn detection (not just silence)                 │
│  • Barge-in support: user interrupts agent mid-response       │
│  • 23 languages incl. Vietnamese + English                    │
└──────────────────────────────────────────────────────────────┘
```

---

## 2. Key Components

### VAD: Silero VAD
**Code:** [github.com/snakers4/silero-vad](https://github.com/snakers4/silero-vad)
- De-facto open voice activity detector
- Tiny model, runs on CPU, real-time
- Lyra: Use as default VAD; swap with Smart Turn for semantic turn detection

### STT: Whisper Family
**Code:** [github.com/openai/whisper](https://github.com/openai/whisper)
- **Whisper large-v3 / turbo:** Best multilingual open ASR baseline
- **Strong VI+EN:** Critical for Lyra's multilingual requirement
- **NVIDIA Parakeet/Canary:** Top of HF Open ASR Leaderboard — alternative if higher accuracy needed
- **Open ASR Leaderboard (2510.06961):** Reproducible benchmark for comparing STT models

### TTS: Kokoro-82M
**Code:** [github.com/hexgrad/kokoro](https://github.com/hexgrad/kokoro)
- Tiny (82M params), fast, high-quality, Apache license
- **Default TTS for Lyra:** Small enough to run locally; quality good enough for agent responses
- **Orpheus TTS (alternative):** More expressive (emotion tags, voice cloning, low latency)

### Turn-Taking: Smart Turn
**Code:** [github.com/pipecat-ai/smart-turn](https://github.com/pipecat-ai/smart-turn)
- **Semantic turn detection:** Not just silence detection — understands when the speaker is DONE
- **Barge-in support:** User can interrupt agent mid-response
- **23 languages incl. Vietnamese + English**
- Lyra: Use for natural conversation flow

---

## 3. Frameworks

### Pipecat
**Code:** [github.com/pipecat-ai/pipecat](https://github.com/pipecat-ai/pipecat)
- Real-time voice/multimodal agent framework
- Pipeline-based: connect STT → LLM → TTS components
- WebRTC + telephony support

### LiveKit Agents
**Code:** [github.com/livekit/agents](https://github.com/livekit/agents)
- Realtime voice agents with WebRTC + telephony
- Production-grade, used by many commercial voice agents
- Strong WebRTC stack for browser-based voice

### TEN Framework
**Code:** [github.com/TEN-framework/TEN-Agent](https://github.com/TEN-framework/TEN-Agent)
- Lower-level, multi-language realtime agent framework
- More flexible but more complex

---

## 4. Speech-to-Speech Models (Architecture References)

### Moshi — First Real-Time Full-Duplex Spoken LLM
**Paper:** [arxiv.org/abs/2410.00037](https://arxiv.org/abs/2410.00037) | **Code:** [github.com/kyutai-labs/moshi](https://github.com/kyutai-labs/moshi) | Kyutai

**Key innovation:** Native speech-to-speech — no separate STT→LLM→TTS pipeline. Single model understands and generates speech directly. **Mimi codec** for efficient audio tokenization.

**Lyra relevance:** Study for Phase 2 (full-duplex). Phase 1 uses cascaded pipeline (STT→LLM→TTS).

### CSM — Conversational Speech Model
**Code:** [github.com/SesameAILabs/csm](https://github.com/SesameAILabs/csm) | Sesame

Llama-backbone conversational speech model. Open weights. More natural conversation flow than cascaded systems.

### OpenAI Realtime API
**Docs:** [developers.openai.com/api/docs/guides/realtime](https://developers.openai.com/api/docs/guides/realtime)

Proprietary S2S baseline. Features: barge-in, semantic VAD, MCP integration. Reference for what a production voice agent should feel like.

---

## 5. Benchmarks

### Full-Duplex-Bench v1 (2503.04721)
Turn-taking, backchannel, interruption evaluation. Baseline metrics for voice agent conversation quality.

### Full-Duplex-Bench v3 (2604.04847)
**Disfluency + multi-step tool use.** More realistic: humans hesitate, correct themselves, change topics mid-sentence.

### τ-Voice (2603.13686)
Full-duplex voice over verifiable real-world tasks. Voice + tool use combined.

### Lyra Voice Eval Suite
- Full-Duplex-Bench v3: conversation quality
- τ-Voice: voice + tool use
- Whisper WER: STT accuracy (VI + EN)
- Latency budget: STT <500ms, TTS <300ms, end-to-end <2s

---

## 6. Lyra Voice Architecture (§4.18)

```
┌──────────────────────────────────────────────────────────────┐
│           Lyra Voice Mode Architecture (§4.18)                │
│                                                               │
│  PHASE 1 (MVP): Cascaded Pipeline                            │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ Mic → Silero VAD → Whisper STT → Lyra Agent →        │    │
│  │ Kokoro TTS → Speaker                                 │    │
│  │                                                       │    │
│  │ Turn-taking: Smart Turn (semantic, barge-in)          │    │
│  │ Wake word: "Hey Lyra" (optional)                      │    │
│  │ Push-to-talk: Spacebar (fallback)                     │    │
│  │ Latency target: <2s end-to-end                        │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  PHASE 2 (Full Duplex): Native Speech-to-Speech              │
│  ┌──────────────────────────────────────────────────────┐    │
│  │ Mic → Moshi/CSM-style S2S model → Speaker            │    │
│  │                                                       │    │
│  │ + Lyra tool calls integrated into speech stream       │    │
│  │ + Natural barge-in, backchannel, prosody              │    │
│  │ + Emotion/prosody awareness                           │    │
│  └──────────────────────────────────────────────────────┘    │
│                                                               │
│  PROVIDER SWAPPABILITY:                                       │
│  • STT: Whisper / Parakeet / OpenAI / DeepSeek-Audio         │
│  • TTS: Kokoro / Orpheus / OpenAI / ElevenLabs               │
│  • VAD: Silero / Smart Turn / WebRTC VAD                     │
│  • Same provider-abstraction layer as LLM router (§4.5)     │
│                                                               │
│  PERSONALITY/SFX LAYER (§5.3):                                │
│  • Voice packs: selectable voice + personality               │
│  • Session-start: funny voice cue (Warcraft peon pattern)    │
│  • Answer-complete: notification sound                       │
│  • Hook-integrated (§4.10): PreToolUse/PostToolUse sounds    │
│                                                               │
│  MULTILINGUAL (VI + EN):                                      │
│  • Whisper large-v3: strong VI+EN STT                        │
│  • Kokoro: multilingual TTS (check VI support)               │
│  • Smart Turn: 23 languages incl. Vietnamese                 │
│  • Fallback: OpenAI/DeepSeek STT+TTS for VI                  │
│                                                               │
│  ACCESSIBILITY & PRIVACY:                                     │
│  • On-device option: Whisper + Kokoro run locally            │
│  • Cloud option: better quality, higher latency              │
│  • Privacy: local processing = no audio leaves device        │
│  • Cost: local = free, cloud = per-minute pricing            │
└──────────────────────────────────────────────────────────────┘
```

## Implementation Roadmap

| Phase | Component | Effort | Timeline |
|-------|-----------|--------|----------|
| **P0** | Silero VAD + Whisper STT + Kokoro TTS (cascaded) | Medium | MVP |
| **P0** | Smart Turn semantic turn detection | Low | MVP |
| **P0** | Push-to-talk + wake word | Low | MVP |
| **P1** | Provider swappability (STT/TTS/VAD) | Medium | Post-MVP |
| **P1** | Personality/SFX layer (hooks-integrated) | Low | Post-MVP |
| **P1** | Vietnamese language support | Medium | Post-MVP |
| **P2** | Full-duplex S2S (Moshi/CSM) | Very High | Phase 2 |
| **P2** | Emotion/prosody awareness | High | Phase 2 |
| **P2** | Voice benchmarks (Full-Duplex-Bench, τ-Voice) | Low | Ongoing |
