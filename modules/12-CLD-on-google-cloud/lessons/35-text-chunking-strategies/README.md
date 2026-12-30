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

Before you start, grab `report.zip` from the Downloads section at the end of the lesson, unzip it, and put `report.md` next to your code. You'll chunk that report as you go.

Chunking is one of the most critical steps in your RAG pipeline, even though it looks like a preprocessing detail. How you break up documents shapes everything downstream. Choose poorly and you'll insert irrelevant context into your prompts — and your Al will give completely wrong answers with total confidence.

Here's why. Suppose your document has a medical research section and a software engineering section. The medical text happens to call a pathogen a "bug," while the engineering text talks about "infection vectors" in distributed systems. Now a user asks, "How many bugs did engineers fix this year?"

If your chunks are sloppy, that question can easily pull back the medical section, purely because it contains the word "bug" in a different sense. CLD then answers from the wrong evidence, and nothing downstream can rescue you — the prompt already holds the wrong material.

That's the core idea to carry through this lesson: retrieval can only return whole chunks, so a chunk is your unit of relevance. Mix two topics in one chunk and it's a mediocre match for questions about either. Split one idea across a boundary and neither half may look relevant on its own. Your goal is chunks that stay **semantically coherent** — each one about one thing, carrying enough of its own context, like a heading or a timeframe, to make sense when CLD reads it in isolation.

## Three Main Chunking Strategies

You have three main approaches to choose from, and each trades simplicity against quality differently:

- **Size-based:** divide your text into strings of roughly equal length
- **Structure-based:** split where your document already has joints — headers, paragraphs, sections
- **Semantic-based:** group related sentences by meaning, using NLP techniques

Let's take them one at a time.

## Size-Based Chunking

This is the most straightforward approach you can take. You simply cut your document into chunks of about the same character or word count. It's easy to implement, it never really fails, and it works reliably across just about any document type you throw at it.

The downsides are just as plain. Your cuts land wherever the count runs out, so words get sliced in two — one chunk ends with "signific" and the next begins "ant strides were made." Worse, a chunk may lose the section header that explained what it was about, leaving you with text that's hard to match and hard to interpret.

Your fix for this is **overlap**. You let each chunk repeat some characters from its neighbor, so material near a boundary appears intact in at least one chunk and headings are more likely to travel with their content. Overlap costs you a little storage and prompt space, and in return it buys back much of the context that blind slicing destroys.

Here's a basic character-based chunker with overlap:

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

You have two parameters here, and each has a failure mode. Make your chunks too large and you'll retrieve a lot of irrelevant text alongside the answer. Make them too small and each one lacks the surrounding sentences that disambiguate it. Get too generous with overlap and your results flood with near-duplicates. There's no universal setting — you'll tune these against your own documents and questions.

## Structure-Based Chunking

Now let's use the organization your documents already have. If you're working with markdown, you can split on headers. With other formats, you might split on paragraphs or whatever structural elements the format guarantees.

When you have real guarantees about structure, this works beautifully: your chunks match how the author organized the material, headings included. Here's the markdown version:

```python
import re

def split_by_heading(markdown_text):
    """One chunk per level-2 section; heading stays with its body."""
    parts = re.split(r"\n(?=## )", markdown_text)
    return [p.strip() for p in parts if p.strip()]
```

Notice the lookahead: it keeps each heading attached to the text it introduces — exactly the context a retrieved chunk needs.

The major limitation is the guarantee itself. Plenty of documents don't have consistent structure — plain text dumps, scanned PDFs, and user uploads often have no clear markers to split on, and your splitter quietly degrades into returning one giant chunk. So structure-based chunking is your cleanest option *when the structure is real*, and a liability when you're merely hoping it is.

Watch out for uneven sections, too. One heading might govern three pages. In practice you'll often combine approaches: split on headings first, then subdivide any section that's still too long with a size cap.

## Semantic-Based Chunking

This is the most sophisticated of the three. Instead of counting characters or trusting headers, you analyze meaning directly. Typically you'll:

- Break your text into sentences
- Use NLP techniques to measure how similar neighboring sentences are in meaning
- Group related sentences into coherent chunks, starting a new chunk where the topic shifts

Done well, your boundaries fall where a human editor would put them, and you get the highest-quality chunks of the three approaches.

You pay in complexity and compute: an NLP pipeline over every document, plus similarity thresholds that behave differently across domains. For most applications the simpler approaches work well enough. Reach for semantic chunking when documents are long, unstructured, and topically dense, and retrieval quality differentiates your product.

## Practical Implementation

Here's a sentence-based chunker that gives you a good middle ground. You group whole sentences, so you never cut mid-word, and you overlap by a sentence or two so boundary context survives — all without needing document structure or embeddings:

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

Splitting sentences with a regex isn't perfect — abbreviations and decimals will occasionally fool it — but the errors are benign. You get a boundary that's slightly early or late, not a mangled chunk.

## Choosing the Right Strategy

Your choice depends entirely on what you know about your corpus:

- **Consistent document structure** (markdown, well-formed HTML, templated reports): use structure-based chunking for the cleanest results, with a size cap for oversized sections
- **Mixed document types** or prose-heavy documents: sentence-based chunking is a dependable default
- **Code or technical content:** character-based chunking is most reliable, since sentence and heading assumptions break down
- **Unknown document formats:** character-based chunking with overlap is your safest bet

Finally, chunking is iterative, not a one-time decision. Start simple, index a sample, ask questions whose answers you know, inspect the chunks that come back, and refine. The "best" strategy is an empirical property of your data — chunking quality is measured, not assumed.

## Key takeaways

- Chunks are the unit of retrieval; incoherent chunks cap the quality of everything downstream.
- Size-based chunking is universal but cuts blindly — overlap restores boundary context.
- Structure-based chunking is cleanest when headings or paragraphs are guaranteed, and fragile when they are not.
- Semantic chunking produces the most coherent boundaries at the highest implementation and compute cost.
- Sentence-based chunking is a strong middle ground for prose.
- Start simple, test with real questions, and iterate — chunking quality is measured, not assumed.

---

**Previous:** [Lesson 34: Introducing Retrieval Augmented Generation](../34-introducing-rag/README.md) · **Next:** [Lesson 36: Text Embeddings](../36-text-embeddings/README.md) · [Back to Module 12 index](../../README.md)
