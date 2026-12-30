# Lesson 4: Multi-turn conversations

**Source:** [Multi-Turn conversations — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/multi-turn-conversations)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain why Bedrock and CLD keep no conversation state between calls.
- Maintain a message list in your own code and resend the full history each turn.
- Write small helper functions for appending user/assistant messages and making the call.
- State the role-alternation rule and why it exists.

In this lesson, you will build a multi-turn conversation with CLD on Amazon Bedrock. You will see why you have to keep the conversation history in your own code. You will also write small helper functions that make that pattern easy to follow.

## No Message Storage

Ask "What's 1 + 1?", get "2", then ask "And 3 more?" In a chat UI, the model understands that you mean 2 + 3. It is natural to assume the service remembered the exchange.

It did not. **Neither Bedrock nor CLD stores any of your messages or its replies.** Every API call is independent. Each call starts from exactly what you send in that call, and nothing more.

You create the conversational illusion entirely on your side. Your application keeps the history and replays it with each new request.

Once you see that, a lot of API behavior makes sense. Long conversations cost more per turn because you resend, and pay to process, the whole history every time. And when "the model forgot what I said," the cause is almost always a bug in your history management, not the model.

Do not expect server-side memory. There is none. If a message is not in the list you send, the model does not know it.

## Why Context Matters

Here is what happens without context. Send only "And 3 more?" as a standalone request, and CLD has no antecedent for "more." It will still produce something, but the answer will be a guess at what you might mean, or a request for clarification. The model cannot recover information that was never in your request.

Now send the full sequence instead — user: "What's 1 + 1?", assistant: "1 + 1 is 2", user: "And 3 more?" The follow-up resolves right away: 2 + 3 = 5.

Context is not a nice-to-have. It is the entire mechanism that makes a conversation coherent.

## Building Conversation Context

Building context comes down to three habits:

1. Keep a `messages` list in your code, one per conversation or session.
2. Append each user message before you call, and each assistant reply after.
3. Send the complete list on every call.

Because user and assistant messages share one structure (Lesson 3), appending works the same way for both. Keep the history scoped to one conversation. If you mutate a shared list across users or sessions, their conversations will bleed into each other.

Resending history has two costs you should plan for early. First, your token cost per turn grows with conversation length, because your input tokens include the entire replayed history. Prompt caching, in a later section, exists largely to soften this. Second, every model has a context window, a maximum total size for history plus reply. Very long conversations eventually need trimming or summarization.

Neither concern changes the basic pattern. They just mean that "append forever" is a starting point, not a production strategy.

## Helper Functions for Message Management

Small helper functions keep the bookkeeping tidy. Here is how you set them up:

```python
import boto3

bedrock = boto3.client("bedrock-runtime", region_name="us-west-2")
MODEL_ID = "us.anthropic.CLD-haiku-4-5-20251001-v1:0"

def add_user_message(messages: list, text: str) -> None:
    messages.append({"role": "user", "content": [{"text": text}]})

def add_assistant_message(messages: list, text: str) -> None:
    messages.append({"role": "assistant", "content": [{"text": text}]})

def chat(messages: list) -> str:
    response = bedrock.converse(modelId=MODEL_ID, messages=messages)
    return response["output"]["message"]["content"][0]["text"]
```

One note for later: once tool use and images enter the picture, preserve the full content blocks. Do not store only the extracted text you printed.

## Implementing Multi-Turn Conversations

With those helpers, a two-turn conversation is just disciplined list management:

```python
messages = []

add_user_message(messages, "What's 1 + 1?")
answer = chat(messages)
add_assistant_message(messages, answer)

add_user_message(messages, "And 3 more added to that?")
answer = chat(messages)
print(answer)  # reasons from 2, arrives at 5
```

The step people forget most often is appending the assistant's reply. If you only accumulate user messages, the model sees a monologue of questions with no answers. It will behave accordingly, often re-answering earlier questions or losing the thread entirely.

## Message Role Alternation

Your message list must alternate: user → assistant → user → assistant. Two user messages in a row, or two assistant messages in a row, breaks the API's expectations.

This mirrors natural dialogue. It also gives the model a clear signal about who said what. Here is what that means in practice:

- If your user sends two messages before the model replies, merge them into one user message. Use multiple content blocks, or concatenated text, instead of appending twice.
- If you want to inject information mid-conversation — a retrieved document, a tool result — put it in a user-turn payload. Tool results have their own block type, which you will cover in the tool-use section. Do not add it as a second consecutive assistant message.
- Your list should normally end with a user message when you call `converse`, because that is the turn you want answered. Deliberately ending with a partial assistant message is the prefill technique, which you will cover in Lesson 8.

## Key takeaways

- Bedrock/CLD are stateless: no messages are stored between calls.
- Your code owns the conversation: maintain the list, append both sides, resend everything each turn.
- Helper functions for appending and calling keep the pattern clean and hard to get wrong.
- Roles must alternate user/assistant; merge same-role content instead of stacking it.

---

[Module index](../../README.md) · Previous: [Lesson 3: Making a request](../03-making-a-request/README.md) · Next: [Lesson 5: System prompts](../05-system-prompts/README.md)
