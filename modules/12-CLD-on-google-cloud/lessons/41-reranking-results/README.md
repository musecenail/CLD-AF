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

## The ranking is better, but still not reading

Hybrid retrieval fixed the incident-ID query — mostly. Ask a slightly different question, "what did the engineering team do about `INC-2023-Q4-011`?", and the cybersecurity section still ranks above software engineering, even though the question is explicitly about the engineering team's involvement. Both indexes did their jobs: the identifier matched, the topic matched. What neither index does is *read* — neither weighs the phrase "engineering team" against each candidate's actual content and intent.

That is the gap **reranking** fills. After hybrid search produces a candidate list, you hand the candidates and the question to CLD and ask it to order them by genuine relevance. The indexes are good at recall — getting the right chunks into the candidate set cheaply. The model is good at judgment — deciding which of those candidates best answers this question. Reranking assigns each job to the component that is good at it.

## The reranking prompt

The prompt has three parts: the question, the candidate documents each tagged with an ID, and an instruction to return the `k` most relevant IDs in decreasing order, as JSON:

```text
Here is a user's question:
<question>{query}</question>

Below are candidate documents, each with an id:
<documents>{joined_docs}</documents>

Choose the {k} documents most relevant to answering the question.
Reply with JSON only: {"document_ids": ["id1", "id2", ...]}
listed from most to least relevant.
```

Each candidate is rendered with its ID and content in tagged blocks, so the model can reference documents unambiguously:

```python
def render_candidates(docs):
    blocks = []
    for doc in docs:
        blocks.append(
            "<document>\n"
            f"<document_id>{doc['id']}</document_id>\n"
            f"<document_content>{doc['content']}</document_content>\n"
            "</document>"
        )
    return "\n".join(blocks)
```

## Why IDs, not text

Asking CLD to return the winning chunks' full text would waste time and tokens making it copy material you already have — and copying invites truncation and silent edits. IDs are short, exact, and checkable: you map each returned ID back to your stored chunk, and you can validate the response (every ID must be one you sent; duplicates and unknowns get dropped). This pattern — model selects, code retrieves — recurs throughout applied LLM work. It also makes the output trivially parseable, especially combined with a JSON-only instruction or structured output.

Give chunks stable, unique IDs at indexing time. Short random strings work; sequential numbers work too, though descriptive IDs can leak ordering hints. Whatever you choose, the ID is an internal handle, not something the user sees.

## Wiring it into the retriever

The reranker is a function of `(docs, query_text, k)` returning reordered docs, passed into the Retriever as an optional stage:

```python
def rerank(docs, query_text, k):
    prompt = build_rerank_prompt(docs, query_text, k)
    reply = chat([{"role": "user", "content": prompt}])
    chosen_ids = parse_document_ids(reply)          # validate against docs
    by_id = {doc["id"]: doc for doc in docs}
    ordered = [by_id[i] for i in chosen_ids if i in by_id]
    # fall back to fused order for anything the model omitted
    ordered += [d for d in docs if d not in ordered]
    return ordered[:k]

retriever = Retriever(vector_index, bm25_index, reranker_fn=rerank)
```

Two robustness points in that sketch are worth keeping in real code. First, never trust the returned IDs blindly — filter to IDs you actually sent. Second, decide the fallback: if parsing fails or the model returns too few IDs, serving the fused ranking is far better than serving nothing. Reranking is an enhancement stage; its failure should degrade quality gracefully, not break retrieval.

Candidate count is the main tuning knob. Reranking 10–20 candidates gives the model real choice; reranking 100 makes the prompt huge and the judgment noisier. Fetch generously from the indexes, fuse, then rerank a shortlist.

## Results and trade-offs

On the engineering-team question, reranking promotes the software-engineering section to first place, ahead of cybersecurity — the model recognized whose involvement the question asks about. That is a class of relevance judgment (intent, actor, aspect) that similarity scores structurally cannot make.

The costs are equally concrete:

- **Latency:** an extra model call sits between search and answer.
- **Money:** every query now pays for a reranking prompt containing all candidate chunks.
- **A new failure surface:** malformed output, omitted IDs, or a model that reorders capriciously — mitigated by validation and fallback, as above.

Whether that trade is worth it depends on the application. For high-stakes retrieval — support answers, legal or medical grounding, anything where the wrong top chunk produces a wrong answer — it usually is. For casual search over forgiving content, fused ranking alone may be plenty. Measure with your evaluation set rather than deciding by vibes: reranking should visibly move answer quality, not just feel smarter.

Note also that dedicated reranker models exist as an alternative to prompting a general model; the architecture — retrieve broadly, rerank a shortlist — stays the same either way.

## Key takeaways

- Indexes optimize recall; reranking uses the model to judge relevance among candidates.
- Prompt CLD with the question and ID-tagged candidates; ask for the top `k` IDs as JSON, most relevant first.
- Returning IDs instead of text is faster, cheaper, and verifiable — model selects, code retrieves.
- Validate returned IDs and fall back to the fused ranking on any failure.
- Rerank a shortlist (roughly 10–20 candidates), not the whole corpus or a single result.
- The price is latency, per-query cost, and a new failure surface; justify it with evaluations.

---

**Previous:** [Lesson 40: A Multi-Index RAG Pipeline](../40-a-multi-index-rag-pipeline/README.md) · **Next:** [Lesson 42: Contextual Retrieval](../42-contextual-retrieval/README.md) · [Back to Module 12 index](../../README.md)
