# Implementing the RAG Flow

> **Source:** [Implementing the RAG flow on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/implementing-the-rag-flow) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson: download `notebooks.zip` and `report.zip` from the Downloads section at the end of the lesson, unzip them, and put `003_vectordb.ipynb` and `report.md` in the same folder as your `.env` file. The notebook needs the VoyageAl library and API key from the Text embeddings lesson. Your search results can differ from the ones shown here, because the notebook uses a newer embedding model. Use Python 3.14 or earlier, because the VoyageAl library doesn't support Python 3.15 yet.

## Objectives

- Implement the five-step RAG flow in code: chunk, embed, store, embed the query, search.
- Batch-embed a list of chunks in one call instead of one call per chunk.
- Store each embedding together with its original chunk text (or a reference to it), and explain why.
- Run a top-k similarity search and interpret the returned cosine distances.
- Recognise the limits of this basic implementation that later lessons improve on.

Now that we understand the RAG flow conceptually, let's implement it step by step. We'll walk through a complete example that demonstrates how to chunk text, generate embeddings, store them in a vector database, and perform similarity searches.

Notice as you go how little code each step takes once the pieces exist. The design decisions — your chunking strategy, your embedding model, how many results you retrieve — matter more than the plumbing.

## The Five-Step RAG Implementation

Our implementation follows the same five steps we discussed previously:

1. Chunk the text by section
2. Generate embeddings for each chunk
3. Create a vector store and add each embedding to it
4. Generate an embedding for the user's question
5. Search the store to find the most relevant chunks

The flow transforms user queries into embeddings and searches your vector database to find the most relevant content. Let's build each step.

## Step 1: Chunking the Text

First, we load our document and split it into manageable sections:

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

We use the same `chunk_by_section` function from earlier to split our document into logical sections.

Always eyeball a few chunks after splitting. Chunking bugs — an empty first chunk, a heading separated from its body, the whole document returned as one piece because your heading pattern didn't match — are silent otherwise, and every later stage will faithfully process the wrong units.

## Step 2: Generate Embeddings

Next, we create embeddings for all our chunks at once:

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

The embedding function has been updated to handle both single strings and lists of strings, making it more efficient for batch processing. One request carrying fifty chunks is far faster and cheaper than fifty requests carrying one each. Note `input_type="document"` here — these are stored passages, not questions. For very large corpora you'd split the batch itself into API-sized groups, but the principle is the same.

## Step 3: Store in Vector Database

Now we create our vector store and populate it with embeddings and their associated text. The lesson uses a small `VectorIndex` class provided in the notebook; the essential interface is two operations — add a vector with its metadata, and search by a query vector — which any real vector database also gives you. Here's a minimal equivalent:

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

Notice that we store both the embedding and the original text content. This is crucial because when we search later, we need to return the actual text, not just the numerical embedding values.

This in-memory index compares your query against every stored vector, which is fine for a report with a handful of chunks and acceptable into the thousands. Beyond that, a real vector database uses approximate-nearest-neighbor indexing to avoid scanning everything — but the interface you program against stays the same.

## Why Store the Original Text?

When we query our vector database, getting back just the embedding numbers isn't useful. We need the actual text that was used to generate those embeddings. That's why we include the original chunk text (or at least a reference to it) alongside each embedding in our database.

In production you'd usually store richer metadata too: source document, section heading, page number, timestamps, access-control labels — anything you might later want for filtering, citation, or debugging. Metadata is cheap to store at index time and impossible to reconstruct at query time if you skipped it.

## Step 4: Process User Queries

When a user asks a question, we generate an embedding for their query:

```python
question = "What did the software engineering department do last year?"
query_embedding = embed(question, input_type="query")[0]
```

Same model as Step 2, different `input_type` — the asymmetry from the embeddings lesson. If you used a different model here, you'd get vectors in a different space and silently garbage rankings.

## Step 5: Find Relevant Content

Finally, we search our vector store to find the most similar chunks:

```python
results = store.search(query_embedding, top_k=2)
for doc, distance in results:
    print(f"distance={distance:.3f}")
    print(doc["content"][:200], "\n")
```

This search returns the two most relevant chunks along with their similarity scores (cosine distances). The search results show us which sections of our document are most relevant to the user's question, along with similarity scores. From here, the retrieved chunk texts slot into the prompt template from the previous lesson, and CLD generates the answer. The notebook stops at retrieval so you can inspect exactly what would be sent.

## Understanding the Results

When we run our example query about the software engineering department, we get back:

- **Section 2: Software Engineering** with a distance of 0.71 (closest match)
- **Methodology section** with a distance of 0.72 (second closest)

Lower distance values indicate higher similarity, so Section 2 is the most relevant to our query.

Two things to learn from that output. First, the ranking is correct: the section the question is about wins. Second, the margin is thin, and the absolute distances are not small — a reminder that cosine distance is a relative ranking signal, not a calibrated probability of relevance. Whether 0.71 counts as "close" depends on your model and corpus; what matters operationally is the ordering and the gap between candidates. And your numbers will differ if you use a different embedding model version — the lesson itself warns about this.

## What's Next?

This implementation works well for basic cases, but there are scenarios where it doesn't perform as expected. In the next sections, we'll explore improvements to make our RAG system more robust and accurate:

- **Semantic search alone misses exact terms.** Codes, names, and rare words may not be represented strongly enough in embeddings to retrieve the chunk that contains them. The next lesson adds BM25 lexical search, and the one after combines both.
- **Retrieval quality is unmeasured.** Nothing here tells you whether you're finding the right chunks for real questions. In production you need evaluation sets for retrieval, not just eyeballing one query.
- **No persistence or updates.** The in-memory store vanishes when your process ends and has no story for changed documents. Real deployments persist the index and re-embed changed material.

The key takeaway is that RAG is fundamentally about converting text to numbers (embeddings), storing those numbers efficiently, and then using mathematical similarity to find relevant content when users ask questions. Everything else in this section is refinement of that loop.

## Key takeaways

- The implementation is five steps: chunk by section, batch-embed chunks, store vectors with their text, embed the query, search top-k.
- Batch your embedding calls; embed stored chunks as `document` and questions as `query`, always with the same model.
- Always store the original chunk text (plus useful metadata) with its embedding — search must return text for the prompt, not numbers.
- Cosine distance near 0 means similar; treat scores as relative rankings, not calibrated relevance probabilities, and expect values to shift with model versions.
- A brute-force in-memory index is fine at small scale; real vector databases add approximate search, persistence, and filtering behind the same interface.

---

**Previous:** [Lesson 35: The full RAG flow](../35-the-full-rag-flow/README.md) · **Next:** [Lesson 37: BM25 lexical search](../37-bm25-lexical-search/README.md) · [Back to module overview](../../README.md)
