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

System prompts give you a powerful lever over how CLD responds to user input. Instead of accepting generic answers, you can shape CLD's tone, style, and approach to fit the application you are building.

## Why System Prompts Matter

Consider a math tutor chatbot. A student asks, "How do I solve 5x + 2 = 3 for x?"

Out of the box, CLD answers helpfully and generically: it produces the full worked solution right away. That is accurate, and pedagogically useless. The student learns to copy, not to solve.

You want CLD to behave like a real tutor instead. A good math tutor should:

- Offer a hint before a solution.
- Walk the student through the reasoning one step at a time, asking questions.
- Demonstrate the method on a similar problem rather than completing the assigned one.

And there are behaviors you explicitly do not want:

- Handing over the final answer on the first turn.
- Telling the student to just use a calculator.

Encoding that personality and those rules is the job of the **system prompt**.

## How System Prompts Work

A system prompt is a separate instruction string you pass alongside the conversation. It is not a user message and does not appear in the `messages` list; it frames how CLD should approach every turn.

The key benefits:

- **Guidance** — it tells CLD how to respond: role, tone, format, constraints.
- **Role adoption** — CLD responds the way someone in the specified role plausibly would. "You are a patient math tutor" changes vocabulary, pacing, and what counts as a good reply.
- **Task focus** — standing instructions keep CLD on the application's purpose across a long conversation, instead of drifting with each user turn.

Because the API is stateless, you send the system prompt with every request. That makes it durable configuration for the application rather than a one-off instruction the user happened to type. Users generally do not see it, and your server controls it — which also makes it the right place for rules users should not be able to casually override by phrasing their message differently.

Here is the basic structure. You define the prompt as a plain string and pass it into the `create` call through the `system` parameter:

```python
messages = []
add_user_message(messages, "How do I solve 5x + 2 = 3 for x?")

system_prompt = """
You are a patient math tutor working with a student.

Never give the final answer or a complete solution right away.
Ask one guiding question at a time and let the student attempt each step.
If the student is stuck, demonstrate the technique on a different,
similar problem, then return to theirs.
"""

message = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=messages,
    system=system_prompt,
)
print(message.content[0].text)
```

Writing good system prompts is a skill this course returns to in the prompt-engineering section, but the basics are already visible here. State the role plainly. State the key prohibitions explicitly — "never give the final answer right away." And describe the desired process, not just the desired outcome.

## Seeing the Difference

Run the same user message both ways and the contrast is dramatic.

Without a system prompt, CLD solves the equation completely and immediately. Helpful, but it does not encourage the student to think through the problem.

With the tutor system prompt, CLD responds like a tutor. It asks what first step might isolate x, and nudges the student to think about which operation to apply to both sides.

Same model, same user message. Different standing instructions, different product.

## Building a Flexible Chat Function

Hard-coding one system prompt into your call sites gets unwieldy as soon as your application has more than one mode. So generalize the helper from the previous lesson: accept the system prompt as an optional parameter.

```python
def chat(messages, system=None):
    params = {
        "model": model,
        "max_tokens": 1000,
        "messages": messages,
    }
    if system:
        params["system"] = system

    message = client.messages.create(**params)
    return message.content[0].text
```

The conditional is not stylistic. The API does not accept `system=None` — passing the parameter with a null value is an error, while omitting it entirely is fine.

So you build a parameter dictionary and add optional keys only when they have values. That pattern generalizes to every optional parameter you will meet later — temperature, stop sequences, tools: include what is set, omit what is not.

Now both modes are one call apart:

```python
messages = []
add_user_message(messages, "How do I solve 5x + 2 = 3 for x?")

print(chat(messages))                        # generic assistant behavior
print(chat(messages, system=system_prompt))  # tutor behavior
```

Running the same history through both is also a good development habit. It isolates exactly what your system prompt contributes, which matters when you later evaluate prompt changes systematically in the prompt-evaluation section.

Finally, a rule of thumb for where an instruction belongs:

- **System prompt:** identity and role, tone, standing rules, output format defaults — anything that must hold for every user and every turn. Owned by the application.
- **User message:** the actual task or question for this turn, including per-request specifics like "answer in one sentence" or "use this document."

Putting standing rules into the first user message instead is fragile. They compete with later user turns, they are visible and editable in the transcript you manage, and they read as something the user said rather than as application configuration. The dedicated `system` parameter exists precisely to avoid that.

One cost note: the system prompt counts as input tokens on every request, so an enormous system prompt is a recurring expense. Prompt caching, covered later in the course, exists largely to make long, stable system prompts cheap.

System prompts are essential for building Al applications that behave consistently and appropriately for their purpose. They are how a generic model becomes a specialized, role-appropriate one.

## Key takeaways

- A system prompt sets role, tone, and standing rules; it frames every turn and is controlled by your application, not the user.
- Pass it via the `system` parameter as a plain string, separate from `messages`.
- The API rejects `system=None`; build the parameter dict conditionally.
- The math-tutor example shows the leverage: identical user input, completely different behavior.
- Standing behavior belongs in the system prompt; per-turn tasks belong in user messages.

---

**Previous:** [Lesson 4: Multi-turn conversations](../04-multi-turn-conversations/README.md) · **Next:** [Lesson 6: Temperature](../06-temperature/README.md) · [Back to Module 12 index](../../README.md)
