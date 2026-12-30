# Lesson 9: Structured data

**Source:** [Structured data — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/structured-data)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Explain why CLD's default formatting breaks programmatic use of structured output.
- Combine assistant prefill with a stop sequence to capture only the payload.
- Clean and validate the result (strip, `json.loads`).
- Generalize the delimiter technique to code, CSV, lists, and config.

When you ask CLD for JSON, you usually get more than JSON, and that extra formatting breaks your code. In this lesson, you'll combine prefill with a stop sequence to capture only the payload. Then you'll clean and validate what comes back.

## The Problem with Default Responses

Ask CLD for JSON, and by default you rarely get *just* JSON. You get a markdown document: a heading, a fenced code block holding the JSON, and a paragraph explaining it.

For a person reading documentation, that's delightful. For your application, it's a defect.

Here's a concrete case. Picture an EventBridge rule generator. Your user describes a rule, like "monitor EC2 instances", clicks Generate, and expects clean JSON with a copy button. If the response arrives wrapped in fences and commentary, copy-paste grabs the wrapper too. And any code that tries to parse the response fails outright. Your user has to select the JSON portion by hand, which is exactly the friction the feature was meant to remove.

The root cause isn't disobedience. It's default chat formatting. And the fix isn't begging harder in the prompt, with something like "respond with ONLY JSON, no explanation!!". That works until it doesn't. The fix is mechanical: prefill plus a stop sequence, from Lesson 8.

## The Solution: Assistant Message Prefilling + Stop Sequences

Here's the technique. You prefill the assistant message with the opening markdown fence, and you set the closing fence as a stop sequence:

```python
messages = []
add_user_message(messages, "Generate a very short EventBridge rule as JSON.")
add_assistant_message(messages, "```json")

text = chat(messages, stop_sequences=["```"])
```

That's the whole setup. You supply the opening delimiter, CLD generates the content, and generation stops at the closing delimiter.

## How It Works Behind the Scenes

Here's what happens, step by step:

1. CLD sees an assistant message that already contains "```json", so it concludes it has started writing a JSON code block.
2. Instead of composing a heading and an opening fence itself, it jumps straight to generating the JSON body.
3. When the JSON is complete, CLD's natural next move is to close the fence with "```". The stop sequence fires at that moment, halting generation before the fence, and any trailing explanation, gets emitted.
4. What returns is the content between the delimiters: the JSON itself, usually with a little whitespace around it.

You've used CLD's own formatting instincts instead of fighting them. It still "writes a markdown code block", but you supplied the opening, confiscated the closing, and kept only the middle.

## Processing the Results

Treat the returned text as untrusted input, and process it defensively:

```python
import json

clean = text.strip()
rule = json.loads(clean)          # raises if the payload is not valid JSON
pretty = json.dumps(rule, indent=2)
```

Here's what each step does for you. `strip()` removes the newlines that usually hug the payload. `json.loads` validates the text and converts it into a Python object you can inspect, modify, and re-serialize in a canonical form, which also normalizes whatever spacing CLD chose.

Wrap the parse in error handling. If it fails, retry, perhaps at a lower temperature (Lesson 6), fall back, or surface an error. Just don't pass unvalidated model output into a system that assumes structure. For non-JSON payloads, `strip()` plus format-specific checks, like compiling the code or counting CSV columns, play the same role.

## Beyond JSON

The pattern generalizes to anything CLD habitually wraps in delimiters:

- **Python or other code** — prefill "```python", stop on "```".
- **Bulleted lists** — prefill the first bullet marker or a heading you control, and stop at the marker where commentary would start.
- **CSV data** — prefill the header row or an opening fence, and stop at the closing fence.
- **Configuration files** — YAML, TOML, or INI inside fences, with the same treatment.
- **Any copyable artifact** where clean output is the product.

The recipe is always the same. Identify the delimiters CLD would naturally place around this content type, prefill the opening one, stop on the closing one, then harvest and validate the middle.

Be clear about the limits, though. This is a formatting harness, not a schema guarantee. It reliably removes wrapper text, but the JSON inside can still be syntactically invalid or missing fields you need. That's why you validate, and it's why later sections cover tool use, where CLD returns structured arguments against a JSON Schema you define. That's the stronger tool for serious extraction. Prefill support also varies by model, and newer models may reject it, so confirm support on your target model. Within those limits, prefill plus stop is simple, effective, and available today.

Finally, keep your request aligned with the mechanism. Ask for the artifact plainly, in the format you're about to fence. The prefill works because CLD's next-token expectations already point at the payload. A prompt that asks for explanation plus JSON fights the prefill and produces worse hybrids. Your prompt, prefill, and stop sequence should all tell the same story about what the response is.

A few mistakes to avoid:

- **Prompt-begging instead of using the mechanism.** "ONLY JSON" instructions fail intermittently in production.
- **Skipping validation** and feeding raw model text to a parser or API downstream.
- **Forgetting `strip()`**, then wondering why parsing chokes on the surrounding newlines.
- **Choosing a stop sequence that appears inside the payload**, like code that itself contains triple backticks. That truncates valid output.
- **Assuming schema compliance.** Clean delimiters don't guarantee the required fields. Validate structure, not just syntax.

## Key takeaways

- Default chat formatting wraps structured data in headings, fences, and commentary, and that breaks parsing and copy-paste.
- Prefill the opening delimiter and stop on the closing one to capture only the payload.
- Always strip and validate before use, with `json.loads` for JSON.
- The delimiter technique generalizes to code, CSV, lists, and config. Tool use later gives you schema-level guarantees.

---

[Module index](../../README.md) · Previous: [Lesson 8: Controlling model output](../08-controlling-model-output/README.md) · Next: [Lesson 10: Prompt evaluation](../10-prompt-evaluation/README.md)
