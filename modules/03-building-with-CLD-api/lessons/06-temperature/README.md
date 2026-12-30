# Temperature

> **Source:** [Temperature on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/temperature) — Building with the CLD API, Section 1: Accessing CLD with the API.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- How generation works at the token level: tokenization, next-token probabilities, and sampling
- What the `temperature` parameter (0 to 1) does to those probabilities
- Recommended temperature ranges for factual, general, and creative tasks
- Adding temperature support to your `chat` helper and testing its effect

## Generation is repeated sampling

To understand temperature, start with how CLD produces text. Given a prompt, three things happen in a loop:

1. **Tokenization** — the input is broken into tokens, the chunks the model reads and writes.
2. **Prediction** — the model calculates a probability for every possible next token. For a prompt ending in "What do you think?", the distribution might put roughly 30% on "about", 20% on "would", 10% each on "of", "is", and "when", and smaller shares on other candidates.
3. **Sampling** — one token is chosen according to those probabilities, appended to the text, and the loop repeats: new probabilities, new choice, until the reply is complete.

The crucial point is step 3. CLD does not simply emit the most probable token every time; it *samples* from the distribution. That sampling is why asking the same question twice can yield two differently worded answers, and temperature is the dial that controls how adventurous the sampling is.

## What temperature does

Temperature is a decimal between 0 and 1 that reshapes the probability distribution before sampling:

- **Near 0**, the distribution sharpens until the top token takes essentially all the probability — in the example above, "about" goes to 100%. Selection becomes effectively deterministic: the same prompt produces the same, most-likely completion every time.
- **Near 1**, the distribution flattens. The leading token's share drops (from 30% toward the low twenties in the lesson's illustration) and less likely candidates gain real chances of being picked. Output becomes more varied and surprising — and less predictable.
- **In between**, around 0.5, the favorite still dominates but alternatives occasionally win, giving natural variation without chaos.

Think of it as a creativity dial, with the caveat that "creativity" here means willingness to choose less probable tokens. At high temperature that yields fresh phrasing and unexpected ideas; it can equally yield drift, inconsistency, and errors, because improbable tokens are sometimes improbable for good reason.

## Choosing a temperature by task

Match the setting to what the task rewards:

**Low (0.0–0.3)** — when correctness and consistency matter most:
- Factual question answering
- Coding assistance
- Data extraction, where the same input must yield the same fields every run
- Content moderation and classification, where verdicts must be stable and auditable

**Medium (0.4–0.7)** — the general-purpose band:
- Summarization
- Educational content
- Problem-solving and analysis
- Creative writing that must respect constraints (format, length, facts)

**High (0.8–1.0)** — when variety is the point:
- Brainstorming and ideation
- Open-ended creative writing
- Marketing copy, where you want many distinct angles to choose from
- Jokes and other deliberately playful generation

A useful rule: if a human will check the output against a right answer, stay low; if a human will pick a favorite from several options, go high and generate several.

## Implementing temperature

Extend the `chat` helper from the system-prompts lesson with a `temperature` parameter, defaulting to 1.0, and include it in the params dictionary:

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
    message = client.messages.create(**params)
    return message.content[0].text
```

Unlike `system`, temperature is always sent — it has a sensible default, so there is no `None` problem to guard against. Callers override it per task: `chat(messages, temperature=0.0)` for extraction, `chat(messages, temperature=0.9)` for brainstorming.

One compatibility note carried over from the setup lesson: some newer models reject the `temperature` parameter entirely. If a request fails complaining about temperature, check whether you have drifted from the course's pinned model before debugging anything else.

## Testing the effect

The effect is easiest to see on an open-ended prompt, such as asking for a one-sentence movie idea:

```python
messages = []
add_user_message(messages, "Give me a one-sentence movie idea.")

answer = chat(messages, temperature=0.0)   # predictable
answer = chat(messages, temperature=1.0)   # varied
```

Run the low-temperature version repeatedly and you tend to get the same idea or close variants — the lesson's example is a time-traveling archaeologist protecting ancient artifacts. Run at 1.0 and successive calls wander across themes, characters, and plot devices. Try each setting several times: temperature changes probabilities, not guarantees, so a single sample at each setting can mislead. Even at 1.0, CLD may occasionally repeat itself; even at 0.0, treat "deterministic" as "nearly always the same" rather than a contractual guarantee, since serving infrastructure can introduce tiny variations.

That probabilistic nature has a practical consequence for development: when you test prompts, fix the temperature (low) so that differences between runs reflect your prompt changes rather than sampling luck. The evaluation section builds on exactly this idea.

## Key takeaways

- Generation samples each next token from a probability distribution; temperature reshapes that distribution before sampling.
- Near 0: sharp distribution, deterministic, consistent. Near 1: flat distribution, varied, creative, riskier.
- Low for factual/extraction/moderation work, medium for general tasks, high for brainstorming and creative generation.
- Add `temperature` to your `chat` helper with a default and override per call; remember some newer models reject the parameter.
- Temperature shifts odds, not certainties — test with repeated runs, and pin it low when comparing prompts.

---

Previous: [System prompts](../05-system-prompts/README.md) · [Back to module index](../../README.md) · Next: [Response streaming](../07-response-streaming/README.md)
