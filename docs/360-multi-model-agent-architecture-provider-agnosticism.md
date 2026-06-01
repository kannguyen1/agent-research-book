# 360 — Multi-Model Agent Architecture: Provider Agnosticism by Design

**One-line definition.** Multi-model agent architecture is the discipline of designing agent platforms that are structurally independent of any single LLM provider — where the kernel has zero network dependencies, every provider is behind a unified abstraction, and switching models is a configuration change, not a rewrite — because a platform locked to one provider is a platform whose fate is controlled by that provider's pricing, outages, and model deprecations.

**Why this chapter exists.** Lyra's kernel (`lyra-core`) has zero network dependencies. All 16+ LLM providers live in `lyra-cli` behind a unified abstraction: the AliasRegistry resolves model names, the LifecycleBus fans out events, and the Intelligent Router (5-layer) routes each task to the optimal provider. This is the architecture that lets a Principal tell the CTO: "We can switch LLM providers in an afternoon, not a quarter."

---

## 1. The Vendor Lock-In Problem

### 1.1 The Cost of Provider Coupling

```
THREE WAYS PROVIDER LOCK-IN MANIFESTS:

1. API LOCK-IN
   ├── Code is littered with provider-specific SDK calls.
   ├── anthropic.messages.create(...), openai.chat.completions.create(...)
   ├── Switching providers requires rewriting every agent.
   └── Cost: 4-8 engineering weeks per provider switch.

2. PROMPT LOCK-IN
   ├── Prompts tuned for one model's quirks. "Claude prefers XML tags."
   │   "GPT prefers Markdown headings." "Gemini needs explicit step-by-step."
   ├── Prompts that work beautifully on Model A produce garbage on Model B.
   └── Cost: Re-tuning 200+ prompts. 2-4 weeks of evaluation cycles.

3. BEHAVIORAL LOCK-IN
   ├── Agent architecture assumes specific model behaviors.
   ├── "Opus always returns valid JSON." → No output validation built.
   ├── "Sonnet never exceeds 4096 output tokens." → No truncation handling.
   ├── Then Model C returns invalid JSON, or outputs 8K tokens, or both.
   └── Cost: Architecture changes. Regression testing. Production incidents.

THE PROVIDER-AGNOSTIC THESIS:
  The agent kernel must not know which provider it's talking to.
  The kernel works with structured capabilities, not provider APIs.
  All provider-specific logic lives in a swappable adapter layer.
  Switching providers is a configuration change, not a code change.
```

### 1.2 The Kernel Isolation Principle

```
LYRA'S KERNEL ISOLATION:

┌─────────────────────────────────────────────────────────────┐
│                   lyra-cli (Network Layer)                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────┐   │
│  │Anthropic │ │ OpenAI   │ │ Google   │ │ DeepSeek ... │   │
│  │ Adapter  │ │ Adapter  │ │ Adapter  │ │ Adapter (16) │   │
│  └────┬─────┘ └────┬─────┘ └────┬─────┘ └──────┬───────┘   │
│       │            │            │               │            │
│       └────────────┴────────────┴───────────────┘            │
│                          │                                    │
│                   ┌──────▼──────┐                            │
│                   │AliasRegistry│                            │
│                   │sonnet→us.   │                            │
│                   │opus→us.     │                            │
│                   │haiku→us.    │                            │
│                   └──────┬──────┘                            │
└──────────────────────────┼───────────────────────────────────┘
                           │  Capability Interface
                           │  (not provider API)
┌──────────────────────────┼───────────────────────────────────┐
│                   lyra-core (Zero Network)                    │
│                          │                                    │
│  ┌──────────┐ ┌──────────┴──────┐ ┌──────────────────┐      │
│  │AgentLoop │ │PermissionBridge │ │IntelligentRouter │      │
│  └──────────┘ └─────────────────┘ └──────────────────┘      │
│                                                               │
│  Kernel operates on:                                          │
│  ├── Capability: "generate_text", "generate_structured"       │
│  ├── ModelTier: "reasoning", "balanced", "fast"              │
│  └── ProviderID: "anthropic", "openai", "google", ...        │
│                                                               │
│  Kernel never:                                                │
│  ├── Makes HTTP calls (that's lyra-cli)                      │
│  ├── References provider SDKs (that's the adapter)           │
│  ├── Hardcodes model names (that's AliasRegistry)            │
│  └── Assumes model-specific behavior (that's the adapter)    │
└──────────────────────────────────────────────────────────────┘
```

---

## 2. The Provider Abstraction Layer

### 2.1 The AliasRegistry

```python
class AliasRegistry:
    """Resolve tier aliases to provider-specific model IDs.
    
    Lyra implementation: lyra_core/alias_registry.py
    
    TIER ALIASES (what the kernel uses):
      "opus"    → Highest reasoning capability
      "sonnet"  → Best balance of capability and cost
      "haiku"   → Fastest, cheapest
    
    PROVIDER-SPECIFIC RESOLUTION (configured, not hardcoded):
      opus   → anthropic:claude-opus-4-7
      sonnet → anthropic:claude-sonnet-4-6
      haiku  → anthropic:claude-haiku-4-5
      
      OR (after configuration change):
      opus   → openai:gpt-4o
      sonnet → openai:gpt-4o-mini
      haiku  → google:gemini-2.5-flash
    
    The kernel never knows which provider is actually serving the request.
    """
    
    def __init__(self, config: dict):
        self.aliases = config.get("aliases", {})
        self.default_provider = config.get("default_provider", "anthropic")
    
    def resolve(self, tier: str, provider: str = None) -> str:
        """Resolve a tier alias to a concrete model ID."""
        provider = provider or self.default_provider
        
        if tier not in self.aliases.get(provider, {}):
            raise UnresolvedAliasError(
                f"No {tier} alias configured for provider {provider}"
            )
        
        return self.aliases[provider][tier]
    
    def switch_provider(self, tier: str, to_provider: str) -> None:
        """Switch which provider serves a tier. One-line operation."""
        # This is the operation that takes 4-8 weeks in a coupled architecture.
        # In Lyra, it's a one-line config change + A/B test validation.
        self.default_provider = to_provider
```

### 2.2 The Provider Adapter Pattern

```python
from abc import ABC, abstractmethod

class LLMProviderAdapter(ABC):
    """Unified interface that every provider must implement.
    
    Lyra implementation: lyra-cli adapters for 16+ providers.
    
    KEY DESIGN DECISION: Capability-based, not API-based.
    The adapter doesn't expose provider-specific APIs.
    It exposes CAPABILITIES that the kernel requests.
    """
    
    @abstractmethod
    def generate(self, request: GenerationRequest) -> GenerationResponse:
        """Generate text. Provider-agnostic request format."""
        ...
    
    @abstractmethod
    def generate_structured(self, request: StructuredRequest) -> StructuredResponse:
        """Generate structured output (JSON mode, tool calls)."""
        ...
    
    @abstractmethod
    def stream(self, request: GenerationRequest) -> Iterator[Token]:
        """Stream tokens. Provider-agnostic streaming interface."""
        ...
    
    @abstractmethod
    def capabilities(self) -> ProviderCapabilities:
        """What can this provider do? Max tokens? Vision? Tools? JSON mode?"""
        ...
    
    @abstractmethod
    def health(self) -> ProviderHealth:
        """Is this provider healthy? Latency? Error rate? Rate limit status?"""
        ...


class AnthropicAdapter(LLMProviderAdapter):
    """Translates capability requests into Anthropic API calls."""
    
    def generate(self, request: GenerationRequest) -> GenerationResponse:
        # Translate provider-agnostic → Anthropic-specific
        anthropic_request = {
            "model": self.resolve_model(request.model_tier),
            "system": request.system_prompt,
            "messages": self._format_messages(request.messages),
            "max_tokens": request.max_tokens,
            "temperature": request.temperature,
            # Anthropic-specific optimizations
            "thinking": request.extended_thinking,
        }
        
        raw = self.client.messages.create(**anthropic_request)
        
        # Translate Anthropic-specific → provider-agnostic
        return GenerationResponse(
            text=raw.content[0].text,
            usage=Usage(
                input_tokens=raw.usage.input_tokens,
                output_tokens=raw.usage.output_tokens,
            ),
            model=raw.model,
            stop_reason=raw.stop_reason,
        )
```

---

## 3. The 5-Layer Intelligent Router

### 3.1 Why Route?

```
ROUTING IS NOT JUST ABOUT COST:

1. AVAILABILITY: Provider A is down. Route to Provider B automatically.
2. CAPABILITY: This task needs vision. Route to a vision-capable model.
3. LATENCY: This is a sync UI task. Route to the fastest model available.
4. COST: This is a batch job. Route to the cheapest model that can handle it.
5. QUALITY: This is a safety-critical task. Route to the most reliable model.
6. JURISDICTION: This data must stay in EU. Route to EU-hosted models only.

The router makes these decisions per-task, in real-time, without human intervention.
```

### 3.2 The 5-Layer Architecture

```python
class IntelligentRouter:
    """5-layer routing cascade. Each layer narrows the candidate set.
    
    Lyra implementation: lyra-router (5 layers)
    """
    
    def route(self, task: Task) -> RouteDecision:
        """Route a task through all 5 layers."""
        
        # LAYER 1: TASK CLASSIFICATION
        # What kind of task is this?
        category = self.classifier.classify(task)
        # → "code_generation", "data_analysis", "summarization", "safety_check"
        
        # LAYER 2: COMPLEXITY ESTIMATION
        # How hard is this task?
        complexity = self.estimator.estimate(task, category)
        # → 1 (trivial) to 10 (requires maximum reasoning)
        
        # LAYER 3: CAPABILITY MATCHING
        # Which models CAN handle this task?
        required = self._required_capabilities(category, complexity)
        candidates = self._models_with_capabilities(required)
        # → Filter: must support required capabilities + be healthy
        
        # LAYER 4: COST OPTIMIZATION
        # Of the capable models, which is cheapest?
        ranked = self._rank_by_cost(candidates, task.estimated_tokens)
        # → Cascade: try cheapest first, escalate on failure
        
        # LAYER 5: PERFORMANCE HISTORY
        # How have these models performed on similar tasks?
        reranked = self._rerank_by_history(ranked, task.embedding)
        # → Boost models with strong history on similar task embeddings
        
        return RouteDecision(
            primary=reranked[0],
            fallbacks=reranked[1:3],  # Keep 2 fallbacks
            reasoning={
                "category": category,
                "complexity": complexity,
                "candidates_considered": len(candidates),
                "cost_optimal": reranked[0] == ranked[0],
            }
        )
```

---

## 4. Multi-Provider Resilience

### 4.1 Circuit Breakers and Fallback Chains

```python
class ProviderCircuitBreaker:
    """Circuit breaker pattern for LLM providers.
    
    States: CLOSED (normal) → OPEN (failing) → HALF_OPEN (testing)
    
    When a provider enters OPEN state:
    - All requests are automatically routed to fallbacks
    - The provider is health-checked every 30 seconds
    - After 3 consecutive successful health checks → HALF_OPEN
    - After 10 successful requests in HALF_OPEN → CLOSED
    
    Lyra implementation: lyra_resilience/circuit_breaker.py
    """
    
    def __init__(self):
        self.providers = {}  # provider_id → CircuitState
    
    def execute(self, provider: str, request: Request) -> Response:
        """Execute a request with circuit breaker protection."""
        state = self.providers.get(provider, CircuitState.CLOSED)
        
        if state == CircuitState.OPEN:
            # Fast-fail: don't even try the provider
            raise ProviderUnavailableError(
                f"Circuit breaker OPEN for {provider}. "
                f"Failure rate: {state.failure_rate:.1%}"
            )
        
        try:
            response = self._call_provider(provider, request)
            
            if state == CircuitState.HALF_OPEN:
                state.consecutive_successes += 1
                if state.consecutive_successes >= 10:
                    self._transition(provider, CircuitState.CLOSED)
            
            return response
            
        except Exception as e:
            state.consecutive_failures += 1
            
            if state.consecutive_failures >= self.THRESHOLD:
                self._transition(provider, CircuitState.OPEN)
                self._alert(f"Circuit breaker OPEN for {provider}: {e}")
            
            raise
    
    THRESHOLD = 5  # Consecutive failures to open circuit
    HEALTH_CHECK_INTERVAL = 30  # seconds
    HALF_OPEN_SUCCESS_THRESHOLD = 3  # health checks to go half-open
```

### 4.2 The Resilience Matrix

```yaml
# Provider Resilience Configuration
resilience:
  circuit_breakers:
    failure_threshold: 5       # Consecutive failures → OPEN
    success_threshold: 10      # Consecutive successes → CLOSED
    timeout_seconds: 30        # Per-request timeout
    health_check_interval: 30  # Seconds between health checks
    
  fallback_chains:
    opus_tier:
      primary: "anthropic:claude-opus-4-7"
      fallback_1: "openai:gpt-4o"
      fallback_2: "google:gemini-2.5-pro"
      strategy: "cascade"  # Try primary, then fallback_1, then fallback_2
    
    sonnet_tier:
      primary: "anthropic:claude-sonnet-4-6"
      fallback_1: "openai:gpt-4o-mini"
      fallback_2: "deepseek:v4-pro"
      strategy: "cascade"
    
    haiku_tier:
      primary: "anthropic:claude-haiku-4-5"
      fallback_1: "google:gemini-2.5-flash"
      fallback_2: "deepseek:flash"
      strategy: "cascade"
      # For haiku tier, also allow cost-based routing
      cost_optimization: true  # Pick cheapest healthy provider
    
  regional_routing:
    eu_data:
      constraint: "Must route to EU-hosted models"
      allowed_providers: ["anthropic-eu", "google-eu"]
    us_data:
      constraint: "Prefer US-hosted models"
      allowed_providers: ["anthropic-us", "openai-us", "google-us"]
```

---

## 5. Model Evaluation for the Multi-Model Platform

```python
class ModelEvaluator:
    """Continuous evaluation of all providers on the platform's actual tasks.
    
    THE INSIGHT: Don't trust benchmark numbers from provider websites.
    Evaluate each model on YOUR tasks, YOUR prompts, YOUR data.
    Rankings change monthly. Re-evaluate continuously.
    """
    
    def __init__(self):
        self.eval_suite = self._load_internal_benchmarks()  # 50-100 real tasks
        self.history = {}  # provider → historical performance
    
    def evaluate(self, provider: str, model: str) -> ModelScorecard:
        """Run full evaluation suite against a model."""
        results = []
        
        for task in self.eval_suite:
            response = self._run_task(provider, model, task)
            
            results.append({
                "task_id": task.id,
                "success": self._judge_success(response, task.expected_output),
                "latency_ms": response.latency_ms,
                "cost_usd": response.cost_usd,
                "output_tokens": response.usage.output_tokens,
            })
        
        success_rate = sum(r["success"] for r in results) / len(results)
        
        # Update history
        self.history[f"{provider}:{model}"] = {
            "date": datetime.now().isoformat(),
            "success_rate": success_rate,
            "avg_latency_ms": sum(r["latency_ms"] for r in results) / len(results),
            "avg_cost_usd": sum(r["cost_usd"] for r in results) / len(results),
        }
        
        return ModelScorecard(
            provider=provider,
            model=model,
            success_rate=success_rate,
            latency_p50=self._percentile(results, "latency_ms", 50),
            latency_p95=self._percentile(results, "latency_ms", 95),
            cost_per_task=sum(r["cost_usd"] for r in results) / len(results),
            eval_date=datetime.now().isoformat(),
        )
    
    def quarterly_rankings(self) -> list[ModelScorecard]:
        """Public leaderboard. Drives routing decisions and budget allocation."""
        rankings = []
        for provider_model in self.history:
            provider, model = provider_model.split(":", 1)
            rankings.append(self.evaluate(provider, model))
        
        return sorted(rankings, key=lambda s: s.success_rate, reverse=True)
```

---

## 6. Systems to Build

1. **Provider Abstraction Gateway** — A unified API gateway that sits between the agent kernel and all LLM providers. Implements the capability interface. Handles authentication, rate limiting, and request/response translation. Adding a new provider means writing one adapter class.

2. **Intelligent Router Service** — The 5-layer routing engine as a standalone service. Task classification → Complexity estimation → Capability matching → Cost optimization → Performance-based re-ranking. Outputs a RouteDecision with primary and fallback providers.

3. **Provider Health Dashboard** — Real-time health monitoring for all providers: latency, error rate, circuit breaker state, rate limit status. Historical performance trends. Cost trends. Alerts when a provider degrades.

4. **Continuous Model Evaluation Pipeline** — Automated evaluation of all provider/models against the internal benchmark suite. Runs weekly (or on provider model update). Publishes rankings that directly inform routing weights.

---

## References

- Lyra SOUL.md — Operating Principle 6 (Provider Agnostic), SOUL Operating Principle 7 (Package Isolation)
- Lyra ARCHITECTURE.md — Providers: 16+ LLM Providers, Intelligent Router (5-Layer), AliasRegistry
- [FrugalGPT (Stanford, 2023)](https://arxiv.org/abs/2305.05176) — Cascade routing, 98% cost reduction
- [RouteLLM (Berkeley, 2024)](https://arxiv.org/abs/2406.18665) — Human preference-trained routing
- Chapter 329: Agent Economics & Cost Engineering — model routing cost savings
- Chapter 334: Distributed & Multi-Cloud Agent Architectures — circuit breakers, fallback
- Chapter 351: Agent Build-vs-Buy & Vendor Strategy — LLM provider evaluations
