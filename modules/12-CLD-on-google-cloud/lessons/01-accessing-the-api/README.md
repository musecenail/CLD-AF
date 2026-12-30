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

When you build an application with CLD, it helps to picture the whole round trip a message makes. Follow that trip once and you will find it easier to design your system, place your credentials, and track down problems later.

So let's trace it. A user opens your chat app and types a question: "What is quantum computing?"

## The Complete Request Flow

That one question passes through five stages on its way to an answer:

1. **Request to Server** — your web or mobile app sends the message to your backend.
2. **Request to Vertex** — your server calls CLD through Vertex Al.
3. **Model Processing** — CLD turns the input into output, one token at a time.
4. **Response to Server** — Vertex hands the finished message, plus metadata, back to your server.
5. **Response to Client** — your server passes the text to the app, which displays it.

Each stage is simple on its own. Together they explain where authentication lives, where latency comes from, where errors can occur, and what you can log or meter.

## Why You Need a Server

Here is the rule to remember from this lesson: your client code should never call the model API itself.

- API requests need secret credentials, and secrets need a safe home.
- Anything shipped to a browser or a phone can be read by whoever downloads it.
- Your server sits between your app and Vertex as a secure intermediary.

On Google Cloud, your requests are authorized with credentials tied to your project. If those credentials leak out of client code, someone else can make calls billed to your project, burn through your quota, and possibly reach other resources those credentials can touch.

Obfuscating the credentials does not fix this. The fix is structural: the client sends the user's message to a server you operate, and that server — holding the credentials where users cannot reach them — makes the Vertex call for the client.

Your server earns its keep in other ways too. It is where you will later add rate limiting, input validation, logging, and cost controls.

## Making the API Request

From your server, you talk to Vertex through an SDK. Anthropic publishes official SDKs for Python, TypeScript, Go, and Ruby, and Google publishes its own Vertex Al SDKs. For CLD specifically, the Anthropic SDK's Vertex client (`AnthropicVertex` in Python) gives you the familiar Messages API shape while authenticating through Google Cloud.

A plain HTTPS request works too, but the SDK handles authentication, retries, and response parsing for you, so you will rarely want to go lower-level.

Every request you send carries a small set of essential fields:

- **Google Cloud credentials** — how the request is authorized against your project. You will set these up in the next lesson.
- **Model** — the specific CLD model you want, named by its Vertex model ID.
- **Messages** — a list of conversation turns. The user's input goes inside a message with the `user` role.
- **Max tokens** — an upper bound on how many tokens the model may generate in reply.

That last field is required, and it is a ceiling, not a target. Generation stops earlier if the model finishes naturally.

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

Notice what is *not* in the code: there is no API key. Authentication comes from Google Cloud credentials in the server's environment, which is exactly why this code belongs on a server.

## Inside CLD: Text Generation Process

Once Vertex receives your request, CLD works through four stages: tokenization, embedding, contextualization, and generation. You do not need the mathematics, but this mental model pays off constantly — it explains pricing, context limits, and why output varies between runs.

### Tokenization

First, CLD splits your input text into **tokens**: chunks that may be whole words, word fragments, spaces, or punctuation.

"What is quantum computing?" might come out as roughly one token per word, plus the question mark. In general, though, tokens are sub-word units, and the exact split depends on the tokenizer.

Tokens are the unit of everything downstream. Context windows are measured in tokens, billing is per token, and `max_tokens` caps output tokens.

### Embedding

Next, each token becomes an **embedding** — a long list of numbers that encodes the token's possible meanings and relationships.

A useful analogy is a numeric definition. Instead of a dictionary entry written in words, each token gets coordinates in a high-dimensional space, where related meanings sit near each other.

### Contextualization

A token's embedding starts out representing *all* of its possible meanings. "Quantum" could point at physics, at computing, or simply mean "very small."

During contextualization, each token's representation is adjusted based on its neighbors. The meaning that fits the surrounding text gets emphasized, and the others fade.

This is why the same word behaves differently in different sentences — and why giving the model good context changes its answers so much.

### Generation

The contextualized representations then feed an output layer, which produces a probability distribution over possible next tokens.

CLD does not mechanically pick the single most probable token every time. Sampling mixes probability with randomness, which is why responses read naturally, and why the same prompt can produce different wording on different runs. The temperature lesson later in this section controls how much randomness is in play.

Generation is **iterative**: pick a token, append it to the sequence, and run the process again for the next token.

That loop is why long answers take longer than short ones. It is also why streaming, covered later, can show you text as it is produced instead of making you wait for the end.

## When Generation Stops

After each token, CLD checks whether it should keep going. Three conditions can end generation:

- **Max tokens reached** — the output hit the ceiling you set. If that happens mid-sentence, your `max_tokens` was too small for the task, and the response metadata will tell you so.
- **Natural ending** — the model emitted an end-of-sequence token, a special signal (not visible text) meaning it considers the reply complete.
- **Stop sequence** — generation ran into a predefined phrase you told it to stop at. This is a control tool you will use deliberately in the "Controlling model output" lesson.

## The Response

Vertex sends back more than text. The response your server receives contains:

- **The message** — the generated content, as an assistant message made of content blocks.
- **Usage** — how many input tokens were consumed and how many output tokens were generated. This is your metering and cost signal.
- **Stop reason** — why generation ended: natural finish, max tokens, stop sequence, and so on. This is your first debugging signal when output looks truncated or odd.

Your server then forwards the generated text to the client, which renders it in the chat interface. In production you will typically also log usage and stop reason server-side, even though the client never sees them.

## The Complete Picture

The whole round trip — user input, your server, Vertex, token-by-token generation, response, rendering — completes in seconds. Three ideas from it carry through the rest of the course:

1. **Architecture:** a server intermediary is non-negotiable, because credentials must stay secret.
2. **Mechanism:** generation is an iterative, probabilistic, token-at-a-time process, which explains variability, latency, and cost.
3. **Observability:** usage and stop reason in every response are how you monitor behavior and catch problems early.

Keep those three in mind and the rest of the API will feel like variations on a theme you already understand.

## Key takeaways

- Five steps: client → your server → Vertex → your server → client. The client never calls Vertex directly.
- Requests need credentials, a model, a messages list, and `max_tokens`.
- Inside the model: tokenize, embed, contextualize, then generate one token at a time with sampling.
- Generation stops on max tokens, a natural end-of-sequence, or a stop sequence.
- Every response reports the message, token usage, and stop reason — log the metadata, not just the text.

---

**Next:** [Lesson 2: Vertex Al setup](../02-vertex-al-setup/README.md) · [Back to Module 12 index](../../README.md)
