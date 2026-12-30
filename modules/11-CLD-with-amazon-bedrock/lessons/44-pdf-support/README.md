# Lesson 44: PDF support

**Source:** [PDF support — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/pdf-support)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The lesson provides a downloadable sample PDF (`earth.zip` → `earth.pdf`, a four-page excerpt from the Wikipedia article "Earth," CC BY-SA 4.0); the course notebooks are not included on the Academy page.

## Objectives

- Send a PDF to CLD on Bedrock as a document content part.
- State how the document part differs from the image part.
- Describe what CLD can do with PDFs, including layout and embedded images.
- Explain how PDF support combines with citations for verifiable document Q&A.

## Documents as first-class input

CLD reads PDFs natively — not through a text-extraction step you build and maintain, but as a document part in the message, much like an image part. That distinction matters more than it first appears. Extracting text yourself with a PDF library throws away layout: tables collapse into word salad, multi-column pages interleave, headers and footnotes detach from their context, and charts vanish entirely. Handing CLD the PDF itself preserves the document as a document — pages, structure, typography, and embedded images included — and CLD reasons over all of it together.

This makes a whole class of workflows straightforward: summarize a report, answer questions about a contract, extract fields from a form, compare two versions of a policy, or brief yourself on a research paper, all without an ingestion pipeline.

## The document message structure

The mechanics parallel image support with three differences: the part key is `"document"` instead of `"image"`, the format is `"pdf"`, and a `"name"` field is required — the document's name without its file extension. The source carries the raw file bytes, exactly as with images.

```python
import boto3

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

def ask_about_pdf(path, name, question):
    with open(path, "rb") as f:
        file_bytes = f.read()
    response = bedrock.converse(
        modelId="anthropic.CLD-haiku-4-5-20251001-v1:0",
        messages=[{
            "role": "user",
            "content": [
                {"document": {
                    "format": "pdf",
                    "name": name,               # filename without extension
                    "source": {"bytes": file_bytes},
                }},
                {"text": question},
            ],
        }],
        inferenceConfig={"maxTokens": 1024},
    )
    return response["output"]["message"]["content"][0]["text"]

print(ask_about_pdf("./earth.pdf", "earth",
                    "Summarize this document in one sentence"))
```

Run against the sample — four pages excerpted from the Wikipedia article on Earth — CLD returns a one-sentence summary of the whole article, having processed a multi-page document with headings, structured information, and images in a single request. The `name` field is not decoration: it identifies the document to the model, and when you send several documents in one message, distinct names are how CLD (and citations, next lesson) tell them apart. Keep names short, descriptive, and free of characters that could confuse parsing; derive them from filenames by stripping the extension.

## What CLD can do with PDFs

- **Summarize and extract** — condense a document, or pull specific fields, figures, and clauses into a structure you specify.
- **Answer questions** — targeted Q&A over content, including details buried in tables and footnotes that text extraction tends to mangle.
- **Analyze structure and formatting** — identify sections, follow cross-references, understand how a document is organized, because layout survives.
- **Process multi-page documents** in one request, holding the whole document in context at once rather than chunk by chunk.
- **Handle mixed content** — pages combining text, tables, charts, and photographs are read as a unified whole, so a question whose answer spans a paragraph and its accompanying figure still works.

Prompting guidance from earlier lessons applies unchanged: be specific about the output you want, give process steps for complex analysis, and specify structure (a table, JSON fields) when the result feeds other code. For extraction tasks, naming the exact fields and what to do when a field is absent ("return null, do not guess") prevents the most common failure mode.

## PDFs, RAG, and citations: choosing the tool

Native PDF support changes the calculus from the RAG section. If a document fits comfortably in context and you are asking a handful of questions, sending the PDF directly is simpler and sees everything — no chunking, no retrieval misses, layout intact. RAG earns its complexity when the corpus is large, questions are many, or per-query cost matters, because a whole PDF in every prompt bills its full token cost every time (mitigated by prompt caching, Lesson 46, when the same document is queried repeatedly).

The combination to know about is PDFs plus **citations**, the next lesson: enable citations on the document part and CLD's answer comes back with references to the specific passages supporting each claim. That turns document Q&A from "trust the summary" into "check the source," which is what research, legal, and compliance workflows actually require. Native PDF reading supplies the understanding; citations supply the audit trail.

Practical notes: validate file size before sending and split or compress oversized PDFs on your side; scanned-image PDFs work because CLD sees the pages visually, though very dense small print may benefit from higher-resolution source files; and remember that every page consumes input tokens, so a 200-page document is a significant prompt — measure cost on your real documents rather than assuming.

## Key takeaways

- PDFs go in as `"document"` parts with `format: "pdf"`, a required `name` (no extension), and raw bytes in `source`.
- Native reading preserves layout, tables, and embedded images that text extraction destroys.
- Summarization, extraction, Q&A, and structure analysis all work over multi-page, mixed-content documents in one request.
- Direct PDF prompting suits single documents and few questions; RAG suits large corpora and many queries.
- Pair PDFs with citations when answers need verifiable references to source passages.

---

[← Previous: Lesson 43 — Image support](../43-image-support/README.md) · [Module index](../../README.md) · [Next: Lesson 45 — Citations →](../45-citations/README.md)
