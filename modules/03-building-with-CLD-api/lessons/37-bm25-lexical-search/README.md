# BM25 Lexical Search

> **Source:** [BM25 lexical search on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/bm25-lexical-search) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson: download `notebooks.zip` and `report.zip` from the Downloads section at the end of the lesson, unzip them, and put `004_bm25.ipynb` and `report.md` in the same folder as your `.env` file. As you follow this lesson, fill in the notebook's last three cells.

## Objectives

- Explain where semantic search alone fails: exact terms such as IDs, codes, and rare names.
- Describe hybrid search — running semantic and lexical search in parallel and merging results.
- Walk through how BM25 scores documents: tokenize, count term frequency, weight by rarity, rank.
- Implement a BM25 index over the same chunks used for semantic search and query it.
- State the complementary strengths of the two methods and when each dominates.

When building RAG pipelines, you'll quickly discover that semantic search alone doesn't always return the best results. Sometimes you need exact term matches that semantic search might miss. The solution is to combine semantic search with lexical search using a technique called BM25.

## The Problem with Semantic Search Alone

Let's say you're searching for a specific incident ID like "INC-2023-Q4-011" in a document. While semantic search excels at understanding context and meaning, it might return sections that are semantically related but don't actually contain the exact term you're looking for.

In the lesson's example, semantic search returned the cybersecurity section (which does contain the incident ID) but also returned a financial analysis section that doesn't mention the incident at all. This happens because semantic search focuses on conceptual similarity rather than exact term matching.

Think about why. An embedding captures what a passage is *about*, and it has no special respect for exact character sequences. The identifier contributes a little signal to the chunk's overall meaning, diluted by everything else in the chunk, and a question containing the identifier embeds mostly as "a question about an incident." So a thematically related section can rank alongside — or even above — the section that actually mentions the incident.

You'll hit this failure mode wherever exact strings carry the meaning:

- Incident, ticket, order, and part numbers
- Error codes and log signatures
- Rare proper names, product names, and acronyms
- Specific phrases a user quotes back at the system

For conceptual questions ("what did the engineering team focus on?") semantic search is excellent. For lookups ("what happened with INC-2023-Q4-011?") it's the wrong tool. A robust RAG system needs both.

## Hybrid Search Strategy

The solution is to run both semantic and lexical searches in parallel, then merge the results. This gives you the best of both worlds:

- **Semantic search** finds conceptually related content using embeddings, including paraphrases that share no words with the question
- **Lexical search** finds exact term matches using classic text search
- **Merged results** combine both approaches for better accuracy

This lesson builds the lexical half. The next lesson covers merging.

## How BM25 Works

BM25 (Best Match 25) is a popular algorithm for lexical search in RAG systems — it comes from the family of ranking functions search engines have used for decades. Here's how it processes a search query:

**Step 1: Tokenize the query.** Break the user's question into individual terms. For example, "a INC-2023-Q4-011" becomes ["a", "INC-2023-Q4-011"].

**Step 2: Count term frequency.** See how often each term appears across all your documents. Common words like "a" might appear 5 times, while specific terms like "INC-2023-Q4-011" might appear only once.

**Step 3: Weight terms by importance.** Terms that appear less frequently get higher importance scores. The word "a" gets low importance because it's common, while "INC-2023-Q4-011" gets high importance because it's rare. This is the heart of BM25, inherited from TF-IDF thinking: a term's importance is inversely related to how common it is. BM25 also accounts for how often the term appears *within* a chunk — more occurrences mean more relevance, with diminishing returns — and normalizes for chunk length, so a long chunk doesn't win merely by containing more words.

**Step 4: Find best matches.** Return documents that contain more instances of the higher-weighted terms.

The effect is exactly what the incident-ID case needs: the rare identifier dominates the score, common question words barely matter, and chunks actually containing the ID rise to the top.

## Implementing BM25 Search

Here's how to set up a basic BM25 search system. The interface deliberately mirrors the vector store from the previous lesson — add documents, then search with a query and a result count — so you can later query the two indexes side by side. The lesson provides a `BM25Index` class in the notebook; here's an equivalent sketch:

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
        self.term_freqs = []       # per-document Counter of terms
        self.doc_freq = Counter()  # how many documents contain each term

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

Two parameters tune the behavior: `k1` controls how quickly repeated occurrences of a term saturate (the tenth mention adds far less than the second), and `b` controls how strongly chunk length is normalized. The defaults above are the conventional starting point; most applications never change them.

Now use it over your report chunks:

```python
# 1. Chunk your text by sections
chunks = chunk_by_section(report_text)

# 2. Create a BM25 store and add documents
bm25_store = BM25Index()
for chunk in chunks:
    bm25_store.add_document({"content": chunk})

# 3. Search the store
results = bm25_store.search("What happened with INC-2023-Q4-011?", top_k=3)

# Print results
for doc, score in results:
    print(f"{score:.3f}\n{doc['content'][:200]}\n----")
```

When you run this search, you'll get much better results than semantic search alone. The BM25 algorithm prioritizes sections that actually contain your specific search terms, especially rare terms like incident IDs. Notice how the results now properly prioritize the Software Engineering section and Cybersecurity section — both of which actually contain the incident ID you're searching for.

Two details are worth noticing. First, the score direction: BM25 scores are higher-is-better, unlike cosine distance where lower is better. Keeping track of which direction each index reports is essential when you merge them. Second, tokenization: the regex above keeps hyphenated identifiers like `inc-2023-q4-011` together as one token. If your tokenizer split on hyphens, the ID would shatter into common pieces ("2023," "q4") and lose its discriminating power. How you tokenize determines what exact-match search can find, so design it around the identifiers your corpus actually contains.

## Why This Works Better

BM25 excels at finding exact matches because it:

- Gives higher weight to rare, specific terms
- Ignores common words that don't add search value
- Focuses on term frequency rather than semantic meaning — matching is exact and explainable: a chunk ranked because it contains the term, full stop
- Works especially well for technical terms, IDs, and specific phrases

Its weakness is the mirror image: it has no notion of meaning, so paraphrases and synonyms are invisible to it.

The key insight is that both search methods have complementary strengths. Semantic search understands context and meaning, while lexical search ensures you don't miss exact term matches. By combining them, you create a more robust search system that handles both conceptual queries and specific lookups effectively — which is what production RAG pipelines do.

In the next step, you'll learn how to merge results from both search systems to create a unified hybrid search experience.

## Key takeaways

- Semantic search fails on exact terms — IDs, codes, rare names — because embeddings encode topic, not literal strings.
- Hybrid search runs semantic and lexical search in parallel over the same chunks and merges the results.
- BM25 tokenizes the query, weights terms by rarity across the corpus, rewards within-chunk frequency with saturation, and normalizes for chunk length.
- Rare terms dominate BM25 scores; common words contribute almost nothing — exactly right for identifier lookups.
- BM25 scores are higher-is-better; cosine distance is lower-is-better. Track directions before merging.
- Tokenization choices decide what exact match can find; keep identifiers intact as single tokens.

---

**Previous:** [Lesson 36: Implementing the RAG flow](../36-implementing-the-rag-flow/README.md) · **Next:** [Lesson 38: A multi-index RAG pipeline](../38-a-multi-index-rag-pipeline/README.md) · [Back to module overview](../../README.md)
