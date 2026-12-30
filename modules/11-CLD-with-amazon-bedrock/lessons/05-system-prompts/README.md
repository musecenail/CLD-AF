# Lesson 5: System prompts

**Source:** [System prompts — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/system-prompts)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain what a system prompt is and why role assignment beats rule lists.
- Pass a system prompt through the Converse API's `system` parameter.
- Build a reusable `chat` helper with an optional system prompt.
- State the technical constraints: non-empty, list-of-blocks shape, top-level placement.

## Turning a general model into a specialist

Out of the box, CLD is a generalist. A product usually needs a specialist: an AWS support assistant that answers cloud-hosting questions with AWS services, stays on topic, and politely declines everything else. The system prompt is the mechanism that performs that specialization — a standing instruction, supplied by you the developer, that frames every response in the conversation.

## Why not just put instructions in the user message?

The naive approach stuffs requirements into the user turn: "mention AWS services, don't mention competitors, include setup steps…" followed by the actual question. It breaks down quickly:

- You must anticipate every question and edge case in advance, because the instruction list is all the guidance the model gets.
- The list grows unwieldy and has to be repeated on every turn.
- Internal instructions leak into the visible conversation, cluttering the user's view.
- The right requirements vary by question, so a fixed list is simultaneously too much and too little.

## Roles beat rules

A system prompt instead assigns CLD a professional role — "You are an AWS cloud support specialist…" — and lets the model generalize from that identity. A person in that role naturally recommends RDS or Aurora for Postgres hosting, includes AWS-specific setup steps, never pitches a competitor, and deflects a bread-recipe request without needing a rule for bread. The benefits compound:

- **Consistency:** guidance applies uniformly across all turns and users.
- **Mindset, not just constraints:** the model adopts the expertise and judgment of the role, filling gaps sensibly.
- **Focus:** responses stay on-topic and on-brand by default.
- **No scenario enumeration:** novel questions are handled by the role's general competence rather than your foresight.

This does not mean system prompts should contain *only* a role sentence. Real ones often add scope boundaries, tone guidance, output-format rules, and escalation behavior. The lesson's point is about the center of gravity: lead with identity and purpose, then add specific guardrails where you have evidence they are needed.

## Passing a system prompt in Converse

The `converse` call takes a top-level `system` parameter: a list of content blocks, same block style as messages.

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

The system prompt is processed before any user message, so it frames how everything after it is interpreted. It is not part of the `messages` list and does not consume a turn or break role alternation.

## A flexible chat helper

Wrapping the call so the system prompt is optional keeps experiments easy — the same code path with and without specialization:

```python
def chat(messages, system=None):
    params = {"modelId": MODEL_ID, "messages": messages}
    if system:
        params["system"] = [{"text": system}]
    response = bedrock.converse(**params)
    return response["output"]["message"]["content"][0]["text"]
```

With `system=None`, CLD answers as its default generalist self. Pass a prompt and it adopts the role. Comparing the two on the same question is the fastest way to feel the effect: "How do I host a Postgres database?" gets a survey of every cloud and self-hosting option without a system prompt, and an AWS-only answer (RDS, Aurora, EC2-based options, setup steps) with the specialist prompt. Off-topic probes are equally revealing — the specialist declines the bread recipe while staying in character, no explicit rule required.

## Technical details that bite

- **Non-empty:** a system prompt must contain at least one character; an empty string is an error. This is why the helper above only adds the parameter when a prompt is provided.
- **Shape:** `system` is a list of dictionaries with `text` keys — `[{"text": "..."}]` — not a bare string.
- **Placement:** it is a top-level parameter on each `converse` call, processed before the messages. You may change its value between requests (for example, tightening scope as a conversation evolves), but you cannot insert it partway through a single `messages` list.
- **Bedrock vs. direct Anthropic API:** some newer CLD models on Anthropic's own API support mid-conversation system messages (a `system`-role entry inside `messages`). On Bedrock, that capability exists only through the InvokeModel API for some newer models; the Converse API used in this course does not offer it. In Converse, always set system instructions via the top-level `system` parameter on every call — remember it is per-request, so forgetting it on a follow-up turn silently drops the specialization.

## Common mistakes

- **Writing a rule list instead of a role.** Enumerated do's and don'ts generalize poorly; identity plus a few guardrails generalizes well.
- **Passing a bare string** instead of `[{"text": ...}]`, or passing an empty string.
- **Setting the system prompt once and assuming it sticks.** It must ride along on every `converse` call, just like the message history.
- **Expecting absolute enforcement.** A system prompt strongly steers behavior but is not a security boundary; validate outputs and enforce hard constraints in code where they truly matter.

## Key takeaways

- System prompts specialize CLD by assigning a role and standing instructions, outperforming per-message rule lists.
- In Converse: `system=[{"text": prompt}]`, top-level, non-empty, sent on every request.
- An optional-system `chat` helper makes A/B comparisons trivial.
- Mid-conversation system messages are not available in Bedrock's Converse API; the top-level parameter is the mechanism.

---

[Module index](../../README.md) · Previous: [Lesson 4: Multi-turn conversations](../04-multi-turn-conversations/README.md) · Next: [Lesson 6: Temperature](../06-temperature/README.md)
