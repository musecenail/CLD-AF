# Prompt Caching

> **Source:** [Prompt caching on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/prompt-caching) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain what work CLD does on your input before generating, and why discarding it is wasteful.
- Describe prompt caching: saving preprocessing results and reusing them when the same content recurs.
- State the benefits — speed and cost — and the limits: cache lifetime, and the need for repeated content.
- Recognise the workloads caching suits: repeated questions over the same document, iterative refinement, stable system prompts and tool definitions.

Prompt caching is a feature that speeds up CLD's responses and reduces the cost of text generation by reusing computational work from previous requests. Instead of throwing away all the processing work after each request, CLD can save and reuse it when you send similar content again.

## How CLD Normally Processes Requests

To understand prompt caching, let's first look at what happens during a typical request without caching enabled.

When you send a message to CLD, it doesn't immediately start generating a response. Instead, CLD does a tremendous amount of preprocessing work on your input:

- Tokenizes the prompt into smaller pieces
- Creates embeddings for each token
- Adds context based on surrounding text — the model works out how every part of the input relates to every other part
- Only then generates the actual output text

For a long prompt — a big document, a detailed system prompt, a long conversation history — this preprocessing is substantial computation, and it happens before a single output token appears. It's also what you're paying for on the input side of the bill.

After sending you the response, CLD throws away all this computational work — the tokenization, embeddings, and context analysis all get discarded. The next request starts from zero, even if it contains nearly the same content.

## The Problem with Discarding Work

This becomes inefficient when you make follow-up requests that include the same content. For example, in a conversation where you're asking CLD to refine a summary of the same long text: your follow-up request, being a conversation, contains the original long text again, plus the first summary, plus your new instruction asking for more focus.

CLD has to repeat all the same preprocessing work on content it just analyzed moments ago. As CLD might think to itself: "I just processed that message and threw away all the work I did — I could have reused it!"

This pattern is everywhere in real applications:

- A chat session where every turn resends the growing history
- Document Q&A where many questions are asked about the same large PDF
- An agent loop resending the same system prompt and tool definitions on every step
- Batch jobs applying the same long instruction template to many inputs

In each case, a large, stable prefix of the prompt is reprocessed at full price, at full latency, over and over.

## How Prompt Caching Solves This

Prompt caching changes this workflow by saving the preprocessing work instead of discarding it.

When you make an initial request, CLD performs all the usual preprocessing but stores the results in a cache instead of throwing them away. The cache acts like a lookup table that says "If I ever see this message again, I'll reuse this work I already did."

When a later request includes the same content, CLD looks it up and reuses the stored computation rather than redoing it. Once you mark what to cache — the mechanics are the next lesson — the first request writes to the cache and subsequent matching requests read from it, without further bookkeeping in your code.

## Key Benefits and Limitations

Prompt caching offers several advantages:

- **Faster responses:** Requests using cached content execute more quickly. Reused preprocessing is skipped work, so time-to-first-token drops, noticeably for long cached prefixes.
- **Lower costs:** You pay less for the cached portions of your requests. Cached input tokens are billed at a steep discount compared with fresh input tokens. Writing content into the cache costs slightly more than a normal input token; reading it back costs far less. The trade pays off as soon as content is reused.
- **Automatic optimization:** The initial request writes to the cache, follow-up requests read from it.

However, there are important limitations to keep in mind:

- **Cache duration:** By default, cached content lives for 5 minutes, and each reuse refreshes that timer at no extra cost — so a steady stream of requests keeps an entry alive indefinitely, but a pause longer than the lifetime means the next request pays a fresh cache write. You can optionally extend the lifetime to 1 hour, which carries a higher cache-write price; that suits content reused on a slower cadence.
- **Limited use cases:** Only beneficial when you're repeatedly sending the same content. If every request is unique, caching adds write overhead and returns nothing. The win is proportional to how much of your prompt is stable across requests.
- **High frequency requirement:** Most effective when the same content appears extremely frequently in your requests. High-frequency reuse amortizes the write cost almost immediately; occasional reuse within the lifetime window still helps, but reuse after expiry does not.

These limits shape how you structure prompts: stable material — system prompt, tool definitions, reference documents, conversation history — should come first and change rarely, while the volatile part, like the latest user question, goes last. That ordering discipline is the subject of the next lesson.

Prompt caching works best for scenarios like document analysis workflows, where you're asking multiple questions about the same large document, or iterative editing tasks where the base content remains constant while you refine specific aspects. Add long system prompts and tool sets — agents whose instructions and tool schemas are identical on every call — and multi-turn conversation, where history grows by appends so each turn's prefix matches the previous turn's request almost exactly.

The pattern to remember: caching converts repeated identical input from a per-request cost into a one-time cost with cheap reads, provided the repeats arrive within the cache lifetime. The next two lessons cover the rules that determine what gets cached and how to verify it's working.

## Key takeaways

- Before generating, CLD tokenizes, embeds, and contextualizes your input; by default that work is discarded after each request.
- Prompt caching stores preprocessing results and reuses them when identical content recurs, cutting latency and input cost.
- Cache writes cost a premium, reads are heavily discounted; reuse is what makes it pay.
- Default lifetime is 5 minutes, refreshed free on each use; a 1-hour lifetime is available at higher write cost.
- Only stable, repeated content benefits — structure prompts with the constant prefix first and the changing part last.
- Best fits: document Q&A, iterative refinement, fixed system prompts/tool definitions, and multi-turn history.

---

**Previous:** [Lesson 42: Citations](../42-citations/README.md) · **Next:** [Lesson 44: Rules of prompt caching](../44-rules-of-prompt-caching/README.md) · [Back to module overview](../../README.md)
