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

Temperature is your dial for trading predictability against variety: steady where steadiness matters, surprising where surprise is the point.

## How CLD Generates Text

You already know CLD writes one token at a time. Temperature only makes sense once you see the three stages behind each token:

- **Tokenization** — your input is split into tokens.
- **Prediction** — CLD assigns a probability to each candidate for the next token.
- **Sampling** — one candidate is picked, added to the sequence, and the cycle starts again.

Suppose your prompt ends with "What do you think?" The next-token odds might look like this: "about" at 30%, "would" at 20%, "of", "is", and "when" at 10% each, with smaller chances trailing off behind them.

CLD samples from that distribution, appends the winner, and predicts again. Repeat that loop a few hundred times and you have a reply.

Temperature intervenes at the sampling stage. It does not change what CLD knows, and it does not change which continuations are on the table. It changes how sharply the draw favors the front-runner.

## What Temperature Does

For CLD, temperature is a decimal from 0 to 1. Think of it as reshaping the probability bars before each draw.

Push it toward 0 and the bars steepen. The leading token takes nearly all the probability, so CLD picks it almost every time. Run the same prompt twice and you should expect the same, or very nearly the same, wording back.

Push it toward 1 and the bars flatten. Candidates further down the list get picked far more often, so phrasing — and sometimes the underlying idea — shifts from run to run. The output feels more inventive, and also harder to control.

Neither end is simply better. The mistake is a mismatch: run a data-extraction job at 1.0 and sooner or later a field comes back rephrased in a way your parser cannot read; run a brainstorming feature at 0 and every user gets the same first idea.

## Temperature Ranges and Use Cases

Use these bands as your starting point, then tune from there.

### Low Temperature (0.0 - 0.3)

Reach for this range when consistency comes first:

- Factual responses
- Coding assistance
- Data extraction
- Content moderation

If another system will consume the output, or a person expects the same question to get the same answer, stay down here. Classification work belongs in this band too.

### Medium Temperature (0.4 - 0.7)

Choose the middle when you want natural variation without losing the thread:

- Summarization
- Educational content
- Problem-solving
- Creative writing with constraints

Some movement keeps prose from sounding canned, while the task itself still anchors what CLD says. Explanations and tightly briefed creative work usually sit comfortably here.

### High Temperature (0.8 - 1.0)

Go high when variety is the deliverable:

- Brainstorming
- Creative writing
- Marketing content
- Joke generation

Here, ten different answers are exactly what you asked for, and an occasional odd one is a fair price.

Treat the bands as heuristics, not constants. The right value depends on your prompt, your model, and what a bad output costs your users — which is why the evaluation section later in this course matters: it lets you measure the effect instead of guessing.

## Implementing Temperature in Code

Adding the parameter to your chat helper takes two small changes: a new argument, and one more entry in the params dictionary you pass to the Vertex Al client.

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

Defaulting to 1.0 keeps your helper aligned with the API's own behavior when you omit the parameter, so existing calls keep working unchanged.

One caution from earlier in the course: it pins an older SDK and model partly because some newer combinations reject `temperature` outright. Before you design around this parameter with a current model, confirm that model accepts it — sampling controls are one of the places where model generations genuinely differ.

## Testing Temperature Effects

A one-sentence movie idea shows the contrast quickly. Run the same prompt a couple of times at each extreme:

```python
history = []
add_user_turn(history, "Give me a one-sentence movie idea.")

for temp in (0.0, 0.0, 1.0, 1.0):
    print(temp, "->", send(history, temperature=temp))
```

At 0.0, expect the same concept to recur — something in the family of a time-traveling archaeologist guarding ancient artifacts — because CLD keeps following the highest-probability path. At 1.0, expect the premises, genres, and phrasings to pull apart across runs.

## Key Takeaways

Keep one caveat in front of you: temperature moves probabilities, it makes no promises. Even at 1.0, CLD can hand you similar replies twice in a row, especially when one continuation dominates. And near 0 you get *nearly* deterministic behavior, not a contractual guarantee of byte-identical text.

It also adds neither knowledge nor correctness. A wrong fact at low temperature is just a wrong fact delivered consistently. Accuracy comes from your prompt, the context you supply, and evaluation; temperature only governs variability.

Watch how it interacts with your prompt, too. A tightly specified prompt — exact format, good examples — stays constrained even at higher settings, while a vague one wanders at moderate settings. Tune the two together.

For extraction and classification, pair a low temperature with the structured-output technique from Lesson 9. Either one alone leaves a failure mode open; together they are reliable.

- Generation means predicting a distribution over next tokens, then sampling; temperature reshapes that distribution.
- Near 0: predictable and repeatable. Near 1: varied, creative, less controlled.
- Go low for factual work, extraction, code, and moderation; medium for summaries and teaching; high for brainstorming and creative work.
- Add `temperature` to your helper with a sensible default, and check your model accepts it.
- Temperature governs variability only — never sameness, difference, or correctness.

---

**Previous:** [Lesson 5: System prompts](../05-system-prompts/README.md) · **Next:** [Lesson 7: Response streaming](../07-response-streaming/README.md) · [Back to Module 12 index](../../README.md)
