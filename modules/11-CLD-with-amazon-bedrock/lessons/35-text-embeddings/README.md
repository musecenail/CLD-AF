# Lesson 35: Text embeddings

**Source:** [Text embeddings — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/text-embeddings)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Explain what a text embedding is and what its numbers represent.
- Explain why keyword matching is not enough to find relevant chunks.
- Generate embeddings on Bedrock with Amazon Titan Embed Text.
- Explain how similar embeddings make semantic search possible.

You've broken your document into chunks. Now you face the next step in your RAG pipeline: given a user's question, which of your thousands of chunks are the relevant ones? Let's treat that as what it is — a search problem — and see why the obvious solution lets you down.

## Finding Relevant Chunks

Your first instinct might be keyword matching, but deciding whether a chunk is "related" to a question takes more than shared words. You need some grasp of what both texts actually mean.

Remember the report with medical and software sections. Ask "How many bugs did engineers fix this year?" and the word "bug" appears in the medical chunk, not the software chunk that answers you. Keyword search ranks the wrong chunk first precisely because it matches words instead of meaning. You'll hit the reverse failure just as often: a user asks about "getting my money back" while your policy says "refunds are issued within 30 days" — no shared keywords, a perfect match in meaning, and completely invisible to keyword search.

So you need a way to compare meaning itself, so texts about the same topic land near each other whatever words they use. The most common solution is semantic search, built on text embeddings.

## What Are Text Embeddings?

A text embedding is a numerical representation of what a piece of text means — your way of turning words and sentences into something you can compute with. Here's the shape of it:

- You feed text into an embedding model.
- You get back a long list of numbers, typically 1024 of them.
- Each number scores your text on some quality.
- The values fall between -1 and +1.

Feed in a sentence, a paragraph, or a whole chunk, and you get a vector: a numerical fingerprint of the meaning. Try "I'm very happy today," "That movie wasn't great," and "abcd," and each produces a different pattern of scores reflecting its content — with the nonsense string landing somewhere close to noise.

## Understanding the Numbers

It's helpful to picture each position in the vector as scoring one aspect of your text. One might behave like "how happy is this," another like "how much does this talk about oceans," others like formality, driving, or fruit.

Here's the crucial caveat, though: nobody assigned those meanings, and you don't actually know what any given position represents. The model learned its dimensions during training, and they aren't human-interpretable. You can't open a vector, find the "oceans" coordinate, and reason about it. What you *can* rely on is the geometry training produced: similar meanings get similar vectors, different topics get dissimilar ones. Treat embeddings as coordinates, not explanations.

## Generating Embeddings with Code

Let's generate some. On Amazon Bedrock you'll use Amazon Titan Embed Text — version 2 here, though version 1 works fine for learning if v2 isn't available in your region or account. You may first need to request access to the model in the Bedrock console; access is granted per model, per region.

The call itself is an ordinary `invoke_model` with a small JSON body:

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

Run that on a chunk and you get your 1024 numbers back. Three parameters deserve your attention:

- **`inputText`** — the text you embed: one chunk while indexing, the user's question at query time. Send both through the *same* model, or the vectors live in different spaces and your comparisons mean nothing.
- **`dimensions`** — how many numbers your vector has. 1024 is the full-size default; smaller vectors cost less to store and compare faster, at some loss of discrimination. Tune it with measurements, not taste.
- **`normalize`** — scales your vector to unit length. With normalized vectors, comparing two embeddings reduces to a dot product — cosine similarity, your standard closeness score: 1 means pointing the same direction (very similar meaning), 0 means unrelated, negative means opposite.

Two practical notes before you index a real corpus. Embedding calls are billed per input token and cheap next to generation, but you still make one call per chunk, so batch and parallelize ingestion instead of embedding sequentially in a request path. And record which model and dimension produced your stored vectors: switch embedding models later and you'll re-embed everything, because old and new vectors aren't comparable.

## Why Embeddings Matter for RAG

Here's the property everything rests on: **similar texts produce similar vectors**. Embed the question, embed every chunk, and the chunks closest to the question's vector are the ones about the same thing — even with no words in common. "Bugs fixed by engineers" lands near the software section; "money back" lands near the refunds policy.

That's what turns your retrieval from string matching into meaning matching, and why semantic search beats keyword search on the fuzzy, paraphrased questions real users ask you. Don't treat it as magic, though. Embeddings capture topical similarity, and being *about* refunds isn't the same as containing the answer — a general refunds chunk may outrank the one with your specific 30-day figure. Exact identifiers are another weak spot: product codes, error numbers, and names get blurred by a meaning-based representation, right where literal detail matters. Later lessons add keyword search (BM25) and reranking to cover those gaps. Embeddings are your foundation, not the whole building.

## Key takeaways

- An embedding is a vector (typically 1024 numbers in [-1, 1]) representing a text's meaning; individual dimensions are learned and not interpretable.
- Keyword matching fails on synonyms and on misleading shared words; semantic search compares meaning instead.
- On Bedrock, generate embeddings with Titan Embed Text via `invoke_model`; request model access first, and use the same model for chunks and questions.
- Normalized vectors make cosine similarity a simple dot product.
- Similar meaning → similar vectors is the property all of semantic retrieval rests on; exact identifiers remain a weakness to patch with lexical search.

---

[← Previous: Lesson 34 — Text chunking strategies](../34-text-chunking-strategies/README.md) · [Module index](../../README.md) · [Next: Lesson 36 — The full RAG flow →](../36-the-full-rag-flow/README.md)
