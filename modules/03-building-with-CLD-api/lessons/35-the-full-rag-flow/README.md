# The Full RAG Flow

> **Source:** [The full RAG flow on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/the-full-rag-flow) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Walk the complete RAG pipeline end to end: chunk, embed, store, embed the query, search, prompt.
- Distinguish the preprocessing phase (done once, ahead of time) from the query phase (done per question).
- Explain normalization and why embedding vectors are scaled to unit length.
- Define cosine similarity and cosine distance, their ranges, and how to read their values.
- Trace a worked two-chunk example with concrete numbers from question to final prompt.

Now that we've covered the basics of RAG, text chunking, and embeddings, let's walk through the complete RAG pipeline step by step. This example will show you exactly how all these pieces work together to retrieve relevant information and generate responses.

The single most important structural idea to keep in mind as you go: the pipeline has two phases with very different timing. Preprocessing happens once, before any user shows up. Query time happens per question, with a user waiting on it. Everything expensive and bulk belongs in the first phase; everything in the second has to be fast.

## Step 1: Chunk Your Source Text

First, we take our source document and break it into manageable chunks. For this example, we'll use two simple text sections:

- Section 1: Medical Research — a section about significant strides in understanding XDR-47, a "bug" the researchers have not seen before.
- Section 2: Software Engineering — a section about the division dedicating significant effort to studying various infection vectors in its distributed systems.

Notice that each section borrows the other field's vocabulary. That deliberate confusability is exactly the situation where keyword search misleads you and semantic search earns its place. In a real system you'd have hundreds or thousands of chunks — here, one chunk per section is enough to see the mechanics.

## Step 2: Generate Embeddings

Next, we convert each text chunk into numerical embeddings using an embedding model. To make this easier to understand, let's imagine we have a perfect embedding model that always returns exactly two numbers, and we know what each number represents.

In our imaginary model:

- The first number represents how much the text talks about the medical field
- The second number represents how much the text talks about software engineering

For the medical research section, we might get `[0.97, 0.34]` — very medical-focused, but with some software elements due to the word "bug." For the software engineering section, we get `[0.30, 0.97]` — heavily software-focused, but with medical undertones from "infection vectors."

That cross-contamination is realistic. Real models output hundreds of numbers whose individual meanings you don't know, but just like our toy model, they reflect all the signals in the text, weighted, rather than forcing the text into a single category.

## Normalization

The embedding API typically performs a normalization step that scales each vector to have a magnitude of 1.0. You don't need to worry about the math here — it's handled automatically. This gives us normalized vectors like `[0.944, 0.331]` and `[0.295, 0.955]`.

We can visualize these embeddings on a unit circle, where each point represents one of our text chunks. Normalizing doesn't change a vector's direction, only its length — and once every vector has length 1, comparing two vectors reduces to comparing their directions, which is precisely the "same topic?" question you're asking. In production your vectors have hundreds of dimensions and sit on a unit hypersphere, but the geometry is the same idea.

## Step 3: Store in Vector Database

We store these embeddings in a vector database — a specialized database optimized for storing, comparing, and searching through long lists of numbers like our embeddings. You store each chunk's text together with its embedding, so when a vector wins the search, you can get the actual words back.

At small scale you could keep your vectors in a list and compare against all of them. At large scale, specialized indexing is what makes nearest-neighbor search fast enough for interactive use.

At this point, we pause. All the work so far has been preprocessing that happens ahead of time. Now we wait for a user to submit a query — possibly for days. Note what that implies operationally: if your source documents change, you have to run preprocessing again for the changed material, or your answers will be grounded in stale chunks.

## Step 4: Process User Query

When a user asks a question like "I'm curious about the company. In particular, what did the software engineering dept do this year?", we run their query through the same embedding model.

That "same model" part is non-negotiable: vectors from different models aren't comparable, so your query has to be embedded the same way your chunks were.

This query gets embedded as something like `[0.1, 0.89]` — low medical score, high software engineering score. After normalization, we get `[0.112, 0.993]`.

## Step 5: Find Similar Embeddings

We send the user's query embedding to our vector database and ask it to find the most similar stored embeddings.

The database returns the software engineering section because it's the closest match to what the user asked about. Its direction nearly overlaps the query's, while the medical chunk points somewhere quite different.

## How Similarity Works: Cosine Similarity

The vector database uses cosine similarity to determine which embeddings are most similar. This measures the cosine of the angle between two vectors. Because it depends only on direction, it's unaffected by vector length — which is why normalization and cosine similarity pair so naturally.

Key points about cosine similarity:

- Results range from -1 to 1
- Values close to 1 mean high similarity — the vectors point in nearly the same direction
- Values close to -1 mean very different — opposite directions
- 0 means perpendicular (no relationship)

In our example, the cosine similarity between the user query and the software engineering chunk is 0.983 — very high similarity. The similarity with the medical research chunk is only 0.398 — much lower. The gap between those two numbers is the retrieval decision, made quantitative.

In code, computing cosine similarity is a dot product divided by the vector lengths (which are 1.0 for normalized vectors):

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

In a real system you usually retrieve the top *k* chunks (often 3–10) rather than only the single best, trading prompt size against the chance that the information you need is spread across several chunks.

## Cosine Distance

You'll often see "cosine distance" in vector database documentation. This is simply calculated as `(1 - cosine similarity)`. With cosine distance:

- Values close to 0 mean high similarity
- Larger values mean less similarity (up to 2 for opposite vectors)

This adjustment makes the numbers easier to interpret in many contexts. The two measures carry identical information, so just check which one your tools report before you interpret a threshold — if you confuse them, you invert your ranking logic.

## Step 6: Create the Final Prompt

Finally, we take the user's question and the most relevant text chunk we found, combine them into a prompt, and send it to CLD for a response.

The prompt might look like:

```text
Answer the user's question about the financial document.

<user_question>
How many bugs did engineers fix this year?
</user_question>

<report>
## Section 2: Software Engineering

[the retrieved software engineering chunk text goes here]
</report>
```

Note the division of labor: retrieval decided *what CLD sees*; CLD decides *what to say about it*. When your RAG system answers badly, your first diagnostic question is always which half failed — was the right chunk retrieved and misread, or was the wrong chunk retrieved in the first place? The similarity scores from Step 5 are your evidence for the second case.

And that's the complete RAG pipeline! The system successfully retrieved the most relevant information based on semantic similarity and provided it as context for generating an accurate response.

## Key takeaways

- RAG has two phases: preprocessing (chunk → embed → store, once) and query time (embed query → search → prompt, per question).
- Embeddings are normalized to unit length so your comparison is purely about direction.
- A vector database stores chunk text with its embedding and finds nearest vectors efficiently at scale.
- You must embed the query with the same model you used for the chunks.
- Cosine similarity runs from -1 (opposite) through 0 (unrelated) to 1 (same direction); cosine distance is `1 - similarity`, so near 0 means similar.
- Your final prompt combines the question and retrieved chunks in tagged sections; retrieval quality caps answer quality.

---

**Previous:** [Lesson 34: Text embeddings](../34-text-embeddings/README.md) · **Next:** [Lesson 36: Implementing the RAG flow](../36-implementing-the-rag-flow/README.md) · [Back to module overview](../../README.md)
