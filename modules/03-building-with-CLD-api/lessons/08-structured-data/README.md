# Structured data

> **Source:** [Structured data on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/structured-data) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- Why CLD's helpful default style — explanations wrapped around the content — breaks applications that need raw structured data
- The two-part technique that fixes it: assistant message prefilling plus stop sequences
- Extending your `chat` helper to accept stop sequences
- Cleaning up and parsing the result, and applying the same trick beyond JSON

## The problem: commentary around the data

Ask CLD for JSON, code, or a list and it typically responds like a helpful colleague: a markdown code fence around the content, then a sentence or two explaining what it produced. In conversation that is a virtue. In an application it is friction — or outright breakage.

The lesson's example is a web app that generates AWS EventBridge rules: the user describes what they want, clicks generate, and expects clean JSON they can copy straight into their infrastructure. If CLD returns the rule wrapped in a ```` ```json ```` fence with an explanatory paragraph after it, the copy button copies the fence and the paragraph too. The user has to manually select just the JSON — and if your code, rather than a user, consumes the output, a JSON parser simply fails on the surrounding text.

The JSON itself is correct; the packaging is the problem. You could plead in the prompt — "respond with only JSON, no explanation" — and it often works, but "often" is not a foundation to build on. The reliable fix uses two API mechanics instead of persuasion.

## The technique: prefill plus stop sequence

**Assistant message prefilling** means ending your `messages` list with an assistant turn that you wrote, containing the opening of the reply. Because the API is stateless and simply continues the transcript you provide, CLD treats that partial assistant message as its own words so far and continues from exactly that point.

**Stop sequences** are strings that end generation the moment CLD produces them. Recall from the first lesson that a stop sequence is one of the three conditions that can end a reply; here you weaponize it deliberately.

Combined, they bracket the output. First, extend the `chat` helper to accept stop sequences, included conditionally like the system prompt:

```python
def chat(messages, system=None, temperature=1.0, stop_sequences=[]):
    params = {
        "model": model,
        "max_tokens": 1000,
        "messages": messages,
        "temperature": temperature,
    }
    if system:
        params["system"] = system
    if stop_sequences:
        params["stop_sequences"] = stop_sequences
    message = client.messages.create(**params)
    return message.content[0].text
```

Then set the trap:

```python
messages = []
add_user_message(messages, "Generate a very short EventBridge rule as JSON")
add_assistant_message(messages, "```json")

text = chat(messages, stop_sequences=["```"])
```

Step by step: the user message states the task. The prefilled assistant message makes CLD believe it has already begun its reply by opening a JSON code block — so there is no room for a preamble, because the reply is already underway. CLD continues with the only sensible next content: the JSON itself. When it finishes and tries to close the code block with ```` ``` ````, the stop sequence fires and generation ends instantly, before any explanatory paragraph can follow. The returned text is the JSON alone:

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": {
    "state": ["running"]
  }
}
```

Notice that neither the opening fence nor the closing fence appears in the result: the opening fence was your prefill, not generated text, and the closing fence was consumed as the stop trigger. What remains is exactly the payload.

## Processing the response

The raw result may carry stray leading or trailing newlines where the fence boundaries were. Strip before parsing:

```python
import json

rule = json.loads(text.strip())
```

Parsing immediately is also your validation step: if `json.loads` succeeds, downstream code receives a real object; if it raises, you have caught a malformed generation at the boundary, where you can retry, log, or fall back — rather than letting a corrupt string propagate into your system. Pair this with a low temperature for extraction-style tasks, since deterministic generation makes the format far more consistent.

## Beyond JSON

Nothing about the technique is JSON-specific. It works whenever you need formatted content without commentary:

- **Python or other code snippets** — prefill the opening fence with the language tag, stop on the closing fence.
- **Bulleted lists** — prefill the first bullet marker so CLD continues the list rather than introducing it.
- **CSV data** — prefill the header row, or the first field, so generation starts inside the data.
- **Any fixed-format output** — letters with a required opening, SQL, configuration files, log lines.

The general method is to identify what CLD naturally wraps the content in, then use that wrapper as your bracket: the opening marker becomes the prefill, the closing marker becomes the stop sequence. You are not fighting the model's habits; you are letting it follow them and harvesting only the middle.

Two caveats. First, choose stop sequences that cannot legitimately appear inside the content — a closing fence is safe for JSON but would truncate code that itself contains markdown fences. Second, prefilling is one of the features newer models may reject, which is why this course pins its model version; on models without prefill support, the modern alternatives are structured-output features and tool-based extraction, covered later in the curriculum. The underlying principle survives either way: constrain the output mechanically rather than asking nicely.

## Key takeaways

- CLD's default packaging — fences plus explanation — breaks copy-paste UX and programmatic parsing.
- Prefill an assistant message with the opening marker so the reply starts inside the content; set the closing marker as a stop sequence so generation ends before commentary.
- Extend `chat` with a conditional `stop_sequences` parameter.
- Strip and parse the result immediately to validate it at the boundary.
- The same bracket trick works for code, lists, CSV, and any formatted output.

---

Previous: [Response streaming](../07-response-streaming/README.md) · [Back to module index](../../README.md) · Next: [Prompt evaluation](../09-prompt-evaluation/README.md)
