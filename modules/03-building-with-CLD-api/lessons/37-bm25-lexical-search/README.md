# BM25 Lexical Search

> **Source:** [BM25 lexical search on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/bm25-lexical-search) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson (`004_bm25.ipynb` plus the sample `report.md`); the lesson asks you to fill in the notebook's last three cells yourself.

## Objectives

- Explain where semantic search alone fails: exact terms such as IDs, codes, and rare names.
- Describe hybrid search — running semantic and lexical search in parallel and merging results.
- Walk through how BM25 scores documents: tokenize, count term frequency, weight by rarity, rank.
- Implement a BM25 index over the same chunks used for semantic search and query it.
- State the complementary strengths of the two methods and when each dominates.

## The blind spot of semantic search

Embeddings capture what a passage is *about*. That is their strength and their weakness. Consider searching a report for a specific incident identifier, something like `INC-2023-Q4-011`. The user does not want passages that are conceptually about incidents; they want the passage that mentions *that* incident. But an embedding has no special respect for exact character sequences. The identifier contributes a little signal to the chunk's overall meaning, diluted by everything else in the chunk, and a question containing the identifier embeds mostly as "a question about an incident." Semantic search can therefore return a thematically related section — financial analysis, say — that never mentions the incident at all, ranked alongside or even above the section that does.

This failure mode shows up wherever exact strings carry the meaning:

- Incident, ticket, order, and part numbers
- Error codes and log signatures
- Rare proper names, product names, and acronyms
- Specific phrases a user quotes back at the system

For conceptual questions ("what did the engineering team focus on?") semantic search is excellent. For lookups ("what happened with INC-2023-Q4-011?") it is the wrong tool. A robust RAG system needs both.

## Hybrid search

The fix is not to choose, but to run both searches in parallel over the same chunks and merge their results:

- **Semantic search** (embeddings + vector store) finds conceptually related content, including paraphrases that share no words with the question.
- **Lexical search** (classic term matching, here BM25) finds chunks containing the question's actual terms, especially rare ones.
- **Merging** combines the two ranked lists into one result set that covers both kinds of relevance.

This lesson builds the lexical half. The next lesson covers merging.

## How BM25 works

BM25 — "Best Match 25," from the family of Okapi BM25 ranking functions used by search engines for decades — scores how well a document matches a query based on the query's terms. Conceptually it works in four steps:

1. **Tokenize the query.** Break the question into terms. "What happened with INC-2023-Q4-011?" yields terms including "what," "happened," and the identifier as a single token.
2. **Count term frequencies.** For each term, look at how often it appears — both within each chunk and across the whole corpus. Common words like "a" or "what" appear everywhere; the identifier appears perhaps once or twice in the entire report.
3. **Weight terms by rarity.** This is the heart of BM25, inherited from TF-IDF thinking: a term's importance is inversely related to how common it is. "The" tells you nothing about which chunk is relevant, so it gets near-zero weight. A term occurring in only one or two chunks is highly discriminating, so it gets a large weight. BM25 also accounts for how often the term appears *within* a chunk (more occurrences, more relevance, with diminishing returns) and normalizes for chunk length (a long chunk should not win merely by containing more words).
4. **Rank chunks by weighted term matches.** Chunks containing the high-weight terms, especially multiple times, score highest.

The effect is exactly what the incident-ID case needs: the rare identifier dominates the score, common question words barely matter, and chunks actually containing the ID rise to the top.

## Implementing BM25 over your chunks

The interface deliberately mirrors the vector store from Lesson 36 — add documents, then search with a query and a result count — so the two indexes can later be queried side by side. The lesson provides a `BM25Index` class in the notebook; an equivalent sketch:

```python
import math
import re
from collections import Counter

def tokenize(text):
    return re.findall(r"[a-z0-9]+(?:-[a-z0-9]+)*", text.lower())

class BM25Index:
    def __init__(self, k1=1.5, b=0.75):
        self.k1, self.b = k1, b
        self.documents = []
        self.term_freqs = []      # per-document Counter of terms
        self.doc_freq = Counter() # how many documents contain each term

    def add_document(self, document):
        terms = tokenize(document["content"])
        self.documents.append(document)
        self.term_freqs.append(Counter(terms))
        for term in set(terms):
            self.doc_freq[term] += 1

    def search(self, query, top_k=3):
        n_docs = len(self.documents)
        avg_len = sum(sum(tf.values()) for tf in self.term_freqs) / max(n_docs, 1)
        scores = []
        for doc, tf in zip(self.documents, self.term_freqs):
            doc_len = sum(tf.values())
            score = 0.0
            for term in tokenize(query):
                if term not in tf:
                    continue
                # Rarity weight: rare terms count for much more
                idf = math.log(1 + (n_docs - self.doc_freq[term] + 0.5)
                               / (self.doc_freq[term] + 0.5))
                # Frequency within the doc, with saturation + length norm
                freq = tf[term]
                denom = freq + self.k1 * (1 - self.b + self.b * doc_len / avg_len)
                score += idf * freq * (self.k1 + 1) / denom
            scores.append((doc, score))
        scores.sort(key=lambda pair: pair[1], reverse=True)
        return scores[:top_k]
```

Two parameters tune the behaviour: `k1` controls how quickly repeated occurrences of a term saturate (the tenth mention adds far less than the second), and `b` controls how strongly chunk length is normalized. The defaults above are the conventional starting point; most applications never change them.

Usage over the report chunks:

```python
chunks = chunk_by_section(report_text)

bm25_store = BM25Index()
for chunk in chunks:
    bm25_store.add_document({"content": chunk})

results = bm25_store.search("What happened with INC-2023-Q4-011?", top_k=3)
for doc, score in results:
    print(f"{score:.3f}\n{doc['content'][:200]}\n----")
```

Where semantic search let an unrelated section slip in, BM25 returns the sections that actually contain the identifier — in the lesson's run, the software engineering and cybersecurity sections lead the results, because both mention the incident. Note the score direction: BM25 scores are higher-is-better, unlike cosine distance where lower is better. Keeping track of which direction each index reports is essential when you merge them.

A tokenization detail worth noticing: the regex above keeps hyphenated identifiers like `inc-2023-q4-011` together as one token. If your tokenizer split on hyphens, the ID would shatter into common pieces ("2023," "q4") and lose its discriminating power. How you tokenize determines what exact-match search can find, so design it around the identifiers your corpus actually contains.

## Why the combination wins

BM25's strengths are the mirror image of semantic search's:

- Rare, specific terms get high weight; common words are effectively ignored.
- Matching is exact and explainable — a chunk ranked because it contains the term, full stop.
- It excels on technical vocabulary, IDs, and quoted phrases.
- It has no notion of meaning, so paraphrases and synonyms are invisible to it.

Semantic search understands context and concept but can miss the exact string; lexical search nails the exact string but understands nothing. Neither is a replacement for the other. Running both and merging — hybrid search — covers conceptual questions and specific lookups in one system, which is what production RAG pipelines do. The merging mechanics are the next lesson.

## Key takeaways

- Semantic search fails on exact terms — IDs, codes, rare names — because embeddings encode topic, not literal strings.
- Hybrid search runs semantic and lexical search in parallel over the same chunks and merges the results.
- BM25 tokenizes the query, weights terms by rarity across the corpus, rewards within-chunk frequency with saturation, and normalizes for chunk length.
- Rare terms dominate BM25 scores; common words contribute almost nothing — exactly right for identifier lookups.
- BM25 scores are higher-is-better; cosine distance is lower-is-better. Track directions before merging.
- Tokenization choices decide what exact match can find; keep identifiers intact as single tokens.

---

**Previous:** [Lesson 36: Implementing the RAG flow](../36-implementing-the-rag-flow/README.md) · **Next:** [Lesson 38: A multi-index RAG pipeline](../38-a-multi-index-rag-pipeline/README.md) · [Back to module overview](../../README.md)
