# Lesson 41: Contextual retrieval

**Source:** [Contextual retrieval — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/contextual-retrieval)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Explain the context-loss problem chunking creates.
- Generate a situating context snippet for each chunk with CLD and prepend it before indexing.
- Handle documents too large to include whole in the contextualization prompt.
- Judge when contextual retrieval earns its preprocessing cost.

## The problem: orphaned chunks

Chunking severs each piece of text from the document that gave it meaning. A chunk may say "the limit was raised to 500" without saying which limit, in which policy, effective when. Another may discuss "the incident" without naming it, because the name appeared two sections earlier. Indexed naked, such chunks are hard to retrieve — the embedding has no signal about what they belong to, and BM25 finds none of the terms a user would search — and hard to use even when retrieved, because CLD receives a fragment missing its frame.

Contextual retrieval fixes this at ingestion time: before a chunk is indexed, ask CLD to write a short snippet situating the chunk within its source document, then index the snippet together with the chunk. The chunk becomes self-describing. Search now matches on both the chunk's own content and its place in the larger whole.

## How it works

For each chunk, prompt CLD with the source document and the chunk, asking for a brief context statement and nothing else. In your own phrasing, the prompt needs four ingredients: the task (situate this chunk for search retrieval), the document in delimited tags, the chunk in delimited tags, and an output constraint (only the snippet, no preamble — you are going to concatenate it programmatically, so chatter becomes pollution).

CLD might produce something like: a note that this passage comes from a cross-disciplinary annual report, that it mentions incident INC-2023-Q4-011, and that the same incident is covered in the Cybersecurity Analysis section. Prepend that to the chunk and store the combined text — the *contextualized chunk* — in both the vector and BM25 indexes. Now a query naming the incident matches this chunk lexically even if the chunk itself only said "the incident," and its embedding reflects its topic and relationships, not just its local wording.

A fuller example of generated context shows the kind of signal being added: which section of the report this is, what project it concerns, which sections precede and follow it, and how the document is organized overall. None of that was in the chunk; all of it helps retrieval place the chunk correctly.

## Large documents: reduced context

The straightforward version sends the entire source document with every chunk — fine for a report, impossible for a book-length document, and wasteful even when possible. The reduced-context variant gives CLD a curated subset instead:

- **The opening chunks** of the document, which typically carry the title, abstract, executive summary, and table of contents — the document's own description of itself.
- **The chunks immediately preceding** the target chunk, which carry local context: what was just established, defined, or referred to.

That combination — global frame plus local neighborhood — is usually enough for CLD to situate the chunk accurately, at a fraction of the prompt size. It also has a cost implication worth planning around: contextualization is one model call per chunk at ingestion. For a large corpus that is real money and time, which is why this is a preprocessing investment you make deliberately, ideally with a fast inexpensive model, and why prompt caching (Lesson 46) pairs naturally with it — the shared document context is exactly the kind of repeated prefix caching makes cheap.

## Implementation

My implementation of the same design on Bedrock:

```python
import boto3, json

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

def situate(chunk, context_text):
    """Ask CLD for a short snippet placing `chunk` in its document."""
    prompt = (
        "Write a brief snippet that situates the chunk below within its "
        "source document, to improve search retrieval of the chunk. "
        "Name the document or section it belongs to and any entities, "
        "identifiers, or neighboring topics needed to understand it. "
        "Reply with the snippet only.\n\n"
        f"<document>\n{context_text}\n</document>\n\n"
        f"<chunk>\n{chunk}\n</chunk>"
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
    return f"{snippet}\n\n{chunk}"

def contextualize_all(chunks, num_start=2, num_prev=2):
    contextualized = []
    for i, chunk in enumerate(chunks):
        context_parts = chunks[:num_start] + chunks[max(0, i - num_prev):i]
        context_text = "\n\n".join(context_parts)
        contextualized.append(situate(chunk, context_text))
    return contextualized

# Then index the contextualized text in both retrievers:
for text in contextualize_all(chunks):
    retriever.add_document({"content": text})
```

Practical refinements: keep the original chunk text in the payload as well, so citations and display can show the source passage rather than the augmented version; cap snippet length via `max_tokens` and instruction, since a rambling context dilutes the chunk it was meant to clarify; and parallelize the per-chunk calls during ingestion, with retries, because a corpus-scale run will hit throttling.

## Expected results and when it pays

On a simple document you may see little change — chunks that were already self-contained gain nothing. The gains appear as documents grow complex: cross-references between sections, shared entities and identifiers, terminology defined once and used throughout. Contextual retrieval is Anthropic's published technique for exactly this, and their reported results show substantial reductions in retrieval failure when combined with hybrid search and reranking — the three techniques in this section stack: contextual chunks improve what is indexed, hybrid search improves how it is found, reranking improves the final order.

The cost side is ingestion-time model calls, so the decision is economic as much as technical. For a static, high-value corpus queried often, contextualizing once is cheap insurance. For a fast-churning corpus where documents are replaced hourly, the repeated preprocessing cost needs justification from measured retrieval failures. As always in this section: build the baseline, observe where retrieval actually fails, and add the technique that addresses those failures.

## Key takeaways

- Chunking orphans text from its document context; contextual retrieval restores that context before indexing.
- CLD writes a short situating snippet per chunk; snippet + chunk is what gets embedded and keyword-indexed.
- For large documents, supply opening chunks plus preceding chunks instead of the whole text.
- It is an ingestion-time investment: one model call per chunk, best with a fast model and prompt caching.
- Gains grow with document complexity and cross-referencing; it stacks with hybrid search and reranking.

---

[← Previous: Lesson 40 — Reranking results](../40-reranking-results/README.md) · [Module index](../../README.md) · [Next: Lesson 42 — Extended thinking →](../42-extended-thinking/README.md)
