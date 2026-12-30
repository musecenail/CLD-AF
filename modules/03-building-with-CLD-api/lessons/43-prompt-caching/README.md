# Prompt Caching

> **Source:** [Prompt caching on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/prompt-caching) — Building with the CLD API, Section 6.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain what work CLD does on your input before generating, and why discarding it is wasteful.
- Describe prompt caching: saving preprocessing results and reusing them when the same content recurs.
- State the benefits — speed and cost — and the limits: cache lifetime, and the need for repeated content.
- Recognise the workloads caching suits: repeated questions over the same document, iterative refinement, stable system prompts and tool definitions.

## The hidden work in every request

When you send CLD a message, generation is only the last step. First, the input must be processed: the prompt is tokenized into pieces, each token is embedded into the model's internal representation, and context is built up as the model works out how every part of the input relates to every other part. For a long prompt — a big document, a detailed system prompt, a long conversation history — this preprocessing is substantial computation, and it happens before a single output token appears. It is also what you are paying for on the input side of the bill.

By default, all of that work is thrown away when the response completes. The next request starts from zero — even if it contains nearly the same content.

## The waste, concretely

Consider an iterative workflow: you send a long text and ask for a summary; then you follow up asking for a version with more focus on one aspect. The follow-up request, being a conversation, contains the original long text again, plus the first summary, plus your new instruction. CLD must re-tokenize, re-embed, and re-contextualize that entire long text — work it did moments earlier and discarded.

This pattern is everywhere in real applications:

- A chat session where every turn resends the growing history.
- Document Q&A where many questions are asked about the same large PDF (Lesson 41).
- An agent loop resending the same system prompt and tool definitions on every step.
- Batch jobs applying the same long instruction template to many inputs.

In each case, a large, stable prefix of the prompt is reprocessed at full price, at full latency, over and over.

## How prompt caching fixes it

**Prompt caching** keeps the preprocessing results instead of discarding them. On the first request containing some content, CLD does the usual work and stores the result in a cache, keyed by that content. When a later request includes the same content, CLD looks it up and reuses the stored computation rather than redoing it. Think of the cache as a table that says: "seen this exact material before — here is the work already done on it."

The economics follow the mechanics:

- **Faster responses.** Reused preprocessing is skipped work, so time-to-first-token drops, noticeably for long cached prefixes.
- **Lower cost.** Cached input tokens are billed at a steep discount compared with fresh input tokens. Writing content into the cache costs slightly more than a normal input token; reading it back costs far less. The trade pays off as soon as content is reused.
- **Mostly automatic.** Once you mark what to cache (the mechanics are Lesson 44), the first request writes and subsequent matching requests read, without further bookkeeping in your code.

## Limits you must design around

Caching is not a general discount; it has sharp edges:

- **Short lifetime.** By default, cached content lives for **5 minutes**. Each reuse refreshes that timer at no extra cost, so a steady stream of requests keeps an entry alive indefinitely — but a pause longer than the lifetime means the next request pays a fresh cache write. You can optionally extend the lifetime to **1 hour**, at a higher cache-write price; that suits content reused on a slower cadence.
- **Only repeated content benefits.** If every request is unique, caching adds write overhead and returns nothing. The win is proportional to how much of your prompt is stable across requests.
- **Frequency matters.** The ideal case is the same large prefix appearing in request after request — high-frequency reuse amortizes the write cost almost immediately. Occasional reuse within the lifetime window still helps; reuse after expiry does not.

These limits shape how you structure prompts: stable material (system prompt, tool definitions, reference documents, conversation history) should come first and change rarely, while the volatile part (the latest user question) goes last. That ordering discipline is the subject of the next lesson.

## Where caching shines

- **Document analysis:** many questions about the same large document. The document is processed once; each question rides on the cache. Combined with citations (Lesson 42), this is the standard shape of a document-Q&A product.
- **Iterative editing and refinement:** the base content stays constant while instructions evolve turn by turn.
- **Long system prompts and tool sets:** agents and assistants whose instructions and tool schemas are identical on every call — often thousands of tokens that would otherwise be repaid constantly.
- **Multi-turn conversation:** history grows by appends, so each turn's prefix matches the previous turn's request almost exactly.

The pattern to remember: caching converts repeated identical input from a per-request cost into a one-time cost with cheap reads, provided the repeats arrive within the cache lifetime. The next two lessons cover the rules that determine what gets cached and how to verify it is working.

## Key takeaways

- Before generating, CLD tokenizes, embeds, and contextualizes your input; by default that work is discarded after each request.
- Prompt caching stores preprocessing results and reuses them when identical content recurs, cutting latency and input cost.
- Cache writes cost a premium, reads are heavily discounted; reuse is what makes it pay.
- Default lifetime is 5 minutes, refreshed free on each use; a 1-hour lifetime is available at higher write cost.
- Only stable, repeated content benefits — structure prompts with the constant prefix first and the changing part last.
- Best fits: document Q&A, iterative refinement, fixed system prompts/tool definitions, and multi-turn history.

---

**Previous:** [Lesson 42: Citations](../42-citations/README.md) · **Next:** [Lesson 44: Rules of prompt caching](../44-rules-of-prompt-caching/README.md) · [Back to module overview](../../README.md)
