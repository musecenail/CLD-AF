# System prompts

> **Source:** [System prompts on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/system-prompts) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- What a system prompt is and why it is the primary lever for customizing CLD's behavior
- A worked example: turning generic CLD into a math tutor that hints instead of answering
- How to pass a system prompt through the `system` parameter of the create call
- The before/after difference a system prompt makes on the same user question
- Making your `chat` helper accept an optional system prompt — including the API detail that `system=None` is rejected

## Why system prompts matter

Out of the box, CLD answers like a general-purpose assistant: complete, direct, and thorough. That default is wrong for many products. Consider a math tutor chatbot. A student asks how to solve `5x + 2 = 3` for x. A good tutor does not simply hand over the answer; a good tutor:

- Offers hints before complete solutions, so the student does the thinking
- Walks through the problem patiently, one step at a time
- Demonstrates with similar problems as worked examples when the student is stuck

And a good tutor definitely does not dump the final answer immediately, or tell the student to just use a calculator. None of that behavior comes from the student's message — it has to come from instructions *about* how to respond. That is exactly what a system prompt is: standing guidance, written by you as the developer, that shapes CLD's tone, style, role, and approach for every reply in the conversation.

System prompts earn their keep in three ways. They tell CLD how to respond, not just what to respond to. They put CLD in a role, and CLD then answers the way someone in that role would. And they keep CLD on task across a long conversation, because the guidance is present on every request rather than buried in an early user turn that scrolls into history.

## How system prompts work

A system prompt is a plain string passed as the `system` parameter of `client.messages.create()`, separate from the `messages` list. That separation is the point: user and assistant turns are the conversation, while the system prompt is the developer's standing instruction about how the conversation should be conducted.

```python
messages = []
add_user_message(messages, "How do I solve 5x + 2 = 3 for x?")

system_prompt = """
You are a patient math tutor.
Do not directly answer a student's questions.
Guide them to a solution step by step.
"""

message = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=messages,
    system=system_prompt,
)
```

Three short lines do the work: assign a role ("patient math tutor"), state the key prohibition ("do not directly answer"), and state the desired behavior ("guide them step by step"). Effective system prompts tend to have this shape — who CLD is, what it must or must not do, and how it should approach the task — written plainly rather than as elaborate prose.

## Seeing the difference

Send the student's question with no system prompt and CLD behaves like the default assistant: it solves the equation completely, step by step, right away. The answer is correct and clear — and pedagogically useless, because the student never had to think.

Send the identical question with the tutor system prompt and the reply changes character. Instead of a solution, CLD asks a guiding question — in effect: what might be a good first step to isolate x, and what operation could we apply to both sides to start moving terms around? Same model, same user message, entirely different product. That contrast is the lesson: behavior differences that look like different models are usually just different system prompts.

## A flexible chat function

Hard-coding one system prompt into your helper limits reuse. The better pattern is to accept it as an optional parameter — but there is an API detail to handle: the API does not accept `system=None`. Passing `None` explicitly is an error, so the parameter must be included only when a prompt is actually provided. Building the parameter dictionary conditionally solves it:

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

Now the same helper serves both cases:

```python
messages = []
add_user_message(messages, "How do I solve 5x + 2 = 3 for x?")

answer = chat(messages)                    # default assistant behavior

system = """
You are a patient math tutor.
Do not directly answer a student's questions.
Guide them to a solution step by step.
"""
answer = chat(messages, system=system)     # tutor behavior
```

This conditional-parameter pattern generalizes: optional API features — temperature, tools, stop sequences — can all be threaded through a helper the same way, added to `params` only when set.

## Writing system prompts that hold up

A few principles, illustrated by the tutor example, separate prompts that work from prompts that merely sound good:

- **Give a role with a point of view.** "Patient math tutor" carries behavioral implications CLD can generalize from; "helpful assistant" carries almost none.
- **State prohibitions explicitly.** The most important line in the tutor prompt is the negative one. If there is a behavior that would ruin the product — answering directly, breaking character, discussing competitors — name it.
- **Describe the process, not just the outcome.** "Guide them step by step" tells CLD how to conduct each reply, which is what users actually experience.
- **Keep it as short as the behavior allows.** Every line competes for the model's attention and costs input tokens on every request. Add lines in response to observed failures, not in anticipation of imagined ones.
- **Expect to iterate.** A system prompt is code: test it against representative inputs, watch where behavior drifts, and revise. The prompt evaluation section that follows exists precisely because "it seemed fine in my one test" is not evidence.

One boundary to respect: the system prompt is developer guidance, and it should not be used to make CLD misrepresent itself or to override safety behavior. Within those bounds, it is the main tool for turning a general model into a specific product.

## Key takeaways

- A system prompt is developer-written standing guidance, passed via the `system` parameter, separate from the conversation turns.
- It sets role, tone, prohibitions, and process — the difference between a generic assistant and a specialized product.
- The math tutor example shows the same question producing a full solution without a system prompt and guided hints with one.
- Thread it through your `chat` helper as an optional parameter, added conditionally because the API rejects `system=None`.

---

Previous: [Multi-turn conversations](../04-multi-turn-conversations/README.md) · [Back to module index](../../README.md) · Next: [Temperature](../06-temperature/README.md)
