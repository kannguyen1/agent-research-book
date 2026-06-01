# 48 -- VoiceAgentRAG: Dual-Agent Architecture for Real-Time Voice

**Definition.** VoiceAgentRAG (Salesforce AI Research, arXiv:2603.02206, March 2026; Apache 2.0 license) is an open-source **dual-agent memory router** for real-time voice agents. It splits the workload between a **Slow Thinker** (background agent that monitors the conversation, predicts likely follow-ups, and pre-fetches document chunks into a FAISS-backed semantic cache) and a **Fast Talker** (foreground agent that reads exclusively from the sub-millisecond cache). The design targets the **RAG latency bottleneck** that makes naive retrieval unusable in voice interactions, achieving a **316x retrieval speedup** (from 110ms to 0.35ms) with a 75% overall cache hit rate.

## Problem it solves

A voice agent has a strict perceived-latency budget: humans find conversational delays > ~300 ms jarring. Vector-store retrieval round-trips frequently exceed 100-300ms by themselves. Classic RAG (retrieve then generate) inflates first-token latency well past the comfort threshold. Naive fixes -- bigger cache, denormalized indexes, approximate retrieval -- help marginally and blow up either index cost or recall.

The dual-agent split reframes the problem: retrieval does not have to be on the critical path. If another agent is listening and *anticipates* what the user will need, retrieval can happen *before* the question is asked. When the question arrives, the answer is already cached. This is inspired by Kahneman's System 1 (fast, intuitive) / System 2 (slow, deliberate) cognitive framework.

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│            VoiceAgentRAG DUAL-AGENT ARCHITECTURE             │
│                                                              │
│  ┌──────────────────────────┐  ┌──────────────────────────┐ │
│  │    FAST TALKER           │  │    SLOW THINKER          │ │
│  │    (Foreground, latency- │  │    (Background, async)   │ │
│  │     critical path)       │  │                          │ │
│  │                          │  │                          │ │
│  │  User speaks             │  │  Monitors transcript     │ │
│  │      │                   │  │      │                   │ │
│  │      ▼                   │  │      ▼                   │ │
│  │  Check FAISS cache       │  │  LLM predicts 3-5       │ │
│  │  (semantic lookup,       │  │  likely next topics     │ │
│  │   ~0.35ms)               │  │      │                   │ │
│  │      │                   │  │      ▼                   │ │
│  │  ┌───┴───┐               │  │  Query vector store     │ │
│  │  │HIT    │ MISS          │  │  for each topic         │ │
│  │  ▼       ▼               │  │      │                   │ │
│  │ Return  Fallback:        │  │      ▼                   │ │
│  │ cached  direct vector    │  │  Pre-populate FAISS     │ │
│  │ chunks  query or hedge   │  │  cache (keyed by        │ │
│  │          ("one moment")  │  │  document embeddings)   │ │
│  │      │                   │  │                          │ │
│  │      ▼                   │  │  Loop: predict → fetch  │ │
│  │  LLM generates           │  │  (async, non-blocking)  │ │
│  │  response with context   │  │                          │ │
│  └──────────────────────────┘  └──────────────────────────┘ │
│                                                              │
│  Shared: FAISS IndexFlatIP semantic cache (in-memory)        │
│          Vector store (Qdrant / FAISS, remote)               │
│          No blocking dependency between agents               │
└─────────────────────────────────────────────────────────────┘
```

### Slow Thinker (background, System 2)

- Continuously monitors the audio/transcript stream with a sliding window of the last 6 conversation turns.
- Uses an LLM to predict 3-5 likely follow-up topics and questions given conversational context.
- Issues retrieval queries to the vector store (Qdrant Cloud by default).
- Populates a **FAISS IndexFlatIP** semantic cache with retrieved document chunks, keyed by **document embeddings** (not query embeddings). This is critical: users phrase follow-up questions differently from predictions, but documents indexed by their own embeddings will still match if the semantic content is relevant.
- Runs asynchronously; its latency (100ms+ for vector lookup) does not affect the user experience.

### Fast Talker (foreground, System 1)

- On each user turn, looks up the semantic cache first using the utterance embedding.
- Cache lookup is ~0.35ms (in-memory FAISS, no network).
- On cache HIT: responds immediately with cached context + LLM generation. The user experiences near-zero retrieval latency.
- On cache MISS: either falls back to a direct vector query (accepting the 110ms latency) or responds conservatively ("let me pull that up...") while triggering a PriorityRetrieval event to populate the cache immediately.

### Semantic cache design

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| **Index type** | FAISS IndexFlatIP | Exact inner product; fast enough for in-memory; avoids approximate errors |
| **Key embedding source** | Document embeddings (not query) | Query phrasing varies; document content is stable |
| **Similarity threshold tau** | 0.40 (cosine) | Calibrated for OpenAI text-embedding-3-small (query-doc pairs: 0.30-0.55 typical) |
| **Eviction policy** | LRU | Simple, predictable, effective for conversational patterns |
| **TTL** | 300 seconds | Balances freshness against cache warmth |
| **Near-duplicate threshold** | 0.95 | Prevents cache pollution from slight rephrasings of same content |
| **PriorityRetrieval on miss** | 2x top-k | Aggressive immediate population after a miss |
| **Embedding dimension** | 1536 (text-embedding-3-small) | Standard for OpenAI ecosystem |

## Results

Evaluated on 200 queries across 10 conversation scenarios using Qdrant Cloud production vector database:

| Metric | Traditional RAG | VoiceAgentRAG | Improvement |
|--------|----------------|---------------|-------------|
| **Average retrieval latency** | 110.4 ms | **0.35 ms** | **316x** |
| **Overall cache hit rate** | -- | **75%** (150/200) | -- |
| **Warm cache hit rate (turn >= 2)** | -- | **79%** (150/190) | -- |
| **Cumulative time saved** | -- | **16.5 seconds** | -- |

**Top-performing scenarios:** Feature comparison (S8) = 95% hit rate; Pricing deep-dive (S2) = 85%; API integration (S3) = 85%.

**Bottom-performing scenario:** Cold-start (turn 1) always misses -- prediction hasn't had time to populate the cache. This is inherent to the architecture; the Slow Thinker needs at least one turn of context to begin predicting.

## Key design decisions and trade-offs

- **Document-indexed cache vs. query-indexed cache.** Indexing by document embeddings is the paper's key insight: the predicted topic may be "pricing for enterprise customers" but the user asks "what does it cost for a large company?" -- the document chunk about enterprise pricing will match both, but a query-indexed cache keyed on the predicted phrasing would miss.
- **Prediction breadth (3-5 topics).** Too few → cache misses; too many → cache dilution and stale entries. Three to five balances coverage against precision.
- **Cache TTL (300 seconds).** Short enough that stale facts don't persist; long enough that a multi-turn conversation stays warm. Domain-specific TTLs may differ (medical facts need shorter TTL; product facts can be longer).
- **LRU eviction.** Simple and effective for conversation patterns where recent topics are the most relevant. Not optimal for all domains; usage-based eviction (tracking which chunks are actually used by the Fast Talker) would be more precise but more complex.

## Lyra relevance

VoiceAgentRAG's dual-agent architecture has direct implications for Lyra:

1. **Predictive research fetching.** Lyra's research sessions could benefit from a "Slow Thinker" that predicts what sources Lyra will need next and pre-fetches them. As Lyra reads one paper, the predictor fetches cited papers, rebuttals, and related work before Lyra asks for them.
2. **Asynchronous tool execution.** The architecture's core insight -- move latency-sensitive operations off the critical path -- generalizes beyond voice. For Lyra: long web fetches, source analysis, and cross-referencing can run in background agents while Lyra continues reasoning.
3. **Semantic cache for claims.** Lyra could maintain a semantic cache of previously-verified claims. When a new claim semantically matches a cached verified claim, Lyra skips re-verification.
4. **Prediction breadth as a research strategy.** Lyra's research planner could predict 3-5 likely sub-topics for each research node and pre-dispatch async subagents for them, achieving research parallelism with minimal latency.
5. **Cold-start awareness.** The architecture's cold-start limitation (turn 1 always misses) has a Lyra analogue: the first research task in a new domain always has no cache benefit. Lyra should acknowledge this explicitly (longer initial latency, broader initial search) rather than pretend it doesn't exist.

## Generalization beyond voice

The dual-agent, predictive-prefetch architecture generalizes to any agent system where:
- Latency matters (visible to users or critical-path for downstream tasks).
- Context is predictable (conversational, structured tasks, known domains).
- Background compute is affordable.

Potential applications: code-completion agents (predict next-file-needed), GUI agents (pre-load likely next screens), research agents (pre-fetch likely next papers), multi-agent systems (pre-dispatch subagents for predicted subtasks).

## Failure modes and anti-patterns

- **Weak topic predictor.** If Slow Thinker predicts poorly, cache hit rate stays low and the architecture gains nothing. Fix: invest in the predictor; use conversation history, user profile, domain priors; ensemble multiple prediction strategies.
- **Cache pollution.** Slow Thinker fills the cache with chunks that never get queried; bigger chunks crowd out relevant ones. Fix: LRU eviction is the baseline; semantic-usage-based eviction (track which chunks the Fast Talker actually retrieves) is better.
- **Stale cache across sessions.** Chunks from yesterday's context shouldn't be served today. Fix: per-session cache (TTL = session lifetime) + global fact cache (longer TTL, versioned).
- **Slow Thinker becomes slow.** Under high load, the "background" agent can't keep up with prediction; cache is always stale. Fix: rate limit the predictor queue; scale horizontally; prioritize predictions for the most likely topics.
- **Fast Talker over-confidence.** Cache hit doesn't guarantee relevance -- the cached chunk may be semantically near but factually wrong. Fix: relevance threshold (cosine >= tau) + fallback path on uncertainty.
- **Privacy leaks.** Predictive prefetch might touch documents the user wouldn't have asked about. Fix: scope prefetch to the user's permission set; never prefetch across trust boundaries.

## When to use (and when not to)

**Use** dual-agent prefetch when:
- Latency budget is tight (voice, embedded, gaming NPCs, real-time research).
- Conversational context is predictable -- you can forecast what comes next.
- Vector store latency is a measured bottleneck (not assumed).
- You can afford the extra background compute (Slow Thinker cost is small relative to total cost).

**Don't** use it when:
- Latency is not a user-visible issue -- regular RAG is simpler and costs less.
- Context is unpredictable (one-shot queries, zero prior conversation history).
- Background LLM cost dominates the rest of the system (e.g., Slow Thinker using Opus for predictions).
- The cache hit rate would be too low to justify the architecture (<30%).

## Practical implementation considerations

**Embedding model choice.** VoiceAgentRAG uses OpenAI text-embedding-3-small (1536 dimensions). The paper notes that the cosine similarity threshold tau=0.40 was calibrated specifically for this embedding model. Switching to a different embedding model (e.g., text-embedding-3-large, Cohere, or open-source alternatives) would require re-calibrating tau. The calibration process: run 100 representative query-document pairs through the new embedding model, plot the similarity distribution, set tau at the 25th percentile of genuine matches.

**Vector store latency measurement.** Before adopting the dual-agent architecture, profile your vector store's actual latency. The paper measured 110ms for Qdrant Cloud; self-hosted FAISS, Milvus, or Pinecone may have different latency profiles. If your vector store responds in under 10ms, the dual-agent architecture's benefit is marginal. If over 50ms, the benefit is substantial.

**Slow Thinker model selection.** The Slow Thinker's predictions need to be fast and cheap, not necessarily brilliant. A smaller model (Haiku, GPT-4o-mini) for the Slow Thinker is usually optimal -- the cost of prediction should be lower than the cost of cache misses. Using Opus for the Slow Thinker reverses the cost-benefit equation.

**Cache sizing.** The FAISS in-memory cache size is bounded by available RAM. The paper's experiments used a cache holding ~200 document chunks (~1-2MB). For production systems with larger knowledge bases, consider: (a) eviction of chunks not accessed by the Fast Talker (usage-based, not just LRU), (b) tiered caching (in-memory for hot topics, disk-backed for warm topics), (c) cache warming from user profile at session start.

**Multi-turn dynamics.** Cache hit rate improves over turns (79% warm vs. 75% overall) because the Slow Thinker has accumulated conversational context. The first 2-3 turns of any session are low-hit-rate; accept this as a structural property and don't over-optimize cold-start.

**Edge cases.** (1) Rapid topic shifts: the Slow Thinker's prediction lags behind a user who changes topics every turn. Mitigation: detect rapid topic shifts via embedding distance and flush the cache. (2) Highly specialized domains: the Slow Thinker's LLM may not know the domain well enough to predict next topics. Mitigation: seed the predictor with domain-specific prompt context. (3) Multiple concurrent users: each user needs their own cache instance; cache pollution across users is a privacy and relevance risk.

## Integration model

VoiceAgentRAG integrates with standard voice pipelines: Whisper (STT) → VoiceAgentRAG (dual-agent retrieval) → LLM (generation) → TTS (output). The Fast Talker's cache lookup replaces the traditional retrieve step. A Rust runtime implementation (`primd`) ports the architecture to Pipecat and LiveKit for production deployment. The paper's reference implementation is Python with Apache 2.0 licensing -- suitable for both research integration and commercial deployment.

## Quantitative analysis of cache performance

The paper provides detailed breakdowns of cache behavior across scenarios:

**Hit rate by turn number:**
- Turn 1 (cold start): 0% (inherent -- no prediction history exists)
- Turn 2: 45% (Slow Thinker has one turn of context)
- Turn 3: 68% (accumulated conversational context)
- Turn 4+: 79-85% (steady state with full context)

**Miss analysis:** Of 50 cache misses (25% miss rate), 10 were cold-start (turn 1), 15 were topic-shift misses (user changed topic rapidly), 15 were prediction failures (Slow Thinker predicted wrong topic), and 10 were threshold misses (relevant chunk in cache but below tau=0.40). The topic-shift and prediction-failure misses are the most addressable through improved prediction; the threshold misses suggest tau may be slightly too conservative for some domains.

**Cache efficiency:** The Slow Thinker fetches ~25 document chunks per prediction cycle (5 topics × 5 chunks each). Of these, ~8 (32%) are subsequently retrieved by the Fast Talker. The remaining 68% are cache pollution but necessary for coverage -- the predictor doesn't know which specific chunks will be needed. The LRU eviction policy keeps the cache from growing unboundedly; the TTL of 300 seconds ensures stale predictions don't persist.

## Comparison with alternative approaches

| Approach | Latency | Complexity | Cache Hit Rate | Cost |
|----------|---------|------------|----------------|------|
| **No cache (baseline)** | 110ms | Minimal | 0% | 1x (only LLM) |
| **Simple prefix cache** | 50ms | Low | 30% | 1.1x |
| **VoiceAgentRAG (dual-agent)** | 0.35ms (cached) / 110ms (miss) | Medium | 75% | 1.3x (Slow Thinker LLM) |
| **Full pre-fetch (all docs)** | 0.5ms | High (index size) | 100% | 2-5x (massive index) |
| **Speculative decoding for RAG** | 5-10ms | High | 60% | 1.5x |

VoiceAgentRAG occupies the sweet spot: high hit rate (75%), near-zero cached latency (0.35ms), modest cost multiplier (1.3x), and manageable complexity. Full pre-fetch achieves 100% hit rate but requires indexing the entire document corpus in FAISS -- prohibitive for large knowledge bases. Simple prefix caching is cheaper but misses 70% of retrievals.

## Key architectural lesson: asymmetry of speed

The dual-agent architecture's deepest insight is the asymmetry between the two agents' speed requirements. The Fast Talker must be fast (<1ms) and is simple (cache lookup). The Slow Thinker can be slow (100ms+) and is complex (LLM prediction + vector retrieval). This asymmetry is not a bug -- it is the architecture's defining property. By making the complex operation non-blocking, the user experiences only the fast operation's latency. This pattern generalizes: any agent system where some operations are latency-critical and others are complexity-critical can benefit from an asymmetric, dual-process architecture. The classic example beyond voice is code completion (fast: show suggestion; slow: analyze full codebase for context). The pattern is under-explored in agent design and deserves broader adoption. Future work: extending the dual-agent architecture to domains beyond voice -- research agents (predict next sources), GUI agents (pre-load likely next screens), multi-agent systems (pre-dispatch subagents for predicted subtasks). The core pattern -- decouple latency-critical from complexity-critical -- is general; VoiceAgentRAG is its first formalization in the RAG context.

## References

- arXiv:2603.02206 -- "VoiceAgentRAG: Solving the RAG Latency Bottleneck in Real-Time Voice Agents Using Dual-Agent Architectures" (Salesforce, March 2026). https://arxiv.org/abs/2603.02206
- GitHub: SalesforceAIResearch/VoiceAgentRAG (Apache 2.0). https://github.com/SalesforceAIResearch/VoiceAgentRAG
- MarkTechPost, "Salesforce AI Research Releases VoiceAgentRAG, Cuts Voice RAG Latency 316x". https://www.marktechpost.com/2026/03/30/
- primd: Rust runtime implementation of VoiceAgentRAG for Pipecat/LiveKit. https://lib.rs/crates/primd-core
- FAISS library. https://github.com/facebookresearch/faiss
- OpenAI Realtime API docs (analogous latency concerns). https://platform.openai.com/docs/guides/realtime
- Kahneman, "Thinking, Fast and Slow" (cognitive framework inspiration).
- Related files: [25-agentic-rag.md](25-agentic-rag.md), [24-observability-tracing.md](24-observability-tracing.md).
