# Lesson 5: System Prompts

> **Source:** [System prompts — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/system-prompts)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain what a system prompt is and how it differs from a user message.
- Use a system prompt to set CLD's role, tone, and behavioral rules for an application.
- Pass a system prompt through the `system` parameter of `messages.create`.
- Refactor a chat helper so the system prompt is optional, handling the fact that the API rejects `system=None`.
- Judge when behavior belongs in the system prompt versus in individual user turns.

## The problem: generic answers

Out of the box, CLD answers helpfully and generically. That is wrong for many products. Consider a math tutor for students. A student asks how to solve `5x + 2 = 3` for x. A generic assistant immediately produces the full worked solution. That is accurate and useless pedagogically: the student learns to copy, not to solve.

A real tutor behaves differently:

- Offers a hint before a solution.
- Walks the student through the reasoning one step at a time, asking questions.
- Demonstrates the method on a similar problem rather than completing the assigned one.

And there are behaviors you explicitly do not want: handing over the final answer on the first turn, or telling the student to just use a calculator. Encoding that personality and those rules is the job of the **system prompt**.

## What a system prompt is

A system prompt is a separate instruction string passed alongside the conversation. It is not a user message and does not appear in the `messages` list; it frames how CLD should approach every turn. Three effects follow:

- **Guidance:** it tells CLD how to respond — role, tone, format, constraints.
- **Role adoption:** CLD responds the way someone in the specified role plausibly would. "You are a patient math tutor" changes vocabulary, pacing, and what counts as a good reply.
- **Task focus:** standing instructions keep CLD on the application's purpose across a long conversation, instead of drifting with each user turn.

Because the system prompt is sent with every request (remember, the API is stateless), it acts as durable configuration for the application rather than a one-off instruction the user happened to type. Users generally do not see it, and your server controls it — which also makes it the right place for rules users should not be able to casually override by phrasing their message differently.

## Using the `system` parameter

Pass the prompt as a plain string in the `system` argument:

```python
history = []
add_user_turn(history, "How do I solve 5x + 2 = 3 for x?")

tutor_rules = """
You are a patient math tutor working with a student.

Never give the final answer or a complete solution right away.
Ask one guiding question at a time and let the student attempt each step.
If the student is stuck, demonstrate the technique on a different,
similar problem, then return to theirs.
"""

reply = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=history,
    system=tutor_rules,
)
print(reply.content[0].text)
```

The contrast is dramatic. Without the system prompt, CLD solves the equation completely and immediately. With it, CLD responds like a tutor: it asks what first step might isolate x, and nudges the student to think about which operation to apply to both sides. Same model, same user message — different standing instructions, different product.

Writing good system prompts is a skill this course returns to in the prompt-engineering section, but the basics already visible here are worth noting: state the role plainly, state the key prohibitions explicitly ("never give the final answer right away"), and describe the desired process, not just the desired outcome.

## Making the chat helper flexible

Hard-coding one system prompt into your call sites gets unwieldy as soon as an application has more than one mode. The lesson generalizes the helper from the previous lesson so the system prompt is an optional parameter:

```python
def send(history: list, system: str | None = None) -> str:
    params = {
        "model": model,
        "max_tokens": 1000,
        "messages": history,
    }
    if system:
        params["system"] = system

    reply = client.messages.create(**params)
    return reply.content[0].text
```

The conditional is not stylistic. The API does not accept `system=None` — passing the parameter with a null value is an error, while omitting it entirely is fine. Building a parameter dictionary and adding optional keys only when they have values is the standard pattern, and it generalizes to every optional parameter you will meet later (temperature, stop sequences, tools): include what is set, omit what is not.

Now both modes are one call apart:

```python
history = []
add_user_turn(history, "How do I solve 5x + 2 = 3 for x?")

print(send(history))                      # generic assistant behavior
print(send(history, system=tutor_rules))  # tutor behavior
```

Running the same history through both is also a good development habit: it isolates exactly what your system prompt contributes, which matters when you later evaluate prompt changes systematically in the prompt-evaluation section.

## System prompt vs. user message: where does an instruction belong?

- **System prompt:** identity and role, tone, standing rules, output format defaults, things that must hold for every user and every turn. Owned by the application.
- **User message:** the actual task or question for this turn, including per-request specifics ("answer in one sentence," "use this document").

Putting standing rules into the first user message instead is fragile: they compete with later user turns, they are visible and editable in the transcript you manage, and they read as something the user said rather than as application configuration. The dedicated `system` parameter exists precisely to avoid that.

One cost note: the system prompt is input tokens on every request, so an enormous system prompt is a recurring expense. Prompt caching, covered later in the course, exists largely to make long, stable system prompts cheap.

## Key takeaways

- A system prompt sets role, tone, and standing rules; it frames every turn and is controlled by your application, not the user.
- Pass it via the `system` parameter as a plain string, separate from `messages`.
- The API rejects `system=None`; build the parameter dict conditionally.
- The math-tutor example shows the leverage: identical user input, completely different behavior.
- Standing behavior belongs in the system prompt; per-turn tasks belong in user messages.

---

**Previous:** [Lesson 4: Multi-turn conversations](../04-multi-turn-conversations/README.md) · **Next:** [Lesson 6: Temperature](../06-temperature/README.md) · [Back to Module 12 index](../../README.md)
