# Lesson 39: A multi-search RAG pipeline

**Source:** [A multi-search RAG pipeline — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/a-multi-search-rag-pipeline)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Combine vector and BM25 indexes behind one Retriever interface.
- Explain why raw scores from different retrievers cannot be merged directly.
- Compute Reciprocal Rank Fusion (RRF) scores and explain the role of the constant k.
- Explain why the design extends to additional retrievers.

## One interface, two retrievers

You now have two working search systems over the same chunks: a vector index that ranks by semantic similarity and a BM25 index that ranks by lexical match. Deliberately, they share an interface — `add_document()` to index a chunk, `search()` to get ranked results with scores. That symmetry makes the hybrid design almost mechanical: a `Retriever` coordinator that holds both indexes, fans each question out to each of them, and merges what comes back.

Indexing writes to both stores; querying reads from both. Nothing upstream (chunking) or downstream (prompt assembly) changes. The only genuinely new problem is the merge.

## Why you cannot just add the scores

Each retriever's scores live on an incomparable scale. Vector search returns cosine distances around 0.7 for good matches, where *lower* is better. BM25 returns unbounded positive scores where *higher* is better, with magnitudes that depend on corpus statistics. Adding, averaging, or normalizing these numbers requires assumptions about their distributions that break whenever the corpus or query type shifts. A chunk scoring 0.71 in one system and 8.4 in the other has not told you anything combinable.

The robust observation is that while scores are incomparable, **ranks** are not. "First in BM25, third in vector" is meaningful across systems. Reciprocal Rank Fusion builds the merged ranking purely from ranks.

## Reciprocal Rank Fusion

RRF scores each document by summing, over every ranking system that returned it, the reciprocal of its rank plus a constant:

```
RRF_score(d) = Σ  1 / (k + rank_i(d))
```

where `rank_i(d)` is document d's position (1-based) in system i's results, and `k` is a constant, conventionally 60. Documents absent from a system's results simply get no contribution from that system. Higher RRF score means more relevant.

Worked example with k = 1 (chosen small so the arithmetic is visible; production uses 60). Suppose vector search ranks the chunks [Section 2, Section 7, Section 6] and BM25 ranks them [Section 6, Section 2, Section 7]:

| Chunk | Vector rank | BM25 rank | RRF score (k=1) |
| --- | --- | --- | --- |
| Section 2 | 1 | 2 | 1/2 + 1/3 = 0.833 |
| Section 6 | 3 | 1 | 1/4 + 1/2 = 0.750 |
| Section 7 | 2 | 3 | 1/3 + 1/4 = 0.583 |

Merged ranking: Section 2, Section 6, Section 7. Notice what RRF rewards: Section 2 wins not by topping either list outright in a landslide, but by being near the top of *both*. Consensus across independent retrieval methods is strong evidence of relevance, and RRF is essentially a consensus counter with a preference for high ranks.

The constant k controls how sharply top ranks dominate. With k = 1, rank 1 contributes 0.5 and rank 10 contributes ~0.09 — a steep drop. With k = 60, rank 1 contributes 1/61 ≈ 0.0164 and rank 10 contributes 1/70 ≈ 0.0143 — much flatter, so appearing in both lists at modest ranks can beat topping one list and missing the other. The conventional 60 comes from the original RRF research and works well broadly; it also means production RRF scores are small numbers like 0.0325, which surprises people the first time. Small is normal — only the ordering matters.

## Implementation

The Retriever is short because the indexes do the work. One adaptation is needed: the vector index searches by embedding, the BM25 index by raw text, so the coordinator embeds the query once and hands each index what it expects. (In the lesson's notebook both indexes accept the query text and the vector index embeds internally; either arrangement works if the interface is consistent.)

```python
class Retriever:
    """Hybrid search: fan out to every index, merge ranks with RRF."""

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
                key = id(payload)
                entry = fused.setdefault(key, [0.0, payload])
                entry[0] += 1.0 / (k_rrf + rank)
        merged = sorted(fused.values(), key=lambda e: e[0], reverse=True)
        return [(score, payload) for score, payload in merged[:k]]
```

Design points worth copying:

- **Retrieve a pool larger than k from each system** (here 20, return 3). Fusion can only promote documents at least one system returned; a chunk ranked 8th by both systems may deserve a top-3 merged spot, but only if both lists were deep enough to include it.
- **Deduplicate by identity.** The same chunk object arrives from both indexes; keying the fusion table by object identity (or a stable chunk ID in production, where payloads are copies) ensures its contributions accumulate instead of competing with itself.
- **Validate inputs.** The lesson's implementation raises on no indexes, non-string queries, non-positive k, and negative k_rrf. Retrieval bugs are silent by nature; cheap assertions at the coordinator boundary are good hygiene.

## Testing on the incident query

Ask the hybrid retriever "what happened with INC-2023-Q4-011?" and the failure from Lesson 38 disappears. BM25 puts the chunks containing the incident ID at the top; vector search contributes topically related material; RRF consensus places the Cybersecurity Analysis section first (score ≈ 0.0325), followed by related engineering content (≈ 0.0320, ≈ 0.0308). The exact-match precision of lexical search and the conceptual reach of embeddings are both present in one ranked list.

## Extensibility

Because every retriever implements the same two methods, adding a third — a different embedding model, a domain-specific search over titles or metadata, a graph-based retriever — is a matter of handing it to the coordinator. RRF generalizes to any number of rankings without new math. This modularity is the architectural payoff of the shared interface: retrieval quality becomes something you improve by adding and weighting signals, not by rewriting the pipeline.

Weighted RRF is the natural next knob — multiply each system's contribution by a weight when you learn, from evaluation, that one retriever deserves more say on your corpus. As with everything in this section, let measured failures, not intuition, set those weights.

## Key takeaways

- Hybrid search runs semantic and lexical retrieval in parallel and merges the results.
- Raw scores are incomparable across systems; ranks are comparable, which is what RRF exploits.
- RRF score = Σ 1/(k + rank) across systems, k typically 60; consensus near the top of multiple lists wins.
- Retrieve a deep pool from each system before fusing, and deduplicate chunks by identity.
- A shared add/search interface makes new retrievers plug-in additions.

---

[← Previous: Lesson 38 — BM25 lexical search](../38-bm25-lexical-search/README.md) · [Module index](../../README.md) · [Next: Lesson 40 — Reranking results →](../40-reranking-results/README.md)
