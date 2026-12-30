# Text Chunking Strategies

> **Source:** [Text chunking strategies on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/text-chunking-strategies) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.
> The lesson is notebook-based: download `notebooks.zip` and `report.zip` from the Downloads section at the end of the lesson, unzip them, and put `001_chunking.ipynb` and `report.md` in the same folder as your `.env` file. The fictional report is the document the rest of this section searches.

## Objectives

- Explain why chunking quality determines RAG quality: bad chunks mean irrelevant context and wrong answers.
- Implement size-based chunking with overlap and name its failure modes.
- Implement structure-based chunking for documents with reliable headings.
- Describe semantic-based chunking and why it is expensive.
- Implement sentence-based chunking as a practical middle ground.
- Choose a strategy based on what guarantees your documents actually give you.

Text chunking is one of the most critical steps in building a RAG (Retrieval Augmented Generation) pipeline. How you break up your documents directly impacts the quality of your entire system. If you choose a poor chunking strategy, irrelevant context can end up inserted into your prompts, causing your Al to give completely wrong answers.

Consider this example: you have a document with sections on medical research and software engineering. If you chunk poorly, a user asking "How many bugs did engineers fix this year?" might get information about medical research instead of software engineering, simply because the medical section happened to contain the word "bug" in a different context — a pathogen the researchers had never seen before, say, rather than a software defect.

Every later stage of your pipeline works with the chunks you create here. Your search can only rank chunks that exist, and CLD can only read chunks you retrieved. If a chunk mixes two unrelated topics, your search may surface it for the wrong question. If you cut a chunk so its key sentence loses its surrounding context, CLD receives a fragment that reads as though it means something it doesn't. The model hasn't failed in those cases — your chunking set it up to fail.

This is why choosing the right chunking strategy matters so much. Let's explore three main approaches, plus a practical middle ground.

## Size-Based Chunking

Size-based chunking is the simplest approach — you divide your text into strings of equal length. If you have a 325-character document, you might split it into three chunks of roughly 108 characters each.

This method is easy to implement and works with any type of document, because it asks nothing of the input: prose, logs, code, malformed text, it all gets cut the same way. But it has clear downsides:

- Words get cut off mid-sentence — a chunk can end with "signific" and the next one start with "ant."
- Chunks lose important context from surrounding text. A pronoun's referent might be in the previous chunk, or a number's label in the next one.
- Section headers might be separated from their content, so a retrieved chunk arrives without the label that says what it's about.

To address these issues, you can add overlap between chunks. This means each chunk includes some characters from the neighboring chunks, providing better context and ensuring complete words and sentences appear whole in at least one chunk.

Here's a basic implementation:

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

Two parameters control the behavior. `chunk_size` trades precision against context: smaller chunks are more targeted for search but carry less surrounding explanation, while larger chunks give CLD more to work with but dilute relevance and cost more prompt tokens per retrieval. `overlap` trades index size — you're duplicating text — against boundary safety. Note the explicit break when you reach the end of the text; without it, subtracting the overlap can make your window crawl or loop near the tail.

## Structure-Based Chunking

Structure-based chunking divides text based on the document's natural structure — headers, paragraphs, and sections. This works great when you have well-formatted documents like Markdown files.

For a Markdown document, you can split on header markers:

```python
import re

def chunk_by_heading(markdown_text):
    # Split before each "## " heading, keeping sections intact
    parts = re.split(r"\n(?=## )", markdown_text)
    return [p.strip() for p in parts if p.strip()]
```

This approach gives you the cleanest, most meaningful chunks because each one represents a complete section — a whole topic, with its heading attached, written by a human to stand together. However, it only works when you have guarantees about your document structure. Many real-world documents are plain text or PDFs without clear structural markers, and their apparent structure may be inconsistent, missing, or an artifact of text extraction. A strategy that silently produces one giant chunk because the headings you expected weren't there is worse than a dumber strategy that always works.

A common refinement is to combine approaches: you split by structure first, then subdivide any section that's still too large with a size- or sentence-based method, so no chunk exceeds your budget.

## Semantic-Based Chunking

Semantic-based chunking is the most sophisticated approach. You divide text into sentences, then use natural language processing to determine how related consecutive sentences are. You build chunks from groups of related sentences, starting a new chunk where the relatedness drops sharply — where the topic changes.

In principle, this gives you the most relevant chunks: your boundaries fall where a human editor would put them, regardless of formatting. This method is computationally expensive, though — every sentence has to be embedded and compared — and it produces its results at the cost of complexity. It requires understanding the meaning of individual sentences, choosing a similarity threshold that counts as a boundary, and tuning that threshold, so it's more complex to implement than the other strategies. It earns its keep when your documents are unstructured and topically dense and retrieval quality is worth real money. For many applications, it's over-engineering.

## Sentence-Based Chunking

A practical middle ground is chunking by sentences. You split the text into individual sentences using regular expressions, then group them into chunks with optional overlap:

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

Your chunks never cut a word or sentence in half, which removes the ugliest size-based artifacts, and grouping several sentences preserves a reasonable amount of local context. The regex splitter is naive — abbreviations like "Dr." or decimal numbers can cause false splits — but for typical prose the results are good enough, and you need no document structure and no ML machinery. Sentence overlap plays the same boundary-insurance role as character overlap in size-based chunking.

## Choosing Your Strategy

Your choice depends entirely on your use case and document guarantees:

- **Structure-based**: Best results when you control document formatting (like internal company reports). Add a size cap with fallback subdivision for oversized sections.
- **Sentence-based**: Good middle ground for most text documents — clean boundaries, simple implementation, no dependencies.
- **Size-based**: Most reliable fallback that works with any content type, including code.
- **Semantic-based**: Worth considering when your corpus is unstructured and high-value and retrieval quality dominates, and you're willing to accept the compute cost and tuning burden.

Size-based chunking with overlap is often the go-to choice in production because it's simple, reliable, and works with any document type. While it may not give perfect results, it consistently produces reasonable chunks that won't break your pipeline.

A sensible path is to start with size- or sentence-based chunking, measure your retrieval quality on real questions, and only invest in structure- or semantic-based methods if the measurements tell you chunk boundaries are your problem.

Remember: there's no single "best" chunking strategy. The right approach depends on your specific documents, use cases, and the trade-offs you're willing to make between implementation complexity and chunk quality.

## Key takeaways

- Chunking quality caps your whole RAG system: poor chunks retrieve irrelevant context and produce confidently wrong answers.
- Size-based chunking is universal and simple, but it cuts words and context; you repair boundary damage with overlap.
- Structure-based chunking gives you the cleanest chunks when document structure is guaranteed, and fails silently when it isn't.
- Semantic chunking cuts at topic boundaries using sentence relatedness — best relevance, highest cost and complexity.
- Sentence-based chunking is your practical middle ground for prose: whole sentences, grouped with optional overlap.
- Choose by document guarantees and measured retrieval quality, not by sophistication for its own sake.

---

**Previous:** [Lesson 32: Introducing Retrieval Augmented Generation](../32-introducing-retrieval-augmented-generation/README.md) · **Next:** [Lesson 34: Text embeddings](../34-text-embeddings/README.md) · [Back to module overview](../../README.md)
