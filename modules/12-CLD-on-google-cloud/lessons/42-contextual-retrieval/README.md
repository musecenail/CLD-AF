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

## The orphan-chunk problem

Chunking is amnesia by design. A section that begins "It also affected the Q4 rollout…" made perfect sense inside its report, where earlier pages established what "it" is, which company, which year. Cut into a chunk and indexed alone, those references dangle. The embedding is computed from text whose subject is missing, BM25 sees none of the key terms that appeared only in neighboring sections, and a question naming the incident explicitly may fail to match the very chunk that discusses it — because the chunk never repeats the incident's name.

This is not an edge case; it is the normal condition of real documents, which are written to be read in order, with each part leaning on what came before. Standard RAG indexing throws that scaffolding away and then asks search to cope.

## The fix: situate each chunk before indexing

**Contextual retrieval** adds one preprocessing step. For each chunk, you send CLD the chunk plus its source document and ask for a short snippet that situates the chunk — what document it belongs to, what section, what entities and events it concerns. You prepend that snippet to the chunk, and index the combined **contextualized chunk** in both the vector and BM25 indexes.

A chunk that originally said "the team shipped the mitigation in November" might gain a prefix like: "From the annual report's software-engineering section, concerning incident INC-2023-Q4-011, also discussed in the cybersecurity analysis." Now the embedding carries the incident, the team, and the document's identity; BM25 can match the identifier; and when the chunk is retrieved into a prompt, CLD reads it with its context restored.

The prompt is deliberately narrow — context only, nothing else:

```python
def situate(chunk, document_text):
    prompt = f"""Write a brief snippet that situates the chunk below
within the source document, so the chunk can be found by search and
understood on its own. Mention the document, section, and any named
entities or events the chunk refers to. Reply with the snippet only.

<document>
{document_text}
</document>

<chunk>
{chunk}
</chunk>"""
    snippet = chat([{"role": "user", "content": prompt}])
    return snippet.strip() + "\n\n" + chunk
```

Keep snippets short — a sentence or two. The goal is orientation, not summary; a long prefix dilutes the chunk's own signal in the embedding and bloats every prompt the chunk lands in.

## When the document does not fit

The obvious implementation sends the whole document with every chunk, which fails when the document exceeds the context window — and is wasteful long before that, since you would pay to process the full text once per chunk. The practical variant sends a *reduced* context:

- **The opening chunks** of the document (often the abstract, summary, or table of contents — the part that names the whole).
- **The chunks immediately before** the one being situated (the local surroundings that resolve its references).

```python
def contextualize_all(chunks, head=2, previous=2):
    results = []
    for i, chunk in enumerate(chunks):
        context_parts = chunks[:head]
        context_parts += chunks[max(0, i - previous):i]
        # avoid duplicating head chunks when i is small
        context = "\n\n".join(dict.fromkeys(context_parts))
        results.append(situate(chunk, context))
    return results
```

Tune `head` and `previous` to your documents: two and two is a reasonable start. Prompt caching (later in this module) also pairs naturally with this step, since the document portion repeats across chunk calls.

## Cost shape and when it pays

Contextual retrieval moves cost to indexing time: one model call per chunk, once, instead of worse retrieval on every query forever. That asymmetry is attractive when documents are stable and queries are many. It is less attractive when the corpus churns constantly or is enormous relative to query volume.

It earns its keep most clearly when:

- Sections reference entities, events, or definitions established elsewhere.
- The corpus is technical, legal, financial, or academic — writing that leans heavily on prior context.
- Document structure itself carries meaning users ask about ("what did the legal section say about…?").
- Your evaluations show retrieval missing chunks that plainly contain the answer but do not name its key terms.

Conversely, self-contained chunks — FAQ entries, product descriptions, short independent notes — gain little; they already carry their context.

Two implementation cautions. First, index the contextualized text in *both* indexes; half the benefit is lexical, since the snippet injects exactly the rare terms BM25 rewards. Second, keep the original chunk text stored as well, so you can choose at prompt time whether CLD sees the snippet, and so you can re-index differently later without re-chunking. Finally, evaluate: contextual retrieval should show up as improved recall on questions whose answers live in context-dependent chunks. If it does not move your metrics, your chunks were probably self-contained already.

This completes the retrieval toolkit of the section: coherent chunks, semantic plus lexical indexes, rank fusion, model reranking, and context restoration. The next section turns from finding information to features of the model itself.

## Key takeaways

- Chunks lose document context — subjects, entities, and section identity — which weakens both embedding and lexical matching.
- Contextual retrieval prepends a short CLD-written situating snippet to each chunk before indexing.
- Index the contextualized chunk in both vector and BM25 indexes; keep the original text stored too.
- For large documents, situate with the opening chunks plus the immediately preceding chunks instead of the whole text.
- Cost is paid once per chunk at indexing time; benefit accrues on every query.
- Most valuable for context-dependent technical documents; unnecessary for self-contained chunks. Verify with evaluations.

---

**Previous:** [Lesson 41: Reranking Results](../41-reranking-results/README.md) · **Next:** [Lesson 43: Extended Thinking](../43-extended-thinking/README.md) · [Back to Module 12 index](../../README.md)
