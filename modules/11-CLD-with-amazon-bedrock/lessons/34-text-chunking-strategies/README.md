# Lesson 34: Text chunking strategies

**Source:** [Text chunking strategies — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/text-chunking-strategies)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The lesson provides a downloadable sample report (`report.zip`, containing `report.md`) used by the examples in this section; the course notebooks are not included on the Academy page.

## Objectives

- Explain why chunking quality determines RAG answer quality.
- Compare size-based, structure-based, and semantic-based chunking.
- Implement character, sentence, and section chunkers, including overlap.
- Choose a strategy based on how much you can trust your documents' formatting.

## Why chunking is the critical step

Chunking decides what units of text your search can ever return. If a chunk mixes two unrelated topics, retrieval may surface it for the wrong question and CLD will reason from irrelevant evidence. If a chunk is sliced so that a fact is separated from the sentence that gives it meaning, retrieval may return a fragment nobody can interpret. Either way the failure happens before CLD sees anything, and no prompt wording repairs it.

Consider a document with a medical-research section and a software-engineering section. Ask how many bugs engineers fixed this year. If chunk boundaries are careless, the medical section — which happens to use the word "bug" about a pathogen, while the engineering section talks about "infection vectors" in some other sense — can be retrieved instead of the engineering content. CLD then answers a software question from medical text, confidently and wrongly. The goal of chunking is chunks that are *semantically coherent*: each one about one thing, carrying enough surrounding context to be understood on its own when retrieved.

## The three families of strategy

| Strategy | How it splits | Strength | Weakness |
| --- | --- | --- | --- |
| Size-based | Equal-length pieces (characters, words, tokens) | Works on anything; simple and predictable | Cuts mid-word and mid-thought; loses context at boundaries |
| Structure-based | Document structure: headers, paragraphs, sections | Chunks match the author's own organization | Needs formatting you can rely on |
| Semantic-based | Groups of related sentences, using NLP/embeddings | Most coherent chunks | Most expensive and complex to build |

Semantic chunking is the aspirational option — measure where meaning actually shifts and cut there — but it costs computation and complexity on every document. The lesson focuses on the first two families, which cover most real systems.

## Size-based chunking

The straightforward approach: walk through the text taking fixed-size slices, say 150 characters at a time. It never fails, never depends on formatting, and produces uniform chunks that behave predictably in an index. Its defects are equally predictable. A 325-character document cut into three ~108-character pieces will slice words in half ("signific" / "ant"), sever sentences, and separate a claim from the qualifier that followed it. Retrieved chunks read like torn pages.

### Overlap as the patch

The standard repair is overlap: each chunk repeats some characters from its neighbor, so content near a boundary appears whole in at least one chunk, and every chunk carries a little of its surrounding context. You pay for this with duplication — more chunks, more storage, slightly more prompt tokens when overlapping chunks are both retrieved — but the trade is usually worth it. A common starting point is overlap around 10–20% of chunk size, tuned from there.

My own implementation of the same idea:

```python
def chunk_by_characters(text, size=800, overlap=120):
    """Fixed-size slices with a sliding window that steps back by `overlap`."""
    if overlap >= size:
        raise ValueError("overlap must be smaller than size")
    chunks, start = [], 0
    while start < len(text):
        end = min(start + size, len(text))
        chunks.append(text[start:end])
        if end == len(text):
            break
        start = end - overlap
    return chunks
```

Note the guard: if overlap met or exceeded size, the window would never advance. Real chunk sizes are typically hundreds to a few thousand characters, not the tiny values used to illustrate the mechanics.

## Sentence-based chunking

A middle path for prose: split the text into sentences first, then group a fixed number of sentences per chunk, again with overlap (typically one sentence repeated). Boundaries now fall between complete thoughts, so chunks read cleanly and rarely strand a fact from its context.

```python
import re

def chunk_by_sentences(text, per_chunk=6, overlap=1):
    sentences = [s.strip() for s in re.split(r"(?<=[.!?])\s+", text) if s.strip()]
    step = per_chunk - overlap
    return [
        " ".join(sentences[i:i + per_chunk])
        for i in range(0, len(sentences), step)
    ]
```

The weakness is the sentence splitter itself. A regex on terminal punctuation handles ordinary prose well and mangles text that uses periods for other purposes: abbreviations ("Dr. Smith"), decimals ("3.5 million"), version numbers, code, file paths, and URLs. For technical documents and code, sentence chunking can produce worse boundaries than naive character slicing. A production system would use a proper sentence tokenizer, but the trade-off remains: the smarter the boundary detection, the more assumptions it makes about your text.

## Structure-based chunking

When documents have consistent formatting — Markdown with headers, HTML with heading tags, reports with numbered sections — split where the author already split. Each chunk is one section, which is exactly the unit a human would point to when answering a question. For the sample report, splitting on level-2 Markdown headers yields chunks like the medical-research section and the software-engineering section as clean, separate units, and the earlier "bug" mix-up cannot happen because the two topics never share a chunk.

```python
import re

def chunk_by_section(markdown_text):
    # Split before each "## " header, keeping the header with its section.
    parts = re.split(r"(?m)(?=^## )", markdown_text)
    return [p.strip() for p in parts if p.strip()]
```

Two practical refinements beyond the bare split: keep the header text inside the chunk (it is often the most search-relevant line in the section), and cap chunk size — a single section can run to many pages, in which case sub-split long sections with a size- or sentence-based pass. Structure-based chunking fails when its precondition fails: plain text with no markers, PDFs whose extraction scrambled headings, or documents from many authors with inconsistent conventions. If you cannot guarantee the structure, you cannot rely on the split.

## Choosing a strategy

- **Character-based** is the reliable fallback. For user-uploaded documents with no formatting guarantees, it is the safest default.
- **Sentence-based** balances coherence and generality for prose-heavy collections.
- **Section-based** gives the best chunks when — and only when — document structure is consistent, as with internal wikis, manuals, and Markdown corpora.
- **Semantic-based** is worth its cost when retrieval quality is the product and simpler strategies measurably fall short.

Chunk size itself is a tuning knob with pressure from both sides. Smaller chunks retrieve precisely but risk missing context; larger chunks carry context but dilute relevance and consume prompt budget. Overlap softens the small-chunk risk at some duplication cost.

Finally, treat chunking as iterative. Start with the simplest strategy your documents support, run real questions through the pipeline, inspect which chunks come back for questions that fail, and adjust — strategy, size, overlap — based on evidence. Chunking is rarely right the first time; it is right after you have watched it fail on your own material.

## Key takeaways

- Chunking caps RAG quality: incoherent or context-stripped chunks produce wrong answers no prompt can fix.
- Size-based chunking works everywhere but cuts mid-thought; overlap restores boundary context at a duplication cost.
- Sentence-based chunking suits prose and struggles with code, abbreviations, and numbers.
- Structure-based chunking is best when formatting is guaranteed; keep headers inside chunks and sub-split oversized sections.
- Start simple, test with real questions, and iterate on evidence.

---

[← Previous: Lesson 33 — Introducing RAG](../33-introducing-retrieval-augmented-generation/README.md) · [Module index](../../README.md) · [Next: Lesson 35 — Text embeddings →](../35-text-embeddings/README.md)
