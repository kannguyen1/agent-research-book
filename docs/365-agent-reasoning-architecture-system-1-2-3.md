# 365 — Agent Reasoning Architecture: System I/II/III, Tournament TTS & Reasoning Graphs

**One-line definition.** Agent reasoning architecture is the cognitive backbone of an autonomous agent — a three-tier System I (instinct, <100ms), System II (deliberation, chain-of-thought), and System III (meta-reasoning, strategy selection) adapted from human cognitive psychology, augmented with Tournament Test-Time Scaling (16 parallel rollouts → tournament elimination → champion selection) and Reasoning Graphs (structured multi-hop inference with explicit evidential edges) — because an agent that can only think one way about every problem is an agent that over-thinks simple tasks and under-thinks complex ones.

**Why this chapter exists.** Lyra's SR2AM (System I/II/III Reasoning Architecture), Tournament TTS (Test-Time Scaling), Reasoning Graphs (multi-hop, self-consistent), and ReasoningBank (persistent reasoning memory for cross-task learning) represent the most advanced agent reasoning architecture discovered to date. This chapter deconstructs the three-tier cognitive model, the tournament mechanism that scales reasoning at inference time, and the graph structure that makes multi-step reasoning auditable and corrigible.

---

## 1. The Reasoning Thesis

### 1.1 Why One Way of Thinking Doesn't Work

```
THE UNIFORM REASONING PROBLEM:

  Naive agent design: Every prompt gets the same reasoning treatment.
  
  "What's 2 + 2?" 
  → Agent: "Let me think step by step. First, I'll consider the number 2.
     Then I'll consider the second 2. Addition is the operation of combining
     quantities. 2 + 2 = 4. Let me verify: 4 - 2 = 2. ✓"
  → Cost: $0.03 for 1,200 tokens. Should have cost $0.001 for 50 tokens.
  → 30× waste on a trivial problem.

  "Design a distributed lock manager for our multi-region database."
  → Agent: "Use Redis Redlock. Done."
  → Cost: $0.002 for 80 tokens. Should have cost $0.15 for deep analysis.
  → Catastrophic under-thinking on a critical architectural decision.

THE REASONING THESIS:
  Different problems demand different depths of reasoning. An agent must:
  
  1. CLASSIFY the problem's difficulty before choosing how to think.
  2. SCALE reasoning depth to match the problem's complexity.
  3. VERIFY reasoning quality before committing to a decision.
  4. LEARN which reasoning strategies work for which problem types.
  
  System I is for the 80% of tasks that are routine.
  System II is for the 15% of tasks that require deliberation.
  System III is for the 5% of tasks that require strategic thinking about
  how to think — and for catching when System II is going down the wrong path.
```

### 1.2 The Three-Tier Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│              LYRA SR2AM — SYSTEM I / II / III ARCHITECTURE             │
│                                                                       │
│  SYSTEM I: INSTINCT (<100ms, ~50-200 tokens)                          │
│  ├── Pattern-matching against known solutions                         │
│  ├── Single forward pass, no chain-of-thought                         │
│  ├── Heuristic: "I've seen this exact problem 47 times. Here's the    │
│  │   answer."                                                         │
│  ├── Handles: ~80% of tasks (boilerplate, known patterns, simple fix) │
│  └── Cost: ~$0.001/task. Accuracy: 95% on routine tasks.              │
│                                                                       │
│  SYSTEM II: DELIBERATION (1-30 seconds, ~500-8,000 tokens)            │
│  ├── Chain-of-thought reasoning, step-by-step analysis                │
│  ├── Multi-hop: A → B → C → conclusion                                │
│  ├── Self-consistency: generate 3-5 solutions, majority vote           │
│  ├── Heuristic: "I've seen similar problems. Let me work through      │
│  │   this carefully."                                                 │
│  ├── Handles: ~15% of tasks (new patterns, edge cases, moderate       │
│  │   complexity)                                                      │
│  └── Cost: ~$0.03/task. Accuracy: 90% on moderate tasks.              │
│                                                                       │
│  SYSTEM III: META-REASONING (5-120 seconds, ~2,000-20,000 tokens)     │
│  ├── Strategic reasoning about HOW to reason                          │
│  ├── Tournament TTS: 16 parallel rollouts → elimination → champion    │
│  ├── Reasoning Graphs: structured multi-hop with evidential edges     │
│  ├── Heuristic: "This is novel. I need to think about how to think    │
│  │   about this."                                                     │
│  ├── Handles: ~5% of tasks (novel problems, high-stakes decisions,    │
│  │   architectural design)                                            │
│  └── Cost: ~$0.15/task. Accuracy: 85% on novel tasks.                 │
│                                                                       │
│  THE ROUTING DECISION:                                                │
│  ├── Every task enters at System I.                                   │
│  ├── If System I confidence < 0.85 → escalate to System II.           │
│  ├── If System II self-consistency < 0.70 → escalate to System III.   │
│  ├── If System III can't resolve → escalate to human.                 │
│  └── Cost cascading: cheap first, expensive only when necessary.      │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. System I: Instinct — The Fast Path

### 2.1 Pattern-Matching Agent

```python
class SystemI:
    """Fast instinct-based reasoning. Pattern-match → respond.
    
    Lyra implementation: lyra-core/reasoning/system_i.py
    
    DESIGN PRINCIPLE:
      System I doesn't "think." It pattern-matches.
      It's a retrieval engine, not a reasoning engine.
      If the pattern exists in the skill library or memory,
      System I retrieves and applies it. No deliberation.
    """
    
    def __init__(self):
        self.skill_cache = LRUCache(maxsize=1000)     # Hot skill patterns
        self.pattern_index = FAISSIndex(dim=1536)      # Semantic pattern index
        self.confidence_threshold = 0.85
    
    def reason(self, task: Task) -> ReasoningResult:
        """Attempt fast-path reasoning. Return result or escalate."""
        
        # 1. Semantic search for matching pattern
        matches = self.pattern_index.search(task.embedding, k=5)
        
        # 2. Check skill library for exact match
        skill = self.skill_cache.get(task.signature)
        if skill:
            matches.insert(0, skill)
        
        # 3. If no matches → immediate escalation
        if not matches:
            return ReasoningResult(
                tier="system_i",
                decision="escalate",
                confidence=0.0,
                reason="no_pattern_match",
            )
        
        # 4. Select best match and compute confidence
        best = matches[0]
        confidence = self._compute_confidence(best, task)
        
        if confidence >= self.confidence_threshold:
            # Fast path: apply the pattern directly
            return ReasoningResult(
                tier="system_i",
                decision=best.solution,
                confidence=confidence,
                pattern_source=best.source,  # "skill:db-migration", "memory:task-3421"
                latency_ms=self._elapsed(),
                tokens_used=len(best.solution) // 4,  # ~50-200 tokens
            )
        
        # Confidence too low → escalate to System II
        return ReasoningResult(
            tier="system_i",
            decision="escalate",
            confidence=confidence,
            reason=f"confidence_below_threshold ({confidence:.2f} < {self.confidence_threshold})",
            escalation_context={
                "candidate_patterns": matches[:3],
                "task_complexity_estimate": self._estimate_complexity(task),
            },
        )
```

### 2.2 Confidence Calibration

```python
def _compute_confidence(self, pattern: Pattern, task: Task) -> float:
    """How confident is System I that this pattern applies?
    
    Confidence factors:
      - Semantic similarity: how close is the task to the pattern?
      - Success history: how often has this pattern worked?
      - Recency: was this pattern used recently?
      - Context match: does the current context resemble the pattern's origin?
    """
    
    similarity = cosine_similarity(task.embedding, pattern.embedding)
    success_rate = pattern.success_count / max(pattern.attempt_count, 1)
    recency = math.exp(-pattern.days_since_last_use / 30)  # Decay over 30 days
    context_match = self._context_similarity(task.context, pattern.context)
    
    # Weighted combination with calibration
    confidence = (
        0.40 * similarity +
        0.30 * success_rate +
        0.15 * recency +
        0.15 * context_match
    )
    
    # Platt scaling calibration (learned from production data)
    return 1.0 / (1.0 + math.exp(-2.5 * (confidence - 0.6)))
```

---

## 3. System II: Deliberation — Chain-of-Thought

### 3.1 Step-by-Step Reasoning with Self-Consistency

```python
class SystemII:
    """Deliberate chain-of-thought reasoning with self-consistency voting.
    
    Lyra implementation: lyra-core/reasoning/system_ii.py
    
    DESIGN PRINCIPLE:
      System II generates multiple reasoning chains and votes.
      This catches stochastic errors — if 4/5 chains agree on answer A
      but 1/5 hallucinates answer B, the vote catches it.
    """
    
    def __init__(self):
        self.num_chains = 5              # Generate 5 reasoning chains
        self.consistency_threshold = 0.70  # 70% agreement required
        self.max_chain_tokens = 8000
    
    def reason(self, task: Task, escalation_ctx: dict) -> ReasoningResult:
        """Multi-chain deliberation with self-consistency voting."""
        
        # 1. Generate 5 independent reasoning chains
        chains = []
        for i in range(self.num_chains):
            chain = self._generate_chain(task, chain_id=i)
            chains.append(chain)
        
        # 2. Extract conclusions from each chain
        conclusions = [chain.conclusion for chain in chains]
        
        # 3. Vote: group by semantic equivalence
        clusters = self._cluster_conclusions(conclusions)
        majority_cluster = max(clusters, key=lambda c: len(c.members))
        consistency = len(majority_cluster.members) / self.num_chains
        
        # 4. Build reasoning graph from the majority chain
        reasoning_graph = ReasoningGraph()
        for step in majority_cluster.representative_chain.steps:
            reasoning_graph.add_node(step.claim, step.evidence, step.confidence)
            if step.depends_on:
                reasoning_graph.add_edge(step.depends_on, step.claim, "supports")
        
        if consistency >= self.consistency_threshold:
            # Consensus reached
            return ReasoningResult(
                tier="system_ii",
                decision=majority_cluster.conclusion,
                confidence=consistency,
                reasoning_graph=reasoning_graph,
                minority_opinions=[
                    c.conclusion for c in clusters if c != majority_cluster
                ],
                chain_count=self.num_chains,
                tokens_used=sum(c.token_count for c in chains),
            )
        
        # Too much disagreement → escalate to System III (Tournament TTS)
        return ReasoningResult(
            tier="system_ii",
            decision="escalate",
            confidence=consistency,
            reason=f"consistency_below_threshold ({consistency:.2f} < {self.consistency_threshold})",
            escalation_context={
                "all_chains": chains,
                "clusters": clusters,
                "disagreement_points": self._identify_disagreements(clusters),
            },
        )
```

### 3.2 The Multi-Hop Reasoning Pattern

```
SYSTEM II REASONING TRACE (example: database migration planning):

  STEP 1: IDENTIFY CONSTRAINT
  ├── Claim: "The users table has 50M rows. ALTER TABLE will lock for ~8min."
  ├── Evidence: SHOW TABLE STATUS output, row count = 50,342,187
  └── Confidence: 0.95

  STEP 2: EXPLORE OPTIONS
  ├── Option A: "Direct ALTER TABLE" → 8 min downtime → rejected
  ├── Option B: "pt-online-schema-change" → 0 downtime, 2× disk → candidate
  ├── Option C: "gh-ost" → 0 downtime, 1.5× disk, triggerless → candidate
  └── Confidence: varies by option

  STEP 3: EVALUATE TRADEOFFS (Option B vs C)
  ├── Claim: "gh-ost is triggerless → safer for our Galera cluster"
  ├── Evidence: Production incident #1247: pt-OSC triggers caused Galera deadlock
  └── Confidence: 0.92

  STEP 4: DECISION
  ├── Decision: "Use gh-ost with --max-load=Threads_running=50"
  ├── Reasoning chain: Step 1 → Step 2 → Step 3 → Step 4
  ├── Alternative considered: pt-online-schema-change (rejected for Galera risk)
  └── Self-consistency: 4/5 chains recommend gh-ost, 1/5 recommends pt-OSC
```

---

## 4. System III: Meta-Reasoning — Tournament TTS

### 4.1 Tournament Test-Time Scaling

```python
class TournamentTTS:
    """Tournament Test-Time Scaling: 16 parallel rollouts → elimination → champion.
    
    Lyra implementation: lyra-core/reasoning/tournament_tts.py
    
    THE INSIGHT:
      When System II can't reach consensus (5 chains disagree),
      don't just generate more chains. Run a TOURNAMENT.
      
      Round 1: 16 diverse rollouts (different strategies, different models)
      Round 2: 8 rollouts advance (judged by critic LLM)
      Round 3: 4 rollouts advance
      Final: 2 rollouts → champion selected by 3-judge panel
      
      This is NOT majority voting. It's tournament elimination where
      weaker reasoning chains are eliminated by critic evaluation,
      not by counting. A brilliant chain can win even if it's unique.
    """
    
    def __init__(self):
        self.pool_size = 16               # Round 1: 16 rollouts
        self.rounds = [16, 8, 4, 2]       # Elimination bracket
        self.judge_panel = 3              # 3 judges for final round
        self.strategies = self._load_strategies()  # Diverse reasoning strategies
    
    def reason(self, task: Task, escalation_ctx: dict) -> ReasoningResult:
        """Tournament reasoning for high-stakes or novel problems."""
        
        # ROUND 1: Generate 16 diverse rollouts
        rollouts = self._generate_rollouts(task, n=16, diverse=True)
        
        # Each rollout uses a DIFFERENT reasoning strategy:
        # ├── Decomposition: break problem into sub-problems
        # ├── Analogy: "This is like X. How was X solved?"
        # ├── First principles: derive from axioms
        # ├── Constraint solving: identify constraints → satisfy them
        # ├── Abductive: observe symptoms → infer causes
        # ├── Dialectical: thesis → antithesis → synthesis
        # ├── Reduction: reduce to a known problem
        # └── Counterfactual: "What would make this solution fail?"
        
        # ROUND 2: Top 8 advance (eliminate weakest 8)
        round2 = self._eliminate(rollouts, survivors=8,
            criteria=["logical_soundness", "completeness", "feasibility"])
        
        # ROUND 3: Top 4 advance (eliminate next 4)
        round3 = self._eliminate(round2, survivors=4,
            criteria=["elegance", "robustness", "edge_case_coverage"])
        
        # ROUND 4: Top 2 face off (eliminate 2)
        final2 = self._eliminate(round3, survivors=2,
            criteria=["overall_quality", "risk_assessment"])
        
        # FINAL: 2 rollouts → 3-judge panel selects champion
        champion = self._judge_final(final2, judges=self.judge_panel)
        
        # Build comprehensive reasoning graph from the champion
        reasoning_graph = self._build_graph(champion)
        
        return ReasoningResult(
            tier="system_iii",
            decision=champion.conclusion,
            confidence=champion.judge_score,  # 3-judge average
            reasoning_graph=reasoning_graph,
            tournament_stats={
                "rollouts_generated": 16,
                "survived_to_final": [r.id for r in final2],
                "champion_strategy": champion.strategy_name,
                "elimination_decisions": self.elimination_log,
            },
            tokens_used=sum(r.token_count for r in rollouts),
            cost_incurred=self._compute_tournament_cost(rollouts),
        )
    
    def _eliminate(self, rollouts: list, survivors: int,
                   criteria: list[str]) -> list:
        """Critic LLM evaluates each rollout against criteria. Bottom N eliminated."""
        
        evaluations = []
        for rollout in rollouts:
            score = self.critic.evaluate(rollout, criteria)
            evaluations.append((rollout, score))
        
        # Sort by score descending, keep top N
        evaluations.sort(key=lambda x: x[1], reverse=True)
        return [r for r, _ in evaluations[:survivors]]
    
    def _judge_final(self, final2: list, judges: int = 3) -> Rollout:
        """Panel of 3 judge LLMs evaluates the final 2 rollouts."""
        
        judge_scores = []
        for judge_id in range(judges):
            # Each judge uses a different model to avoid monoculture bias
            judge_model = self.judge_models[judge_id]  # Claude, GPT, Gemini
            scores = self._evaluate_pair(final2, judge_model)
            judge_scores.append(scores)
        
        # Aggregate: average across judges
        final_scores = {}
        for rollout in final2:
            scores = [js[rollout.id] for js in judge_scores]
            final_scores[rollout.id] = statistics.mean(scores)
        
        champion = max(final2, key=lambda r: final_scores[r.id])
        champion.judge_score = final_scores[champion.id]
        
        return champion
```

### 4.2 Tournament Cost/Reward Calculus

```
TOURNAMENT ECONOMICS:

  Round 1: 16 rollouts × $0.02 = $0.32
  Round 2: 8 evaluations  × $0.01 = $0.08
  Round 3: 4 evaluations  × $0.01 = $0.04
  Round 4: 2 evaluations  × $0.01 = $0.02
  Final:   3 judges × 2 evaluations × $0.02 = $0.12
  ─────────────────────────────────────────
  TOTAL TOURNAMENT COST: $0.58

  WHEN TO PAY THIS COST:
  ├── Architecture decisions that affect $100K+ infrastructure → WORTH IT
  ├── Safety-critical code (auth, payments, PII) → WORTH IT
  ├── Novel problems with no known pattern → WORTH IT
  ├── Adding a CSS class → NOT WORTH IT (System I handles this)
  └── Fixing a typo in a log message → NOT WORTH IT

  THE ROUTING CASCADE (cost-optimal):
  ├── 80% of tasks: System I → $0.001 each → $0.08 total
  ├── 15% of tasks: System II → $0.03 each → $0.45 total
  ├── 5% of tasks:  System III → $0.58 each → $2.90 total
  └── 100 tasks: ~$3.43 total vs. $58.00 if all went to System III
      → 16.9× cost savings from tiered reasoning.
```

---

## 5. Reasoning Graphs

### 5.1 Structured Multi-Hop Inference

```python
class ReasoningGraph:
    """Explicit graph structure for multi-hop reasoning.
    
    Lyra implementation: lyra-core/reasoning/graph.py
    
    WHY GRAPHS, NOT TEXT:
      Chain-of-thought text: "A because B, and B because C, therefore A."
      → Implicit structure. Hard to verify edges. Hard to challenge one step.
      
      Reasoning graph: A ←supports─ B ←supports─ C
      → Explicit structure. Each edge is auditable. Challenge one edge
        without invalidating the entire chain.
    """
    
    def add_node(self, claim: str, evidence: str, confidence: float):
        """Add a claim node with supporting evidence."""
        node = ReasoningNode(
            id=str(uuid4()),
            claim=claim,
            evidence=evidence,
            confidence=confidence,
            timestamp=time.time(),
        )
        self.nodes[node.id] = node
        return node.id
    
    def add_edge(self, from_node: str, to_node: str, relation: str):
        """Add an evidential edge: from_node SUPPORTS/CONTRADICTS to_node."""
        self.edges.append(ReasoningEdge(
            from_node=from_node,
            to_node=to_node,
            relation=relation,  # "supports", "contradicts", "assumes", "implies"
        ))
    
    def verify_chain(self, conclusion_node: str) -> VerificationResult:
        """Verify the entire reasoning chain from premises to conclusion.
        
        Checks:
          1. Are all premises supported by evidence? (no bare claims)
          2. Is there a path from evidence to conclusion? (no gaps)
          3. Are there any contradictory edges? (inconsistency)
          4. Does the conclusion actually follow? (validity)
        """
        
        # 1. Find all leaf nodes (premises) — nodes with no incoming edges
        premises = [n for n in self.nodes.values()
                    if not any(e.to_node == n.id for e in self.edges)]
        
        bare_claims = [p for p in premises if not p.evidence]
        if bare_claims:
            return VerificationResult(False, "bare_claims",
                f"{len(bare_claims)} premises without evidence.")
        
        # 2. Check reachability: can we reach the conclusion from premises?
        conclusion = self.nodes[conclusion_node]
        reachable = self._transitive_closure(premises)
        if conclusion.id not in reachable:
            return VerificationResult(False, "gap_in_reasoning",
                "Conclusion is not connected to any premise.")
        
        # 3. Check for contradictions
        contradictions = self._find_contradictions()
        if contradictions:
            return VerificationResult(False, "contradictions_found",
                f"{len(contradictions)} contradictory claims in reasoning chain.")
        
        # 4. Propagate confidence from premises to conclusion
        conclusion_confidence = self._propagate_confidence(conclusion_node)
        
        return VerificationResult(True, "valid",
            f"Reasoning chain verified.", conclusion_confidence)
```

### 5.2 Reasoning Graph Visualization

```
REASONING GRAPH (database migration example):

  [SHOW TABLE STATUS: 50M rows]              [Galera docs: trigger limitations]
       │ confidence: 0.98                          │ confidence: 0.95
       │                                           │
       ▼ supports                                  ▼ supports
  [ALTER TABLE locks 8 min]                  [Triggers cause deadlock in Galera]
       │ confidence: 0.95                          │ confidence: 0.92
       │                                           │
       ├────────────────────┬──────────────────────┤
       │ supports           │ supports             │ supports
       ▼                    ▼                      ▼
  [Downtime unacceptable]  [pt-OSC uses triggers]  [gh-ost is triggerless]
  confidence: 0.97          confidence: 0.99        confidence: 0.99
       │                    │                      │
       │ contradicts        │ assumes              │ supports
       ▼                    ▼                      ▼
  [Use direct ALTER] ←──────[pt-OSC risky]──────[gh-ost safe for Galera]
  REJECTED                  REJECTED              │ confidence: 0.94
                                                   │
                                                   ▼ supports
                                            [CONCLUSION: Use gh-ost]
                                            confidence: 0.91
                                            
  REASONING AUDIT:
  ├── 8 nodes, 8 edges, 0 contradictions
  ├── 4 premises, all with evidence
  ├── Path from evidence to conclusion: 4 hops
  ├── Alternative paths considered: 2 (pt-OSC, direct ALTER)
  └── Verdict: VALID. 91% confidence in conclusion.
```

---

## 6. ReasoningBank: Persistent Reasoning Memory

```python
class ReasoningBank:
    """Cross-task persistent reasoning memory.
    
    Lyra implementation: lyra-core/reasoning/bank.py
    
    THE INSIGHT:
      Agents forget their reasoning between tasks. The reasoning chain
      for "how to migrate a large table" is forgotten after the task
      completes. Next time a similar migration comes up, System I has
      no pattern to match.
      
      ReasoningBank stores successful reasoning chains, indexed by
      problem signature. Over time, System III chains become System II
      patterns, and System II chains become System I instincts.
    """
    
    def store(self, result: ReasoningResult):
        """Store a successful reasoning chain for future reuse."""
        
        if result.confidence < 0.80:
            return  # Don't store low-confidence reasoning
        
        entry = {
            "problem_signature": result.task.signature,
            "problem_embedding": result.task.embedding,
            "tier": result.tier,
            "conclusion": result.decision,
            "reasoning_graph": result.reasoning_graph.serialize(),
            "confidence": result.confidence,
            "strategy": result.tournament_stats.get("champion_strategy"),
            "timestamp": time.time(),
        }
        
        # Index for fast retrieval
        self.index.add(entry["problem_embedding"], entry)
    
    def promote_patterns(self):
        """Periodically promote successful System II/III chains to System I.
        
        If a reasoning chain has been reused 10+ times with 90%+ success,
        it graduates from deliberation to instinct.
        """
        
        for entry in self.entries:
            if entry["reuse_count"] >= 10 and entry["success_rate"] >= 0.90:
                # Promote to System I pattern
                pattern = Pattern(
                    signature=entry["problem_signature"],
                    solution=entry["conclusion"],
                    confidence=entry["success_rate"],
                    source=f"reasoning_bank:{entry['id']}",
                )
                system_i.register(pattern)
                
                entry["promoted_to_system_i"] = True
                self._log_promotion(entry)
```

---

## 7. Systems to Build

1. **SR2AM Reasoning Runtime** — Three-tier architecture with automatic escalation. System I pattern index with FAISS. System II multi-chain generation with self-consistency voting. System III Tournament TTS with critic elimination and 3-judge panel. Confidence calibration across all tiers.

2. **Reasoning Graph Engine** — Structured multi-hop inference with explicit evidential edges. Graph verification: bare claim detection, reachability check, contradiction detection, confidence propagation. Graph visualization for human audit.

3. **ReasoningBank Service** — Persistent storage of successful reasoning chains. Automated promotion: System III → System II → System I as patterns prove reliable. Usage tracking: which reasoning strategies work best for which problem types?

4. **Tournament TTS Optimizer** — Adaptive pool size (don't always need 16 rollouts). Strategy diversity scoring (avoid 16 rollouts using the same strategy). Judge calibration (track judge accuracy, weight accordingly). Cost/benefit analysis for each tournament.

---

## References

- Lyra ARCHITECTURE.md — Reasoning: SR2AM (System I/II/III), Tournament TTS, Reasoning Graphs, ReasoningBank
- Lyra source: lyra-core/reasoning/system_i.py — Pattern-matching fast path
- Lyra source: lyra-core/reasoning/system_ii.py — Multi-chain self-consistency
- Lyra source: lyra-core/reasoning/tournament_tts.py — Tournament elimination
- Lyra source: lyra-core/reasoning/graph.py — Structured multi-hop reasoning graphs
- Lyra source: lyra-core/reasoning/bank.py — Cross-task reasoning memory
- [Tournament TTS (2026)](https://arxiv.org/abs/2602.02778) — Tournament-based test-time scaling
- Chapter 341: Agent Self-Improving Reasoning — recursive self-critique, verification chains
- Chapter 357: Self-Evolving Agent Platforms — GEPA v2, Meta-Harness, PRISM drift detection
