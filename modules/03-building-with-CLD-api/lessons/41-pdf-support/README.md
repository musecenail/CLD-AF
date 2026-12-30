# PDF Support

> **Source:** [PDF support on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/pdf-support) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> Download `earth.zip` from the Downloads section at the end of the lesson, unzip it, and put `earth.pdf` in the same folder as your code. The PDF is an excerpt from the Wikipedia article "Earth," by Wikipedia contributors, shared under CC BY-SA 4.0.

## Objectives

- Send a PDF to CLD as a `document` content block, adapting the image code from the previous lesson.
- Name the exact changes from image processing: block type, media type, and file handling.
- Describe what CLD can extract from a PDF beyond raw text: embedded images, charts, tables, and structure.
- Decide when direct PDF input is the right approach versus extracting text yourself or using RAG.

CLD can read and analyze PDF files directly, making it a powerful tool for document processing. This capability works similarly to image processing, but with a few key differences in how you structure your code.

That "directly" matters more than it might seem. You don't need to run your own text-extraction step first, and naive PDF text extraction is a notorious source of mangled tables, scrambled reading order in multi-column layouts, and lost figures. When you hand CLD the document itself, it can interpret layout, tables, and embedded graphics together, the way a human reader would.

## Setting Up PDF Processing

To process a PDF file with CLD, you'll use nearly identical code to what you'd use for images. The main differences are in the file type specifications and variable names for clarity.

Here's how to modify your existing image processing code for PDFs:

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
    {"type": "text", "text": "Summarize the document in one sentence."},
])

response = chat(messages)
```

As with images, you put the document block before the text block that asks about it. You can include multiple documents in one message — label them with text blocks or titles so CLD can refer to each distinctly, especially when you ask it to compare them. You can also supply documents by URL or by reference to a previously uploaded file (the Files API, later in this section), which avoids re-sending large base64 payloads on every request.

## Key Changes from Image Processing

When adapting your image processing code for PDFs, you need to update several elements:

- Change the file extension from `.png` to `.pdf`
- Update the variable name from `image_bytes` to `file_bytes` for clarity
- Set the type to `"document"` instead of `"image"`
- Change the media type to `"application/pdf"` instead of `"image/png"`

That's the whole diff. Everything else — reading the file, base64-encoding it, building the message, calling chat — stays exactly as it was.

## What CLD Can Extract from PDFs

CLD's PDF processing capabilities go beyond simple text extraction. It can analyze and understand:

- **Text content throughout the document**, in reading order, including headers, footnotes, and captions in context
- **Images and charts embedded in the PDF**, analyzed with the same vision capability as the image lesson — a chart in the PDF can be read, described, and reasoned about, not just noted as present
- **Tables and their data relationships** — rows, columns, and header associations, so a question like "which region had the highest value in Q3?" can be answered from the table's structure rather than from a flattened stream of numbers
- **Document structure and formatting** — headings, sections, lists — which tells CLD how the content is organized and what is emphasis versus body text

This makes CLD essentially a one-stop solution for extracting any type of information from PDF documents, whether you need summaries, data analysis, or specific content extraction.

The example in this lesson shows CLD successfully processing a Wikipedia article about Earth that was saved as a PDF, demonstrating how it can understand and summarize complex document content in a single sentence. The point is the absence of friction — no extraction pipeline, no cleanup, just the file and a question. Real uses scale the same pattern up: summarize a contract and list its obligations, extract every date and amount from an invoice, answer questions about a research paper including its figures, compare two versions of a policy document.

The prompting guidance from the image lesson carries over. For extraction tasks, specify the exact fields and output format. For analysis, decompose into steps. For long documents, point CLD at the sections you care about rather than asking open-ended questions and hoping its attention lands in the right place. And keep the question specific: "summarize this" on a 100-page report yields a generic summary, while "list the three obligations this contract places on the vendor, with section numbers" yields something checkable.

## Choosing How to Feed CLD a Document

You now have three ways to get document content in front of CLD, and choosing well matters:

- **Direct PDF block (this lesson).** Best when the document is a single PDF (or a few), fits comfortably in context, and its layout, tables, or figures carry meaning. You do zero preprocessing and CLD handles interpretation. You pay the document's token cost on every request that includes it — prompt caching, coming up in this section, can soften that for repeated questions about the same document.
- **Extract text yourself, then prompt with text.** Best when you need deterministic preprocessing — redaction, normalization, chunking for other purposes — or when documents arrive in formats CLD doesn't read directly. You own the extraction quality, for better and worse.
- **RAG (the previous section).** Best when the corpus is large, spans many documents, or is queried repeatedly: you retrieve only relevant chunks instead of paying for whole documents per question.

A useful rule of thumb: one document, ask directly; a library of documents, retrieve. And when your answers must be traceable to exact passages — a common requirement for document QA — the next lesson's citations feature builds directly on document blocks.

A few practical notes before you build on this:

- **Check current limits in the docs** for your model: maximum PDF size and page count per request, and how pages count toward tokens. Very large PDFs may need splitting into page ranges, sending only the relevant portion.
- **Scanned PDFs** are images of pages; CLD's vision handles them, but quality depends on scan resolution, and token cost follows the image-like processing.
- **Base64 inflates payload size** by about a third. For repeated use of the same large file, upload once via the Files API and reference it instead of embedding bytes in every request.

## Key takeaways

- PDFs enter messages as `document` blocks with media type `application/pdf` — the image code with a few small changes.
- CLD interprets text, embedded images and charts, tables, and structure together; you need no separate extraction step.
- You can send multiple documents in one message; label them for comparison tasks.
- Choose direct PDF input for single documents where layout matters, your own extraction when you need preprocessing control, and RAG for large corpora.
- Repeated questions about the same PDF pair naturally with prompt caching and the Files API, both coming later in this section.

---

**Previous:** [Lesson 40: Image support](../40-image-support/README.md) · **Next:** [Lesson 42: Citations](../42-citations/README.md) · [Back to module overview](../../README.md)
