# Lesson 34: Introducing Retrieval Augmented Generation

> **Source:** [Introducing Retrieval Augmented Generation — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/introducing-retrieval-augmented-generation)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain why pasting a very large document into every prompt breaks down.
- Describe the chunk-and-retrieve alternative and name its moving parts.
- Weigh the benefits of retrieval against the engineering it adds.
- Recognize the situations where retrieval-augmented generation (RAG) is worth building.

## The problem: questions over documents that do not fit

Suppose your company publishes a long annual report — hundreds of pages covering finances, operations, risks, and outlook — and you want users to ask CLD questions about it: What are the main risk factors? How did revenue change? What is planned for next year? The model cannot answer from its training data, because the report is yours and may be private or recent. The information has to travel inside the prompt. The design question for this whole section is: how do you get the *right* slice of a huge document in front of CLD for each question?

There are two broad answers, and the contrast between them is the lesson.

## Option one: put everything in the prompt

The naive approach extracts the full text and embeds it in the prompt alongside the question, often wrapped in tags that mark where the document begins and ends. It is simple, and for short documents it is genuinely the right choice. But it fails as documents grow, for three distinct reasons:

- **Hard limits.** Every model has a maximum input size. A sufficiently large document simply does not fit, no matter how you format it.
- **Diluted attention.** Even when a very long prompt fits, answer quality tends to drop. The relevant paragraph is buried among hundreds of irrelevant ones, and the model has to find the needle while also reasoning about it.
- **Cost and latency.** You pay to process the entire document on every single question, and the user waits for that processing. Ask fifty questions about the same report and you have paid for the report fifty times.

Notice that only the first problem is about feasibility. The other two mean that even when stuffing works, it works badly and expensively.

## Option two: chunk first, retrieve per question

The alternative moves work into a preprocessing step. Before any user shows up, you split the document into smaller pieces called **chunks** — perhaps one per section, or a few paragraphs each. Then, when a question arrives, you search the chunks for the ones most relevant to that question and include only those in the prompt.

Ask about risk factors and the prompt carries the risk section, not the auditor's report or the market-data tables. The prompt stays small, focused, and cheap, while the corpus behind it can be arbitrarily large.

This buys several things at once:

- **Focus.** CLD reasons over material that is mostly on-topic, which improves answer quality.
- **Scale.** The document collection can grow far beyond any context window, because only a few chunks ever enter a prompt.
- **Multiple documents.** Nothing in the design assumes one source file; chunks from a whole library can compete for relevance on equal footing.
- **Economics.** Smaller prompts cost less and return faster, per question, forever.

## What the chunking approach costs you

Retrieval is not free; it trades prompt size for system complexity. Four challenges come with it, and the rest of this section is essentially about managing them:

1. **Preprocessing.** Documents must be split before they can be searched, and that pipeline has to run whenever documents change.
2. **A search mechanism.** Something has to decide which chunks are "relevant" to a question. That decision is the heart of the system, and getting it wrong means CLD answers from the wrong material — or from material that does not contain the answer at all.
3. **Missing context.** A retrieved chunk may not carry everything needed. The risk section might describe a threat while a strategy section elsewhere explains the mitigation; retrieving only the first produces an answer that is accurate but incomplete, and neither you nor CLD can tell from inside the prompt.
4. **Chunking choices.** There are many ways to split text, and the choice shapes retrieval quality. Too large and chunks are unfocused; too small and they lose the context that makes them meaningful.

That third point deserves emphasis because it is the failure mode beginners miss. With the stuff-everything approach, the model at least *has* all the information. With retrieval, answer quality is capped by retrieval quality: CLD cannot use what you did not send.

## This is RAG

Option two has a name: **retrieval-augmented generation**. The "generation" is CLD writing the answer; the "retrieval" is your system fetching the evidence first; "augmented" describes the prompt being enriched with that evidence. Despite the intimidating name, the architecture has just three components:

- **Preprocessing and chunking** — turning source documents into searchable pieces.
- **Search** — ranking chunks against a user's question.
- **Selection** — choosing how many of the top chunks, and in what form, to place in the prompt.

Everything in the next eight lessons is a refinement of one of those three: how to chunk, how to represent chunks so they can be searched by meaning, how to combine meaning-based search with exact-term search, how to re-order candidates with the model itself, and how to restore context that chunking stripped away.

## Deciding whether you need it

RAG shines when the corpus is large, questions are specific, and answers must be grounded in your documents rather than the model's general knowledge. It is overkill when the document is short enough to include whole, when questions range over the entire text (summarize everything), or when the content changes so fast that maintaining an index is its own burden. The honest framing is a trade: upfront engineering and a new failure surface, in exchange for scale, focus, and per-question economy. Make that trade deliberately, with your document sizes and question patterns in front of you — not because RAG is the fashionable default.

A useful mental model: stuffing treats the prompt as the database; RAG treats the prompt as a *view* over a database, assembled per question. Once you see it that way, the engineering questions become familiar database questions — indexing, ranking, recall — with a language model reading the result set.

## Key takeaways

- Including a whole large document in every prompt hits size limits, dilutes the model's attention, and multiplies cost and latency.
- RAG preprocesses documents into chunks, searches them per question, and prompts CLD with only the most relevant pieces.
- The benefits are focus, scale across many documents, and cheaper, faster prompts.
- The costs are a preprocessing pipeline, a relevance mechanism that can fail, possible missing context, and consequential chunking choices.
- Answer quality in a RAG system is capped by retrieval quality — CLD cannot use evidence you did not send.
- Reach for RAG when the corpus is large and questions are specific; include the document whole when it comfortably fits.

---

**Previous:** [Lesson 33: The Web Search Tool](../33-the-web-search-tool/README.md) · **Next:** [Lesson 35: Text Chunking Strategies](../35-text-chunking-strategies/README.md) · [Back to Module 12 index](../../README.md)
