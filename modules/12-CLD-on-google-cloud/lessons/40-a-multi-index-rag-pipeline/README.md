# Lesson 40: A Multi-Index RAG Pipeline

> **Source:** [A Multi-index RAG pipeline — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/a-multi-index-rag-pipeline)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Wrap vector and BM25 indexes behind one Retriever interface.
- Explain why raw scores cannot be merged across search methods.
- Compute Reciprocal Rank Fusion scores by hand and in code.
- Describe how the design extends to additional indexes.

Once semantic search and lexical search both work on their own, your next step is to combine them into one pipeline. That hybrid setup leans on the strengths of each method, so your results hold up across more kinds of questions.

## Creating a Unified Interface

Look at the two indexes you already have. The vector index and the BM25 index expose nearly the same API: each has an `add_document()` method for adding a text chunk and a `search()` method that returns chunks with scores.

That consistency lets you wrap both in a single `Retriever` class. The Retriever coordinates everything: it forwards your question to each index, collects the two result lists, and merges them into one ranked list.

- `add_document(document)` forwards the document to every index, so the corpus can never drift out of sync between them.
- `search(query, k)` asks each index for candidates, merges the lists, and returns the top `k`.

Prompt assembly, the CLD call, and evaluation talk only to the Retriever. If your vector index wants an embedding while BM25 wants text, the Retriever absorbs that: embed once for the vector side, pass text to the lexical side.

## Reciprocal Rank Fusion

Merging is the interesting problem: cosine-based scores and BM25 weights live on unrelated scales. Adding or averaging them lets the larger scale dominate; rescaling is fragile because it depends on each query's score distribution.

Instead, you use **Reciprocal Rank Fusion (RRF)**, which ignores raw scores and merges on rank position — something both methods produce on equal footing.

Work through an example. Say vector search returns sections 2, 7, and 6 in that order, while BM25 returns 6, 2, and 7. First, lay out each chunk's rank from both methods:

- Section 2: rank 1 from vector, rank 2 from BM25
- Section 7: rank 2 from vector, rank 3 from BM25
- Section 6: rank 3 from vector, rank 1 from BM25

Then you apply the RRF formula to get a combined score for each chunk:

```text
RRF_score(d) = Σ  1 / (k + rank(d))
```

Here `rank(d)` is the document's 1-based position in a given list, summed over every list it appears in, and `k` is a smoothing constant. The conventional value is 60, but use `k = 1` here so the arithmetic stays visible. A document missing from a list simply gets no contribution from that list.

For the example:

- Section 2: 1/(1+1) + 1/(1+2) = **0.833**
- Section 7: 1/(1+2) + 1/(1+3) = **0.583**
- Section 6: 1/(1+3) + 1/(1+1) = **0.750**

Final ranking: 2, 6, 7. Section 2 did well in both searches, 6 topped one but trailed in the other, and 7 was middling everywhere — RRF rewards consensus over being first once and absent elsewhere.

`k` controls how sharply top ranks are rewarded: at 60, ranks 1 and 2 barely differ (1/61 vs 1/62), so appearing in many lists matters most; small `k` lets first place dominate. Sixty is a sane default, not a law.

Fetch more candidates than you need — 10–20 per index for a 5-chunk prompt — since a document ranked 8th by both can deserve a final top-5 slot.

## Implementation

The Retriever itself is straightforward:

```python
class Retriever:
    def __init__(self, *indexes, embed_fn=None):
        if not indexes:
            raise ValueError("Retriever needs at least one index")
        self._indexes = list(indexes)
        self._embed = embed_fn

    def add_document(self, document):
        for index in self._indexes:
            index.add_document(document)

    def search(self, query_text, k=5, k_rrf=60, candidates=20):
        if not isinstance(query_text, str):
            raise TypeError("query_text must be a string")
        if k <= 0 or k_rrf < 0:
            raise ValueError("k must be positive and k_rrf non-negative")

        # Get results from all indexes
        ranked_lists = []
        for index in self._indexes:
            if isinstance(index, VectorIndex) and self._embed is not None:
                query_vector = self._embed(query_text)[0]
                ranked_lists.append(index.search(query_vector, candidates))
            else:
                ranked_lists.append(index.search(query_text, candidates))

        # Apply reciprocal rank fusion
        scores, docs = {}, {}
        for results in ranked_lists:
            for rank, (doc, _score) in enumerate(results, start=1):
                key = doc["id"]
                docs[key] = doc
                scores[key] = scores.get(key, 0.0) + 1.0 / (k_rrf + rank)

        best = sorted(scores, key=scores.get, reverse=True)[:k]
        return [(docs[key], scores[key]) for key in best]
```

The merge logic accumulates each document's RRF score across lists and returns the top `k`. Documents need a stable `doc["id"]`, assigned at chunking time, so the same chunk from both indexes collects two contributions instead of counting twice. Validate at the boundary (empty indexes, non-string query, non-positive `k`, negative `k_rrf`) — retrieval bugs otherwise surface as silently empty prompts.

## Testing the Hybrid Approach

Try the query that motivated all of this: "What happened with INC-2023-Q4-011?" Vector search alone surfaced the cybersecurity section alongside an irrelevant financial-analysis section.

With the hybrid retriever, your results come back in a far more sensible order:

1. Section 10: Cybersecurity Analysis — the actual incident report
2. Section 2: Software Engineering — the other section discussing the incident
3. Section 5: Legal Developments — less central, but still related

Lexical search rescued the identifier match, semantic search kept relevant context, and fusion ordered them sensibly.

## Benefits of the Hybrid Architecture

This design pays off in a few ways:

- **Modular design** — each index is implemented independently behind the same API
- **Easy extensibility** — a new search method joins by implementing `search()` and `add_document()`
- **Better accuracy** — semantic understanding and exact keyword matching cover each other's blind spots
- **Flexible fusion** — RRF works no matter how many indexes you combine

Add a third index later — for named entities, a document type, or titles — and the Retriever folds it in with no change to fusion or callers. You get retrieval far more robust than either method alone.

## Key takeaways

- A Retriever wraps multiple indexes behind `add_document` / `search`, keeping callers ignorant of the internals.
- Raw scores from different methods are incommensurable — never merge them arithmetically.
- RRF merges by rank: `Σ 1/(k + rank)`, rewarding documents that rank well across methods.
- `k = 60` is the conventional smoothing constant; smaller values reward first place more sharply.
- Fetch more candidates per index than you will finally use, so consensus documents can surface.
- Stable document IDs are required to recognize the same chunk across indexes.
- New search methods join by implementing the same interface; fusion logic does not change.

---

**Previous:** [Lesson 39: BM25 Lexical Search](../39-bm25-lexical-search/README.md) · **Next:** [Lesson 41: Reranking Results](../41-reranking-results/README.md) · [Back to Module 12 index](../../README.md)
