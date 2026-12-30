# Lesson 39: A multi-search RAG pipeline

**Source:** [A multi-search RAG pipeline — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/a-multi-search-rag-pipeline)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Combine vector and BM25 indexes behind one Retriever interface.
- Explain why raw scores from different retrievers cannot be merged directly.
- Compute Reciprocal Rank Fusion (RRF) scores and explain the role of the constant k.
- Explain why the design extends to additional retrievers.

You have semantic search (vector embeddings) and lexical search (BM25) working independently. Your next step is to combine them into one pipeline, so you get the strengths of both in a single set of results.

## Building a Unified Interface

Your two indexes share nearly identical interfaces: each gives you `add_document()` to index a chunk and `search()` to get ranked results. That symmetry lets you wrap both in one `Retriever` class that coordinates between them.

Think of your `Retriever` as the coordinator in the middle. When you use it, it:

- Takes in your user's question
- Sends that question to both your `VectorIndex` and your `BM25Index`
- Gathers the results that each system returns
- Combines those results with a ranking algorithm

Nothing upstream (chunking) or downstream (prompt assembly) changes. Indexing writes to both stores and querying reads from both; the only new problem is the merge.

## Reciprocal Rank Fusion

You cannot simply combine the scores, because each system scores differently. Vector search returns cosine distances around 0.7 for good matches, where lower is better; BM25 returns unbounded positive scores, where higher is better and magnitudes depend on corpus statistics. A chunk scoring 0.71 in one and 8.4 in the other tells you nothing combinable, and normalizing assumes distributions that break when your corpus or query type shifts.

Ranks, though, are comparable: "first in BM25, third in vector" means something across systems. So you fuse ranks instead, using Reciprocal Rank Fusion (RRF).

Try a small example. Suppose vector search ranks chunks [Section 2, Section 7, Section 6] and BM25 ranks them [Section 6, Section 2, Section 7]. You put each chunk's rank from both systems in one table, then score every chunk with:

```
RRF_score(d) = Σ  1 / (k + rank_i(d))
```

Here `rank_i(d)` is document `d`'s 1-based position in system `i`, and `k` is a constant — typically 60, though 1 makes the arithmetic clearer. A system that never returned a document contributes nothing. Higher score means more relevant.

With `k = 1`, you calculate each chunk like this:

- Section 2: 1.0/(1+1) + 1.0/(1+2) = 0.833
- Section 7: 1.0/(1+2) + 1.0/(1+3) = 0.583
- Section 6: 1.0/(1+3) + 1.0/(1+1) = 0.750

Sorted by score, your merged ranking is Section 2, Section 6, Section 7. Notice why Section 2 wins: it tops neither list outright, but sits near the top of both. Consensus across independent methods is strong evidence of relevance, and RRF counts that consensus while favouring high ranks.

`k` controls how sharply top ranks dominate. With `k = 1`, rank 1 contributes 0.5 and rank 10 about 0.09 — a steep drop. With `k = 60`, rank 1 contributes 1/61 ≈ 0.0164 and rank 10 1/70 ≈ 0.0143 — much flatter, so appearing in both lists at modest ranks can beat topping one and missing the other. The conventional 60 comes from the original RRF research. It also makes production scores small, like 0.0325; only the ordering matters.

## Implementation

Your `Retriever` stays short because the indexes do the work. One adaptation: the vector index searches by embedding and BM25 by raw text, so you embed the query once and hand each index what it expects. (You can instead pass query text to both and embed inside the vector index, if you keep the interface consistent.)

```python
class Retriever:
    """Run every index, then fuse their rankings with RRF."""

    def __init__(self, vector_index, bm25_index, embed):
        self.vector_index = vector_index
        self.bm25_index = bm25_index
        self.embed = embed

    def add_document(self, document):
        self.vector_index.add(self.embed(document["content"]), document)
        self.bm25_index.add_document(document)

    def search(self, query_text, k=3, k_rrf=60, pool=20):
        rankings = [
            [payload for _, payload in
             self.vector_index.search(self.embed(query_text), k=pool)],
            [payload for _, payload in
             self.bm25_index.search(query_text, k=pool)],
        ]
        fused = {}
        for ranking in rankings:
            for rank, payload in enumerate(ranking, start=1):
                entry = fused.setdefault(id(payload), [0.0, payload])
                entry[0] += 1.0 / (k_rrf + rank)
        merged = sorted(fused.values(), key=lambda e: e[0], reverse=True)
        return [(score, payload) for score, payload in merged[:k]]
```

As you write your own version, copy these design points:

- **Retrieve a pool larger than `k`** (here 20, return 3). Fusion can only promote chunks at least one system returned; one ranked 8th by both may deserve a top-3 spot, but only if both lists are deep enough.
- **Deduplicate by identity** (or a stable chunk ID in production, where payloads are copies), so a chunk's contributions accumulate instead of competing with itself.
- **Validate inputs:** raise on no indexes, non-string queries, non-positive `k`, and negative `k_rrf`. Retrieval bugs are silent; cheap boundary checks help.

The key insight: RRF builds one ranking from how well each document does across all your systems, rather than trusting any single scoring method.

## Testing the Hybrid Approach

Test it with "what happened with INC-2023-Q4-011?" — the query that tripped up pure vector search. BM25 puts chunks containing the incident ID on top, vector search adds topically related material, and RRF places the Cybersecurity Analysis section first (≈ 0.0325), followed by related engineering content (≈ 0.0320, ≈ 0.0308). You get lexical precision and embedding reach in one list.

## Extensibility

This design's payoff is modularity. Since every index implements `add_document()` and `search()`, you can add a different embedding model, a specialized domain or metadata search, or a graph retriever just by handing it to the coordinator; RRF generalizes to any number of rankings. Retrieval quality becomes something you improve by adding signals, not rewriting the pipeline.

Weighted RRF is your next knob — multiply a system's contribution by a weight when evaluation shows it deserves more say. Let measured failures, not intuition, set those weights. Combined this way, semantic understanding plus precise keyword matching should noticeably improve your retrieval accuracy.

## Key takeaways

- Hybrid search runs semantic and lexical retrieval in parallel and merges the results.
- Raw scores are incomparable across systems; ranks are comparable, which is what RRF exploits.
- RRF score = Σ 1/(k + rank) across systems, k typically 60; consensus near the top of multiple lists wins.
- Retrieve a deep pool from each system before fusing, and deduplicate chunks by identity.
- A shared add/search interface makes new retrievers plug-in additions.

---

[← Previous: Lesson 38 — BM25 lexical search](../38-bm25-lexical-search/README.md) · [Module index](../../README.md) · [Next: Lesson 40 — Reranking results →](../40-reranking-results/README.md)
