# The Full RAG Flow

> **Source:** [The full RAG flow on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/the-full-rag-flow) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Walk the complete RAG pipeline end to end: chunk, embed, store, embed the query, search, prompt.
- Distinguish the preprocessing phase (done once, ahead of time) from the query phase (done per question).
- Explain normalization and why embedding vectors are scaled to unit length.
- Define cosine similarity and cosine distance, their ranges, and how to read their values.
- Trace a worked two-chunk example with concrete numbers from question to final prompt.

## The pipeline at a glance

The previous three lessons introduced the ingredients separately: why retrieval (Lesson 32), how to chunk (Lesson 33), and what embeddings are (Lesson 34). This lesson assembles them into one flow. The single most important structural idea is that the pipeline has two phases with very different timing:

- **Preprocessing** happens once, before any user shows up: chunk the documents, embed the chunks, store the embeddings.
- **Query time** happens per question: embed the question, find the closest stored embeddings, build a prompt from the winning chunks, and let CLD answer.

Everything expensive and bulk belongs in phase one; everything in phase two must be fast, because a user is waiting on it.

## A two-chunk example

To make the arithmetic visible, the lesson uses a tiny corpus of two chunks from a company report, deliberately written to be confusable:

- A **medical research** chunk about progress understanding a pathogen nicknamed a "bug."
- A **software engineering** chunk about studying "infection vectors" in distributed systems.

Each chunk borrows the other field's vocabulary, which is exactly the situation where keyword search misleads and semantic search earns its place.

### Step 1: Chunk the source text

The report is split into chunks — here, one chunk per section, following the structure-based approach. In a real system there would be hundreds or thousands of chunks; two is enough to see the mechanics.

### Step 2: Generate embeddings

Each chunk goes through the embedding model. Real models output hundreds of numbers whose individual meanings are unknown (Lesson 34), so for teaching purposes imagine a perfect toy model that outputs exactly two numbers with known meanings: how medical the text is, and how software-engineering the text is.

Under that toy model, the medical chunk might embed as `[0.97, 0.34]` — strongly medical, with a small software component contributed by the word "bug." The software chunk might embed as `[0.30, 0.97]` — strongly software, with a medical tint from "infection vectors." The cross-contamination is realistic: embeddings reflect all the signals in the text, weighted, rather than forcing a single category.

### Normalization

Embedding APIs typically **normalize** each vector: rescale it so its overall magnitude (length) is exactly 1.0, without changing its direction. The toy vectors become approximately `[0.944, 0.331]` for medical and `[0.295, 0.955]` for software. You do not need to do this math yourself — the API or your vector store handles it — but it is worth knowing why: once every vector has length 1, comparing two vectors reduces to comparing their directions, which is precisely the "same topic?" question. Plotted, normalized two-dimensional embeddings all sit on a unit circle, and similarity becomes closeness on that circle. In production the vectors have hundreds of dimensions and sit on a unit hypersphere, but the geometry is the same idea.

### Step 3: Store in a vector database

The chunk embeddings — together with the chunk text they came from — are stored in a **vector database**: a store specialized for holding long lists of numbers and finding the nearest ones to a query vector quickly. At small scale you could keep vectors in a list and compare against all of them; at large scale, specialized indexing is what makes nearest-neighbour search fast enough for interactive use.

Preprocessing ends here. The system now waits, possibly for days, until a question arrives. Note what this implies operationally: if the source documents change, preprocessing must run again for the changed material, or answers will be grounded in stale chunks.

### Step 4: Embed the user's query

A user asks what the software engineering department did this year. The question goes through the **same** embedding model used for the chunks — this is non-negotiable, since vectors from different models are not comparable. In toy terms the query might embed as `[0.1, 0.89]`: a little medical flavour from the general company context, mostly software. Normalized: about `[0.112, 0.993]`.

### Step 5: Find the most similar embeddings

The query vector goes to the vector database, which ranks stored chunks by similarity and returns the closest ones. Here the software chunk wins easily: its direction nearly overlaps the query's, while the medical chunk points somewhere quite different.

### Cosine similarity and cosine distance

The standard similarity measure is **cosine similarity**: the cosine of the angle between two vectors. Because it depends only on direction, it is unaffected by vector length — which is why normalization and cosine similarity pair naturally.

Reading the values:

- **1** means the vectors point in exactly the same direction — maximum similarity.
- **0** means they are perpendicular — no relationship.
- **−1** means opposite directions — maximum dissimilarity.

In the example, query-to-software similarity is about **0.983** (nearly identical direction), while query-to-medical is about **0.398** (clearly a different topic). The gap between those numbers is the retrieval decision, made quantitative.

Vector database documentation often speaks instead of **cosine distance**, defined as `1 − cosine similarity`. The scale flips: distance near **0** means very similar, and larger distances mean less similar (up to 2 for opposite vectors). The two measures carry identical information; just check which one your tools report before interpreting a threshold, because confusing them inverts your ranking logic.

In code, computing cosine similarity for normalized vectors is a dot product:

```python
import math

def cosine_similarity(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    norm_a = math.sqrt(sum(x * x for x in a))
    norm_b = math.sqrt(sum(y * y for y in b))
    return dot / (norm_a * norm_b)

query = [0.112, 0.993]
software = [0.295, 0.955]
medical = [0.944, 0.331]
print(cosine_similarity(query, software))  # ~0.98
print(cosine_similarity(query, medical))   # ~0.40
```

A real system retrieves the top *k* chunks (often 3–10) rather than only the single best, trading prompt size against the chance that the needed information is spread across several chunks.

### Step 6: Build the final prompt

Finally, the retrieved chunk text and the user's question are combined into a prompt, with XML tags separating instruction, question, and source material:

```text
Answer the user's question about the report.

<question>
{user_question}
</question>

<report>
{retrieved_chunks}
</report>
```

CLD then generates the answer grounded in the retrieved material. Note the division of labour: retrieval decided *what CLD sees*; CLD decides *what to say about it*. When a RAG system answers badly, the first diagnostic question is always which half failed — was the right chunk retrieved and misread, or was the wrong chunk retrieved in the first place? The similarity scores from Step 5 are your evidence for the second case.

## Key takeaways

- RAG has two phases: preprocessing (chunk → embed → store, once) and query time (embed query → search → prompt, per question).
- Embeddings are normalized to unit length so comparison is purely about direction.
- A vector database stores chunk text with its embedding and finds nearest vectors efficiently at scale.
- The query must be embedded with the same model as the chunks.
- Cosine similarity runs from −1 (opposite) through 0 (unrelated) to 1 (same direction); cosine distance is `1 − similarity`, so near 0 means similar.
- The final prompt combines question and retrieved chunks in tagged sections; retrieval quality caps answer quality.

---

**Previous:** [Lesson 34: Text embeddings](../34-text-embeddings/README.md) · **Next:** [Lesson 36: Implementing the RAG flow](../36-implementing-the-rag-flow/README.md) · [Back to module overview](../../README.md)
