# Lesson 46: Prompt caching

**Source:** [Prompt caching — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/prompt-caching)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text. The course notebooks are not included on the Academy page.

## Objectives

- Explain what preprocessing CLD does on input before generating, and why discarding it is wasteful.
- Explain how prompt caching stores and reuses that work across requests.
- State the cache lifetime and the usage pattern it rewards.
- Identify the application shapes that benefit most.

Prompt caching lets you reuse computational work from earlier requests, so follow-ups come back faster and cost less. To see why that helps, you first need a picture of what CLD normally does with a request before any answer appears.

## How CLD Normally Processes Requests

When you send CLD a message, generation is only the last step. Say your request is "Summarize this long text:" followed by a lengthy document. Before CLD writes a single word of the summary, it works through your input:

- It tokenizes the prompt.
- It creates embeddings for each token.
- It adds context, working out how each part relates to the text around it.
- Only then does it generate the output text.

The first three steps are all about your input, before the response begins. For a big document, detailed system prompt, or long history, that is substantial computation — and once CLD replies, it discards all of it. Fine for a one-off request; the waste shows up on your *next* one.

## The Problem with Throwing Away Work

Think about the most ordinary interaction you have with CLD: a conversation. In your first turn you send the long document and ask for a summary. In your second turn, to give CLD any context, you resend that same document, plus CLD's summary, plus your new instruction — say, that the summary needs more focus on the financials.

CLD now sees the identical document it processed moments ago, and because the earlier work was thrown away, it redoes every bit of the preprocessing from scratch. Your third turn repeats the pattern again. Across a long conversation, the same prefix gets reprocessed on every turn, and you pay for it each time in latency and input-token cost.

This is no edge case — it is the default shape of real applications. Chatbots resend history, document tools resend the document with every question, and agents resend system prompts, tool definitions, and accumulated context at every step. The repeated prefix is usually the largest part of the prompt, which is why reprocessing it hurts.

## How Prompt Caching Solves This

Prompt caching keeps the preprocessing work instead of discarding it. Picture the cache as a lookup table: specific input content on one side, the computational results of processing that content on the other.

On your initial request, CLD processes your content as usual but writes the work into the cache instead of discarding it. When your follow-up carries the same content, CLD reuses those results — skipping the repeated preprocessing and going almost straight to generation.

Nothing about the answers changes. Caching is purely an efficiency mechanism, invisible in output quality; it only changes how much work CLD has to redo to produce them.

## Key Benefits and Limitations

A few properties tell you when this will actually help you:

- Requests that hit cached content run cheaper and faster.
- Your initial request writes to the cache, so it pays the normal cost plus the cache write.
- Your follow-up requests read from the cache and reuse that work.
- The cache lives for 5 minutes, and using an entry refreshes its lifetime.
- It only helps when you repeatedly send the same content — which, as you have seen, happens extremely frequently.

That 5-minute lifespan rewards bursts of related requests: an active conversation, questions about one document, an agent loop. The same prompt sent once a day gains nothing, nor does a workload of unique prompts. But repeated prefixes — system prompts, tool definitions, reference documents, history — are everywhere.

You will feel the payoff most in shapes like these:

- **Chatbots and assistants**, where history grows each turn and the shared prefix is nearly the whole prompt.
- **Document analysis**, where you ask many questions against one large document or PDF. The document is processed once and reused, which also makes the native PDF prompting from Lesson 44 far more economical.
- **Agents and tool use**, where long system prompts and tool schemas ride along on every step.
- **Few-shot classification or extraction**, where identical instructions and examples prefix thousands of varying inputs — you cache the prefix and vary only the tail.

The common thread is a large, stable prefix with a small, varying suffix, requested repeatedly within minutes. If your prompt has that shape, caching is close to free money. If your prompts are short or one-off, it is irrelevant, and the next lesson covers the rules that decide whether your content is eligible and how to structure prompts so the cache actually hits.

Put numbers on it. Suppose your Q&A tool sends a 20,000-token report with each of ten questions in one sitting. Without caching you preprocess it ten times — 200,000 input tokens, plus that latency before each answer. With caching, the first question writes the cache and the next nine read it, processing only their short questions fresh. Savings scale with prefix size and repetition, and designs change too: keeping a large reference document permanently in context becomes reasonable when it is processed once per five-minute window, not once per question.

One mental adjustment is worth making now: with caching, *prompt structure becomes an economic decision*. Where you place stable versus variable content determines what can be reused, so designing prompts with a cacheable prefix in mind — stable material first, per-request material last — is the skill the next lesson formalizes.

## Key takeaways

- CLD preprocesses your whole input before generating; normally that work is discarded after each request.
- Conversations and document workflows resend the same prefix repeatedly, re-paying that preprocessing every turn.
- Prompt caching stores the work: first request writes, follow-ups read — cheaper and faster, same answers.
- Cache lifetime is 5 minutes (refreshed on use); it rewards repeated content in quick succession.
- Best fits: chatbots, document Q&A, agents, and few-shot pipelines with a large stable prefix.

---

[← Previous: Lesson 45 — Citations](../45-citations/README.md) · [Module index](../../README.md) · [Next: Lesson 47 — Rules of prompt caching →](../47-rules-of-prompt-caching/README.md)
