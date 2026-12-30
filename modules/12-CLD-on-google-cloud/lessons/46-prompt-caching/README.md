# Lesson 46: Prompt Caching

> **Source:** [Prompt caching — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/prompt-caching)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Describe the preprocessing work CLD does before generating a reply.
- Explain why conversational follow-ups repeat that work wastefully.
- State how prompt caching reuses prior processing, and its lifespan and matching rules.
- Identify the application patterns that benefit most.

## The work before the words

When your request arrives, CLD does not start writing immediately. It first processes the input: tokenizing the prompt into units, computing representations for those tokens, and building up contextual understanding of how they relate — the expensive groundwork that generation then stands on. Only after that preprocessing does output begin.

Here is the wasteful part: when the response is sent, all of that preprocessing is discarded. The next request starts from a blank slate, even if it contains much of the same material.

## Why repetition is the normal case

Consider the most ordinary interaction there is — a conversation. Your follow-up request must include the original user message, CLD's previous reply, and your new message, because the API is stateless and history is how context persists. So the long document you asked CLD to summarize in turn one is sent again in turn two, and turn three, and every turn after — and each time, CLD re-tokenizes and re-processes the identical text from scratch.

The same pattern appears everywhere: a fixed system prompt on every request, the same tool schemas attached to every call, the same reference document behind a question-answering interface, the same few-shot examples in every classification. Real applications resend large, stable prefixes constantly. Without caching, you pay full processing price for that stability on every single call, in both money and latency.

## How caching changes the flow

**Prompt caching** keeps the preprocessing work instead of discarding it. The pattern has two beats:

1. **First request:** CLD processes the marked content and *writes* the resulting work to a cache.
2. **Later requests:** when the same content appears again, CLD *reads* the stored work and skips reprocessing it, proceeding straight to what is new.

Think of the cache as a lookup table keyed by content: "I have processed exactly this before; here is the result." The next lesson covers how you mark what to cache; this lesson is about when the mechanism pays.

## Benefits

- **Lower cost.** Cached input tokens are billed at a reduced rate compared with fresh processing, because the expensive work is not repeated.
- **Lower latency.** Skipping preprocessing of a long prefix shortens time-to-first-token, which users feel directly in interactive applications.
- **No behavior change.** Caching is an optimization of identical computation, not an approximation — answers are what they would have been anyway. That makes it unusually safe to adopt: you are not trading quality for speed.

## Limitations that shape usage

- **Short lifespan.** Cache entries live about **five minutes** (refreshed by use). Caching therefore serves bursts of related activity — an active conversation, a batch of questions over one document — not content reused hours apart. Design for the window: it rewards applications where the same prefix recurs frequently in a short span.
- **Exact matching.** Reuse requires the content to be identical. Change a character in the cached prefix and it is a different entry, processed fresh. Stability is the prerequisite — which is why system prompts, tool definitions, and documents are ideal candidates and per-request dynamic content is not.
- **Prefix structure.** Because reuse is about identical leading content, *ordering* matters: stable material belongs early in the request, volatile material late. The next lesson makes this precise with breakpoints.

## Where it shines

Prompt caching is close to free money in the patterns that dominate production use: chatbots carrying long histories, document Q&A where one corpus backs many questions, agents resending tool schemas every step, and pipelines applying one large instruction set to many inputs. If your requests share a substantial, stable prefix and arrive in clusters, caching should be on. If every request is unique and isolated, it will simply never hit — harmless, but pointless.

A concrete way to feel the economics: imagine a support agent whose system prompt and tool schemas total several thousand tokens, handling a conversation of twenty turns. Without caching, that fixed prefix is processed twenty times; with caching, it is processed once and read back nineteen times at the reduced rate, and every turn also starts generating sooner. Multiply by thousands of concurrent conversations and the prefix — not the user's actual words — was quietly the dominant cost all along. Caching is how you stop paying it repeatedly.

The mental model to keep: preprocessing is work; work on identical input is repeatable; caching is memoization for that work, with a five-minute memory. The engineering is in arranging your requests so the repeatable part is large, early, and stable — which is exactly what the rules in the next lesson formalize.

## Key takeaways

- CLD preprocesses input (tokenize, represent, contextualize) before generating; by default that work is discarded after each request.
- Conversations, system prompts, tool schemas, and reference documents make repeated prefixes the norm, not the exception.
- Prompt caching stores preprocessing work on first use and reuses it on identical later content.
- Benefits: cheaper cached tokens and faster responses, with no change in output quality.
- Entries live about five minutes and require exact matches — stability and frequency are prerequisites.
- Put stable content early and volatile content late so the reusable prefix is as large as possible.

---

**Previous:** [Lesson 45: Citations](../45-citations/README.md) · **Next:** [Lesson 47: Rules of Prompt Caching](../47-rules-of-prompt-caching/README.md) · [Back to Module 12 index](../../README.md)
