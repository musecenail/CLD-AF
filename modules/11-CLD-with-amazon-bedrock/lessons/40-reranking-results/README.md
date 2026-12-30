# Lesson 40: Reranking results

**Source:** [Reranking results — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/reranking-results)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Explain why hybrid retrieval still misorders results for nuanced queries.
- Implement LLM-based reranking: CLD reorders candidate chunks by relevance.
- Use document IDs so CLD returns an ordering, not copied text.
- Weigh reranking's accuracy gain against its latency and cost.

## The remaining rough edge

Hybrid search with RRF gets the right chunks into the candidate set, but ordering within that set is still crude. RRF knows ranks, not intent. Ask "What did the eng team do with INC-2023-Q4-011?" and the cybersecurity section may still come first — it mentions the incident prominently — even though the question is about the *engineering team's* actions and the software engineering section is the one that answers it. Abbreviations ("eng team"), implied focus, and subtle distinctions between mentioning a thing and being about the thing are exactly what rank arithmetic cannot see.

The fix is a second, smarter ordering pass over a small candidate set: **reranking**. Retrieval's job becomes recall — get the right chunks into a pool of, say, 10–30 — and the reranker's job becomes precision — order that pool by actual relevance to the question.

## LLM-based reranking

The lesson's reranker is CLD itself. The flow:

1. Run hybrid search (vector + BM25, merged with RRF) as before, retrieving a pool larger than the final k.
2. Pass the pool and the user's question to a reranker function.
3. The reranker prompts CLD with the question and the candidate documents, asking for the most relevant ones in decreasing order of relevance.
4. CLD returns the ordering; the top k go into the answer prompt.

Why does this work better than the scores that produced the pool? Because CLD reads the question and each chunk *together*, with full comprehension of both. Embeddings compare a question vector to chunk vectors computed in isolation; BM25 counts terms. CLD can tell that "eng team" means the engineering department, that a section describing the team's response outranks a section that merely logs the incident, and that a chunk answering a different question about the same incident is less relevant. Cross-reading query and document is fundamentally more information than either first-stage method uses — which is also why it is too slow and expensive to apply to the whole corpus, and exactly right for a shortlist.

## The reranking prompt

Structure the prompt so the task is unambiguous: a role statement, the question in its own tags, the candidate documents each in their own tags, and a precise output instruction — return the N most relevant document IDs, in order, as JSON:

```
You rank documents by relevance to a user's question.

<user_question>
What did the eng team do with INC-2023-Q4-011?
</user_question>

<documents>
<document><document_id>a91f</document_id>
<document_content>...section text...</document_content></document>
<document><document_id>7c2e</document_id>
<document_content>...section text...</document_content></document>
...
</documents>

Return the 3 most relevant document IDs in decreasing order of
relevance, as JSON: {"document_ids": ["...", "...", "..."]}
```

## Return IDs, not documents

The efficiency trick is assigning each chunk a short unique ID before prompting and asking CLD to return only the ordered IDs — a response like `["7c2e", "a91f", "51n3"]`. The alternative, having CLD echo back the full text of the winning chunks, wastes output tokens, adds seconds of generation, and risks the model subtly altering the text it copies. IDs are fast, cheap, and exact: you map them back to your stored payloads, so the text that reaches the answer prompt is byte-identical to what you indexed. Stable chunk IDs are worth having anyway for citations and debugging; reranking is one more reason to mint them at ingestion.

## Implementation

Wire the reranker into the Retriever so callers get reranked results transparently. My version of the same design, calling CLD on Bedrock:

```python
import boto3, json

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

def rerank(candidates, query_text, k=3):
    """candidates: list of payloads with 'id' and 'content'. Returns top-k payloads."""
    docs_xml = "\n".join(
        f"<document><document_id>{d['id']}</document_id>"
        f"<document_content>{d['content']}</document_content></document>"
        for d in candidates
    )
    prompt = (
        "You rank documents by relevance to a user's question.\n\n"
        f"<user_question>\n{query_text}\n</user_question>\n\n"
        f"<documents>\n{docs_xml}\n</documents>\n\n"
        f"Return the {k} most relevant document IDs in decreasing order "
        'of relevance, as JSON: {"document_ids": ["...", "..."]}'
    )
    resp = bedrock.invoke_model(
        modelId="anthropic.CLD-haiku-4-5-20251001-v1:0",
        body=json.dumps({
            "anthropic_version": "bedrock-2023-05-31",
            "max_tokens": 256,
            "messages": [{"role": "user", "content": prompt}],
        }),
    )
    text = json.loads(resp["body"].read())["content"][0]["text"]
    ordered_ids = json.loads(text)["document_ids"]
    by_id = {d["id"]: d for d in candidates}
    ranked = [by_id[i] for i in ordered_ids if i in by_id]
    # Fall back to retrieval order for anything the model omitted.
    ranked += [d for d in candidates if d not in ranked]
    return ranked[:k]
```

Production hardening around this core: parse defensively (models occasionally wrap JSON in prose or code fences — a stop sequence or a tolerant extractor helps), validate returned IDs against the candidate set, and always have a fallback to the pre-rerank ordering so a reranker failure degrades quality instead of breaking search. A fast, inexpensive model is usually the right choice for reranking; the task is judgment over a shortlist, not deep generation, and it sits on the latency-critical path of every query.

Pool size is the main tuning knob. Too small and the right chunk may not be in the pool to promote; too large and the rerank prompt grows slow and costly, with more chances for the model to be distracted. Start with a pool of roughly 10–30 for a final k of 3–5 and measure.

## Results and trade-offs

On the engineering-team query, reranking puts the software engineering section first, ahead of sections that merely mention the incident — the ordering now reflects what the question actually asks. That improvement generalizes: reranking is one of the highest-leverage quality upgrades in a RAG pipeline, which is why dedicated reranker models also exist as an alternative to prompting an LLM.

The costs are equally clear. Every query now pays an extra model call: added latency (the rerank prompt contains the whole pool, so input processing is substantial), added token cost, and one more component that can fail. Whether that trade is worth it depends on your latency budget and how much ordering quality matters — for a support assistant where the top chunk drives the answer, usually yes; for high-volume, latency-critical search, a smaller pool, a faster model, or a dedicated reranker may be the right shape. Measure answer quality with and without it on real queries before deciding.

## Key takeaways

- First-stage retrieval optimizes recall; reranking optimizes the order of a shortlist.
- CLD reranks by reading question and chunks together, catching intent and nuance that ranks and term counts miss.
- Ask for ordered document IDs, never copied text — faster, cheaper, exact.
- Parse defensively and fall back to retrieval order on any reranker failure.
- Reranking trades latency and cost per query for materially better ordering; tune pool size and model choice by measurement.

---

[← Previous: Lesson 39 — A multi-search RAG pipeline](../39-a-multi-search-rag-pipeline/README.md) · [Module index](../../README.md) · [Next: Lesson 41 — Contextual retrieval →](../41-contextual-retrieval/README.md)
