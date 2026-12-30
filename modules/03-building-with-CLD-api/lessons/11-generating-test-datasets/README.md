# Generating test datasets

> **Source:** [Generating test datasets on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/generating-test-datasets) — Building with the CLD API, Section 2: Prompt evaluation.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## What this lesson covers

- Setting up the running example: a prompt that produces AWS Python code, JSON configuration, or regular expressions with no extra commentary
- The shape of an evaluation dataset — a JSON array of task objects
- Using CLD itself, on a fast model, to generate the dataset
- The `generate_dataset()` function: a meta-prompt with an example output format, plus prefill and stop sequence to get parseable JSON
- Saving the dataset to `dataset.json` for the evaluation run

Before you start, grab `notebooks.zip` from the Downloads section at the end of the lesson and unzip it. Put `001_prompt_evals.ipynb` in the same folder as your `.env` file.

The notebook needs an older Anthropic Python SDK. Run `%pip install "anthropic<1" python-dotenv` in a new cell, then restart the kernel.

Building your own prompt evaluation workflow begins with two things: a prompt worth testing, and test data that shows you how it performs. In this lesson you set up an evaluation for a prompt that helps users write AWS-specific code.

## Setting up the goal

Your prompt needs to help users produce three kinds of output for AWS work:

- Python code
- JSON configuration files
- Regular expressions

Here's the catch: when someone asks for help, you want back clean output in one of those formats — no extra explanations, no headers, no footers. The reply should be the artifact itself, ready to copy or consume directly. That requirement is also what makes this a good evaluation subject, because "did it return only the artifact?" is something you can check.

Your starting point, prompt version 1, is deliberately plain:

```python
prompt = f"""
Please provide a solution to the following task:
{task}
"""
```

Notice what it doesn't say: nothing about format, nothing about commentary. Expect it to score poorly on cleanliness. That's fine — its job is to be the baseline you measure later versions against.

## Creating an evaluation dataset

Your evaluation dataset holds the inputs you'll feed into your prompt. For every pairing of prompt and input, you run the prompt and look at what comes back.

Shape your dataset as an array of JSON objects. Each object carries a `"task"` property describing what you want CLD to accomplish:

```json
[
  {"task": "Write a Python function that extracts the account ID from an AWS ARN"},
  {"task": "Create a JSON IAM policy that allows read-only access to one S3 bucket"},
  {"task": "Write a regex that matches an EC2 instance ID"}
]
```

You have two ways to build this list. You can write the cases by hand, which is best when you have real production inputs. Or you can have CLD generate them for you, which is faster and often more varied than what you'd brainstorm alone.

Since you're only generating test data, this is a perfect place to reach for a faster model like Haiku instead of the full CLD model. Dataset creation is bulk work with modest quality demands, so don't pay full price for it.

## Generating test data with code

First, bring in your helper functions for talking to CLD — the same ones from Section 1:

```python
def add_user_message(messages, text):
    messages.append({"role": "user", "content": text})

def add_assistant_message(messages, text):
    messages.append({"role": "assistant", "content": text})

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
    response = client.messages.create(**params)
    return response.content[0].text
```

Now write the function that generates your dataset. The prompt inside it is a meta-prompt: a prompt whose output is test data for another prompt. Notice how much it specifies — the domain (AWS tasks), the output types (Python, JSON, or regex), the exact JSON shape with an example, constraints that keep each case gradeable, and how many objects to produce:

````python
import json

def generate_dataset():
    prompt = """
    Build an evaluation dataset for testing prompts. The prompts under
    test produce Python, JSON, or regular expressions for AWS-related
    work. Return an array of JSON objects, each one a task that takes
    Python, JSON, or a regex to complete.

    Example output:
    ```json
    [
      {"task": "Description of task"},
      ...additional
    ]
    ```

    * Keep each task solvable with one Python function, one JSON
      object, or one regex
    * Keep each task small — not much code should be needed

    Please generate 3 objects.
    """
````

Three cases is small, but it keeps your example quick and cheap while you verify the pipeline. You'll scale up later.

To parse the reply as JSON, reuse the structured-data technique from Section 1: prefill the assistant turn with an opening fence and stop on the closing one.

```python
    messages = []
    add_user_message(messages, prompt)
    add_assistant_message(messages, "```json")
    text = chat(messages, stop_sequences=["```"])
    return json.loads(text)
```

That leaves you with bare JSON that `json.loads` handles directly. Your evaluation infrastructure is itself an application of the same prompting mechanics — a good sign the techniques compose.

## Testing the dataset generation

Run your function and look at what you get:

```python
dataset = generate_dataset()
print(dataset)
```

You should see three different test cases spanning your target outputs — a Python function task, a JSON configuration task, and a regex task, all AWS-flavored.

Before you trust a generated dataset, read it. Check that the tasks are in scope, solvable as specified, and genuinely varied rather than three rewordings of one idea. Treat generation as a draft; a quick human pass is cheap insurance against evaluating on nonsense.

For a production dataset you'd also raise the count — three cases demonstrate the pipeline, but dozens to hundreds make scores meaningful — and consider seeding generation with categories or difficulty levels so coverage is deliberate rather than accidental.

## Saving the dataset

Once you have your dataset, save it to a file so you can load it again during evaluation:

```python
with open("dataset.json", "w") as f:
    json.dump(dataset, f, indent=2)
```

That creates `dataset.json` beside your notebook, holding your list of tasks ready for prompt evaluation.

Saving is not bookkeeping trivia; it's what makes your scores comparable. If you regenerated cases for each prompt version, a score change might just mean easier or harder tests, not a better prompt. A frozen `dataset.json`, versioned alongside your prompt, turns evaluation into a controlled experiment. When you expand the dataset later, do it explicitly and re-baseline instead of letting it drift.

With that foundation in place, you have a systematic way to generate test data and measure how your prompts perform across different kinds of AWS coding tasks.

## Key takeaways

- The running example: AWS Python/JSON/regex generation where output must contain the artifact and nothing else; prompt v1 is the naive baseline.
- A dataset is a JSON array of task objects, one evaluation case each.
- CLD on a fast model can generate the dataset from a meta-prompt that specifies domain, formats, shape, constraints, and count.
- Prefill plus stop sequence makes the generated dataset parseable JSON.
- Review generated cases, then freeze them in `dataset.json` so prompt versions are compared on identical tests.

---

Previous: [A typical eval workflow](../10-a-typical-eval-workflow/README.md) · [Back to module index](../../README.md) · Next: [Running the eval](../12-running-the-eval/README.md)
