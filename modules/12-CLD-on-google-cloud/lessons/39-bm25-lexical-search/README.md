# Lesson 39: BM25 Lexical Search

> **Source:** [BM25 lexical search — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/bm25-lexical-search)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain the class of queries where semantic search alone fails.
- Describe how BM25 weights terms by rarity and frequency.
- Build a BM25 index with the same interface as the vector index.
- State why hybrid search combines both methods instead of choosing one.

## Where meaning-based search lets you down

Semantic search is excellent at "find text about this topic" and surprisingly weak at "find text containing this exact string." Ask about a specific incident identifier — say `INC-2023-Q4-011` — and the embedding of your question is dominated by the surrounding words: incident, happened, quarter. Sections discussing incidents in general may outrank the sections that actually mention that identifier, even though the identifier is the entire point of the question.

The failure is structural, not a tuning problem. Embeddings deliberately blur exact tokens into topical meaning; rare identifiers, part numbers, error codes, names, and quoted phrases are precisely the tokens whose exact identity carries the information. A search method that respects exact terms is not a nostalgic extra — it covers the semantic method's blind spot.

## Lexical search and BM25

**Lexical search** matches on the words themselves. The workhorse algorithm is **BM25** (Best Match 25), a ranking function from information retrieval that scores a document against a query by looking at each query term:

1. **Tokenize** the question into terms.
2. **Term frequency:** how often does each term appear in this chunk? More occurrences suggest the chunk is about that term — with diminishing returns, so the tenth occurrence adds far less than the second.
3. **Inverse document frequency:** how rare is the term across the whole corpus? A term appearing in nearly every chunk ("the", "report", "year") discriminates nothing and is weighted near zero. A term appearing in two chunks (`INC-2023-Q4-011`) is a fingerprint and is weighted heavily.
4. **Length normalization:** longer chunks contain more terms by chance, so scores are adjusted so bulk alone does not win.

Multiply those intuitions together per term, sum over the query, and rank chunks by total score. The elegance of BM25 is that rarity weighting emerges from corpus statistics: you never maintain a stopword list or tell it identifiers matter — a term that appears almost nowhere automatically dominates the ranking when it does appear.

That also implies a dependency: BM25 needs corpus statistics, so the index must be built over the full chunk set before searching, and scores shift as the corpus grows. Like embeddings, it is an offline indexing step with a fast query path.

## Implementing it beside the vector index

The course wraps BM25 in an index class mirroring the vector index interface — add documents, then search with a query string and a result count:

```python
lexical = BM25Index()
for chunk in chunks:
    lexical.add_document({"content": chunk})

hits = lexical.search("What happened with INC-2023-Q4-011?", k=3)
for document, score in hits:
    print(f"score={score:.2f}", document["content"][:120].replace("\n", " "))
```

Two interface details matter for what comes next:

- The vector index's `search` takes an embedding; the BM25 index's takes raw text, because tokenization is internal. A unifying wrapper will hide that difference.
- Scores are not comparable across methods. BM25 scores are unbounded relevance weights; vector results are cosine distances. Any attempt to merge by comparing raw numbers is meaningless — the next lesson merges by *rank* instead.

Run the incident query through both indexes and compare. Where semantic search returned topically plausible but identifier-free sections, BM25 puts the chunks actually containing `INC-2023-Q4-011` at the top. Neither result set is "the truth" — each is one lens. Questions phrased conceptually favor the vector lens; questions anchored on exact terms favor the lexical one; most real questions contain both signals.

## Tokenization is a design decision

BM25 sees the world through its tokenizer, so how text is split into terms shapes what can match. Identifiers with hyphens, underscores, or mixed case raise real questions: is `INC-2023-Q4-011` one token or four? If the tokenizer splits on hyphens at index time but a user pastes the full identifier, matching still works if the query is split the same way — consistency between indexing and querying is what counts. Code identifiers, SKUs, and filenames each deserve a deliberate tokenization choice rather than a default split on whitespace and punctuation. When lexical search mysteriously misses, inspect the tokens before blaming the algorithm.

## Why hybrid, not either/or

It is tempting to pick the method that wins your demo query. Resist: the two methods fail on opposite inputs, so running both and merging results — **hybrid search** — is more robust than either alone across the long tail of real questions. The architecture is simple: same chunks into both indexes at build time; at query time, search both in parallel and fuse the ranked lists. Fusion is the only non-obvious step, and it is the next lesson.

## Key takeaways

- Semantic search blurs exact tokens into meaning, so identifiers, codes, and names can be missed.
- BM25 scores chunks by term frequency, term rarity across the corpus, and length normalization.
- Rare terms automatically dominate BM25 ranking — no stopword list or manual weighting needed.
- A BM25 index mirrors the vector index interface: add documents offline, search by query text.
- BM25 scores and cosine distances are incommensurable; merge by rank, not raw score.
- Tokenization choices decide what can match — keep indexing and query tokenization consistent, especially for identifiers.

---

**Previous:** [Lesson 38: Implementing the RAG Flow](../38-implementing-the-rag-flow/README.md) · **Next:** [Lesson 40: A Multi-Index RAG Pipeline](../40-a-multi-index-rag-pipeline/README.md) · [Back to Module 12 index](../../README.md)
