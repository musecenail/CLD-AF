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

## The search problem, restated

Chunking gave you a pile of text pieces. Retrieval now has to answer, for each user question: which of these pieces are about what the user is asking? That is a search problem, and the naive solution — match shared words — fails on exactly the cases that matter. A question about "bugs the engineers fixed" shares vocabulary with a medical section that calls a pathogen a bug, and shares almost none with the engineering section that discusses infection vectors. Word overlap points the wrong way; meaning points the right way.

**Semantic search** is search over meaning. It works by converting both the question and every chunk into a numerical form where *similar meanings produce similar numbers*, then comparing numerically. The conversion is done by an **embedding model**, and its output is a **text embedding**.

## What an embedding is

Feed a piece of text into an embedding model and it returns a long list of floating-point numbers — hundreds or thousands of them, each roughly in the range −1 to +1. That list is a coordinate in a high-dimensional space, positioned so that texts with related meaning land near each other and unrelated texts land far apart.

It is tempting to read the coordinates like a report card: this dimension is happiness, that one is formality, another is how much the text mentions the ocean. Resist the temptation. Those are teaching metaphors. The model learned its features during training; they are not labeled, not individually interpretable, and not aligned with human categories in any clean way. What *is* meaningful is geometry: distances and angles between embeddings reliably reflect semantic similarity, even though no single coordinate explains itself.

That opacity is fine, because you never need to interpret an embedding — you only need to compare them. The next lesson turns comparison into a ranking.

Two practical consequences follow from the geometry:

- **Same model, same space.** Embeddings are only comparable if one model produced them. Embed your chunks with one model and your queries with another and the coordinates live in different spaces; similarity scores become noise. Pick a model, use it for everything, and re-embed the corpus if you ever switch.
- **Length is absorbed.** A sentence and a paragraph both become one fixed-length vector. That is convenient, but it also means a long chunk's embedding averages all its topics — another reason chunk coherence matters.

## Embeddings on Vertex Al

CLD itself does not produce embeddings; generation and embedding are different jobs done by different models. On Google Cloud, the embedding model used in this course is `text-embedding-005`, reached through the Google GenAl SDK rather than the Anthropic SDK. Your RAG system therefore talks to two model families: a Google embedding model for search, and CLD on Vertex Al for answers. That split is normal — keep the clients separate in your code and be explicit about which is which.

Install the SDK:

```bash
pip install google-genai
```

Then construct a client pointed at Vertex Al and wrap the embedding call in a small helper:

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

Points to notice:

- The client is configured with your Google Cloud project and `vertexai=True`, so authentication rides on the same Application Default Credentials or service account you set up earlier in the module — no separate API key.
- `embed_content` accepts a single string or a list, which matters for cost and latency: embedding a whole corpus one chunk per call is slow. Batch where the API allows, and cache results — a chunk's embedding never changes unless the chunk or the model does.
- The return value is a list of vectors, one per input, in order. Each vector is the list of floats you will store and compare.

Try it on a few sentences with obvious relationships — two about software defects, one about weather — and print the first few numbers of each. You will not learn anything from the numbers themselves, which is precisely the point; their usefulness appears only under comparison.

## Where this fits

Embeddings are the representation layer of RAG. Chunking decided *what* the units are; embeddings decide *where each unit sits* in meaning-space; the next step is storing those positions so a query's position can be matched against them efficiently. Everything after this lesson — hybrid search, reranking, contextual retrieval — is about improving what gets compared or how results are ordered. The embedding itself stays the same idea throughout: meaning, made measurable.

One caution to carry forward: semantic similarity is not relevance, and relevance is not truth. An embedding search will happily return the chunk *most similar* to a question even when no chunk actually answers it. Your system needs a stance on weak matches — thresholds, fallbacks, or letting CLD say the documents do not cover it — rather than assuming the top result is always good enough.

## Key takeaways

- An embedding is a list of numbers positioning text in a space where closeness means similar meaning.
- Individual dimensions are not interpretable; only comparisons between embeddings carry information.
- Semantic search finds conceptually related chunks even when wording differs, unlike keyword matching.
- CLD does not generate embeddings — on Vertex Al use a dedicated model such as `text-embedding-005` via the Google GenAl SDK.
- Chunks and queries must be embedded by the same model, or similarity scores are meaningless.
- Batch embedding calls and cache vectors; re-embed only when text or model changes.

---

**Previous:** [Lesson 35: Text Chunking Strategies](../35-text-chunking-strategies/README.md) · **Next:** [Lesson 37: The Full RAG Flow](../37-the-full-rag-flow/README.md) · [Back to Module 12 index](../../README.md)
