# Text Embeddings

> **Source:** [Text embeddings on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/text-embeddings) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson (`002_embeddings.ipynb` plus the sample `report.md`). It uses VoyageAl for embeddings; the lesson notes the VoyageAl library requires Python 3.14 or earlier, and that getting a VoyageAl key currently goes through a MongoDB Atlas account per the CLD docs setup steps.

## Objectives

- Frame chunk selection as a search problem and explain why keyword matching is not enough.
- Define a text embedding and describe what its numbers do and do not mean.
- Explain semantic search: relevance by meaning rather than by shared words.
- Set up a VoyageAl account, API key, and client, and generate an embedding from Python.
- Understand the `input_type` distinction between queries and documents, and why the same model must embed both sides.

## From chunks to search

The previous lesson produced chunks. This lesson answers the next question: given a user's question and potentially thousands of chunks, which few chunks deserve a place in the prompt? That is a search problem, and its quality determines whether CLD sees the passage that actually answers the question or a plausible-looking distraction.

The naive search method is keyword matching: rank chunks by how many of the question's words they contain. It fails in both directions. It misses relevant chunks that discuss the topic in different words — a question about "bugs engineers fixed" should find a chunk about "defects resolved by the development team," which shares almost no vocabulary with the question. And it promotes irrelevant chunks that share words in the wrong sense — a medical chunk calling a pathogen a "bug" matches the keyword perfectly while being useless for the question. Words are ambiguous and synonyms are everywhere; matching strings is not matching meaning.

## Semantic search and embeddings

**Semantic search** ranks by meaning instead. Its enabling technology is the **text embedding**: a numerical representation of what a piece of text means, produced by an embedding model. You feed text in; you get back a long list of floating-point numbers — a vector — with each number typically in the range −1 to +1.

The crucial property is geometric: texts with similar meanings get vectors that point in similar directions, and texts about unrelated topics get vectors pointing elsewhere. That turns "find chunks relevant to this question" into arithmetic: embed the question, embed every chunk, and rank chunks by how close their vectors are to the question's vector. The medical "bug" chunk and the software "bugs fixed" question land far apart despite sharing a word; the "defects resolved" chunk lands nearby despite sharing none.

## What the numbers mean — and what they don't

It is tempting to imagine each position in the vector as a labelled dial: this dimension measures formality, that one measures how much the text talks about the ocean, another how happy it sounds. As a mental picture that is harmless, but do not take it literally. The dimensions are learned by the model during training, they do not correspond to human-named qualities, and no individual number has an interpretation you can rely on. Meaning is encoded in the pattern of the whole vector, not in any single coordinate.

Practically, this means embeddings are for comparison, not inspection. You cannot debug a bad retrieval by reading the numbers; you debug it by looking at which texts the model placed near each other and adjusting chunking, model choice, or query phrasing. It also means embeddings from different models — or different versions of a model — live in different spaces and cannot be mixed: a chunk embedded with one model and a question embedded with another produce numbers that look comparable but are not. Pick one embedding model for the whole pipeline, and re-embed everything if you change it.

## Getting embeddings: VoyageAl

Anthropic does not currently offer its own embedding generation, so the course uses **VoyageAl**, the provider Anthropic recommends for this purpose. Setup is a separate account and API key (there is a free tier to start), stored in your environment alongside your Anthropic key:

```bash
# .env
ANTHROPIC_API_KEY=your-anthropic-key
VOYAGE_API_KEY=your-voyage-key
```

Install the client library and wrap it in a small helper:

```bash
pip install voyageai
```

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

- **The API takes a list.** `voyage.embed` accepts multiple texts at once and returns one embedding per input, in order. The helper above passes a one-item list for convenience; when embedding a whole document's chunks, pass them in batches rather than one call per chunk — it is faster and cheaper.
- **`input_type` distinguishes queries from documents.** Embedding models are often trained asymmetrically: a short question and a long passage that answers it are different kinds of text, and telling the model which kind it is looking at (`"query"` for the user's question, `"document"` for stored chunks) improves matching. Use it consistently — documents embedded as documents, questions embedded as queries.
- **Model choice is a pipeline-wide commitment.** The lesson uses a current Voyage general-purpose model. Whatever you choose, every chunk and every query must go through the same model, and changing models later means re-embedding the corpus.

Running the helper on a chunk returns a long list of decimals — hundreds to thousands of numbers depending on the model. That list is the chunk's address in meaning-space. Generation itself is quick and unglamorous; the interesting engineering is in how you compare these vectors and build a search step around them, which is the next lesson.

## Where embeddings sit in the pipeline

To place this lesson in the whole design: preprocessing chunks each document (Lesson 33) and embeds every chunk once, storing text and vector together. At question time, the question is embedded with the same model, chunks are ranked by vector similarity, and the top few are placed in the prompt for CLD. Embeddings are therefore computed at two very different rates — bulk, once, for documents; single, per request, for queries — which is why the document side is worth batching and caching, while the query side needs to be fast.

One limitation to keep in mind: embeddings capture overall topical meaning, which makes them strong on paraphrase and concepts but sometimes weak on exact strings — part numbers, error codes, rare names — where the literal characters are the point. That weakness is real enough that a later lesson adds lexical (keyword) search alongside semantic search rather than replacing one with the other.

## Key takeaways

- Selecting chunks is a search problem; keyword matching misses paraphrases and promotes wrong-sense matches.
- An embedding is a vector of numbers representing a text's meaning; similar meanings produce nearby vectors.
- Individual dimensions are not human-interpretable; meaning lives in the whole pattern, and vectors are only comparable within the same model.
- Anthropic recommends VoyageAl for embeddings; you need a separate key in your `.env` next to your Anthropic key.
- Embed documents with `input_type="document"` (batched, once, in preprocessing) and questions with `input_type="query"` (per request), always with the same model.
- Semantic search is weak on exact strings like codes and part numbers — a gap lexical search will fill later in the section.

---

**Previous:** [Lesson 33: Text chunking strategies](../33-text-chunking-strategies/README.md) · **Next:** [Lesson 35: The full RAG flow](../35-the-full-rag-flow/README.md) · [Back to module overview](../../README.md)
