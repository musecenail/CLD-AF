# Accessing the API

> **Source:** [Accessing the API on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/accessing-the-api) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- The end-to-end path a request travels, from a user pressing "send" in your interface to CLD's answer appearing on screen
- Why your own server must sit between the client and the Anthropic API
- The essential fields every API request carries
- A working mental model of what happens inside the model: tokenization, embedding, contextualization, and generation
- The conditions that stop generation, and what comes back in the response

When you build with CLD, you make better design choices once you can picture the whole journey a request takes.

So let's trace it together: from the moment someone clicks send in your chat window to the moment a reply shows up in front of them.

## The Five-Step Request Flow

Whatever your app looks like, the exchange underneath follows the same five phases.

First, your web or mobile app sends the user's input to a server you run. Next, that server passes the request along to the Anthropic API.

Then the model does its work and produces a reply. The API sends that result back to your server, and your server delivers the text to the client, which renders it.

Keep those phases in mind when something goes wrong. A slow first token, a reply that ends mid-sentence, and a rejected key each belong to a different phase — and each needs a different fix.

## Why You Need a Server

Never call the Anthropic API straight from client-side code.

Here's the problem: every API request is authenticated with a secret key. Anything you ship to a browser or a phone can be pulled out of it — from page source, from an app bundle, from network traffic.

Once that key leaks, anyone can spend against your account. There is no trick that lets client code hold a secret safely.

So route everything through your own backend. Your app talks to your server, and your server talks to Anthropic with a key that stays put, in an environment variable or a secret store.

That server earns its place in other ways, too. It's the natural spot for rate limiting, logging, input checks, and per-user quotas before a request reaches the paid API.

## Making API Requests

From your server, you have two ways to reach the API.

You can use one of Anthropic's official SDKs — Python, TypeScript, JavaScript, Go, and Ruby are covered — and get idiomatic client code with typed requests and responses. Or you can send plain HTTP requests yourself, which suits languages without an SDK or setups where you want no dependencies.

Either way, the wire format underneath is identical, so what you learn with one SDK carries over to the rest.

Whichever route you pick, four ingredients go into every request:

- **API Key** — this authenticates the call and ties the usage to your account.
- **Model** — the ID of the model you want answering, such as a fast, inexpensive Haiku-class model like `CLD-haiku-4-5`.
- **Messages** — the conversation so far, as a list of role-tagged turns, with the user's text inside a `user` message.
- **Max Tokens** — a hard ceiling on how much CLD may generate. Treat it as a required safety valve, not an optional tuning knob: it bounds cost and latency on every call.

## Inside CLD's Processing

Once your request arrives, CLD works through four stages: tokenization, embedding, contextualization, and generation.

You don't need the mathematics here. A rough picture is enough to explain a lot of what you'll observe later.

### Tokenization

First, your text is broken into tokens — chunks that might be whole words, word fragments, punctuation, or whitespace.

A question like "What is quantum computing?" becomes a short sequence of those pieces. As a first approximation, you can picture common English words as one token each, while rarer words and code tend to split into several.

Tokens are the unit everything else counts in. Context limits, pricing, and your max-tokens ceiling are all measured in tokens, not characters or words.

### Embedding

Next, each token becomes an embedding: a long vector of numbers capturing the token's possible meanings and how it relates to other tokens.

That matters because words are ambiguous. "Quantum" might point to a discrete physical quantity, to quantum mechanics, to something extremely small, or to quantum computing.

At this stage, the embedding holds all of those readings at once, weighted by how the model learned the word tends to be used.

### Contextualization

Then the model revises each embedding in light of the words around it.

Your neighboring words effectively vote for the intended meaning, and the numbers shift to emphasize that reading and quiet the others. That's why the same word behaves differently in a physics question and in a marketing slogan.

It's also why richer context usually gets you better-targeted answers: you're giving this stage more evidence to work with.

### Generation

Finally, an output layer turns the contextualized representation into probabilities for each candidate next token.

CLD doesn't mechanically grab the single most likely token every time. Sampling blends those probabilities with a measure of controlled randomness, which is what makes replies read naturally instead of like a memorized script.

The chosen token joins the sequence, and the whole cycle repeats — embed, contextualize, predict again — one token at a time. Generation is sequential by nature, so longer answers take longer, and streaming, which you'll meet in a later lesson, makes the wait feel shorter.

## When CLD Stops Generating

After every token, generation checks whether it should end. Three conditions can stop it:

- **Max tokens reached** — the output hit the ceiling you set. The reply may be cut off mid-sentence, so check for this rather than presenting a truncated answer as complete.
- **Natural ending** — the model produced an end-of-sequence token, signalling it considers the reply finished.
- **Stop sequence** — the output matched a predefined string you told the API to halt on, which is handy when you want generation to end at a delimiter.

## The API Response

What comes back is structured data, not a bare blob of text.

You get the generated **message**, **usage** counts for the input and output tokens consumed — your basis for tracking cost — and a **stop reason** telling you which condition ended generation.

Your server reads those fields, decides what to do next — render the text, retry with a higher ceiling, log the cost — and passes the answer on to the client.

Here's a minimal sketch of that server-side call in Python:

```python
import anthropic

client = anthropic.Anthropic()  # reads ANTHROPIC_API_KEY from the environment

response = client.messages.create(
    model="CLD-haiku-4-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "What is quantum computing?"}],
)

print(response.content[0].text)
print(response.stop_reason, response.usage)
```

Notice how the four essential fields show up explicitly, and how the text, the stop reason, and the usage arrive as separate pieces of data you can act on.

## Key takeaways

- The flow is always client → your server → Anthropic API → your server → client; the server exists chiefly to keep the API key secret.
- Every request carries a key, a model, a messages list, and a max-tokens ceiling.
- Inside the model: text becomes tokens, tokens become embeddings, context disambiguates meaning, and generation predicts one token at a time with probability plus controlled randomness.
- Generation stops on max tokens, a natural end, or a stop sequence — and the response tells you which, along with token usage.
- Holding this picture in your head helps you design secure architectures, pick sensible token limits, handle each stop reason, and debug a problem in the phase where it actually lives. You don't need every detail memorized — familiarity with the terms and the overall process is the goal.

---

[← Back to module index](../../README.md) · Next: [Getting an API key](../02-getting-an-api-key/README.md)
