# Lesson 33: Introducing RAG

**Source:** [Introducing Retrieval Augmented Generation — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/introducing-retrieval-augmented-generation)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain the problem RAG solves when documents are too large to prompt with directly.
- Compare stuffing a whole document into one prompt against retrieving selected chunks.
- Name the benefits RAG buys and the new complexity it introduces.
- Decide when RAG is worth building and when a plain long prompt is the better tool.

## The core idea

Retrieval Augmented Generation (RAG) is a way of answering questions about material that is too big — or too numerous — to hand to CLD wholesale. Instead of sending an entire document on every request, you prepare the document in advance by cutting it into smaller pieces called chunks. When a question arrives, you search those pieces, pick the handful that actually bear on the question, and place only those into the prompt. CLD then answers from focused evidence rather than from a mountain of mostly irrelevant text.

Picture an 800-page annual financial report with sections on strategy, risk factors, financial statements, market data, and an auditor's opinion. A user asks what risks the company faces. The answer lives in one section, but CLD cannot use it until that section reaches the prompt. RAG is the machinery that finds that section and delivers it.

## Option one: put everything in the prompt

The simplest design extracts the document's full text and wraps it in the prompt, something like an instruction to answer from the enclosed report followed by the report itself. For short documents this is perfectly reasonable, and it has one real virtue: CLD sees everything, so nothing relevant can be missed by a search step.

At scale it breaks down in four ways:

- **Hard limits.** Every model has a maximum input size. A sufficiently long document, or a collection of documents, simply does not fit.
- **Diluted attention.** Even when the text fits, asking the model to sift through hundreds of pages to find the few relevant paragraphs makes answers less reliable.
- **Cost.** You pay to process the entire document on every single question, including the 99% that had nothing to do with what was asked.
- **Latency.** Bigger prompts take longer to process, so users wait longer for each answer.

## Option two: chunk, retrieve, then prompt

RAG moves the work upfront. The flow has a preparation phase and a question phase:

1. **Split** each document into chunks — by section, by size, or by some other strategy.
2. **Store** those chunks somewhere searchable (later lessons cover embeddings and keyword indexes).
3. When a question arrives, **search** the chunks and rank them by relevance to the question.
4. **Assemble** a prompt containing the question plus only the top-ranked chunks, and send that to CLD.

For the risk question, retrieval should surface the risk-factors chunk, and CLD answers from a few pages of on-topic material instead of 800 pages of everything. The prompt stays small no matter how large the underlying collection grows, because prompt size is governed by how many chunks you choose to include, not by the size of your corpus.

A minimal version of the final assembly step on Bedrock looks like this — retrieval itself is covered in the following lessons, so here `retrieve` is a placeholder for whatever search you build:

```python
import boto3, json

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

def answer(question, retrieve, k=4):
    chunks = retrieve(question, k=k)  # list of strings, best first
    evidence = "\n\n".join(
        f"<chunk index='{i}'>\n{c}\n</chunk>" for i, c in enumerate(chunks)
    )
    prompt = (
        "Answer the question using only the evidence below. "
        "If the evidence does not contain the answer, say so.\n\n"
        f"<evidence>\n{evidence}\n</evidence>\n\n"
        f"Question: {question}"
    )
    resp = bedrock.invoke_model(
        modelId="anthropic.CLD-haiku-4-5-20251001-v1:0",
        body=json.dumps({
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 1024,
            "messages": [{"role": "user", "content": prompt}],
        }),
    )
    return json.loads(resp["body"].read())["content"][0]["text"]
```

Two details in that sketch matter more than they look. First, the instruction to answer only from the evidence (and to admit when it is missing) is what keeps a retrieval system honest — without it, CLD may fill gaps from its training knowledge and you lose the grounding you built RAG for. Second, wrapping each chunk in its own tag keeps sources distinguishable, which later makes citations and debugging much easier.

## What RAG buys you

- **Focus.** CLD reasons over material that is mostly relevant, which generally produces sharper answers than reasoning over an entire corpus.
- **Scale.** The same design works for one huge document, a thousand documents, or a continuously growing collection, because retrieval — not prompt size — absorbs the growth.
- **Speed and cost.** Small prompts process faster and bill fewer input tokens per question.
- **Freshness.** Updating knowledge means re-indexing changed documents, not retraining anything. New documents become answerable as soon as they are chunked and indexed.

## What RAG costs you

RAG is a system, not a prompt trick, and it introduces failure modes the simple approach does not have:

- **A preprocessing pipeline.** Documents must be extracted, cleaned, and chunked before they can be searched, and that pipeline must run again when documents change.
- **A search mechanism.** Something has to decide which chunks are relevant. That decision — embeddings, keyword matching, or both — becomes a component you own and tune.
- **Missing context.** Retrieval can return chunks that are relevant but incomplete: a paragraph that references a table on the previous page, or a definition established three sections earlier. If the needed context is not retrieved, CLD cannot use it, and a well-behaved system will say the evidence is insufficient rather than guess.
- **Chunking choices.** Equal-size slices, section-based splits, and meaning-based splits all behave differently, and the right choice depends on your documents and questions. There is no universal winner; there is only what you have measured on your own material.

The deepest of these is the third. In the stuff-everything approach, the model's job is the only job. In RAG, answer quality is capped by retrieval quality: a perfect model given the wrong chunks produces a wrong or empty answer. Most RAG engineering effort therefore goes into chunking and search, not into the prompt.

## When to use RAG — and when not to

Reach for RAG when documents are large or numerous, when users ask specific questions that only touch part of the material, when many queries will be served against the same collection (so preprocessing amortizes), or when cost and latency per query matter.

Skip it when the material comfortably fits in a prompt and questions are few. A single 30-page policy document asked about twice a day does not need an indexing pipeline; putting the document in the prompt — ideally with prompt caching, covered later in this section — is simpler and sees everything. The honest test is whether the overhead of chunking, indexing, and retrieval earns its keep for your application, or whether you are building infrastructure to avoid a prompt that would have worked.

## Key takeaways

- RAG = chunk documents in advance, retrieve the chunks relevant to each question, and prompt CLD with only those.
- Stuffing everything into the prompt fails on limits, attention, cost, and latency as documents grow.
- Retrieval quality caps answer quality; most of the engineering is in chunking and search.
- Instruct CLD to answer from the retrieved evidence only, and to say when it is insufficient.
- Use RAG for large collections and repeated specific questions; use a plain long prompt when the material is small and queries are rare.

---

[← Previous: Lesson 32 — The text editor tool](../32-the-text-editor-tool/README.md) · [Module index](../../README.md) · [Next: Lesson 34 — Text chunking strategies →](../34-text-chunking-strategies/README.md)
