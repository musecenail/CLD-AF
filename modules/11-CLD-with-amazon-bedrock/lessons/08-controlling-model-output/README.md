# Lesson 8: Controlling model output

**Source:** [Controlling model output — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/controlling-model-output)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Use prefilled assistant messages to steer how a response begins.
- Use stop sequences to halt generation at chosen markers.
- Combine both techniques (the foundation for clean structured data in Lesson 9).
- Know the bookkeeping each technique requires.

Prompt wording influences what CLD writes, but you also have two API-level levers for mechanical control. Prefilling decides how a response starts, and stop sequences decide where it ends. In this lesson, you'll use both, and together they'll bracket CLD's generation precisely, which is what programmatic use cases need.

## Prefilled Assistant Messages

Normally, your message list ends with a user turn, and CLD composes its reply from scratch. Prefilling changes that. You append a partial assistant message after the user turn: the opening of the reply, written by you.

CLD reads that text as its own already-started response. It continues from exactly where your text ends, and it doesn't repeat your opening.

Here's an example:

```python
messages = []
add_user_message(messages, "Is coffee or tea better for breakfast?")
add_assistant_message(messages, "Coffee is better because")

continuation = chat(messages)
print("Coffee is better because" + continuation)
```

CLD might continue with " it has more caffeine…", building the case for coffee because your opening already committed it to that position.

Swap the prefill, and you swap the steering. "Tea is better because" argues the other side. "They are the same because" forces neutrality. Your opening words constrain everything that follows, and they do it far more reliably than asking in the prompt and hoping.

Here are the bookkeeping rules to keep in mind:

- The returned text is only the continuation. To display or store the full reply, concatenate your prefill with the returned text yourself.
- End your prefill mid-thought, exactly where you want CLD to pick up. Include a trailing space or a partial word if that's the seam you want.
- This deliberately breaks the "end with a user message" convention from Lesson 4. It's the sanctioned exception, and role alternation still holds: user, then assistant.
- Support varies by model. Some newer CLD models reject prefilled assistant messages, which is one reason this course pins Haiku 4.5. Verify support before you depend on prefill in production.

Prefill is also a format tool, not just a steering tool. Open with "{" or a markdown fence, and you force the reply to be JSON or code from the first character, with no preamble to strip. Lesson 9 builds on that.

## Stop Sequences

A stop sequence is a string that ends generation the moment CLD produces it. The stop string itself is **not** included in the returned text.

You pass a list of stop sequences through `inferenceConfig`. Here's the `chat` helper updated to support that:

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

Here's how it behaves. Ask CLD to count from 1 to 10 with `stop_sequences=["5"]`, and you get back "1, 2, 3, 4,". Generation halted the instant "5" was produced, and the "5" is excluded.

You can pass multiple sequences, and whichever occurs first wins:

```python
chat(messages, stop_sequences=["5", "3, 4"])
```

That call stops even earlier, at "3, 4".

Choose stop strings that work as unambiguous markers: a closing markdown fence, a delimiter like `</answer>`, or a section header you never want emitted. Watch out for overly common strings. Stopping on "the" would truncate almost any reply right away, and a stop sequence that appears inside legitimate content will cut that content short.

Here are the typical uses:

- **Length and shape control** — end output at a natural breakpoint instead of relying on CLD to stop politely.
- **Structured output boundaries** — halt at the closing delimiter of a JSON block or XML section (Lesson 9).
- **Suppressing trailing commentary** — stop at the marker where explanation would begin, so you keep only the payload.

When generation ends this way, the response's stop reason reflects it. Your production code can tell "CLD finished" apart from "we cut it off."

Here's how the two levers combine. Prefill controls the head, and stop sequences control the tail. Prefill "```json" and stop on "```", and CLD can only produce the JSON body between the fences: no header, no explanation, and no closing fence in your result. That combination is the subject of the next lesson. For now, recognize the general pattern: constrain the opening, fence the ending, and harvest the middle.

A few mistakes to avoid:

- **Forgetting to reattach the prefill** when you display or store the reply. You end up with a sentence that starts mid-stream.
- **Expecting the stop sequence in the output.** It's excluded by design. Add it back yourself if your format needs it.
- **Choosing stop strings that occur naturally** in the content you want. That causes premature truncation.
- **Assuming every model supports prefill.** Check your target model, because newer ones may reject it.
- **Using these levers where a system prompt suffices.** Mechanical control is for format guarantees. Tone and scope belong in the system prompt.

## Key takeaways

- Prefilling writes the reply's opening for CLD. It continues from there and doesn't repeat your text.
- Stop sequences halt generation on sight and are excluded from the result. The first match wins.
- Together, they bracket output precisely, and that's the basis for clean structured data.
- Mind the bookkeeping: reattach prefills, expect stop strings to be missing, and verify model support.

---

[Module index](../../README.md) · Previous: [Lesson 7: Streaming](../07-streaming/README.md) · Next: [Lesson 9: Structured data](../09-structured-data/README.md)
