# Multi-turn conversations

> **Source:** [Multi-turn conversations on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/multi-turn-conversations) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- The single most important fact about the API: it is stateless, and CLD remembers nothing between requests
- Why follow-up messages fail without history, and the two responsibilities that fall on your code
- The four-step loop that maintains a conversation
- Three small helper functions — append a user turn, append an assistant turn, and send the history — that you will reuse throughout the course

There's one concept you need to internalize before anything else in this course: **CLD doesn't store any of your conversation history**.

Every request you send stands alone, with no memory of the exchanges that came before it.

Chat interfaces hide this from you. You ask a question, get an answer, say "write another sentence," and the assistant carries on seamlessly. Behind the API, none of that continuity exists unless you build it.

So if you want a multi-turn conversation where CLD remembers earlier context, handling the conversation state is your job.

## The Problem with Stateless Conversations

Say you ask CLD "What is quantum computing?" and get a good one-sentence definition back.

Then you follow up, in a fresh request, with just "Write another sentence." CLD has no idea what "another" refers to. As far as this request is concerned, the quantum computing discussion never happened — so you'll get a sentence about something arbitrary.

The model isn't being unhelpful. The context genuinely isn't there.

Treat statelessness as a design feature rather than a limitation to work around grudgingly. It makes your requests reproducible, lets you branch or edit history, keeps scaling trivial because any server can handle any turn, and puts you in complete control of what the model sees. The cost is that conversation state becomes your application's responsibility.

## How Multi-Turn Conversations Work

Maintaining context takes exactly two things from your code:

- Keep the message list yourself, appending every user turn and every assistant reply.
- Send the complete history with every request, not just the newest message.

Here's the flow that works, repeated for each exchange:

1. Append the user's new message to your list and send the list to CLD.
2. Take CLD's reply and add it to the list as an assistant message.
3. Add the follow-up question as another user message.
4. Send the entire conversation history again.

Because the full history travels with each request, CLD can resolve references — "another sentence," "that approach," "the second option" — against the earlier turns, exactly as you would reading a transcript.

## Building Helper Functions

Raw list manipulation gets error-prone fast. A mistyped role string or a forgotten append silently corrupts the conversation.

Three tiny helpers remove that whole class of bug:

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

The two `add_` functions guarantee the dictionary shape the API expects: a `role` of `"user"` or `"assistant"` paired with the turn's text as `content`.

And `chat` wraps the create call with the course's standard parameters and hands back just the reply text, so your conversation code reads as conversation rather than API plumbing.

You'll reuse these helpers, or equivalents of them, for the rest of the course. Building them once, carefully, pays off in every later lesson.

## Putting It All Together

Here's how you use them to hold a conversation:

```python
messages = []

add_user_message(messages, "Define quantum computing in one sentence")
answer = chat(messages)
add_assistant_message(messages, answer)

add_user_message(messages, "Write another sentence")
final_answer = chat(messages)
```

Walk through the state as it grows. The list starts empty, gains your first question, then CLD's definition as an assistant turn, then your follow-up.

When `chat` runs the second time, the request contains all three messages, so "Write another sentence" is read against the definition before it. CLD extends the quantum computing explanation instead of guessing.

Delete the `add_assistant_message` line and the follow-up loses its anchor. That one line is the difference between a conversation and two unrelated requests.

## Implications worth internalizing

- **History is input tokens.** Every turn you resend is billed as input and counts against the model's context window. Long conversations get progressively more expensive and eventually need management — trimming, summarizing, or restructuring — which the reliability material takes up in depth.
- **You can edit history.** Because the transcript is yours, you can delete a bad turn, rewrite an instruction, or fork the conversation at an earlier point and explore a different branch. Nothing on Anthropic's side constrains you.
- **Assistant turns need not be CLD's.** The list simply asserts what was said, so you can seed a conversation with example exchanges to steer style and format — a technique that returns when structured output and prefilling come up. Use it honestly: fabricated history that misrepresents real users or events is a design smell, not a trick.
- **Order and alternation matter.** Keep turns in chronological order, and remember the API expects a coherent transcript. A history ending with an assistant turn invites CLD to continue from there, which is sometimes exactly what you want and sometimes a bug.
- **Persist state where your app persists everything else.** In a real product the message list lives in your database or session store, keyed by conversation, loaded before each request and saved after. The in-memory list here is the same idea at notebook scale.

## Key takeaways

- The API is stateless: CLD remembers nothing between requests, so context must be resent every time.
- Your code maintains the message list and sends the complete history with each call.
- The loop is append user turn → send all → append assistant reply → repeat.
- Small helpers for appending turns and sending the history prevent shape errors and make conversation code readable.
- History costs input tokens and fills the context window, so long conversations eventually need deliberate management.

---

Previous: [Making a request](../03-making-a-request/README.md) · [Back to module index](../../README.md) · Next: [System prompts](../05-system-prompts/README.md)
