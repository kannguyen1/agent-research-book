# Voice & Audio Systems — Individual Deep Analysis

> **Date:** 2026-06-01
> **Scope:** 10 systems/benchmarks spanning S2S foundation models, TTS engines, VAD/turn-detection, ASR leaderboard, full-duplex benchmarks, and real-world voice-agent evaluation.
> **Lyra Workstream:** Voice Mode (Flagship) — architecture evaluation for cascaded pipeline (Phase 1) and native full-duplex S2S (Phase 2).

---

## 1. Moshi — Kyutai (arXiv 2410.00037)

### Architecture

Moshi is the **first open-source real-time full-duplex spoken LLM**, treating dialogue as native speech-to-speech generation. Three tightly coupled components:

| Component | Role | Details |
|-----------|------|---------|
| **Helium (7B)** | Text LLM backbone | Pretrained on 2.1T tokens of public English data. |
| **Mimi** | Neural audio codec | 24 kHz input, 12.5 Hz frame rate (80ms/frame), 1.1 kbps bitrate. Residual VQ with 8 codebooks (2048 entries each). First codebook distilled to align with WavLM — encodes **semantic + acoustic jointly**. Causal convolutions for streaming. |
| **Dual-Temporal Hierarchy** | Multi-stream modeling | **Depth Transformer** (small) models inter-codebook dependencies within one timestep. **Temporal Transformer** (7B, extends Helium) models across-time dependencies via an RQ-Transformer variant. |

The key architectural insight is **two-stream modeling**: the model simultaneously processes a *user audio stream* and generates a *Moshi output stream*, eliminating the concept of speaker turns. This enables overlap handling, interruptions, and backchanneling natively.

**Inner Monologue:** Before predicting audio tokens, Moshi predicts time-aligned text tokens as a prefix — a hierarchical generation strategy (text -> semantic tokens -> acoustic tokens) that dramatically improves factual accuracy and language quality. By tuning the text-audio token delay, the same architecture also supports streaming ASR and streaming TTS.

### Key Innovation

- **First open-source full-duplex S2S model** — no ASR/TTS pipeline, no turn concept.
- **Inner Monologue** hierarchical decoding — text anchors before audio generation.
- **Mimi codec** — jointly models semantic and acoustic information at 1.1 kbps, 12.5 Hz. Adopted by CSM and other downstream systems.

### Latency / Quality Benchmarks

| Metric | Value |
|--------|-------|
| Mimi frame size | 80ms (1920 samples @ 24kHz) |
| Acoustic delay | 80ms |
| Theoretical total latency | 160ms |
| Actual latency (L4 GPU) | ~200ms |
| Context window | >5 minutes |
| VRAM (bf16 / int8 / int4) | 16 GB / 8 GB / 4 GB |
| Inference backends | PyTorch (research), MLX (Mac/iOS), Rust (production) |

### Lyra Voice Mode Adoption

**High suitability as Lyra's Phase 2 S2S backbone.** The two-stream architecture is directly applicable to a research agent that needs to handle interruptions gracefully. Mimi codec ecosystem alignment (used by CSM) is a multiplier. Quantization to int4 (4 GB) enables local deployment on consumer hardware. Limitations: English-only, no tool-use capability in the base model — would require significant extension for Lyra's multi-step research workflows. Full-Duplex-Bench evaluation shows end-to-end models like Moshi frequently interrupt users during pauses — a tension between responsiveness and respecting turn boundaries that Lyra must address.

---

## 2. CSM — Sesame AI Labs (2025)

### Architecture

CSM (Conversational Speech Model) is a **1.1B-parameter speech generation model** built on a **Llama-style transformer backbone**, released March 2025 under Apache 2.0. It generates RVQ audio codes from interleaved text + audio inputs using **Mimi** (Kyutai's codec).

Two-component design with a speculative-decoding-style generation loop:

| Component | Size | Role |
|-----------|------|------|
| **Llama Backbone** | ~1B params | Processes interleaved text+audio embeddings; predicts the **first** audio token per frame. |
| **Audio Decoder** | ~100M params | Smaller Llama-based model; takes backbone's last hidden state + first token; autoregressively generates **remaining 31 audio tokens** (32 distinct LM heads, one per token position). |

**Per-frame loop:** Text tokenized via Llama tokenizer -> Backbone forward produces 1 audio token + hidden state -> Decoder autoregressively generates 31 additional tokens -> All 32 tokens embedded (separate table per position) and summed -> Fed back into backbone as input for next frame.

### Key Innovation

- **Llama backbone for speech generation** — reuses proven LLM architecture for audio, enabling natural integration with text-LLM pipelines.
- **Speculative-decoding-style generation** — backbone proposes 1 token, decoder elaborates 31 tokens. NVIDIA TensorRT-LLM exploring this for optimized inference.
- **Open-source conversational speech** — Apache 2.0 license, weights on Hugging Face (sesame/csm-1b).

### Latency / Quality Benchmarks

| Metric | Value |
|--------|-------|
| Parameters (total) | ~1.1B |
| Audio codec | Mimi RVQ (32 tokens/frame) |
| Hardware requirement | CUDA GPU (CUDA 12.4/12.6) |
| Language support | English-primary |
| Voice quality | No specific fine-tuned voice in base model; demo voices from non-open variant |
| Community ports | Safetensors-quantized, streaming TTS fork, TensorRT-LLM in progress |

### Lyra Voice Mode Adoption

**Moderate suitability as a TTS component.** CSM could serve as Lyra's speech generation module, providing natural conversational output with Llama-ecosystem compatibility. However, it is audio-only (requires separate text LLM — which Lyra provides, but adds pipeline complexity). The speculative-decoding architecture is efficient but adds integration overhead. The base model lacks fine-tuned voices; compelling demo quality requires the non-open variant. Best positioned as an alternative to Kokoro/Orpheus for Phase 2 if Llama-backbone uniformity is prioritized.

---

## 3. Kokoro-82M TTS — hexgrad

### Architecture

Kokoro-82M is an **82M-parameter TTS model** built on two research architectures:

| Component | Paper | Role |
|-----------|-------|------|
| **StyleTTS 2** | arXiv 2306.07691 | Core TTS framework — style-adaptive, diffusion-free generation. |
| **ISTFTNet** | arXiv 2203.02395 | Lightweight vocoder for waveform generation. |

- **Decoder-only design** — no diffusion, no encoder release.
- Uses external **espeak-ng** for grapheme-to-phoneme (g2p) conversion.
- Available in **PyTorch** (fp32) and **ONNX** formats. Max output: 30 seconds per generation.
- Trained exclusively on **permissive/non-copyrighted audio** (public domain, Apache/MIT-licensed, synthetic from closed-source providers). No synthetic audio from open TTS models used — legally clean.

### Key Innovation

- **Quality-per-parameter efficiency** — #1 on TTS Spaces Arena Elo (v0.19) with only 82M params and <100 hours of training data, beating models 5-10x larger (XTTS v2: 467M, MetaVoice: 1.2B, Fish Speech: ~500M).
- **Training democratization** — v0.19 cost ~$400; v1.0 cost ~$1,000 (~1,000 A100-80GB GPU-hours).
- **Apache 2.0 license** — commercial deployment explicitly welcomed by creators.

### Latency / Quality Benchmarks

| Metric | Value |
|--------|-------|
| Parameters | 82M |
| Generation time (Replicate T4) | ~1 second per request |
| Real-time factor | <1.0 (faster than real-time) |
| TTS Arena Elo (v0.19) | #1 overall |
| TTS Arena V2 win rate (v1.0) | ~44% |
| Languages (v1.0) | 8 languages, 53 voices |
| Training data | <100 hrs (v0.19) -> few hundred hrs (v1.0) |
| API pricing | <$1 per million characters (~$0.06/hr of generated audio) |

### Lyra Voice Mode Adoption

**Default TTS for Phase 1 MVP.** The combination of Apache 2.0 license, tiny footprint (82M params), ONNX availability (CPU-capable), and proven quality makes Kokoro the strongest open TTS candidate. Runs on CPU — no GPU dependency for Lyra's TTS layer. Limitations: no voice cloning, no conversational prosody tuning, English-centric training data (v1.0 adds 8 languages but predominantly English). g2p failures via espeak-ng can mispronounce unusual words.

---

## 4. Orpheus TTS — Canopy Labs (2025)

### Architecture

Orpheus TTS is a **Speech-LLM** built on **Llama-3.2-3B-Instruct**, released March 2025 under Apache 2.0. Trained on 100k+ hours of English speech data.

- **3B-parameter Llama backbone** fine-tuned for speech token generation.
- Supports **emotion tags** in prompt format: `<laugh>`, `<chuckle>`, `<sigh>`, `<cough>`, `<sniffle>`, `<groan>`, `<yawn>`, `<gasp>`.
- Prompt format: `{voice_name}: <emotion_tag> your text here...`
- **Zero-shot voice cloning** — no fine-tuning needed to clone a reference speaker.
- 8 built-in voices: tara, leah, jess, leo, dan, mia, zac, zoe.
- Generation parameters: `repetition_penalty >= 1.1`; temperature and repetition_penalty control speech rate.

### Key Innovation

- **Emotion-tag-controlled expressiveness** — the first open TTS to expose fine-grained emotional control via inline tags in the prompt. Unique capability among open TTS systems.
- **Zero-shot cloning on a 3B Llama** — competitive with much larger proprietary systems.
- **Streaming with ~200ms latency** — reduces to ~100ms with input streaming optimization.
- Baseten fp8/fp16 optimized inference deployment (May 2025).

### Latency / Quality Benchmarks

| Metric | Value |
|--------|-------|
| Parameters | 3B |
| Streaming latency | ~200ms (base), ~100ms (optimized) |
| Training data | 100k+ hours English speech |
| License | Apache 2.0 |
| Multilingual (April 2025) | 7 model pairs (pretrained + fine-tuned), research preview |

### Lyra Voice Mode Adoption

**Expressive-mode TTS for Lyra.** The emotion-tag capability is uniquely valuable for a research agent that needs to convey nuance (confidence, uncertainty, enthusiasm) in voice responses. Zero-shot voice cloning enables personalized Lyra instances per user. The 3B parameter size is heavier than Kokoro but still deployable; streaming support aligns with real-time requirements. Best deployed as Lyra's **premium expressive TTS option** — Kokoro for fast/responsive short answers, Orpheus for emotionally rich or storytelling responses.

---

## 5. Smart Turn (Pipecat) — Daily.co

### Architecture

Smart Turn is an **open-source semantic turn-detection model** by Pipecat/Daily.co. Unlike traditional VAD (which operates on signal energy), Smart Turn analyzes **raw PCM audio** for semantic, intonation, and pacing cues to determine whether the user has finished speaking.

| Version | Model Size | Languages | Inference | License |
|---------|-----------|-----------|-----------|---------|
| v2 | 360 MB | 14 | GPU recommended | Open weights |
| **v3** | **8 MB** | **23** | **CPU (12ms)** | BSD 2-clause (full open: weights + data + training scripts) |

The **50x size reduction** from v2 to v3 (360 MB -> 8 MB) came from architectural distillation and quantization — not capability loss. Single forward pass over PCM input produces a turn-completion probability. Integrated into Pipecat framework as default turn strategy (v0.0.102+).

### Key Innovation

- **Semantic VAD** — understands *meaning* not just *energy*. Distinguishes thinking pauses from turn-completion pauses.
- **8 MB model, 12ms CPU inference** — deployable on any device, no GPU. Modern CPU: 12ms; budget AWS instance: ~60ms.
- **23 languages** including Vietnamese and English. Fully open: weights, training data, and training scripts all released.

### Language Accuracy Benchmarks (v3)

| Language | Accuracy | Test Samples | False Positive |
|----------|----------|---------------|----------------|
| Turkish | 97.10% | 966 | — |
| Korean | 96.85% | 890 | — |
| Japanese | 96.76% | 834 | — |
| **English** | **94.31%** | 2,846 | — |
| Spanish | 91.97% | 1,295 | — |
| Chinese | 88.57% | 945 | — |
| **Vietnamese** | **81.27%** | 1,004 | 14.84% |

### Lyra Voice Mode Adoption

**Critical for Lyra's Vietnamese-English bilingual requirement.** Smart Turn v3 is the only open turn-detection system supporting Vietnamese. The 81.27% Vietnamese accuracy is a concern — false positives (14.84%) mean the model may prematurely end turns in Vietnamese. Mitigation strategies: tune sensitivity per language, combine with Silero VAD as a fallback gate, calibrate thresholds per language context. The 8 MB footprint and CPU inference make it ideal for always-on edge deployment. Together with Silero VAD, this forms Lyra's **two-stage turn detection**: Silero detects speech presence (energy gate), Smart Turn determines turn completion (semantic gate).

---

## 6. Silero VAD — snakers4

### Architecture

Silero VAD is the **de-facto open-source voice activity detector**, using a modular neural pipeline:

```
Audio (512 samples, 16kHz) -> STFT (spectral features) -> Encoder (feature compression)
  -> RNN Decoder (temporal modeling, hidden state 2x1x128) -> Voice probability (0.0-1.0)
```

- **STFT frontend** extracts spectral features from 32ms chunks (512 samples @ 16kHz). Context window of 64 samples (16kHz) carried across chunks for continuity.
- **RNN Decoder** with internal hidden state (`2x1x128`) for streaming — state persists across chunks.
- Two modes: **batch** (`get_speech_timestamps` — entire files) and **streaming** (`VADIterator` — real-time, stateful).
- Supported formats: PyTorch JIT, ONNX, CoreML (Apple), Rust (Candle framework).

### Key Innovation

- **Extreme efficiency** — 2 MB model, <1ms per 32ms chunk on CPU, ~0.02x real-time factor.
- **MIT license** — fully permissive, no vendor lock-in, no telemetry, no keys, no registration.
- **6,000+ languages** — trained on massively multilingual corpora. V6 "xlarge" variants for English, Russian, German, Spanish.
- **Multi-platform** — Python (native), Rust (multiple crates), Swift (CoreML), C++ (ONNX).

### Latency / Quality Benchmarks

| Metric | Value |
|--------|-------|
| Model size (JIT) | ~2 MB |
| Memory footprint | ~15 MB (including runtime) |
| Single-chunk processing | <1 ms (CPU, single thread) |
| Real-time factor | ~0.02x (processes 32ms audio in <2ms) |
| End-to-end latency (streaming) | ~43-87ms (buffer + processing) |
| CPU usage (Apple Silicon) | <5% single core |
| ONNX speedup over JIT | 4-5x |

### Lyra Voice Mode Adoption

**Foundation-layer component — P0.** Silero VAD is already integrated into virtually every open voice pipeline. For Lyra, it serves as the **first-stage energy gate** before Smart Turn's semantic analysis — Silero detects speech presence, Smart Turn determines turn completion. The MIT license, 2 MB footprint, and cross-platform availability (Python, Rust, Swift, ONNX) make it a zero-risk dependency. Always-listening mode: Silero runs continuously, waking Lyra on speech detection.

---

## 7. OpenAI Realtime API (gpt-realtime, GA August 2025)

### Architecture

OpenAI's Realtime API is a **proprietary single-model multimodal S2S system** accessed via WebSocket or WebRTC. One model handles audio understanding, reasoning, tool calling, and speech generation in a continuous stateful session — eliminating cascading pipeline latency.

| Layer | Detail |
|-------|--------|
| **Transport** | WebSocket (server-side) or WebRTC (browser/client, built-in echo cancellation) |
| **Session** | Single stateful context — persona, tools, memory persist while connected |
| **Input** | Audio frames (16kHz PCM/Opus), text chunks, images, events |
| **Output** | Incremental transcripts, function/tool calls, TTS audio chunks |
| **Turn control** | `response.create` events or auto-turn-taking managed by the model |

**GA release features (August 2025):** Remote MCP server support (auto tool discovery), barge-in (semantic-level turn-taking with configurable "eagerness"), SIP phone calling (PSTN/PBX), asynchronous function calling (non-blocking), image input (visual grounding), reusable prompts, two new voices (Cedar, Marin), 20% price reduction ($32/M input, $64/M output).

### Key Innovation

- **Unified S2S model** — eliminates cascading ASR->LLM->TTS pipeline latency. Speech nuance (emotion, tone, non-verbal cues) survives encoding.
- **Native MCP integration** — voice agents connect directly to any MCP-compatible tool server without custom middleware. Enterprise deployments: Zillow (property search), T-Mobile (customer service).
- **Barge-in as first-class feature** — the model distinguishes meaningful interruptions from ambient noise at the semantic level.

### Latency / Quality Benchmarks

| Metric | Value |
|--------|-------|
| Time-to-first-phoneme | 200-350ms (210ms best case) |
| Time-to-first-voice (TTFV) | 450-900ms |
| Full sentence response | 1.2-2.0s |
| End-to-end turn | 1.2-1.6s |
| WebRTC LAN latency | ~210ms |
| WebSocket WAN latency (cafe Wi-Fi) | ~650ms |
| Big Bench Audio (reasoning) | 82.8% (+17.2pp from Dec 2024 preview) |
| ComplexFuncBench (tool calling) | 66.5% (+16.8pp from preview) |
| Uptime (early production) | 99.2% |

### Lyra Voice Mode Adoption

**Production baseline and quality ceiling — not self-hostable.** The Realtime API provides the gold-standard S2S experience Lyra should aim to match: natural turn-taking, tool calling, MCP integration, barge-in. However, it is **proprietary, cloud-only, and expensive** ($64/M output tokens). For Lyra's goal as a self-hostable research agent, the Realtime API serves as an **architectural reference** and optional premium backend (provider option for users who prefer cloud quality). The architecture — single-model multimodal, stateful session, semantic turn-taking, MCP tool bridge — is the template for Lyra's Phase 2 native S2S design.

---

## 8. NVIDIA Parakeet / Canary — Open ASR Leaderboard

### Architecture

Both families use NVIDIA's **Fast Conformer** encoder (2x faster than standard Conformer), built in the **NeMo** framework. The key architectural distinction is the **decoder type**:

| Family | Encoder | Decoder | Params | Best Use |
|--------|---------|---------|--------|----------|
| **Canary** | Fast Conformer | Transformer/LLM (Qwen 2.5B) | 1B-2.5B | Maximum accuracy, contextual ASR |
| **Parakeet (TDT)** | Fast Conformer | Token-and-Duration Transducer | 0.6B-1.1B | Speed-optimized, real-time |
| **Parakeet (CTC)** | Fast Conformer | CTC | 0.6B-1.1B | Batch/long-form, maximum throughput |

**Canary-Qwen-2.5B (2025):** NVIDIA's first open-source Speech-Augmented Language Model (SALM) — Fast Conformer encoder + Qwen 2.5B LLM decoder. Trained on 234,000 hours of English speech. Enables contextual understanding beyond transcription.

**Canary-1B-Flash (March 2025):** 32 encoder layers, 4 decoder layers, 1,046 RTFx — speed-optimized variant.

**Granary dataset (August 2025):** ~1M-hour open-source multilingual corpus covering 25 European languages, powering Canary-1B-v2 and Parakeet-TDT-v3.

### Key Innovation

- **Decoder-type spectrum** — LLM for accuracy, TDT for speed, CTC for throughput. Users choose the tradeoff. Parakeet-TDT-v2 transcribes 1 hour of audio in ~1 second (3,386 RTFx).
- **Canary-Qwen SALM** — first open-source combination of ASR encoder with LLM decoder, bridging transcription and understanding.
- **Granary dataset** — democratizes multilingual ASR training at scale.

### Open ASR Leaderboard Rankings (Late 2025)

| Model | WER | RTFx | Params | License |
|-------|-----|------|--------|---------|
| **nvidia/canary-qwen-2.5B** | **5.63%** | 418 | 2.5B | Apache 2.0 |
| ibm/granite-speech-3.3-8B | 5.74% | 145 | 8B | Open |
| microsoft/Phi-4-multimodal-instruct | 6.02% | 151 | — | Open |
| **nvidia/parakeet-tdt-0.6b-v2** | 6.05% | **3,386** | 600M | CC-BY-4.0 |
| nvidia/parakeet-ctc-1.1b | 6.68% | 2,794 | 1.1B | Open |

### Lyra Voice Mode Adoption

**Primary ASR candidate tiered by deployment:**
- **Cloud/LAN:** Canary-Qwen-2.5B for maximum accuracy (5.63% WER) — research-grade transcription.
- **Edge/real-time:** Parakeet-TDT-0.6B-v2 for speed (3,386 RTFx — 1 hour transcribed in ~1 second).
- **Batch/long-form:** Parakeet-CTC-1.1B for throughput (2,794 RTFx).

**Vietnamese support:** Canary-1B-v2 covers 25 EU languages; Vietnamese support requires verification. Whisper large-v3 remains the fallback for wider language coverage (higher WER but proven multilingual). Key tradeoff: Canary/Parakeet require GPU for optimal performance; Whisper is more CPU-tolerant.

---

## 9. Full-Duplex-Bench — v1 (2503.04721) and v3 (2604.04847)

### v1 (2503.04721, ASRU 2025)

Systematic benchmark for evaluating **full-duplex spoken dialogue models (SDMs)** on turn-taking capabilities. Four evaluation dimensions:

1. **Pause Handling** — Does the model stay silent during natural user pauses?
2. **Backchanneling** — Does the model produce appropriate short acknowledgments ("mm-hmm", "right") at the right moments?
3. **Smooth Turn-Taking** — What is the response latency after user finishes speaking?
4. **User Interruption Management** — How does the model handle being interrupted mid-response?

**Key findings:**
- **Gemini Live** — best backchannel timing (lowest Turn-Overlap Rate and Jensen-Shannon Divergence).
- **Freeze-Omni** — lowest interruption rate (dedicated speak/listen state modules).
- **End-to-end models (dGSLM, Moshi)** — frequently interrupt users during pauses. This reveals a fundamental tension: low-latency responsiveness vs. respecting turn boundaries.

### v3 (2604.04847, April 2026)

Extends the benchmark to **real-world disfluency** and **multi-step tool use**:
- Real human audio with 5 disfluency categories: repetitions, blocks, insertions, substitutions, deletions.
- Multi-step tool-calling scenarios across 4 task domains.

**Key results:**

| Model | Pass@1 | Interruption Rate | Latency | Turn-Taking Rate |
|-------|--------|-------------------|---------|------------------|
| **GPT-Realtime** | **0.600** | 13.5% | — | — |
| Gemini Live 3.1 | — | — | 4.25s | 78.0% (lowest) |
| Cascaded (Whisper-GPT4o-TTS) | — | **0%** | 10.12s (highest) | 100% (perfect) |

**Critical finding:** All systems fail consistently on **self-correction handling** and **multi-step reasoning in difficult scenarios**. 79-90% of failures stem from agent behavior (tool use errors, misunderstanding spoken input, poor turn-taking).

### Lyra Voice Mode Adoption

**Primary voice evaluation framework.** Full-Duplex-Bench v3's disfluency and tool-use benchmarks are directly relevant to Lyra: users will self-correct mid-sentence, speak with disfluencies, and issue multi-step research commands. The finding that cascaded pipelines achieve 0% interruptions (at the cost of 10s latency) vs. full-duplex models interrupting 13.5% of the time defines Lyra's core tradeoff to optimize. Every voice mode update should be regression-tested against this benchmark.

---

## 10. τ-Voice (arXiv 2603.13686)

### Architecture

τ-Voice is a benchmark for evaluating **full-duplex voice agents on verifiable real-world tasks**, submitted March 2026. Extends the τ²-bench framework into voice, uniquely combining three dimensions that prior benchmarks evaluated in isolation:

1. **Verifiable task completion** — correct API calls, database state changes (not human judgment).
2. **Full-duplex interaction** — turn-taking, interruptions, backchanneling.
3. **Realistic audio environments** — background noise, burst sounds, diverse accents, G.711 μ-law telephony compression, frame drops.

**Tick-based orchestrator** discretizes audio into 200ms ticks, decoupling simulation time from wall-clock time. This enables using the most capable LLMs for user simulation without real-time constraints — ensuring reproducibility.

**Voice User Simulator pipeline:** LLM text generation -> TTS synthesis -> environmental audio mixing (noise, compression, frame drops) -> turn-taking policy with configurable thresholds.

**278 tasks** across 3 domains: Retail (114), Airline (50), Telecom (114).

### Key Innovation

- **First benchmark combining all three dimensions** (task completion + full-duplex + realistic audio).
- **Tick-based simulation** — reproducible, LLM-agnostic evaluation.
- **Verifiable ground truth** — task success measured by correct API calls and state changes, not subjective quality ratings.

### Headline Results

| Condition | Best Voice Agent | Text SOTA (GPT-5) |
|-----------|-----------------|-------------------|
| **Clean** (no noise, no interruptions) | **31-51%** | **85%** |
| **Realistic** (noise, accents, turn-taking) | **26-38%** | — |

**Voice agents retain only 30-45% of text capability.** Under realistic conditions, performance drops further.

**Provider trade-offs:**
- **xAI (Grok):** Best task completion (51% Clean / 38% Realistic) but highest interrupt rate (84%) — task-focused but socially disruptive.
- **OpenAI (Realtime):** Fastest latency (0.90s), 100% responsiveness, but lowest selectivity (6%) — responds to everything including non-speech.
- **Google (Gemini Live):** Most robust to degradation (only 17% loss from Clean to Realistic vs. 24-28% for others) — best noise resilience.

### Lyra Voice Mode Adoption

**Critical benchmark for Lyra's real-world evaluation.** τ-Voice directly defines Lyra's success criteria: task completion rate under realistic voice conditions (noise, accents, interruptions). The finding that voice agents retain only 30-45% of text capability is a sobering calibration for expectations. Lyra's architecture should specifically target the identified failure modes:

- **Tool use errors under audio noise** — ASR robustness investments directly improve task completion.
- **Misunderstanding spoken input with accents** — accent-robust ASR and multi-language support reduce this failure class.
- **Poor turn-taking during interruptions** — Smart Turn + Silero VAD tuning validated against τ-Voice scenarios.
- **Selectivity (6% for OpenAI)** — Lyra must distinguish task-directed speech from ambient conversation.

The tick-based simulator design provides a template for Lyra's own regression testing framework.

---

## Cross-System Comparison Matrix

| System | Type | Open Source | Size | Latency | Lyra Phase | Priority |
|--------|------|-------------|------|---------|------------|----------|
| **Moshi** | S2S Foundation | Yes (Apache) | 7B | ~200ms | Phase 2 | High |
| **CSM** | Speech Generation | Yes (Apache) | 1.1B | — | Phase 2 alt | Medium |
| **Kokoro-82M** | TTS | Yes (Apache 2.0) | 82M | ~1s/req | Phase 1 | P0 |
| **Orpheus TTS** | Speech-LLM TTS | Yes (Apache 2.0) | 3B | ~100-200ms | Phase 1 exp | P2 |
| **Smart Turn v3** | Turn Detection | Yes (BSD-2) | 8 MB | 12ms (CPU) | Phase 1 | P0 |
| **Silero VAD** | Voice Activity | Yes (MIT) | 2 MB | <1ms/chunk | Phase 1 | P0 |
| **OpenAI Realtime** | S2S API | No (proprietary) | — | ~200-450ms | Premium opt | Medium |
| **Parakeet/Canary** | ASR | Yes (various) | 0.6B-2.5B | 418-3386 RTFx | Phase 1 | P1 |
| **Full-Duplex-Bench** | Benchmark | Yes | — | — | Eval | P0 |
| **τ-Voice** | Benchmark | Yes | — | — | Eval | P1 |

---

## Lyra Voice Pipeline — Architecture Decision

### Phase 1 MVP: Cascaded Pipeline (Target: <2s end-to-end)

```
Microphone (16kHz PCM)
    │
    ▼
┌──────────────┐
│  Silero VAD  │  ← Energy gate: "is anyone speaking?" (2 MB, <1ms, MIT)
└──────┬───────┘
       │ speech detected
       ▼
┌──────────────┐
│ Smart Turn   │  ← Semantic gate: "are they done?" (8 MB, 12ms, 23 langs)
│     v3       │     VI accuracy: 81.27% — needs calibration
└──────┬───────┘
       │ turn complete
       ▼
┌──────────────┐
│ ASR Engine   │  ← Parakeet-TDT-0.6B (3386 RTFx) or Canary-Qwen-2.5B (5.63% WER)
│              │     Whisper large-v3 fallback for Vietnamese
└──────┬───────┘
       │ text transcript
       ▼
┌──────────────┐
│  Lyra LLM    │  ← Research agent: reasoning, multi-hop, tool calls
└──────┬───────┘
       │ response text
       ▼
┌──────────────┐
│ TTS Engine   │  ← Kokoro-82M (fast/default) or Orpheus (expressive)
│              │     Both Apache 2.0, CPU-capable
└──────┬───────┘
       │
       ▼
Audio Output (24kHz PCM)
```

Wake word: "Hey Lyra" (optional, Silero always-listening mode). Push-to-talk: Spacebar (fallback).

### Phase 2 Target: Native Full-Duplex S2S

Moshi-based architecture with Inner Monologue, two-stream modeling, and tool-use extension. Target: match OpenAI Realtime conversational quality while remaining fully self-hostable.

### Key Tradeoffs to Resolve

1. **Vietnamese turn detection:** Smart Turn v3 at 81.27% accuracy needs language-specific threshold tuning. Mitigation: Silero energy gate + Smart Turn semantic gate; calibrate per-language.
2. **Vietnamese ASR:** Verify Canary/Parakeet Vietnamese support. Whisper large-v3 as proven fallback (higher WER but reliable multilingual).
3. **Cascaded vs. S2S:** τ-Voice shows cascaded = 0% interruptions at 10s latency; full-duplex = 13.5% interruptions at sub-second latency. Phase 1 accepts the latency cost for correctness; Phase 2 targets S2S with interruption-rate safeguards.
4. **Evaluation rigor:** Deploy Full-Duplex-Bench v3 (turn-taking + disfluency) and τ-Voice (task completion + realistic audio) as Lyra's voice regression suite. Gate all voice mode changes on benchmark scores.
