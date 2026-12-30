# Lesson 36: Text Embeddings

> **Source:** [Text embeddings — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/text-embeddings)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Define a text embedding and explain what the numbers do and do not mean.
- Contrast semantic search with keyword search.
- Generate embeddings on Vertex Al with the Google GenAl SDK.
- Explain why the same embedding model must process chunks and queries.

You've extracted your text chunks. Now comes the next step in your RAG pipeline: figuring out which of those chunks are most relevant to a user's question.

That's a search problem — and how you solve it decides whether CLD gets the right evidence or the wrong evidence.

## Semantic Search

The most common approach you'll use here is **semantic search**. Unlike traditional keyword-based search, which matches shared words, semantic search works from the actual meaning of both the user's question and each chunk. That lets you find conceptually related content even when the exact words don't match.

You saw in the last lesson why this matters. A question about bugs the engineers fixed shares vocabulary with a medical section that calls a pathogen a bug, and shares almost none with the engineering section discussing infection vectors. Word overlap points you the wrong way; meaning points you the right way.

So how do you search by meaning? You convert both the question and every chunk into a numerical form where similar meanings produce similar numbers, then compare numerically. The conversion is done by an **embedding model**, and what it gives you back is a **text embedding**.

## What Are Text Embeddings?

A text embedding is a numerical representation of the meaning in some text. Think of it as translating words and sentences into a format your code can work with mathematically.

Here's how the process works:

- You feed text into an embedding model — "I'm very happy today!", say, or "That movie wasn't great"
- The model outputs a long list of numbers, hundreds or thousands of them: that's your embedding
- Each number falls roughly between -1 and +1
- Together, those numbers capture different qualities or features of your input text

Picture that list as a coordinate in a high-dimensional space: related texts land near each other, unrelated ones far apart. That geometry is the whole trick, and the next lesson turns it into a ranking.

## Understanding the Numbers

Each number in your embedding is essentially a "score" for some quality of the text. But here's the important caveat: you don't actually know what any specific number represents.

It's helpful to imagine that one number might track how happy the text is, another how formal it sounds, another how much it talks about oceans or fruit or driving. Keep those as teaching metaphors only. The model learned its features during training; they aren't labeled, they aren't individually interpretable, and they don't line up with human categories in any clean way.

Don't let that opacity bother you. You never need to interpret an embedding, only compare them — and distances and angles reliably reflect semantic similarity even though no single coordinate explains itself.

Two practical consequences fall out of this geometry, so let's pin them down now:

- **Same model, same space.** Embeddings are only comparable if one model produced them. Embed your chunks with one model and your queries with another and the coordinates live in different spaces, so your similarity scores become noise. Pick a model, use it for everything, and re-embed your corpus if you ever switch.
- **Length gets absorbed.** A sentence and a paragraph both become one fixed-length vector. That's convenient, but it means a long chunk's embedding averages all of its topics — one more reason the chunk coherence from the last lesson matters.

## Embeddings on Vertex Al

Here's a wrinkle you need to plan around: CLD can't generate embeddings directly. Generation and embedding are different jobs, done by different models, so you'll use a specialized embedding model instead. On Vertex Al, the one you'll use in this course is called `text-embedding-005`.

That means your RAG system talks to two model families: a Google embedding model for search, and CLD on Vertex Al for answers. This split is completely normal. Just keep the clients separate in your code and be explicit about which is which.

## Implementation

To work with embeddings on Vertex Al, you'll install the Google GenAl SDK:

```bash
pip install google-genai
```

Here's the basic setup. You construct a client pointed at Vertex Al, then wrap the embedding call in a small helper:

```python
from google import genai

embed_client = genai.Client(
    project="YOUR_PROJECT_ID",
    location="global",
    vertexai=True,
)

def embed(texts):
    """Return one embedding vector per input string."""
    if isinstance(texts, str):
        texts = [texts]
    response = embed_client.models.embed_content(
        model="text-embedding-005",
        contents=texts,
    )
    if not response.embeddings:
        return []
    return [item.values for item in response.embeddings]
```

A few things to notice as you read that:

- Your client is configured with your Google Cloud project and `vertexai=True`, so authentication rides on the same Application Default Credentials or service account you set up earlier in this module. There's no separate API key to manage.
- `embed_content` accepts a single string or a list, and that matters for cost and latency. Embedding a whole corpus one chunk per call is slow, so batch where the API allows — and cache your results, since a chunk's embedding never changes unless the chunk or the model does.
- What you get back is a list of vectors, one per input, in order. Each vector is the list of floating-point numbers you'll store and compare.

Try it on a few sentences — two about software defects, one about weather — and print the first numbers of each. You'll learn nothing from them, which is precisely the point: their usefulness appears only under comparison.

These embeddings are the foundation of semantic search: chunking decided *what* your units are, embeddings decide *where each sits* in meaning-space. Next you'll compare them mathematically to find the chunks closest to a question. Everything after — hybrid search, reranking, contextual retrieval — improves what gets compared or how results are ordered.

One caution to carry forward: semantic similarity isn't relevance, and relevance isn't truth. Embedding search will happily return the chunk *most similar* to a question even when no chunk actually answers it. Your system needs a stance on weak matches — thresholds, fallbacks, or letting CLD say the documents don't cover it — rather than assuming your top result is always good enough.

## Key takeaways

- An embedding is a list of numbers positioning text in a space where closeness means similar meaning.
- Individual dimensions are not interpretable; only comparisons between embeddings carry information.
- Semantic search finds conceptually related chunks even when wording differs, unlike keyword matching.
- CLD does not generate embeddings — on Vertex Al use a dedicated model such as `text-embedding-005` via the Google GenAl SDK.
- Chunks and queries must be embedded by the same model, or similarity scores are meaningless.
- Batch embedding calls and cache vectors; re-embed only when text or model changes.

---

**Previous:** [Lesson 35: Text Chunking Strategies](../35-text-chunking-strategies/README.md) · **Next:** [Lesson 37: The Full RAG Flow](../37-the-full-rag-flow/README.md) · [Back to Module 12 index](../../README.md)
