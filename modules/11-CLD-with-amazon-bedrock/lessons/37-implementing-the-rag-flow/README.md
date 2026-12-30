# Lesson 37: Implementing the RAG flow

**Source:** [Implementing the RAG flow — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/implementing-the-rag-flow)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The lesson uses the downloadable sample report (`report.zip` → `report.md`, placed beside your code); the course notebooks are not included on the Academy page.

## Objectives

- Implement the full RAG pipeline in code against a real document.
- Build a minimal in-memory vector index with cosine-distance search.
- Explain why chunk text and metadata are stored alongside embeddings.
- Read search results and distance scores to judge retrieval quality.

Before you start, download `report.zip` from the Downloads section at the end of the lesson, unzip it, and put `report.md` in the same folder as your code. The course notebooks aren't available on the Academy page, so you'll build this yourself.

Let's turn the diagram from the last lesson into running code. You'll build a vector database from scratch and execute all five steps of the RAG workflow against the sample report. Building it once by hand is worth your time: every production vector database does these same operations with better data structures, and once you've written the naive version, the managed services stop looking like magic.

## Setting Up the Vector Database

Your store is a small custom class — call it `VectorIndex` — that holds embeddings and runs similarity searches over them. It needs to accept a vector plus its payload, and, given a query vector, return the nearest payloads with their distances. With normalized embeddings, cosine distance is `1 − dot product`, so your search is a dot product against every stored vector, sorted ascending:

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

That's a brute-force linear scan: fine for a report, hopeless for a million chunks — exactly the gap real vector databases fill with approximate nearest-neighbor indexes. The interface, though, is the one you'll use against OpenSearch, pgvector, or a Knowledge Base: add vectors with payloads, query by vector, get ranked payloads with scores.

## The Five-Step RAG Implementation

### Step 1: Chunk the Text by Section

First, load your document and apply the section-based chunker from Lesson 34. The report is Markdown with clear headers, so structure-based splitting gives you coherent, topic-pure chunks:

```python
with open("./report.md") as f:
    report_text = f.read()

chunks = chunk_by_section(report_text)
print(len(chunks), "chunks")
```

Sanity-check before you spend money on embeddings: print the chunk count and the first line of each chunk. If sections merged or shattered, every later step inherits the damage.

### Step 2: Generate Embeddings for Each Chunk

Next, embed every chunk with Titan Embed Text, reusing your helper from Lesson 35:

```python
embeddings = [embed(chunk) for chunk in chunks]
```

That's one API call per chunk, so expect it to take noticeable time even for a small report — and it's the step that costs you money during indexing. Form two production habits now: parallelize ingestion, since independent calls shouldn't run sequentially, and cache embeddings keyed by a hash of the chunk text, so re-indexing an unchanged document doesn't re-pay for identical vectors.

### Step 3: Store Embeddings in the Vector Database

Now create your store and populate it, pairing each embedding with a payload holding the chunk's original text:

```python
index = VectorIndex()
for vector, chunk in zip(embeddings, chunks):
    index.add(vector, {"content": chunk})
```

Storing the text beside the vector is the decision that makes your system usable — more on why below. In production you'd add provenance to the payload too: source document, section title, page or offset, last-modified time. Provenance is what later enables your citations, freshness filtering, and debugging ("why did this chunk surface?").

### Step 4: Generate User Query Embedding

When your user asks a question, embed it the same way:

```python
question = "What did the software engineering department do last year?"
question_vector = embed(question)
```

Same model, same dimensions, same normalization as your chunks. Any mismatch makes the geometry incomparable and your rankings garbage — usually silently.

### Step 5: Search and Retrieve Relevant Chunks

Finally, ask your store for the two nearest chunks and print each distance with a preview:

```python
for distance, payload in index.search(question_vector, k=2):
    print(f"{distance:.3f}  {payload['content'][:200]!r}\n")
```

You get back the most relevant chunks with their cosine distance scores, and lower means more similar.

## Understanding the Results

Your results come back ranked by relevance. In this run, the software engineering section has the lowest distance, about 0.71, making it your best match; a methodology section follows at about 0.72. The ranking is doing its job — surfacing engineering content for an engineering question despite the document's vocabulary traps.

Learn two things from numbers like these. First, the *gap* between scores is information: 0.71 vs. 0.72 is a near-tie, so your system isn't strongly distinguishing the top two. When your best distance is large in absolute terms, or your top scores bunch together, treat retrieval as uncertain — widen k, improve your chunking, or add the hybrid search and reranking from the next lessons. Distance scores are your confidence signal; log them in production.

Second, don't panic at the absolute values. Real 1024-dimensional embeddings of related-but-different texts rarely produce distances near 0, so around 0.7 for the correct chunk is normal. Judge scores relative to your corpus and your other results, not against an imagined ideal of zero.

## Why Store Text with Embeddings

This design choice deserves emphasis. If you stored only embeddings, your search would hand you arrays of numbers — proof that something matched, but not *what* matched, and certainly nothing you can put in a prompt. By keeping the source text with each vector, you can immediately use retrieved chunks as context for CLD.

And that completes your loop: retrieval isn't the product, the answer is. Your chunks go into a prompt with the question — delimited, with an instruction to answer from the evidence — and CLD on Bedrock generates the response, as sketched in Lesson 33. What you've added here is everything upstream of that prompt, working end to end on a real file.

From here, the section improves your pipeline piece by piece: BM25 keyword search to catch what embeddings miss, a combined multi-search pipeline, reranking to order candidates more carefully, and contextual retrieval to make chunks self-describing. Each addresses a failure you can now reproduce and measure against this baseline.

## Downloads

- **Sample report (`report.zip`)** — contains `report.md`, the fictional report this section searches. Unzip it and keep `report.md` beside your code.

## Key takeaways

- The five implementation steps: chunk by section, embed chunks, store vectors with payloads, embed the question, search by cosine distance.
- A brute-force index teaches the interface every vector database shares; scale is what managed indexes add.
- Always store chunk text and provenance with the embedding — numbers alone cannot build a prompt.
- Lower cosine distance = closer meaning; watch both absolute values and gaps between scores as confidence signals.
- Parallelize and cache embedding calls during ingestion; keep model/settings identical for chunks and questions.

---

[← Previous: Lesson 36 — The full RAG flow](../36-the-full-rag-flow/README.md) · [Module index](../../README.md) · [Next: Lesson 38 — BM25 lexical search →](../38-bm25-lexical-search/README.md)
