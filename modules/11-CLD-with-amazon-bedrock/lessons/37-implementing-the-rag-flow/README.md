# Lesson 37: Implementing the RAG flow

**Source:** [Implementing the RAG flow — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/implementing-the-rag-flow)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The lesson uses the downloadable sample report (`report.zip` → `report.md`, placed beside your code); the course notebooks are not included on the Academy page.

## Objectives

- Implement the full RAG pipeline in code against a real document.
- Build a minimal in-memory vector index with cosine-distance search.
- Explain why chunk text and metadata are stored alongside embeddings.
- Read search results and distance scores to judge retrieval quality.

## From diagram to code

The previous lesson drew the pipeline; this one runs it. The implementation is deliberately small: a hand-rolled vector index instead of a managed database, the sample report as the corpus, and five steps that map directly onto the flow you already know. Building it from scratch once is worthwhile because every production vector database is doing the same operations with better data structures — once you have written the naive version, the managed services stop being magic.

## A minimal vector index

The index needs three abilities: accept a vector plus its payload, and given a query vector return the nearest payloads with their distances. With normalized embeddings, cosine distance is `1 − dot product`, so search is a dot product against every stored vector, sorted ascending:

```python
import math

class VectorIndex:
    """In-memory nearest-neighbor store over normalized embeddings."""

    def __init__(self):
        self._vectors = []
        self._payloads = []

    def add(self, vector, payload):
        self._vectors.append(vector)
        self._payloads.append(payload)

    def search(self, query_vector, k=2):
        scored = []
        for vector, payload in zip(self._vectors, self._payloads):
            similarity = sum(a * b for a, b in zip(query_vector, vector))
            scored.append((1.0 - similarity, payload))  # cosine distance
        scored.sort(key=lambda pair: pair[0])
        return scored[:k]
```

This is a brute-force linear scan: fine for a report, hopeless for a million chunks, which is exactly the gap real vector databases fill with approximate nearest-neighbor indexes. The interface, though, is the same one you will use against OpenSearch, pgvector, or a Knowledge Base — add vectors with payloads, query by vector, get ranked payloads with scores.

## Step 1: Chunk the document by section

Load the report and apply the section-based chunker from Lesson 34 — the report is Markdown with clear headers, so structure-based splitting gives coherent, topic-pure chunks:

```python
with open("./report.md") as f:
    report_text = f.read()

chunks = chunk_by_section(report_text)
print(len(chunks), "chunks")
```

Sanity-check this step before spending money on embeddings: print the chunk count and the first line of each chunk. If sections merged or shattered, every later step inherits the damage.

## Step 2: Embed every chunk

Embed each chunk with Titan Embed Text, reusing the helper from Lesson 35:

```python
embeddings = [embed(chunk) for chunk in chunks]
```

This is one API call per chunk, so it takes noticeable time even for a small report, and it is the step that costs money during indexing. Two production habits to form now: parallelize ingestion (independent calls should not run sequentially), and cache embeddings keyed by a hash of the chunk text, so re-indexing an unchanged document does not re-pay for identical vectors.

## Step 3: Store vectors with their text

Populate the index, pairing each embedding with a payload dictionary holding the chunk's original text:

```python
index = VectorIndex()
for vector, chunk in zip(embeddings, chunks):
    index.add(vector, {"content": chunk})
```

Storing the text beside the vector is the design decision that makes the system usable. A search that returns only arrays of numbers tells you *that* something matched but not *what* — and what you actually need is the passage to put in CLD's prompt. In production payloads you would also store provenance: source document, section title, page or offset, last-modified time. Provenance is what later enables citations, freshness filtering, and debugging ("why did this chunk surface?").

## Step 4: Embed the question

At query time, embed the user's question with the same model and settings used for the chunks:

```python
question = "What did the software engineering department do last year?"
question_vector = embed(question)
```

Same model, same dimensions, same normalization — any mismatch makes the geometry incomparable and the rankings garbage, usually silently.

## Step 5: Search and inspect

Ask the index for the two nearest chunks and print each distance with a preview of the text:

```python
for distance, payload in index.search(question_vector, k=2):
    print(f"{distance:.3f}  {payload['content'][:200]!r}\n")
```

In the lesson's run, the software engineering section comes back first with a cosine distance of about 0.71, and a methodology section second at about 0.72. Two things to learn from numbers like these. First, lower distance means closer meaning — the ranking is doing its job, surfacing the engineering content for an engineering question despite the vocabulary traps in the document. Second, the *gap* between scores is information: 0.71 vs. 0.72 is a near-tie, meaning the system is not strongly distinguishing the top two. When the best distance is large in absolute terms, or the top scores are bunched together, treat retrieval as uncertain — widen k, improve chunking, or add the hybrid search and reranking from the next lessons. Distance scores are your confidence signal; log them in production.

Note also what the absolute values imply: real 1024-dimensional embeddings of related-but-different texts rarely produce distances near 0. A distance around 0.7 for the correct chunk is normal. Judge scores relative to your corpus and your other results, not against an imagined ideal of zero.

## Completing the loop

Retrieval is not the product; the answer is. The retrieved chunks go into a prompt with the question — delimited, with an instruction to answer from the evidence — and CLD on Bedrock generates the response, as sketched in Lesson 33. What this lesson adds is everything upstream of that prompt, working end to end on a real file.

From here, the section improves the pipeline piece by piece: BM25 keyword search to catch what embeddings miss, a combined multi-search pipeline, reranking to order candidates more carefully, and contextual retrieval to make chunks self-describing. Each addresses a failure you can now reproduce and measure with this baseline.

## Key takeaways

- The five implementation steps: chunk by section, embed chunks, store vectors with payloads, embed the question, search by cosine distance.
- A brute-force index teaches the interface every vector database shares; scale is what managed indexes add.
- Always store chunk text and provenance with the embedding — numbers alone cannot build a prompt.
- Lower cosine distance = closer meaning; watch both absolute values and gaps between scores as confidence signals.
- Parallelize and cache embedding calls during ingestion; keep model/settings identical for chunks and questions.

---

[← Previous: Lesson 36 — The full RAG flow](../36-the-full-rag-flow/README.md) · [Module index](../../README.md) · [Next: Lesson 38 — BM25 lexical search →](../38-bm25-lexical-search/README.md)
