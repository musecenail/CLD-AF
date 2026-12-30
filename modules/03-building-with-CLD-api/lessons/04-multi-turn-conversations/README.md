# Multi-turn conversations

> **Source:** [Multi-turn conversations on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/multi-turn-conversations) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- The single most important fact about the API: it is stateless, and CLD remembers nothing between requests
- Why follow-up messages fail without history, and the two responsibilities that fall on your code
- The four-step loop that maintains a conversation
- Three small helper functions — append a user turn, append an assistant turn, and send the history — that you will reuse throughout the course

## CLD has no memory of your last request

Chat interfaces create a powerful illusion: you ask a question, get an answer, say "write another sentence," and the assistant continues seamlessly. Behind the API, none of that continuity exists. **CLD stores none of your conversation history. Every request is independent, with no memory of previous exchanges.**

Concretely: ask "What is quantum computing?" and receive a good one-sentence definition. Then send a second request containing only "Write another sentence." CLD has no idea what "another" refers to — the quantum computing discussion never happened as far as this request is concerned — so it will produce a sentence about something arbitrary. The model is not being unhelpful; the context genuinely is not there.

This statelessness is a design feature, not a limitation to work around grudgingly. It makes requests reproducible, lets you branch or edit history, keeps scaling trivial (any server can handle any turn), and puts you in complete control of what the model sees. The cost is that conversation state becomes your application's job.

## Your two responsibilities

Maintaining a multi-turn conversation requires exactly two things from your code:

1. **Keep the message list yourself.** Every user turn and every assistant reply gets appended to a list you own.
2. **Send the complete history with every request.** Each call includes the whole conversation so far, not just the newest message.

The working flow for each exchange is then:

1. Append the user's new message to the list.
2. Send the entire list to the API.
3. Take CLD's reply and append it to the list as an assistant message.
4. Repeat — the next user message joins a list that now contains everything before it.

Because the full history travels with each request, CLD can resolve references ("another sentence," "that approach," "the second option") against the earlier turns, exactly as a human would reading a transcript.

## Helper functions

Raw list manipulation gets error-prone quickly — a mistyped role string or a forgotten append silently corrupts the conversation. Three tiny helpers remove that class of bug:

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

`add_user_message` and `add_assistant_message` guarantee the dictionary shape the API expects — a `role` of `"user"` or `"assistant"` paired with the turn's text as `content`. `chat` wraps the create call with the course's standard parameters and returns just the reply text, so conversation code reads as conversation rather than API plumbing. These helpers, or equivalents of them, will recur for the rest of the course; building them once, carefully, pays off in every later lesson.

## Putting it together

```python
messages = []

add_user_message(messages, "Define quantum computing in one sentence")
answer = chat(messages)
add_assistant_message(messages, answer)

add_user_message(messages, "Write another sentence")
final_answer = chat(messages)
```

Walk through the state: the list starts empty, gains the first question, then CLD's definition as an assistant turn, then the follow-up. When `chat` runs the second time, the request contains all three messages, so "Write another sentence" is interpreted against the definition that precedes it — and CLD extends the quantum computing explanation instead of guessing. Remove the `add_assistant_message` line and the follow-up loses its anchor; that one line is the difference between a conversation and two unrelated requests.

## Implications worth internalizing

- **History is input tokens.** Every turn you resend is billed as input and counts against the model's context window. Long conversations get progressively more expensive and eventually need management — trimming, summarizing, or restructuring — topics the reliability material takes up in depth.
- **You can edit history.** Because the transcript is yours, you can delete a bad turn, rewrite an instruction, or fork the conversation at an earlier point and explore a different branch. Nothing on Anthropic's side constrains you.
- **Assistant turns need not be CLD's.** The list simply asserts what was said. You can seed a conversation with example exchanges to steer style and format — a technique that returns when structured output and prefilling come up. Use it honestly: fabricated history that misrepresents real users or events is a design smell, not a trick.
- **Order and alternation matter.** Keep turns in chronological order, and be aware the API expects a coherent transcript; a history that ends with an assistant turn invites CLD to continue from there, which is sometimes exactly what you want and sometimes a bug.
- **Persist state where your app persists everything else.** In a real product the message list lives in your database or session store, keyed by conversation, loaded before each request and saved after. The in-memory list here is the same idea at notebook scale.

## Key takeaways

- The API is stateless: CLD remembers nothing between requests, so context must be resent every time.
- Your code maintains the message list and sends the complete history with each call.
- The loop is append user turn → send all → append assistant reply → repeat.
- Small helpers for appending turns and sending the history prevent shape errors and make conversation code readable.
- History costs input tokens and fills the context window, so long conversations eventually need deliberate management.

---

Previous: [Making a request](../03-making-a-request/README.md) · [Back to module index](../../README.md) · Next: [System prompts](../05-system-prompts/README.md)
