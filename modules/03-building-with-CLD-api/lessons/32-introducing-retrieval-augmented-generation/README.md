# Introducing Retrieval Augmented Generation

> **Source:** [Introducing Retrieval Augmented Generation on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/introducing-retrieval-augmented-generation) — Building with the CLD API, Section 5.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain the problem RAG solves: documents too large, too numerous, or too private to hand to CLD whole.
- Compare the two basic strategies for answering questions about a document — include everything in the prompt, or retrieve only the relevant pieces.
- List the costs of the include-everything approach: hard length limits, diluted attention, price, and latency.
- Describe the RAG pipeline at a high level: chunk in preprocessing, search at question time, prompt with the best matches.
- Weigh RAG's benefits against its challenges and decide when the extra machinery is worth building.

Retrieval Augmented Generation (RAG) is a technique that helps you work with large documents that are too big to fit into a single prompt. Rather than cramming everything you have into one massive prompt, you break your documents into chunks and include only the pieces that are most relevant when you answer a question.

Keep in mind where CLD's knowledge comes from: what it learned in training, and what you put in the prompt. A private document — an internal report, a contract archive, a product manual — is in neither. CLD has never seen it, so if you want answers about its contents, your application has to supply the relevant material at request time. The question this section answers is how you get the right slice of that material in front of CLD for each question, without paying to process the whole collection every time.

## The Problem with Large Documents

Imagine you have an 800-page financial document and you want to ask CLD specific questions about it, like "What risk factors does this company have?" You need to get the relevant information from the document to CLD somehow, but there are limits to how much text you can include in a prompt.

And a single annual report is just the start. A support knowledge base or a legal archive can be far larger than one filing, so whatever approach you pick has to keep working as your collection grows.

## Option 1: Include Everything in the Prompt

The first approach is straightforward: you extract all the text from the document and stuff it into your prompt along with the user's question. Your prompt might look like this:

```text
Answer the user's question about the financial document.

<user_question>
{user_question}
</user_question>

<financial_document>
{financial_document}
</financial_document>
```

For a short document, this works well, and it is by far the simplest thing you can build. You need no preprocessing, no index, and no search component — just one prompt. If your document fits comfortably and questions are infrequent, stop here; simplicity is a feature.

But this approach has serious limitations as your documents grow:

- **There's a hard limit on prompt length.** Your document might simply be too long. No amount of prompt engineering gets you around a context window.
- **CLD becomes less effective with very long prompts.** Even when everything fits, CLD has to find the relevant passage among everything else you sent. The more irrelevant text surrounds the answer, the more chances there are for CLD to be distracted, to latch onto a superficially similar but wrong section, or to miss a detail buried in the middle.
- **Larger prompts cost more to process.** You pay for every token you send, on every request. If you send an 800-page document to answer a one-sentence question, you pay for those 800 pages again and again, for every user and every follow-up.
- **Larger prompts take longer to process.** Users feel this directly as waiting time before the first output appears.

Notice that most of these problems get worse with every question you answer, not just once. When you stuff the whole document into the prompt, you pay the full document price per question, forever.

## Option 2: Break Documents into Chunks

RAG takes a smarter approach. First, you break the document into smaller chunks during a preprocessing step. Then, when a user asks a question, you find the chunks most relevant to their question and include only those in your prompt.

Here's how it works: if someone asks "What risks does this company face?" you search through your chunks, find the "Risk Factors" section, and include just that relevant chunk in your prompt. CLD receives a few focused paragraphs instead of 800 pages, and it answers from material that is actually about the question.

The name describes the architecture. **Retrieval** — finding the relevant chunks — **augments** the **generation** step, where CLD composes the answer. CLD's job stays the same: read the material you supplied and answer the question. What changes is that your application now acts as a librarian that fetches the right pages first.

## Benefits of RAG

- **CLD can focus on only the most relevant content.** Its attention goes to material that matters for this question instead of searching a haystack.
- **It scales up to very large documents.** Your collection can be far bigger than any context window, because only a handful of chunks travel with each request.
- **It works with multiple documents.** Nothing limits you to a single file. Chunks from many documents can sit in one searchable pool, and one question can draw the best passages from several of them at once.
- **Smaller prompts cost less and run faster.** The expensive work — chunking and indexing — happens once, up front, instead of on every question.

## Challenges with RAG

RAG is not free. You trade prompt size for system complexity:

- **It requires a preprocessing step to chunk documents.** You have to load your documents, split them into chunks, and store them in a form you can search — and run that pipeline again when the documents change.
- **You need a search mechanism to find "relevant" chunks.** "Relevant" has to mean something operational. Something must compare a question against thousands of chunks and rank them; the next lessons cover embeddings and lexical search as two ways you can do this.
- **Included chunks might not contain all the context CLD needs.** A definition might live in a different chunk from the passage that uses it, or a table's header might be separated from its rows. Your retrieval quality caps your answer quality, because CLD cannot use information you never showed it.
- **There are many ways to chunk text — which approach is best?** For example, you could split documents into equal-sized portions, or you could create chunks based on document structure like headers and sections. Each approach has trade-offs you'll need to evaluate for your specific use case. There is no universally correct answer; the right strategy depends on your documents and your questions.

## When to Use RAG

RAG involves many technical decisions and requires more work than simply including everything in a prompt. You'll need to analyze whether the benefits outweigh the complexity for your particular application. It's especially valuable when you're working with very large documents, multiple documents, or when you need to optimize for cost and performance.

On the other hand, if your material is small, stable, and asked about rarely, you should skip RAG and include the document directly. In that case the pipeline is complexity without payoff.

The key insight is that RAG trades simplicity for scalability and efficiency. While it requires more upfront work to implement properly, it enables you to work with document collections that would be impossible to handle with simple prompt stuffing. The rest of this section builds the machinery piece by piece: how you chunk text, how you represent chunks so you can search them by meaning, how the full flow fits together, and how you combine search methods when one alone is not enough.

## Key takeaways

- CLD can only answer from training knowledge plus prompt content, so you have to supply private documents from your application.
- Including everything works for small documents, but you hit length limits, dilute CLD's attention, and pay full-document cost and latency on every question.
- With RAG, you chunk documents once in preprocessing, search for the chunks relevant to each question, and prompt CLD with only those.
- You get focus, scale beyond the context window, many-document support, and cheaper, faster requests.
- You pay with a preprocessing pipeline, a search mechanism to build and tune, the risk of retrieving incomplete context, and chunking decisions with real trade-offs.
- Reach for RAG when your documents are large, numerous, or frequently queried; otherwise, keep it simple.

---

**Previous:** [Lesson 31: The web search tool](../31-the-web-search-tool/README.md) · **Next:** [Lesson 33: Text chunking strategies](../33-text-chunking-strategies/README.md) · [Back to module overview](../../README.md)
