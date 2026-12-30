# Text Chunking Strategies

> **Source:** [Text chunking strategies on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/text-chunking-strategies) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> The lesson is notebook-based: it uses a chunking notebook (`001_chunking.ipynb`) and a sample fictional report (`report.md`) that the rest of this section searches. Place both alongside your `.env` file to follow along.

## Objectives

- Explain why chunking quality determines RAG quality: bad chunks mean irrelevant context and wrong answers.
- Implement size-based chunking with overlap and name its failure modes.
- Implement structure-based chunking for documents with reliable headings.
- Describe semantic-based chunking and why it is expensive.
- Implement sentence-based chunking as a practical middle ground.
- Choose a strategy based on what guarantees your documents actually give you.

## Why chunking is the critical step

Every later stage of a RAG pipeline works with the chunks you create here. Search can only rank chunks that exist; CLD can only read chunks that were retrieved. If a chunk mixes two unrelated topics, search may surface it for the wrong question. If a chunk is cut so that its key sentence loses its surrounding context, CLD receives a fragment that reads as though it means something it does not.

A concrete failure: suppose a report has one section on medical research and another on software engineering. A user asks how many bugs the engineers fixed this year. If chunking blurred the boundary between sections — or if a medical chunk happens to use the word "bug" for a pathogen — retrieval can hand CLD the medical passage, and CLD, doing its job faithfully, answers about the wrong subject entirely. The model did not fail; the chunking set it up to fail. This is why chunking deserves deliberate design rather than being treated as a preprocessing afterthought.

There are three main families of strategy, plus a practical hybrid. They differ in what they use as the cutting rule: raw size, document structure, or meaning.

## Size-based chunking

The simplest approach ignores content entirely and cuts the text into pieces of equal length. A 325-character document cut into three chunks yields pieces of roughly 108 characters each. Implementation is a few lines, and it works on absolutely anything — prose, logs, code, malformed text — because it asks nothing of the input.

The downsides are exactly what you would expect from cutting blind:

- Words and sentences get sliced in half at chunk boundaries.
- A chunk can lose the context that makes it interpretable — a pronoun whose referent is in the previous chunk, a number whose label is in the next.
- Headings can be separated from the content they introduce, so a retrieved chunk arrives without the label that says what it is about.

**Overlap** softens all three problems: each chunk repeats some characters from its neighbours, so boundary content appears whole in at least one chunk and every chunk carries a little surrounding context. The standard implementation slides a window across the text, advancing by `chunk_size - chunk_overlap` each step:

```python
def chunk_by_size(text, chunk_size=150, overlap=20):
    chunks = []
    start = 0
    while start < len(text):
        end = min(start + chunk_size, len(text))
        chunks.append(text[start:end])
        if end == len(text):
            break
        start = end - overlap
    return chunks
```

Two parameters control behaviour. `chunk_size` trades precision against context: smaller chunks are more targeted for search but carry less surrounding explanation; larger chunks give CLD more to work with but dilute relevance and cost more prompt tokens per retrieval. `overlap` trades index size (duplicated text) against boundary safety. Note the loop guard: without the explicit break at the end of the text, the overlap subtraction can make the window crawl or loop near the tail.

## Structure-based chunking

If your documents have reliable structure — Markdown headings, HTML sections, clearly delimited chapters — cut along that structure instead. Each chunk is then a complete, coherent section, which is the cleanest possible unit for both search and reading. For Markdown, splitting on level-two headings is a one-liner:

```python
import re

def chunk_by_heading(markdown_text):
    # Split before each "## " heading, keeping sections intact
    parts = re.split(r"\n(?=## )", markdown_text)
    return [p.strip() for p in parts if p.strip()]
```

When it applies, this produces the most meaningful chunks of any strategy: a retrieved chunk is a whole topic, with its heading attached, written by a human to stand together. The catch is the precondition. Structure-based chunking only works when you can *guarantee* the structure. Internal reports your company generates from a template qualify. Arbitrary PDFs, scraped web pages, and plain-text dumps usually do not — their "structure" may be inconsistent, missing, or an artefact of text extraction. A strategy that silently produces one giant chunk (because the expected headings were absent) is worse than a dumber strategy that always works.

A common refinement is to combine approaches: split by structure first, then subdivide any section that is still too large with a size- or sentence-based method, so no chunk exceeds your budget.

## Semantic-based chunking

The most sophisticated family cuts where the *meaning* changes. The text is first split into sentences; then, using natural-language-processing techniques (typically sentence embeddings, covered next lesson), consecutive sentences are compared for relatedness. Sentences that belong to the same topic are grouped into a chunk; a sharp drop in relatedness signals a topic boundary and starts a new chunk.

In principle this yields the most relevant chunks: boundaries fall where a human editor would put them, regardless of formatting. In practice it is computationally expensive — every sentence must be embedded and compared — and considerably more complex to implement and tune (what similarity threshold counts as a boundary?). It earns its keep when documents are unstructured, topically dense, and retrieval quality is worth real money. For many applications it is over-engineering.

## Sentence-based chunking: the middle ground

A pragmatic compromise is to chunk by sentences. Split the text into sentences with a regular expression, then group a fixed number of sentences per chunk, optionally overlapping by a sentence or two:

```python
import re

def chunk_by_sentences(text, per_chunk=5, overlap=1):
    sentences = [s.strip() for s in re.split(r"(?<=[.!?])\s+", text) if s.strip()]
    chunks = []
    step = max(per_chunk - overlap, 1)
    for start in range(0, len(sentences), step):
        group = sentences[start:start + per_chunk]
        if group:
            chunks.append(" ".join(group))
        if start + per_chunk >= len(sentences):
            break
    return chunks
```

Chunks never cut a word or sentence in half, which removes the ugliest size-based artefacts, and grouping several sentences preserves a reasonable amount of local context. The regex splitter is naive — abbreviations like "Dr." or decimal numbers can cause false splits — but for typical prose the results are good enough, and the method needs no document structure and no ML machinery. Sentence overlap plays the same boundary-insurance role as character overlap in size-based chunking.

## Choosing a strategy

Decide from your documents, not from fashion:

- **You control the formatting** (internal reports, templated Markdown, structured docs): structure-based chunking gives the best chunks. Add a size cap with fallback subdivision for oversized sections.
- **Ordinary prose without guarantees:** sentence-based chunking is a solid default — clean boundaries, simple implementation, no dependencies.
- **Anything at all, including code and messy text:** size-based chunking with overlap is the reliable fallback. It is the production workhorse precisely because it never breaks: results are rarely perfect, but they are consistently reasonable on every input type.
- **Unstructured, high-value corpora where retrieval quality dominates:** consider semantic chunking, accepting its compute cost and tuning burden.

There is no single best strategy. The choice is a trade-off between implementation complexity and chunk quality, mediated by what your documents guarantee. A sensible path is to start with size- or sentence-based chunking, measure retrieval quality on real questions, and only invest in structure- or semantic-based methods if the measurements say chunk boundaries are your problem.

## Key takeaways

- Chunking quality caps the whole RAG system: poor chunks retrieve irrelevant context and produce confidently wrong answers.
- Size-based chunking is universal and simple but cuts words and context; overlap repairs boundary damage.
- Structure-based chunking gives the cleanest chunks when document structure is guaranteed, and fails silently when it is not.
- Semantic chunking cuts at topic boundaries using sentence relatedness; best relevance, highest cost and complexity.
- Sentence-based chunking is the practical middle ground for prose: whole sentences, grouped with optional overlap.
- Choose by document guarantees and measured retrieval quality, not by sophistication for its own sake.

---

**Previous:** [Lesson 32: Introducing Retrieval Augmented Generation](../32-introducing-retrieval-augmented-generation/README.md) · **Next:** [Lesson 34: Text embeddings](../34-text-embeddings/README.md) · [Back to module overview](../../README.md)
