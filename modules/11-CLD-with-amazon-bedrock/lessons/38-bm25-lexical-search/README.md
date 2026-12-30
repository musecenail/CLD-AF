# Lesson 38: BM25 lexical search

**Source:** [BM25 lexical search — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/bm25-lexical-search)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Explain where semantic search alone fails and why exact terms need lexical search.
- Describe how BM25 tokenizes, weights rare terms, and scores chunks.
- Implement a small BM25 index with the same shape as the vector index.
- Explain hybrid search: semantic and lexical retrieval merged.

## The failure that motivates BM25

Semantic search matches meaning, and meaning is sometimes exactly what you do *not* want matched. Suppose a user asks about a specific incident, `INC-2023-Q4-011`, which is discussed in the report's Cybersecurity and Software Engineering sections. Embed that question and search: the identifier contributes almost nothing to the vector — it is not a concept, it is a label — so retrieval returns sections that are topically nearby, perhaps Cybersecurity (correct by luck) and Financial Analysis (wrong), while a section that actually contains the incident ID is left out. The chunk that literally answers the question lost to chunks that merely resemble it.

Identifiers are the extreme case of a general pattern. Product codes, error numbers, part numbers, person and company names, exact phrases from a contract: whenever the user's term must match *literally*, embeddings blur the very detail that matters. Lexical (keyword) search has the opposite profile — blind to synonyms and paraphrase, exact on literal terms. The two methods fail in opposite directions, which is why production RAG systems run both.

## Hybrid search

The strategy is simple to state: run semantic search and lexical search in parallel over the same chunks, then merge the two ranked lists into one result set. Semantic retrieval contributes conceptually related material even when wording differs; lexical retrieval contributes chunks containing the exact terms. Merging — the subject of the next lesson — has to reconcile two score scales that mean different things, which is its own small design problem.

For the lexical half, the standard algorithm is **BM25** (Best Matching 25), the ranking function behind decades of search engines. It is worth understanding rather than treating as a black box, because its behavior is easy to reason about and debug.

## How BM25 works

BM25 scores a chunk against a query in four conceptual steps:

1. **Tokenize** the query (and, at index time, every chunk) into terms — roughly, lowercase words and identifiers split on punctuation and whitespace. How tokenization treats hyphens matters: `INC-2023-Q4-011` should ideally survive as a recognizable term, or at least as distinctive pieces.
2. **Count term frequency** — how often each term appears in each chunk, and in how many chunks overall.
3. **Weight terms by rarity** (inverse document frequency). A term appearing in nearly every chunk, like "the" or "a," carries almost no information about which chunk you want, so it gets a tiny weight. A term appearing in one or two chunks, like the incident ID, is a near-perfect pointer, so it gets a large weight.
4. **Score chunks** by summing, over query terms, rarity weight × a saturating function of in-chunk frequency, adjusted for chunk length. Two refinements distinguish BM25 from naive counting: *saturation* — the tenth occurrence of a term adds much less than the second, so keyword stuffing has diminishing returns — and *length normalization* — a long chunk gets some discount, because it contains more of every term by sheer size.

The intuition to keep: BM25 rewards chunks that contain the query's rare terms, repeatedly but with diminishing credit, without letting long chunks win by bulk. For the incident query, the ID's rarity weight dominates, so chunks containing it float to the top regardless of what else they discuss.

## Implementing a BM25 index

Mirror the vector index's interface — add payloads, search, get ranked results — so the two retrievers can be swapped and combined uniformly. A compact implementation:

```python
import math, re
from collections import Counter

def tokenize(text):
    return re.findall(r"[a-z0-9]+(?:-[a-z0-9]+)*", text.lower())

class BM25Index:
    def __init__(self, k1=1.5, b=0.75):
        self.k1, self.b = k1, b          # saturation and length-norm knobs
        self.docs = []                   # list of (payload, Counter, length)
        self.doc_freq = Counter()        # term -> #docs containing it

    def add_document(self, payload):
        tokens = tokenize(payload["content"])
        counts = Counter(tokens)
        self.docs.append((payload, counts, len(tokens)))
        for term in counts:
            self.doc_freq[term] += 1

    def search(self, query, k=3):
        n = len(self.docs)
        avg_len = sum(d[2] for d in self.docs) / max(n, 1)
        results = []
        for payload, counts, length in self.docs:
            score = 0.0
            for term in tokenize(query):
                if term not in counts:
                    continue
                df = self.doc_freq[term]
                idf = math.log(1 + (n - df + 0.5) / (df + 0.5))
                tf = counts[term]
                denom = tf + self.k1 * (1 - self.b + self.b * length / avg_len)
                score += idf * tf * (self.k1 + 1) / denom
            results.append((score, payload))
        results.sort(key=lambda pair: pair[0], reverse=True)
        return results[:k]
```

Usage parallels the vector store:

```python
lexical = BM25Index()
for chunk in chunks:
    lexical.add_document({"content": chunk})

for score, payload in lexical.search("What happened with INC-2023-Q4-011?", k=3):
    print(f"{score:.2f}  {payload['content'][:200]!r}\n")
```

Note the tokenizer keeps hyphenated identifiers together as single terms — a deliberate choice, since splitting `INC-2023-Q4-011` into `inc`, `2023`, `q4`, `011` would still work (the pieces are jointly rare) but keeping it whole makes the match exact and the rarity weight maximal. Tokenization decisions like this are where lexical search quality is won or lost on technical corpora. The constants `k1` (term-frequency saturation) and `b` (length normalization strength) have well-tested defaults; leave them alone until measurements say otherwise. In production you would not hand-roll this — OpenSearch and similar engines provide BM25 natively — but the mechanics are the same.

## What changes in the results

Run the incident query through BM25 and the ranking corrects itself: the Software Engineering and Cybersecurity sections — the ones actually containing `INC-2023-Q4-011` — come back on top, and the semantically-adjacent Financial Analysis section drops out. The rare-term weighting did exactly what it is designed to do.

Neither retriever alone is sufficient. BM25 cannot find the refunds chunk for "getting my money back"; embeddings cannot be trusted with incident IDs. The next lesson merges the two into a single pipeline, which is the configuration most production RAG systems actually run.

## Key takeaways

- Semantic search blurs exact identifiers; lexical search misses paraphrase. Their failures are complementary.
- BM25 weights query terms by rarity, saturates repeated occurrences, and normalizes for chunk length.
- Rare terms like incident IDs dominate BM25 scores, which is precisely the behavior you want.
- Tokenization choices (e.g. keeping hyphenated IDs whole) materially affect lexical quality.
- Give lexical and vector indexes the same interface so hybrid merging is straightforward.

---

[← Previous: Lesson 37 — Implementing the RAG flow](../37-implementing-the-rag-flow/README.md) · [Module index](../../README.md) · [Next: Lesson 39 — A multi-search RAG pipeline →](../39-a-multi-search-rag-pipeline/README.md)
