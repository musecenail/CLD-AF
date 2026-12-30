# Lesson 6: Temperature

> **Source:** [Temperature — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/temperature)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain text generation as tokenization, next-token prediction, and sampling.
- Describe what temperature does to the sampling distribution.
- Choose a temperature range appropriate to a task: factual/extraction work versus brainstorming.
- Add a `temperature` parameter to your chat helper.
- Set expectations correctly: temperature shifts probabilities; it guarantees neither identical nor different outputs.

## Generation is sampling from probabilities

Recall from Lesson 1 that CLD builds a reply one token at a time. The three steps that matter here:

1. **Tokenization** — the input is broken into tokens.
2. **Prediction** — the model computes a probability for every plausible next token. For a prompt ending in "What do you think?", the distribution might put roughly 30% on "about", 20% on "would", 10% each on a few other continuations, and small probabilities on the long tail.
3. **Sampling** — one token is chosen according to those probabilities, appended to the sequence, and the process repeats.

Temperature is a dial on step 3. It reshapes the distribution before sampling: it does not change what the model knows or which continuations it considers plausible, only how sharply the choice favors the most probable option.

## What the dial does

Temperature is a decimal between 0 and 1 for CLD.

- **Near 0**, the distribution sharpens until the top token wins almost every time. Output becomes highly predictable and repeatable: run the same prompt again and you get the same or nearly the same wording.
- **Near 1**, probability mass spreads more evenly across the plausible tokens. Lower-probability continuations get picked more often, so phrasing and even ideas vary more from run to run — the output feels more creative, and also less controlled.

Neither extreme is "better." They are different tools, and mismatching them to the task is the error: a data-extraction job at temperature 1 will eventually return a creatively rephrased field your parser cannot read, while a brainstorming feature at temperature 0 will hand every user the same first idea.

## Choosing a setting by task

The lesson's ranges are a good starting heuristic:

**Low (0.0–0.3) — consistency first**

- Factual question answering
- Coding assistance
- Data extraction and classification
- Content moderation

Anywhere a downstream system consumes the output, or a human expects the same answer to the same question, stay low.

**Medium (0.4–0.7) — balanced**

- Summarization
- Educational content
- Problem-solving and explanation
- Creative writing that still has constraints (tone, format, length)

Some variation keeps prose natural; the task still anchors the content.

**High (0.8–1.0) — variety first**

- Brainstorming and ideation
- Open-ended creative writing
- Marketing copy variants
- Jokes and other deliberately divergent generation

Here, getting ten different answers is the point, and an occasional odd one is an acceptable cost.

Treat these as starting points to tune with evaluation (Section 2 of this course is about measuring exactly that), not as universal constants. The right value depends on your prompt, your model, and what failure looks like for your users.

## Adding temperature to the chat helper

Extend the helper from the system-prompts lesson with a `temperature` argument. The course defaults it to 1.0, which matches the API's own default behavior when the parameter is omitted:

```python
def send(history: list, system: str | None = None,
         temperature: float = 1.0) -> str:
    params = {
        "model": model,
        "max_tokens": 1000,
        "messages": history,
        "temperature": temperature,
    }
    if system:
        params["system"] = system

    reply = client.messages.create(**params)
    return reply.content[0].text
```

One caution carried over from Lesson 3: the course pins an older SDK and model partly because newer combinations reject `temperature`. When you use current models in your own work, check whether the parameter is accepted before designing around it — sampling controls are one of the areas where model generations differ.

## Seeing the effect

A movie-idea prompt makes the contrast visible:

```python
history = []
add_user_turn(history, "Give me a one-sentence movie idea.")

for temp in (0.0, 0.0, 1.0, 1.0):
    print(temp, "->", send(history, temperature=temp))
```

At 0.0 you will typically see the same concept recur — something like a time-traveling archaeologist protecting ancient artifacts — because the highest-probability path is taken every time. At 1.0 the concepts diverge: different genres, premises, and phrasings across runs.

## Expectations and limits

- **Temperature changes probabilities, not guarantees.** High temperature can still produce similar outputs twice, especially when one continuation dominates. Low temperature is *nearly* deterministic, not a contractual promise of byte-identical replies.
- **It does not add knowledge or correctness.** A factual error at low temperature is just a consistently repeated factual error. Accuracy comes from the prompt, the context you provide, and evaluation — temperature only governs variability.
- **It interacts with prompt design.** A tightly specified prompt (exact format, few-shot examples) constrains output even at higher temperatures; a vague prompt varies wildly even at moderate ones. Tune both together.
- **For extraction and classification, low temperature plus structured output** (Lesson 9) is the reliable combination; either one alone leaves a failure mode open.

## Key takeaways

- Generation = predict a distribution over next tokens, then sample; temperature reshapes that distribution.
- Near 0: predictable, repeatable. Near 1: varied, creative, less controlled.
- Low for factual/extraction/code/moderation, medium for summarization and teaching, high for brainstorming and creative work.
- Add `temperature` to your helper with a sensible default, and verify your model accepts it.
- Temperature governs variability only — it never guarantees sameness, difference, or correctness.

---

**Previous:** [Lesson 5: System prompts](../05-system-prompts/README.md) · **Next:** [Lesson 7: Response streaming](../07-response-streaming/README.md) · [Back to Module 12 index](../../README.md)
