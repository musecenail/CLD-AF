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

Retrieval Augmented Generation, or RAG, gives you a way to use CLD with documents that are far too big to drop into a prompt whole. Rather than forcing an entire 800-page financial report into every request, you pick out just the sections that matter for the question in front of you.

Let's look at the two ways you could approach this, and why the second one exists.

## The Problem with Large Documents

Imagine your company has a huge financial report — executive summary, risk factors, future outlook, and hundreds of pages in between. You want people to ask CLD things like "What risk factors does this company have?" or "How did revenue change?"

CLD can't answer that from what it learned in training. The report is yours, and it may be private or brand new. So the evidence has to travel inside the prompt, and your real design problem is this: for each question, how do you get the *right* slice of that document in front of CLD?

There are two broad answers. The contrast between them is the whole lesson.

## Option 1: Include Everything in the Prompt

Your first instinct is probably the simple one. Pull out all the text, wrap it in tags so CLD can see where the document starts and ends, and send it along with the user's question.

For a short document, honestly, do exactly that. It's simple and it works. The trouble starts as the document grows, and it shows up in three separate ways:

- **There's a hard ceiling.** Every model accepts only so much input. Past a certain size, your document simply won't fit, however you format it.
- **CLD gets less sharp.** Even when a very long prompt fits, quality tends to slip. The paragraph you need is buried among hundreds you don't, and CLD has to hunt for the needle while also reasoning about it.
- **You pay for it every time.** Bigger prompts cost more and take longer to process. Ask fifty questions about the same report and you've paid to process that report fifty times.

Notice that only the first problem is about whether it's possible at all. The other two mean that even when stuffing everything in works, it works worse and costs more than you'd like.

## Option 2: Break Documents into Chunks

Here's the more sophisticated approach. Before any user shows up, you do a preprocessing pass: split the document into smaller pieces called **chunks**, maybe one per section or a few paragraphs each.

Then, when a question comes in, you search those chunks, find the ones relevant to that question, and include only those in your prompt.

So when someone asks "What risks does this company face?", you look through your chunks, find the Risk Factors section, and send CLD that section — not the auditor's report, not the market-data tables. Your prompt stays small and focused, while the collection sitting behind it can be as large as you need.

## Benefits of the Chunking Approach

You get several wins at once here:

- **Focus.** CLD reasons over material that's mostly on-topic, and your answers get better for it.
- **Scale.** Your documents can grow well past any context window, because only a handful of chunks ever enter a prompt.
- **Multiple documents.** Nothing here assumes a single source file. Chunks from a whole library can compete for relevance on equal footing.
- **Economics.** Smaller prompts cost less and come back faster, on every question, forever.

## Challenges with Chunking

Retrieval isn't free, though. You're trading prompt size for system complexity, and four challenges come with the trade. The rest of this section is mostly about managing them.

- **You need a preprocessing step.** Documents have to be split before they can be searched, and that pipeline has to run again whenever they change.
- **You need a way to search.** Something has to decide which chunks count as "relevant" to a question. That decision is the heart of your system. Get it wrong and CLD answers from the wrong material — or from material that never contained the answer.
- **Chunks can leave context behind.** The pieces you include might not hold everything CLD needs. Say you send only the Risk Factors section: you may have left out the Strategy Outlook section that explains how the company plans to handle those risks. Your answer comes back accurate but incomplete, and neither you nor CLD can tell from inside the prompt.
- **There's no single way to chunk.** You have many choices for how to split text, and the choice shapes retrieval quality. Too large and your chunks are unfocused; too small and they lose the context that made them meaningful.

That third challenge is the one to internalize, because it's the failure mode beginners miss. When you stuff everything in, CLD at least *has* all the information. With retrieval, your answer quality is capped by your retrieval quality: CLD can't use evidence you didn't send.

## This is RAG

Option 2 has a name: **Retrieval Augmented Generation**. The generation is CLD writing your answer. The retrieval is your system fetching the evidence first. And "augmented" describes what happens to your prompt — it's enriched with that evidence before CLD ever sees it.

Despite the intimidating name, you're really building three components:

- **Document preprocessing and chunking** — turning your source documents into searchable pieces.
- **A search mechanism** — ranking chunks against a user's question to find the relevant ones.
- **Selection** — deciding which chunks, and how many of them, go into the prompt.

Everything in the next eight lessons refines one of those three: how you chunk, how you represent chunks so you can search them by meaning, how you combine meaning-based search with exact-term search, how you re-order candidates using the model itself, and how you restore context that chunking stripped away.

So should you build this? You need to weigh whether the benefits beat the added complexity for your use case. RAG shines when your collection is large, your questions are specific, and your answers must be grounded in your documents rather than CLD's general knowledge. It's overkill when a document is short enough to include whole, when questions range over the entire text — "summarize everything" — or when the content changes so fast that maintaining an index becomes its own burden.

Here's a mental model that helps. Stuffing treats your prompt as the database. RAG treats your prompt as a *view* over a database, assembled fresh for each question. Once you see it that way, your engineering questions turn into familiar database questions — indexing, ranking, recall — with a language model reading the result set. Make the trade deliberately, with your document sizes and question patterns in front of you, not just because RAG is the fashionable default.

## Key takeaways

- Including a whole large document in every prompt hits size limits, dilutes the model's attention, and multiplies cost and latency.
- RAG preprocesses documents into chunks, searches them per question, and prompts CLD with only the most relevant pieces.
- The benefits are focus, scale across many documents, and cheaper, faster prompts.
- The costs are a preprocessing pipeline, a relevance mechanism that can fail, possible missing context, and consequential chunking choices.
- Answer quality in a RAG system is capped by retrieval quality — CLD cannot use evidence you did not send.
- Reach for RAG when the corpus is large and questions are specific; include the document whole when it comfortably fits.

---

**Previous:** [Lesson 33: The Web Search Tool](../33-the-web-search-tool/README.md) · **Next:** [Lesson 35: Text Chunking Strategies](../35-text-chunking-strategies/README.md) · [Back to Module 12 index](../../README.md)
