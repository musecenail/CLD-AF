# Structured data

> **Source:** [Structured data on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/structured-data) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- Why CLD's helpful default style — explanations wrapped around the content — breaks applications that need raw structured data
- The two-part technique that fixes it: assistant message prefilling plus stop sequences
- Extending your `chat` helper to accept stop sequences
- Cleaning up and parsing the result, and applying the same trick beyond JSON

Ask CLD for structured data — JSON, Python code, a bulleted list — and you will run into a familiar snag. CLD wants to be helpful, so it wraps your content in explanatory text. That is usually a virtue. Sometimes, though, you need just the raw data and nothing else.

Consider a web app you might build that generates AWS EventBridge rules. Your user types a description — say, a rule to monitor EC2 instances — clicks generate, and expects clean JSON they can copy and use right away, ideally with a copy button. If CLD hands back markdown fences and commentary, your user cannot simply copy the whole response. They have to pick out the JSON by hand.

## The Problem with Default Responses

By default, a request for JSON gets you something like this:

````markdown
```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": {
    "state": ["running"]
  }
}
```

This rule captures EC2 instance state changes when instances start running.
````

Look at what you actually received. The JSON itself is correct. The problem is the packaging: a markdown code block around it, and a sentence after it explaining what it does.

In a conversation, that packaging helps you. In your app, it creates friction — and if your code, rather than a person, consumes the output, a JSON parser simply fails on the surrounding text.

You could plead in the prompt — "respond with only JSON, no explanation" — and it often works. But "often" is not a foundation you want to build on. The reliable fix uses two API mechanics instead of persuasion.

## The Solution: Assistant Message Prefilling + Stop Sequences

You combine two features. **Assistant message prefilling** means you end your `messages` list with an assistant turn you wrote yourself, holding the opening of the reply. Because the API is stateless and simply continues the transcript you hand it, CLD treats that partial message as its own words so far and carries on from exactly that point.

A **stop sequence** is a string that ends the response the moment CLD generates it. You met stop sequences earlier as one of the conditions that can end a reply; here you use one deliberately.

Together, the two bracket your output. First, teach your `chat` helper to accept a list of stop sequences, included conditionally the same way you already include the system prompt:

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
    reply = client.messages.create(**params)
    return reply.content[0].text
```

Now set the trap. Your user message states the task, your prefilled assistant message opens a JSON code block, and the closing fence becomes the stop sequence:

```python
messages = []
add_user_message(messages, "Generate a very short EventBridge rule as JSON")
add_assistant_message(messages, "```json")

text = chat(messages, stop_sequences=["```"])
```

Walk through what happens:

1. Your user message tells CLD what to generate.
2. Your prefilled assistant message makes CLD think it has already started a markdown code block — so there is no room for a preamble, because the reply is already underway.
3. CLD continues with the only sensible next content: the JSON itself.
4. When CLD tries to close the code block with ```` ``` ````, your stop sequence fires and generation ends instantly, before any explanatory paragraph can follow.

What you get back is clean JSON with no extra formatting:

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": {
    "state": ["running"]
  }
}
```

Notice that neither fence appears in your result. The opening fence was your prefill, not generated text, and the closing fence was consumed as the stop trigger. Only the payload remains.

## Processing the Response

You may spot a few stray newline characters around the result, left over from where the fences sat. They are easy to handle — strip the text, then parse it:

```python
import json

rule = json.loads(text.strip())
```

Parsing right away doubles as your validation step. If `json.loads` succeeds, your downstream code receives a real object. If it raises, you have caught a malformed generation at the boundary, where you can retry, log, or fall back instead of letting a corrupt string travel deeper into your system.

Pair this with a low temperature, too. For extraction-style work, deterministic generation makes the format far more consistent.

## Beyond JSON

Nothing about this technique is specific to JSON. Reach for it whenever you need structured data without commentary:

- **Python code snippets** — prefill the opening fence with its language tag, and stop on the closing fence.
- **Bulleted lists** — prefill the first bullet marker, so CLD continues your list instead of introducing it.
- **CSV data** — prefill the header row, or the first field, so generation starts inside the data.
- **Any formatted content** where you want just the content, not explanations — SQL, configuration files, log lines, a letter with a required opening.

The pattern to remember: identify what CLD naturally wants to wrap your content in, then use that wrapper as your bracket. For code, it is usually a markdown code block. For lists, it might be a different formatting marker. The opening marker becomes your prefill, the closing marker becomes your stop sequence. You are not fighting the model's habits — you let it follow them and harvest only the middle.

Two caveats before you rely on this. First, pick stop sequences that cannot legitimately appear inside your content: a closing fence is safe for JSON, but it would truncate code that itself contains markdown fences. Second, prefilling is one of the features newer models may reject, which is why this course pins its model version; on models without prefill support, your modern alternatives are structured-output features and tool-based extraction, covered later in the curriculum.

Either way, the principle holds: constrain the output mechanically rather than asking nicely. That precise control over CLD's output format makes it far easier for you to plug Al-generated content into applications where clean, structured data is essential.

## Key takeaways

- CLD's default packaging — fences plus explanation — breaks copy-paste user experience and programmatic parsing.
- Prefill an assistant message with the opening marker so the reply starts inside the content; set the closing marker as a stop sequence so generation ends before commentary.
- Extend `chat` with a conditional `stop_sequences` parameter.
- Strip and parse the result immediately to validate it at the boundary.
- The same bracket trick works for code, lists, CSV, and any formatted output.

---

Previous: [Response streaming](../07-response-streaming/README.md) · [Back to module index](../../README.md) · Next: [Prompt evaluation](../09-prompt-evaluation/README.md)
