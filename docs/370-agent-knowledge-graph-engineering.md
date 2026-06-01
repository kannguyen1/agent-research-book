# 370 — Agent Knowledge Graph Engineering: Pre-Indexed KG with Dream Cycle Enrichment

**One-line definition.** Agent knowledge graph engineering is the discipline of building and maintaining structured, queryable knowledge representations that agents can traverse — with a full pipeline spanning entity extraction, relation labeling, community detection, graph navigation (BFS/DFS/shortest-path/random-walk), codebase pre-indexing for instant code-aware queries, RRF (Reciprocal Rank Fusion) for multi-signal retrieval, and a Dream Cycle for periodic graph enrichment and consistency maintenance — because a vector database of agent memories tells you "this is similar to that," but a knowledge graph tells you "this DEPENDS_ON that, this CAUSES that, and this is a SPECIALIZATION of that."

**Why this chapter exists.** Lyra's knowledge graph subsystem (lyra-knowledge-graph with 12 source files) represents the most comprehensive agent knowledge graph architecture in existence: GraphBuilder with 6 edge relation types, EntityExtractor with 8 entity kinds, RelationLabeler with confidence-calibrated edge labeling, CommunityDetector for graph clustering, NavigationEngine with 4 traversal strategies, PreIndexer for codebase-to-KG transformation, InverseSearchEngine for hypothesis-driven retrieval, RRFFusion for multi-signal fusion, and DreamCycle for periodic KG enrichment. This chapter deconstructs the architecture that turns raw agent observations into structured, navigable, and enriching knowledge.

---

## 1. The Vector Database Ceiling

### 1.1 Why Similarity Search Isn't Enough

```
THE VECTOR DATABASE LIMITATION:

  Vector DB: "Here are the 10 most semantically similar documents."
  
  Query: "What services depend on the payment service?"
  Vector result: Documents mentioning "payment service" and "dependency."
  Missing: The STRUCTURED relationship "order-service DEPENDS_ON payment-service."
  Missing: The TRANSITIVE closure: "checkout-service depends on order-service,
           which depends on payment-service. So checkout transitively depends
           on payment-service."
  Missing: The INVERSE query: "What does payment-service depend on?"
  
  Query: "What caused the latency spike at 14:32?"
  Vector result: Logs from 14:32 mentioning "latency" and "spike."
  Missing: The CAUSAL chain: latency spike ← DB migration ← schema change.
  Missing: Temporal ordering of events in the causal chain.

  Knowledge Graph: Structured nodes and edges with typed relationships.
  ├── order-service --[DEPENDS_ON]--> payment-service
  ├── payment-service --[DEPENDS_ON]--> database-cluster
  ├── schema-migration --[CAUSES]--> db-connection-pool-exhaustion
  ├── db-connection-pool-exhaustion --[CAUSES]--> latency-spike
  └── Query: "Find root cause of latency spike" → traverse CAUSES edges backward.
```

### 1.2 The KG Pipeline

```
┌──────────────────────────────────────────────────────────────────────┐
│              LYRA KNOWLEDGE GRAPH PIPELINE                              │
│                                                                       │
│  INGESTION                                                            │
│  ├── Agent observations (code analysis, test results, deployment logs)
│  ├── Human inputs (documentation, PR reviews, architectural decisions)
│  ├── External data (API docs, vendor specs, compliance requirements)
│  └── Codebase artifacts (source files, dependencies, configs)         │
│                                                                       │
│  PIPELINE STAGES                                                      │
│                                                                       │
│  1. ENTITY EXTRACTION                                                 │
│     ├── Entity kinds: PERSON, ORGANIZATION, LOCATION, CONCEPT,        │
│     │   EVENT, DOCUMENT, CODE_ARTIFACT, SERVICE                       │
│     ├── Named entity recognition + domain-specific extraction          │
│     └── Output: ExtractedEntity with type, span, confidence           │
│                                                                       │
│  2. RELATION LABELING                                                 │
│     ├── Edge types: RELATES_TO, CAUSES, DEPENDS_ON, CONTAINS,         │
│     │   PRECEDES, SPECIALIZES                                         │
│     ├── Confidence-calibrated: P(relation | entity_a, entity_b)       │
│     └── Output: LabeledEdge with relation type and confidence         │
│                                                                       │
│  3. GRAPH CONSTRUCTION                                                │
│     ├── Nodes = entities, Edges = labeled relations                  │
│     ├── Merge duplicate entities (co-reference resolution)            │
│     ├── Compute transitive closure for DEPENDS_ON, PRECEDES           │
│     └── Incremental: new observations add to existing graph           │
│                                                                       │
│  4. COMMUNITY DETECTION                                               │
│     ├── Louvain/Leiden community detection on the graph               │
│     ├── Communities ≈ domains (payment, auth, infra, data, ...)       │
│     └── Cross-community edges = integration points, coupling metrics  │
│                                                                       │
│  5. GRAPH NAVIGATION                                                  │
│     ├── BFS: Find all entities within N hops                          │
│     ├── DFS: Deep exploration of a single path                       │
│     ├── SHORTEST_PATH: Find the shortest causal/dependency chain     │
│     └── RANDOM_WALK: Serendipitous discovery of related concepts     │
│                                                                       │
│  6. DREAM CYCLE (periodic)                                            │
│     ├── Consolidate related entities (merge similar nodes)            │
│     ├── Infer missing edges (transitive, symmetric, compositional)    │
│     ├── Prune stale nodes/edges (not accessed in 90 days)            │
│     └── Enrich with external knowledge (API docs, package registries) │
│                                                                       │
│  7. RETRIEVAL (RRF Fusion)                                            │
│     ├── BM25 (keyword) + Vector (semantic) + Graph (structural)       │
│     ├── RRF: merge ranked lists, keep consensus results               │
│     └── Output: Ranked results with evidence from all 3 signals       │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. Entity Extraction & Relation Labeling

### 2.1 The Extraction Pipeline

```python
class EntityExtractor:
    """Extract typed entities from raw agent observations.
    
    Lyra implementation: lyra-knowledge-graph/entity_extractor.py
    
    ENTITY TYPES:
      SERVICE: Microservices, APIs, databases
      CODE_ARTIFACT: Files, classes, functions, modules
      CONCEPT: Technical concepts, patterns, protocols
      EVENT: Deployments, incidents, migrations, releases
      PERSON: Engineers, team members, code owners
      ORGANIZATION: Teams, squads, external vendors
      DOCUMENT: READMEs, ADRs, runbooks, compliance docs
      LOCATION: Regions, availability zones, data centers
    """
    
    ENTITY_KIND = [
        "PERSON", "ORGANIZATION", "LOCATION", "CONCEPT",
        "EVENT", "DOCUMENT", "CODE_ARTIFACT", "SERVICE",
    ]
    
    def extract(self, text: str, context: dict) -> list[ExtractedEntity]:
        """Extract all entities from a text observation."""
        
        entities = []
        
        # 1. Named entity recognition (standard NER)
        for entity in self.ner_pipeline(text):
            entities.append(ExtractedEntity(
                text=entity.text,
                kind=self._map_ner_to_kind(entity.label),
                span=(entity.start, entity.end),
                confidence=entity.score,
                source="ner",
            ))
        
        # 2. Domain-specific extraction (regex + heuristics)
        # Service names: "payment-service", "auth-api", "db-cluster-prod"
        for match in re.finditer(r'\b([a-z]+-[a-z]+(?:-[a-z]+)?)\b', text):
            entities.append(ExtractedEntity(
                text=match.group(1),
                kind="SERVICE",
                span=match.span(),
                confidence=0.85,
                source="domain_pattern",
            ))
        
        # 3. Code artifact extraction: paths, file references
        for match in re.finditer(r'(?:src|lib|pkg)/[\w/]+\.\w+', text):
            entities.append(ExtractedEntity(
                text=match.group(0),
                kind="CODE_ARTIFACT",
                span=match.span(),
                confidence=0.90,
                source="code_pattern",
            ))
        
        # 4. Merge overlapping entities (keep higher confidence)
        return self._merge_overlapping(entities)
```

### 2.2 Relation Labeling

```python
class RelationLabeler:
    """Label relationships between extracted entities.
    
    Lyra implementation: lyra-knowledge-graph/relation_labeler.py
    
    RELATION TYPES:
      DEPENDS_ON: Service A imports/calls/requires Service B
      CAUSES: Event A triggered Event B
      CONTAINS: File A contains Function B
      PRECEDES: Event A happened before Event B (temporal)
      SPECIALIZES: Class A extends/implements Interface B
      RELATES_TO: General association (fallback)
    """
    
    def label(self, entity_a: ExtractedEntity, entity_b: ExtractedEntity,
              context: str) -> LabeledEdge:
        """Determine the relationship type between two entities."""
        
        # Extract the sentence/phrase containing both entities
        span = context[max(0, min(entity_a.span[0], entity_b.span[0]) - 50):
                       max(entity_a.span[1], entity_b.span[1]) + 50]
        
        # Keyword-based relation classification
        relation_scores = {}
        
        # DEPENDS_ON signals
        depends_keywords = ["depends on", "imports", "calls", "requires",
                           "uses", "needs", "relies on"]
        for kw in depends_keywords:
            if kw in span.lower():
                relation_scores["DEPENDS_ON"] = relation_scores.get("DEPENDS_ON", 0) + 0.25
        
        # CAUSES signals
        causes_keywords = ["causes", "triggers", "results in", "leads to",
                          "due to", "because of", "caused by"]
        for kw in causes_keywords:
            if kw in span.lower():
                relation_scores["CAUSES"] = relation_scores.get("CAUSES", 0) + 0.25
        
        # CONTAINS signals
        contains_keywords = ["contains", "includes", "has", "comprises",
                            "consists of", "is part of"]
        for kw in contains_keywords:
            if kw in span.lower():
                relation_scores["CONTAINS"] = relation_scores.get("CONTAINS", 0) + 0.25
        
        # PRECEDES signals (temporal ordering)
        precedes_keywords = ["before", "after", "followed by", "precedes",
                            "prior to", "subsequent to", "then"]
        for kw in precedes_keywords:
            if kw in span.lower():
                relation_scores["PRECEDES"] = relation_scores.get("PRECEDES", 0) + 0.25
        
        # Select highest-scoring relation
        if relation_scores:
            best_relation = max(relation_scores, key=relation_scores.get)
            confidence = min(relation_scores[best_relation], 0.95)
        else:
            best_relation = "RELATES_TO"
            confidence = 0.50
        
        return LabeledEdge(
            source=entity_a,
            target=entity_b,
            relation=best_relation,
            confidence=confidence,
        )
```

---

## 3. Codebase Pre-Indexing

### 3.1 From Code to Knowledge Graph

```python
class PreIndexer:
    """Transform a codebase into a pre-indexed knowledge graph.
    
    Lyra implementation: lyra-knowledge-graph/pre_indexer.py
    
    WHY PRE-INDEX:
      Instead of the agent reading 50 files per query, the PreIndexer
      builds a KG of symbols, dependencies, and structure once.
      Agent queries become graph traversals, not file scans.
      
      BEFORE: Agent reads 50 files × 500 lines = 25,000 tokens per query.
      AFTER: Agent queries KG → 2-5 nodes with summaries = 500 tokens.
      → 50× context savings on codebase queries.
    """
    
    def index(self, codebase_path: Path) -> KnowledgeGraph:
        """Pre-index an entire codebase into a knowledge graph."""
        
        kg = KnowledgeGraph()
        
        for file_path in codebase_path.rglob("*.py"):
            # 1. Parse file → extract symbols
            symbols = self._extract_symbols(file_path)
            
            # 2. Create FILE node
            file_node = kg.add_node(
                NodeType.FILE,
                name=str(file_path.relative_to(codebase_path)),
                metadata={"lines": self._count_lines(file_path)},
            )
            
            # 3. For each symbol, create SYMBOL node + CONTAINS edge
            for sym in symbols:
                sym_node = kg.add_node(
                    NodeType.SYMBOL,
                    name=sym.name,
                    kind=sym.kind,  # function, class, method, variable
                    metadata={"line": sym.line, "doc": sym.docstring},
                )
                kg.add_edge(file_node, sym_node, EdgeRelation.CONTAINS)
            
            # 4. Extract imports → DEPENDS_ON edges
            for imp in self._extract_imports(file_path):
                if imp in kg.symbol_index:
                    kg.add_edge(file_node, kg.symbol_index[imp],
                               EdgeRelation.DEPENDS_ON)
        
        # 5. Compute transitive dependencies
        kg.compute_transitive_closure(EdgeRelation.DEPENDS_ON)
        
        return kg
    
    def query_dependencies(self, kg: KnowledgeGraph,
                           symbol: str) -> DependencyReport:
        """Query: 'What does this symbol depend on, transitively?'"""
        
        node = kg.find_symbol(symbol)
        if not node:
            return DependencyReport(symbol=symbol, found=False)
        
        # BFS from symbol along DEPENDS_ON edges
        direct_deps = kg.get_neighbors(node, EdgeRelation.DEPENDS_ON)
        transitive_deps = kg.transitive_closure.get(node.id, set())
        
        return DependencyReport(
            symbol=symbol,
            direct_dependencies=len(direct_deps),
            transitive_dependencies=len(transitive_deps),
            dependency_graph=kg.subgraph([node] + list(transitive_deps)),
        )
```

---

## 4. Graph Navigation & Dream Cycle

### 4.1 Four Traversal Strategies

```python
class NavigationEngine:
    """Navigate the knowledge graph with configurable strategies.
    
    Lyra implementation: lyra-knowledge-graph/navigation_engine.py
    """
    
    TRAVERSAL_STRATEGY = ["BFS", "DFS", "SHORTEST_PATH", "RANDOM_WALK"]
    
    def navigate(self, kg: KnowledgeGraph, start_node: str,
                 strategy: str, max_hops: int = 5) -> list[Node]:
        """Navigate the graph from start_node using the given strategy."""
        
        if strategy == "BFS":
            # Breadth-first: find all related entities within N hops
            # Use case: "Show me everything related to the payment service."
            return self._bfs(kg, start_node, max_hops)
        
        elif strategy == "DFS":
            # Depth-first: follow one path deeply
            # Use case: "Trace the full dependency chain of this import."
            return self._dfs(kg, start_node, max_hops)
        
        elif strategy == "SHORTEST_PATH":
            # Find the shortest path between two concepts
            # Use case: "How does the frontend depend on the database?"
            return self._shortest_path(kg, start_node, self.target_node)
        
        elif strategy == "RANDOM_WALK":
            # Random walk for serendipitous discovery
            # Use case: "What else should I know about that I haven't asked?"
            return self._random_walk(kg, start_node, steps=max_hops)
```

### 4.2 Dream Cycle: Periodic KG Enrichment

```python
class KGDreamCycle:
    """Periodic knowledge graph enrichment and maintenance.
    
    Lyra implementation: lyra-knowledge-graph/dream_cycle.py
    
    Inspired by the hippocampal replay during sleep, the Dream Cycle
    runs periodically (daily/weekly) to:
      1. CONSOLIDATE: Merge duplicate/similar entities
      2. INFER: Deduce missing edges from existing structure
      3. PRUNE: Remove stale nodes and edges
      4. ENRICH: Pull in external knowledge sources
    """
    
    def run(self, kg: KnowledgeGraph) -> DreamReport:
        """Execute a full dream cycle."""
        
        report = DreamReport()
        
        # 1. CONSOLIDATE: Merge similar entities
        # "payment-service", "payment_svc", "payment-api" → same entity
        merges = self._find_duplicates(kg)
        for entity_a, entity_b in merges:
            kg.merge(entity_a, entity_b)
        report.entities_merged = len(merges)
        
        # 2. INFER: Deduce missing edges
        # If A DEPENDS_ON B and B DEPENDS_ON C → A transitively DEPENDS_ON C
        new_edges = self._infer_edges(kg)
        for edge in new_edges:
            kg.add_edge(edge.source, edge.target, edge.relation,
                       confidence=edge.confidence * 0.85,  # Inferred edges get 0.85× confidence
                       inferred=True)
        report.edges_inferred = len(new_edges)
        
        # 3. PRUNE: Remove stale nodes/edges
        # Nodes not accessed in 90 days, edges with confidence < 0.3
        pruned = kg.prune(
            node_max_age_days=90,
            edge_min_confidence=0.3,
        )
        report.nodes_pruned = pruned["nodes"]
        report.edges_pruned = pruned["edges"]
        
        # 4. ENRICH: Pull in external sources
        # Package registries, API docs, vendor changelogs
        enrichments = self._enrich_external(kg)
        report.external_enrichments = len(enrichments)
        
        return report
```

---

## 5. RRF Fusion: Multi-Signal Retrieval

```python
class RRFFusion:
    """Reciprocal Rank Fusion for multi-signal retrieval.
    
    Lyra implementation: lyra-knowledge-graph/rrf_fusion.py
    
    THE PROBLEM:
      BM25 captures keyword matches. Vector search captures semantics.
      Graph traversal captures structure. Each signal is partial.
      
    THE SOLUTION:
      RRF merges ranked lists from multiple retrieval signals.
      Documents that rank highly in MULTIPLE signals get boosted.
      Documents that rank highly in only ONE signal get demoted.
      
      RRF_score(d) = Σ 1/(k + rank_s(d))  for each signal s
      where k = 60 (standard, reduces impact of high rankings).
    """
    
    def fuse(self, bm25_results: list, vector_results: list,
             graph_results: list, k: int = 60) -> list:
        """Fuse three retrieval signals into a single ranked list."""
        
        scores = defaultdict(float)
        
        # BM25 signal
        for rank, result in enumerate(bm25_results):
            scores[result.id] += 1.0 / (k + rank + 1)
        
        # Vector similarity signal
        for rank, result in enumerate(vector_results):
            scores[result.id] += 1.0 / (k + rank + 1)
        
        # Graph structural signal
        for rank, result in enumerate(graph_results):
            scores[result.id] += 1.0 / (k + rank + 1)
        
        # Sort by fused score (descending)
        ranked = sorted(scores.items(), key=lambda x: x[1], reverse=True)
        
        # Calculate agreement: how many signals agreed on each result?
        all_lists = [
            {r.id for r in bm25_results},
            {r.id for r in vector_results},
            {r.id for r in graph_results},
        ]
        
        results = []
        for doc_id, score in ranked:
            signal_count = sum(1 for s in all_lists if doc_id in s)
            results.append(FusedResult(
                id=doc_id,
                rrf_score=score,
                signal_agreement=signal_count,
                consensus=(signal_count >= 2),  # 2+ signals agree
            ))
        
        return results
```

---

## 6. Inverse Search: Hypothesis-Driven Retrieval

```python
class InverseSearchEngine:
    """Test hypotheses by searching for evidence FOR and AGAINST.
    
    Lyra implementation: lyra-knowledge-graph/inverse_search_engine.py
    
    THE INSIGHT:
      Normal search: "Show me documents about X."
      Inverse search: "If X were true, what evidence should exist?"
      
      Hypothesis: "The payment service was the root cause of the outage."
      Inverse search: "Find evidence that the payment service changed
        within 1 hour of the outage AND that its error rate increased."
      
      This is how scientists test hypotheses — and how agents should too.
    """
    
    def test_hypothesis(self, kg: KnowledgeGraph,
                        hypothesis: str) -> HypothesisResult:
        """Search for evidence supporting and refuting a hypothesis."""
        
        # Decompose hypothesis into testable predictions
        predictions = self._decompose(hypothesis)
        # "payment service caused outage" →
        #   P1: "payment service changed <1hr before outage"
        #   P2: "payment service error rate increased at outage time"
        #   P3: "other services depending on payment also degraded"
        
        evidence_for = []
        evidence_against = []
        
        for prediction in predictions:
            # Search knowledge graph for evidence matching prediction
            matches = self._search_kg(kg, prediction)
            
            if matches:
                evidence_for.extend(matches)
            else:
                # Absence of expected evidence is evidence AGAINST
                evidence_against.append({
                    "prediction": prediction,
                    "result": "no_evidence_found",
                    "weight": prediction.expected_confidence,
                })
        
        # Score the hypothesis
        supporting_weight = sum(e.confidence for e in evidence_for)
        refuting_weight = sum(e["weight"] for e in evidence_against)
        
        hypothesis_score = supporting_weight / (supporting_weight + refuting_weight + 1e-8)
        
        return HypothesisResult(
            hypothesis=hypothesis,
            score=hypothesis_score,
            evidence_for=evidence_for,
            evidence_against=evidence_against,
            verdict="supported" if hypothesis_score > 0.7 else
                    "refuted" if hypothesis_score < 0.3 else
                    "inconclusive",
        )
```

---

## 7. Systems to Build

1. **KG Ingestion Pipeline** — Entity extractor with 8 entity types, relation labeler with 6 edge types and confidence calibration, duplicate entity merging, incremental update support.

2. **Codebase Pre-Indexer** — AST-based symbol extraction, import/dependency mapping, transitive closure computation, dependency impact analysis.

3. **Graph Navigation Service** — BFS, DFS, shortest-path, and random-walk traversal strategies. Path explanation ("payment-service → order-service → checkout-service" not just node IDs).

4. **Dream Cycle Scheduler** — Periodic KG enrichment: entity consolidation, edge inference (transitive, symmetric, compositional), stale node/edge pruning, external knowledge enrichment.

5. **RRF Retrieval Service** — Multi-signal fusion (BM25 + Vector + Graph), consensus scoring, signal agreement reporting. Configurable signal weights per use case.

6. **Inverse Search Engine** — Hypothesis decomposition into testable predictions, evidence-for/evidence-against search, hypothesis scoring and verdict.

---

## References

- Lyra ARCHITECTURE.md — Knowledge Graph: Pre-Indexed KG, Entity Extraction, RRF Fusion, Dream Cycle
- Lyra source: lyra-knowledge-graph/graph_builder.py — Graph construction with 6 edge types
- Lyra source: lyra-knowledge-graph/entity_extractor.py — Entity extraction with 8 entity kinds
- Lyra source: lyra-knowledge-graph/relation_labeler.py — Relation labeling with confidence
- Lyra source: lyra-knowledge-graph/pre_indexer.py — Codebase pre-indexing
- Lyra source: lyra-knowledge-graph/navigation_engine.py — 4 graph traversal strategies
- Lyra source: lyra-knowledge-graph/dream_cycle.py — Periodic KG enrichment
- Lyra source: lyra-knowledge-graph/rrf_fusion.py — RRF multi-signal retrieval fusion
- Lyra source: lyra-knowledge-graph/inverse_search_engine.py — Hypothesis-driven retrieval
- Chapter 358: Agent Memory Architecture at Scale — memory tiers feed the KG
- Chapter 367: Agent Cognitive Architecture — beliefs vs structured knowledge
- Chapter 369: Agent Causal Reasoning — how CAUSES edges are discovered and verified
