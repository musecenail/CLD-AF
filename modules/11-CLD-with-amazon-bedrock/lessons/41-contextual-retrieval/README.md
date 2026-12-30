# Lesson 41: Contextual retrieval

**Source:** [Contextual retrieval — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/contextual-retrieval)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Explain the context-loss problem chunking creates.
- Generate a situating context snippet for each chunk with CLD and prepend it before indexing.
- Handle documents too large to include whole in the contextualization prompt.
- Judge when contextual retrieval earns its preprocessing cost.

Contextual retrieval improves your RAG pipeline's accuracy by fixing a basic problem you create when you chunk: each chunk loses its connection to the document around it. A chunk might tell you "the limit was raised to 500" without saying which limit, in which policy, or from when. Another might discuss "the incident" without naming it, because the name appeared two sections earlier. Indexed on its own, that chunk is hard for you to retrieve — its embedding carries no signal about what it belongs to, and BM25 finds none of the terms your user would search — and hard to use even when you do retrieve it, because CLD receives a fragment with its frame missing.

Your basic idea is simple. After you chunk your source document, you ask CLD to add context to each chunk before you store it in your retriever. That pre-processing step situates each chunk within the larger document, so the chunk becomes self-describing and search can match on both its own content and its place in the whole.

## How It Works

For each chunk, you send CLD both the chunk and the original source document, with a prompt along these lines:

```
Write a brief snippet that situates the chunk below within its
source document, to improve search retrieval of the chunk.

Here is the source document:
<document>
{source_text}
</document>

Here is the chunk to situate:
<chunk>
{text_chunk}
</chunk>

Reply with the snippet only, and nothing else.
```

Whatever phrasing you use, include four ingredients: the task (situate this chunk for search retrieval), your document in delimited tags, your chunk in delimited tags, and an output constraint. That last one matters because you will concatenate the reply programmatically, so any preamble becomes pollution in your index.

CLD might give you context noting that the passage comes from a report about a cross-discipline group, that it mentions incident INC-2023-Q4-011, and that the same incident is covered in the Cybersecurity Analysis section. You then combine that generated context with your original chunk text to create a contextualized chunk, and you store that combined text in both your vector and BM25 indexes. Now a query naming the incident matches this chunk lexically even if the chunk itself only said "the incident," and its embedding reflects its topic and relationships, not just its local wording.

## Handling Large Documents

Sending your entire source document with every chunk works for a report, but not for a book-length document — and it is wasteful even when it fits. When your document is too large for a single prompt, give CLD a reduced set of context instead. For the chunk you are contextualizing, include:

- A few chunks from the start of your document, which often carry the title, abstract, executive summary, or table of contents — your document's own description of itself
- The chunks immediately preceding your target chunk, which carry local context: what was just established, defined, or referred to

That global frame plus local neighborhood is usually enough for CLD to situate your chunk accurately, at a fraction of the prompt size. Plan around the cost, too: you are making one model call per chunk at ingestion, which is real money and time on a large corpus. Use a fast, inexpensive model, and note that prompt caching (Lesson 46) pairs naturally here, because your shared document context is exactly the repeated prefix caching makes cheap.

## Implementation Example

Here is the same design implemented with boto3 on Bedrock. First, your function that asks CLD for the situating snippet and returns it prepended to the chunk:

```python
import boto3, json

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

def add_context(text_chunk, context_text):
    """Ask CLD for a short snippet placing `text_chunk` in its document."""
    prompt = (
        "Write a brief snippet that situates the chunk below within its "
        "source document, to improve search retrieval of the chunk. "
        "Name the document or section it belongs to and any entities, "
        "identifiers, or neighboring topics needed to understand it. "
        "Reply with the snippet only.\n\n"
        f"<document>\n{context_text}\n</document>\n\n"
        f"<chunk>\n{text_chunk}\n</chunk>"
    )
    resp = bedrock.invoke_model(
        modelId="anthropic.CLD-haiku-4-5-20251001-v1:0",
        body=json.dumps({
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 200,
            "messages": [{"role": "user", "content": prompt}],
        }),
    )
    snippet = json.loads(resp["body"].read())["content"][0]["text"].strip()
    return f"{snippet}\n\n{text_chunk}"
```

Then you loop through your chunks, building each one's reduced context from your opening chunks and its preceding chunks, and add the contextualized result to your retriever:

```python
num_start_chunks, num_prev_chunks = 2, 2

for i, chunk in enumerate(chunks):
    context_parts = chunks[:min(num_start_chunks, len(chunks))]
    context_parts += chunks[max(0, i - num_prev_chunks):i]
    context = "\n\n".join(context_parts)
    contextualized_chunk = add_context(chunk, context)
    retriever.add_document({"content": contextualized_chunk})
```

A few refinements are worth adding as you productionize this. Keep your original chunk text in the payload as well, so citations and display can show the source passage rather than the augmented version. Cap your snippet length through `max_tokens` and your instruction, since a rambling context dilutes the chunk it was meant to clarify. And parallelize your per-chunk calls during ingestion, with retries, because a corpus-scale run will hit throttling.

## Expected Results

Your generated context tells your retrieval system about document structure and relationships, not just content. CLD might describe a chunk as Section 2 of an annual interdisciplinary research review, covering software engineering work on stability issues in a named project, following the Methodology section and preceding Financial Analysis, in a report spanning ten research domains. None of that was in your chunk; all of it helps retrieval place the chunk correctly.

Do not expect dramatic gains on simple documents — chunks that were already self-contained gain nothing. Contextual retrieval earns its keep as your documents grow complex, with cross-references between sections, shared entities and identifiers, and terminology defined once and used throughout. It is Anthropic's published technique for exactly this problem, and their reported results show substantial reductions in retrieval failure when you combine it with hybrid search and reranking. Your three techniques stack: contextual chunks improve what you index, hybrid search improves how you find it, and reranking improves the final order.

Because your cost sits at ingestion time, your decision is economic as much as technical. For a static, high-value corpus you query often, contextualizing once is cheap insurance. For a fast-churning corpus replaced hourly, you need measured retrieval failures to justify the repeated preprocessing. As always in this section, build your baseline, observe where retrieval actually fails, and add the technique that addresses those failures.

## Key takeaways

- Chunking orphans text from its document context; contextual retrieval restores that context before indexing.
- CLD writes a short situating snippet per chunk; snippet + chunk is what gets embedded and keyword-indexed.
- For large documents, supply opening chunks plus preceding chunks instead of the whole text.
- It is an ingestion-time investment: one model call per chunk, best with a fast model and prompt caching.
- Gains grow with document complexity and cross-referencing; it stacks with hybrid search and reranking.

---

[← Previous: Lesson 40 — Reranking results](../40-reranking-results/README.md) · [Module index](../../README.md) · [Next: Lesson 42 — Extended thinking →](../42-extended-thinking/README.md)
