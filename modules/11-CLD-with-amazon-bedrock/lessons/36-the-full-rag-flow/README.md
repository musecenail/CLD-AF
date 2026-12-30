# Lesson 36: The full RAG flow

**Source:** [The full RAG flow — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/the-full-rag-flow)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Walk the complete RAG pipeline from raw document to final prompt.
- Explain normalization and why embeddings are scaled to unit length.
- Compute cosine similarity and cosine distance, and interpret their ranges.
- Distinguish the offline preprocessing phase from the online query phase.

## Two phases, seven steps

Everything from the previous three lessons assembles into one pipeline with a clean split. Steps 1–3 are **preprocessing**: they run once, ahead of time, whenever documents are added or changed. Steps 4–7 are **query time**: they run per question, and their latency is what users feel. Keeping that split in mind explains most RAG architecture decisions — expensive work belongs in preprocessing; query time should be one embedding call, one search, and one generation.

To make the geometry visible, the lesson uses an imaginary embedding model that returns exactly two numbers per text, where the first scores "how medical is this" and the second "how software-engineering is this." Real models return ~1024 uninterpretable numbers, but the math is identical, and two dimensions can be drawn.

## Step 1: Chunk the source text

Take two sections of the sample report as our entire corpus:

- **Medical Research** — a section about progress understanding XDR-47, described as a previously unseen "bug."
- **Software Engineering** — a section about studying "infection vectors" in distributed systems.

Note the deliberate trap: each section borrows the other's vocabulary. Keyword search would cross-wire them; the embedding geometry below is what untangles them.

## Step 2: Embed each chunk

Run each chunk through the embedding model:

- Medical Research → `[0.97, 0.34]` — strongly medical, with a software-ish tinge from the word "bug."
- Software Engineering → `[0.30, 0.97]` — strongly software, with a medical tinge from "infection vectors."

Real embeddings behave the same way: mostly one topic, with secondary signals from ambiguous words. Retrieval works because the *dominant* direction is right, not because the vectors are pure.

## Normalization

Before storage, each vector is scaled so its magnitude (length) is exactly 1.0. The medical vector `[0.97, 0.34]` has length √(0.97² + 0.34²) ≈ 1.028; dividing each component by that gives `[0.944, 0.331]`. The software vector similarly becomes `[0.295, 0.955]`. Plotted, both points sit on the unit circle — only their *direction* differs.

Why bother? Because we care about what a text is about, not how strongly the model happened to score it. A long chunk and a short chunk on the same topic should be equally "about" that topic; normalization removes magnitude so comparison measures direction alone. It also makes the similarity math cheaper, as shown below. Embedding APIs typically normalize for you (Titan's `normalize` flag from the previous lesson), but it is worth knowing it happens, because every similarity number you will ever debug assumes it.

## Step 3: Store in a vector database

The normalized vectors go into a **vector database**: a store optimized for holding long lists of numbers and finding the nearest ones to a query vector quickly, alongside the chunk text and metadata (source document, section, position). For two chunks you could keep a Python list; for millions of 1024-dimensional vectors you need an index designed for nearest-neighbor search, which is what these databases provide. On AWS, common homes for this are OpenSearch with vector search, Aurora PostgreSQL with pgvector, or Bedrock Knowledge Bases managing the store for you.

Preprocessing ends here. The system now waits.

## Step 4: Embed the user's query

A user asks what the software engineering department did this year. The question goes through the **same** embedding model — this is non-negotiable, since vectors from different models inhabit different spaces. Our imaginary model scores it `[0.1, 0.89]`: barely medical, strongly software. Normalized: `[0.112, 0.993]`, a point on the unit circle very close to the software chunk's direction.

## Step 5: Find the nearest stored embeddings

Ask the vector database for the stored vectors closest to the query vector. Closeness is measured by **cosine similarity**: the cosine of the angle between two vectors.

```
cosine_similarity(A, B) = (A · B) / (||A|| × ||B||)
```

where `A · B` is the dot product (multiply corresponding components, sum the results) and `||A||` is vector length. Because our vectors are normalized to length 1, the denominator is 1 and cosine similarity is just the dot product — the practical payoff of normalization.

The scale runs from -1 to 1:

- **Near 1** — vectors point the same way; texts are about the same thing.
- **Near 0** — vectors are perpendicular; texts are unrelated.
- **Near -1** — vectors point oppositely; maximally dissimilar.

For our query `[0.112, 0.993]`:

- vs. Software Engineering `[0.295, 0.955]`: 0.112×0.295 + 0.993×0.955 ≈ **0.983** — nearly identical direction.
- vs. Medical Research `[0.944, 0.331]`: 0.112×0.944 + 0.993×0.331 ≈ **0.398** — clearly a worse match.

The software chunk wins decisively, despite the vocabulary traps. In a real system you retrieve the top *k* chunks (often 3–10), not just the single best, because answers frequently span several chunks.

You will also meet **cosine distance**, defined as `1 − cosine similarity`. It flips the intuition to "smaller is closer": 0 means identical direction, larger means less similar. Vector database documentation uses both terms; check which one a given API returns before thresholding on it, because confusing them inverts your filtering.

## Step 6: Build the final prompt

Combine the question with the retrieved chunk(s) into a prompt: an instruction to answer from the provided context, the context itself clearly delimited, then the question. CLD now answers about the software department from the software section — the outcome keyword search would have fumbled.

## Step 7: Generate

Send the assembled prompt to CLD on Bedrock and return the answer, ideally with the retrieved sources available for citation or display.

## The complete flow

1. Chunk source documents.
2. Embed each chunk.
3. Store embeddings (with chunk text and metadata) in a vector database.
4. Embed the user's question with the same model.
5. Retrieve the nearest chunks by cosine similarity.
6. Build a prompt from question + retrieved chunks.
7. Send it to CLD and return the grounded answer.

Understanding the geometry is what lets you debug retrieval: when the wrong chunk comes back, you can inspect similarity scores and ask whether the chunking mixed topics, the question embedded oddly, or the right chunk simply scored lower than a topical neighbor. Each cause has a different fix, and the scores tell you which one you have.

## Key takeaways

- RAG splits into offline preprocessing (chunk, embed, store) and online query handling (embed question, search, prompt, generate).
- Normalization scales vectors to unit length so comparison measures direction — meaning — alone.
- Cosine similarity ranges -1 to 1; with normalized vectors it equals the dot product. Cosine distance is 1 minus similarity.
- The same embedding model must embed chunks and questions.
- Retrieve top-k chunks, and use similarity scores to diagnose retrieval failures.

---

[← Previous: Lesson 35 — Text embeddings](../35-text-embeddings/README.md) · [Module index](../../README.md) · [Next: Lesson 37 — Implementing the RAG flow →](../37-implementing-the-rag-flow/README.md)
