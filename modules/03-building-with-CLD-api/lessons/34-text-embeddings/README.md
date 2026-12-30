# Text Embeddings

> **Source:** [Text embeddings on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/text-embeddings) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson: download `notebooks.zip` and `report.zip` from the Downloads section at the end of the lesson, unzip them, and put `002_embeddings.ipynb` and `report.md` in the same folder as your `.env` file. The PDF mentioned in the video isn't available here. To get a VoyageAl API key, follow the setup steps in the CLD docs, which use a MongoDB Atlas account. Use Python 3.14 or earlier for this notebook, because the VoyageAl library doesn't support Python 3.15 yet.

## Objectives

- Frame chunk selection as a search problem and explain why keyword matching is not enough.
- Define a text embedding and describe what its numbers do and do not mean.
- Explain semantic search: relevance by meaning rather than by shared words.
- Set up a VoyageAl account, API key, and client, and generate an embedding from Python.
- Understand the `input_type` distinction between queries and documents, and why the same model must embed both sides.

After breaking a document into chunks, the next step in a RAG pipeline is finding which chunks are most relevant to a user's question. This is essentially a search problem — you need to look through all your text chunks and identify the ones that relate to what the user is asking about.

That search quality decides whether CLD sees the passage that actually answers the question or a plausible-looking distraction, so it's worth being deliberate about how you do it.

## Semantic Search

The most common approach for finding relevant chunks is semantic search. Unlike keyword-based search that looks for exact word matches, semantic search uses text embeddings to understand the meaning and context of both the user's question and each text chunk.

Keyword matching fails you in both directions. It misses relevant chunks that discuss the topic in different words — a question about "bugs engineers fixed" should find a chunk about "defects resolved by the development team," which shares almost no vocabulary with the question. And it promotes irrelevant chunks that share words in the wrong sense — a medical chunk calling a pathogen a "bug" matches the keyword perfectly while being useless for the question. Words are ambiguous and synonyms are everywhere; matching strings is not matching meaning.

## Text Embeddings

A text embedding is a numerical representation of the meaning contained in some text. Think of it as converting words and sentences into a format that computers can work with mathematically.

Here's how the process works:

- You feed text into an embedding model
- The model outputs a long list of numbers (the embedding)
- Each number ranges from -1 to +1
- These numbers represent different qualities or features of the input text

The crucial property is geometric: texts with similar meanings get vectors that point in similar directions, and texts about unrelated topics get vectors pointing elsewhere. That turns "find chunks relevant to this question" into arithmetic. You embed the question, you embed every chunk, and you rank chunks by how close their vectors are to the question's vector. The medical "bug" chunk and the software "bugs fixed" question land far apart despite sharing a word; the "defects resolved" chunk lands nearby despite sharing none.

## Understanding the Numbers

Each number in an embedding is essentially a "score" for some quality of the input text. However, here's the important caveat: we don't know precisely what each number represents.

While it's helpful to imagine that one number might represent "how happy the text is" or "how much the text talks about oceans," these are just conceptual examples. The actual meaning of each dimension is learned by the model during training and isn't directly interpretable by humans. Meaning is encoded in the pattern of the whole vector, not in any single coordinate.

Practically, this means embeddings are for comparison, not inspection. You can't debug a bad retrieval by reading the numbers; you debug it by looking at which texts the model placed near each other and adjusting your chunking, your model choice, or your query phrasing. It also means embeddings from different models — or different versions of a model — live in different spaces and can't be mixed. If you embed a chunk with one model and a question with another, you get numbers that look comparable but aren't. Pick one embedding model for your whole pipeline, and re-embed everything if you change it.

## VoyageAl for Embeddings

Since Anthropic doesn't currently provide embedding generation, the recommended provider is VoyageAl. You'll need to:

- Sign up for a separate VoyageAl account
- Get an API key (free to get started)
- Add the key to your environment variables

In your `.env` file, add:

```bash
VOYAGE_API_KEY=your-voyage-key
```

It sits alongside your `ANTHROPIC_API_KEY`, so your `.env` ends up holding both keys.

## Implementation

First, install the VoyageAl library:

```bash
%pip install voyageai
```

Then set up the client and create a function to generate embeddings:

```python
import voyageai
from dotenv import load_dotenv

load_dotenv()  # reads VOYAGE_API_KEY from .env

voyage = voyageai.Client()

def embed_text(text, model="voyage-4-large", input_type="query"):
    """Return the embedding vector for a single piece of text."""
    result = voyage.embed([text], model=model, input_type=input_type)
    return result.embeddings[0]
```

A few details in this snippet matter:

- **The API takes a list.** `voyage.embed` accepts multiple texts at once and returns one embedding per input, in order. The helper above passes a one-item list for convenience; when you embed a whole document's chunks, pass them in batches rather than one call per chunk — it's faster and cheaper.
- **`input_type` distinguishes queries from documents.** Embedding models are often trained asymmetrically: a short question and a long passage that answers it are different kinds of text, and telling the model which kind it's looking at (`"query"` for the user's question, `"document"` for stored chunks) improves matching. Use it consistently — documents embedded as documents, questions embedded as queries.
- **Model choice is a pipeline-wide commitment.** Whatever model you choose, every chunk and every query must go through the same one, and changing models later means re-embedding your corpus.

When you run this function on a text chunk, you'll get back a list of floating-point numbers representing the embedding — hundreds to thousands of numbers depending on the model. That list is the chunk's address in meaning-space. The process is quick and straightforward — the real challenge is understanding how to use these embeddings effectively in your RAG pipeline for finding the most relevant content.

To place this in the whole design: in preprocessing, you chunk each document and embed every chunk once, storing text and vector together. At question time, you embed the question with the same model, rank chunks by vector similarity, and put the top few in the prompt for CLD. So you compute embeddings at two very different rates — in bulk, once, for documents; singly, per request, for queries — which is why the document side is worth batching and caching, while the query side needs to be fast.

One limitation to keep in mind: embeddings capture overall topical meaning, which makes them strong on paraphrase and concepts but sometimes weak on exact strings — part numbers, error codes, rare names — where the literal characters are the point. That weakness is real enough that a later lesson adds lexical (keyword) search alongside semantic search rather than replacing one with the other.

The next step is learning how to compare embeddings to determine which chunks are most similar to a user's question, which forms the core of the semantic search process.

## Key takeaways

- Selecting chunks is a search problem; keyword matching misses paraphrases and promotes wrong-sense matches.
- An embedding is a vector of numbers representing a text's meaning; similar meanings produce nearby vectors.
- Individual dimensions aren't human-interpretable; meaning lives in the whole pattern, and vectors are only comparable within the same model.
- Anthropic recommends VoyageAl for embeddings; you need a separate key in your `.env` next to your Anthropic key.
- Embed documents with `input_type="document"` (batched, once, in preprocessing) and questions with `input_type="query"` (per request), always with the same model.
- Semantic search is weak on exact strings like codes and part numbers — a gap lexical search fills later in the section.

---

**Previous:** [Lesson 33: Text chunking strategies](../33-text-chunking-strategies/README.md) · **Next:** [Lesson 35: The full RAG flow](../35-the-full-rag-flow/README.md) · [Back to module overview](../../README.md)
