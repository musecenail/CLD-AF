# Lesson 5: System prompts

**Source:** [System prompts — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/system-prompts)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain what a system prompt is and why role assignment beats rule lists.
- Pass a system prompt through the Converse API's `system` parameter.
- Build a reusable `chat` helper with an optional system prompt.
- State the technical constraints: non-empty, list-of-blocks shape, top-level placement.

In this lesson, you will use a system prompt to turn CLD from a general assistant into a specialist. You will pass that prompt through the Converse API and wrap it in a reusable helper. You will also learn the technical rules you have to follow.

Out of the box, CLD is a generalist. Your product usually needs a specialist: for example, an AWS support assistant that answers cloud-hosting questions with AWS services, stays on topic, and politely declines everything else. A system prompt is how you create that specialist. It is a standing instruction from you, the developer, that frames every response in the conversation.

## The Problem with User-Level Instructions

Your first idea might be to put the instructions in the user message: "mention AWS services, don't mention competitors, include setup steps…" followed by the actual question.

That approach breaks down quickly:

- You have to anticipate every question and edge case in advance, because your instruction list is all the guidance the model gets.
- Your list grows unwieldy, and you have to repeat it on every turn.
- Your internal instructions leak into the visible conversation and clutter your user's view.
- The right requirements vary by question, so a fixed list is both too much and too little at the same time.

## System Prompts: A Better Approach

A system prompt takes a different approach. You assign CLD a professional role — "You are an AWS cloud support specialist…" — and let the model generalize from that identity.

A person in that role naturally recommends RDS or Aurora for Postgres hosting. They include AWS-specific setup steps. They never pitch a competitor. And they deflect a bread-recipe request without needing a rule about bread.

Here is why that works better for you:

- **Consistency:** your guidance applies uniformly across all turns and users.
- **Mindset, not just constraints:** the model adopts the expertise and judgment of the role, so it fills gaps sensibly.
- **Focus:** responses stay on-topic and on-brand by default.
- **No scenario enumeration:** new questions are handled by the role's general competence, not by your foresight.

That does not mean your system prompt should contain *only* a role sentence. Real system prompts often add scope boundaries, tone guidance, output-format rules, and escalation behavior.

The point is about the center of gravity. Lead with identity and purpose. Then add specific guardrails where you have evidence you need them. Writing a rule list instead of a role is a common mistake: enumerated do's and don'ts generalize poorly, while identity plus a few guardrails generalizes well.

## Implementing System Prompts

The `converse` call takes a top-level `system` parameter. It is a list of content blocks, in the same block style as messages. Here is how you pass it:

```python
system_prompt = (
    "You are an AWS cloud support specialist. "
    "Answer questions about hosting and running workloads on AWS."
)

response = bedrock.converse(
    modelId=MODEL_ID,
    messages=messages,
    system=[{"text": system_prompt}],
)
```

Your system prompt is processed before any user message, so it frames how everything after it is interpreted. It is not part of the `messages` list. It does not consume a turn, and it does not break role alternation.

## Building a Flexible Chat Function

Next, wrap the call so the system prompt is optional. That keeps your experiments easy, because you use the same code path with and without specialization:

```python
def chat(messages, system=None):
    params = {"modelId": MODEL_ID, "messages": messages}
    if system:
        params["system"] = [{"text": system}]
    response = bedrock.converse(**params)
    return response["output"]["message"]["content"][0]["text"]
```

With `system=None`, CLD answers as its default generalist self. When you pass a prompt, it adopts the role.

## System Prompts in Action

Comparing the two on the same question is the fastest way to feel the effect. Ask "How do I host a Postgres database?" without a system prompt, and you get a survey of every cloud and self-hosting option. Ask with the specialist prompt, and you get an AWS-only answer: RDS, Aurora, EC2-based options, and setup steps.

Off-topic questions show the same difference. The specialist declines the bread recipe while staying in character, with no explicit rule required.

Do not expect absolute enforcement, though. A system prompt strongly steers behavior, but it is not a security boundary. Validate outputs, and enforce hard constraints in your code where they truly matter.

## Important Technical Details

Keep these details in mind as you use system prompts:

- **Non-empty:** your system prompt must contain at least one character. An empty string is an error. That is why the helper above only adds the parameter when you provide a prompt.
- **Shape:** `system` is a list of dictionaries with `text` keys — `[{"text": "..."}]` — not a bare string. Passing a bare string, or an empty string, is a common mistake.
- **Placement:** it is a top-level parameter on each `converse` call, processed before the messages. You can change its value between requests, for example to tighten scope as a conversation evolves. But you cannot insert it partway through a single `messages` list.
- **Send it every time:** do not set the system prompt once and assume it sticks. It has to ride along on every `converse` call, just like your message history. If you forget it on a follow-up turn, you silently drop the specialization.
- **Bedrock vs. direct Anthropic API:** some newer CLD models on Anthropic's own API support mid-conversation system messages, a `system`-role entry inside `messages`. On Bedrock, that capability exists only through the InvokeModel API for some newer models. The Converse API you use in this course does not offer it. In Converse, always set system instructions through the top-level `system` parameter on every call.

## Key takeaways

- System prompts specialize CLD by assigning a role and standing instructions, outperforming per-message rule lists.
- In Converse: `system=[{"text": prompt}]`, top-level, non-empty, sent on every request.
- An optional-system `chat` helper makes A/B comparisons trivial.
- Mid-conversation system messages are not available in Bedrock's Converse API; the top-level parameter is the mechanism.

---

[Module index](../../README.md) · Previous: [Lesson 4: Multi-turn conversations](../04-multi-turn-conversations/README.md) · Next: [Lesson 6: Temperature](../06-temperature/README.md)
