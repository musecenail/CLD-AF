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

## From diagram to code

The previous lesson traced the pipeline conceptually. This one builds it, using pieces you already have: the section chunker from the chunking lesson, the Vertex Al embedding helper from the embeddings lesson, and a small custom vector index standing in for a production vector database.

That stand-in is worth a moment. A teaching `VectorIndex` keeps vectors in memory, computes cosine distance against every stored vector on each search, and returns the nearest few. That is exactly right for learning — the interface is the real one — and exactly wrong for scale, where approximate-nearest-neighbor indexes, persistence, filtering, and concurrency matter. Learn the shape here; swap the engine later without changing your pipeline code, provided you program against the interface: add a vector with its document, search by vector, get ranked results.

## Step 1: chunk by section

```python
with open("report.md") as f:
    report_text = f.read()

chunks = split_by_heading(report_text)
print(len(chunks), "chunks")
```

Section chunking suits this report because its headings are reliable. Sanity-check the output before going further: print each chunk's first line and length. Empty chunks, a single giant chunk, or headings separated from their bodies are all cheaper to catch now than after indexing.

## Step 2: embed every chunk

```python
chunk_vectors = embed(chunks)   # one vector per chunk, same order
assert len(chunk_vectors) == len(chunks)
```

Batch the call as the helper allows. The assertion looks trivial and earns its keep: every later step pairs chunks with vectors positionally, so a silent length mismatch corrupts the index in ways that surface as mysteriously wrong retrieval.

## Step 3: store vectors with their text

```python
index = VectorIndex()
for vector, chunk in zip(chunk_vectors, chunks):
    index.add_vector(vector, {"content": chunk})
```

The document dictionary stored beside each vector is not decoration. An embedding is an opaque list of numbers; when search returns it, you need the actual words to put in a prompt. Storing the content with the vector is the simplest way to guarantee that. Larger systems often store an ID instead and fetch text (plus metadata like source file, section, and permissions) from a document store — the principle is identical: a vector must lead back to readable, attributable text.

Metadata deserves a thought even in the toy version. The moment you have more than one document, you will want to know which file a chunk came from, and production systems filter on metadata — by tenant, by date, by access level — *before* ranking, so users never retrieve chunks they may not see. Designing the document dictionary with room for that now saves a re-index later.

## Step 4: embed the question

```python
question = "What did the software engineering department do last year?"
question_vector = embed(question)[0]
```

Same model as the chunks — the rule from the embeddings lesson, now load-bearing. The helper returns a list of vectors, so take the first.

## Step 5: search and inspect

```python
for document, distance in index.search(question_vector, k=2):
    print(f"distance={distance:.3f}")
    print(document["content"][:200].replace("\n", " "))
    print("---")
```

`search` returns the `k` nearest documents with their cosine distances, smallest first. For the sample report and this question, the top hits are the software-engineering section and a methodology section, at distances around 0.71–0.72. Two observations:

- **The ranking is right.** The engineering section leads, which is what the question asks about.
- **The absolute numbers are unimpressive.** Distances near 0.7 correspond to similarities near 0.3 — far from the toy example's 0.983. Real embeddings of real prose rarely produce near-1 similarities for question-versus-section pairs, because a question and a report section are different kinds of text. Judge retrieval by *relative* ranking and by whether the right chunks surface, not by expecting scores near the theoretical maximum. This is also why fixed similarity thresholds copied from tutorials so often misfire.

Print more than the top hit while developing. Looking at ranks two through five tells you whether the right chunk barely won, lost narrowly, or was never in contention — three different problems with three different fixes (chunking, search method, corpus coverage).

## Closing the loop to CLD

Retrieval is not the product; the answer is. The retrieved chunks join the question in a tagged prompt, and CLD on Vertex Al generates the response:

```python
context = "\n\n".join(doc["content"] for doc, _ in results)
prompt = f"""Answer using only the report excerpts below.
If they do not contain the answer, say so.

<excerpts>
{context}
</excerpts>

<question>{question}</question>"""
```

The instruction to admit missing coverage matters: without it, a model handed irrelevant excerpts may still produce a fluent answer from general knowledge, defeating the purpose of grounding.

## What is still missing

This baseline works, and its weaknesses define the rest of the section. Pure semantic search can miss exact terms like incident IDs. Merging a second search method needs a principled way to combine rankings. The top-ranked chunk is not always the most relevant once a model reads it closely. And chunks stripped of document context retrieve worse than they should. Each of the next four lessons attacks one of those.

## Key takeaways

- The implementation is five steps: chunk, embed chunks, store vector+text, embed query, search.
- Store readable content (or a reference to it) with every vector; numbers alone cannot be prompted.
- Program against a small index interface so a teaching implementation can be swapped for a real vector database.
- Search returns ranked (document, distance) pairs; smaller distance means closer.
- Real question-to-section distances are often large in absolute terms — evaluate ranking quality, not score magnitude.
- Instruct CLD to answer from the excerpts and to say when they do not cover the question.

---

**Previous:** [Lesson 37: The Full RAG Flow](../37-the-full-rag-flow/README.md) · **Next:** [Lesson 39: BM25 Lexical Search](../39-bm25-lexical-search/README.md) · [Back to Module 12 index](../../README.md)
