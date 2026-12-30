# Lesson 40: Reranking results

**Source:** [Reranking results — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/reranking-results)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Explain why hybrid retrieval still misorders results for nuanced queries.
- Implement LLM-based reranking: CLD reorders candidate chunks by relevance.
- Use document IDs so CLD returns an ordering, not copied text.
- Weigh reranking's accuracy gain against its latency and cost.

Your hybrid retrieval works well, but you will still see rough edges. When you search with specific terms or abbreviations, your results may not come back perfectly ordered. Ask "What did the eng team do with INC-2023-Q4-011?" and the cybersecurity section might come first, even though the software engineering section is the one that actually answers your question. RRF knows ranks, not intent — it cannot tell that "eng team" means the engineering department, or distinguish a section that mentions an incident from one that is about your question.

Your fix is a second, smarter ordering pass over a small candidate set. Let retrieval handle recall — getting the right chunks into a pool of, say, 10–30 — and let reranking handle precision, ordering that pool by real relevance.

## LLM-Based Re-ranking

You add re-ranking as a post-processing step after you merge your vector and BM25 results. The idea is simple: you take your search results and ask CLD to reorder them by relevance to your user's question. Here is how you run it:

- Run your hybrid search (vector + BM25) as usual, retrieving a pool larger than your final k
- Merge the results with RRF, like before
- Pass the merged results to a re-ranker function
- Have the re-ranker send everything to CLD with a specific prompt
- Take back CLD's reordered list and send the top k into your answer prompt

Why does this beat the scores that produced your pool? Because CLD reads your question and each chunk together, with full comprehension of both. Your embeddings compare a question vector against chunk vectors computed in isolation, and BM25 counts terms. CLD can see that a section describing the engineering team's response outranks one that merely logs the incident, and that a chunk answering a different question about the same incident is less relevant. Reading query and document together gives you fundamentally more information — which is also why you would never apply it to your whole corpus, and why it is exactly right for a shortlist.

## System Prompts

You want your re-ranking prompt to be clear and specific. Give CLD your user's question and the documents that might be relevant, then ask for one simple thing: the most relevant documents, in order of decreasing relevance. Structure it so the task is unambiguous — a role statement, your question in its own tags, each candidate in its own tags, and a precise output instruction:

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

## Efficiency Considerations

Do not ask CLD to return the full text chunks. You would wait while it copies large amounts of text, you would pay for those output tokens, and you would risk the model subtly altering what it copies. Instead, assign each chunk a short unique ID ahead of time and ask CLD to return just those IDs in the right order — a simple list like `["7c2e", "a91f", "51n3"]`.

That is much faster and cheaper, and it is exact: you map the IDs back to your stored payloads, so the text reaching your answer prompt is byte-identical to what you indexed. Stable chunk IDs are worth minting at ingestion anyway, for citations and debugging; reranking gives you one more reason.

## Implementation

You call your re-ranker automatically from your retriever, right after the initial hybrid search, so your callers get reranked results transparently. Here is the same design calling CLD on Bedrock with boto3:

```python
import boto3, json

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

def rerank(candidates, query_text, k=3):
    """candidates: payloads with 'id' and 'content'. Returns top-k payloads."""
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
    ranked += [d for d in candidates if d not in ranked]  # fallback order
    return ranked[:k]
```

Harden this core before you rely on it. Parse defensively, because models occasionally wrap JSON in prose or code fences — a stop sequence or a tolerant extractor helps. Validate the returned IDs against your candidate set, and always fall back to your pre-rerank ordering, so a reranker failure degrades quality instead of breaking search. Pick a fast, inexpensive model: your task is judgment over a shortlist, not deep generation, and it sits on the latency-critical path of every query.

Pool size is your main tuning knob. Too small, and the right chunk may not be there to promote; too large, and your prompt grows slow and costly, with more chances to distract the model. Start around 10–30 candidates for a final k of 3–5, then measure.

## Results

Test your re-ranker on "What did the eng team do with INC-2023-Q4-011?" and you should see the software engineering section move to the top, ahead of sections that merely mention the incident. CLD understands your context: a question about the engineering team should prioritize that team's section. The improvement generalizes — reranking is one of the highest-leverage quality upgrades in a RAG pipeline, which is why dedicated reranker models also exist as an alternative to prompting an LLM.

Your trade-off is clear, though. Every query now pays for an extra model call: added latency, since your prompt carries the whole pool; added token cost; and one more component that can fail. Whether it is worth it depends on your latency budget and how much ordering matters. For a support assistant where your top chunk drives the answer, usually yes; for high-volume, latency-critical search, you may prefer a smaller pool, a faster model, or a dedicated reranker. Measure answer quality with and without it on real queries before you decide.

## Key takeaways

- First-stage retrieval optimizes recall; reranking optimizes the order of a shortlist.
- CLD reranks by reading question and chunks together, catching intent and nuance that ranks and term counts miss.
- Ask for ordered document IDs, never copied text — faster, cheaper, exact.
- Parse defensively and fall back to retrieval order on any reranker failure.
- Reranking trades latency and cost per query for materially better ordering; tune pool size and model choice by measurement.

---

[← Previous: Lesson 39 — A multi-search RAG pipeline](../39-a-multi-search-rag-pipeline/README.md) · [Module index](../../README.md) · [Next: Lesson 41 — Contextual retrieval →](../41-contextual-retrieval/README.md)
