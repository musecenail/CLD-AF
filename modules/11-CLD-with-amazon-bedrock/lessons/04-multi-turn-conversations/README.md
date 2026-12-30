# Lesson 4: Multi-turn conversations

**Source:** [Multi-Turn conversations — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/multi-turn-conversations)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain why Bedrock and CLD keep no conversation state between calls.
- Maintain a message list in your own code and resend the full history each turn.
- Write small helper functions for appending user/assistant messages and making the call.
- State the role-alternation rule and why it exists.

## The statelessness surprise

Ask "What's 1 + 1?", get "2", then ask "And 3 more?" — in a chat UI the model understands you mean 2 + 3. It is natural to assume the service remembered the exchange. It did not. **Neither Bedrock nor CLD stores any of your messages or its replies.** Every API call is independent and starts from exactly what you send in that call, nothing more.

The conversational illusion is manufactured entirely on your side: your application keeps the history and replays it with each new request. Once you internalize that, a lot of API behavior stops being mysterious — including why long conversations cost more per turn (you resend, and pay to process, the whole history every time) and why "the model forgot what I said" is almost always a bug in your history management, not the model.

## What happens without context

Send only "And 3 more?" as a standalone request and CLD has no antecedent for "more." It will still produce something — models are obliging that way — but the answer will be a guess at what you might mean, or a request for clarification. The model cannot recover information that was never in the request.

Send the full sequence instead — user: "What's 1 + 1?", assistant: "1 + 1 is 2", user: "And 3 more?" — and the follow-up resolves trivially: 2 + 3 = 5. Context is not a nice-to-have; it is the entire mechanism of conversational coherence.

## The pattern: own the list

Multi-turn support reduces to three habits:

1. Keep a `messages` list in your code (per conversation/session).
2. Append each user message before calling, and each assistant reply after.
3. Send the complete list on every call.

Because user and assistant messages share one structure (Lesson 3), appending is uniform. Small helpers keep the bookkeeping tidy:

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

A two-turn conversation is then just disciplined list management:

```python
messages = []

add_user_message(messages, "What's 1 + 1?")
answer = chat(messages)
add_assistant_message(messages, answer)

add_user_message(messages, "And 3 more added to that?")
answer = chat(messages)
print(answer)  # reasons from 2, arrives at 5
```

The critical step people forget is appending the assistant's reply. If you only accumulate user messages, the model sees a monologue of questions with no answers and will behave accordingly — often re-answering earlier questions or losing the thread entirely.

## Role alternation

The message list must alternate: user → assistant → user → assistant. Two user messages in a row, or two assistant messages in a row, violates the API's expectations. This mirrors natural dialogue and gives the model an unambiguous signal about who said what. Practical consequences:

- If a user sends two messages before the model replies, merge them into one user message (multiple content blocks, or concatenated text) rather than appending twice.
- If you want to inject information mid-conversation — a retrieved document, a tool result — it goes in as part of a user-turn payload (tool results have their own block type, covered in the tool-use section), not as a second consecutive assistant message.
- The list should normally end with a user message when you call `converse`, since that is the turn you want answered. (Deliberately ending with a partial assistant message is the prefill technique, covered in Lesson 8.)

## Costs and limits hiding in the pattern

Resending history has two implications worth designing around early. First, token cost per turn grows with conversation length, because input tokens include the entire replayed history; prompt caching (a later section) exists largely to soften this. Second, every model has a context window — a maximum total size for history plus reply — so very long conversations eventually need trimming or summarization strategies. Neither concern changes the basic pattern; they just mean "append forever" is a starting point, not a production strategy.

## Common mistakes

- **Expecting server-side memory.** There is none; if it is not in the list, the model does not know it.
- **Forgetting to append assistant replies**, producing a history of unanswered questions.
- **Breaking alternation** with consecutive same-role messages instead of merging.
- **Mutating a shared list across users/sessions.** History is per-conversation state; scope it accordingly.
- **Storing only extracted text when blocks matter.** Once tool use and images enter the picture, preserve the full content blocks, not just the text you printed.

## Key takeaways

- Bedrock/CLD are stateless: no messages are stored between calls.
- Your code owns the conversation: maintain the list, append both sides, resend everything each turn.
- Helper functions for appending and calling keep the pattern clean and hard to get wrong.
- Roles must alternate user/assistant; merge same-role content instead of stacking it.

---

[Module index](../../README.md) · Previous: [Lesson 3: Making a request](../03-making-a-request/README.md) · Next: [Lesson 5: System prompts](../05-system-prompts/README.md)
