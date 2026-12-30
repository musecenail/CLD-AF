# Lesson 44: PDF support

**Source:** [PDF support — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/pdf-support)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The lesson provides a downloadable sample PDF (`earth.zip` → `earth.pdf`, a four-page excerpt from the Wikipedia article "Earth," CC BY-SA 4.0); the course notebooks are not included on the Academy page.

## Objectives

- Send a PDF to CLD on Bedrock as a document content part.
- State how the document part differs from the image part.
- Describe what CLD can do with PDFs, including layout and embedded images.
- Explain how PDF support combines with citations for verifiable document Q&A.

You can hand CLD a PDF much as you handed it an image in the previous lesson, opening up practical work like condensing a report, questioning a contract, or pulling fields from a form. First download `earth.zip` from the lesson's Downloads section, unzip it, and put `earth.pdf` beside your code.

Why send the PDF itself instead of extracting text first? Extraction throws away things that carry meaning: tables collapse, columns interleave, footnotes drift from their passages, and charts disappear. Passing the document as a document keeps pages, structure, typography, and embedded images intact for CLD to reason over together — no ingestion pipeline to build.

## Setting Up PDF Processing

You only need to adjust the message you already know how to send. The overall shape stays familiar; the difference sits inside how you describe the document.

Start by loading the file as binary data:

```python
with open("./earth.pdf", "rb") as f:
    pdf_bytes = f.read()
```

That mirrors images: read the raw bytes, then reference them in the message. With your own file, check its size first and split or compress anything oversized. Scanned PDFs work because CLD sees pages visually, though dense small print benefits from higher resolution. Watch length too — every page costs input tokens, so measure cost on your real documents rather than guessing.

## Document Message Structure

Now build the request. Where you previously used an `"image"` part, you will use a `"document"` part, and it asks for a few specific fields:

```python
import boto3

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

with open("./earth.pdf", "rb") as f:
    pdf_bytes = f.read()

response = bedrock.converse(
    modelId="anthropic.CLD-haiku-4-5-20251001-v1:0",
    messages=[{
        "role": "user",
        "content": [
            {"document": {
                "format": "pdf",
                "name": "earth",
                "source": {"bytes": pdf_bytes},
            }},
            {"text": "Summarize this document in one sentence"},
        ],
    }],
    inferenceConfig={"maxTokens": 1024},
)

print(response["output"]["message"]["content"][0]["text"])
```

A few things to notice as you adapt this to your own documents:

- The part key is `"document"`, not `"image"`.
- You set `"format"` to `"pdf"`.
- You must include a `"name"` — the document's name with the file extension left off.
- The `"source"` carries the raw bytes you read from disk.

Do not treat `name` as decoration: with several documents in one message, distinct names are how CLD — and citations, next lesson — keep them apart. Keep names short and descriptive, and derive them from filenames by stripping the extension.

Run it and CLD returns a one-sentence summary of the Earth article — a multi-page file with headings, structured information, and images handled in a single request, with no extraction code from you.

## What CLD Can Do with PDFs

Once the document is in the conversation, you can ask for quite a range of work:

- **Pull out and condense the key points** — summarize the document, or extract the specific fields, figures, and clauses you name.
- **Answer targeted questions** about the content, including details sitting in tables and footnotes that plain text extraction tends to mangle.
- **Look at how the document is organized** — its sections, formatting, and cross-references — because the layout survives the trip.
- **Handle many pages at once**, holding the entire document in context in one request instead of feeding it chunk by chunk.
- **Read mixed pages as a whole**, where text, tables, charts, and photographs appear together, so a question whose answer spans a paragraph and its figure still works.

Your prompting habits from earlier lessons carry over unchanged. Be specific about the output you want, spell out process steps for complicated analysis, and name the structure — a table, particular JSON fields — when another piece of code will consume the result. For extraction, say exactly which fields you want and what to do when one is missing, such as returning null instead of guessing. That single instruction prevents the most common failure mode.

It is also worth pausing on how this changes the RAG picture from earlier in the course. If your document fits comfortably in context and you only have a handful of questions, sending the PDF directly is simpler and CLD sees everything: no chunking, no retrieval misses, layout intact. RAG still earns its complexity when your corpus is large, your questions are many, or per-query cost matters, because a whole PDF in every prompt bills its full token cost each time — though prompt caching, coming in Lesson 46, softens that when you query the same document repeatedly.

The combination to remember is PDFs plus citations, which you will meet next. Turn citations on for the document part and CLD's answer comes back pointing at the specific passages behind each claim. That moves document Q&A from "trust the summary" to "check the source," which is what research, legal, and compliance work actually requires. Native PDF reading gives you the understanding; citations give you the audit trail.

## Key takeaways

- PDFs go in as `"document"` parts with `format: "pdf"`, a required `name` (no extension), and raw bytes in `source`.
- Native reading preserves layout, tables, and embedded images that text extraction destroys.
- Summarization, extraction, Q&A, and structure analysis all work over multi-page, mixed-content documents in one request.
- Direct PDF prompting suits single documents and few questions; RAG suits large corpora and many queries.
- Pair PDFs with citations when answers need verifiable references to source passages.

---

[← Previous: Lesson 43 — Image support](../43-image-support/README.md) · [Module index](../../README.md) · [Next: Lesson 45 — Citations →](../45-citations/README.md)
