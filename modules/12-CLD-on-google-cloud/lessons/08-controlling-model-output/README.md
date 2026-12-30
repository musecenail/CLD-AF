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

Prompt wording is the obvious way to steer CLD, but the API hands you two mechanical controls that are often more reliable, because they act on generation itself rather than asking nicely. Prefilled assistant messages decide where the reply *starts*; stop sequences decide where it *ends*. Together they bracket the output — and the next lesson combines them into a dependable extraction pattern.

## Prefilled Assistant Messages

Normally your `messages` list ends with a user turn, and CLD writes the assistant turn from scratch. Prefilling means ending the list with an **assistant** turn that already contains the opening of the reply you want.

CLD reads that text as its own already-written words and continues from exactly where it stops. It does not repeat the prefill, and what comes back is only the continuation.

Watch what that does to a deliberately even-handed question. Asked plainly whether tea or coffee is better at breakfast, CLD gives you a balanced both-sides answer. Prefill the start of a verdict and the whole reply reorganizes around it:

```python
history = []
add_user_turn(history, "Is tea or coffee better at breakfast?")
add_assistant_turn(history, "Coffee is better because")

continuation = send(history)
print("Coffee is better because" + continuation)
```

CLD picks up after "because" and builds the case for coffee — caffeine, alertness, ritual. Swap the prefill and you swap the stance: "Tea is better because" argues the other side, "Neither is very good because" takes the contrarian line. Your user message never changed.

A few practical details will save you grief:

- **Reassemble the full text yourself.** The response holds only the continuation. If you display or store the reply, prepend the prefill — forget, and your sentences start mid-thought.
- **End the prefill mid-flow.** A prefill ending in a complete sentence invites a fresh start. One ending mid-sentence, or right at a structural marker like an opening brace, a heading, or a label, forces continuation in the shape you set. That is exactly why prefilling is so strong for format control: open a JSON object or a code fence and CLD continues inside that structure instead of adding preamble.
- **It suppresses throat-clearing.** Much of CLD's default preamble disappears when the first words are already written for it.
- **Model support varies.** As noted earlier in the course, newer model and SDK combinations may reject prefilled assistant messages. Check support on the model you deploy; where prefills are unavailable, system-prompt instructions plus structured output are your fallback.

## Stop Sequences

A stop sequence is a string that ends the response the moment CLD generates it. You pass a list, generation halts when any entry appears, and the returned text excludes the stop sequence itself.

Extend your helper with an optional parameter, included only when non-empty — the same conditional pattern you already use for `system`:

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

Try it on a counting task. Ask CLD to count from 1 to 10 with `"5"` as the stop sequence and the reply comes back as `1, 2, 3, 4, ` — generation stopped the instant "5" would have appeared, and the "5" itself is not included.

Precision matters here. The trailing comma and space survive because CLD generated them before the stop string. Use `", 5"` instead and you get the cleaner `1, 2, 3, 4`, because the comma-space is now part of the trigger and excluded along with it. When you design stop sequences, fold in the separator or marker characters you do not want in the output.

Check the response's `stop_reason` as well. It tells you a stop sequence ended generation, so your code can distinguish "finished naturally" from "cut at the marker" instead of inferring it from the text.

Stop sequences earn their keep in a handful of recurring situations:

- **Bounding lists and sections** — stop at the marker that would begin the next section when you only want the first.
- **Delimiter-based formats** — ask for content between markers, stop at the closing marker, and trailing commentary never arrives.
- **Consistent endpoints** — generation ends at a known place, which simplifies everything downstream that parses it.
- **Runaway prevention** — a hard endpoint independent of `max_tokens`, handy when CLD tends to keep going past the useful part.

Choose stop strings that cannot plausibly occur inside the content you want. `"5"` is fine for a counting demo and disastrous for text that legitimately contains the digit 5. Distinctive markers — a unique heading, an XML-style closing tag, a rare delimiter — are far safer.

Used together, the two levers compose beautifully: prefill the opening structure, stop at the closing marker, and generation is confined to exactly the region you want filled. That bracket is the core of the next lesson.

It also helps to see where these controls sit among everything you have so far. Your system prompt sets standing role and rules for the whole conversation; your user prompt carries the task for this turn; temperature sets sampling variability; the prefill sets the reply's opening words, stance, and format; stop sequences set its endpoint; and `max_tokens` is the hard length ceiling underneath it all.

The mechanical controls — prefill, stop sequences, max tokens — are enforced by the API. The instructional ones — system and user prompts — are followed by the model. Prefer mechanical enforcement for anything your code depends on, and instructions for judgment calls.

## Key takeaways

- Ending `messages` with an assistant turn prefills the reply; CLD continues from it without repeating it.
- Prefills steer stance and format and suppress preamble; prepend the prefill to the continuation yourself.
- Stop sequences end generation when generated and are excluded from the output; include separator characters in the trigger for clean results.
- Pick stop strings that cannot occur inside desired content, and confirm via `stop_reason`.
- Prefill plus stop sequence brackets generation into exactly the region you want — the foundation of structured output.

---

**Previous:** [Lesson 7: Response streaming](../07-response-streaming/README.md) · **Next:** [Lesson 9: Structured data](../09-structured-data/README.md) · [Back to Module 12 index](../../README.md)
