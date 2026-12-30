# Lesson 6: Temperature

**Source:** [Temperature — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/temperature)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Describe tokenization, next-token prediction, and sampling.
- Explain how temperature reshapes the sampling distribution.
- Choose temperature ranges for factual, balanced, and creative tasks.
- Set temperature through the Converse API's `inferenceConfig`.

Temperature controls how much variety you get from CLD. In this lesson, you'll see how CLD builds a response one token at a time, then learn which temperature values fit which tasks. You'll also set the value yourself in code.

## How CLD Generates Text

Here's the process to picture first. CLD doesn't produce a whole answer at once. It repeats three steps:

1. **Tokenization** — your input gets split into tokens. These are sub-word chunks, and they're the units CLD reads and writes.
2. **Prediction** — CLD looks at everything so far and assigns a probability to each possible next token. After "What do you think", for example, "about" might get 30%, "would" 20%, "of", "is", and "when" 10% each, and "makes" and "we" 5% each. Many less likely options sit behind those.
3. **Sampling** — one token gets picked from that distribution and added to the text. Then the cycle starts again.

You repeat this until the response is finished. So a long answer is really thousands of small choices, and temperature controls how each choice gets made.

## What Temperature Does

Temperature is a decimal from 0 to 1 in this API. Think of it as a dial for how adventurous the sampling step is.

Near 0, the distribution sharpens. The most probable token wins almost every time. At exactly 0, you effectively get deterministic output: the same input gives you the same result.

Near 1, the distribution flattens. Lower-probability tokens now have a real chance of being selected. Your output gets more varied and surprising, and also less predictable.

Here's what that looks like with the example above. At a low temperature, "about" takes essentially 100%, and the other candidates disappear. At a high temperature, those same candidates might spread out to roughly 23, 18, 15, 12, 12, 11, and 9 percent. CLD's knowledge hasn't changed. Only the sampling has.

## Temperature Ranges and Use Cases

Here's a simple way to choose. If your task has one correct answer, go low. If it has many good answers and you want novelty, go high.

| Range | Character | Typical tasks |
| --- | --- | --- |
| 0.0–0.3 | Consistent, factual | Factual answers, coding assistance, data extraction, content moderation |
| 0.4–0.7 | Balanced | Summarization, educational content, problem-solving, constrained creative writing |
| 0.8–1.0 | Varied, inventive | Brainstorming, creative writing, marketing copy, jokes |

### Low (0.0–0.3)

Use this range when consistency matters most. Extraction and moderation belong here because you want the same input handled the same way tomorrow.

### Medium (0.4–0.7)

Use this range when you want some flexibility but still need control. Summaries, teaching material, and problem-solving usually fit here.

### High (0.8–1.0)

Use this range when variety is the point. Brainstorming belongs here because ten identical ideas don't help you.

## Setting Temperature in Code

You set temperature in `inferenceConfig` on the `converse` call. Here's the running `chat` helper with that added:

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

Watch the default. It's **1.0, the most varied setting**. If you never set this parameter, every call uses it. For precision work, that default works against you, and it explains a lot of "the model is inconsistent" complaints. Pick a value for each use case instead of inheriting one by accident.

## Temperature in Practice

Here's the difference in action. Ask for a one-sentence movie idea at temperature 1.0, and you might get a reclusive origami master whose paper creations come alive at night. Run it again, and you'll get something completely different. That variance is the point.

At temperature 0.0, the same prompt gives you a predictable, repeatable idea. A time-traveling archaeologist racing a tech billionaire is the kind of answer that keeps coming back, and repeated runs stay near-identical, with the same themes. Neither setting is better. One explores, and the other reproduces.

One caution on determinism: temperature 0 makes output effectively repeatable, which helps with tests, extraction, and grading. Treat it as highly consistent rather than a promise of bit-identical output forever. Model versions and serving details change.

Here's a practical workflow. Start with a value from the table, run your evaluation set (Section 2) at that setting, and move the dial only if the scores tell you to. Temperature also interacts with your prompt. A tightly specified prompt with examples can stay consistent at a moderate temperature, while a vague prompt wanders at any setting. Treat temperature as one variable you measure, not as a fix for an underspecified task.

A few mistakes to avoid:

- **Leaving the 1.0 default on factual pipelines.** You then fight inconsistency that a 0.0–0.2 setting would have prevented.
- **Raising temperature for "smarter" answers.** Temperature changes sampling, not knowledge or reasoning quality. On hard problems, high values mostly add noise.
- **Using temperature to fix a bad prompt.** If outputs miss the target at every setting, look at your prompt or system prompt.
- **Forgetting that newer models may reject the parameter.** As noted in Lesson 3, some newer CLD models don't accept `temperature`, and this course pins Haiku 4.5 partly for that reason. Check support before you wire the knob into production code.

## Key Takeaways

- Generation repeats tokenize, predict probabilities, then sample. Temperature shapes that sampling distribution.
- Use low temperature (0–0.3) for factual, extraction, and coding consistency; medium (0.4–0.7) for balanced work; and high (0.8–1.0) for creative variety.
- The default is 1.0, so set temperature deliberately for each task through `inferenceConfig`.
- Temperature trades consistency for novelty. It doesn't add intelligence.

---

[Module index](../../README.md) · Previous: [Lesson 5: System prompts](../05-system-prompts/README.md) · Next: [Lesson 7: Streaming](../07-streaming/README.md)
