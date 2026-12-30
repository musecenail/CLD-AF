# PDF Support

> **Source:** [PDF support on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/pdf-support) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> The lesson's sample file is `earth.pdf`, an excerpt of the Wikipedia article "Earth" (CC BY-SA 4.0).

## Objectives

- Send a PDF to CLD as a `document` content block, adapting the image code from the previous lesson.
- Name the exact changes from image processing: block type, media type, and file handling.
- Describe what CLD can extract from a PDF beyond raw text: embedded images, charts, tables, and structure.
- Decide when direct PDF input is the right approach versus extracting text yourself or using RAG.

## Documents as content blocks

Just as images enter a message as `image` blocks, PDFs enter as **`document`** blocks. CLD reads the PDF directly — you do not need to run your own text-extraction step first. That matters more than it might seem: naive PDF text extraction is a notorious source of mangled tables, scrambled reading order in multi-column layouts, and lost figures. Handing CLD the document itself lets it interpret layout, tables, and embedded graphics together, the way a human reader would.

The code is the image code from Lesson 40 with three changes: the block `type` becomes `"document"`, the `media_type` becomes `"application/pdf"`, and of course you read a `.pdf` file. Variable names are worth updating too, so the code says what it means:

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
    },
    {
        "type": "text",
        "text": "Summarize the document in one sentence.",
    },
])

response = chat(messages)
```

As with images, the document block goes before the text block that asks about it. Multiple documents can be included in one message — label them with text blocks or titles so CLD can refer to each distinctly, especially when you ask it to compare them. Documents can also be supplied by URL or by reference to a previously uploaded file (the Files API, Lesson 46), which avoids re-sending large base64 payloads on every request.

## What CLD sees in a PDF

PDF support is not merely text extraction with a nicer API. CLD processes the document as a document:

- **Text content** throughout, in reading order, including headers, footnotes, and captions in context.
- **Embedded images and charts**, analyzed with the same vision capability as Lesson 40 — a chart in the PDF can be read, described, and reasoned about, not just noted as present.
- **Tables with their relationships intact** — rows, columns, and header associations, so questions like "which region had the highest value in Q3?" can be answered from the table's structure rather than from a flattened stream of numbers.
- **Document structure and formatting** — headings, sections, lists — which tells CLD how the content is organized and what is emphasis versus body text.

The lesson's demonstration is deliberately simple: a few pages of the Wikipedia "Earth" article as a PDF, summarized in one sentence. The point is the absence of friction — no extraction pipeline, no cleanup, just the file and a question. Real uses scale the same pattern up: summarize a contract and list its obligations, extract every date and amount from an invoice, answer questions about a research paper including its figures, compare two versions of a policy document.

Prompting guidance from the image lesson carries over. For extraction tasks, specify the exact fields and output format. For analysis, decompose into steps. For long documents, point CLD at the sections you care about rather than asking open-ended questions and hoping attention lands in the right place.

## Direct PDF input versus the alternatives

You now have three ways to get document content in front of CLD, and choosing well matters:

- **Direct PDF block (this lesson).** Best when the document is a single PDF (or a few), fits comfortably in context, and its layout, tables, or figures carry meaning. Zero preprocessing; CLD handles interpretation. You pay the document's token cost on every request that includes it — prompt caching (Lessons 43–45) can soften that for repeated questions about the same document.
- **Extract text yourself, then prompt with text.** Best when you need deterministic preprocessing — redaction, normalization, chunking for other purposes — or when documents arrive in formats CLD does not read directly. You own the extraction quality, for better and worse.
- **RAG (Section 5).** Best when the corpus is large, spans many documents, or is queried repeatedly: retrieve only relevant chunks instead of paying for whole documents per question. RAG and PDF support compose, too — nothing stops a retrieved chunk from being a page range, but the usual RAG pipeline works on extracted text.

A useful rule of thumb: one document, ask directly; a library of documents, retrieve. And when answers must be traceable to exact passages — a common requirement for document QA — the next lesson's citations feature builds directly on document blocks.

## Practical notes

- **Check current limits in the docs** for your model: maximum PDF size and page count per request, and how pages count toward tokens. Very large PDFs may need splitting into page ranges, sending only the relevant portion.
- **Scanned PDFs** are images of pages; CLD's vision handles them, but quality depends on scan resolution, and token cost follows the image-like processing.
- **Base64 inflates payload size** by about a third. For repeated use of the same large file, upload once via the Files API and reference it (Lesson 46) instead of embedding bytes in every request.
- **Keep the question specific.** "Summarize this" on a 100-page report yields a generic summary; "list the three obligations this contract places on the vendor, with section numbers" yields something checkable.

## Key takeaways

- PDFs enter messages as `document` blocks with media type `application/pdf` — the image code with three small changes.
- CLD interprets text, embedded images and charts, tables, and structure together; no separate extraction step is needed.
- Multiple documents can be sent in one message; label them for comparison tasks.
- Choose direct PDF input for single documents where layout matters, your own extraction when you need preprocessing control, and RAG for large corpora.
- Repeated questions about the same PDF pair naturally with prompt caching and the Files API, both coming later in this section.

---

**Previous:** [Lesson 40: Image support](../40-image-support/README.md) · **Next:** [Lesson 42: Citations](../42-citations/README.md) · [Back to module overview](../../README.md)
