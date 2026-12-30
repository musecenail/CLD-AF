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

Prompt caching makes CLD faster and cheaper by letting it reuse computational work from earlier requests. Rather than discarding everything it did to process your input, CLD can hold onto that work and pull it back up when similar content arrives again.

## How CLD Normally Processes Requests

To see why that matters, start with an ordinary request and no caching. Say you send one user message asking CLD to summarize a long text.

CLD doesn't begin writing right away. First it does a substantial amount of preprocessing on what you sent:

- It tokenizes your prompt, splitting the text into smaller units.
- It builds embeddings for those tokens — mathematical representations of each one.
- It layers in context, so each token is understood in light of the text around it.
- Only after all of that does it generate the actual output.

That groundwork is the expensive part, and generation stands on top of it. Then, once your response has been sent, CLD throws the whole lot away. The next request starts from a blank slate, even if it contains much of the same material.

## The Problem with Repeated Content

Here is where the waste creeps in. Picture an ordinary conversation. The API is stateless, so your follow-up request has to carry the history with it:

- Your original user message, long text and all.
- CLD's previous response.
- Your new follow-up message.

CLD now reprocesses that original message from scratch — re-tokenizing and re-contextualizing the identical text it analyzed moments earlier. And it happens again on turn three, and every turn after that.

Conversations are only the most obvious case. The same pattern shows up everywhere: a fixed system prompt riding on every request, identical tool schemas attached to every call, one reference document behind a question-answering interface, the same few-shot examples in every classification. Real applications resend large, stable prefixes constantly, and without caching you pay full processing price for that stability on every single call, in both money and latency.

## How Prompt Caching Solves This

Prompt caching keeps the preprocessing work instead of discarding it. The flow has two beats:

1. **Initial request:** CLD processes the content you've marked and *writes* the resulting work into a cache.
2. **Follow-up requests:** when that same content shows up again, CLD *reads* the stored work and skips reprocessing it, moving straight on to whatever is new.

Think of the cache as a lookup table keyed by content: "I've processed exactly this before — here is the result." The next lesson covers how you mark what gets cached; this one is about when the mechanism pays.

## Key Benefits and Limitations

The advantages are straightforward:

- **Faster responses:** skipping preprocessing on a long prefix shortens time-to-first-token, which users feel directly in interactive applications.
- **Lower costs:** cached input tokens are billed at a reduced rate, because the expensive work isn't repeated.
- **Automatic optimization:** the first request writes to the cache and later ones read from it, with no change in behavior. Caching reuses identical computation rather than approximating it, so answers are what they would have been anyway — you aren't trading quality for speed.

The limitations shape how you use it:

- **Short lifespan:** entries live about **five minutes**, refreshed by use. Caching serves bursts of related activity — an active conversation, a batch of questions over one document — not content reused hours apart.
- **Exact matches required:** change a character in the cached prefix and it's a different entry, processed fresh. Stability is the prerequisite, which is why system prompts, tool definitions, and documents make ideal candidates while per-request dynamic content does not.
- **Ordering matters:** because reuse hinges on identical leading content, stable material belongs early in your request and volatile material late. The next lesson makes this precise with breakpoints.

That combination fits the patterns that dominate production use: chatbots carrying long histories, document Q&A where one corpus backs many questions, agents resending tool schemas at every step, and pipelines applying one large instruction set to many inputs. If your requests share a substantial, stable prefix and arrive in clusters, caching should be on. If every request is unique and isolated, it will simply never hit — harmless, but pointless.

To feel the economics, imagine a support agent whose system prompt and tool schemas total several thousand tokens, handling a twenty-turn conversation. Without caching, that fixed prefix is processed twenty times. With caching, it's processed once and read back nineteen times at the reduced rate, and every turn starts generating sooner. Multiply by thousands of concurrent conversations and the prefix — not the user's actual words — was quietly your dominant cost all along.

Keep this mental model: preprocessing is work, work on identical input is repeatable, and caching is memoization for that work with a five-minute memory. Your engineering job is arranging requests so the repeatable part is large, early, and stable — exactly what the rules in the next lesson formalize.

## Key takeaways

- CLD preprocesses input (tokenize, represent, contextualize) before generating; by default that work is discarded after each request.
- Conversations, system prompts, tool schemas, and reference documents make repeated prefixes the norm, not the exception.
- Prompt caching stores preprocessing work on first use and reuses it on identical later content.
- Benefits: cheaper cached tokens and faster responses, with no change in output quality.
- Entries live about five minutes and require exact matches — stability and frequency are prerequisites.
- Put stable content early and volatile content late so the reusable prefix is as large as possible.

---

**Previous:** [Lesson 45: Citations](../45-citations/README.md) · **Next:** [Lesson 47: Rules of Prompt Caching](../47-rules-of-prompt-caching/README.md) · [Back to Module 12 index](../../README.md)
