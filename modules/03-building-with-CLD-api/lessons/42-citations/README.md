# Citations

> **Source:** [Citations on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/citations) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson (`002_citations_complete.ipynb` plus `earth.pdf`, CC BY-SA 4.0); needs the older Anthropic Python SDK (`anthropic<1`).

## Objectives

- Explain why citations matter: verifiability, transparency, and user trust in document-grounded answers.
- Enable citations on a document block with a title and the citations flag.
- Read the citation structure in responses: cited text, document index and title, page or character positions.
- Use citations with plain-text sources as well as PDFs.
- Sketch how a UI renders citation markers with hoverable source excerpts.

## The trust problem

When CLD answers from a document you supplied, the user cannot tell. The reply looks identical whether it came from your authoritative source or from the model's general training knowledge — and users who cannot tell will reasonably assume the latter, with all the scepticism that deserves. Ask how Earth's atmosphere formed, get a fluent paragraph, and there is no way to check which claims came from the document, or whether the document was used at all.

**Citations** close that gap. With citations enabled, CLD attaches structured references to its claims, each pointing at the exact passage in your source material that supports the statement. The answer becomes auditable: every fact can be traced back to a page, and the user can verify it, read around it, or follow it into the source. For applications built on authoritative documents — legal, medical, financial, internal policy — this traceability is often the difference between a demo and something an organization will actually deploy.

## Enabling citations

Two fields added to the document block from Lesson 41 switch the feature on: a human-readable `title`, and `citations: {"enabled": True}`:

```python
import base64

with open("earth.pdf", "rb") as f:
    file_bytes = base64.standard_b64encode(f.read()).decode("utf-8")

messages = []
add_user_message(messages, [
    {
        "type": "document",
        "source": {
            "type": "base64",
            "media_type": "application/pdf",
            "data": file_bytes,
        },
        "title": "earth.pdf",
        "citations": {"enabled": True},
    },
    {
        "type": "text",
        "text": "How did Earth's atmosphere form?",
    },
])

response = chat(messages)
```

The title is not decoration: it is returned with each citation as the document's name, so give documents titles your users will recognize. With multiple documents in one message, enable citations on each one you want referenced, and title each distinctly.

## Reading the response

The response is no longer a single text block. CLD returns a sequence of text blocks, where blocks that make sourced claims carry a `citations` list. Each citation contains:

- **`cited_text`** — the exact passage from your document supporting the claim. This is quoted source text, so your UI can show it verbatim.
- **`document_index`** — which document in the request is being referenced (0-based, in the order documents were supplied). Essential when several documents are in play.
- **`document_title`** — the title you assigned that document.
- **`start_page_number` / `end_page_number`** — for PDFs, the page range where the cited passage sits. A citation can span a page break, hence start and end.

Rendering code walks the blocks, prints or displays each text segment, and collects its citations:

```python
for block in response.content:
    if block.type != "text":
        continue
    print(block.text)
    for citation in getattr(block, "citations", None) or []:
        print(
            f"  [{citation.document_title}, "
            f"pp. {citation.start_page_number}-{citation.end_page_number}] "
            f"{citation.cited_text[:120]}..."
        )
```

Note the granularity: citations attach to spans of CLD's answer, not merely to the answer as a whole, so different sentences can cite different passages — and sentences that are connective tissue rather than sourced claims may carry no citation at all. That is correct behaviour, and your UI should present it as such rather than treating uncited text as an error.

## Citations with plain text

PDFs are not required. Any text you supply as a document can be cited: use a `text` source with media type `text/plain` and the content inline:

```python
{
    "type": "document",
    "source": {
        "type": "text",
        "media_type": "text/plain",
        "data": article_text,
    },
    "title": "earth_article",
    "citations": {"enabled": True},
}
```

The citation shape adapts to the source: instead of page numbers, you receive **character positions** (`start_char_index` / `end_char_index`) pinpointing the cited span within the text you sent. This makes citations available to RAG pipelines as well — retrieved chunks can be passed as citable text documents, so answers cite the chunk they came from. (Custom content blocks with your own chunking are also supported; check the docs for the current shapes.) The general principle: whatever unit of source material you hand CLD as a document, citations can point back into it.

## Building the interface

The feature's value is realized in the UI. The standard pattern is numbered markers after cited claims — small superscript-style indicators in the answer text — where hovering or clicking a marker reveals the cited passage, the document title, and the page. Users can then:

- **Verify** a claim against the exact source wording in one glance.
- **See grounding** — that the answer came from the provided material, not from thin air.
- **Explore context** — jump to the page and read around the passage when a fact raises follow-up questions.

Design details that matter: deduplicate markers when consecutive claims cite the same passage, keep the cited excerpt short enough to scan (it is already an excerpt; do not truncate mid-sentence in a confusing place), and make markers keyboard- and touch-accessible, not hover-only. On the backend, store citations alongside the answer if you log responses — they are your audit trail for why the system said what it said.

## When citations earn their place

Enable citations when users need to verify accuracy, when the source documents are authoritative and meant to be referenced, when transparency about provenance is a product requirement, or when users will want to dig into surrounding context. That covers most document-QA, research-assistant, and compliance-adjacent applications. For purely generative tasks with no source document, there is nothing to cite and the feature simply does not apply.

The shift citations create is worth naming: CLD stops being a black box that emits answers and becomes a research assistant that shows its work. In domains where trust is the bottleneck to adoption, that showing is the product.

## Key takeaways

- Citations attach structured source references to CLD's claims, making document-grounded answers verifiable.
- Enable per document with `title` plus `citations: {"enabled": True}` on the document block.
- Each citation gives the exact `cited_text`, `document_index`, `document_title`, and page range (PDF) or character positions (plain text).
- Citations attach to answer spans; uncited connective text is normal.
- Plain-text documents work too, which brings citations to RAG pipelines.
- Render numbered markers with hoverable excerpts; store citations with logged answers as an audit trail.

---

**Previous:** [Lesson 41: PDF support](../41-pdf-support/README.md) · **Next:** [Lesson 43: Prompt caching](../43-prompt-caching/README.md) · [Back to module overview](../../README.md)
