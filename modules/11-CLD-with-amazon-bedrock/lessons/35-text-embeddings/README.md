# Lesson 35: Text embeddings

**Source:** [Text embeddings — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/text-embeddings)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Explain what a text embedding is and what its numbers represent.
- Explain why keyword matching is not enough to find relevant chunks.
- Generate embeddings on Bedrock with Amazon Titan Embed Text.
- Explain how similar embeddings make semantic search possible.

## Retrieval is a search problem

Once documents are chunked, the pipeline's central question is: given a user's question, which of the thousands of chunks are the relevant ones? This is a search problem, and the naive solution — match the question's keywords against chunk text — fails in instructive ways.

Recall the report with medical and software sections. "How many bugs did engineers fix this year?" shares the word "bug" with the medical chunk, not with the software chunk that actually answers it. Keyword search ranks the wrong chunk first precisely because it matches words rather than meaning. The reverse failure is just as common: a user asks about "getting my money back" while the policy document says "refunds are issued within 30 days" — no shared keywords, perfect semantic match, invisible to keyword search.

What we need is a way to compare *meaning*: a representation of a chunk and a question such that things about the same topic land near each other, whatever words they use. That representation is the embedding, and search over embeddings is called semantic search.

## What an embedding is

A text embedding is a list of numbers — a vector — produced by an embedding model from a piece of text. Feed in a sentence, a paragraph, or a whole chunk; get back, typically, 1024 numbers, each between -1 and +1. The vector is a numerical fingerprint of what the text means.

A helpful mental model: each position in the vector scores the text on some quality. One position might behave like "how happy is this text," another like "how much does this talk about oceans," another like formality, or driving, or fruit. Feed in "I'm very happy today," "That movie wasn't great," and "abcd," and each produces a different pattern of scores reflecting its content — the nonsense string producing something close to noise.

The crucial caveat: nobody assigned those meanings. The embedding model learned its dimensions during training, and individual positions are not human-interpretable. You cannot open a vector, find the "oceans" coordinate, and reason about it. What you *can* rely on is the geometry the training produced: texts with similar meaning get similar vectors, and texts about different things get dissimilar ones. Embeddings are useful as coordinates, not as explanations.

## Generating embeddings on Bedrock

On Amazon Bedrock, the embedding model is Amazon Titan Embed Text (version 2 in the lesson; version 1 is an acceptable substitute for learning if v2 is unavailable in your region or account). You may need to request access to the model in the Bedrock console before the first call succeeds — model access is granted per model, per region.

Embedding generation is an ordinary `invoke_model` call with a small JSON body:

```python
import boto3, json

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

def embed(text, model_id="amazon.titan-embed-text-v2:0",
          dimensions=1024, normalize=True):
    """Return the embedding vector for one piece of text."""
    response = bedrock.invoke_model(
        modelId=model_id,
        body=json.dumps({
            "inputText": text,
            "dimensions": dimensions,
            "normalize": normalize,
        }),
        accept="application/json",
        contentType="application/json",
    )
    return json.loads(response["body"].read())["embedding"]

vector = embed("Engineers fixed 412 bugs this year.")
print(len(vector), vector[:5])   # 1024 numbers, each in [-1, 1]
```

Three parameters deserve attention:

- **`inputText`** — the text to embed. In a RAG pipeline this is one chunk during indexing, and the user's question at query time. Both must go through the *same* model, or the vectors live in different spaces and comparisons are meaningless.
- **`dimensions`** — how many numbers the vector has. 1024 is the full-size default. Smaller vectors are cheaper to store and faster to compare, at some cost in discrimination; it is a knob you tune with measurements, not taste.
- **`normalize`** — scales the vector to unit length. With normalized vectors, comparing two embeddings reduces to a dot product (cosine similarity), which is the standard way to score semantic closeness: 1 means pointing the same direction (very similar meaning), 0 means unrelated, negative means opposite.

Practical notes for real pipelines: embedding calls are billed per input token and are cheap relative to generation, but indexing a large corpus still means one call per chunk, so batch and parallelize ingestion rather than embedding sequentially in a request path. Also record which model and dimension produced your stored vectors — switching embedding models later means re-embedding the whole corpus, because old and new vectors are not comparable.

## Why embeddings make RAG work

The whole mechanism rests on one property: **similar texts produce similar vectors**. Embed the question, embed every chunk, and the chunks whose vectors lie closest to the question's vector are the ones about the same thing — even when they share no words with the question. "Bugs fixed by engineers" lands near the software section; "money back" lands near the refunds policy.

This is what turns retrieval from string matching into meaning matching, and it is why semantic search outperforms keyword search for the fuzzy, paraphrased questions real users ask. It is not magic, though. Embeddings capture topical similarity, and topical similarity is not the same as containing the answer: a chunk *about* refunds in general may outrank the chunk with the specific 30-day figure. Exact identifiers — product codes, error numbers, names — are also weak spots, because meaning-based representation blurs precisely the literal details that matter. Later lessons add keyword search (BM25) and reranking to cover those gaps; embeddings are the foundation, not the whole building.

## Key takeaways

- An embedding is a vector (typically 1024 numbers in [-1, 1]) representing a text's meaning; individual dimensions are learned and not interpretable.
- Keyword matching fails on synonyms and on misleading shared words; semantic search compares meaning instead.
- On Bedrock, generate embeddings with Titan Embed Text via `invoke_model`; request model access first, and use the same model for chunks and questions.
- Normalized vectors make cosine similarity a simple dot product.
- Similar meaning → similar vectors is the property all of semantic retrieval rests on; exact identifiers remain a weakness to patch with lexical search.

---

[← Previous: Lesson 34 — Text chunking strategies](../34-text-chunking-strategies/README.md) · [Module index](../../README.md) · [Next: Lesson 36 — The full RAG flow →](../36-the-full-rag-flow/README.md)
