# 367 — Agent Cognitive Architecture: Beliefs, Consistency & Truth Maintenance

**One-line definition.** An agent cognitive architecture is the belief system that lets agents maintain a consistent, updateable, and verifiable model of what they know — with Bayesian belief revision, AGM contraction/expansion/revision, contradiction detection with 6 resolution strategies, fact provenance tracking, and multi-source consensus building — because an agent that can't distinguish between "I know this," "I believe this," and "I was told this once but never verified" is an agent that confidently acts on rumor as if it were truth.

**Why this chapter exists.** Lyra's belief subsystem (lyra-beliefs with 7 source files) implements a production-grade cognitive architecture grounded in actual epistemology: AGM belief revision theory (Alchourrón, Gärdenfors, and Makinson, 1985), Bayesian belief updating, Jeffrey's rule for uncertain evidence, contradiction detection with minimal inconsistent subset finding, and 6 resolution strategies. This isn't a vector database with a marketing label — it's a genuine belief engine that models what agents know, how they know it, how certain they are, and what happens when new evidence contradicts existing beliefs.

---

## 1. The Epistemology Thesis

### 1.1 Why Agents Need a Belief Architecture

```
THE NAIVE BELIEF PROBLEM:

  Month 1: Agent learns "PostgreSQL is the only production database we use."
  Month 3: New team adopts MongoDB for a document-store use case.
  
  Without belief architecture:
  ├── Agent continues asserting "PostgreSQL is our only DB."
  ├── Agent might see MongoDB configs but doesn't revise belief.
  ├── Agent confidently tells new engineers: "We only use Postgres."
  ├── Human catches error. Trust erodes. "The agent doesn't know our stack."
  └── Root cause: Beliefs stored as immutable facts, not revisable beliefs.

  With belief architecture:
  ├── Belief: "We use PostgreSQL" — confidence 0.95, source: codebase analysis.
  ├── Evidence arrives: MongoDB configs found in 3 services.
  ├── Contradiction detected: "We use ONLY PostgreSQL" vs "MongoDB exists."
  ├── Resolution: Evidence-weighted revision. New belief: "We primarily use
  │   PostgreSQL. MongoDB is used for document stores in 3 services."
  ├── Confidence: 0.88. Source: combined codebase analysis + config discovery.
  └── Agent updates its world model. Trust preserved.

THE EPISTEMOLOGY THESIS:
  An agent's knowledge is not a database. It's a network of revisable beliefs
  with varying confidence, provenance, and consistency constraints. The agent
  must be able to:
  
  1. DISTINGUISH facts from beliefs from assumptions from rumors.
  2. UPDATE beliefs when new evidence arrives (Bayesian, Jeffrey, AGM).
  3. DETECT contradictions and resolve them without human intervention.
  4. MAINTAIN consistency across the entire belief network.
  5. EXPLAIN why it believes what it believes (provenance chain).
```

### 1.2 The Belief Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                 LYRA COGNITIVE BELIEF ARCHITECTURE                      │
│                                                                       │
│  BELIEF SYSTEM                                                        │
│  ├── Belief: {domain, confidence, source, evidence, counter_evidence} │
│  ├── BeliefSet: Related beliefs clustered by domain                   │
│  ├── ConditionalProbability: P(A|B) tables for inference              │
│  └── SourceProfile: Reliability tracking per source                  │
│                                                                       │
│  BELIEF UPDATE ENGINE (3 strategies)                                  │
│  ├── Bayesian: posterior = likelihood_ratio × prior                   │
│  ├── Jeffrey's Rule: For uncertain evidence (not 100% certain)        │
│  └── AGM Operations: Expansion (add), Revision (add+restore consis),  │
│      Contraction (remove+minimal change)                              │
│                                                                       │
│  KNOWLEDGE BASE (provenance-tracked)                                  │
│  ├── Fact: {truth_value, verified, source, provenance_chain}          │
│  ├── Rule: IF_THEN, DEFAULT, STRICT, PRAGMATIC, ONTOLOGICAL           │
│  ├── OntologyConcept: parent/children/synonyms with hierarchy         │
│  └── KnowledgeVersion: Versioned snapshots for rollback              │
│                                                                       │
│  INFERENCE ENGINE (5 modes)                                           │
│  ├── Deduction: General rule → specific conclusion                   │
│  ├── Induction: Specific observations → general rule                  │
│  ├── Abduction: Observation → best explanation                       │
│  ├── Default Reasoning: "Assume X unless evidence against it"         │
│  └── Analogical: "This is like that, so probably..."                 │
│                                                                       │
│  CONSISTENCY MANAGER (6 resolution strategies)                        │
│  ├── confidence_comparison: Higher confidence wins                    │
│  ├── evidence_weighting: More evidence wins                          │
│  ├── source_trust: More reliable source wins                         │
│  ├── temporal_recency: Newer evidence wins                           │
│  ├── domain_expert: Domain-specific source wins                      │
│  └── paraconsistent_accept: Accept both, flag for human              │
│                                                                       │
│  CONSENSUS BUILDER                                                    │
│  ├── Multi-source evidence aggregation                               │
│  ├── Source reliability scoring and bias estimation                  │
│  └── Consensus confidence from source agreement patterns             │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. The Belief Update Engine

### 2.1 Bayesian Belief Revision

```python
class BeliefSystem:
    """Bayesian belief engine with AGM operations.
    
    Lyra implementation: lyra-beliefs/belief_system.py
    
    THREE UPDATE MECHANISMS:
      Bayesian: When evidence is certain. posterior = LR × prior.
      Jeffrey: When evidence is uncertain. Weighted across possibilities.
      AGM: When adding/removing beliefs requires consistency restoration.
    """
    
    def bayesian_update(self, belief: Belief, evidence: Evidence) -> Belief:
        """Standard Bayesian update: P(H|E) = P(E|H) × P(H) / P(E)"""
        
        prior = belief.confidence
        likelihood = evidence.strength  # P(E|H)
        
        # P(E) = P(E|H)×P(H) + P(E|¬H)×P(¬H)
        p_e_given_not_h = 1.0 - evidence.specificity  # How specific to H?
        marginal = likelihood * prior + p_e_given_not_h * (1 - prior)
        
        if marginal == 0:
            return belief  # Avoid division by zero
        
        posterior = (likelihood * prior) / marginal
        
        return Belief(
            domain=belief.domain,
            statement=belief.statement,
            confidence=posterior,
            source=evidence.source,
            evidence=belief.evidence + [evidence],  # Append, not replace
            counter_evidence=belief.counter_evidence,
            previous_confidence=prior,
            update_method="bayesian",
        )
    
    def jeffrey_update(self, belief: Belief, uncertain_evidence: dict) -> Belief:
        """Jeffrey's Rule: update when evidence itself is uncertain.
        
        Jeffrey's Rule: P'(H) = Σ P(H|E_i) × P'(E_i)
        Where P'(E_i) is the new (uncertain) probability of evidence E_i.
        """
        
        # Partition the evidence space
        # E₁: "deployment config says MongoDB" — P'(E₁) = 0.90
        # E₂: "deployment config is wrong" — P'(E₂) = 0.10
        
        new_confidence = 0.0
        for evidence_partition, new_prob in uncertain_evidence.items():
            # Compute P(H|E_i) using standard Bayesian update
            conditional = self.bayesian_update(belief, evidence_partition)
            new_confidence += conditional.confidence * new_prob
        
        return Belief(
            domain=belief.domain,
            statement=belief.statement,
            confidence=new_confidence,
            update_method="jeffrey",
            uncertain_evidence=uncertain_evidence,
        )
```

### 2.2 AGM Belief Revision (Expansion, Revision, Contraction)

```python
class AGMOperations:
    """AGM belief revision: Expansion, Revision, Contraction.
    
    Based on: Alchourrón, Gärdenfors, Makinson (1985) "On the Logic of
    Theory Change: Partial Meet Contraction and Revision Functions"
    
    THE AGM POSTULATES:
      Expansion (+): Add belief A. Close under logical consequence.
          Simplest. No consistency check. May introduce contradictions.
      
      Revision (*): Add belief A while maintaining consistency.
          If A contradicts existing beliefs, remove enough to restore
          consistency, then add A. Minimal change principle.
      
      Contraction (−): Remove belief A while maintaining closure.
          Must also remove beliefs that logically imply A.
          Minimal change: remove as few beliefs as possible.
    """
    
    def expand(self, belief_set: BeliefSet, new_belief: Belief) -> BeliefSet:
        """Expansion: Add belief + logical consequences. No consistency check."""
        
        # Add the new belief
        expanded = BeliefSet(beliefs=belief_set.beliefs + [new_belief])
        
        # Close under logical consequence
        # If we believe "all deployments use Docker" and "Service X was deployed,"
        # then we must believe "Service X uses Docker."
        for rule in self.knowledge_base.get_rules(RuleType.STRICT):
            if self._rule_premises_satisfied(rule, expanded):
                consequence = self._apply_rule(rule, expanded)
                if consequence not in expanded:
                    expanded.add(consequence)
        
        return expanded
    
    def revise(self, belief_set: BeliefSet, new_belief: Belief) -> BeliefSet:
        """Revision: Add belief while maintaining consistency (AGM *).
        
        Steps:
          1. If new_belief is already consistent with belief_set → expand.
          2. If new_belief contradicts existing beliefs → contract first.
          3. Remove enough to eliminate contradiction (minimal change).
          4. Then expand with new_belief.
        """
        
        # Check consistency
        contradictions = self.consistency_manager.find_contradictions(
            belief_set, new_belief
        )
        
        if not contradictions:
            # No conflict → simple expansion
            return self.expand(belief_set, new_belief)
        
        # Conflict exists → contract then expand
        # Find minimal subset of beliefs that, if removed, resolves the contradiction
        to_remove = self._find_minimal_contraction_set(
            belief_set, contradictions, new_belief
        )
        
        # Remove them (contraction)
        contracted = self.contract(belief_set, to_remove)
        
        # Add new belief (expansion)
        return self.expand(contracted, new_belief)
    
    def contract(self, belief_set: BeliefSet, to_remove: list[Belief]) -> BeliefSet:
        """Contraction: Remove beliefs with minimal change (AGM −).
        
        THE RECOVERY POSTULATE:
          Expanding after contraction should recover the original set.
          (belief_set − A) + A = belief_set (if A was the only removal)
        """
        
        remaining = [b for b in belief_set.beliefs if b not in to_remove]
        
        # Also remove beliefs that logically depend on removed beliefs
        # "If we no longer believe the DB is PostgreSQL, we can't believe
        #  that it supports PostgreSQL-specific JSONB operators."
        remaining = self._remove_dependents(remaining, to_remove)
        
        return BeliefSet(beliefs=remaining)
    
    def _find_minimal_contraction_set(self, belief_set, contradictions, new_belief):
        """Find the smallest set of beliefs whose removal resolves the contradiction.
        
        Use minimal inconsistent subset finding via transitive closure
        on the contradiction graph. BFS through contradiction relationships.
        """
        
        # Build contradiction graph: which beliefs contradict which?
        graph = defaultdict(set)
        for belief in belief_set.beliefs:
            for other in belief_set.beliefs:
                if belief != other and self._contradicts(belief, other):
                    graph[belief.id].add(other.id)
        
        # Find all beliefs involved in the contradiction with new_belief
        involved = set()
        queue = [new_belief]
        while queue:
            current = queue.pop(0)
            involved.add(current.id)
            for neighbor in graph.get(current.id, []):
                if neighbor not in involved:
                    queue.append(belief_set.get(neighbor))
        
        # Try to find the minimal subset to remove
        # Strategy: remove beliefs with lowest confidence first
        candidates = [b for b in belief_set.beliefs if b.id in involved]
        candidates.sort(key=lambda b: b.confidence)
        
        to_remove = []
        for candidate in candidates:
            if candidate.confidence < new_belief.confidence:
                to_remove.append(candidate)
        
        return to_remove
```

---

## 3. Contradiction Detection & Resolution

### 3.1 Detecting Contradictions

```python
class ConsistencyManager:
    """Detect and resolve contradictions in the belief network.
    
    Lyra implementation: lyra-beliefs/consistency_manager.py
    
    CONTRADICTION DETECTION:
      1. Keyword negation: "only PostgreSQL" vs "MongoDB is used"
         → Opposites: only/exclusively vs also/including, none vs some
      2. Semantic opposition: "deployments require approval" vs
         "deployments are automated without review"
      3. Numeric contradiction: "threshold is 100" vs "threshold is 50"
      4. Temporal contradiction: "system was migrated in 2024" vs
         "legacy system retired in 2023"
    """
    
    OPPOSITION_KEYWORDS = [
        ("only", "also", "including"),
        ("always", "sometimes", "never"),
        ("all", "some", "none"),
        ("must", "may", "must not"),
        ("required", "optional", "forbidden"),
    ]
    
    def find_contradictions(self, belief_set: BeliefSet,
                            new_belief: Belief = None) -> list[Contradiction]:
        """Find all contradictions within a belief set."""
        
        contradictions = []
        beliefs_to_check = belief_set.beliefs[:]
        if new_belief:
            beliefs_to_check.append(new_belief)
        
        for i, b1 in enumerate(beliefs_to_check):
            for b2 in beliefs_to_check[i+1:]:
                # Keyword negation check
                if self._keyword_negation(b1, b2):
                    contradictions.append(Contradiction(
                        belief_a=b1, belief_b=b2,
                        detection_method="keyword_negation",
                    ))
                    continue
                
                # Numeric contradiction
                if self._numeric_contradiction(b1, b2):
                    contradictions.append(Contradiction(
                        belief_a=b1, belief_b=b2,
                        detection_method="numeric",
                    ))
                    continue
                
                # Semantic opposition (domain-specific)
                if self._semantic_opposition(b1, b2):
                    contradictions.append(Contradiction(
                        belief_a=b1, belief_b=b2,
                        detection_method="semantic",
                    ))
        
        return contradictions
    
    def find_minimal_inconsistent_subset(self, belief_set: BeliefSet) -> list[Belief]:
        """Find the smallest subset of beliefs that is inconsistent.
        
        Algorithm: Build a contradiction graph. Find connected components.
        Each component is an inconsistent subset. Find the minimal one.
        """
        # Build contradiction graph
        graph = defaultdict(set)
        for b1 in belief_set.beliefs:
            for b2 in belief_set.beliefs:
                if b1 != b2 and self._contradicts(b1, b2):
                    graph[b1.id].add(b2.id)
        
        # BFS to find connected components of contradiction
        visited = set()
        components = []
        for belief in belief_set.beliefs:
            if belief.id not in visited and belief.id in graph:
                component = self._bfs_component(graph, belief.id)
                visited.update(component)
                if len(component) > 1:  # Only inconsistent if >1 member
                    components.append(component)
        
        # Return the smallest component (minimal inconsistent subset)
        if components:
            smallest_component = min(components, key=len)
            return [belief_set.get(bid) for bid in smallest_component]
        return []
```

### 3.2 Six Resolution Strategies

```python
RESOLUTION_STRATEGIES = {
    "confidence_comparison": {
        "rule": "Higher confidence belief wins. Lower confidence belief is demoted.",
        "applies_when": "One belief has significantly higher confidence.",
        "action": "demote_lower_confidence",
    },
    "evidence_weighting": {
        "rule": "Belief with more (and higher-quality) evidence wins.",
        "applies_when": "Clear difference in evidence quantity/quality.",
        "action": "demote_less_evidenced",
    },
    "source_trust": {
        "rule": "Belief from more reliable source wins.",
        "applies_when": "One source has proven reliability, other is unknown.",
        "action": "demote_unreliable_source",
    },
    "temporal_recency": {
        "rule": "Newer belief wins. The world changed; old belief is outdated.",
        "applies_when": "Beliefs have similar confidence but different ages.",
        "action": "archive_old_belief",
    },
    "domain_expert": {
        "rule": "Belief from domain expert source wins for domain-specific claims.",
        "applies_when": "One source specializes in the relevant domain.",
        "action": "demote_generalist_source",
    },
    "paraconsistent_accept": {
        "rule": "Accept both beliefs as potentially true (dialetheism). Flag for human.",
        "applies_when": "Neither belief can be confidently rejected.",
        "action": "flag_for_human_review",
    },
}
```

---

## 4. Knowledge Base with Provenance

```python
class KnowledgeBase:
    """Provenance-tracked knowledge with versioned snapshots.
    
    Lyra implementation: lyra-beliefs/knowledge_base.py
    
    EVERY FACT HAS:
      - truth_value: True, False, or Uncertain
      - verified: Has this been verified by a second source?
      - source: Where did this come from? (agent observation, human input, API, inference)
      - provenance_chain: Full chain of custody. "Agent-42 observed config file X at
        path Y during task Z. Verified by Agent-17 during audit on 2026-05-15."
      - version: KnowledgeBase supports versioned snapshots for rollback
    """
    
    def add_fact(self, fact: Fact) -> str:
        """Add a fact with full provenance tracking."""
        
        fact.provenance_chain = [
            ProvenanceStep(
                action="observed",
                agent_id=self.current_agent_id,
                timestamp=time.time(),
                source=fact.source,
                method=fact.observation_method,
                context=fact.context,
            )
        ]
        
        fact.fact_id = self._generate_id(fact)
        self.facts[fact.fact_id] = fact
        return fact.fact_id
    
    def verify_fact(self, fact_id: str, verifier_agent_id: str,
                    verification_method: str) -> Fact:
        """Second-source verification. Adds verification to provenance chain."""
        
        fact = self.facts[fact_id]
        
        fact.provenance_chain.append(ProvenanceStep(
            action="verified",
            agent_id=verifier_agent_id,
            timestamp=time.time(),
            method=verification_method,
            result="confirmed" if fact.truth_value else "contradicted",
        ))
        
        fact.verified = True
        fact.verification_count += 1
        fact.last_verified = time.time()
        
        return fact
    
    def snapshot(self) -> KnowledgeVersion:
        """Create a versioned snapshot of the entire knowledge base."""
        version = KnowledgeVersion(
            version_id=str(uuid4()),
            timestamp=time.time(),
            facts={k: copy.deepcopy(v) for k, v in self.facts.items()},
            rules=copy.deepcopy(self.rules),
            ontology=copy.deepcopy(self.ontology),
        )
        self.versions.append(version)
        return version
    
    def rollback(self, version_id: str):
        """Roll back to a previous knowledge version."""
        target = self.versions[version_id]
        self.facts = target.facts
        self.rules = target.rules
        self.ontology = target.ontology
```

---

## 5. Multi-Source Consensus

```python
class ConsensusBuilder:
    """Build consensus from multiple sources with reliability tracking.
    
    Lyra implementation: lyra-beliefs/belief_updater.py
    
    THE CONSENSUS PROBLEM:
      Source A (codebase analysis): "Auth uses JWT with RS256. Confidence: 0.90"
      Source B (documentation): "Auth uses JWT with HS256. Confidence: 0.70"
      Source C (deployment config): "Auth uses JWT with RS256. Confidence: 0.85"
      
      A and C agree. B disagrees but has lower confidence.
      → Consensus: RS256. Confidence: weighted average (0.88).
      → Flag B's documentation as potentially outdated.
    """
    
    def build_consensus(self, sources: list[EvidencePacket]) -> ConsensusResult:
        """Aggregate evidence from multiple sources into consensus."""
        
        # Group by claim (what is each source asserting?)
        claims = defaultdict(list)
        for source in sources:
            claims[source.normalized_claim].append(source)
        
        # For each claim cluster, compute aggregate confidence
        cluster_scores = {}
        for claim, packets in claims.items():
            # Weight by source reliability
            weighted_confidence = sum(
                p.confidence * p.source.reliability
                for p in packets
            ) / sum(p.source.reliability for p in packets)
            
            cluster_scores[claim] = {
                "confidence": weighted_confidence,
                "sources": len(packets),
                "reliability_weighted": True,
            }
        
        # Select the winning claim
        if len(cluster_scores) == 1:
            # All sources agree
            claim, score = list(cluster_scores.items())[0]
            return ConsensusResult(
                claim=claim,
                confidence=score["confidence"],
                agreement="full",
                source_count=len(sources),
            )
        else:
            # Sources disagree → majority or highest-confidence wins
            sorted_claims = sorted(cluster_scores.items(),
                                   key=lambda x: x[1]["confidence"], reverse=True)
            winner, score = sorted_claims[0]
            runner_up, runner_score = sorted_claims[1]
            
            agreement = "majority" if score["sources"] > runner_score["sources"] else "contested"
            
            return ConsensusResult(
                claim=winner,
                confidence=score["confidence"],
                agreement=agreement,
                dissenting_claims=[c for c, _ in sorted_claims[1:]],
                source_count=len(sources),
            )
```

---

## 6. The Belief-Skill Separation

```
THE BELIEF/SKILL SEPARATION (fundamental Lyra architectural principle):

  Belief = WHAT the agent knows.
  ├── "We use PostgreSQL as our primary database."
  ├── "Deployments require 2-of-3 approval before production."
  ├── "The payment service has 99.95% uptime SLA."
  └── Stored in: BeliefSystem, KnowledgeBase, with confidence and provenance.

  Skill = WHAT the agent knows how to DO.
  ├── "When I see a DB migration, I use gh-ost for zero-downtime."
  ├── "When I review a PR, I check for SQL injection first."
  ├── "When I deploy, I run the canary deployment playbook."
  └── Stored in: SkillRegistry, System I pattern index, ReasoningBank.

  WHY THE SEPARATION MATTERS:
  ├── Beliefs change as the world changes. Skills change as the agent improves.
  ├── Skills are procedural. Beliefs are declarative.
  ├── A skill that encodes "use PostgreSQL" breaks when the team adopts MongoDB.
  │   A belief that "we use PostgreSQL" gets revised with new evidence.
  ├── Separating them means: revise the belief, the skill adapts automatically
  │   because the skill queries the belief system, not hardcoded assumptions.
  └── This is the difference between "the agent learned" and "the agent
      was retrained."
```

---

## 7. Systems to Build

1. **Belief System Runtime** — Bayesian/Jeffrey/AGM belief update engine. Confidence tracking with full provenance chains. Belief set management with logical closure. Source reliability scoring and bias estimation.

2. **Consistency Manager Service** — Contradiction detection via keyword negation, numeric comparison, and semantic opposition. Minimal inconsistent subset finding via BFS on contradiction graph. Six configurable resolution strategies with automatic strategy selection.

3. **Knowledge Base with Provenance** — Fact ingestion with full provenance chains. Multi-source verification tracking. Versioned snapshots for rollback. Ontology hierarchy with parent/child/synonym traversal.

4. **Consensus Builder** — Multi-source evidence aggregation. Weighted confidence scoring by source reliability. Agreement classification (full/majority/contested/dissenting). Dissenting opinion preservation for future revision.

---

## References

- Lyra SOUL.md — Belief/Skill Separation (Operating Principle 4)
- Lyra ARCHITECTURE.md — Cognitive Belief System
- Lyra source: lyra-beliefs/belief_system.py — Bayesian/Jeffrey/AGM update engine
- Lyra source: lyra-beliefs/consistency_manager.py — Contradiction detection + 6 resolution strategies
- Lyra source: lyra-beliefs/knowledge_base.py — Provenance-tracked knowledge with versioned snapshots
- Lyra source: lyra-beliefs/belief_updater.py — Multi-source consensus building
- Lyra source: lyra-beliefs/inference_engine.py — Deduction, induction, abduction, default, analogical
- [AGM (1985)](https://www.jstor.org/stable/2274239) — "On the Logic of Theory Change"
- Chapter 358: Agent Memory Architecture at Scale — how beliefs relate to memory tiers
- Chapter 365: Agent Reasoning Architecture — how beliefs feed System I/II/III reasoning
