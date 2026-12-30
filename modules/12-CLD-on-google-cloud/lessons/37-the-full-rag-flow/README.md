# Lesson 37: The Full RAG Flow

> **Source:** [The full RAG flow — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/the-full-rag-flow)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Walk through the six stages of a RAG pipeline in order.
- Explain normalization and why embeddings are scaled to unit length.
- Compute and interpret cosine similarity and cosine distance.
- Distinguish the offline preprocessing phase from the per-query phase.

## A toy example you can hold in your head

Real embeddings have hundreds of dimensions, which makes them impossible to visualize. So this lesson shrinks the world: imagine an embedding model that returns exactly two numbers, and — unlike reality — imagine we know what they mean. The first number scores how much a text is about medicine; the second, how much it is about software engineering.

Our corpus has two chunks:

- **Medical research:** a section describing progress on understanding a previously unseen pathogen, nicknamed a "bug."
- **Software engineering:** a section describing work on infection vectors in distributed systems.

Note the trap built into the wording: the medical chunk says "bug," the engineering chunk says "infection." Vocabulary points across the aisle; meaning does not.

## Stage 1–2: chunk, then embed

The document is split into its two sections, and each chunk goes through the imaginary model:

- Medical research → `[0.97, 0.34]` — strongly medical, with a software tint from the word "bug."
- Software engineering → `[0.30, 0.97]` — strongly software, with a medical tint from "infection vectors."

Those tints are realistic. Embeddings are not clean classifications; every text pulls a little toward every topic its words evoke. The system works because the *dominant* direction is right, not because the numbers are pure.

## Normalization: putting every vector on the unit circle

Before storage, embeddings are **normalized**: each vector is rescaled so its overall length (magnitude) is exactly 1.0, keeping its direction unchanged. The two chunks become approximately `[0.944, 0.331]` and `[0.295, 0.955]`. Plot them and both points sit on a circle of radius 1 — the medical vector pointing mostly along the medicine axis, the engineering vector mostly along the software axis.

Why bother? Because it makes comparison purely about *direction* — the mix of topics — rather than magnitude, which can vary with text length and other artifacts you do not care about. In practice the embedding API typically returns already-normalized vectors, so you rarely do this by hand; but when you implement similarity yourself, normalizing first is what makes the simple math below valid.

## Stage 3: store in a vector database

The normalized embeddings go into a **vector database**: a store optimized for keeping long lists of numbers and answering "which stored vectors are closest to this one?" quickly, over collections far too large to scan naively. Alongside each vector you keep the chunk text (or a reference to it), because the vector alone cannot be shown to CLD.

Then the system waits. Everything so far — chunking, embedding, indexing — is **preprocessing**, done once per document, ahead of time. This split is the economic engine of RAG: expensive understanding of the corpus happens offline; the per-question path stays short.

## Stage 4: embed the query

A user asks what the software engineering department did this year. The question goes through the *same* embedding model — same space, comparable coordinates — yielding something like `[0.1, 0.89]`, normalized to `[0.112, 0.993]`: barely medical, overwhelmingly software. On the unit circle, the query point sits right beside the software-engineering chunk and far from the medical one. Retrieval is now just geometry.

## Stage 5: nearest neighbors by cosine similarity

"Closest" is measured by **cosine similarity**: the cosine of the angle between two vectors. It ranges from −1 to 1:

- **1.0** — same direction; texts are about the same thing in the same proportions.
- **0.0** — perpendicular; unrelated.
- **−1.0** — opposite directions; maximally different (rare with real text embeddings).

In the example, the query scores about **0.983** against the software chunk and **0.398** against the medical chunk. The ranking is unambiguous, and notably the medical chunk does not score near zero — the shared vocabulary of bugs and infections gives it real, if weaker, similarity. Retrieval is a ranking exercise, not a pass/fail test, which is why later lessons worry about how many results to take and how to re-order them.

Documentation often speaks instead of **cosine distance**, defined as `1 − cosine similarity`. It flips the scale so smaller means closer: 0 for identical direction, 1 for perpendicular, 2 for opposite. The two are the same information; confusion between them is a classic bug source. When you read a score, first establish which convention produced it — a "distance" of 0.98 is a poor match, while a "similarity" of 0.98 is an excellent one.

With normalized vectors, cosine similarity reduces to a dot product, which is why vector databases can compute it so fast at scale.

## Stage 6: assemble the prompt

Finally, the winning chunk joins the question in a prompt, with tags separating the user's words from the retrieved evidence:

```text
Answer the user's question using the report excerpt below.

<user_question>
What did the software engineering department do this year?
</user_question>

<report_excerpt>
## Software Engineering
...the retrieved section text...
</report_excerpt>
```

CLD answers from the excerpt rather than from general knowledge. That is the whole pipeline: **chunk → embed → store** (offline), then **embed query → find nearest → prompt** (per question). Every refinement in the rest of the section — lexical search, fusion, reranking, contextual chunks — modifies one of these six stages without changing the skeleton.

## Key takeaways

- RAG has an offline phase (chunk, embed, index) and a per-query phase (embed question, retrieve, prompt).
- Normalization rescales embeddings to unit length so comparison reflects direction — topic mix — not magnitude.
- Cosine similarity runs from −1 to 1, higher meaning more similar; cosine distance is `1 − similarity`, lower meaning closer. Know which one your tool returns.
- Query and chunks must share an embedding model for their geometry to be comparable.
- Retrieved chunks are ranked, not certified — even the best match may be weak, and runners-up carry partial similarity.
- The final prompt separates the question from retrieved evidence, typically with tags.

---

**Previous:** [Lesson 36: Text Embeddings](../36-text-embeddings/README.md) · **Next:** [Lesson 38: Implementing the RAG Flow](../38-implementing-the-rag-flow/README.md) · [Back to Module 12 index](../../README.md)
