# Lesson 38: BM25 lexical search

**Source:** [BM25 lexical search — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/bm25-lexical-search)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Explain where semantic search alone fails and why exact terms need lexical search.
- Describe how BM25 tokenizes, weights rare terms, and scores chunks.
- Implement a small BM25 index with the same shape as the vector index.
- Explain hybrid search: semantic and lexical retrieval merged.

As you build your RAG pipeline, you'll quickly find that semantic search alone doesn't always return your best results. Sometimes you need exact keyword matches that meaning-based search misses. Let's add lexical search with a technique called BM25.

## The Problem with Semantic Search Alone

Say you're searching for a specific incident ID, `INC-2023-Q4-011`, discussed in your report's Cybersecurity and Software Engineering sections. You embed the question and search — and you might get Cybersecurity back (correct, partly by luck) alongside Financial Analysis (wrong), while a section that actually contains the ID is left out.

Why? The identifier contributes almost nothing to your vector. It isn't a concept; it's a label. Semantic search focuses on meaning rather than exact text, so topically nearby sections outrank the chunk that literally answers you.

Identifiers are the extreme case of a general pattern. Product codes, error numbers, part numbers, person and company names, exact contract phrases — whenever your user's term must match *literally*, embeddings blur the very detail that matters. Lexical search has the opposite profile: blind to synonyms and paraphrase, exact on literal terms. Your two methods fail in opposite directions, which is why you'll run both.

## Hybrid Search Strategy

Your strategy is simple to state: run semantic and lexical search in parallel over the same chunks, then merge the results.

- **Semantic search** finds conceptually related content using embeddings, even when the wording differs.
- **Lexical search** finds exact keyword matches using classic text search.
- **Merged results** combine both for better overall relevance.

Merging has to reconcile two score scales that mean different things — its own small design problem, and the subject of your next lesson. For the lexical half, your standard algorithm is BM25 (Best Match 25), the ranking function behind decades of search engines. It's worth understanding rather than treating as a black box, because its behavior is easy for you to reason about and debug.

## How BM25 Works

BM25 scores a chunk against your query in four steps:

1. **Tokenize the query** — break the question into individual terms. You do the same to every chunk at index time: roughly, lowercase words and identifiers split on punctuation and whitespace. How you treat hyphens matters: ideally `INC-2023-Q4-011` survives as a recognizable term, or at least as distinctive pieces.
2. **Count term frequency** — see how often each term appears in each chunk, and in how many chunks overall.
3. **Weight terms by rarity** — this is inverse document frequency. A term in nearly every chunk, like "a" or "the," tells you almost nothing about which chunk you want, so it gets a tiny weight. A term in one or two chunks, like your incident ID, is a near-perfect pointer, so it gets a large one.
4. **Score documents** — sum, over your query terms, rarity weight × a saturating function of in-chunk frequency, adjusted for chunk length. Chunks containing more of your higher-weighted terms rank higher.

Two refinements separate BM25 from naive counting. *Saturation*: the tenth occurrence of a term adds much less than the second, so keyword stuffing earns diminishing returns. *Length normalization*: a long chunk gets some discount, since it contains more of every term by sheer size.

Keep this intuition: BM25 rewards chunks containing your query's rare terms, repeatedly but with diminishing credit, without letting long chunks win by bulk. For your incident query, the ID's rarity weight dominates, so chunks containing it float to the top whatever else they discuss.

## Implementing BM25 Search

Let's build it. Give your BM25 index the same shape as your vector index — add payloads, search, get ranked results — so you can swap and combine the two retrievers uniformly:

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

Now use it exactly as you used your vector store — create it, add your chunks, search it:

```python
lexical = BM25Index()
for chunk in chunks:
    lexical.add_document({"content": chunk})

for score, payload in lexical.search("What happened with INC-2023-Q4-011?", k=3):
    print(f"{score:.2f}  {payload['content'][:200]!r}\n")
```

That consistent `add_document()` / `search()` API is what makes running both systems together easy. Notice, too, that your tokenizer keeps hyphenated identifiers together as single terms — a deliberate choice. Splitting `INC-2023-Q4-011` into `inc`, `2023`, `q4`, `011` would still work, since the pieces are jointly rare, but keeping it whole makes your match exact and its rarity weight maximal. Tokenization decisions like this are where you win or lose lexical quality on technical corpora. Leave `k1` (saturation) and `b` (length normalization) at their well-tested defaults until measurements tell you otherwise. In production you wouldn't hand-roll this — OpenSearch and similar engines give you BM25 natively — but the mechanics are the same.

## Better Search Results

Run the incident query through BM25 and your ranking corrects itself. The Software Engineering and Cybersecurity sections — the ones actually containing `INC-2023-Q4-011` — come back on top, and the semantically adjacent Financial Analysis section drops out. Your rare-term weighting did exactly what you designed it to do.

Neither retriever suffices alone, though. BM25 can't find your refunds chunk for "getting my money back"; embeddings can't be trusted with incident IDs.

## Next Steps

You now have both systems working independently. Your next step is to merge their results into one pipeline — semantic understanding plus keyword precision — which is the configuration most production RAG systems actually run, and a more robust search experience for your users.

## Key takeaways

- Semantic search blurs exact identifiers; lexical search misses paraphrase. Their failures are complementary.
- BM25 weights query terms by rarity, saturates repeated occurrences, and normalizes for chunk length.
- Rare terms like incident IDs dominate BM25 scores, which is precisely the behavior you want.
- Tokenization choices (e.g. keeping hyphenated IDs whole) materially affect lexical quality.
- Give lexical and vector indexes the same interface so hybrid merging is straightforward.

---

[← Previous: Lesson 37 — Implementing the RAG flow](../37-implementing-the-rag-flow/README.md) · [Module index](../../README.md) · [Next: Lesson 39 — A multi-search RAG pipeline →](../39-a-multi-search-rag-pipeline/README.md)
