# A Multi-Index RAG Pipeline

> **Source:** [A Multi-Index RAG pipeline on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/a-multi-index-rag-pipeline) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson: download `notebooks.zip` and `report.zip` from the Downloads section at the end of the lesson, unzip them, and put `005_hybrid.ipynb` and `report.md` in the same folder as your `.env` file. The notebook needs the VoyageAl library and API key from the Text embeddings lesson. Your search results can differ from the ones shown here, because the notebook uses a newer embedding model. Use Python 3.14 or earlier, because the VoyageAl library doesn't support Python 3.15 yet. To try this lesson's search, run `retriever.search("what happened with INC-2023-Q4-011?", 3)` in the notebook's last cell.

## Objectives

- Combine semantic (vector) and lexical (BM25) search behind one Retriever interface.
- Explain why raw scores from different indexes cannot be merged directly.
- Apply reciprocal rank fusion (RRF) by hand to two ranked lists.
- Implement the Retriever: fan documents out to all indexes, fan queries out, fuse ranks.
- Describe why the shared index interface makes the architecture extensible.

We've built separate implementations for semantic search (using vector embeddings) and lexical search (using BM25). Now it's time to combine them into a unified search pipeline that leverages the strengths of both approaches.

## The Multi-Index Architecture

Both our VectorIndex and BM25Index classes share nearly identical APIs — they both have `add_document()` and `search()` methods. This consistency makes it straightforward to wrap them together in a new class called Retriever.

The Retriever acts as a coordinator that forwards user queries to both indexes, collects their results, and merges them using a technique called reciprocal rank fusion. At index time it forwards each document to every index; at search time it forwards the query to every index and merges what comes back. The rest of your application talks to the Retriever and never needs to know how many indexes sit behind it.

## Understanding Reciprocal Rank Fusion

Merging results from different search methods isn't as simple as just concatenating lists. Each method uses different scoring systems, so we need a way to normalize and combine their rankings fairly.

Think about what the two indexes actually report. Your vector index returns cosine distances — lower is better, roughly 0 to 2. Your BM25 index returns scores where higher is better, unbounded and corpus-dependent. A BM25 score of 0.78 and a cosine distance of 0.23 can't be added, compared, or thresholded against each other in any meaningful way. Normalizing each score range into 0–1 is possible but fragile — the distributions differ, and one index's confident top hit can be flattened by another's spread.

The robust observation is that while *scores* are incomparable, *ranks* are not. Rank 1 means "this index's best guess" in both systems. Fusion methods that operate on ranks sidestep score calibration entirely.

Here's how reciprocal rank fusion works with an example. Let's say we search for information about "INC-2023-Q4-011" and get these results:

- VectorIndex returns: Section 2 (rank 1), Section 7 (rank 2), Section 6 (rank 3)
- BM25Index returns: Section 6 (rank 1), Section 2 (rank 2), Section 7 (rank 3)

We combine these into a single table showing each text chunk's rank from both indexes, then apply the RRF formula:

```text
RRF_score(d) = Σ(1 / (k + rank_i(d)))
```

Where k is a constant (often 60, but we'll use 1 for clearer results) and rank_i(d) is the rank of document d in the i-th ranking. Larger values of k flatten the difference between adjacent ranks; smaller values make top ranks dominate.

For our example:

- Section 2: 1.0/(1+1) + 1.0/(1+2) = 0.833
- Section 7: 1.0/(1+2) + 1.0/(1+3) = 0.583
- Section 6: 1.0/(1+3) + 1.0/(1+1) = 0.75

The final ranking becomes: Section 2 (0.833), Section 6 (0.75), Section 7 (0.583). This makes intuitive sense — Section 2 performed well in both indexes, so it rises to the top. It was ranked near the top by *both* methods: semantically central and containing the exact term.

Notice what happens to a document found by only one index: it still gets credit for that appearance, it just lacks the second contribution — exactly the right penalty for one-sided relevance. RRF also degrades gracefully: an index returning junk dilutes, but rarely destroys, a consensus formed by the others.

## Implementation Details

The Retriever class wraps multiple search indexes and provides a unified interface:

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

        fused: Dict[Any, float] = {}
        docs: Dict[Any, Dict[str, Any]] = {}
        for results in per_index:
            for rank, (doc, _score) in enumerate(results, start=1):
                key = doc.get("id", id(doc))
                docs[key] = doc
                fused[key] = fused.get(key, 0.0) + 1.0 / (k_rrf + rank)

        ranked = sorted(fused.items(), key=lambda pair: pair[1], reverse=True)
        return [(docs[key], score) for key, score in ranked[:k]]
```

A few design points to notice:

- **Your documents need identity.** Fusion has to recognize that the chunk BM25 returned and the chunk the vector index returned are the same chunk. Give every document a stable `id` at index time and key your fusion on it; relying on object identity only works if both indexes store the very same dict objects.
- **Over-fetch per index.** If you ask each index for exactly `k` results, you starve fusion: a chunk ranked 4th by both indexes — strong consensus — would never be seen if `k = 3`. Fetching a multiple of `k` per index and cutting after fusion is standard.
- **Scores are discarded on purpose.** The `_score` from each index is ignored; only rank enters the formula. That's RRF's whole point.
- **`k_rrf=60` is the production default.** Using `k = 1` makes differences dramatic for teaching; 60 makes rank differences gentler, which empirically works better when your lists are long.

Wiring it up reuses the earlier pieces — you chunk once, add every chunk to the retriever (which fans out to both indexes), then search:

```python
retriever = Retriever(vector_index, bm25_index)
for chunk in chunks:
    retriever.add_document({"id": chunk_id(chunk), "content": chunk})

results = retriever.search("what happened with INC-2023-Q4-011?", k=3)
```

One adaptation you'll need in practice: the vector index from the earlier lesson searches by embedding, not raw text. In a unified interface, the vector index embeds the query internally — which is why giving it the embedding helper at construction time is the clean design.

The key insight is that by maintaining consistent APIs across different search implementations, we can easily combine them without tight coupling.

## Testing the Hybrid Approach

Remember our earlier problem where searching for "what happened with INC-2023-Q4-011?" returned unexpected results from the vector-only approach? The cybersecurity incident (Section 10) came first, but financial analysis (Section 3) came second instead of the more relevant software engineering section.

With our hybrid retriever, we now get much better results:

- Section 10: Cybersecurity Analysis — Incident Response Report (most relevant)
- Section 2: Software Engineering — Project Phoenix Stability Enhancements (second most relevant)
- Section 5: Legal Developments (third)

The two sections that actually discuss the incident now lead, because BM25's exact-match signal promoted them and RRF rewarded their agreement with the semantic ranking.

This demonstrates how combining semantic and lexical search can overcome the limitations of either approach used alone.

## Extensibility

The beauty of this architecture is its extensibility. Since all indexes implement the same SearchIndex protocol with `add_document()` and `search()` methods, you can easily add new search methodologies.

Want to add a keyword-based index? A graph-based search? A specialized domain index? Just implement the same interface and the Retriever will automatically incorporate it into the fusion process.

This modular approach keeps each search implementation focused and testable while providing a clean way to combine their strengths in the final system. It's the architecture production hybrid search systems converge on, and it completes this section's arc: chunk well, embed for meaning, index for exact terms, fuse the rankings, and only then prompt CLD with what survives.

## Key takeaways

- A Retriever wraps multiple indexes behind one interface, fanning documents and queries out to all of them.
- Raw scores from different indexes are incommensurable; ranks are comparable, so you fuse ranks, not scores.
- RRF scores a document as Σ 1/(k + rank) across indexes; consensus across methods wins, and one-sided hits still get partial credit.
- Give documents stable IDs, over-fetch candidates per index, and use `k_rrf = 60` in production.
- Hybrid retrieval fixes the exact-term blind spot of semantic search while keeping its conceptual reach.
- The shared index protocol makes new search methods plug-in additions rather than rewrites.

---

**Previous:** [Lesson 37: BM25 lexical search](../37-bm25-lexical-search/README.md) · **Next:** [Lesson 39: Extended thinking](../39-extended-thinking/README.md) · [Back to module overview](../../README.md)
