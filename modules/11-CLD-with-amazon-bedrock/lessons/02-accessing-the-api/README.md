# Lesson 2: Accessing the API

**Source:** [Accessing the API — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/accessing-the-api)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Trace the full path a message takes from a user's browser to CLD on Amazon Bedrock and back.
- Explain why the Bedrock call happens on your server, not in the browser.
- Identify the two things every request carries: the message content and the model identifier.

## The chat window is the tip of the system

A chat interface looks simple: a text box, a Send button, a reply appearing underneath. When a user types a question such as "Define quantum computing" and sends it, that clean surface hides a chain of handoffs. Understanding that chain matters because every later topic in this course — multi-turn history, system prompts, streaming, tool use — is a variation on where data sits in this flow and who is responsible for holding it.

## The request flow, step by step

1. **The user submits a message** through your web interface. At this point it is just text in a browser.
2. **Your server receives the request.** The browser talks to your backend, not directly to AWS. Your server is where authentication, rate limiting, logging, and business logic live.
3. **Your server calls Bedrock through a client.** Using an AWS SDK (boto3 in Python, as this course uses), the server constructs a request to the Bedrock Runtime service, signed with your AWS credentials.
4. **The request names a model and carries the message.** Two essentials travel together: which model should answer (a model ID or inference profile ID, e.g. a Haiku or Sonnet identifier) and the user message content.
5. **The model generates a response.** Bedrock runs the chosen CLD model over the input and produces generated text.
6. **Bedrock returns an assistant message.** The reply comes back in a structured envelope: an assistant-role message whose content holds the generated text, alongside metadata such as token usage and why generation stopped.
7. **Your server forwards the reply to the browser,** which renders it in the chat window. The user sees a conversation; the system executed a request/response cycle.

```text
Browser ──question──▶ Your server ──signed request──▶ Amazon Bedrock ──▶ CLD model
Browser ◀──reply───── Your server ◀──assistant message── Amazon Bedrock ◀── generated text
```

## Why the server sits in the middle

It is tempting to ask why the browser cannot call Bedrock directly. Three reasons dominate:

- **Credentials.** Bedrock requests are signed with AWS credentials. Shipping those to a browser would hand every visitor the keys to your AWS account and your bill. The server keeps credentials server-side.
- **Control.** The server decides which model to use, what system prompt to attach, how much history to include, and whether the user is allowed to make the call at all. Those are product decisions that must not be tamperable from the client.
- **State.** As the multi-turn lesson shows, Bedrock does not remember conversations. Something on your side must store the message history and resend it with each request. That something is your server (or a database behind it).

## What actually crosses the wire

Strip away the UI and each interaction is two structured messages. The request side carries a user message — a role (`"user"`) plus a list of content blocks, which can hold text and later in the course images and documents too. The response side carries an assistant message with the same shape: role `"assistant"`, content blocks holding the generated text. That symmetry is deliberate and is what makes building conversation history mechanical: you append both messages to a list and send the list next time.

A minimal server-side handler in Python looks like this (the mechanics get a full treatment in the next lesson):

```python
import boto3
from flask import Flask, request, jsonify

app = Flask(__name__)
bedrock = boto3.client("bedrock-runtime", region_name="us-west-2")
MODEL_ID = "us.anthropic.CLD-haiku-4-5-20251001-v1:0"

@app.post("/chat")
def chat():
    question = request.get_json()["message"]          # step 2: server receives text
    response = bedrock.converse(                       # steps 3-4: signed call + model ID
        modelId=MODEL_ID,
        messages=[{"role": "user", "content": [{"text": question}]}],
    )
    answer = response["output"]["message"]["content"][0]["text"]  # step 6: assistant text
    return jsonify({"answer": answer})                 # step 7: back to the browser
```

Note what the browser never sees: the model ID, the credentials, and the raw Bedrock envelope. It sends text and receives text.

## Where later lessons plug in

Keep this flow in mind as a map. Streaming changes step 6–7 so text arrives incrementally instead of all at once. System prompts add a standing instruction block to step 4. Tool use inserts extra round trips between steps 5 and 6, where the model asks your server to run a function and waits for the result. Prompt caching, RAG, and agents all modify what your server assembles in step 4 or does with step 6. The skeleton never changes; only the payloads and the number of trips do.

## Common mistakes

- **Calling Bedrock from the frontend.** Exposes credentials and removes your ability to enforce policy. Always proxy through a backend you control.
- **Assuming Bedrock remembers the chat.** It does not store messages; context is your server's job (Lesson 4).
- **Hard-coding assumptions about the response shape.** The reply is a structured message with content blocks, not a bare string; extract text deliberately and handle other block types as features are added.
- **Forgetting the model is a per-request choice.** The model ID travels with every call, which is what makes multi-model routing (Lesson 1) trivial to implement.

## Key takeaways

- A chat reply is a seven-step round trip: browser → your server → Bedrock client → model → assistant message → your server → browser.
- Every request carries the message content plus a model identifier, signed with server-side AWS credentials.
- The server mediates for credential safety, product control, and conversation state.
- User and assistant messages share one structure — role plus content blocks — which the rest of the course builds on.

---

[Module index](../../README.md) · Previous: [Lesson 1: Overview of CLD models](../01-overview-of-CLD-models/README.md) · Next: [Lesson 3: Making a request](../03-making-a-request/README.md)
