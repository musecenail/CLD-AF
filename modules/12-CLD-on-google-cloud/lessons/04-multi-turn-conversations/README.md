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

Here is a concept you need to get comfortable with early: **CLD does not store your conversation history.** Each request you make stands on its own, with no memory of any earlier exchange.

So if you want a multi-turn conversation — one where CLD remembers what came before — you have to manage that state yourself, in your own code.

## The Problem with Stateless Conversations

Say you ask CLD "What is quantum computing?" and get a good answer. Then, in a second request, you follow up with "Write another sentence."

CLD has no idea what you are referring to. There is no earlier sentence in that request, so it writes a sentence about something arbitrary instead.

Nothing is broken. The context simply was never sent. The chat products built on CLD feel conversational because the application around the model stores the transcript and replays it — the model itself is not holding state for you.

## How Multi-Turn Conversations Work

To keep the context, you do two things:

- Maintain a list of all messages in your code.
- Send the complete message history with every request.

Here is the flow that works:

1. Send your initial user message to CLD.
2. Take CLD's response and add it to your message list as an assistant message.
3. Add your follow-up question as another user message.
4. Send the entire conversation history to CLD.
5. Repeat from step 2 for the next user input.

Roles must alternate sensibly and be labeled correctly: human input as `user`, CLD's earlier output as `assistant`. The labels are not decoration. They are how the model distinguishes instructions it should follow from text it previously produced, and mislabeling a turn — inserting CLD's reply as a user message, say — degrades behavior in subtle ways.

## Building Helper Functions

You will do this constantly, so wrap the pattern in three small helpers:

```python
def add_user_message(messages, text):
    messages.append({"role": "user", "content": text})


def add_assistant_message(messages, text):
    messages.append({"role": "assistant", "content": text})


def chat(messages):
    message = client.messages.create(
        model=model,
        max_tokens=1000,
        messages=messages,
    )
    return message.content[0].text
```

Keeping the append logic in named functions prevents the two most common slips: forgetting to record CLD's reply, and recording it under the wrong role.

In a real application these helpers usually grow into a small conversation class or a database-backed transcript store. The shape stays the same.

## Putting It All Together

Now use the helpers to hold a short conversation:

```python
# Start with an empty message list
messages = []

# Add the initial user question
add_user_message(messages, "Define quantum computing in one sentence.")

# Get CLD's response and record it in the history
answer = chat(messages)
add_assistant_message(messages, answer)

# Add a follow-up question
add_user_message(messages, "Write another sentence.")

# Send the full history, so the follow-up has context
final_answer = chat(messages)
add_assistant_message(messages, final_answer)

print(answer)
print(final_answer)
```

On the second call, the request contains all three turns: the original question, CLD's definition, and the follow-up. "Write another sentence" now has a referent, so CLD continues the definition instead of guessing.

That is the whole mechanism. There is no hidden conversation ID or server-side session to configure.

A few consequences are worth internalizing now, because they shape every chat application you build on this API.

**Cost grows with history.** Every request re-sends — and re-bills as input tokens — the full transcript. A long conversation costs more per turn than a short one, and very long histories eventually approach the model's context window. Production chat systems manage this with truncation, summarization of older turns, or prompt caching, all topics later in the course. The baseline fact to remember is that history is not free.

**You control what CLD "remembers."** Because the transcript is your data structure, you can edit it: drop irrelevant turns, inject a summary, or seed the conversation with example exchanges. That control is a feature. It also means bugs in your transcript management show up as model confusion, so when CLD seems to forget or contradict itself, inspect the exact `messages` list you sent before blaming the model.

**Persistence is your job too.** If the conversation must survive a page reload or a server restart, your application stores the transcript — in a database, a cache, or client state — and reloads it into the list. Vertex will not reconstruct it for you.

**Content can be richer than strings.** In these early lessons `content` is plain text. Later, turns can carry structured content blocks: images, documents, tool results. The append-and-resend pattern does not change; only the payload per turn gets richer. When that happens, store the full content blocks of CLD's replies rather than only the extracted text, so nothing is lost from the transcript.

Watch for the common mistakes, too. Sending only the latest user message produces the "another sentence about what?" failure. Forgetting to append the assistant reply leaves CLD unable to see its own previous answer, so it may repeat or contradict it. Swapping roles corrupts the conversation structure. And in a server, each conversation needs its own history — a module-level list shared between requests leaks one user's context into another's.

## Key Takeaways

- The API is stateless: no memory, no sessions, each request independent.
- Your application stores the transcript and sends the complete history every time.
- Append user turns before the call and assistant turns after it, with correct roles.
- Resending history costs input tokens and context space — plan for growth in long conversations.
- When behavior looks like forgetfulness, debug the `messages` list first.

These helpers will be essential throughout your work with CLD. They are what turn isolated question-and-answer exchanges into applications that feel like natural conversations.

---

**Previous:** [Lesson 3: Making a request](../03-making-a-request/README.md) · **Next:** [Lesson 5: System prompts](../05-system-prompts/README.md) · [Back to Module 12 index](../../README.md)
