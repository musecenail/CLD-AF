# Accessing the API

> **Source:** [Accessing the API on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/accessing-the-api) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- The end-to-end path a request travels, from a user pressing "send" in your interface to CLD's answer appearing on screen
- Why your own server must sit between the client and the Anthropic API
- The essential fields every API request carries
- A working mental model of what happens inside the model: tokenization, embedding, contextualization, and generation
- The conditions that stop generation, and what comes back in the response

## The request lifecycle in five steps

Every CLD-powered interaction, however simple it looks in the UI, follows the same five phases:

1. **Request to your server.** The web or mobile app sends the user's input to a backend you control.
2. **Request to the Anthropic API.** Your server packages that input into an API call and sends it to Anthropic.
3. **Model processing.** CLD reads the input and generates a reply token by token.
4. **Response to your server.** The API returns the generated message plus metadata about the exchange.
5. **Response to the client.** Your server forwards the text (or a processed version of it) back to the app, which renders it.

Knowing which phase you are in at any moment is what lets you debug sensibly: a slow first token, a truncated answer, and an authentication failure each live in a different phase and have different fixes.

## Why a server is non-negotiable

It is tempting to call the API straight from browser or mobile code and skip building a backend. Do not do this. API calls are authenticated with a secret API key, and anything shipped to a client can be extracted from that client — from page source, from an app bundle, from network traffic. A leaked key lets a stranger run up usage on your account, and there is no way to make client-side code keep a secret.

The safe shape is always: client → your server → Anthropic API. The key lives only on the server, in an environment variable or secret store, and the client never sees it. Your server also becomes the natural place to add rate limiting, logging, input validation, and per-user quotas before requests reach the paid API.

## Making the call: SDK or HTTP

Your server can talk to the API in two ways. Anthropic publishes official SDKs for Python, TypeScript, JavaScript, Go, and Ruby; these wrap the HTTP endpoints in idiomatic client libraries with typed request and response objects. Alternatively, you can send plain HTTP requests yourself, which is reasonable in languages without an SDK or when you want zero dependencies. Either way, the wire format is the same, so concepts learned with one SDK transfer to the others.

Whichever route you choose, every request needs four essential ingredients:

- **API key** — identifies and authenticates your account.
- **Model** — which CLD model should handle the request, named by its model ID (for example, a Haiku-class model for fast, cheap work).
- **Messages** — the conversation so far, as a list of role-tagged turns; the user's text goes in a `user` message.
- **Max tokens** — a hard ceiling on how many tokens CLD may generate in reply. This is a required safety valve, not an optional tuning knob: it bounds cost and latency on every call.

## Inside the model: four stages

You do not need the mathematics, but a rough picture of the pipeline explains a lot of CLD's observable behavior.

### Tokenization

The input text is split into tokens — chunks that may be whole words, word fragments, punctuation, or whitespace. A sentence like a question about quantum computing becomes a short sequence of such pieces. Tokens are the unit everything else works in: context limits, pricing, and the max-tokens ceiling are all counted in tokens, not characters or words. As a rough intuition, common English words are often one token each, while rare words and code split into several.

### Embedding

Each token is converted into an embedding: a long vector of numbers encoding the token's possible meanings and its relationships to other tokens. This matters because words are ambiguous. "Quantum" can point at a discrete physical quantity, at quantum mechanics, at something extremely small, or at quantum computing. The embedding initially holds all of these possibilities at once, weighted by how the model learned the word is used.

### Contextualization

The model then refines each embedding in light of its neighbors. Surrounding words vote, in effect, for which meaning is intended here, and the numerical representation shifts to emphasize that reading and suppress the others. This is why the same word behaves differently in a physics question and a marketing slogan, and why giving CLD more context generally produces better-targeted answers: you are giving contextualization more evidence to work with.

### Generation

Finally, an output layer turns the contextualized representation into a probability distribution over possible next tokens. CLD does not mechanically pick the single most probable token every time; sampling mixes probability with controlled randomness, which is what makes replies read naturally rather than like a memorized script. The chosen token is appended to the sequence, and the whole process repeats — re-embed, re-contextualize, predict again — one token at a time, until a stop condition fires. Generation is therefore inherently sequential, which is why longer answers take longer and why streaming (a later lesson) improves perceived responsiveness.

## When generation stops

After each token, generation ends if any of three conditions holds:

- **Max tokens reached** — output hit the ceiling you set. The reply may be cut off mid-sentence; your code should detect this rather than present a truncated answer as complete.
- **Natural ending** — the model emitted an end-of-sequence token, meaning it considers the reply finished.
- **Stop sequence** — the output matched a predefined string you told the API to halt on, useful when you want generation to end at a delimiter.

## What comes back

The API response is structured data, not just a blob of text. It contains the generated **message**, **usage** counts (input and output tokens consumed — your basis for cost tracking), and a **stop reason** telling you which of the conditions above ended generation. Your server reads these fields, decides what to do (render, retry with a higher token ceiling, log the cost), and passes the text on to the client.

A minimal sketch of the server-side call in Python:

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

Note how the four essential fields appear explicitly, and how the response gives you the text, the stop reason, and usage as separate pieces of data.

## Key takeaways

- The flow is always client → your server → Anthropic API → your server → client; the server exists chiefly to keep the API key secret.
- Every request carries a key, a model, a messages list, and a max-tokens ceiling.
- Inside the model: text becomes tokens, tokens become embeddings, context disambiguates meaning, and generation predicts one token at a time with probability plus controlled randomness.
- Generation stops on max tokens, a natural end, or a stop sequence — and the response tells you which, along with token usage.

---

[← Back to module index](../../README.md) · Next: [Getting an API key](../02-getting-an-api-key/README.md)
