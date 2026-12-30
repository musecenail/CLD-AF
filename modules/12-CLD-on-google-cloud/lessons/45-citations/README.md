# Lesson 45: Citations

> **Source:** [Citations — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/citations)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text. The lesson uses a sample PDF excerpt; any PDF or text document works for practice.

## Objectives

By the end of this lesson you should be able to:

- Enable citations on document blocks, for PDFs and plain text.
- Read the fields of a citation and what each one locates.
- Design an interface that surfaces citations to users.
- Decide when citations are essential versus optional.

## Why provenance is a feature

When CLD answers from documents you supplied, the user cannot tell — the reply reads the same whether it came from your source material or from training data. That ambiguity corrodes trust precisely where grounded answers matter most: a user who cannot verify a claim must either take it on faith or redo the research themselves, and both outcomes waste the system you built.

The **citations** feature closes the gap. With citations enabled, CLD tracks which parts of your documents support each part of its answer and returns that mapping in structured form. Your interface can then show numbered references, highlight source passages, and let users check the evidence themselves. The model stops being an oracle and becomes a researcher showing its work.

## Enabling citations

Citations are switched on per document block. Two fields do the work: a `title`, which names the document in the citations that come back, and `citations: {"enabled": True}`:

```python
import base64

with open("earth.pdf", "rb") as f:
    pdf_data = base64.standard_b64encode(f.read()).decode("utf-8")

document_block = {
    "type": "document",
    "source": {
        "type": "base64",
        "media_type": "application/pdf",
        "data": pdf_data,
    },
    "title": "earth.pdf",
    "citations": {"enabled": True},
}
```

Choose titles users will recognize — they are display strings, not internal IDs. Enable citations on every document you want cited; a document without the flag can still inform the answer but will not be referenced, which produces the confusing situation of claims with no visible source.

## What comes back

With citations on, the response's text blocks carry citation objects alongside the prose. Each citation locates one piece of evidence:

- **`cited_text`** — the exact passage from the document that supports the claim.
- **`document_index`** — which supplied document it came from, by position.
- **`document_title`** — the title you assigned, ready for display.
- **`start_page_number` / `end_page_number`** — where the passage sits in a PDF.

So a sentence in the answer might arrive with a citation pointing at a specific sentence on pages 4–5 of your PDF. Your code walks the response blocks in order, emitting prose and collecting citations, which is exactly the data needed to render footnote-style markers.

## Building the interface

The natural presentation is numbered references inline — superscript markers after the supported sentence — that reveal, on hover or click, the document title, page range, and the cited passage itself, ideally with a path to open the source at that page. Even a simpler rendering (a sources list under the answer, quoting each cited passage) captures most of the trust value. What matters is that verification is one glance or one click away, not a research project.

Design for multiplicity: one sentence may carry several citations, and the same passage may support several sentences. Deduplicate for display if you list sources, but keep the mapping from claim to evidence intact — that mapping is the product.

## Citations over plain text

PDFs are not required. A text document block works the same way, with the source type and media type adjusted:

```python
text_block = {
    "type": "document",
    "source": {
        "type": "text",
        "media_type": "text/plain",
        "data": article_text,
    },
    "title": "earth article",
    "citations": {"enabled": True},
}
```

The difference is in the locator: instead of page numbers you receive character-location citations — start and end character offsets into the text you sent. That is arguably better for interfaces, since offsets let you highlight the exact span in your own rendering of the document. It also composes beautifully with RAG: send retrieved chunks as titled text documents with citations enabled, and every claim in the answer can point back to the chunk — and through your metadata, to the original file and section — that supports it.

Mind the offset bookkeeping: character positions refer to the exact string you sent, so store that string (or reconstruct it deterministically) if you intend to highlight later.

## When citations are essential

Reach for citations whenever verification is part of the value: answers over sensitive, regulated, or high-stakes documents; research and analysis tools; any setting where users will act on the answer and need to audit it first; and anywhere users may want to read further in the original. They cost little — some response complexity and interface work — and they convert "trust me" into "check me," which is the difference between a demo and a tool professionals adopt.

They are less necessary for creative generation, transformation of the user's own text in front of them, or casual chat where sources add clutter without adding confidence. As with every feature in this section, let the application's trust requirements decide.

## Key takeaways

- Citations make CLD report which document passages support each part of its answer.
- Enable per document with a display `title` and `citations: {"enabled": True}`; unflagged documents inform but are never referenced.
- PDF citations carry cited text, document index/title, and page range; text citations carry character offsets instead.
- Render numbered references that reveal the passage and source on demand; preserve the claim-to-evidence mapping.
- Citations compose with RAG by sending retrieved chunks as titled text documents.
- Essential where users must verify; optional for creative or casual generation.

---

**Previous:** [Lesson 44: Image Support](../44-image-support/README.md) · **Next:** [Lesson 46: Prompt Caching](../46-prompt-caching/README.md) · [Back to Module 12 index](../../README.md)
