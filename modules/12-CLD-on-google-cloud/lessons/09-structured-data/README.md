# Lesson 9: Structured Data

> **Source:** [Structured data — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/structured-data)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain why CLD wraps structured output in explanation, and why that breaks downstream use.
- Combine an assistant prefill with a stop sequence to extract exactly the structured content.
- Apply the bracket technique to JSON, code, lists, and other formats.
- Clean and validate the returned text before using it.
- Recognize the limits of this technique and where tool-based structured output (later in the course) takes over.

## The problem: helpful wrapping

Ask CLD for structured data — a JSON object, a Python function, a bulleted list — and it typically returns the data wrapped in hospitality: an introductory sentence, a markdown code fence, the content, then a closing explanation of what it did. For a human reader that is pleasant. For software it is contamination.

Picture a small web app that generates AWS EventBridge rules: the user describes what to monitor, clicks generate, and expects clean JSON they can copy straight into their infrastructure. If the response arrives as prose plus a fenced code block plus commentary, "copy all" copies garbage; the user has to manually select the JSON portion. The same friction appears in pipelines: a parser fed markdown fences and explanations fails, or needs brittle cleanup code that breaks whenever CLD phrases the wrapping differently.

Prompting harder ("return ONLY JSON, no explanation") helps but is an instruction the model follows probabilistically. This lesson's technique is mechanical: it constrains generation itself so there is nowhere for wrapping to go.

## The bracket: prefill the opening, stop at the closing

Combine the two controls from Lesson 8:

1. **Prefill** the assistant turn with the opening marker of the structure — for JSON in a markdown block, the opening fence with its language tag.
2. **Stop** generation at the closing marker — the closing fence.

```python
history = []
add_user_turn(history, "Generate a very short EventBridge rule as JSON.")
add_assistant_turn(history, "```json")

text = send(history, stop_sequences=["```"])
print(text)
```

What happens inside the request:

- CLD reads the user request and would normally plan an introduction, the JSON, and an explanation.
- It then sees the assistant turn already containing the opening fence, and treats the reply as already inside the JSON block. The introduction phase has, from its perspective, already happened.
- It generates the JSON content itself.
- When it tries to close the block with the closing fence, that string matches the stop sequence, generation halts immediately, and the fence is excluded from the returned text.

The result is exactly what was generated between the two markers: the raw JSON, with no preamble, no fence, and no commentary. Note that you do **not** prepend the prefill here, unlike the stance-steering example in Lesson 8 — the prefill was scaffolding, not content, and discarding it is the point.

## Cleaning and validating

The returned text may carry leading or trailing newlines. Strip it, then parse it with a real parser rather than trusting its shape:

```python
import json

rule = json.loads(text.strip())
```

Parsing does double duty: it converts the text into a data structure your code can use, and it validates that CLD actually produced well-formed JSON. If `json.loads` raises, you have a clean, immediate signal to retry, repair, or fall back — far better than discovering malformed data three systems downstream. The same discipline applies to other formats: compile generated Python before running it, split and sanity-check generated lists, and so on.

## Generalizing beyond JSON

The bracket works for any format with recognizable opening and closing markers:

- **Python code:** prefill the opening python fence, stop at the closing fence; the result is runnable source with no explanation.
- **Bulleted lists:** prefill with the first bullet marker, stop at a marker that would begin commentary, or simply let the list end naturally once the prefill has committed CLD to list format.
- **Tagged sections:** prefill an opening tag such as `<result>` and stop at `</result>` when you design the format yourself. Invented markers are often better than markdown fences because they cannot collide with content.

Design rules for the markers:

- The prefill should commit CLD to the format unambiguously — the more specific the opening (fence plus language tag, tag plus first field name), the less room for drift.
- The stop sequence must not occur inside legitimate content. A closing code fence is safe for JSON but risky if the generated code itself contains triple backticks in a string.
- Keep `max_tokens` high enough for the full structure; a bracket does not help if generation is truncated mid-object, and a truncated object will fail parsing. Check `stop_reason` to distinguish "stopped at marker" from "ran out of budget."

## Limits of the technique

Be clear-eyed about what the bracket does and does not guarantee:

- **Format, not schema.** It guarantees you receive only the structured region; it does not guarantee the JSON has the fields, types, or values your application needs. Schema-level guarantees come from defining the structure precisely in the prompt and validating after parsing — and, later in this course, from tool use, where CLD fills in a declared schema.
- **Prefill support varies by model.** As flagged earlier, newer model/SDK combinations may reject prefilled assistant messages. Where prefills are unavailable, this exact trick is unavailable too, and tool-based structured output is the path.
- **Content quality is still the model's.** Clean extraction of a wrong EventBridge rule is still a wrong rule. Evaluation (the next section) is how you measure that.

Used within those limits, the bracket is one of the highest-leverage small techniques in the API: two parameters turn "usually parseable" into "exactly the payload."

## Key takeaways

- CLD's explanatory wrapping around structured data breaks copy-paste and parsers; instructions alone only reduce it.
- Prefill the opening marker and stop at the closing marker; generation is confined to the payload.
- Discard the prefill, strip whitespace, and validate by parsing (`json.loads` for JSON).
- The technique generalizes to code, lists, and invented tag formats; choose markers that cannot collide with content.
- It guarantees format boundaries, not schema correctness — validate fields and values, and graduate to tool-based structure later.

---

**Previous:** [Lesson 8: Controlling model output](../08-controlling-model-output/README.md) · **Next:** [Lesson 10: Prompt evaluation](../10-prompt-evaluation/README.md) · [Back to Module 12 index](../../README.md)
