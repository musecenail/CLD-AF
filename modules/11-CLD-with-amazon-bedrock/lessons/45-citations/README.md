# Lesson 45: Citations

**Source:** [Citations — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/citations)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The lesson uses the downloadable sample PDF (`earth.zip` → `earth.pdf`, Wikipedia "Earth" excerpt, CC BY-SA 4.0); the course notebooks are not included on the Academy page.

## Objectives

- Explain the trust problem citations solve in document Q&A.
- Enable citations on a document part with a single parameter.
- Parse a citation-bearing response: text parts plus citations content.
- Describe what citation metadata contains and how applications should present it.

When you ask CLD about a PDF, you run into a trust problem pretty quickly. The answer reads fluently, but you cannot tell from the prose alone whether CLD read the document carefully, blended in background knowledge, misread a table, or smoothed over an important qualification. For casual use you might shrug that off. In professional, academic, legal, or research work — where a wrong figure or an invented clause has real consequences — "the Al said so" is not provenance anyone should accept.

Citations are how you fix that. Turn them on and CLD keeps track of which passages support each statement, then returns that mapping as structured data alongside the answer. Your response stops being a bare assertion and becomes a claim with receipts: here is what was said, here is the document, page, and exact text behind it, and you can go check for yourself.

If you have not already, download `earth.zip` from the Downloads section at the end of the lesson, unzip it, and place `earth.pdf` in the same folder as your code.

## Enabling Citations

You do not need a new request shape for this. Take the document part from the previous lesson and add one parameter to it:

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
                "citations": {"enabled": True},
            }},
            {"text": "How were Earth's atmosphere and oceans formed?"},
        ],
    }],
    inferenceConfig={"maxTokens": 1024},
)

parts = response["output"]["message"]["content"]
```

The only new piece is `"citations": {"enabled": True}` inside the document dictionary. Everything else — format, name, source bytes, your question as a text part — stays exactly as it was. But that one flag changes CLD's job: instead of answering from a general impression of the text, it now has to ground its statements in identifiable passages and report that grounding back to you.

## Understanding Citation Responses

Expect the response to look different once citations are on. Rather than a single block of text, the content list interleaves two kinds of parts:

- **Text parts** — the answer prose, broken into segments.
- **Citations content parts** — structured records attached to the segments they support, naming the source document, the page numbers where the evidence sits, and the exact cited text behind the statement.

As you write your parser, walk the parts in order and keep each piece of text associated with its citations. Do not just concatenate all the text and throw the rest away — that association is the whole product. A typical display prints each claim, appends a reference marker, and lets the reader expand the marker to see the quoted passage and its page. Here is a sketch of the extraction:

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

One caution before you hard-code those field paths: the exact layout can vary by model and API version. Print a real response from the model you plan to ship with, inspect it, and code defensively with `.get()` as above. The stable ideas are what matter — statements arrive segmented, citations arrive attached to those segments, and each citation names its document, its pages, and its quoted evidence.

## Why Citations Matter

You get several benefits at once when answers carry their sources:

- **Verification** — your reader can jump to the cited page and confirm a claim in seconds. Checking becomes cheap enough that people actually do it.
- **Confidence** — knowing every statement is anchored to a passage changes how much weight users can reasonably place on the answer.
- **Transparency** — the path from source to statement stays visible and recordable, which is essential when answers must be reviewed, logged, or defended.
- **Accuracy** — asking CLD to cite encourages closer extraction from the document and less improvisation; a statement it cannot anchor is one it is less likely to make.

That is why this matters most in professional, academic, and research settings, where accuracy and attribution are not optional. Instead of treating CLD as a black box that opines about your documents, you get a research assistant that shows its work — often the difference between a demo and a tool a professional team is allowed to use.

A few habits help you get full value from this. Show citations inline, next to the claims they support, rather than dumping a bibliography at the end; proximity is what makes verification effortless. Display the quoted passage, not just a page number, so readers can judge the support without opening the document. Treat a segment *without* citations as a signal worth surfacing — it may be general knowledge, synthesis across passages, or a gap — and consider styling it differently so it does not borrow credibility from neighboring cited claims. And when you send multiple documents, give each a distinct, meaningful `name`, because that name is what citations report back: "earth" helps the human checking the reference far more than "doc1" does.

Citations also compose nicely with the RAG pipeline from earlier in this section. You can supply retrieved chunks as citable documents, so the generated answer points at the exact chunks that grounded it. Whether your source is one PDF or a retrieved set, the principle is the same: every claim traceable to evidence your user can inspect.

## Key takeaways

- Citations solve the trust problem: each statement maps back to document, pages, and exact supporting text.
- Enable with `"citations": {"enabled": True}` on the document part; nothing else changes.
- Responses interleave text segments with citations content — parse parts in order and keep claims attached to their evidence.
- Present citations inline with quoted passages; treat uncited segments as a visible signal.
- Citations buy verification, confidence, auditability, and more careful extraction.

---

[← Previous: Lesson 44 — PDF support](../44-pdf-support/README.md) · [Module index](../../README.md) · [Next: Lesson 46 — Prompt caching →](../46-prompt-caching/README.md)
