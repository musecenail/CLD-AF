# Lesson 6: Temperature

**Source:** [Temperature — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/temperature)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Describe tokenization, next-token prediction, and sampling.
- Explain how temperature reshapes the sampling distribution.
- Choose temperature ranges for factual, balanced, and creative tasks.
- Set temperature through the Converse API's `inferenceConfig`.

## How text generation actually works

To use temperature well, first picture what the model does when it answers. Generation proceeds in three repeating phases:

1. **Tokenization** — your input is split into tokens, sub-word chunks that are the model's unit of reading and writing.
2. **Prediction** — given everything so far, the model computes a probability for each candidate next token. After "What do you think", plausible continuations might be "about" (30%), "would" (20%), "of" / "is" / "when" (10% each), "makes" / "we" (5% each), and a long tail of unlikely options.
3. **Sampling** — one token is selected from that distribution, appended to the text, and the cycle repeats until the response is complete.

The crucial insight is that the model never outputs "the answer" in one step; it makes thousands of small probabilistic choices. Temperature is the knob that controls how those choices are made.

## What temperature does to the distribution

Temperature is a decimal between 0 and 1 in this API, acting as a creativity dial on the sampling step:

- **Near 0**, the distribution sharpens until the single most probable token wins almost every time. At exactly 0, generation is effectively deterministic: same input, same output.
- **Near 1**, the distribution flattens, so lower-probability tokens get a real chance of being picked. Output becomes more varied and surprising — and less predictable.

Using the example distribution: at low temperature "about" takes essentially 100% and the rest vanish; at high temperature the same candidates spread out to something like 23 / 18 / 15 / 12 / 12 / 11 / 9 percent. Nothing about the model's knowledge changed — only how adventurously it samples from what it knows.

## Ranges and what they suit

| Range | Character | Typical tasks |
| --- | --- | --- |
| 0.0–0.3 | Consistent, factual | Factual answers, coding assistance, data extraction, content moderation |
| 0.4–0.7 | Balanced | Summarization, educational content, problem-solving, constrained creative writing |
| 0.8–1.0 | Varied, inventive | Brainstorming, creative writing, marketing copy, jokes |

The pattern: the more a task has a *correct* answer, the lower the temperature; the more it has *many good* answers and novelty is the point, the higher. Extraction and moderation sit at the bottom because consistency is a feature — you want the same input classified the same way tomorrow. Brainstorming sits at the top because ten identical ideas are worthless.

## Setting it in code

Temperature lives in `inferenceConfig` on the `converse` call. Extending the running `chat` helper:

```python
def chat(messages, system=None, temperature=1.0):
    params = {
        "modelId": MODEL_ID,
        "messages": messages,
        "inferenceConfig": {"temperature": temperature},
    }
    if system:
        params["system"] = [{"text": system}]
    response = bedrock.converse(**params)
    return response["output"]["message"]["content"][0]["text"]
```

Note the default: **1.0, maximum creativity**. If you never touch this parameter, every call samples at the most varied setting. For precision work that default is actively wrong, and many "the model is inconsistent" complaints trace back to it. Decide temperature per use case, explicitly, rather than inheriting the default by accident.

## Seeing the difference

Ask for a one-sentence movie idea at temperature 1.0 and you might get something like a reclusive origami master whose paper creations come alive at night. Run it again and you get something entirely different — that variance is the point. At temperature 0.0 the same prompt returns a predictable, repeatable idea (a time-traveling archaeologist racing a tech billionaire is the flavor of answer that recurs), and repeated runs produce near-identical text with repeated themes. Neither setting is "better"; they are different tools. The creative setting explores, the deterministic setting reproduces.

One caution about determinism: temperature 0 makes output *effectively* repeatable, which is what you want for tests, extraction, and grading — but treat it as "highly consistent" rather than a contractual guarantee of bit-identical output forever, since model versions and serving details evolve.

A practical workflow: pick a starting temperature from the table, run your evaluation set (Section 2) at that setting, and only move the dial if the scores say so. Temperature interacts with prompt design — a tightly specified prompt with examples often stays consistent even at moderate temperature, while a vague prompt wanders at any setting. Treat temperature as one variable in the system you measure, not a substitute for specifying the task well.

## Common mistakes

- **Leaving the 1.0 default on factual pipelines**, then fighting inconsistency that a 0.0–0.2 setting would have prevented.
- **Cranking temperature for "smarter" answers.** Temperature changes sampling, not knowledge or reasoning quality; high values on hard problems mostly add noise.
- **Using temperature to fix a bad prompt.** If outputs are off-target at every setting, the prompt or system prompt is the problem.
- **Forgetting newer models may reject the parameter.** As noted in Lesson 3, some newer CLD models do not accept `temperature`; the course pins Haiku 4.5 partly for this reason. Check model support before wiring the knob into production code.

## Key takeaways

- Generation is tokenize → predict probabilities → sample, repeated; temperature shapes the sampling distribution.
- Low temperature (0–0.3) for factual/extraction/coding consistency; mid (0.4–0.7) for balanced work; high (0.8–1.0) for creative variety.
- Default is 1.0 — set it deliberately per task via `inferenceConfig`.
- Temperature trades consistency for novelty; it does not add intelligence.

---

[Module index](../../README.md) · Previous: [Lesson 5: System prompts](../05-system-prompts/README.md) · Next: [Lesson 7: Streaming](../07-streaming/README.md)
