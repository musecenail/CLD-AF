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

Ask CLD for structured data — a JSON object, a Python function, a bulleted list — and you will usually get the data wrapped in hospitality: an introductory sentence, a markdown code fence, the content itself, then a closing explanation of what it did. For a human reader that is pleasant. For software it is contamination, and sometimes you need just the raw data with nothing else.

Picture a small web app that generates AWS EventBridge rules. Your user describes what to monitor, clicks generate, and expects clean JSON they can copy straight into their infrastructure. If the response arrives as prose plus a fenced code block plus commentary, "copy all" copies garbage, and your user has to select the JSON portion by hand.

The same friction shows up in pipelines. A parser fed markdown fences and explanations fails outright, or needs brittle cleanup code that breaks whenever CLD phrases the wrapping differently.

Prompting harder — "return ONLY JSON, no explanation" — helps, but it is an instruction the model follows probabilistically. The technique in this lesson is mechanical: it constrains generation itself, so there is nowhere for the wrapping to go.

## Combining Stop Sequences with Assistant Message Prefilling

The solution combines the two controls from Lesson 8 into a bracket around the payload:

1. **Prefill** the assistant turn with the opening marker of the structure — for JSON in a markdown block, the opening fence with its language tag.
2. **Stop** generation at the closing marker — the closing fence.

```python
history = []
add_user_turn(history, "Generate a very short EventBridge rule as JSON.")
add_assistant_turn(history, "```json")

text = send(history, stop_sequences=["```"])
print(text)
```

Run that and you get back just the JSON: no preamble, no fence, no commentary.

Note what you do *not* do here. In Lesson 8's stance-steering example you prepended the prefill to reassemble the reply. Here the prefill is scaffolding, not content, and discarding it is the whole point.

## How It Works Behind the Scenes

Walk through the request from CLD's side and the trick stops looking like a trick:

1. CLD reads your user message and plans a full reply: an introduction, the JSON, and an explanation.
2. It then sees the assistant turn already containing the opening fence, and treats the reply as already inside the JSON block. The introduction phase has, from its perspective, already happened.
3. It generates the JSON content itself.
4. When it tries to close the block with the closing fence, that string matches your stop sequence, generation halts immediately, and the fence is excluded from the returned text.

What you receive is exactly what was generated between the two markers — the payload, and nothing around it.

## Cleaning Up the Output

The returned text may carry leading or trailing newlines. Strip it, then parse it with a real parser rather than trusting its shape:

```python
import json

rule = json.loads(text.strip())
```

Parsing does double duty. It converts the text into a data structure your code can use, and it validates that CLD actually produced well-formed JSON. If `json.loads` raises, you have a clean, immediate signal to retry, repair, or fall back — far better than discovering malformed data three systems downstream.

Apply the same discipline to other formats: compile generated Python before you run it, split and sanity-check generated lists, and so on.

The bracket generalizes to any format with recognizable opening and closing markers:

- **Python code:** prefill the opening python fence, stop at the closing fence, and you get runnable source with no explanation.
- **Bulleted lists:** prefill with the first bullet marker, then stop at a marker that would begin commentary — or simply let the list end naturally once the prefill has committed CLD to list format.
- **Tagged sections:** prefill an opening tag such as `<result>` and stop at `</result>` when you design the format yourself. Invented markers are often better than markdown fences, because they cannot collide with content.

Three design rules keep the markers working for you. Make the prefill commit CLD to the format unambiguously — the more specific the opening, fence plus language tag or tag plus first field name, the less room for drift. Keep the stop sequence out of legitimate content: a closing code fence is safe for JSON but risky if generated code contains triple backticks inside a string. And keep `max_tokens` high enough for the full structure, checking `stop_reason` to tell "stopped at the marker" apart from "ran out of budget," since a truncated object will fail parsing either way.

Be clear-eyed about the limits, too. The bracket guarantees format boundaries, not schema: it cannot promise the JSON carries the fields, types, or values your application needs. That comes from specifying the structure precisely in your prompt and validating after parsing — and, later in this course, from tool use, where CLD fills in a declared schema.

Prefill support also varies by model. Where newer combinations reject prefilled assistant messages, this exact trick is unavailable, and tool-based structured output is your path. And clean extraction of a wrong EventBridge rule is still a wrong rule; evaluation, the next section, is how you measure that.

Within those limits, this is one of the highest-leverage small techniques in the API: two parameters turn "usually parseable" into "exactly the payload," so your applications get clean, usable data with no formatting or commentary to interfere downstream.

## Key takeaways

- CLD's explanatory wrapping around structured data breaks copy-paste and parsers; instructions alone only reduce it.
- Prefill the opening marker and stop at the closing marker; generation is confined to the payload.
- Discard the prefill, strip whitespace, and validate by parsing (`json.loads` for JSON).
- The technique generalizes to code, lists, and invented tag formats; choose markers that cannot collide with content.
- It guarantees format boundaries, not schema correctness — validate fields and values, and graduate to tool-based structure later.

---

**Previous:** [Lesson 8: Controlling model output](../08-controlling-model-output/README.md) · **Next:** [Lesson 10: Prompt evaluation](../10-prompt-evaluation/README.md) · [Back to Module 12 index](../../README.md)
