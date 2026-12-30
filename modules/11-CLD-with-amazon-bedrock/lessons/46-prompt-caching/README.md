# Lesson 46: Prompt caching

**Source:** [Prompt caching — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/prompt-caching)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Explain what preprocessing CLD does on input before generating, and why discarding it is wasteful.
- Explain how prompt caching stores and reuses that work across requests.
- State the cache lifetime and the usage pattern it rewards.
- Identify the application shapes that benefit most.

## What happens before CLD answers

Generation is only the last step of a request. Before CLD produces a single output token, it processes your entire input: tokenizing the prompt, embedding each token, and building contextual representations — working out how each part of the input relates to everything around it. For a long prompt (a big document, a detailed system prompt, a long conversation history), that preprocessing is substantial computation, and it all happens before the response begins.

Then, normally, it is thrown away. The response returns, and the work product of processing your input is discarded. Nothing is wrong with that for a one-off request. The waste appears on the *next* request.

## The repeated-work problem

Consider the most ordinary interaction there is: a conversation. Turn one sends a long document with "summarize this." Turn two, to have any context, resends the same document, plus CLD's summary, plus your follow-up: "focus more on the financials." CLD receives the identical document it processed moments ago — and redoes every bit of the preprocessing from scratch, because the previous work was discarded. Turn three repeats it again. In a long conversation, the same prefix is reprocessed on every turn, and you pay for it in latency and input-token cost each time.

This is not an edge case; it is the default shape of real applications. Chatbots resend conversation history. Document tools resend the document with every question. Agents resend system prompts, tool definitions, and accumulated context on every step. The repeated prefix is usually the largest part of the prompt.

## How caching fixes it

Prompt caching stores the preprocessing work instead of discarding it. Conceptually, the cache is a lookup table from input content to the computational results of processing it:

- The **initial request** processes the content as usual and **writes** the work to the cache.
- **Follow-up requests** containing the same content **read** from the cache, skipping the repeated preprocessing and going (almost) straight to generation.

The result: requests that hit the cache are both cheaper and faster. The first request pays the normal cost (plus the cache write); subsequent ones reuse it. Nothing about the model's answers changes — caching is purely an efficiency mechanism, invisible in output quality.

Two properties define when it helps:

- **The cache lives for 5 minutes.** Entries expire quickly, and using an entry refreshes its lifetime. Caching therefore rewards bursts of related requests — an active conversation, a batch of questions about one document, an agent loop — and does nothing for the same prompt sent once a day.
- **It only helps when content repeats.** A workload of entirely unique prompts gains nothing. But as argued above, repeated prefixes are extremely common in practice: system prompts, tool definitions, reference documents, conversation history.

## Where it pays off

- **Chatbots and assistants** — history grows each turn; the shared prefix is nearly the whole prompt.
- **Document analysis** — many questions against one large document or PDF; the document is processed once and reused across questions, which also makes native PDF prompting (Lesson 44) far more economical.
- **Agents and tool use** — long system prompts and tool schemas resent on every step of a loop.
- **Few-shot classification/extraction** — the same instructions and examples prefix thousands of varying inputs; cache the prefix, vary only the tail.

The common thread: a large, stable prefix with a small, varying suffix, requested repeatedly within minutes. If your prompt has that shape, caching is close to free money. If your prompts are short or one-off, it is irrelevant — and the next lesson covers the rules that determine whether your content is actually eligible and how to structure prompts so the cache hits.

One mental adjustment is worth making now: with caching, *prompt structure becomes an economic decision*. Where you place stable versus variable content determines what can be reused. Designing prompts with a cacheable prefix in mind — stable material first, per-request material last — is the skill the next lesson formalizes.

## A concrete picture

Put numbers on it. Suppose a document-Q&A tool sends a 20,000-token report plus a question, and a user asks ten questions in a sitting. Without caching, the report's preprocessing is paid ten times: 200,000 input tokens processed, with the latency of chewing through 20,000 tokens before each answer even begins. With caching, the first question pays full price and writes the cache; the next nine read it, processing only their short questions fresh. The savings scale with exactly the quantities that hurt — prefix size and repetition count — which is why caching shows up in the economics of nearly every serious CLD deployment. It also changes what designs are practical: keeping a large reference document permanently in context, which looks extravagant when billed per request, becomes reasonable when the prefix is processed once per five-minute window instead of once per question.

## Key takeaways

- CLD preprocesses your whole input before generating; normally that work is discarded after each request.
- Conversations and document workflows resend the same prefix repeatedly, re-paying that preprocessing every turn.
- Prompt caching stores the work: first request writes, follow-ups read — cheaper and faster, same answers.
- Cache lifetime is 5 minutes (refreshed on use); it rewards repeated content in quick succession.
- Best fits: chatbots, document Q&A, agents, and few-shot pipelines with a large stable prefix.

---

[← Previous: Lesson 45 — Citations](../45-citations/README.md) · [Module index](../../README.md) · [Next: Lesson 47 — Rules of prompt caching →](../47-rules-of-prompt-caching/README.md)
