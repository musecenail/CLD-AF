# Lesson 2: Accessing the API

**Source:** [Accessing the API — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/accessing-the-api)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Trace the full path a message takes from a user's browser to CLD on Amazon Bedrock and back.
- Explain why the Bedrock call happens on your server, not in the browser.
- Identify the two things every request carries: the message content and the model identifier.

In this lesson, you will follow a message from your user's browser to CLD on Amazon Bedrock and back. You will see why your server sits in the middle of that flow. You will also see what your request and the response actually contain.

## How Chat Applications Work

A chat interface looks simple. You see a text box, a Send button, and a reply underneath.

When your user types a question such as "Define quantum computing" and sends it, that simple surface hides a chain of handoffs. You need to understand that chain, because every later topic in this course builds on it. Multi-turn history, system prompts, streaming, and tool use are all variations on where data sits in this flow and who is responsible for holding it.

You might wonder why the browser cannot call Bedrock directly. There are three main reasons your server sits in the middle:

- **Credentials.** Bedrock requests are signed with your AWS credentials. If you ship those credentials to a browser, you hand every visitor the keys to your AWS account and your bill. Your server keeps credentials on the server side.
- **Control.** Your server decides which model to use, what system prompt to attach, how much history to include, and whether the user is allowed to make the call at all. These are product decisions. Your users must not be able to tamper with them from the client.
- **State.** As you will see in the multi-turn lesson, Bedrock does not remember conversations. Something on your side has to store the message history and resend it with each request. That something is your server, or a database behind it.

Calling Bedrock from the frontend is a common mistake. It exposes your credentials and removes your ability to enforce policy. Always go through a backend you control.

## The Request Flow

Here is how a single message moves through the system, step by step:

1. **The user submits a message** through your web interface. At this point, it is just text in a browser.
2. **Your server receives the request.** The browser talks to your backend, not directly to AWS. Your server is where authentication, rate limiting, logging, and business logic live.
3. **Your server calls Bedrock through a client.** Using an AWS SDK — boto3 in Python, as this course uses — your server builds a request to the Bedrock Runtime service and signs it with your AWS credentials.
4. **The request names a model and carries the message.** Two essentials travel together: which model should answer (a model ID or inference profile ID, for example a Haiku or Sonnet identifier) and the user message content.
5. **The model generates a response.** Bedrock runs the CLD model you chose over the input and produces generated text.
6. **Bedrock returns an assistant message.** The reply comes back in a structured envelope: an assistant-role message whose content holds the generated text, plus metadata such as token usage and why generation stopped.
7. **Your server forwards the reply to the browser,** which renders it in the chat window. Your user sees a conversation. Your system executed a request/response cycle.

```text
Browser ──question──▶ Your server ──signed request──▶ Amazon Bedrock ──▶ CLD model
Browser ◀──reply───── Your server ◀──assistant message── Amazon Bedrock ◀── generated text
```

If you strip away the UI, each interaction is two structured messages. Your request carries a user message: a role (`"user"`) plus a list of content blocks. Those blocks can hold text now, and later in the course they will hold images and documents too.

The response carries an assistant message with the same shape: role `"assistant"`, with content blocks holding the generated text. That symmetry is deliberate. It is what makes building conversation history mechanical: you append both messages to a list and send the list next time.

Here is what a minimal server-side handler looks like in Python. You will work through the mechanics in full in the next lesson:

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

Notice what the browser never sees: the model ID, your credentials, and the raw Bedrock envelope. It sends text and receives text.

Keep this flow in mind as a map for the rest of the course. Streaming changes steps 6–7 so text arrives a little at a time instead of all at once. System prompts add a standing instruction block to step 4. Tool use adds extra round trips between steps 5 and 6, where the model asks your server to run a function and waits for the result. Prompt caching, RAG, and agents all change what your server assembles in step 4 or does with step 6. The skeleton stays the same. Only the payloads and the number of trips change.

Watch for a few mistakes as you build this. Do not assume Bedrock remembers the chat — it does not store messages, so context is your server's job (Lesson 4). Do not hard-code assumptions about the response shape: the reply is a structured message with content blocks, not a bare string, so extract the text deliberately and handle other block types as you add features. And remember that the model is a per-request choice. The model ID travels with every call, which is what makes multi-model routing from Lesson 1 easy to implement.

## Key takeaways

- A chat reply is a seven-step round trip: browser → your server → Bedrock client → model → assistant message → your server → browser.
- Every request carries the message content plus a model identifier, signed with server-side AWS credentials.
- The server mediates for credential safety, product control, and conversation state.
- User and assistant messages share one structure — role plus content blocks — which the rest of the course builds on.

---

[Module index](../../README.md) · Previous: [Lesson 1: Overview of CLD models](../01-overview-of-CLD-models/README.md) · Next: [Lesson 3: Making a request](../03-making-a-request/README.md)
