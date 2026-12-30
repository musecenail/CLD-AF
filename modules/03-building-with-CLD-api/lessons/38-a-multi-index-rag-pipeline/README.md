# A Multi-Index RAG Pipeline

> **Source:** [A multi-index RAG pipeline on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/a-multi-index-rag-pipeline) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson (`005_hybrid.ipynb` plus the sample `report.md`), reusing the VoyageAl setup; results may differ with a newer embedding model, and the VoyageAl library needs Python 3.14 or earlier. Try `retriever.search("what happened with INC-2023-Q4-011?", 3)` in the notebook's last cell.

## Objectives

- Combine semantic (vector) and lexical (BM25) search behind one Retriever interface.
- Explain why raw scores from different indexes cannot be merged directly.
- Apply reciprocal rank fusion (RRF) by hand to two ranked lists.
- Implement the Retriever: fan documents out to all indexes, fan queries out, fuse ranks.
- Describe why the shared index interface makes the architecture extensible.

## Two indexes, one interface

You now have two search implementations over the same chunks: the vector index (Lesson 36) and the BM25 index (Lesson 37). Deliberately, they expose nearly identical APIs — `add_document()` to index a chunk and `search()` to query — even though what happens inside is completely different. That consistency is the architectural key to this lesson: a coordinator class, the **Retriever**, can wrap any number of such indexes, forward each document to all of them at index time, forward each query to all of them at search time, and merge what comes back. The rest of the application talks to the Retriever and never needs to know how many indexes sit behind it.

## The merging problem

Merging is not concatenation, and it is not averaging scores. The two indexes report incommensurable numbers: cosine distance (lower is better, roughly 0–2) versus BM25 score (higher is better, unbounded, corpus-dependent). A BM25 score of 0.78 and a cosine distance of 0.23 cannot be added, compared, or thresholded against each other in any meaningful way. Normalizing each score range into 0–1 is possible but fragile — the distributions differ, and one index's confident top hit can be flattened by another's spread.

The robust observation is that while *scores* are incomparable, *ranks* are not. Rank 1 means "this index's best guess" in both systems. Fusion methods that operate on ranks sidestep score calibration entirely.

## Reciprocal rank fusion

**Reciprocal rank fusion (RRF)** scores each document by summing, over every index that returned it, the reciprocal of its rank (plus a smoothing constant):

```text
RRF_score(d) = Σ over indexes i of  1 / (k + rank_i(d))
```

The constant `k` is conventionally 60; larger values flatten the difference between adjacent ranks, smaller values make top ranks dominate. The lesson uses `k = 1` in its worked example so the arithmetic is easy to see.

Worked example — searching for the incident ID, suppose:

- Vector index returns: Section 2 (rank 1), Section 7 (rank 2), Section 6 (rank 3)
- BM25 index returns: Section 6 (rank 1), Section 2 (rank 2), Section 7 (rank 3)

With `k = 1`:

- Section 2: 1/(1+1) + 1/(1+2) = 0.500 + 0.333 = **0.833**
- Section 6: 1/(1+3) + 1/(1+1) = 0.250 + 0.500 = **0.750**
- Section 7: 1/(1+2) + 1/(1+3) = 0.333 + 0.250 = **0.583**

Final order: Section 2, Section 6, Section 7. The intuition is sound: Section 2 was ranked near the top by *both* methods — semantically central and containing the exact term — so it wins. A document found by only one index still gets credit for that appearance; it simply lacks the second contribution, which is exactly the right penalty for one-sided relevance. RRF also degrades gracefully: an index returning junk dilutes, but rarely destroys, a consensus formed by the others.

## Implementing the Retriever

```python
from typing import Any, Dict, List, Protocol, Tuple

class SearchIndex(Protocol):
    def add_document(self, document: Dict[str, Any]) -> None: ...
    def search(self, query: str, top_k: int) -> List[Tuple[Dict[str, Any], float]]: ...

class Retriever:
    """Coordinates several search indexes and fuses their rankings with RRF."""

    def __init__(self, *indexes: SearchIndex):
        if not indexes:
            raise ValueError("At least one index must be provided")
        self._indexes = list(indexes)

    def add_document(self, document: Dict[str, Any]) -> None:
        for index in self._indexes:
            index.add_document(document)

    def search(self, query_text: str, k: int = 3, k_rrf: int = 60):
        # Ask every index for more candidates than we finally return,
        # so fusion has material to work with.
        per_index = [index.search(query_text, k * 2) for index in self._indexes]

        fused: Dict[int, float] = {}
        docs: Dict[int, Dict[str, Any]] = {}
        for results in per_index:
            for rank, (doc, _score) in enumerate(results, start=1):
                key = id(doc) if "id" not in doc else doc["id"]
                docs[key] = doc
                fused[key] = fused.get(key, 0.0) + 1.0 / (k_rrf + rank)

        ranked = sorted(fused.items(), key=lambda pair: pair[1], reverse=True)
        return [(docs[key], score) for key, score in ranked[:k]]
```

Design points to notice:

- **Documents need identity.** Fusion must recognise that the chunk BM25 returned and the chunk the vector index returned are the same chunk. Give every document a stable `id` at index time and key fusion on it; relying on object identity only works if both indexes store the very same dict objects.
- **Over-fetch per index.** Asking each index for exactly `k` results starves fusion: a chunk ranked 4th by both indexes — strong consensus — would never be seen if `k = 3`. Fetching a multiple of `k` per index and cutting after fusion is standard.
- **Scores are discarded on purpose.** The `_score` from each index is ignored; only rank enters the formula. That is RRF's whole point.
- **`k_rrf=60` is the production default.** The lesson's `k = 1` makes differences dramatic for teaching; 60 makes rank differences gentler, which empirically works better when lists are long.

Wiring it up reuses the earlier pieces — chunk once, add every chunk to the retriever (which fans out to both indexes), then search:

```python
retriever = Retriever(vector_index, bm25_index)
for chunk in chunks:
    retriever.add_document({"id": chunk_id(chunk), "content": chunk})

results = retriever.search("what happened with INC-2023-Q4-011?", k=3)
```

(One adaptation is needed in practice: the vector index from Lesson 36 searches by embedding, not raw text. In a unified interface, the vector index embeds the query internally — which is why giving it the embedding helper at construction time is the clean design.)

## Does it actually help?

Recall the motivating failure: vector-only search for the incident ID returned the cybersecurity section first (correct) but a financial analysis section second (irrelevant — it never mentions the incident), ahead of the software engineering section that does. With the hybrid retriever, the top three become the cybersecurity incident report, the software engineering section, and a legal developments section — the two sections that actually discuss the incident now lead, because BM25's exact-match signal promoted them and RRF rewarded their agreement with the semantic ranking. That is the complementary-strengths argument from Lesson 37, demonstrated rather than asserted.

## Extensibility

Because every index implements the same small protocol — `add_document()` and `search()` — adding a new retrieval method is additive, not invasive. A keyword index with different tokenization, a graph-based search over document links, a specialized index for code or tables: implement the interface, pass it to the Retriever constructor, and it participates in fusion automatically. Each index stays focused and independently testable; the Retriever owns only coordination and merging. This is the architecture production hybrid search systems converge on, and it completes the section's arc: chunk well, embed for meaning, index for exact terms, fuse the rankings, and only then prompt CLD with what survives.

## Key takeaways

- A Retriever wraps multiple indexes behind one interface, fanning documents and queries out to all of them.
- Raw scores from different indexes are incommensurable; ranks are comparable, so fuse ranks, not scores.
- RRF scores a document as Σ 1/(k + rank) across indexes; consensus across methods wins, one-sided hits still get partial credit.
- Give documents stable IDs, over-fetch candidates per index, and use `k_rrf = 60` in production.
- Hybrid retrieval fixes the exact-term blind spot of semantic search while keeping its conceptual reach.
- The shared index protocol makes new search methods plug-in additions rather than rewrites.

---

**Previous:** [Lesson 37: BM25 lexical search](../37-bm25-lexical-search/README.md) · **Next:** [Lesson 39: Extended thinking](../39-extended-thinking/README.md) · [Back to module overview](../../README.md)
