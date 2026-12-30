# Lesson 8: Controlling Model Output

> **Source:** [Controlling model output — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/controlling-model-output)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Use a prefilled assistant message to steer the direction, stance, and format of a reply.
- Explain why CLD continues from a prefill instead of repeating it, and how to reassemble the full text.
- Use stop sequences to end generation at exact markers.
- Extend your chat helper with an optional `stop_sequences` parameter.
- Choose between prefilling, stop sequences, system prompts, and plain instructions for a given control problem.

## Two levers beyond the prompt

Prompt wording is the obvious way to steer CLD, but the API offers two mechanical controls that are often more reliable because they act on generation itself rather than asking nicely:

- **Prefilled assistant messages** control where the reply *starts*.
- **Stop sequences** control where the reply *ends*.

Together they bracket the output. The structured-data lesson next combines them into a dependable extraction pattern.

## Prefilled assistant messages

Normally your `messages` list ends with a user turn, and CLD generates the assistant turn from scratch. Prefilling means ending the list with an **assistant** turn containing the opening of the reply you want. CLD treats that text as its own already-written words and continues from exactly where it stops — it does not repeat the prefill, and the returned content is only the continuation.

The lesson's example makes the steering obvious. Ask "Is tea or coffee better at breakfast?" plainly and CLD gives a balanced both-sides answer. Prefill the assistant turn with the start of a verdict and the whole reply reorganizes around it:

```python
history = []
add_user_turn(history, "Is tea or coffee better at breakfast?")
add_assistant_turn(history, "Coffee is better because")

continuation = send(history)
print("Coffee is better because" + continuation)
```

CLD picks up after "because" and builds the case for coffee — caffeine, alertness, ritual. Swap the prefill and you swap the stance: "Tea is better because" argues the other side; "Neither is very good because" takes the contrarian line. The user message never changed.

Practical details:

- **Reassemble the full text yourself.** The response contains only the continuation. If you display or store the reply, prepend the prefill. Forgetting this produces sentences that start mid-thought.
- **End the prefill mid-flow.** A prefill that ends with a complete sentence invites a fresh start; one that ends mid-sentence or right at a structural marker (an opening brace, a heading, a label) forces continuation in the shape you set. This is why prefilling is so effective for format control: prefill with the opening of a JSON object or a code fence and CLD continues inside that structure instead of adding preamble.
- **It suppresses throat-clearing.** Much of CLD's default preamble ("Sure! Here's…") disappears when the first words are already written for it.
- **Model support varies.** As noted in Lesson 3, the course pins its SDK and model partly because newer combinations reject prefilled assistant messages. Check support on the model you deploy; where prefills are unavailable, system-prompt instructions plus structured output are the fallback.

## Stop sequences

A stop sequence is a string that, the moment CLD generates it, ends the response. You pass a list; generation halts when any one of them appears, and the returned text excludes the stop sequence itself.

Extend the helper with an optional parameter, included only when non-empty — the same conditional pattern as `system`:

```python
def send(history: list, system: str | None = None,
         temperature: float = 1.0,
         stop_sequences: list[str] | None = None) -> str:
    params = {
        "model": model,
        "max_tokens": 1000,
        "messages": history,
        "temperature": temperature,
    }
    if system:
        params["system"] = system
    if stop_sequences:
        params["stop_sequences"] = stop_sequences

    reply = client.messages.create(**params)
    return reply.content[0].text
```

The demonstration: ask CLD to count from 1 to 10 with `"5"` as a stop sequence, and the reply comes back as `1, 2, 3, 4, ` — generation stopped the instant "5" would have appeared, and the "5" itself is not included. Precision matters: the trailing comma and space remain because they were generated before the stop string. Using `", 5"` as the stop sequence instead yields the cleaner `1, 2, 3, 4`, because the comma-space is now part of the trigger and excluded with it. When you design stop sequences, include the separator or marker characters you do not want in the output.

The response's `stop_reason` reports that a stop sequence ended generation, which lets your code distinguish "finished naturally" from "cut at the marker" — check it rather than inferring from the text.

## Where stop sequences earn their keep

- **Bounding lists and sections:** stop at the marker that would begin the next section when you only want the first.
- **Delimiter-based formats:** if your prompt asks for content between markers, stop at the closing marker and you never receive trailing commentary.
- **Consistent endpoints:** generation ends at a known place, which simplifies downstream parsing.
- **Runaway prevention:** a stop sequence is a hard endpoint independent of `max_tokens`, useful when the model tends to keep going past the useful part.

Choose stop strings that cannot plausibly occur inside the content you want. A stop sequence of `"5"` is fine for a counting demo and disastrous for text that legitimately contains the digit 5. Distinctive markers — a unique heading, an XML-style closing tag, a rare delimiter — are safer.

## Combining the levers, and choosing among tools

Prefill and stop sequences compose: prefill the opening structure, stop at the closing marker, and the generation is confined to exactly the region you want filled. That bracket is the core of the next lesson's structured-data technique.

For orientation among all the controls so far:

- **System prompt** — standing role and rules for the whole conversation.
- **User prompt wording** — the task and its specifics for this turn.
- **Temperature** — how much sampling variability.
- **Prefill** — the reply's opening words, stance, and format.
- **Stop sequences** — the reply's endpoint.
- **`max_tokens`** — the hard length ceiling underneath everything.

Mechanical controls (prefill, stop, max tokens) are enforced by the API; instructional controls (system and user prompts) are followed by the model. Prefer mechanical enforcement for anything your code depends on, and instructions for judgment calls.

## Key takeaways

- Ending `messages` with an assistant turn prefills the reply; CLD continues from it without repeating it.
- Prefills steer stance and format and suppress preamble; prepend the prefill to the continuation yourself.
- Stop sequences end generation when generated and are excluded from the output; include separator characters in the trigger for clean results.
- Pick stop strings that cannot occur inside desired content, and confirm via `stop_reason`.
- Prefill + stop sequence brackets generation into exactly the region you want — the foundation of structured output.

---

**Previous:** [Lesson 7: Response streaming](../07-response-streaming/README.md) · **Next:** [Lesson 9: Structured data](../09-structured-data/README.md) · [Back to Module 12 index](../../README.md)
