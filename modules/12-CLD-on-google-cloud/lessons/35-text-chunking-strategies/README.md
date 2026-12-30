# Lesson 35: Text Chunking Strategies

> **Source:** [Text chunking strategies — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/text-chunking-strategies)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text. The lesson provides a sample `report.md` download to experiment with; any long markdown document works for the exercises below.

## Objectives

By the end of this lesson you should be able to:

- Explain why chunk boundaries determine retrieval quality downstream.
- Compare size-based, structure-based, and semantic-based chunking.
- Implement character chunking with overlap, section chunking, and sentence chunking.
- Choose a strategy based on how predictable your documents are.

## Why chunking is the load-bearing step

Chunking looks like a preprocessing detail, but it quietly decides what your RAG system can ever find. Retrieval can only return whole chunks, so a chunk is the unit of relevance: if a chunk mixes two topics, it is a mediocre match for questions about either; if it splits one idea across a boundary, neither half may look relevant on its own.

Consider a report containing both a medical-research section and a software-engineering section, where the medical text happens to call a pathogen a "bug" and the engineering text talks about "infection vectors" in distributed systems. A user asking how many bugs the engineers fixed needs the engineering chunk — but a careless chunker, or a naive keyword match, can easily surface the medical one. The model then answers confidently from the wrong section. Nothing downstream can rescue that: the prompt contains the wrong evidence.

The goal, then, is chunks that are **semantically coherent** — each one about one thing, carrying enough of its own context (a heading, a subject, a timeframe) to make sense when read in isolation inside a prompt.

## The three families

- **Size-based:** cut text into pieces of roughly equal length.
- **Structure-based:** cut where the document itself has joints — headings, paragraphs, sections.
- **Semantic-based:** group sentences by meaning using NLP similarity.

Each trades simplicity against quality differently.

## Size-based chunking, and why overlap exists

The simplest scheme slices the text every N characters. It never fails, works on any input, and is trivial to implement. Its flaws are equally plain: boundaries land mid-word and mid-sentence, and a chunk may lose the heading that explained what it was about. A chunk beginning "…ant strides were made" is hard to match and hard to interpret.

The standard repair is **overlap**: each chunk repeats some characters from its neighbor, so material near a boundary appears intact in at least one chunk and headings are more likely to travel with their content. Overlap costs a little storage and prompt space; it buys back much of the context that blind slicing destroys.

```python
def split_by_chars(text, size=800, overlap=120):
    """Fixed-width chunks; each step backtracks by `overlap` chars."""
    chunks = []
    start = 0
    while start < len(text):
        end = min(start + size, len(text))
        chunks.append(text[start:end])
        if end == len(text):
            break
        start = end - overlap
    return chunks
```

Two parameters, two failure modes. Chunks that are too large retrieve a lot of irrelevant text alongside the answer; too small, and each chunk lacks the surrounding sentences that disambiguate it. Overlap that is too generous floods results with near-duplicates. There is no universal setting — you tune against your own documents and questions.

## Structure-based chunking

When documents have reliable structure, use it. A markdown report already knows where its sections begin; splitting on headings yields chunks that match how the author organized the material, headings included.

```python
import re

def split_by_heading(markdown_text):
    """One chunk per level-2 section; heading stays with its body."""
    parts = re.split(r"\n(?=## )", markdown_text)
    return [p.strip() for p in parts if p.strip()]
```

Note the lookahead: the heading remains attached to the text it introduces, which is exactly the context a retrieved chunk needs. The same idea applies to paragraphs, list items, or HTML elements — whatever joints your format guarantees.

The limitation is the guarantee itself. Plain-text dumps, scanned PDFs, and user uploads often have no consistent markers, and a structure-based splitter degrades to returning one giant chunk. Structure-based chunking is the best option *when the structure is real*; it is a liability when you merely hope it is.

Sections can also be uneven — one heading might govern three pages. In practice, structure-based splitting is often combined with a size cap: split on headings first, then subdivide any section that is still too long.

## Semantic-based chunking

The most sophisticated family measures meaning directly: split the text into sentences, embed or otherwise compare them, and group adjacent sentences that are about the same thing, starting a new chunk where the topic shifts. Done well, boundaries fall where a human editor would put them.

The price is complexity and compute — you are running an NLP pipeline over every document before indexing even begins, and tuning similarity thresholds that behave differently across domains. For most applications the simpler strategies get you nearly all of the quality; semantic chunking is worth its cost when documents are long, unstructured, and topically dense, and when retrieval quality is the product's main differentiator.

## A practical middle ground: sentence chunking

Grouping whole sentences avoids mid-word cuts without needing document structure or embeddings. Split into sentences, pack a fixed number per chunk, and overlap by a sentence or two so boundary context survives:

```python
import re

def split_by_sentences(text, per_chunk=6, overlap=1):
    sentences = re.split(r"(?<=[.!?])\s+", text)
    chunks, i = [], 0
    step = max(per_chunk - overlap, 1)
    while i < len(sentences):
        chunks.append(" ".join(sentences[i:i + per_chunk]))
        i += step
    return chunks
```

Sentence splitting with a regex is imperfect — abbreviations and decimals will occasionally fool it — but the errors are benign: a slightly early or late boundary, not a mangled chunk.

## Choosing, then iterating

Match the strategy to what you know about the corpus:

- **Consistent structure** (markdown, well-formed HTML, templated reports): structure-based, with a size cap for oversized sections.
- **Mixed or prose-heavy documents:** sentence-based chunking is a dependable default.
- **Code and dense technical text:** character-based slicing is the most predictable, since sentence and heading assumptions break down.
- **Completely unknown formats:** character-based with overlap is the safe floor.

Finally, treat chunking as an experiment, not a decision you make once. Index a sample, ask questions whose answers you know, inspect which chunks come back, and adjust size, overlap, or strategy. The best chunking strategy is an empirical property of your data, not a property of the algorithm.

## Key takeaways

- Chunks are the unit of retrieval; incoherent chunks cap the quality of everything downstream.
- Size-based chunking is universal but cuts blindly — overlap restores boundary context.
- Structure-based chunking is cleanest when headings or paragraphs are guaranteed, and fragile when they are not.
- Semantic chunking produces the most coherent boundaries at the highest implementation and compute cost.
- Sentence-based chunking is a strong middle ground for prose.
- Start simple, test with real questions, and iterate — chunking quality is measured, not assumed.

---

**Previous:** [Lesson 34: Introducing Retrieval Augmented Generation](../34-introducing-rag/README.md) · **Next:** [Lesson 36: Text Embeddings](../36-text-embeddings/README.md) · [Back to Module 12 index](../../README.md)
