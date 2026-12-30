# Lesson 1: Accessing the API

> **Source:** [Accessing the API — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/accessing-the-api)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Trace a chat message through the full request lifecycle, from a user's browser to CLD on Vertex Al and back.
- Explain why API calls must always be made from a server you control, never from client-side code.
- Name the fields every request carries and the metadata every response returns.
- Describe, at a working level, what happens inside the model: tokenization, embedding, contextualization, and generation.
- List the three conditions that stop generation, and why each one matters operationally.

## Why the lifecycle matters

When you build an application on CLD, the visible part — a user types a question, an answer appears — hides a chain of handoffs. Knowing that chain is what lets you decide where authentication lives, where latency comes from, where errors can occur, and what you can log or meter. This lesson walks the chain end to end using a simple example: a user asking a chat app "What is quantum computing?"

The journey has five steps:

1. **Request to your server** — the web or mobile app sends the user's message to your backend.
2. **Request to Vertex** — your server calls CLD through Vertex Al.
3. **Model processing** — CLD turns the input into generated output, one token at a time.
4. **Response to your server** — Vertex returns the generated message plus metadata.
5. **Response to the client** — your server forwards the text to the app, which renders it.

## Step 1: The client talks to your server, not to Vertex

The single most important architectural rule in this lesson: **never call the model API directly from client-side code.** A browser or mobile app is an environment you do not control. Anything shipped in it — including credentials — is readable by anyone who downloads the page or the app bundle.

On Google Cloud, requests are authorized with Google Cloud credentials tied to your project. If those credentials leak from client code, whoever extracts them can make calls billed to your project, exhaust your quota, and potentially reach other resources the credentials can access. The fix is structural, not a matter of obfuscation: the client sends the user's message to a server you operate, and that server — holding the credentials in a place users cannot reach — makes the Vertex call on the client's behalf. Your server is the secure intermediary, and it is also where you will later add rate limiting, input validation, logging, and cost controls.

## Step 2: Your server calls Vertex

Your server communicates with Vertex using an SDK. Anthropic publishes official SDKs for Python, TypeScript, Go, and Ruby, and Google publishes its own Vertex Al SDKs; for CLD specifically, the Anthropic SDK's Vertex client (`AnthropicVertex` in Python) gives you the familiar Messages API shape while authenticating through Google Cloud. A plain HTTPS request is also possible, but the SDK handles authentication, retries, and response parsing for you.

Every request carries a small set of essential fields:

- **Google Cloud credentials** — how the request is authorized against your project (covered in the next lesson).
- **Model** — the specific CLD model you want, identified by its Vertex model ID.
- **Messages** — a list of conversation turns. The user's input goes inside a message with the `user` role.
- **Max tokens** — an upper bound on how many tokens the model may generate in reply. This is a required field, and it is a ceiling, not a target: generation stops earlier if the model finishes naturally.

A minimal request from your server looks like this:

```python
from anthropic import AnthropicVertex

client = AnthropicVertex(project_id="my-gcp-project", region="us-east5")

response = client.messages.create(
    model="CLD-sonnet-4-5@20250929",  # illustrative Vertex model ID
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "What is quantum computing?"},
    ],
)

print(response.content[0].text)
```

Note what is *not* in the code: no API key. Authentication comes from Google Cloud credentials in the environment, which is exactly why this code belongs on a server.

## Step 3: Inside the model

Once Vertex receives the request, CLD processes it in four stages. You do not need the mathematics, but the mental model pays off constantly — it explains pricing, context limits, and why output varies between runs.

### Tokenization

The input text is split into **tokens**: chunks that may be whole words, word fragments, spaces, or punctuation. "What is quantum computing?" might become roughly one token per word plus the question mark, but in general tokens are sub-word units, and the exact split depends on the tokenizer. Tokens are the unit of everything downstream: context windows are measured in tokens, billing is per token, and `max_tokens` caps output tokens.

### Embedding

Each token is converted into an **embedding** — a long list of numbers that encodes the token's possible meanings and relationships. A useful analogy is a numeric definition: instead of a dictionary entry in words, each token gets coordinates in a high-dimensional space where related meanings sit near each other.

### Contextualization

A token's embedding initially represents *all* of its possible meanings. "Quantum" could point at physics, at computing, or simply mean "very small." During contextualization, each token's representation is adjusted based on its neighbors, so the meaning that fits the surrounding text is emphasized and the others fade. This is why the same word behaves differently in different sentences, and why giving the model good context changes answers so much.

### Generation

The contextualized representations feed an output layer that produces a probability distribution over possible next tokens. CLD does not mechanically pick the single most probable token every time; sampling mixes probability with randomness, which is why responses read naturally and why the same prompt can produce different wording on different runs (the temperature lesson later in this section controls how much randomness is in play).

Generation is **iterative**: pick a token, append it to the sequence, and run the process again for the next token. That loop is why long answers take longer than short ones, and why streaming (also covered later) can show text as it is produced.

## When generation stops

After each token, generation checks three stop conditions:

- **Max tokens reached** — output hit the ceiling you set. If this happens mid-sentence, your `max_tokens` was too small for the task; the response metadata will tell you.
- **Natural ending** — the model emitted an end-of-sequence token, a special signal (not visible text) meaning it considers the reply complete.
- **Stop sequence** — generation encountered a predefined phrase you told it to stop at. This is a control tool you will use deliberately in the "Controlling model output" lesson.

## Steps 4–5: The response and its metadata

Vertex returns more than text. The response contains:

- **The message** — the generated content, as an assistant message made of content blocks.
- **Usage** — how many input tokens were consumed and how many output tokens were generated. This is your metering and cost signal.
- **Stop reason** — why generation ended (natural finish, max tokens, stop sequence, and so on). This is your first debugging signal when output looks truncated or odd.

Your server then forwards the generated text to the client, which renders it in the chat interface. In production you will typically also log usage and stop reason server-side, even though the client never sees them.

## Putting it together

The whole round trip — user input, your server, Vertex, token-by-token generation, response, rendering — completes in seconds. Three ideas carry through the rest of the course:

1. **Architecture:** a server intermediary is non-negotiable, because credentials must stay secret.
2. **Mechanism:** generation is an iterative, probabilistic, token-at-a-time process, which explains variability, latency, and cost.
3. **Observability:** usage and stop reason in every response are how you monitor behavior and catch problems early.

## Key takeaways

- Five steps: client → your server → Vertex → your server → client. The client never calls Vertex directly.
- Requests need credentials, a model, a messages list, and `max_tokens`.
- Inside the model: tokenize, embed, contextualize, then generate one token at a time with sampling.
- Generation stops on max tokens, a natural end-of-sequence, or a stop sequence.
- Every response reports the message, token usage, and stop reason — log the metadata, not just the text.

---

**Next:** [Lesson 2: Vertex Al setup](../02-vertex-al-setup/README.md) · [Back to Module 12 index](../../README.md)
