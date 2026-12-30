# Lesson 4: Multi-turn Conversations

> **Source:** [Multi-turn conversations — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/multi-turn-conversations)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain why the Messages API is stateless and what that forces your application to do.
- Maintain a conversation history list in your own code and resend it with every request.
- Write small helper functions for appending user turns, appending assistant turns, and making the call.
- Predict what goes wrong when history is omitted, truncated carelessly, or formatted with the wrong roles.
- Reason about the cost and context implications of resending a growing history.

## The core fact: CLD remembers nothing between calls

The API has no session and no memory. Each request is processed in isolation: CLD sees exactly the `messages` list in that request and nothing from any earlier request. The chat products built on CLD feel conversational because the application around the model stores the transcript and replays it — the model itself is not holding state for you.

The failure mode is easy to picture. Ask "What is quantum computing? Answer in one sentence" and you get a good definition. Then, in a second independent request, ask "Write another sentence." CLD has no idea another sentence about *what* — there is no earlier sentence in the request — so it produces a sentence about something arbitrary. Nothing is broken; the context simply was never sent.

## The pattern: you own the transcript

A multi-turn conversation is therefore a data-management pattern in your code:

1. Keep a list, `messages`, holding every turn so far.
2. Append the new user turn.
3. Send the **entire list** with the request.
4. Append CLD's reply to the list as an `assistant` turn.
5. Repeat from step 2 for the next user input.

Roles must alternate sensibly and be labeled correctly: human input as `user`, CLD's earlier output as `assistant`. The labels are not decoration — they are how the model distinguishes instructions it should follow from text it previously produced, and mislabeling a turn (for example, inserting CLD's reply as a user message) degrades behavior in subtle ways.

## Helper functions

Because you will do this constantly, the lesson wraps the pattern in three small helpers. Written here in the same spirit:

```python
def add_user_turn(history: list, text: str) -> None:
    history.append({"role": "user", "content": text})


def add_assistant_turn(history: list, text: str) -> None:
    history.append({"role": "assistant", "content": text})


def send(history: list) -> str:
    reply = client.messages.create(
        model=model,
        max_tokens=1000,
        messages=history,
    )
    return reply.content[0].text
```

Keeping the append logic in named functions prevents the two most common slips: forgetting to record CLD's reply, and recording it under the wrong role. In a real application these helpers usually grow into a small conversation class or a database-backed transcript store, but the shape stays the same.

## Putting it together

```python
history = []

add_user_turn(history, "Define quantum computing in one sentence.")
first = send(history)
add_assistant_turn(history, first)

add_user_turn(history, "Write another sentence.")
second = send(history)
add_assistant_turn(history, second)

print(first)
print(second)
```

On the second call, the request contains all three turns: the original question, CLD's definition, and the follow-up. "Write another sentence" now has a referent, and CLD continues the definition instead of guessing. That is the whole mechanism — there is no hidden conversation ID or server-side session to configure.

## Consequences worth internalizing

**Cost grows with history.** Every request re-sends (and re-bills as input tokens) the full transcript. A long conversation costs more per turn than a short one, and very long histories eventually approach the model's context window. Production chat systems manage this with truncation, summarization of older turns, or prompt caching — topics later in the course — but the baseline fact to remember is that history is not free.

**You control what CLD "remembers."** Because the transcript is your data structure, you can edit it: drop irrelevant turns, inject a summary, or seed the conversation with example exchanges. That control is a feature. It also means bugs in your transcript management present as model confusion, so when CLD seems to forget or contradict itself, inspect the exact `messages` list you sent before blaming the model.

**Persistence is your job too.** If the conversation must survive a page reload or a server restart, your application stores the transcript (database, cache, client state) and reloads it into the list. Vertex will not reconstruct it for you.

**Content can be richer than strings.** In these early lessons `content` is plain text. Later, turns can carry structured content blocks — images, documents, tool results. The append-and-resend pattern does not change; only the payload per turn gets richer. When that happens, store the full content blocks of CLD's replies rather than only the extracted text, so nothing is lost from the transcript.

## Common mistakes

- **Sending only the latest user message.** Produces the "another sentence about what?" failure.
- **Forgetting to append the assistant reply.** CLD then cannot see its own previous answer and may repeat or contradict it.
- **Swapping roles.** Treating CLD's output as user input, or user input as assistant output, corrupts the conversation structure.
- **Mutating a shared list across users.** In a server, each conversation needs its own history; a module-level list shared between requests leaks one user's context into another's.

## Key takeaways

- The API is stateless: no memory, no sessions, each request independent.
- Your application stores the transcript and sends the complete history every time.
- Append user turns before the call and assistant turns after it, with correct roles.
- Resending history costs input tokens and context space — plan for growth in long conversations.
- When behavior looks like forgetfulness, debug the `messages` list first.

---

**Previous:** [Lesson 3: Making a request](../03-making-a-request/README.md) · **Next:** [Lesson 5: System prompts](../05-system-prompts/README.md) · [Back to Module 12 index](../../README.md)
