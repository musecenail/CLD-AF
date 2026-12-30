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

When you build a RAG pipeline, you soon hit a case semantic search handles badly: a question that hinges on one exact string. For that, you add a second kind of search — lexical search, powered by an algorithm called BM25 — alongside the embeddings you already have.

## The Problem with Semantic Search Alone

Suppose you ask about one specific incident, `INC-2023-Q4-011`. That identifier appears in the sections you want, yet semantic search can return merely topically similar sections that never mention it — Cybersecurity and Financial Analysis, say, instead of Cybersecurity and Software Engineering.

Why does this happen? Embeddings are built to capture meaning, and they deliberately blur exact tokens into that meaning. The surrounding words in your question — incident, happened, quarter — can dominate the vector, so general discussion of incidents outranks the passage carrying the one string that matters.

This is structural, not a tuning bug. Rare identifiers, part numbers, error codes, names, and quoted phrases are exactly the tokens whose precise identity is the information. You need a method that respects the words themselves.

## Hybrid Search Strategy

The fix is not to replace semantic search. You run two searches side by side and merge what they return:

- **Semantic search** — embeddings and a vector store, matching on meaning
- **Lexical search** — classic text search, matching on exact terms
- **Merge results** — combine both lists so you get better coverage than either alone

Each method fails on the opposite input: conceptual questions favor vectors, exact-term questions favor lexical search, and most real questions carry both signals.

## How BM25 Works

BM25 — short for Best Match 25 — is the standard lexical ranking algorithm in RAG pipelines. It scores each chunk against your query term by term. Here is the shape of it:

1. **Tokenize the query** — split the question into individual terms.
2. **Count term frequency** — check how often each term appears in a chunk. More occurrences suggest the chunk is about that term, but with diminishing returns: the tenth occurrence adds far less than the second.
3. **Weight terms by rarity** — a term's importance comes from how rare it is across the whole corpus, its inverse document frequency. Words that appear nearly everywhere, like "the" or "report", discriminate nothing and get weighted near zero. A term found in only a couple of chunks gets weighted heavily.
4. **Find best matches** — rank chunks by the summed score, favoring chunks with more of the higher-weighted terms. Scores are also adjusted for chunk length, so a long chunk does not win just by containing more words by chance.

In "a INC-2023-Q4-011", "a" might appear five times and matter little; the identifier appears once and matters enormously. That weighting emerges from corpus statistics — no stopword list, and no need to tell BM25 identifiers matter.

Two consequences follow. First, BM25 needs those corpus statistics, so you build the index over the full chunk set before you search, and scores shift as the corpus grows. Like embedding, it is an offline indexing step with a fast query path.

Second, tokenization is a design decision: BM25 only sees your tokenizer's terms. Is `INC-2023-Q4-011` one token or four? Either works if indexing and querying split consistently. Give code identifiers, SKUs, and filenames a deliberate choice, and inspect tokens first when lexical search mysteriously misses.

## Implementing BM25 Search

You set BM25 up the same way you set up your semantic index — create the store, add your chunks, then search:

```python
# Create a BM25 store
lexical = BM25Index()

# Add documents to the store
for chunk in chunks:
    lexical.add_document({"content": chunk})

# Search the store
hits = lexical.search("What happened with INC-2023-Q4-011?", 3)
for document, score in hits:
    print(f"score={score:.2f}", document["content"][:120].replace("\n", " "))
```

Both indexes expose `add_document()` and `search()`. Underneath, the vector `search` takes an embedding while BM25's takes raw text (tokenization is internal) — a wrapper will hide that next lesson.

Also keep in mind that the scores are not comparable across methods. BM25 scores are unbounded relevance weights; vector results come back as cosine distances. Comparing the raw numbers to merge the lists would be meaningless — you merge by rank instead, as you will see next.

## Better Search Results

Now run that same incident query through BM25. Where semantic search returned topically plausible sections with no identifier in them, BM25 puts the chunks that actually contain `INC-2023-Q4-011` at the top.

The algorithm has recognized the identifier as a rare, important term, so documents containing it rank well above documents that only share the common words from your question.

## Next Steps

You now have both systems working independently: semantic search for contextual understanding, lexical search for the precision of exact term matching.

Next, you merge their results into one hybrid pipeline. Their similar APIs make parallel querying and combining ranked lists straightforward.

## Key takeaways

- Semantic search blurs exact tokens into meaning, so identifiers, codes, and names can be missed.
- BM25 scores chunks by term frequency, term rarity across the corpus, and length normalization.
- Rare terms automatically dominate BM25 ranking — no stopword list or manual weighting needed.
- A BM25 index mirrors the vector index interface: add documents offline, search by query text.
- BM25 scores and cosine distances are incommensurable; merge by rank, not raw score.
- Tokenization choices decide what can match — keep indexing and query tokenization consistent, especially for identifiers.

---

**Previous:** [Lesson 38: Implementing the RAG Flow](../38-implementing-the-rag-flow/README.md) · **Next:** [Lesson 40: A Multi-Index RAG Pipeline](../40-a-multi-index-rag-pipeline/README.md) · [Back to Module 12 index](../../README.md)
