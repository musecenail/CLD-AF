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

Now that you've covered RAG, chunking, and embeddings, let's walk through the complete pipeline step by step.

Real embeddings have hundreds of dimensions and can't be visualized, so let's shrink the world to two chunks and an imaginary model you'll meet in Step 2.

## Step 1: Chunk Your Source Text

First, you take your source document and break it into manageable chunks. For this example, let's use two simple text sections:

- **Section 1: Medical Research** — a section describing progress in understanding a previously unseen pathogen, nicknamed a "bug"
- **Section 2: Software Engineering** — a section describing work on infection vectors in distributed systems

Notice the trap: the medical chunk says "bug," the engineering chunk says "infection." Vocabulary points across the aisle; meaning doesn't.

## Step 2: Generate Embeddings

Next, you convert each chunk into a numerical embedding. To make this easy to follow, let's imagine you have a perfect embedding model that always returns exactly two numbers — and, unlike reality, you know what each number means:

- **First number:** how much the text talks about medicine
- **Second number:** how much the text talks about software engineering

So your medical research section comes out as `[0.97, 0.34]` — very medical, with a software tint from the word "bug." Your software engineering section comes out as `[0.30, 0.97]` — strongly software-focused, with a medical tint from "infection vectors."

Those tints are realistic. Embeddings aren't clean classifications; every text pulls toward topics its words evoke. Your system works because the *dominant* direction is right, not because the numbers are pure.

## Normalization

Before storage, embeddings are normalized: each vector is rescaled to magnitude exactly 1.0, direction unchanged. Your API typically handles this automatically, but understand that it happens — normalizing first is what makes the simple math below valid.

After normalization they become `[0.944, 0.331]` and `[0.295, 0.955]`, both sitting on a unit circle. Why bother? Comparison becomes purely about *direction* — topic mix — rather than magnitude, which varies with text length and artifacts you don't care about.

## Step 3: Store in Vector Database

Your normalized embeddings go into a **vector database**: a store optimized for answering "which stored vectors are closest to this one?" over collections too large to scan naively. Keep the chunk text (or a reference) beside each vector — the vector alone can't be shown to CLD.

Here you pause. Everything so far is preprocessing, done ahead of time once per document; now you wait for a query. That split is RAG's economic engine: understanding your corpus happens offline, so your per-question path stays short.

## Step 4: Process User Query

Suppose a user asks what the software engineering department did this year. Run their question through the *same* model as the chunks — same space, comparable coordinates. It comes out `[0.1, 0.89]`, normalized to `[0.112, 0.993]`: on the unit circle, right beside the software chunk and far from the medical one. Retrieval is now just geometry.

## Step 5: Find Similar Embeddings

Now ask the database for the stored embedding closest to your query. It returns the software engineering section. But how does it decide "closest"? Cosine similarity — worth understanding, since you'll read these scores all section.

## Cosine Similarity

The database measures similarity by taking the cosine of the angle between two vectors. You get back a number between -1 and 1:

- **1.0** — the vectors point in exactly the same direction; the texts are about the same thing in the same proportions
- **0.0** — the vectors are perpendicular; the texts are unrelated
- **-1.0** — the vectors point in opposite directions; maximally different, though rare with real text embeddings

In your example, the query scores **0.983** against the software engineering chunk — very similar — and **0.398** against the medical research chunk. The ranking is unambiguous.

Notice the medical chunk doesn't score near zero: shared bug/infection vocabulary gives it real, weaker similarity. Retrieval is a ranking exercise, not pass/fail — hence later lessons on how many results to take and how to re-order them.

One implementation note: with normalized vectors, cosine similarity reduces to a dot product, which is why vector databases can compute it so fast at scale.

## Cosine Distance

You'll often see "cosine distance" in vector database documentation instead. It's simply `1 - cosine similarity`, which flips the scale so smaller numbers mean more similar:

- **0.0** — very similar
- **1.0** — perpendicular
- **2.0** — completely opposite

The two measures carry the same information, and confusing them is a classic source of bugs. So whenever you read a score, first establish which convention produced it. A distance of 0.98 is a poor match; a similarity of 0.98 is an excellent one.

## Step 6: Build the Final Prompt

Finally, you take the user's question and your most relevant chunk — the software engineering section — and combine them into a prompt for CLD, with tags separating the user's words from your retrieved evidence:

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

That's the complete pipeline: CLD answers from the excerpt, not its general knowledge. It runs on every query — **chunk → embed → store** offline, then **embed query → find nearest → prompt**. Later refinements (lexical search, fusion, reranking, contextual chunks) modify one stage without changing the skeleton.

## Key takeaways

- RAG has an offline phase (chunk, embed, index) and a per-query phase (embed question, retrieve, prompt).
- Normalization rescales embeddings to unit length so comparison reflects direction — topic mix — not magnitude.
- Cosine similarity runs from -1 to 1, higher meaning more similar; cosine distance is `1 - similarity`, lower meaning closer. Know which one your tool returns.
- Query and chunks must share an embedding model for their geometry to be comparable.
- Retrieved chunks are ranked, not certified — even the best match may be weak, and runners-up carry partial similarity.
- The final prompt separates the question from retrieved evidence, typically with tags.

---

**Previous:** [Lesson 36: Text Embeddings](../36-text-embeddings/README.md) · **Next:** [Lesson 38: Implementing the RAG Flow](../38-implementing-the-rag-flow/README.md) · [Back to Module 12 index](../../README.md)
