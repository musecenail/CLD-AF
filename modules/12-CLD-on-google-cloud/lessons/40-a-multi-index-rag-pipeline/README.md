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

## One interface, several indexes

You now have two search engines over the same chunks: a vector index that searches by embedding and a BM25 index that searches by text. Hybrid search means querying both for every question and presenting one ranked list. The clean way to organize that is a **Retriever** class that owns the indexes and hides them from the rest of the application:

- `add_document(document)` forwards the document to every index, so the corpus can never drift out of sync between them.
- `search(query, k)` asks each index for candidates, merges the lists, and returns the top `k`.

The rest of your code — prompt assembly, the CLD call, evaluation — talks only to the Retriever. That boundary is what makes the architecture extensible: a third index (say, one specialized for titles, or for a particular document type) joins by implementing the same two methods, and no caller changes.

One asymmetry needs absorbing inside the wrapper: the vector index wants an embedding, the BM25 index wants the query string. The Retriever accepts text, embeds it once for the vector side, and passes text to the lexical side. Callers should never know.

## The merging problem

Each index returns a ranked list with scores, but the scores live on unrelated scales — cosine distances near 0.7 on one side, BM25 weights of arbitrary magnitude on the other. Adding or averaging them would let whichever scale is numerically larger dominate, for no principled reason. Normalizing scores into a common range is possible but fragile: it depends on the score distribution of each query.

**Reciprocal Rank Fusion (RRF)** sidesteps scores entirely and merges on *rank position*, which both methods produce on equal footing. For each document, sum over every list it appears in:

```text
RRF_score(d) = Σ  1 / (k + rank(d))
```

where `rank(d)` is the document's 1-based position in that list and `k` is a smoothing constant, conventionally 60. Documents absent from a list simply get no contribution from it.

## Worked example

Suppose vector search ranks sections **[2, 7, 6]** and BM25 ranks **[6, 2, 7]**. Using a small `k = 1` so the arithmetic is visible:

| Section | Vector rank | BM25 rank | RRF score |
|---------|-------------|-----------|-----------|
| 2 | 1 | 2 | 1/2 + 1/3 = **0.833** |
| 6 | 3 | 1 | 1/4 + 1/2 = **0.750** |
| 7 | 2 | 3 | 1/3 + 1/4 = **0.583** |

Final order: **2, 6, 7**. Read the result intuitively: section 2 was near the top of both lists, so it wins; section 6 topped one list but trailed in the other; section 7 was middling everywhere. RRF rewards *consensus* — being decent everywhere beats being first once and absent elsewhere, which is usually the behavior you want from hybrid retrieval.

The constant `k` controls how sharply top ranks are rewarded. With `k = 60`, the difference between rank 1 and rank 2 is tiny (1/61 vs 1/62), so fusion mostly counts *how many lists* a document appears in and roughly where. With small `k`, first place dominates. Sixty is the literature's default and a sane starting point; treat it as a tunable, not a law.

A practical detail: ask each index for more candidates than you ultimately need — if the prompt takes 5 chunks, fetch perhaps 10–20 per index before fusing — because a document ranked 8th by both methods can deserve a final top-5 slot that a fetch of exactly 5 would never reveal.

## Implementation sketch

```python
class Retriever:
    def __init__(self, *indexes, embed_fn):
        if not indexes:
            raise ValueError("Retriever needs at least one index")
        self._indexes = list(indexes)
        self._embed = embed_fn

    def add_document(self, document):
        for index in self._indexes:
            index.add_document(document)

    def search(self, query_text, k=5, k_rrf=60, candidates=20):
        query_vector = self._embed(query_text)[0]
        ranked_lists = []
        for index in self._indexes:
            if isinstance(index, VectorIndex):
                ranked_lists.append(index.search(query_vector, candidates))
            else:
                ranked_lists.append(index.search(query_text, candidates))

        scores, docs = {}, {}
        for results in ranked_lists:
            for rank, (doc, _score) in enumerate(results, start=1):
                key = doc["id"]
                docs[key] = doc
                scores[key] = scores.get(key, 0.0) + 1.0 / (k_rrf + rank)

        best = sorted(scores, key=scores.get, reverse=True)[:k]
        return [(docs[key], scores[key]) for key in best]
```

Documents need a stable identity (`doc["id"]`) so the same chunk returned by both indexes is recognized as one document accumulating two contributions, not two documents. Assign IDs at chunking time and carry them through every index. Validate inputs at the boundary — empty index list, non-string query, non-positive `k` — because retrieval bugs otherwise surface as silently empty prompts.

## Does it actually help?

On the running example — asking what happened with incident `INC-2023-Q4-011` — vector search alone surfaced the cybersecurity section and an irrelevant financial-analysis section. The hybrid retriever returns cybersecurity first, software engineering second (the other section actually discussing the incident), and legal developments third. The lexical side rescued the exact-identifier match; the semantic side kept topically relevant context in the list; fusion ordered them sensibly. That is the hybrid value proposition in one query.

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
