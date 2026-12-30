# Lesson 41: Reranking Results

> **Source:** [Reranking results — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/reranking-results)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain why fused rankings can still order candidates wrongly.
- Build an LLM reranking step that returns document IDs in relevance order.
- Justify returning IDs instead of full chunk text.
- Weigh reranking's accuracy gain against latency and cost.

Your hybrid retrieval works well now, but it still has rough edges. Search for "what did the eng team do with INC-2023-Q4-011?" and you would expect the Software Engineering section to come first — it is the one that talks about the engineering team and the incident together. Instead, the Cybersecurity section still ranks ahead of it.

Neither index reads: neither weighs "engineering team" against each candidate's content and intent.

Re-ranking is the post-processing step that fixes this, and it can lift your retrieval accuracy considerably.

## How Re-ranking Works

You add one extra step after your hybrid search. Rather than returning the merged vector and BM25 results as they stand, you pass them through an LLM and let it reorder them intelligently.

The flow is straightforward:

- Run your existing hybrid search (vector + BM25)
- Merge the results as before
- Send the merged results to CLD with a re-ranking prompt
- Get back a reordered list of the most relevant documents

Your indexes handle recall — getting right chunks into the candidate set cheaply. CLD handles judgment — which candidate best answers this question.

## The Re-ranking Prompt

The prompt structure is simple but effective. You give CLD the user's question and all the candidate documents, then ask for the most relevant ones in decreasing order of relevance:

```text
You will receive a set of documents, each labeled with an id.

Pick the {k} documents that best help answer the user's question.

The user's question is:
<question>
{query_text}
</question>

The documents you can choose from are:
<documents>
{joined_docs}
</documents>

Reply with JSON in this shape:
{"document_ids": ["id1", "id2", ...]}
List {k} ids, ordered from most to least relevant.
```

Question, ID-tagged candidates, and a JSON-only reply make the result trivial to parse; structured output can enforce the shape.

## Efficiency Considerations

Ask for IDs, not full text: copying chunks you already have wastes time and invites truncation and silent edits. Assign each chunk a unique ID at indexing — short random strings like `ab84`, or sequential numbers (descriptive IDs can leak ordering hints) — and have CLD return just those IDs in order.

IDs are exact and checkable: map them back to stored chunks, dropping duplicates and unknowns. The model selects; your code retrieves.

## Implementation

Your re-ranker is a function of `(docs, query_text, k)` that returns the documents in their new order. It runs automatically once your initial hybrid search completes:

```python
def reranker_fn(docs, query_text, k):
    joined_docs = "\n".join(
        "<document>\n"
        f"<document_id>{doc['id']}</document_id>\n"
        f"<document_content>{doc['content']}</document_content>\n"
        "</document>"
        for doc in docs
    )

    # Build the prompt from the question and the joined documents
    prompt = build_rerank_prompt(joined_docs, query_text, k)

    # Send it to CLD, asking for a JSON reply
    reply = chat([{"role": "user", "content": prompt}])

    # Parse, validate, and map the IDs back to documents
    chosen_ids = parse_document_ids(reply)
    by_id = {doc["id"]: doc for doc in docs}
    ordered = [by_id[i] for i in chosen_ids if i in by_id]

    # Fall back to the fused order for anything CLD omitted
    ordered += [doc for doc in docs if doc not in ordered]
    return ordered[:k]
```

Then you plug it into your retriever by passing the function as a parameter:

```python
retriever = Retriever(bm25_index, vector_index, reranker_fn=reranker_fn)
```

Never trust returned IDs blindly, and decide your fallback: if parsing fails or too few IDs come back, serve the fused ranking. Re-ranking should degrade gracefully, not break retrieval.

Candidate count is your tuning knob: 10–20 gives real choice; 100 makes the prompt huge and judgment noisier. Fetch generously, fuse, re-rank a shortlist.

## Results

Run the engineering-team query again and the improvement is clear. The Software Engineering section now comes first, ahead of Cybersecurity, because CLD picked up that you were asking specifically about the engineering team's involvement in the incident.

Intent, actor, and aspect are judgments similarity scores structurally cannot make.

## Trade-offs

Re-ranking is not free, and you should weigh what it costs you:

- **Increased latency** — you now wait on an additional LLM call between search and answer
- **Improved accuracy** — CLD understands context and intent better than similarity scores alone
- **Cost considerations** — every search now pays for a prompt containing all your candidate chunks

You also add a failure surface — malformed output, omitted IDs, capricious reordering — which your validation and fallback keep small.

Where precise retrieval is critical (support answers, legal or medical grounding), the gain usually justifies the cost; for casual search, fused ranking may be plenty. Measure with your evaluation set. Dedicated reranker models are an alternative to prompting a general model; the architecture stays the same.

## Key takeaways

- Indexes optimize recall; reranking uses the model to judge relevance among candidates.
- Prompt CLD with the question and ID-tagged candidates; ask for the top `k` IDs as JSON, most relevant first.
- Returning IDs instead of text is faster, cheaper, and verifiable — model selects, code retrieves.
- Validate returned IDs and fall back to the fused ranking on any failure.
- Rerank a shortlist (roughly 10–20 candidates), not the whole corpus or a single result.
- The price is latency, per-query cost, and a new failure surface; justify it with evaluations.

---

**Previous:** [Lesson 40: A Multi-Index RAG Pipeline](../40-a-multi-index-rag-pipeline/README.md) · **Next:** [Lesson 42: Contextual Retrieval](../42-contextual-retrieval/README.md) · [Back to Module 12 index](../../README.md)
