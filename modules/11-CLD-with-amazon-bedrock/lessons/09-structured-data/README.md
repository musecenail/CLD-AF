# Lesson 9: Structured data

**Source:** [Structured data — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/structured-data)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain why CLD's default formatting breaks programmatic use of structured output.
- Combine assistant prefill with a stop sequence to capture only the payload.
- Clean and validate the result (strip, `json.loads`).
- Generalize the delimiter technique to code, CSV, lists, and config.

## The helpfulness problem

Ask CLD for JSON and, by default, you rarely get *just* JSON. You get a markdown document: a heading, a fenced code block containing the JSON, and a paragraph explaining it. For a human reading documentation that is delightful. For an application it is a defect.

Picture an EventBridge rule generator: the user describes a rule ("monitor EC2 instances"), clicks Generate, and expects clean JSON with a copy button. If the response arrives wrapped in fences and commentary, copy-paste grabs the wrapper too, and any code trying to parse the response fails outright. The user is forced to manually select the JSON portion — exactly the friction the feature existed to remove.

The root cause is not disobedience; it is default chat formatting. The fix is not begging harder in the prompt ("respond with ONLY JSON, no explanation!!"), which works until it doesn't. The fix is mechanical: prefill plus stop sequence, from Lesson 8.

## The technique

Prefill the assistant message with the opening markdown fence, and set the closing fence as a stop sequence:

```python
messages = []
add_user_message(messages, "Generate a very short EventBridge rule as JSON.")
add_assistant_message(messages, "```json")

text = chat(messages, stop_sequences=["```"])
```

Step by step:

1. The model sees an assistant message already containing "```json" and concludes it has begun writing a JSON code block.
2. Instead of composing a heading and opening fence itself, it jumps straight to generating the JSON body.
3. When the JSON is complete, the model's natural next move is to close the fence with "```" — and the stop sequence fires, halting generation before the fence (and any trailing explanation) is emitted.
4. What returns is the content between the delimiters: the JSON itself, typically with a little surrounding whitespace.

You have leveraged the model's own formatting instincts instead of fighting them: it still "writes a markdown code block," but you supplied the opening, confiscated the closing, and kept only the middle.

## Cleaning and validating

Treat the returned text as untrusted input and process it defensively:

```python
import json

clean = text.strip()
rule = json.loads(clean)          # raises if the payload is not valid JSON
pretty = json.dumps(rule, indent=2)
```

`strip()` removes the newlines that usually hug the payload. `json.loads` both validates and converts to a Python object you can inspect, modify, and re-serialize canonically — which also normalizes whatever spacing the model chose. Wrap the parse in error handling: on failure, retry (perhaps at lower temperature, Lesson 6), fall back, or surface an error, but never pass unvalidated model output into a system that assumes structure. For non-JSON payloads, `strip()` plus format-specific checks (compile the code, count CSV columns) play the same role.

## Beyond JSON

The pattern generalizes to anything CLD habitually wraps in delimiters:

- **Python or other code** — prefill "```python", stop on "```".
- **Bulleted lists** — prefill the first bullet marker or a heading you control, stop at the marker where commentary would start.
- **CSV data** — prefill the header row or an opening fence, stop at the closing fence.
- **Configuration files** — YAML/TOML/INI inside fences, same treatment.
- **Any copyable artifact** where clean output is the product.

The recipe is always: identify the delimiters the model would naturally place around this content type, prefill the opening one, stop on the closing one, harvest and validate the middle.

## Limits and the road ahead

Be clear-eyed about what this technique is: a formatting harness, not a schema guarantee. It reliably removes wrapper text, but the JSON inside can still be syntactically invalid or missing fields you need — hence validation, and hence later course sections on tool use, where the model returns structured arguments against a JSON Schema you define, which is the stronger tool for serious extraction. Prefill support also varies by model (newer models may reject it), so confirm support on your target model. Within those limits, prefill-plus-stop is simple, effective, and available today.

Finally, keep the request itself aligned with the mechanism: ask for the artifact plainly, in the format you are about to fence. The prefill works because the model's next-token expectations already point at the payload; a prompt that asks for explanation plus JSON fights the prefill and produces worse hybrids. Prompt, prefill, and stop sequence should all tell the same story about what the response is.

## Common mistakes

- **Prompt-begging instead of mechanism** — "ONLY JSON" instructions that fail intermittently in production.
- **Skipping validation** and feeding raw model text to a parser or API downstream.
- **Forgetting `strip()`**, then wondering why parsing chokes on surrounding newlines.
- **Choosing a stop sequence that appears inside the payload** (for example, code that itself contains triple backticks), truncating valid output.
- **Assuming schema compliance** — clean delimiters do not guarantee required fields; validate structure, not just syntax.

## Key takeaways

- Default chat formatting wraps structured data in headings, fences, and commentary that break parsing and copy-paste.
- Prefill the opening delimiter and stop on the closing one to capture only the payload.
- Always strip and validate (`json.loads` for JSON) before use.
- The delimiter technique generalizes to code, CSV, lists, and config; tool use later provides schema-level guarantees.

---

[Module index](../../README.md) · Previous: [Lesson 8: Controlling model output](../08-controlling-model-output/README.md) · Next: [Lesson 10: Prompt evaluation](../10-prompt-evaluation/README.md)
