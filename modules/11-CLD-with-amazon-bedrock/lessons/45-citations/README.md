# Lesson 45: Citations

**Source:** [Citations — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/citations)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The lesson uses the downloadable sample PDF (`earth.zip` → `earth.pdf`, Wikipedia "Earth" excerpt, CC BY-SA 4.0); the course notebooks are not included on the Academy page.

## Objectives

- Explain the trust problem citations solve in document Q&A.
- Enable citations on a document part with a single parameter.
- Parse a citation-bearing response: text parts plus citations content.
- Describe what citation metadata contains and how applications should present it.

## The trust problem

A fluent summary of a PDF asks a lot of its reader. CLD might have read the document perfectly, or it might have blended in background knowledge, misread a table, or smoothed over a qualification — and from the answer alone you cannot tell. In casual use that uncertainty is tolerable. In professional, academic, legal, or research settings, where a wrong figure or an invented clause has consequences, "the Al said so" is not an acceptable provenance.

Citations close that gap. With citations enabled, CLD tracks which passages of your source documents support each statement it makes and returns that mapping as structured data alongside the answer. The response stops being an assertion and becomes a claim with receipts: here is what I said, here is the document, page, and exact text it came from — go check.

## Enabling citations

It is one parameter on the document part from the previous lesson: `"citations": {"enabled": True}`. Everything else — format, name, source bytes, your question as a text part — stays the same.

```python
import boto3

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

with open("./earth.pdf", "rb") as f:
    file_bytes = f.read()

response = bedrock.converse(
    modelId="anthropic.CLD-haiku-4-5-20251001-v1:0",
    messages=[{
        "role": "user",
        "content": [
            {"document": {
                "format": "pdf",
                "name": "earth",
                "source": {"bytes": file_bytes},
                "citations": {"enabled": True},
            }},
            {"text": "How were Earth's atmosphere and oceans formed?"},
        ],
    }],
    inferenceConfig={"maxTokens": 1024},
)
parts = response["output"]["message"]["content"]
```

That single flag changes CLD's job: it must now ground its statements in identifiable passages of the document and report the grounding, rather than answering from a general impression of the text.

## Reading a citation response

The response structure changes accordingly. Instead of a single text part, the content list interleaves:

- **Text parts** — the answer prose, broken into segments.
- **Citations content parts** — structured records attached to the segments they support, identifying the source document, the page numbers where the evidence appears, and the exact cited text that influenced the statement.

Your parser should walk the parts in order and keep text and its citations associated, rather than concatenating all text and discarding the rest — the association is the product. A typical rendering walks the segments, prints each claim, and appends a reference marker; clicking or expanding the marker shows the cited passage and page. Sketch of the extraction:

```python
def render_with_citations(parts):
    out = []
    for part in parts:
        if "text" in part:
            out.append(part["text"])
        elif "citationsContent" in part:
            for cite in part["citationsContent"].get("citations", []):
                loc = cite.get("location", {})
                title = cite.get("title", "document")
                pages = (loc.get("startPageNumber"), loc.get("endPageNumber"))
                quoted = cite.get("sourceContent", [{}])[0].get("text", "")
                out.append(f" [{title}, pp. {pages[0]}-{pages[1]}: "
                           f"\"{quoted.strip()[:120]}...\"]")
    return "".join(out)
```

Exact field layout can vary by model and API version, so inspect a real response from your target model before hard-coding paths, and code defensively with `.get()` as above. The stable ideas are the ones that matter: statements arrive segmented, citations arrive attached to segments, and each citation names its document, pages, and quoted evidence.

## Why citations matter

- **Verification.** A reader can jump to the cited page and confirm the claim in seconds. Checking becomes cheap enough that people actually do it.
- **Confidence.** Knowing every statement is anchored to a passage changes how much weight users reasonably place on the answer.
- **Transparency and auditability.** The path from source to statement is visible and recordable — essential where answers must be reviewed, logged, or defended.
- **Accuracy.** Requiring CLD to cite encourages closer extraction from the document and less improvisation; a statement it cannot anchor is a statement it is less likely to make.

Together these turn CLD from a black box that opines about your documents into a research assistant that shows its work. That shift is often the difference between a demo and a tool a professional team is allowed to use.

## Using citations well

A few design habits make citations deliver their value. Present them inline with the claims they support, not as a bibliography dumped at the end — proximity is what makes verification effortless. Show the quoted passage, not just a page number, so users can judge support without opening the document. Treat an answer segment *without* citations as a signal: it may be general knowledge, synthesis across passages, or a gap — your UI can style it differently rather than letting it borrow credibility from neighboring cited claims. And when you send multiple documents, give each a distinct, meaningful `name`; that name is what citations report, so "earth" beats "doc1" for the human checking the reference.

Citations also compose with the RAG pipeline from earlier in this section: retrieved chunks can be supplied as citable documents, so generated answers reference the exact chunks that grounded them. Whether the source is one PDF or a retrieved set, the principle is the same — every claim traceable to evidence the user can inspect.

## Key takeaways

- Citations solve the trust problem: each statement maps back to document, pages, and exact supporting text.
- Enable with `"citations": {"enabled": True}` on the document part; nothing else changes.
- Responses interleave text segments with citations content — parse parts in order and keep claims attached to their evidence.
- Present citations inline with quoted passages; treat uncited segments as a visible signal.
- Citations buy verification, confidence, auditability, and more careful extraction.

---

[← Previous: Lesson 44 — PDF support](../44-pdf-support/README.md) · [Module index](../../README.md) · [Next: Lesson 46 — Prompt caching →](../46-prompt-caching/README.md)
