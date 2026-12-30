# Lesson 34: Text chunking strategies

**Source:** [Text chunking strategies — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/text-chunking-strategies)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The lesson provides a downloadable sample report (`report.zip`, containing `report.md`) used by the examples in this section; the course notebooks are not included on the Academy page.

## Objectives

- Explain why chunking quality determines RAG answer quality.
- Compare size-based, structure-based, and semantic-based chunking.
- Implement character, sentence, and section chunkers, including overlap.
- Choose a strategy based on how much you can trust your documents' formatting.

Before you start, grab `report.zip` from Downloads at the end of the lesson, unzip it, and put `report.md` beside your code. The course notebooks aren't on the Academy page, so you'll write the functions below yourself.

Let's start with why this step matters so much. In a retrieval-augmented generation (RAG) pipeline, chunking decides what units of text your search can ever hand back. Cut badly and irrelevant passages land in your prompts, so CLD can reason to a confidently wrong answer from evidence that never belonged there — a failure no prompt wording repairs, because it happens before CLD sees anything.

Picture a report with medical-research and software-engineering sections. You ask how many bugs the engineers fixed this year, but careless boundaries retrieve the medical section — it uses "bug" for a pathogen, while engineering talks about "infection vectors" differently. Now CLD answers a software question from medical text. You want chunks that hold together semantically: each about one thing, with enough context to make sense alone once retrieved. A chunk mixing topics, or separating a fact from the sentence explaining it, fails you either way.

## Three Main Chunking Strategies

You have three main ways to divide a document:

- **Size-based:** you cut the text into pieces of roughly equal length.
- **Structure-based:** you split where the document itself is divided — headers, paragraphs, sections.
- **Semantic-based:** you group related sentences or sections using NLP techniques, cutting where the meaning actually shifts.

| Strategy | How you split | Strength | Weakness |
| --- | --- | --- | --- |
| Size-based | Equal-length pieces (characters, words, tokens) | Works on anything; simple and predictable | Cuts mid-word and mid-thought; loses context at boundaries |
| Structure-based | Document structure: headers, paragraphs, sections | Chunks match the author's own organization | Needs formatting you can rely on |
| Semantic-based | Groups of related sentences, using NLP/embeddings | Most coherent chunks | Most expensive and complex to build |

Semantic chunking is aspirational, but you pay in computation and complexity on every document. You'll focus here on the first two families, which cover most real systems.

## Size-Based Chunking

Let's start with the simplest approach: you walk through the document taking fixed-size character or word slices. You never depend on formatting, and you get uniform chunks that behave predictably in your index.

The downside is equally predictable. Cut a 325-character document into three ~108-character pieces and you'll slice words in half ("signific" / "ant"), sever sentences, and separate a claim from its qualifier. Related content lands in different chunks, and each piece reads like a torn page.

## Adding Overlap

You can patch most of that with overlap: each chunk repeats some characters from its neighbor, so boundary content appears whole in at least one chunk and every chunk carries some surrounding context — including section headers near a boundary.

You pay in duplication: more chunks, more storage, slightly more prompt tokens if overlapping chunks are both retrieved. Usually the trade is worth it. Start with overlap around 10–20% of chunk size and tune from what you retrieve.

## Structure-Based Chunking

Now suppose your documents are consistently formatted — Markdown headers, HTML heading tags, numbered report sections. Split where the author already split, and each chunk is one section: the unit you'd point to when answering a question. Split the sample report on level-2 headers and medical research and software engineering become clean, separate chunks; the "bug" mix-up can't happen because they never share one.

The catch is the precondition: you need structure guarantees. Plain text, PDFs with scrambled heading extraction, or many authors with inconsistent conventions will break your split. If you can't guarantee structure, you can't rely on it.

Add two refinements: keep the header inside the chunk (often its most search-relevant line), and cap size — sub-split page-long sections with a size- or sentence-based pass.

## Implementation Examples

Let's turn each idea into a function: character-based, sentence-based, and section-based.

### Character-Based Chunking

Here's a sliding-window version with overlap. Note the guard — if overlap met or exceeded size, the window would never advance. Diagram sizes only illustrate mechanics; you'll use hundreds to a few thousand characters in practice.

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

### Sentence-Based Chunking

For prose, split into sentences first, then group a fixed number per chunk, repeating one as overlap. Boundaries fall between complete thoughts, so chunks read cleanly.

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

Watch the splitter — it's the weak point. A regex on terminal punctuation handles ordinary prose, then mangles abbreviations ("Dr. Smith"), decimals ("3.5 million"), version numbers, code, file paths, and URLs. On technical text you can get worse boundaries than naive slicing. A proper sentence tokenizer helps in production, but smarter detection still means more assumptions about your text.

### Section-Based Chunking

Finally, split before each level-2 header so it stays with its section:

```python
import re

def chunk_by_section(markdown_text):
    # Split before each "## " header, keeping the header with its section.
    parts = re.split(r"(?m)(?=^## )", markdown_text)
    return [p.strip() for p in parts if p.strip()]
```

## Choosing the Right Strategy

Which one should you pick? It depends entirely on what you can assume about your documents:

- **Character-based** is your reliable fallback. For user-uploaded documents with no formatting guarantees, it's the safest default you have.
- **Sentence-based** gives you a good balance of context and meaning for prose-heavy collections.
- **Section-based** produces your best chunks when — and only when — structure is consistent, as with internal wikis, manuals, and Markdown corpora.
- **Semantic-based** earns its cost when retrieval quality is the product and simpler strategies measurably fall short.

Chunk size itself has pressure from both sides: smaller chunks retrieve precisely but risk missing context; larger ones carry context but dilute relevance and eat prompt budget. Overlap softens the small-chunk risk.

Treat this as iterative. Start with the simplest strategy your documents support, run real questions, inspect what comes back for failures, and adjust strategy, size, and overlap on that evidence. You get chunking right after watching it fail on your own material.

## Downloads

- **Sample report (`report.zip`)** — contains `report.md`, the fictional report this section searches. Unzip it and keep `report.md` in the same folder as your code.

## Key takeaways

- Chunking caps RAG quality: incoherent or context-stripped chunks produce wrong answers no prompt can fix.
- Size-based chunking works everywhere but cuts mid-thought; overlap restores boundary context at a duplication cost.
- Sentence-based chunking suits prose and struggles with code, abbreviations, and numbers.
- Structure-based chunking is best when formatting is guaranteed; keep headers inside chunks and sub-split oversized sections.
- Start simple, test with real questions, and iterate on evidence.

---

[← Previous: Lesson 33 — Introducing RAG](../33-introducing-retrieval-augmented-generation/README.md) · [Module index](../../README.md) · [Next: Lesson 35 — Text embeddings →](../35-text-embeddings/README.md)
