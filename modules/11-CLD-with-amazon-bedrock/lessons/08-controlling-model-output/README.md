# Lesson 8: Controlling model output

**Source:** [Controlling model output — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/controlling-model-output)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Use prefilled assistant messages to steer how a response begins.
- Use stop sequences to halt generation at chosen markers.
- Combine both techniques (the foundation for clean structured data in Lesson 9).
- Know the bookkeeping each technique requires.

## Two levers beyond prompting

Prompt wording influences output, but two API-level techniques give mechanical control: **prefilling** decides how the response *starts*, and **stop sequences** decide where it *ends*. Together they bracket the model's generation precisely, which is exactly what programmatic use cases need.

## Prefilled assistant messages

Normally the message list ends with a user turn and the model composes its reply from scratch. Prefilling appends a partial assistant message after the user turn — the opening of the reply, written by you. The model reads it as its own already-started response and continues from precisely where your text ends, without repeating it.

```python
messages = []
add_user_message(messages, "Is coffee or tea better for breakfast?")
add_assistant_message(messages, "Coffee is better because")

continuation = chat(messages)
print("Coffee is better because" + continuation)
```

The model might continue with " it has more caffeine…" — building the case for coffee because the opening committed it to that position. Swap the prefill and you swap the steering: "Tea is better because" argues the other side; "They are the same because" forces neutrality. The opening words constrain everything downstream far more reliably than asking in the prompt and hoping.

Bookkeeping rules:

- The returned text is only the continuation. To present or store the full reply, concatenate your prefill with the returned text yourself.
- Prefill text should end mid-thought, exactly where you want the model to pick up — including trailing spaces or partial words if that is the seam you want.
- This deliberately breaks the "end with a user message" convention from Lesson 4; it is the sanctioned exception, and role alternation still holds (user → assistant).
- Support varies by model: some newer CLD models reject prefilled assistant messages, which is one reason this course pins Haiku 4.5. Verify support before depending on prefill in production.

Beyond debate-steering, prefill is a format tool: opening with "{" or a markdown fence forces the reply to be JSON or code from the first character, with no preamble to strip. Lesson 9 builds on that.

## Stop sequences

A stop sequence is a string that, the moment the model generates it, ends generation immediately. The stop string itself is **not** included in the returned text. You pass a list via `inferenceConfig`:

```python
def chat(messages, system=None, temperature=1.0, stop_sequences=None):
    inference = {"temperature": temperature}
    if stop_sequences:
        inference["stopSequences"] = stop_sequences
    params = {
        "modelId": MODEL_ID,
        "messages": messages,
        "inferenceConfig": inference,
    }
    if system:
        params["system"] = [{"text": system}]
    response = bedrock.converse(**params)
    return response["output"]["message"]["content"][0]["text"]
```

Example: ask the model to count from 1 to 10 with `stop_sequences=["5"]` and you get back "1, 2, 3, 4," — generation halted the instant "5" was produced, and the "5" is excluded. Multiple sequences are allowed; whichever occurs first wins:

```python
chat(messages, stop_sequences=["5", "3, 4"])
```

That call stops even earlier, at "3, 4". Choose stop strings that are unambiguous markers: a closing markdown fence, a delimiter like `</answer>`, a section header you never want emitted. Beware overly common strings — stopping on "the" would truncate almost any reply immediately, and a stop sequence that appears inside legitimate content will cut it short.

Typical uses:

- **Length/shape control** — end output at a natural breakpoint instead of relying on the model to stop politely.
- **Structured output boundaries** — halt at the closing delimiter of a JSON block or XML section (Lesson 9).
- **Suppressing trailing commentary** — stop at the marker where explanation would begin, keeping only the payload.

When generation ends this way, the response's stop reason reflects it, so production code can distinguish "model finished" from "we cut it off."

## Combining the levers

Prefill controls the head, stop sequences control the tail. Prefill "```json" and stop on "```" and the model can only produce the JSON body between the fences — no header, no explanation, no closing fence in your result. That combination is the subject of the next lesson; recognize it here as the general pattern: *constrain the opening, fence the ending, harvest the middle.*

## Common mistakes

- **Forgetting to reattach the prefill** when displaying or storing the reply, leaving a sentence that starts mid-stream.
- **Expecting the stop sequence in the output.** It is excluded by design; add it back yourself if your format needs it.
- **Choosing stop strings that occur naturally** in desired content, causing premature truncation.
- **Assuming universal model support for prefill.** Check the target model; newer ones may reject it.
- **Using these levers where a system prompt suffices.** Mechanical control is for format guarantees; tone and scope belong in the system prompt.

## Key takeaways

- Prefilling writes the reply's opening for the model; it continues seamlessly and does not repeat your text.
- Stop sequences halt generation on sight and are excluded from the result; first match wins.
- Together they bracket output precisely — the basis for clean structured data.
- Mind the bookkeeping: reattach prefills, expect stop strings to be missing, verify model support.

---

[Module index](../../README.md) · Previous: [Lesson 7: Streaming](../07-streaming/README.md) · Next: [Lesson 9: Structured data](../09-structured-data/README.md)
