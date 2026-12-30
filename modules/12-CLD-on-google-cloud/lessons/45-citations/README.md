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

Download `earth.zip` from the end of the lesson, unzip it, and place `earth.pdf` next to your code. The file is an excerpt from Wikipedia's Earth article, shared by its contributors under CC BY-SA 4.0.

When CLD answers from documents you've supplied, your users can't tell. The reply reads exactly the same as one drawn from training data. Citations change that: you can show precisely where each piece of information came from, and that transparency builds trust into your Al application.

## Why Citations Matter

Without citations, an answer looks like it came from the model's memory. Your users have no way to check it, and no signal that it rests on the specific documents you provided. That ambiguity is corrosive exactly where grounded answers matter most — a user who can't verify a claim either takes it on faith or redoes the research, and both outcomes waste the system you built.

Citations close the gap. CLD tracks which parts of your documents support each part of its answer and hands that mapping back in structured form, so users can inspect the exact source material behind every claim.

## Enabling Citations

You switch citations on per document block, by adding two fields:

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

The `title` names the document in the citations that come back, so pick something your users will recognize — it's a display string, not an internal ID. Setting `enabled` to `True` tells CLD to track where it finds its information.

Turn the flag on for every document you want cited. A document without it can still inform the answer, but it will never be referenced, which leaves you with claims that have no visible source.

## Citation Structure

With citations enabled, the response gets more involved than plain text. The text blocks now carry citation objects alongside the prose, and each one pinpoints a single piece of evidence:

- **`cited_text`** — the exact passage from your document behind the claim.
- **`document_index`** — which of your supplied documents it came from, by position.
- **`document_title`** — the title you assigned, ready to display.
- **`start_page_number`** — the page where the passage begins.
- **`end_page_number`** — the page where it ends.

So one sentence in the answer might arrive with a citation pointing at a specific sentence spanning pages 4–5 of your PDF. Your code walks the response blocks in order, emitting prose and collecting citations — exactly the data you need to render footnote-style markers.

## Building Citation Interfaces

The real payoff comes from how you present this. The natural design is numbered references inline — superscript markers after the supported sentence — that open up on hover or click:

```text
Earth's atmosphere formed through volcanic outgassing... [1] [2]
```

Hovering a marker reveals the document title, the page range, and the cited passage itself, ideally with a path to open the source at that page. Even a simpler rendering, like a sources list under the answer quoting each cited passage, captures most of the trust value. What matters is that checking the evidence takes one glance or one click, not a research project.

Design for multiplicity, too. A single sentence may carry several citations, and the same passage may back several sentences. Deduplicate for display if you list sources, but keep the claim-to-evidence mapping intact — that mapping is the product.

## Citations with Plain Text

PDFs aren't required. A plain text document works the same way, with the source type and media type adjusted:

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

The difference is in the locator. Instead of page numbers you receive `CitationCharLocation` objects holding start and end character offsets into the text you sent. That's arguably better for interfaces, since offsets let you highlight the exact sentence or paragraph in your own rendering of the document.

It also composes beautifully with RAG. Send retrieved chunks as titled text documents with citations enabled, and every claim can point back to the chunk that supports it — and through your metadata, to the original file and section. Just mind the bookkeeping: character positions refer to the exact string you sent, so store that string, or reconstruct it deterministically, if you plan to highlight later.

## When to Use Citations

Reach for citations whenever verification is part of the value:

- Your users need to check that information is accurate.
- You're working with sensitive, regulated, or otherwise important documents.
- Source transparency is what makes people trust your application.
- Users may want to read further in the original material.

Research and analysis tools, and any setting where people act on the answer and need to audit it first, belong on that list as well. The cost is modest — some response complexity and interface work.

They matter less for creative generation, for transforming the user's own text sitting in front of them, or for casual chat where sources add clutter without adding confidence. Let your application's trust requirements decide.

Either way, the shift is the same: CLD stops being a black box that hands down answers and becomes a researcher showing its work, which is the difference between a demo and a tool professionals adopt.

## Downloads

The lesson's sample archive contains `earth.pdf` — four pages from the Wikipedia article Earth, under CC BY-SA 4.0.

## Key takeaways

- Citations make CLD report which document passages support each part of its answer.
- Enable per document with a display `title` and `citations: {"enabled": True}`; unflagged documents inform but are never referenced.
- PDF citations carry cited text, document index/title, and page range; text citations carry character offsets instead.
- Render numbered references that reveal the passage and source on demand; preserve the claim-to-evidence mapping.
- Citations compose with RAG by sending retrieved chunks as titled text documents.
- Essential where users must verify; optional for creative or casual generation.

---

**Previous:** [Lesson 44: Image Support](../44-image-support/README.md) · **Next:** [Lesson 46: Prompt Caching](../46-prompt-caching/README.md) · [Back to Module 12 index](../../README.md)
