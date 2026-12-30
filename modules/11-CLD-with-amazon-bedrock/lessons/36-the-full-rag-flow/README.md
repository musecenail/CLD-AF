# Lesson 36: The full RAG flow

**Source:** [The full RAG flow — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/the-full-rag-flow)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Walk the complete RAG pipeline from raw document to final prompt.
- Explain normalization and why embeddings are scaled to unit length.
- Compute cosine similarity and cosine distance, and interpret their ranges.
- Distinguish the offline preprocessing phase from the online query phase.

You've covered the basics of RAG, chunking, and embeddings. Now let's walk the complete pipeline step by step, so you can see exactly how the pieces fit together in a real implementation.

Keep one split in mind as you go. Steps 1–3 are **preprocessing**: you run them once, ahead of time, whenever documents are added or changed. The rest is **query time**: it runs per question, and its latency is what your users feel. That split explains most RAG architecture decisions — you push expensive work into preprocessing, and you keep query time down to one embedding call, one search, and one generation.

To make the geometry visible, you'll use an imaginary embedding model that returns exactly two numbers per text, and you know what each means. Real models return ~1024 uninterpretable numbers, but the math is identical, and two dimensions are something you can draw.

## Step 1: Chunk Your Source Text

First, you break your source document into manageable chunks. For this example, your entire corpus is two sections:

- **Section 1: Medical Research** — progress in understanding XDR-47, a previously unseen "bug."
- **Section 2: Software Engineering** — effort spent studying "infection vectors" in distributed systems.

Notice the deliberate trap: each section borrows the other's vocabulary. Keyword search would cross-wire them; the embedding geometry below is what untangles them for you.

## Step 2: Generate Embeddings

Next, you convert each chunk into numbers. In your imaginary model, the first number scores how much a text talks about the medical field, and the second scores how much it talks about software engineering:

- Medical Research → `[0.97, 0.34]` — very medical, somewhat software-flavored because of "bug."
- Software Engineering → `[0.30, 0.97]` — very software-focused, with a medical tinge from "infection vectors."

Real embeddings behave the same way: mostly one topic, with secondary signals from ambiguous words. Your retrieval works because the *dominant* direction is right, not because the vectors are pure.

## Normalization

Before you store anything, each vector is normalized — scaled so its magnitude is exactly 1.0. The medical vector `[0.97, 0.34]` has length √(0.97² + 0.34²) ≈ 1.028; divide each component by that and you get `[0.944, 0.331]`. The software vector becomes `[0.295, 0.955]`. Plot them and both points sit on the unit circle's edge; only their *direction* differs.

Why bother? You care what a text is about, not how strongly the model happened to score it. A long chunk and a short chunk on the same topic should count as equally "about" that topic, so you remove magnitude and compare direction alone. Normalization also makes your similarity math cheaper, as you'll see below. Your embedding API typically handles this for you — recall Titan's `normalize` flag — but you should know it happens, because every similarity number you'll ever debug assumes it.

## Step 3: Store in Vector Database

You store the normalized embeddings in a vector database: a store built for holding long lists of numbers and finding the nearest ones to a query vector quickly, alongside each chunk's text and metadata (source document, section, position). For two chunks, a Python list would do; for millions of 1024-dimensional vectors, you need an index designed for nearest-neighbor search. On AWS, you'd commonly reach for OpenSearch with vector search, Aurora PostgreSQL with pgvector, or Bedrock Knowledge Bases managing the store for you.

Then you pause. Everything so far was preprocessing, done ahead of time. Now you wait for a user to show up with a query.

## Step 4: Process User Query

Your user asks what the software engineering department did this year. You run that question through the *same* embedding model — this is non-negotiable, since vectors from different models inhabit different spaces. Your imaginary model scores it `[0.1, 0.89]`: barely medical, strongly software. Normalize it and you get `[0.112, 0.993]`, a point on the unit circle very close to the software chunk's direction.

## Step 5: Find Similar Embeddings

Now you ask the vector database for the stored embedding closest to your query embedding. It returns the software engineering section, because that one is most similar. In a real system you'd retrieve the top *k* chunks — often 3–10 — rather than only the single best, since answers frequently span several chunks.

## How Similarity Works: Cosine Similarity

How does the database decide "closest"? With cosine similarity: the cosine of the angle between two vectors.

```
cosine_similarity(A, B) = (A · B) / (||A|| × ||B||)
```

Here `A · B` is the dot product — multiply corresponding components, sum the results — and `||A||` is vector length. Since you normalized everything to length 1, the denominator is 1 and cosine similarity is just the dot product. That's the practical payoff of normalization.

Read the scale like this:

- **Near 1** — vectors point the same way; very similar meaning.
- **Near 0** — vectors are perpendicular; unrelated.
- **Near -1** — vectors point oppositely; maximally dissimilar.

Run your query `[0.112, 0.993]` against both chunks:

- vs. Software Engineering `[0.295, 0.955]`: 0.112×0.295 + 0.993×0.955 ≈ **0.983** — nearly identical direction.
- vs. Medical Research `[0.944, 0.331]`: 0.112×0.944 + 0.993×0.331 ≈ **0.398** — clearly the worse match.

The software chunk wins decisively, vocabulary traps notwithstanding.

## Cosine Distance

You'll also meet "cosine distance" in vector database documentation. It's simply `1 − cosine similarity`, which flips your intuition to "smaller is closer": values near 0 mean high similarity, and larger values mean less. Check which of the two a given API returns before you threshold on it — confusing them inverts your filtering.

## Step 6: Build the Final Prompt

Finally, you combine the user's question with the relevant chunk you found into a prompt for CLD: an instruction to answer from the provided context, the context itself clearly delimited, then the question. CLD now answers about the software department from the software section — the outcome keyword search would have fumbled. You send the assembled prompt to CLD on Bedrock and return the answer, ideally with the retrieved sources available for citation or display.

## The Complete Flow

That's your whole pipeline, start to finish:

1. Chunk your source documents.
2. Generate embeddings for each chunk.
3. Store embeddings (with chunk text and metadata) in a vector database.
4. When a user asks a question, embed their query with the same model.
5. Find the most similar stored embeddings using cosine similarity.
6. Add the relevant chunks to a prompt with the user's question.
7. Send the enhanced prompt to CLD and return the grounded answer.

Understanding this process — and the math under it — is what lets you debug retrieval. When the wrong chunk comes back, inspect the similarity scores and ask whether your chunking mixed topics, the question embedded oddly, or the right chunk simply scored below a topical neighbor. Each cause has a different fix, and the scores tell you which one you have.

## Key takeaways

- RAG splits into offline preprocessing (chunk, embed, store) and online query handling (embed question, search, prompt, generate).
- Normalization scales vectors to unit length so comparison measures direction — meaning — alone.
- Cosine similarity ranges -1 to 1; with normalized vectors it equals the dot product. Cosine distance is 1 minus similarity.
- The same embedding model must embed chunks and questions.
- Retrieve top-k chunks, and use similarity scores to diagnose retrieval failures.

---

[← Previous: Lesson 35 — Text embeddings](../35-text-embeddings/README.md) · [Module index](../../README.md) · [Next: Lesson 37 — Implementing the RAG flow →](../37-implementing-the-rag-flow/README.md)
