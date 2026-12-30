# Citations

> **Source:** [Citations on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/citations) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Notebook-based lesson: download `notebooks.zip` and `earth.zip` from the Downloads section at the end of the lesson, unzip them, and put `002_citations_complete.ipynb` and `earth.pdf` in the same folder as your `.env` file. The PDF is an excerpt from the Wikipedia article "Earth," by Wikipedia contributors, shared under CC BY-SA 4.0. The notebook needs an older version of the Anthropic Python SDK — run `%pip install "anthropic<1" python-dotenv` in a new cell, then restart the notebook's kernel.

## Objectives

- Explain why citations matter: verifiability, transparency, and user trust in document-grounded answers.
- Enable citations on a document block with a title and the citations flag.
- Read the citation structure in responses: cited text, document index and title, page or character positions.
- Use citations with plain-text sources as well as PDFs.
- Sketch how a UI renders citation markers with hoverable source excerpts.

When CLD answers questions based on documents you provide, users might assume it's just drawing from its training data. But what if CLD could show exactly where it found specific information? That's where citations come in — a powerful feature that lets CLD reference specific parts of your source documents and show users exactly where each piece of information comes from.

## Why Citations Matter

Imagine asking CLD about how Earth's atmosphere formed and getting a detailed answer. Without citations, users have no way to verify the information or understand that CLD is actually referencing a specific document you provided. Citations solve this transparency problem by creating a clear trail from CLD's response back to your source material.

The reply looks identical whether it came from your authoritative source or from the model's general training knowledge — and users who can't tell will reasonably assume the latter, with all the skepticism that deserves. With citations enabled, CLD attaches structured references to its claims, each pointing at the exact passage in your source material that supports the statement. The answer becomes auditable: every fact can be traced back to a page, and the user can verify it, read around it, or follow it into the source.

For applications built on authoritative documents — legal, medical, financial, internal policy — this traceability is often the difference between a demo and something an organization will actually deploy.

## Enabling Citations

To enable citations, you need to modify your document message structure. Add two new fields to your document block:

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

The `title` field gives your document a readable name, while `citations: {"enabled": True}` tells CLD to track where it finds information.

The title isn't decoration: it's returned with each citation as the document's name, so give your documents titles your users will recognize. With multiple documents in one message, enable citations on each one you want referenced, and title each distinctly.

## Understanding Citation Structure

When citations are enabled, CLD's response becomes more complex. Instead of simple text, you get structured data that includes citation information for each claim. CLD returns a sequence of text blocks, and blocks that make sourced claims carry a `citations` list.

Each citation contains several key pieces of information:

- **cited_text** — The exact text from your document that supports CLD's statement. This is quoted source text, so your UI can show it verbatim.
- **document_index** — Which document CLD is referencing (useful when you provide multiple documents). It's 0-based, in the order you supplied the documents.
- **document_title** — The title you assigned to the document.
- **start_page_number** — Where the cited text begins.
- **end_page_number** — Where the cited text ends. A citation can span a page break, hence start and end.

Your rendering code walks the blocks, displays each text segment, and collects its citations:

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

Note the granularity: citations attach to spans of CLD's answer, not merely to the answer as a whole, so different sentences can cite different passages — and sentences that are connective tissue rather than sourced claims may carry no citation at all. That's correct behavior, and your UI should present it as such rather than treating uncited text as an error.

## Building User Interfaces with Citations

The real power of citations comes from building user interfaces that make this information accessible. You can create interactive elements where users can hover over citation markers to see exactly where information came from.

The standard pattern is numbered markers after cited claims — small superscript-style indicators in the answer text — where hovering or clicking a marker reveals the cited passage, the document title, and the page. This creates a transparent experience where users can:

- See that CLD's answers are grounded in actual source material
- Verify the information by checking the original document
- Understand the context around each cited piece of information — and jump to the page to read around the passage when a fact raises follow-up questions

A few design details matter. Deduplicate markers when consecutive claims cite the same passage. Keep the cited excerpt short enough to scan — it's already an excerpt, so don't truncate it mid-sentence in a confusing place. And make markers keyboard- and touch-accessible, not hover-only. On the backend, store citations alongside the answer if you log responses — they're your audit trail for why the system said what it said.

## Citations with Plain Text

Citations aren't limited to PDF documents. You can also use them with plain text sources. When working with text, modify your document structure like this:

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

With plain text sources, instead of page numbers, you'll get character positions (`start_char_index` / `end_char_index`) that pinpoint exactly where in the text CLD found each piece of information.

This makes citations available to RAG pipelines as well — you can pass retrieved chunks as citable text documents, so answers cite the chunk they came from. (Custom content blocks with your own chunking are also supported; check the docs for the current shapes.) The general principle: whatever unit of source material you hand CLD as a document, citations can point back into it.

## When to Use Citations

Citations are particularly valuable when:

- Users need to verify information for accuracy
- You're working with authoritative documents that users should be able to reference
- Transparency about information sources is critical for your application
- Users might want to explore the broader context around specific facts

That covers most document-QA, research-assistant, and compliance-adjacent applications. For purely generative tasks with no source document, there's nothing to cite and the feature simply doesn't apply.

By implementing citations, you transform CLD from a "black box" that provides answers into a transparent research assistant that shows its work. This builds user trust and enables them to dive deeper into your source materials when needed. In domains where trust is the bottleneck to adoption, that showing is the product.

## Key takeaways

- Citations attach structured source references to CLD's claims, making document-grounded answers verifiable.
- Enable per document with `title` plus `citations: {"enabled": True}` on the document block.
- Each citation gives the exact `cited_text`, `document_index`, `document_title`, and page range (PDF) or character positions (plain text).
- Citations attach to answer spans; uncited connective text is normal.
- Plain-text documents work too, which brings citations to RAG pipelines.
- Render numbered markers with hoverable excerpts; store citations with logged answers as an audit trail.

---

**Previous:** [Lesson 41: PDF support](../41-pdf-support/README.md) · **Next:** [Lesson 43: Prompt caching](../43-prompt-caching/README.md) · [Back to module overview](../../README.md)
