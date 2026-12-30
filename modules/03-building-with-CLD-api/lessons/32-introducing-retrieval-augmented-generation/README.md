# Introducing Retrieval Augmented Generation

> **Source:** [Introducing Retrieval Augmented Generation on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/introducing-retrieval-augmented-generation) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain the problem RAG solves: documents too large, too numerous, or too private to hand to CLD whole.
- Compare the two basic strategies for answering questions about a document — include everything in the prompt, or retrieve only the relevant pieces.
- List the costs of the include-everything approach: hard length limits, diluted attention, price, and latency.
- Describe the RAG pipeline at a high level: chunk in preprocessing, search at question time, prompt with the best matches.
- Weigh RAG's benefits against its challenges and decide when the extra machinery is worth building.

## The situation: knowledge CLD does not have

CLD answers from two sources: what it learned in training, and what you put in the prompt. A private document — an internal report, a contract archive, a product manual, an 800-page financial filing — is in neither. CLD has never seen it, so any question about its contents can only be answered if your application supplies the relevant material at request time.

That sounds simple until you look at the sizes involved. Real document collections are big. A single annual report can run to hundreds of pages; a support knowledge base or a legal archive can be far larger. The engineering question of this section is: how do you get the right slice of that material in front of CLD, for each question, without paying to process the whole collection every time?

## Option 1: put everything in the prompt

The straightforward approach is to extract the document's text and paste all of it into the prompt next to the user's question, typically wrapped in XML tags so CLD can tell question from source material:

```text
Answer the user's question using the document below.

<question>
{user_question}
</question>

<document>
{full_document_text}
</document>
```

For a short document this works well and is by far the simplest thing to build. There is no preprocessing, no index, no search component — just one prompt. If your document fits comfortably and questions are infrequent, stop here; simplicity is a feature.

But the approach breaks down along four axes as documents grow:

- **Hard limits.** Every model has a maximum prompt length. A document that exceeds it cannot be included at all, full stop — no prompt engineering gets around a context window.
- **Diluted attention.** Even when a very long prompt fits, CLD has to find the relevant passage among everything else you sent. The more irrelevant text surrounds the answer, the more chances there are for the model to be distracted, to latch onto a superficially similar but wrong section, or to miss a detail buried in the middle.
- **Cost.** You pay to process every token you send, on every request. Sending an 800-page document to answer a one-sentence question means paying for those 800 pages again and again, for every user and every follow-up.
- **Latency.** Larger prompts take longer to process before the first output token appears. Users feel this directly as waiting time.

Notice that three of these four problems get worse with every question asked, not just once. Prompt-stuffing charges you the full document price per question, forever.

## Option 2: chunk, search, then prompt

Retrieval Augmented Generation — RAG — restructures the work. Instead of sending the whole document per question, you split the document into smaller pieces, called **chunks**, in a one-time preprocessing step. Then, when a question arrives, you search the chunks for the ones most relevant to that question and include only those in the prompt.

Concretely, imagine the financial filing split into chunks along its natural sections: an executive summary chunk, a strategy chunk, a balance-sheet chunk, a risk-factors chunk, and so on. A user asks what risks the company faces. Your search step identifies the risk-factors chunk (and perhaps one or two neighbours) as the best match, and the prompt CLD receives contains the question plus just those chunks — a few paragraphs instead of 800 pages. CLD reads focused material and answers from it.

The name describes the architecture: **retrieval** (finding relevant chunks) **augments** the **generation** step (CLD composing the answer). CLD's job stays the same — read supplied material, answer the question — but your application now acts as a librarian that fetches the right pages first.

## Why this helps

- **Focus.** CLD sees mostly relevant content, so its attention is spent on material that matters for this question rather than on searching a haystack.
- **Scale.** The collection can be far larger than any context window, because only a handful of chunks travel per request. The same design stretches from one big document to thousands of documents.
- **Multiple sources.** Nothing limits retrieval to a single file. Chunks from many documents sit in one searchable pool, and a question can draw the best passages from several of them at once.
- **Cost and speed.** Prompts shrink dramatically, so each request is cheaper to process and starts returning output sooner. The expensive work — chunking and indexing — happens once, up front, instead of on every question.

## What RAG costs you

RAG is not free; it trades prompt size for system complexity:

- **A preprocessing pipeline.** Documents must be loaded, split into chunks, and stored in a form you can search. That pipeline needs to run again when documents change.
- **A search mechanism.** "Relevant" has to be defined operationally. Something must compare a question against thousands of chunks and rank them — the next lessons cover embeddings and lexical search as two ways to do this.
- **Incomplete context risk.** The chunks you retrieve might not contain everything needed to answer well. A definition might live in a different chunk from the passage that uses it; a table's header might be separated from its rows. Retrieval quality caps answer quality: CLD cannot use information it was never shown.
- **Chunking is a design decision with trade-offs.** You can slice text into equal-sized pieces, split on document structure such as headings and sections, or use smarter semantic methods. Each choice affects what search can find and how coherent each retrieved piece is. There is no universally correct answer; the right strategy depends on your documents and questions, and you may need to evaluate alternatives empirically.

## When RAG is the right tool

Reach for RAG when the document set is very large, spans many documents, changes over time, or is queried often enough that per-question cost and latency matter. Skip it — and simply include the document — when the material is small, stable, and asked about rarely; in that case RAG's pipeline is complexity without payoff.

The mental model to carry forward: prompt-stuffing trades simplicity for a per-question cost that grows with your documents, while RAG pays an upfront engineering cost to make each question cheap, fast, and focused. The rest of this section builds the machinery piece by piece: how to chunk text, how to represent chunks so they can be searched by meaning, how the full flow fits together, and how to combine search methods when one alone is not enough.

## Key takeaways

- CLD can only answer from training knowledge plus prompt content, so private documents must be supplied by your application.
- Including everything works for small documents but hits length limits, dilutes attention, and charges full-document cost and latency on every question.
- RAG chunks documents once in preprocessing, searches for the chunks relevant to each question, and prompts CLD with only those.
- Benefits: focus, scale beyond the context window, many-document support, cheaper and faster requests.
- Costs: a preprocessing pipeline, a search mechanism to build and tune, the risk of retrieving incomplete context, and chunking decisions with real trade-offs.
- Choose RAG when documents are large, numerous, or frequently queried; otherwise keep it simple.

---

**Previous:** [Lesson 31: The web search tool](../31-the-web-search-tool/README.md) · **Next:** [Lesson 33: Text chunking strategies](../33-text-chunking-strategies/README.md) · [Back to module overview](../../README.md)
