# Lesson 38: Implementing the RAG Flow

> **Source:** [Implementing the RAG flow — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/implementing-the-rag-flow)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text. The lesson uses a downloadable sample `report.md`; substitute any sectioned markdown document.

## Objectives

By the end of this lesson you should be able to:

- Implement the five implementation steps: chunk, embed, store, embed query, search.
- Explain why chunk text is stored alongside its embedding.
- Read search results as (document, distance) pairs and interpret the scores.
- Recognize what a production vector database adds over a teaching implementation.

Before you start, grab `report.zip` from the Downloads section at the end of the lesson, unzip it, and put `report.md` in the same folder as your code.

You understand the flow conceptually, so let's implement it step by step — all five stages, using your section chunker and Vertex Al embedding helper from earlier lessons.

## Setting Up the Vector Database

You'll use a custom `VectorIndex` class for storing and searching embeddings; it handles storage, cosine distance, and document retrieval.

That stand-in deserves a moment. It keeps vectors in memory and computes distance against every one per search — exactly right for learning, since the interface is the real one, and exactly wrong for scale, where approximate-nearest-neighbor indexes, persistence, filtering, and concurrency matter. Program against the interface (add vector with document, search by vector, get ranked results) and you can swap in a real engine later unchanged.

## The Five-Step RAG Implementation

Let's walk through each step of the process.

### Step 1: Chunk the Text by Section

First, you break your source document into manageable chunks, using the same section-based approach from earlier:

```python
with open("report.md") as f:
    report_text = f.read()

chunks = split_by_heading(report_text)
print(len(chunks), "chunks")
```

Section chunking suits this report because its headings are reliable. Sanity-check the output first — print each chunk's first line and length. Empty chunks, one giant chunk, or headings split from bodies are cheaper to catch now than after indexing.

### Step 2: Generate Embeddings for Each Chunk

Next, you convert each chunk into a numerical embedding that captures its meaning, so you can compare pieces of text mathematically:

```python
chunk_vectors = embed(chunks)   # one vector per chunk, same order
assert len(chunk_vectors) == len(chunks)
```

Batch the call as your helper allows, and keep that assertion: later steps pair chunks with vectors positionally, so a silent length mismatch corrupts your index into mysteriously wrong retrieval.

### Step 3: Store Embeddings in the Vector Database

Now you create your vector store and populate it with your embeddings and their associated text:

```python
index = VectorIndex()
for vector, chunk in zip(chunk_vectors, chunks):
    index.add_vector(vector, {"content": chunk})
```

Notice you store both embedding and original text — crucial, as you'll see below. Give that document dictionary some thought, too: with multiple documents you'll want each chunk's source file, and in production you'll filter on metadata (tenant, date, access level) *before* ranking so users never retrieve chunks they may not see. Leaving room now saves a re-index.

### Step 4: Generate an Embedding for the User Query

When a user asks a question, you convert their query into the same embedding space as your stored documents:

```python
question = "What did the software engineering department do last year?"
question_vector = embed(question)[0]
```

Same model as the chunks — that rule from the embeddings lesson is load-bearing now. Your helper returns a list of vectors, so you take the first one.

### Step 5: Search for Relevant Documents

Finally, you search your vector store for the most relevant chunks:

```python
results = index.search(question_vector, k=2)

for document, distance in results:
    print(f"distance={distance:.3f}")
    print(document["content"][:200].replace("\n", " "))
    print("---")
```

This returns your two most similar chunks with cosine distances, smallest first: your query vector goes in, and the database finds the stored vectors closest to it.

## Understanding the Results

Run this with the software engineering question and you get back two sections:

- **Section 2: Software Engineering** — Project Phoenix Stability Enhancements (distance: 0.71)
- **Methodology** section (distance: 0.72)

Lower distance means more similar, and both results are relevant. Two observations:

First, your ranking is right — the engineering section leads.

Second, the absolute numbers are unimpressive: distances near 0.7 mean similarities near 0.3, nowhere near the toy example's 0.983. That's normal; a question and a report section are different kinds of text, so real pairs rarely score near 1. Judge retrieval by *relative* ranking and whether the right chunks surface — which is why fixed thresholds copied from tutorials misfire.

While developing, print ranks two through five, too. They tell you whether the right chunk barely won, lost narrowly, or was never in contention — three problems, three fixes (chunking, search method, corpus coverage).

Retrieval isn't the product; the answer is. Close the loop by joining your chunks to the question in a tagged prompt for CLD on Vertex Al:

```python
context = "\n\n".join(doc["content"] for doc, _ in results)
prompt = f"""Answer using only the report excerpts below.
If they do not contain the answer, say so.

<excerpts>
{context}
</excerpts>

<question>{question}</question>"""
```

That instruction to admit missing coverage matters: without it, CLD may answer fluently from general knowledge, defeating grounding.

## Why Store Content with Embeddings

Why store text with each embedding? Embeddings are just numbers with no direct meaning to humans — alone, they aren't useful to you. When search returns matches, you need the actual text to understand and prompt with; numbers alone can't be prompted.

Some implementations store only an ID pointing back to the text, fetching it (plus metadata) from a document store. You're storing content directly for simplicity. Either way: a vector must lead back to readable, attributable text.

## What's Next

This covers the core workflow and it works — but real applications hit cases where it misbehaves, and those weaknesses define the rest of this section. Pure semantic search can miss exact terms like incident IDs; merging a second method needs a principled way to combine rankings; your top chunk isn't always most relevant once a model reads it closely; and context-stripped chunks retrieve poorly. Each of the next four lessons attacks one refinement.

## Key takeaways

- The implementation is five steps: chunk, embed chunks, store vector+text, embed query, search.
- Store readable content (or a reference to it) with every vector; numbers alone cannot be prompted.
- Program against a small index interface so a teaching implementation can be swapped for a real vector database.
- Search returns ranked (document, distance) pairs; smaller distance means closer.
- Real question-to-section distances are often large in absolute terms — evaluate ranking quality, not score magnitude.
- Instruct CLD to answer from the excerpts and to say when they do not cover the question.

---

**Previous:** [Lesson 37: The Full RAG Flow](../37-the-full-rag-flow/README.md) · **Next:** [Lesson 39: BM25 Lexical Search](../39-bm25-lexical-search/README.md) · [Back to Module 12 index](../../README.md)
