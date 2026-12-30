# Implementing the RAG Flow

> **Source:** [Implementing the RAG flow on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/implementing-the-rag-flow) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson (`003_vectordb.ipynb` plus the sample `report.md`), reusing the VoyageAl setup from the embeddings lesson. The lesson notes your search results may differ from the ones shown because the notebook uses a newer embedding model, and that the VoyageAl library needs Python 3.14 or earlier.

## Objectives

- Implement the five-step RAG flow in code: chunk, embed, store, embed the query, search.
- Batch-embed a list of chunks in one call instead of one call per chunk.
- Store each embedding together with its original chunk text (or a reference to it), and explain why.
- Run a top-k similarity search and interpret the returned cosine distances.
- Recognise the limits of this basic implementation that later lessons improve on.

## From diagram to code

Lesson 35 walked the pipeline conceptually. This lesson builds it. The implementation follows the same five steps, and it is worth noticing how little code each step takes once the pieces exist — the design decisions (chunking strategy, embedding model, how many results to retrieve) matter more than the plumbing.

1. Chunk the text by section.
2. Generate embeddings for each chunk.
3. Create a vector store and add each embedding with its text.
4. Generate an embedding for the user's question.
5. Search the store for the most relevant chunks.

The code below is an equivalent implementation of that flow, using the helpers from earlier lessons.

## Step 1: Chunk the document

Load the sample report and split it into sections with the structure-based chunker from Lesson 33:

```python
import re

def chunk_by_section(markdown_text):
    parts = re.split(r"\n(?=## )", markdown_text)
    return [p.strip() for p in parts if p.strip()]

with open("./report.md") as f:
    report_text = f.read()

chunks = chunk_by_section(report_text)
print(len(chunks), "chunks")
print(chunks[2][:200])  # sanity-check one chunk, e.g. the contents section
```

Always eyeball a few chunks after splitting. Chunking bugs — an empty first chunk, a heading separated from its body, the whole document returned as one piece because the heading pattern did not match — are silent otherwise, and every later stage will faithfully process the wrong units.

## Step 2: Embed all chunks in a batch

The embedding helper from Lesson 34 handled a single string. For preprocessing, generalize it to accept either one string or a list, and pass the whole chunk list in one API call:

```python
import voyageai
from dotenv import load_dotenv

load_dotenv()
voyage = voyageai.Client()

def embed(texts, model="voyage-4-large", input_type="document"):
    """Embed one string or a list of strings; always return a list of vectors."""
    if isinstance(texts, str):
        texts = [texts]
    result = voyage.embed(texts, model=model, input_type=input_type)
    return result.embeddings

chunk_embeddings = embed(chunks, input_type="document")
```

Batching matters: one request carrying fifty chunks is far faster and cheaper than fifty requests carrying one each. Note `input_type="document"` here — these are stored passages, not questions. (For very large corpora you would chunk the batch itself into API-sized groups, but the principle is the same.)

## Step 3: Build the vector store

The lesson uses a small `VectorIndex` class (provided in the notebook) that holds vectors and searches them by cosine distance. The essential interface is two operations — add a vector with its metadata, and search by a query vector — which any real vector database also provides. A minimal equivalent:

```python
import math

class VectorIndex:
    def __init__(self):
        self.vectors = []
        self.documents = []

    def add_vector(self, vector, document):
        self.vectors.append(vector)
        self.documents.append(document)

    def search(self, query_vector, top_k=2):
        scored = [
            (self._cosine_distance(query_vector, v), doc)
            for v, doc in zip(self.vectors, self.documents)
        ]
        scored.sort(key=lambda pair: pair[0])  # smallest distance first
        return [(doc, dist) for dist, doc in scored[:top_k]]

    @staticmethod
    def _cosine_distance(a, b):
        dot = sum(x * y for x, y in zip(a, b))
        norm_a = math.sqrt(sum(x * x for x in a))
        norm_b = math.sqrt(sum(y * y for y in b))
        return 1 - dot / (norm_a * norm_b)

store = VectorIndex()
for vector, chunk in zip(chunk_embeddings, chunks):
    store.add_vector(vector, {"content": chunk})
```

The critical design point is in the loop: **store the original text alongside the embedding**. A search that returns bare vectors is useless — numbers cannot go in a prompt. What retrieval must hand back is the chunk text (or an ID that resolves to it), because that text is what CLD will read. In production you would usually store richer metadata too: source document, section heading, page number, timestamps, access-control labels — anything you might later want for filtering, citation, or debugging. Metadata is cheap to store at index time and impossible to reconstruct at query time if you skipped it.

This in-memory index compares the query against every stored vector, which is fine for a report with a handful of chunks and acceptable into the thousands. Beyond that, a real vector database uses approximate-nearest-neighbour indexing to avoid scanning everything; the interface you program against stays the same.

## Step 4: Embed the question

At query time, embed the user's question with the same model, now as a query:

```python
question = "What did the software engineering department do last year?"
query_embedding = embed(question, input_type="query")[0]
```

Same model, different `input_type` — the asymmetry discussed in Lesson 34. Using a different model here than in Step 2 would produce vectors in a different space and silently garbage rankings.

## Step 5: Search and inspect

Ask the store for the two closest chunks and print their distances with a preview of the text:

```python
results = store.search(query_embedding, top_k=2)
for doc, distance in results:
    print(f"distance={distance:.3f}")
    print(doc["content"][:200], "\n")
```

In the lesson's run, the software engineering section comes back first with a cosine distance around 0.71, followed by the methodology section around 0.72. Two things to learn from that output. First, the ranking is correct: the section the question is about wins. Second, the margin is thin, and the absolute distances are not small — a reminder that cosine distance is a relative ranking signal, not a calibrated probability of relevance. Whether 0.71 is "close" depends on the model and corpus; what matters operationally is the ordering and the gap between candidates. (Your numbers will differ if you use a different embedding model version — the lesson itself warns about this.)

From here, the retrieved chunk texts slot into the prompt template from Lesson 35, and CLD generates the answer. The notebook stops at retrieval so you can inspect exactly what would be sent.

## Limits of the basic implementation

This pipeline is the skeleton every RAG system shares, but on its own it has known weaknesses that the rest of the section addresses:

- **Semantic search alone misses exact terms.** Codes, names, and rare words may not be represented strongly enough in embeddings to retrieve the chunk that contains them. Lesson 37 adds BM25 lexical search; Lesson 38 combines both.
- **Retrieval quality is unmeasured.** Nothing here tells you whether the right chunks are being found for real questions. Production systems need evaluation sets for retrieval, not just eyeballing one query.
- **No persistence or updates.** The in-memory store vanishes when the process ends and has no story for changed documents. Real deployments persist the index and re-embed changed material.

The core idea to keep: RAG is converting text to numbers, storing those numbers for fast comparison, and using mathematical similarity to decide what CLD gets to read. Everything else in this section is refinement of that loop.

## Key takeaways

- The implementation is five steps: chunk by section, batch-embed chunks, store vectors with their text, embed the query, search top-k.
- Batch embedding calls; embed stored chunks as `document` and questions as `query`, always with the same model.
- Always store the original chunk text (plus useful metadata) with its embedding — search must return text for the prompt, not numbers.
- Cosine distance near 0 means similar; treat scores as relative rankings, not calibrated relevance probabilities, and expect values to shift with model versions.
- A brute-force in-memory index is fine at small scale; real vector databases add approximate search, persistence, and filtering behind the same interface.

---

**Previous:** [Lesson 35: The full RAG flow](../35-the-full-rag-flow/README.md) · **Next:** [Lesson 37: BM25 lexical search](../37-bm25-lexical-search/README.md) · [Back to module overview](../../README.md)
