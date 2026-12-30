# Temperature

> **Source:** [Temperature on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/temperature) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- How generation works at the token level: tokenization, next-token probabilities, and sampling
- What the `temperature` parameter (0 to 1) does to those probabilities
- Recommended temperature ranges for factual, general, and creative tasks
- Adding temperature support to your `chat` helper and testing its effect

Temperature is one of the first knobs you will reach for. Turn it down and CLD answers predictably; turn it up and you get more variety — and more surprises. Here is what the setting actually changes, so you can pick a value on purpose.

## How CLD Generates Text

Before you touch the dial, look at what it controls. Send CLD a prompt such as "What do you think?" and three steps repeat until the reply is finished:

- **Tokenization** — your input is split into tokens, the chunks the model reads and writes.
- **Prediction** — CLD assigns a probability to each candidate for the next token.
- **Sampling** — one token is picked in line with those probabilities, added to the text, and the loop runs again.

In that example, the next token might be "about" with about a 30% chance, "would" at 20%, and "of", "is", and "when" at 10% each, with smaller shares for options like "makes" and "we" at 5% each.

Notice: CLD does not always take the most likely token — it samples. That is why the same question can get two differently worded answers, and temperature governs how adventurous that sampling gets.

## What Temperature Does

You pass temperature as a decimal from 0 to 1. It reshapes the probability spread before the next token is sampled — picture a creativity dial on the response.

Push it close to 0 and the spread sharpens until the leading token holds nearly everything. In the example above, "about" climbs to effectively 100% and the rest fall to 0%. You will get the most likely completion, the same way, run after run.

Push it close to 1 and the spread flattens: the leader drops from 30% to about 23% in the lesson's chart, while trailing candidates rise to 18%, 15%, 12%, 12%, 11%, and 9%. Less obvious tokens now win sometimes, so output varies more.

Halfway settings sit between those extremes: the favorite still wins most of the time, but alternatives break through often enough to keep phrasing natural. And keep one caveat in mind — "creative" only means "more willing to choose a less probable token." Sometimes that gives you a fresh idea; sometimes drift or an error, because a token can be improbable for a good reason.

## Interactive Temperature Demo

The lesson includes a slider you can drag to watch the distribution move: raise the temperature and the bars even out; lower it and one bar takes over.

At a mid setting around 0.49, "about" holds roughly 60% while every other candidate sits under 10%. At 0.0 the winner takes 100% — deterministic. At 1.0 chances spread across all candidates, and randomness has real room to work.

## Choosing the Right Temperature

Different jobs reward different settings. Match the range to what you need from the output.

### Low Temperature (0.0 - 0.3)

Reach for this band when consistency matters most:

- Factual responses
- Coding assistance
- Data extraction, where the same input should give you the same fields every time
- Content moderation, where your verdicts need to stay stable

### Medium Temperature (0.4 - 0.7)

This is your general-purpose band:

- Summarization
- Educational content
- Problem-solving
- Creative writing with constraints, such as a fixed format or length

### High Temperature (0.8 - 1.0)

Turn it up when variety is the point:

- Brainstorming
- Creative writing
- Marketing content, where you want several distinct angles to choose from
- Joke generation

Rule of thumb: if someone will check your output against a right answer, stay low; if they will pick a favorite from several options, go high.

## Implementing Temperature in Code

Adding the parameter to the `chat` helper you built earlier takes two small changes. Give the function a `temperature` argument defaulting to 1.0, and put that value into the params dictionary you send:

```python
def chat(messages, system=None, temperature=1.0):
    params = {
        "model": model,
        "max_tokens": 1000,
        "messages": messages,
        "temperature": temperature,
    }
    if system:
        params["system"] = system
    reply = client.messages.create(**params)
    return reply.content[0].text
```

Unlike `system`, you always send temperature, since the default stands on its own; callers override it per task — `chat(messages, temperature=0.0)` for extraction, `chat(messages, temperature=0.9)` for brainstorming. One compatibility note: some newer models reject this parameter entirely, so if a request fails over temperature, check whether you have drifted from the course's pinned model first.

## Testing Temperature Effects

You will see the contrast best on an open-ended prompt. Ask for a one-sentence movie idea and run it at both ends of the dial:

```python
messages = []
add_user_message(messages, "Give me a one-sentence movie idea.")

predictable = chat(messages, temperature=0.0)
varied = chat(messages, temperature=1.0)
```

At 0.0 you tend to get the same idea back — the lesson's example is a time-traveling archaeologist keeping ancient artifacts from being stolen. At 1.0, calls wander across themes, characters, and plot devices.

Run each setting several times before you draw conclusions: temperature moves probabilities, not guarantees, so one sample at each end can mislead you. Even at 1.0 CLD may repeat itself, and even at 0.0 "deterministic" means "nearly always the same," since serving infrastructure can add tiny variations.

That pays off in your development work: when you compare two prompts, pin the temperature low, so differences come from your prompt change, not sampling luck. The evaluation section builds on exactly that idea.

## Key Takeaways

- Generation samples each next token from a probability distribution, and temperature reshapes that distribution before sampling.
- Near 0 you get a sharp distribution and consistent, deterministic answers; near 1 you get a flat distribution and varied, creative, riskier ones.
- Temperature never guarantees a different output — it only changes the odds of getting one, so similar responses can still appear at high settings.
- Need consistent, factual responses? Use a low temperature. Want creative brainstorming? Dial it up. Somewhere in between, a medium setting serves most general tasks well.
- Add `temperature` to your `chat` helper with a default and override it per call — and remember that some newer models reject the parameter.

Of all the parameters you can adjust, this is one of the most practical for tuning CLD's behavior to your use case.

---

Previous: [System prompts](../05-system-prompts/README.md) · [Back to module index](../../README.md) · Next: [Response streaming](../07-response-streaming/README.md)
