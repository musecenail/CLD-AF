# Lesson 42: Contextual Retrieval

> **Source:** [Contextual retrieval — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/contextual-retrieval)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain what context a chunk loses when it is cut from its document.
- Generate a situating snippet for each chunk with CLD and prepend it before indexing.
- Handle documents too large to include whole in the contextualization prompt.
- Decide when contextual retrieval is worth its preprocessing cost.

Contextual retrieval is a technique for making your RAG pipeline more accurate, and it targets a basic flaw in how you index: when you split a document into chunks, each chunk loses its connection to the document it came from.

## The Problem with Standard Chunking

Each piece you index no longer knows where it came from or how it relates to the rest. A section beginning "It also affected the Q4 rollout…" was clear inside its report — earlier pages said what "it" is, which company, which year. Indexed alone, its references dangle.

Both indexes suffer: the embedding is computed from text missing its subject, and BM25 never sees key terms from neighboring sections. A question naming an incident can miss the chunk discussing it because the chunk never repeats its name. Real documents are written to be read in order; standard indexing throws that scaffolding away.

## How Contextual Retrieval Works

Contextual retrieval adds a preprocessing step before your chunks go into the retriever. The process looks like this:

- Take each individual chunk along with the original source document
- Send both to CLD with a prompt asking it to add context
- CLD writes a short snippet that situates the chunk within the larger document
- Combine that snippet with the original chunk to form a contextualized chunk
- Index the contextualized chunk in both your vector and BM25 indexes

Say your software engineering section mentions a 2023 incident. CLD might produce context along these lines: this section comes from a larger report about a cross-discipline group, and it mentions incident `INC-2023-Q4-011`, which the Cybersecurity Analysis section also discusses.

Now the embedding carries the incident, team, and document identity; BM25 can match the identifier, since the snippet injects the rare terms it rewards; and CLD reads the chunk with context restored. Keep snippets to a sentence or two — orientation, not summary — or the prefix dilutes the chunk's signal and bloats prompts.

## Handling Large Documents

Your document may exceed CLD's context window — and even when it fits, resending it per chunk is wasteful. Give CLD a reduced context instead:

- A few chunks from the start of the document, which often hold the summary, abstract, or table of contents — the part that names the whole
- The chunks immediately before the one you are contextualizing, which resolve its local references

For chunk 9 of nine, you might pass opening chunks 1–3 plus chunks 7 and 8 — enough for structure and immediate surroundings without overwhelming the prompt.

## Implementation Example

Here is a basic function for adding context to a chunk. Notice how narrow the prompt is — context only, nothing else:

```python
def add_context(text_chunk, source_text):
    prompt = f"""Write a brief snippet that situates the chunk below
within its source document, so the chunk can be found by search and
understood on its own.

Here is the source document:
<document>
{source_text}
</document>

Here is the chunk to situate:
<chunk>
{text_chunk}
</chunk>

Reply with the snippet only — no preamble or explanation."""

    messages = []
    add_user_message(messages, prompt)
    result = chat(messages)
    return text_from_message(result).strip() + "\n\n" + text_chunk
```

For large documents, you select the reduced context first, then add each contextualized chunk to your retriever:

```python
# Add context to each chunk, then add it to the retriever
num_start_chunks = 2
num_prev_chunks = 2

for i, chunk in enumerate(chunks):
    context_parts = []

    # Opening chunks from the start of the document
    context_parts.extend(chunks[:min(num_start_chunks, len(chunks))])

    # Chunks immediately before the current one
    start_idx = max(0, i - num_prev_chunks)
    context_parts.extend(chunks[start_idx:i])

    # Deduplicate in case the opening and previous chunks overlap
    context = "\n\n".join(dict.fromkeys(context_parts))

    contextualized_chunk = add_context(chunk, context)
    retriever.add_document({"content": contextualized_chunk})
```

Tune both counts to your documents; two and two is a reasonable start. Prompt caching (later in this module) pairs naturally here, since the document portion repeats. Index the contextualized text in both indexes, and keep the original stored too, so you can choose whether CLD sees the snippet and re-index later without re-chunking.

## When to Use Contextual Retrieval

This technique earns its keep most clearly when:

- Your documents have complex internal relationships between sections
- Chunks reference entities, events, or concepts defined elsewhere in the document
- Understanding the document structure matters for accurate retrieval — users ask things like "what did the legal section say about…?"
- You are working with technical documents, reports, legal or financial writing, or academic papers

You pay once per chunk at indexing instead of accepting worse retrieval on every query — attractive for stable documents and many queries, less so for a churning or enormous corpus. Self-contained chunks (FAQs, product descriptions) gain little; they already carry their context.

Evaluate: look for improved recall where answers live in chunks that never name their key terms. No movement suggests your chunks were self-contained already.

That completes the retrieval toolkit for this section: coherent chunks, semantic plus lexical indexes, rank fusion, model re-ranking, and now context restoration. Next, you turn from finding information to features of the model itself.

## Key takeaways

- Chunks lose document context — subjects, entities, and section identity — which weakens both embedding and lexical matching.
- Contextual retrieval prepends a short CLD-written situating snippet to each chunk before indexing.
- Index the contextualized chunk in both vector and BM25 indexes; keep the original text stored too.
- For large documents, situate with the opening chunks plus the immediately preceding chunks instead of the whole text.
- Cost is paid once per chunk at indexing time; benefit accrues on every query.
- Most valuable for context-dependent technical documents; unnecessary for self-contained chunks. Verify with evaluations.

---

**Previous:** [Lesson 41: Reranking Results](../41-reranking-results/README.md) · **Next:** [Lesson 43: Extended Thinking](../43-extended-thinking/README.md) · [Back to Module 12 index](../../README.md)
