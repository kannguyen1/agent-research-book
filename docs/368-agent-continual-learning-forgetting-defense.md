# 368 — Agent Continual Learning & Forgetting Defense: MoLEM, EWC & Pattern Evolution

**One-line definition.** Agent continual learning is the discipline of designing agents that learn across thousands of tasks without catastrophic forgetting — using Mixture of Learnable Experts with Memory (MoLEM) to freeze base knowledge while routing new learning to specialized expert modules, Elastic Weight Consolidation (EWC) to protect critical parameters with Fisher-information-based quadratic penalties, experience replay to interleave old and new tasks, and an ECC v2 pipeline that detects recurring patterns in agent traces and evolves them into permanent skills — because an agent that forgets your security policy every time it learns a new deployment pattern is an agent you can never trust to operate autonomously.

**Why this chapter exists.** Lyra's continual learning subsystem (lyra-continual with 6 source files) implements a complete "learn-forget-evolve" pipeline: MoLEM with a frozen base + dynamic MoE router for domain-specialized experts, EWC with Fisher information matrix tracking, progressive networks for lateral transfer, experience replay with balanced task sampling, SkillPack compression (GraftLLM-style quantization), InstinctEngine for trace-to-skill evolution, and MetaClaw for cross-run insight correlation. This is not a research proposal — it's the architecture that makes lifelong agent learning survivable.

---

## 1. The Catastrophic Forgetting Problem

### 1.1 Why Agents Forget

```
THE FORGETTING PROBLEM (real example from agent operations):

  Week 1: Agent learns "Acme Corp security policy: all API keys must be
          rotated every 90 days. Audit log retention: 7 years."
  Week 2: Agent learns "New deployment pattern: blue-green with canary
          at 5% for 10 minutes before full promotion."
  Week 3: Agent learns "Database migration pattern: gh-ost with
          --max-load=Threads_running=50 for Galera compatibility."
  Week 4: Security audit. Agent is asked about key rotation policy.
  
  WITHOUT continual learning:
  ├── Agent's latest learning (DB migration) has overwritten earlier learning.
  ├── Agent: "Key rotation? Let me check... I don't have a clear policy."
  ├── Security team: "The agent doesn't know our critical security policy."
  ├── Trust destroyed. Agent removed from security-sensitive workflows.
  └── Root cause: New learning catastrophically interfered with old knowledge.

  WITH continual learning (MoLEM):
  ├── Week 1 learned → stored in expert module E_security.
  ├── Week 2 learned → stored in expert module E_deployment.
  ├── Week 3 learned → stored in expert module E_database.
  ├── Week 4: Query matches E_security. Router activates E_security ONLY.
  ├── Agent: "API keys must be rotated every 90 days. Audit logs: 7 years."
  └── Security team: "The agent remembers." Trust preserved.

THE CATASTROPHIC FORGETTING THESIS:
  The agent's knowledge is not a monolith. It's a collection of specialized
  expert modules. New learning must not overwrite old learning. The router
  must activate only the relevant experts for each task. And the base
  knowledge — the fundamental capabilities — must be frozen, never updated
  by individual task learning.
```

### 1.2 The MoLEM Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│              LYRA MoLEM — MIXTURE OF LEARNABLE EXPERTS WITH MEMORY      │
│                                                                       │
│  FROZEN BASE MODEL (never updated by task learning)                   │
│  ├── Core reasoning capability (System I/II/III)                      │
│  ├── Fundamental tool use (read, write, search, execute)              │
│  ├── Safety constraints (Parallax COS, AgentShield)                   │
│  ├── Never modified. Stability guarantee for critical capabilities.   │
│  └── "You can't learn your way out of knowing how to read a file."    │
│                                                                       │
│  DYNAMIC MoE ROUTER                                                  │
│  ├── Routes each query to the most relevant expert(s)                 │
│  ├── Router weights updated via keyword-domain matching               │
│  ├── Normalized: Σ router_weight(domain_i) = 1.0                     │
│  └── "This deployment question → 85% E_deployment, 15% E_security"    │
│                                                                       │
│  EXPERT MODULES (sparse, domain-specialized)                          │
│  ├── E_security: Key rotation, audit policies, threat patterns        │
│  ├── E_deployment: Blue-green, canary, rolling, rollback              │
│  ├── E_database: Migration patterns, query optimization, sharding     │
│  ├── E_compliance: SOC 2, PCI DSS, GDPR, HIPAA                       │
│  ├── E_team_a: Team-specific conventions, codeowners, style guides    │
│  ├── ... N experts, each specializing in one domain                   │
│  ├── Sparsely activated: Only top-K experts per query (K=2-3)         │
│  └── Independently updated: Learning E_deployment doesn't touch       │
│      E_security. Catastrophic forgetting prevented.                   │
│                                                                       │
│  EXPERT PRUNING (maintain expert quality)                             │
│  ├── Base experts (first 4) are preserved — never pruned              │
│  ├── Domain experts pruned if: unused for 180 days AND low confidence │
│  ├── Pruning preserves knowledge graph references                    │
│  └── "If nobody has asked about the 2024 vendor API in 6 months..."   │
│                                                                       │
│  FORGETTING MONITORING                                               │
│  ├── Backward transfer: Does new learning hurt old task performance?  │
│  ├── Forward transfer: Does old learning help new task performance?   │
│  ├── Retention score: % of old tasks still performed correctly        │
│  └── Alert if retention drops below 90%                               │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. The MoLEM Engine

### 2.1 Router with Domain Specialization

```python
class MoLEMEngine:
    """Mixture of Learnable Experts with Memory.
    
    Lyra implementation: lyra-continual/molem_engine.py
    
    ARCHITECTURE:
      Frozen base → shared across all tasks (never updated by learning).
      MoE router → activates top-K experts per query.
      Expert modules → independently updated, domain-specialized.
    """
    
    def __init__(self):
        self.base_model = FrozenBase()       # Never modified
        self.router = MoERouter(top_k=3)     # Top-3 experts per query
        self.experts: dict[str, Expert] = {} # Domain-specialized
        self.base_experts = 4                # First N experts are preserved
        self.forgetting_monitor = ForgettingMonitor()
    
    def route(self, query: str, context: dict) -> list[tuple[Expert, float]]:
        """Route query to most relevant experts with weights."""
        
        # 1. Extract domain keywords from query
        domains = self._extract_domains(query)
        # "Deploy the new auth service to staging with canary" →
        #   domains: [deployment:0.7, security:0.3]
        
        # 2. Compute router weights for each domain
        activations = {}
        for domain, relevance in domains.items():
            if domain in self.experts:
                # Base weight from domain relevance + adjustment from router
                weight = relevance * self.router.get_weight(domain, query)
                activations[domain] = weight
        
        # 3. Normalize
        total = sum(activations.values())
        if total > 0:
            activations = {k: v/total for k, v in activations.items()}
        
        # 4. Select top-K + always include relevant base experts
        ranked = sorted(activations.items(), key=lambda x: x[1], reverse=True)
        top_k = ranked[:self.router.top_k]
        
        return [(self.experts[domain], weight) for domain, weight in top_k]
    
    def learn(self, task: Task, feedback: TaskFeedback):
        """Learn from a task. Update only the relevant experts. Never touch base."""
        
        # 1. Route to determine which experts are relevant
        expert_weights = self.route(task.description, task.context)
        
        # 2. Update ONLY the activated experts
        # The frozen base is never touched
        for expert, weight in expert_weights:
            if expert.id < self.base_experts:
                continue  # Skip base experts — never modified
            
            # Gradient of loss w.r.t expert parameters, scaled by weight
            expert.update(task, feedback, learning_rate=weight * self.lr)
            
            # Track expert specialization
            expert.domain_specialization[task.domain] = (
                expert.domain_specialization.get(task.domain, 0) + weight
            )
        
        # 3. Update router weights based on outcome
        self.router.update_weights(task, feedback, expert_weights)
        
        # 4. Check for forgetting
        self.forgetting_monitor.check(task, feedback)
```

### 2.2 Elastic Weight Consolidation (EWC)

```python
class ElasticWeightConsolidation:
    """Protect critical parameters from catastrophic forgetting.
    
    Based on: Kirkpatrick et al. (2017) "Overcoming catastrophic
    forgetting in neural networks" — PNAS.
    
    THE INSIGHT:
      Not all parameters are equally important. Parameters that were
      critical for previously learned tasks should be "sticky" — hard
      to change. EWC adds a quadratic penalty that grows with the
      parameter's importance (Fisher information) for previous tasks.
      
      Loss = Loss_new_task + λ/2 × Σ F_i × (θ_i - θ*_i)²
      
      Where:
        F_i = Fisher information for parameter i (how important it was)
        θ*_i = optimal value from previous task
        λ = how much we care about not forgetting
    """
    
    def __init__(self, lambda_: float = 0.4):
        self.lambda_ = lambda_
        self.fisher_diagonals: dict[str, float] = {}  # Per-parameter importance
        self.optimal_params: dict[str, float] = {}     # Previous optimal values
    
    def compute_fisher(self, expert: Expert, task_data: list[dict]):
        """Compute Fisher information diagonal for each parameter.
        
        Fisher information measures how much the loss changes when a
        parameter changes. High Fisher = parameter was critical for
        this task = protect it from future changes.
        """
        
        fisher = {}
        for param_name, param_value in expert.parameters.items():
            # Approximate Fisher diagonal via squared gradient
            # F_i ≈ E[(∂log p(y|x,θ) / ∂θ_i)²]
            grad_squared_sum = 0.0
            for sample in task_data:
                grad = expert.compute_gradient(param_name, sample)
                grad_squared_sum += grad ** 2
            
            fisher[param_name] = grad_squared_sum / len(task_data)
        
        return fisher
    
    def ewc_loss(self, expert: Expert, task_data: list[dict]) -> float:
        """Compute EWC penalty: how much are we deviating from old optima?"""
        
        penalty = 0.0
        for param_name, current_value in expert.parameters.items():
            fisher_i = self.fisher_diagonals.get(param_name, 0.0)
            optimal_i = self.optimal_params.get(param_name, current_value)
            
            # Quadratic penalty: λ/2 × F_i × (θ_i - θ*_i)²
            penalty += 0.5 * self.lambda_ * fisher_i * (current_value - optimal_i) ** 2
        
        return penalty
    
    def consolidate(self, expert: Expert, task_data: list[dict]):
        """After learning a task, store Fisher info + optimal params."""
        
        self.fisher_diagonals = self.compute_fisher(expert, task_data)
        self.optimal_params = copy.deepcopy(expert.parameters)
```

### 2.3 Experience Replay

```python
class ExperienceReplay:
    """Interleave old task samples with new learning to prevent forgetting.
    
    THE INSIGHT:
      Humans don't forget old skills when learning new ones because
      they periodically practice old skills. Experience replay does
      the same for agents: during new-task learning, mix in samples
      from old tasks at a configurable ratio.
    """
    
    def __init__(self, capacity: int = 10000, replay_ratio: float = 0.2):
        self.buffer: deque[Experience] = deque(maxlen=capacity)
        self.replay_ratio = replay_ratio  # 20% old samples in each batch
        self.task_sample_counts: dict[str, int] = defaultdict(int)
    
    def store(self, experience: Experience):
        """Store an experience in the replay buffer."""
        self.buffer.append(experience)
        self.task_sample_counts[experience.task_id] += 1
    
    def sample_batch(self, current_task_id: str, batch_size: int = 32) -> list:
        """Sample a batch with balanced representation across tasks."""
        
        new_samples_count = int(batch_size * (1 - self.replay_ratio))
        replay_count = batch_size - new_samples_count
        
        # New task samples
        new_samples = [e for e in self.buffer if e.task_id == current_task_id]
        new_samples = random.sample(new_samples, min(new_samples_count, len(new_samples)))
        
        # Old task samples (balanced across tasks)
        old_task_ids = [tid for tid in self.task_sample_counts
                        if tid != current_task_id]
        replay_samples = []
        for _ in range(replay_count):
            if old_task_ids:
                task_id = random.choice(old_task_ids)
                task_samples = [e for e in self.buffer if e.task_id == task_id]
                if task_samples:
                    replay_samples.append(random.choice(task_samples))
        
        return new_samples + replay_samples
```

---

## 3. The ECC v2 Evolution Pipeline

### 3.1 Pattern Detection → Skill Evolution

```python
class InstinctEngine:
    """ECC v2: Evolutionary Competence Consolidation.
    
    Lyra implementation: lyra-continual/instinct_engine.py
    
    THREE-PHASE PIPELINE:
      PHASE 1 — INGEST: Collect agent traces from session runs.
        Extract: actions taken, outcomes, errors, workarounds, context.
      
      PHASE 2 — DETECT: Identify recurring patterns across traces.
        Pattern types: success, failure, workaround, optimization, bug.
        Detection: frequency threshold + confidence threshold.
      
      PHASE 3 — EVOLVE: Convert strong patterns into permanent skills.
        Strong = detected in 10+ sessions, 90%+ success rate.
        Evolved skills graduate to the SkillRegistry as System I instincts.
    """
    
    PATTERN_TYPES = {
        "success": "A pattern of actions that reliably succeeds.",
        "failure": "A pattern that consistently fails. Anti-skill.",
        "workaround": "A creative workaround for a known limitation.",
        "optimization": "A faster/better way to accomplish a known task.",
        "bug": "A pattern that causes unintended behavior. Fix signal.",
    }
    
    def ingest_traces(self, session_id: str, traces: list[AgentTrace]):
        """Phase 1: Ingest agent traces from a session run."""
        
        for trace in traces:
            # Extract the pattern signature: what action sequence was taken?
            signature = self._extract_signature(trace)
            
            # Store in pattern index for later detection
            self.pattern_index[signature].append({
                "session": session_id,
                "trace": trace,
                "outcome": trace.outcome,
                "context": trace.context,
                "timestamp": trace.timestamp,
            })
    
    def detect_patterns(self) -> list[DetectedPattern]:
        """Phase 2: Detect recurring patterns in accumulated traces.
        
        Detection criteria:
          - Frequency: Appears in ≥ 5 sessions
          - Confidence: Success rate ≥ 80% (or failure rate ≥ 80% for anti-patterns)
        """
        
        patterns = []
        
        for signature, occurrences in self.pattern_index.items():
            if len(occurrences) < self.FREQUENCY_THRESHOLD:
                continue
            
            # Compute success rate
            successes = sum(1 for o in occurrences if o["outcome"] == "success")
            success_rate = successes / len(occurrences)
            
            if success_rate >= self.CONFIDENCE_THRESHOLD:
                patterns.append(DetectedPattern(
                    signature=signature,
                    pattern_type="success",
                    confidence=success_rate,
                    occurrence_count=len(occurrences),
                    representative_trace=occurrences[0]["trace"],
                ))
            elif success_rate <= (1 - self.CONFIDENCE_THRESHOLD):
                # Consistently failing → anti-pattern
                patterns.append(DetectedPattern(
                    signature=signature,
                    pattern_type="failure",
                    confidence=1 - success_rate,  # Confidence it fails
                    occurrence_count=len(occurrences),
                ))
        
        return patterns
    
    def evolve_skills(self, patterns: list[DetectedPattern]) -> list[Skill]:
        """Phase 3: Convert strong patterns into permanent skills.
        
        A pattern graduates to a skill when:
          - Detected in 10+ sessions
          - Success rate ≥ 90%
          - Not already represented by an existing skill
        """
        
        new_skills = []
        
        for pattern in patterns:
            if (pattern.occurrence_count >= self.EVOLUTION_THRESHOLD and
                pattern.confidence >= self.EVOLUTION_CONFIDENCE and
                not self.skill_registry.find_similar(pattern)):
                
                # Generalize: extract the lesson from the specific traces
                skill_definition = self._generalize(pattern)
                
                # Verify on 3 held-out test cases
                if self._verify_skill(skill_definition, num_tests=3):
                    skill = Skill(
                        name=f"evolved:{pattern.signature}",
                        definition=skill_definition,
                        source="instinct_engine_ecc_v2",
                        confidence=pattern.confidence,
                        evolved_from_sessions=pattern.occurrence_count,
                    )
                    self.skill_registry.register(skill)
                    new_skills.append(skill)
        
        return new_skills
```

---

## 4. SkillPack Compression (GraftLLM-Style)

```python
class SkillPackCompressor:
    """Compress expert modules for efficient storage and transfer.
    
    Based on: GraftLLM (2026) — weight quantization and compression
    for LLM-based agent skill representation.
    
    COMPRESSION TECHNIQUES:
      1. Weight quantization: float32 → int8 (4× reduction)
      2. Dimensionality reduction: PCA on parameter space
      3. Run-length encoding: compress sparse zero patterns
    """
    
    def compress(self, expert: Expert) -> SkillPack:
        """Compress an expert module into a compact skill pack."""
        
        pack = SkillPack(expert_id=expert.id, domain=expert.domain)
        
        # 1. Weight quantization (float32 → int8)
        pack.quantized_weights = {}
        for param_name, param_value in expert.parameters.items():
            if isinstance(param_value, float):
                # Scale to int8 range
                scaled = int(param_value * 127)  # -127 to 127
                pack.quantized_weights[param_name] = scaled
        
        # 2. Dimensionality reduction (keep top Principal Components)
        # For parameter vectors, project to lower dimension
        param_vector = np.array(list(expert.parameters.values()))
        pack.reduced_params = self._pca_reduce(param_vector, n_components=32)
        
        # 3. Run-length encoding for sparse parameters
        pack.sparse_encoding = self._rle_encode(param_vector)
        
        # 4. Compute compression ratio
        original_size = len(param_vector) * 4  # float32 = 4 bytes each
        compressed_size = (
            len(pack.quantized_weights) * 1 +  # int8 = 1 byte each
            len(pack.reduced_params) * 4 +
            len(pack.sparse_encoding) * 2
        )
        pack.compression_ratio = original_size / compressed_size
        
        return pack
    
    def decompress(self, pack: SkillPack) -> Expert:
        """Decompress a skill pack back into an expert module."""
        
        expert = Expert(id=pack.expert_id, domain=pack.domain)
        
        # Reverse quantization
        for param_name, scaled_value in pack.quantized_weights.items():
            expert.parameters[param_name] = scaled_value / 127.0
        
        return expert
    
    def fuse(self, pack_a: SkillPack, pack_b: SkillPack) -> SkillPack:
        """Fuse two skill packs via element-wise max.
        
        Used when combining expert knowledge from different sources.
        Element-wise max preserves the strongest activation for each
        parameter, effectively merging the "loudest" signal.
        """
        
        fused = SkillPack(expert_id=f"fused:{pack_a.expert_id}+{pack_b.expert_id}")
        
        all_params = set(pack_a.quantized_weights.keys()) | set(pack_b.quantized_weights.keys())
        for param_name in all_params:
            a_val = abs(pack_a.quantized_weights.get(param_name, 0))
            b_val = abs(pack_b.quantized_weights.get(param_name, 0))
            fused.quantized_weights[param_name] = max(a_val, b_val)
        
        return fused
```

---

## 5. MetaClaw: Cross-Run Evolution

```python
class MetaClaw:
    """Cross-run evolution engine: extract insights, correlate, recommend.
    
    Lyra implementation: lyra-continual/meta_claw.py
    
    THE INSIGHT:
      Individual agent runs produce isolated learnings. MetaClaw
      analyzes patterns ACROSS runs to find insights no single run
      could discover. It's the difference between "agent learned
      from task #342" and "agent realized tasks #342, #387, and #401
      all failed because of the same underlying pattern."
    """
    
    def extract_insights(self, runs: list[AgentRun]) -> list[Insight]:
        """Extract insights from completed agent runs."""
        
        insights = []
        for run in runs:
            # What was the task? What was the outcome?
            # What reasoning strategy was used? What went wrong?
            
            if run.outcome == "failure":
                insights.append(Insight(
                    type="failure_pattern",
                    description=f"Task {run.task_id} failed: {run.error}",
                    context=run.context,
                    confidence=0.85 if run.error_reproducible else 0.50,
                ))
            
            if run.unexpected_success:
                insights.append(Insight(
                    type="serendipity",
                    description=f"Task {run.task_id} succeeded unexpectedly: {run.why_unexpected}",
                    context=run.context,
                    confidence=0.70,
                ))
        
        return insights
    
    def correlate(self, insights: list[Insight]) -> list[CorrelatedInsight]:
        """Find insights that appear across multiple runs (cross-run correlation).
        
        Merge duplicate insights with confidence accumulation.
        The more runs that independently discover the same insight,
        the higher the merged confidence.
        """
        
        clusters = self._cluster_similar(insights)
        
        correlated = []
        for cluster in clusters:
            if len(cluster) >= 2:  # Must appear in 2+ runs
                merged_confidence = sum(i.confidence for i in cluster) / len(cluster)
                # Bump confidence for multi-run agreement
                merged_confidence = min(merged_confidence * 1.15, 0.99)
                
                correlated.append(CorrelatedInsight(
                    description=cluster[0].description,
                    run_count=len(cluster),
                    confidence=merged_confidence,
                    source_runs=[i.run_id for i in cluster],
                ))
        
        return correlated
    
    def recommend(self, correlated: list[CorrelatedInsight]) -> list[Recommendation]:
        """Generate actionable recommendations from correlated insights."""
        
        recommendations = []
        for insight in correlated:
            if insight.confidence >= 0.80:
                if insight.type == "failure_pattern":
                    recommendations.append(Recommendation(
                        action="create_anti_skill",
                        description=f"Prevent: {insight.description}",
                        priority="high" if insight.run_count >= 5 else "medium",
                    ))
                elif insight.type == "serendipity":
                    recommendations.append(Recommendation(
                        action="promote_to_skill",
                        description=f"Capture: {insight.description}",
                        priority="medium",
                    ))
        
        return recommendations
```

---

## 6. Systems to Build

1. **MoLEM Continual Learning Runtime** — Frozen base + dynamic MoE router + domain-specialized experts. Top-K sparse activation. Expert pruning with base expert preservation. Forgetting monitoring (backward/forward transfer, retention scoring).

2. **EWC Protection Layer** — Fisher information diagonal computation per task. Quadratic penalty integration into expert update loss. Per-parameter importance tracking. Consolidation after task completion.

3. **ECC v2 Evolution Pipeline** — Trace ingestion → pattern detection (frequency + confidence) → skill evolution (generalization + verification). Three-phase with configurable thresholds. Automatic skill registration.

4. **SkillPack Compression Service** — Weight quantization (float32→int8), PCA dimensionality reduction, RLE sparse encoding. Compression ratio reporting. Pack fusion via element-wise max. Decompression for expert restoration.

5. **MetaClaw Cross-Run Analyzer** — Multi-run insight extraction, cross-run correlation with confidence accumulation, automated recommendation generation.

---

## References

- Lyra SOUL.md — ECC v2 (Evolutionary Competence Consolidation), Self-Evolution Operating Principle
- Lyra ARCHITECTURE.md — Continual Learning: MoLEM, EWC, Experience Replay, MetaClaw
- Lyra source: lyra-continual/molem_engine.py — MoLEM with frozen base + dynamic router
- Lyra source: lyra-continual/elastic_weight_consolidation.py — EWC with Fisher tracking
- Lyra source: lyra-continual/instinct_engine.py — ECC v2 pattern detection and skill evolution
- Lyra source: lyra-continual/skill_pack_compressor.py — GraftLLM-style compression
- Lyra source: lyra-continual/meta_claw.py — Cross-run insight correlation
- [Kirkpatrick et al. (2017)](https://www.pnas.org/doi/10.1073/pnas.1611835114) — EWC: Overcoming catastrophic forgetting
- [GraftLLM (2026)](https://arxiv.org/abs/2605.22148) — Skill lifecycle management
- Chapter 357: Self-Evolving Agent Platforms — GEPA v2, Meta-Harness, Trace2Skill (complementary evolution)
- Chapter 367: Agent Cognitive Architecture — beliefs vs skills, knowledge base
