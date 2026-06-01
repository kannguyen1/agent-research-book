# 25 — Agentic RAG with Self-Critique

**Definition.** Agentic RAG transforms retrieval-augmented generation from a fixed pipeline ("retrieve once, generate once") into a dynamic loop where the agent decides whether to retrieve, what to retrieve, which source to use, when to re-query, and when enough evidence has been gathered. Self-critique layers add relevance grading, citation verification, and query rewriting. The result is a system that behaves like a careful researcher — formulating queries, evaluating evidence, and synthesizing only when confident — rather than a keyword-triggered autocomplete. Self-RAG (Asai et al., 2023), Corrective RAG (Yan et al., 2024), and GraphRAG (Microsoft, 2024) are the key papers defining this space.

## Why Classic RAG Is Insufficient

Classic RAG assumes:

```
User Query → Single Retrieval (top-k chunks) → LLM Augmented Generation → Answer
```

This works for "What is the capital of France?" and breaks for almost everything else:

- **Multi-hop questions:** "Which company's CEO was born in the same city as the inventor of the saxophone?" Requires: find saxophone inventor → find their birthplace → find CEOs born there → cross-reference. No single retrieval produces all needed evidence.
- **Ambiguous queries:** "What are the side effects?" Side effects of what? The model must disambiguate before retrieving, not after.
- **Retrieved-but-irrelevant chunks:** The vector store returns 10 chunks. 7 are about a different but similarly-named topic. Classic RAG feeds all 10 to the LLM, diluting the signal. Agentic RAG grades each chunk and discards the irrelevant ones before synthesis.
- **Hallucinated citations:** The model cites retrieved chunks as sources for claims they do not actually support. Classic RAG has no mechanism to verify citation-to-evidence alignment. Agentic RAG checks every citation.

## Self-RAG: Self-Reflective Retrieval (Asai et al., 2023)

Akari Asai, Zeqiu Wu, Yizhong Wang, Avirup Sil, and Hannaneh Hajishirzi introduced Self-RAG at ICLR 2024 (arXiv:2310.11511). The core innovation is embedding *reflection tokens* into the model's generation that control the retrieval and critique process.

### How Reflection Tokens Work

Self-RAG trains the model to generate special tokens at decision points:

```
<Retrieve>              ← "I should retrieve more evidence"
  query: "side effects of semaglutide"
  [model retrieves top-k chunks]
<Relevant>              ← "This chunk is useful"
  "Semaglutide side effects include nausea, vomiting..."
<Irrelevant>            ← "This chunk is not useful (skip)"
  "GLP-1 agonists are a class of diabetes medications..."
<Relevant>
  "Common side effects: gastrointestinal (nausea 44%, diarrhea 30%)"
<IsSup>                 ← "This chunk supports the claim I'm about to make"
<IsSup>
<FullySupported>        ← "All claims in my answer are supported"
```

The reflection tokens are trained via supervised fine-tuning: the training data includes human-annotated decisions about when retrieval is needed, which chunks are relevant, and whether claims are supported. At inference time, the model generates these tokens alongside its text, and the harness uses them to conditionally branch: if `<Retrieve>` is generated, trigger a retrieval; if `<Irrelevant>`, discard that chunk; if `<PartiallySupported>`, flag the answer for human review.

The paper's results: Self-RAG (with reflection tokens) outperformed all non-proprietary baselines on six tasks including fact verification, long-form QA, and dialogue generation. The model was trained on Llama-2-7B/13B and achieved results competitive with GPT-4 on several retrieval-heavy benchmarks.

### The Limitation

Self-RAG requires training — the model must be fine-tuned to generate reflection tokens. This makes it unavailable for black-box API models (GPT-4, Claude). For hosted models, the same logic must be implemented externally: separate LLM calls for retrieval decisions, relevance grading, and citation verification. This is the approach taken by Corrective RAG and production agentic RAG systems.

## Corrective RAG (CRAG): Self-Critique Without Training

Shi-Qi Yan, Jia-Chen Gu, Yun Zhu, and Zhen-Hua Ling introduced Corrective RAG in 2024 (arXiv:2401.15884). CRAG achieves Self-RAG-like behavior without model fine-tuning, using a lightweight retrieval evaluator and explicit fallback logic.

### The CRAG Pipeline

```
User Query
    │
    ▼
Initial Retrieval (knowledge base, top-k=10)
    │
    ▼
Retrieval Evaluator (T5-large, fine-tuned)
  Classifies each chunk: [Correct, Ambiguous, Incorrect]
    │
    ├── All "Correct" → Synthesize from KB chunks
    ├── Some "Ambiguous" → Supplement with Web Search
    └── All "Incorrect" → Full Web Search fallback
    │
    ▼
Relevance Filter: keep only Correct + relevant Ambiguous
    │
    ▼
LLM Synthesis + Citation Binding
    │
    ▼
Disambiguate & Refine (if citations don't match claims)
    │
    ▼
Final Answer with Verified Citations
```

The critical distinction from classic RAG: CRAG does not blindly trust the retrieval. It evaluates every chunk, discards garbage, fills gaps via web search fallback, and only synthesizes from high-confidence evidence. The retrieval evaluator is the linchpin: it must be accurate enough that its classifications improve rather than degrade the overall pipeline. The paper found that T5-large, fine-tuned on ~10K human-labeled (query, chunk, label) triples, achieved 89% accuracy on the chunk classification task — sufficient to provide net benefit over trusting all chunks.

## Hybrid Dense + Sparse Retrieval

Agentic RAG benefits enormously from hybrid retrieval: combining dense (semantic embeddings) and sparse (BM25 / keyword matching) search.

| Retrieval Type | Strengths | Weaknesses |
|---------------|-----------|------------|
| **Dense (embeddings)** | Semantic understanding, handles synonyms/paraphrasing, good for vague queries | Misses exact keyword matches, struggles with rare terms, embedding drift over time |
| **Sparse (BM25)** | Exact keyword matching, handles rare/technical terms, zero setup (no embeddings needed) | No semantic understanding, misses paraphrases, breaks on typos |
| **Hybrid (dense + sparse)** | Catches both semantic matches and exact keyword hits | More complex to implement, needs fusion strategy |

The standard hybrid pipeline:
1. Query → Dense embedding → vector search → top-k_dense results with similarity scores
2. Query → BM25 → inverted index search → top-k_sparse results with BM25 scores
3. Fusion: combine results via Reciprocal Rank Fusion (RRF) or a learned reranker
4. Reranker (cross-encoder): score each fused result against the query → final top-k

In Lyra's RAG pipelines, hybrid retrieval improves recall by 15-30% over dense-only retrieval on technical documentation queries, where exact API names and error codes benefit from sparse matching but natural-language descriptions benefit from dense matching.

## The Re-Query Pattern

One of agentic RAG's most powerful capabilities: when retrieval returns nothing useful, the agent rewrites the query and tries again, rather than forging ahead with garbage or giving up altogether.

### Query Rewriting Strategies

1. **Decomposition.** "What are the long-term effects of semaglutide on cardiovascular health?" → Decompose into:
   - "semaglutide cardiovascular outcomes clinical trial results"
   - "semaglutide long-term safety profile heart"
   - "GLP-1 agonist cardiovascular risk reduction"

2. **Hypothetical Document Embedding (HyDE).** Generate a hypothetical answer to the query, embed *that*, and retrieve documents similar to the hypothetical answer. Works because: a hypothetical answer contains the vocabulary and concepts of a relevant document, even if the specific facts are wrong. HyDE typically improves recall by 5-15% on vague queries.

3. **Abstract-to-Concrete.** "Why is my code slow?" → Rewrite to: "Python performance profiling flame graph optimization techniques NumPy vectorization vs loops." The rewriter infers the specific domain from context and adds technical vocabulary the user may not have used.

4. **Iterative broadening.** If "side effects of semaglutide in patients with BMI > 35" returns 0 results:
   - Iteration 1: "semaglutide side effects obesity BMI" (broaden scope)
   - Iteration 2: "GLP-1 agonist adverse effects weight" (broaden drug class)
   - Iteration 3: fallback to web search (broaden source)

The key constraint: detect repetition. If the rewriter produces the same query multiple times, stop rewriting and either synthesize from available evidence or inform the user that evidence is insufficient.

## Mermaid Flow: Agentic RAG with Self-Critique

```mermaid
flowchart TD
    Q["User Question"] --> PL["Planner: decompose question<br/>into sub-queries"]
    PL --> Q1["Sub-query 1"]
    PL --> Q2["Sub-query 2"]
    PL --> Q3["Sub-query N"]

    Q1 --> R1["Hybrid Retrieval<br/>dense + sparse + rerank"]
    Q2 --> R2["Hybrid Retrieval<br/>dense + sparse + rerank"]
    Q3 --> R3["Hybrid Retrieval<br/>dense + sparse + rerank"]

    R1 --> G1["Relevance Grader<br/>per chunk: relevant / irrelevant"]
    R2 --> G2["Relevance Grader"]
    R3 --> G3["Relevance Grader"]

    G1 --> C1{"Sufficient<br/>relevant chunks?"}
    G2 --> C2{"Sufficient<br/>relevant chunks?"}
    G3 --> C3{"Sufficient<br/>relevant chunks?"}

    C1 -->|No| RW1["Re-write query<br/>or web search fallback"]
    C2 -->|No| RW2["Re-write query<br/>or web search fallback"]
    C3 -->|No| RW3["Re-write query<br/>or web search fallback"]

    RW1 --> R1
    RW2 --> R2
    RW3 --> R3

    C1 -->|Yes| Synth["Synthesize answer<br/>from all evidence"]
    C2 -->|Yes| Synth
    C3 -->|Yes| Synth

    Synth --> CV["Citation Verifier<br/>check each claim against source"]
    CV --> CVCheck{"All claims<br/>supported?"}
    CVCheck -->|No| Refine["Remove/flag unsupported claims.<br/>Re-synthesize if critical."]
    Refine --> Synth
    CVCheck -->|Yes| Final["Final Answer<br/>with verified citations"]
```

## Concrete Code: Agentic RAG Pipeline

```python
from dataclasses import dataclass
from enum import Enum

class ChunkGrade(Enum):
    RELEVANT = "relevant"
    AMBIGUOUS = "ambiguous"
    IRRELEVANT = "irrelevant"

@dataclass
class RetrievedChunk:
    text: str
    source: str
    score: float       # reranker score
    grade: ChunkGrade | None = None

class AgenticRAG:
    """Agentic RAG with self-critique: retrieve, grade, re-query, verify."""

    def __init__(self, dense_retriever, sparse_retriever, reranker,
                 relevance_grader, citation_verifier, query_rewriter,
                 synthesizer, web_search_fallback):
        self.dense = dense_retriever
        self.sparse = sparse_retriever
        self.reranker = reranker
        self.grader = relevance_grader
        self.verifier = citation_verifier
        self.rewriter = query_rewriter
        self.synthesizer = synthesizer
        self.web_search = web_search_fallback

    async def answer(self, question: str, max_retries: int = 2) -> dict:
        # Step 1: Decompose question into sub-queries
        sub_queries = await self.rewriter.decompose(question)

        # Step 2: Retrieve + grade + re-query for each sub-query
        all_evidence: list[RetrievedChunk] = []
        for sq in sub_queries:
            evidence = await self._retrieve_with_fallback(
                sq, max_retries=max_retries)
            all_evidence.extend(evidence)

        # Step 3: Synthesize from all gathered evidence
        draft = await self.synthesizer.generate(question, all_evidence)

        # Step 4: Verify every citation against its source
        verification = await self.verifier.check(
            answer=draft,
            evidence=all_evidence,
        )

        # Step 5: Refine if citations are unsupported
        if not verification.all_supported:
            draft = await self.synthesizer.refine(
                question=question,
                evidence=all_evidence,
                current_answer=draft,
                unsupported_claims=verification.unsupported,
            )

        return {
            "answer": draft,
            "citations": verification.citation_map,
            "evidence_count": len(all_evidence),
            "retrieval_attempts": len(sub_queries),
            "verification_score": verification.support_score,
        }

    async def _retrieve_with_fallback(self, query: str,
                                       max_retries: int) -> list[RetrievedChunk]:
        """Retrieve, grade, and re-query if insufficient."""
        for attempt in range(max_retries + 1):
            # Hybrid retrieval
            dense_results = await self.dense.search(query, k=10)
            sparse_results = await self.sparse.search(query, k=10)
            fused = self._fuse_results(dense_results, sparse_results)

            # Rerank
            reranked = await self.reranker.score(query, fused)

            # Grade relevance
            graded = []
            for chunk in reranked[:20]:  # grade top-20
                grade = await self.grader.classify(query, chunk.text)
                chunk.grade = grade
                if grade != ChunkGrade.IRRELEVANT:
                    graded.append(chunk)

            # Check sufficiency
            if len(graded) >= 3:
                return graded[:8]  # cap at 8 chunks per sub-query

            # Insufficient: rewrite query and retry
            if attempt < max_retries:
                query = await self.rewriter.rewrite(
                    original_query=query,
                    failed_results=[c.text for c in reranked[:5]],
                )

        # All retries exhausted: web search fallback
        web_results = await self.web_search.search(query, k=5)
        return [RetrievedChunk(text=r, source="web", score=1.0)
                for r in web_results]

    def _fuse_results(self, dense: list, sparse: list) -> list:
        """Reciprocal Rank Fusion of dense and sparse results."""
        scores = {}
        for rank, result in enumerate(dense, start=1):
            scores[result.id] = scores.get(result.id, 0) + 1.0 / (60 + rank)
        for rank, result in enumerate(sparse, start=1):
            scores[result.id] = scores.get(result.id, 0) + 1.0 / (60 + rank)
        return sorted(scores.items(), key=lambda x: x[1], reverse=True)
```

## Multi-Hop Retrieval: When One Query Is Not Enough

Multi-hop questions require chained retrieval: the answer to the first query determines the second query. Example: "Who is the current CEO of the company that acquired DeepMind?"

- Hop 1: "Which company acquired DeepMind?" → Google (2014)
- Hop 2: "Who is the current CEO of Google?" → Sundar Pichai

Agentic RAG handles multi-hop in two ways:

1. **Serial chain (ReAct-style).** The agent plans Hop 1, retrieves, interprets the result, plans Hop 2. Each hop is a full agent turn. This is adaptive — the agent can change the second query based on what the first retrieval actually returned — but slow.

2. **Decomposition + parallel (ReWOO-style).** The agent decomposes the question into sub-questions with placeholder variables (see chapter 17 on ReWOO), retrieves independent sub-questions in parallel, and chains the dependent ones. This is faster but brittle if the first hop's retrieval is wrong.

The production sweet spot: decompose the question, identify which sub-queries are independent (can run in parallel) and which are dependent (must run serially), execute the independent ones first, and then chain the dependent ones using ReAct-style observation-driven re-planning if the first hop's results are surprising.

## GraphRAG (Microsoft Research, 2024)

GraphRAG (Edge et al., arXiv:2404.16130) represents a qualitatively different approach to retrieval: instead of retrieving over flat text chunks, it first constructs a knowledge graph from the corpus (entities as nodes, relationships as edges), then retrieves over the graph structure.

The advantage for multi-hop and holistic questions: questions like "What are the main themes in this dataset?" are naturally answered by community detection on the graph — finding clusters of related entities — rather than by chunk-level retrieval. GraphRAG produces "global" summaries that capture the structure of the entire corpus in a way that chunk-level RAG cannot.

The trade-off: graph construction is expensive (LLM calls to extract entities and relationships from every document) and must be re-run when the corpus changes. GraphRAG is suited for large, relatively static corpora (corporate knowledge bases, research paper collections, legal document repositories) where the upfront construction cost is amortized over many queries.

## Lyra's Agentic RAG Stack

Lyra implements a tiered retrieval system that escalates from simple to sophisticated based on question complexity:

1. **Simple factoid questions** ("What is X?"): Classic RAG — single dense retrieval + reranker + LLM generation. Latency: < 1 second. Cost: ~$0.002.

2. **Comparative / analytical questions** ("Compare X and Y"): Decompose into sub-queries for X and Y, retrieve in parallel, synthesize with comparison structure. Latency: ~2 seconds. Cost: ~$0.008.

3. **Multi-hop questions** ("Which company acquired X, and who is its current CEO?"): Serial chained retrieval with observation-driven re-planning. Each hop is a full agentic RAG sub-cycle. Latency: ~5 seconds. Cost: ~$0.03.

4. **Holistic / thematic questions** ("What are the emerging themes in this research field?"): GraphRAG pipeline. Pre-constructed entity graph over the Lyra research corpus; community detection surfaces themes. Used for monthly research synthesis, not per-query. Latency: pre-computed. Cost: ~$0.50/synthesis.

### The "Stop When Evidence Suffices" Heuristic

A common anti-pattern: the agent keeps retrieving, grading, and re-querying even when it already has enough evidence. The self-critique loop becomes a cost-burn loop. Lyra's stopping heuristic: after each retrieval cycle, compute an "evidence sufficiency" score as the number of distinct claims the evidence supports divided by the number of claims the planner identified as necessary. When sufficiency exceeds 0.85, stop retrieving and synthesize. This prevents the agent from chasing marginal evidence improvements at linear cost.

## References

- Asai et al., "Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection", ICLR 2024 — https://arxiv.org/abs/2310.11511
- Yan et al., "Corrective Retrieval Augmented Generation", 2024 — https://arxiv.org/abs/2401.15884
- Edge et al. (Microsoft Research), "From Local to Global: A Graph RAG Approach to Query-Focused Summarization", 2024 — https://arxiv.org/abs/2404.16130
- Gao et al., "Precise Zero-Shot Dense Retrieval without Relevance Labels" (HyDE), 2023 — https://arxiv.org/abs/2212.10496
- LlamaIndex Agentic RAG documentation — https://docs.llamaindex.ai/en/stable/use_cases/agents/
- LangChain RAG from Scratch tutorial series — https://python.langchain.com/docs/tutorials/rag/
- Eugene Yan, "Building Blocks for LLM Systems & Products" — https://eugeneyan.com/writing/llm-patterns/
- Chip Huyen, "AI Engineering" (O'Reilly, 2025) — RAG and retrieval chapters
