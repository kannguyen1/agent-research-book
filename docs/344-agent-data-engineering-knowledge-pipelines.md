# 344 — Agent Data Engineering & Knowledge Pipelines: Fueling the Agent Brain

**One-line definition.** Agent data engineering is the discipline of building the pipelines that ingest, clean, structure, embed, index, and serve the data that agents need to reason, retrieve, and act — because an agent with bad data is like a brilliant analyst locked in an empty room: all intelligence, nothing to work with.

**Why this chapter exists.** Every production agent depends on data: knowledge bases for RAG, vector stores for semantic memory, knowledge graphs for entity relationships, and structured databases for tool queries. A Principal must design the data infrastructure that makes agents knowledgeable, accurate, and grounded in facts — not just good at reasoning.

---

## 1. The Agent Data Stack

### 1.1 The Five Data Layers

```
┌─────────────────────────────────────────────────────────────────┐
│                     AGENT DATA STACK                               │
│                                                                   │
│  LAYER 5: KNOWLEDGE GRAPH (entities + relationships)             │
│  Supplier → has_contract → Contract → contains → Clause          │
│  "Who is Supplier X's primary contact for contract Y?"           │
│                                                                   │
│  LAYER 4: SEMANTIC MEMORY (vector embeddings)                    │
│  "What do we know about supplier risk mitigation strategies?"    │
│                                                                   │
│  LAYER 3: STRUCTURED DATA (databases, APIs)                      │
│  Supplier table, Purchase Orders, Risk Scores. Tool-accessible.  │
│                                                                   │
│  LAYER 2: DOCUMENT STORE (raw documents, chunked and indexed)    │
│  PDFs, contracts, emails, wiki pages. Searchable.                │
│                                                                   │
│  LAYER 1: EVENT STREAM (real-time data)                          │
│  New purchase order created. Supplier delivery delayed.          │
│  Price change detected. Agent reacts in real-time.               │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Data Flow Through an Agent Task

```
TASK: "Analyze supplier risk in APAC and recommend mitigations"

1. AGENT PLANS: "I need supplier data, risk scores, and mitigation strategies"
   
2. QUERIES STRUCTURED DATA (via tools):
   search_procurement_db("APAC suppliers") 
   → PostgreSQL → 23 supplier records
   
3. QUERIES SEMANTIC MEMORY (via RAG):
   "What are best practices for supplier risk mitigation?"
   → Vector search (Pinecone/pgvector) → Top 5 relevant documents
   
4. TRAVERSES KNOWLEDGE GRAPH:
   "For high-risk suppliers, what contracts are active?"
   → Neo4j/ArangoDB → Supplier → Contract → Terms path
   
5. REACTS TO EVENTS:
   "Supplier X just had a delivery delay" (Kafka event)
   → Agent updates analysis in real-time
   
6. PRODUCES STRUCTURED OUTPUT:
   Report with cited sources from all data layers
```

---

## 2. Building the Knowledge Pipeline

### 2.1 The Ingestion Pipeline

```python
class KnowledgePipeline:
    """Ingest, process, and index documents for agent consumption."""
    
    def __init__(
        self,
        chunker: "DocumentChunker",
        embedder: "EmbeddingService",
        vector_store: "VectorStore",
        kg_writer: "KnowledgeGraphWriter",
    ):
        self.chunker = chunker
        self.embedder = embedder
        self.vector_store = vector_store
        self.kg_writer = kg_writer
    
    async def ingest(self, document: "Document") -> "IngestionReport":
        """Full ingestion pipeline for one document."""
        
        # Step 1: Extract text and metadata
        text, metadata = await self._extract(document)
        
        # Step 2: Chunk intelligently
        chunks = self.chunker.chunk(text, metadata)
        
        # Step 3: Generate embeddings
        embeddings = await self.embedder.embed_batch(
            [chunk.text for chunk in chunks]
        )
        
        # Step 4: Store in vector DB
        await self.vector_store.upsert(chunks, embeddings)
        
        # Step 5: Extract entities and relationships for knowledge graph
        entities, relations = await self._extract_entities(text)
        await self.kg_writer.upsert(entities, relations)
        
        return IngestionReport(
            document_id=document.id,
            chunks_created=len(chunks),
            entities_extracted=len(entities),
            relations_extracted=len(relations),
        )
    
    async def _extract_entities(self, text: str) -> tuple[list, list]:
        """Use LLM to extract named entities and their relationships."""
        prompt = f"""Extract all named entities and relationships from this text.
Focus on: suppliers, contracts, people, organizations, products, dates, amounts.

For each entity, provide: name, type, properties.
For each relationship: subject, predicate, object.

Text: {text[:5000]}

Return JSON."""
        # Call Haiku for cost-efficient extraction
        response = await call_llm("claude-haiku-4-5", prompt)
        data = json.loads(response)
        return data["entities"], data["relationships"]
```

### 2.2 Intelligent Chunking Strategies

```python
class DocumentChunker:
    """Chunk documents for optimal retrieval. Not all chunking is equal."""
    
    def __init__(
        self,
        strategy: str = "semantic",  # fixed | sentence | semantic | recursive
        chunk_size: int = 512,        # tokens per chunk
        overlap: int = 64,            # token overlap between chunks
    ):
        self.strategy = strategy
        self.chunk_size = chunk_size
        self.overlap = overlap
    
    def chunk(self, text: str, metadata: dict) -> list["Chunk"]:
        if self.strategy == "fixed":
            return self._fixed_chunk(text, metadata)
        elif self.strategy == "sentence":
            return self._sentence_chunk(text, metadata)
        elif self.strategy == "semantic":
            return self._semantic_chunk(text, metadata)
        elif self.strategy == "recursive":
            return self._recursive_chunk(text, metadata)
    
    def _semantic_chunk(self, text: str, metadata: dict) -> list["Chunk"]:
        """Chunk by semantic boundaries (paragraphs, sections, topics)."""
        # Use LLM to identify natural break points
        # "Chunk 1: Introduction and background"
        # "Chunk 2: Risk assessment methodology"
        # "Chunk 3: Supplier analysis results"
        # Better retrieval quality than fixed-size chunking.
        pass
    
    def _recursive_chunk(self, text: str, metadata: dict) -> list["Chunk"]:
        """Try to split by section, then paragraph, then sentence, then fixed."""
        separators = ["\n## ", "\n### ", "\n\n", "\n", ". ", " "]
        
        for sep in separators:
            if sep in text:
                sections = text.split(sep)
                if all(len(s) <= self.chunk_size * 1.3 for s in sections):
                    return [
                        Chunk(text=s, metadata={**metadata, "chunk_strategy": "recursive"})
                        for s in sections
                    ]
        
        # Fallback: fixed-size chunks
        return self._fixed_chunk(text, metadata)


@dataclass
class Chunk:
    text: str
    metadata: dict
    embedding: list[float] | None = None
```

### 2.3 The Chunking Strategy Matrix

```
STRATEGY      | RETRIEVAL QUALITY | COST  | BEST FOR
--------------|-------------------|-------|------------------
Fixed 512     | Medium            | Free  | Simple docs, initial setup
Sentence      | Medium-High       | Free  | Q&A over structured docs
Semantic      | High              | $$    | Complex, mixed-topic docs
Recursive     | High              | Free  | Hierarchical docs (markdown)
Agentic       | Highest           | $$$   | Critical knowledge (LLM decides
              |                   |       | optimal chunk boundaries)

HYBRID APPROACH (recommended):
├── Use Recursive for most documents (free, high quality)
├── Use Semantic for mission-critical knowledge bases
├── Add metadata to every chunk: source, date, author, category, confidence
└── Include the document title and section header in every chunk
    (so the LLM knows where this chunk came from)
```

---

## 3. Knowledge Graph Engineering for Agents

### 3.1 Why Agents Need Knowledge Graphs

```
VECTOR SEARCH IS GOOD FOR: "Find documents about supplier risk"
KNOWLEDGE GRAPH IS GOOD FOR: "Which suppliers have active contracts
  containing penalty clauses, where the supplier has missed 3+
  deliveries in the last quarter, and the contract value exceeds $1M?"

WHY:
├── Vector search: semantic similarity. "What's related to X?"
├── Knowledge graph: structured relationships. "What is connected to X through path Y?"
├── Vector search: fuzzy matching. Good for exploration.
└── Knowledge graph: precise traversal. Good for complex, multi-hop queries.

THEY COMPLEMENT:
  1. Vector search finds relevant documents
  2. Knowledge graph extracts entities from those documents
  3. Agent traverses the graph to answer multi-hop questions
  4. Vector search retrieves evidence to cite
```

### 3.2 Building the Graph from Unstructured Data

```python
class KnowledgeGraphBuilder:
    """Build and maintain a knowledge graph from agent interactions and documents."""
    
    def __init__(self, graph_db: "GraphDatabase"):
        self.graph = graph_db
    
    async def extract_and_index(
        self,
        document: str,
        source: str,
    ) -> list[dict]:
        """Extract entities and relationships from a document."""
        
        extraction_prompt = f"""Extract a knowledge graph from this document.
Return nodes (entities) and edges (relationships).

Node types: Supplier, Contract, Person, Organization, Product, Location, Date, Amount
Edge types: HAS_CONTRACT, EMPLOYS, SUPPLIES, LOCATED_IN, SIGNED_ON, VALUED_AT

For each node: id, type, properties {{name, ...}}
For each edge: source_id, target_id, type, properties {{confidence, evidence}}

Document: {document[:8000]}
Source: {source}

Return JSON."""
        
        response = await call_llm("claude-haiku-4-5", extraction_prompt)
        graph_data = json.loads(response)
        
        # Write to graph database
        await self.graph.upsert_nodes(graph_data["nodes"])
        await self.graph.upsert_edges(graph_data["edges"])
        
        return graph_data
    
    async def query_multi_hop(
        self,
        start_entity: str,
        relationship_path: list[str],
    ) -> list[dict]:
        """Multi-hop graph traversal. "Supplier → Contract → Signatory → Department"."""
        
        # Cypher query for Neo4j (or AQL for ArangoDB)
        query = f"""
        MATCH path = (s:Supplier {{name: $start}})
                     -[:{']->()-[:'.join(relationship_path)}]->
                     (end)
        RETURN path, end
        LIMIT 50
        """
        return await self.graph.run(query, {"start": start_entity})
```

---

## 4. Real-Time Data for Agents

### 4.1 Event-Driven Agent Architecture

```
EVENT SOURCE                 AGENT ACTION
─────────────────────────────┬──────────────────────────────────
Supplier delivery delayed    │ Agent: "⚠️ Supplier X missed
(Kafka: procurement.events)  │  delivery. Updating risk score.
                             │  Re-analyzing affected POs."
                             │
New purchase order created   │ Agent: "📋 New PO-9921 for $12,340.
(Kafka: procurement.events)  │  Checking supplier risk before
                             │  flagging for review."
                             │
Market price changes         │ Agent: "📈 Raw material prices +8%.
(Kafka: market.events)       │  Re-forecasting Q3 costs."
                             │
Contract renewal approaching │ Agent: "📅 Supplier X contract
(Cron: daily check)          │  expires in 30 days. Gathering
                             │  renewal analysis."
                             │
Human approves agent action  │ Agent: "✅ Approval received.
(Internal: approval.events)  │  Executing action."
```

### 4.2 The Event-to-Agent Bridge

```python
class EventDrivenAgent:
    """Agent that reacts to events in real-time."""
    
    def __init__(
        self,
        agent: "Agent",
        event_bus: "EventBus",
        subscriptions: list[str],
    ):
        self.agent = agent
        self.event_bus = event_bus
        self.subscriptions = subscriptions
    
    async def start(self):
        """Start listening for events."""
        for topic in self.subscriptions:
            await self.event_bus.subscribe(topic, self._handle_event)
    
    async def _handle_event(self, event: "Event"):
        """React to an event by triggering an agent task."""
        
        # Filter: only react to relevant events
        if not self._is_relevant(event):
            return
        
        # Prioritize: high-severity events first
        priority = self._compute_priority(event)
        
        # Formulate a task for the agent
        task = self._event_to_task(event)
        
        # Submit to agent
        await self.agent.run(task, priority=priority)
    
    def _event_to_task(self, event: "Event") -> str:
        """Convert an event into a natural language task for the agent."""
        
        templates = {
            "supplier.delivery_delayed": (
                "Supplier {supplier_name} just had a delivery delayed by "
                "{delay_days} days for purchase order {po_id}. "
                "Re-assess this supplier's risk score and check if any "
                "other active POs with this supplier are at risk."
            ),
            "po.created": (
                "New purchase order {po_id} created for ${amount} with "
                "supplier {supplier_name}. Check this supplier's risk "
                "score and flag for review if risk > 7.0."
            ),
            "contract.expiring": (
                "Contract {contract_id} with supplier {supplier_name} "
                "expires in 30 days. Value: ${value}. Gather performance "
                "data and prepare renewal analysis."
            ),
        }
        
        template = templates.get(event.type, "New event: {event.data}")
        return template.format(**event.data)
```

---

## 5. Data Quality for Agents

### 5.1 The Garbage-In-Garbage-Out Problem

```
AGENTS AMPLIFY DATA QUALITY ISSUES:

Bad data → human analyst: "This looks wrong."
  Human applies judgment, seeks alternative sources, flags issue.

Bad data → agent: "Based on the data, Supplier X revenue is $4.2B."
  Agent uses bad data confidently. Cites it. Builds analysis on it.
  Other agents read this analysis. Bad data propagates.

DATA QUALITY GATES FOR AGENTS:
├── Freshness check: When was this data last updated? Flag if stale.
├── Completeness check: Are required fields present? Flag if missing.
├── Consistency check: Does this contradict other data sources? Flag.
├── Range check: Is this value within expected bounds? Flag if outlier.
├── Provenance check: Where did this data come from? Flag if untrusted.
└── Agent confidence: Scale confidence by data quality score.
```

### 5.2 The Data Quality Scoring System

```python
@dataclass
class DataQualityScore:
    """Attach quality metadata to every piece of data agents consume."""
    
    source_reliability: float   # 0.0-1.0. How trusted is the source?
    freshness: str              # "real-time" | "1 hour" | "1 day" | "1 week" | ">1 month"
    completeness: float         # 0.0-1.0. What % of expected fields are present?
    consistency: float          # 0.0-1.0. Agreement with other sources?
    
    @property
    def overall(self) -> float:
        """Overall quality score. Agents should calibrate confidence by this."""
        freshness_score = {
            "real-time": 1.0, "1 hour": 0.95, "1 day": 0.85,
            "1 week": 0.70, ">1 month": 0.40,
        }
        return (
            0.30 * self.source_reliability +
            0.25 * freshness_score.get(self.freshness, 0.5) +
            0.25 * self.completeness +
            0.20 * self.consistency
        )
    
    def to_agent_context(self) -> str:
        """Format quality info for the agent's context."""
        if self.overall > 0.85:
            return "Data quality: HIGH — reliable for analysis and recommendations."
        elif self.overall > 0.60:
            return "Data quality: MEDIUM — use for analysis but verify key claims."
        else:
            return "Data quality: LOW — use with caution. Cite uncertainty."


class DataQualityAnnotator:
    """Annotate all data served to agents with quality metadata."""
    
    def annotate(self, data: dict, source: str) -> dict:
        quality = self._assess_quality(data, source)
        return {
            **data,
            "_quality": {
                "score": quality.overall,
                "freshness": quality.freshness,
                "completeness": quality.completeness,
                "context": quality.to_agent_context(),
            }
        }
```

---

## 6. Systems to Build

1. **Knowledge Ingestion Pipeline** — A system that continuously ingests documents (PDFs, wikis, emails, contracts), intelligently chunks them, generates embeddings, indexes into vector store, and extracts entities for the knowledge graph. Runs on a schedule or triggered by events.

2. **Knowledge Graph Service** — A queryable graph database (Neo4j/ArangoDB) populated by LLM extraction from documents. Supports multi-hop traversal queries. Agents use this for complex relational questions.

3. **Real-Time Event Bridge** — A service that subscribes to Kafka/PubSub event streams and converts relevant events into agent tasks. Includes filtering, prioritization, and deduplication.

4. **Data Quality Annotator** — A middleware layer that annotates all data served to agents with quality scores (freshness, completeness, consistency, provenance). Agents use quality scores to calibrate confidence.

---

## References

- Chapter 25: Agentic RAG — retrieval with self-critique and re-query
- Chapter 128-134: Knowledge Graphs, RAG, Vector Stores (7 chapters)
- Chapter 136: Multimodal RAG
- Chapter 181: Mem0 Deep Dive
- Chapter 313-316: Memory Research 2026 Master Syntheses
- [Neo4j](https://neo4j.com) — graph database for knowledge graphs
- [Pinecone](https://pinecone.io) — vector database for semantic search
- [Apache Kafka](https://kafka.apache.org) — event streaming platform
