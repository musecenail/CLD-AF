# Lesson 3: Making a Request

> **Source:** [Making a request — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/making-a-request)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Install the Anthropic Python SDK with its Vertex Al extras.
- Create an `AnthropicVertex` client bound to a project and region.
- Call `client.messages.create` with the three required parameters and explain each one.
- Structure user and assistant messages correctly.
- Extract the generated text from the response object, and know what else the object contains.

## Step 1: Install the SDK with Vertex support

The Anthropic Python SDK ships its Google Cloud integration as an optional extra, so the install command names it explicitly. In a Jupyter notebook, the course uses the `%pip` magic; in a terminal, plain `pip` is equivalent:

```bash
pip install "anthropic[vertex]<1"
```

The `[vertex]` extra pulls in the Google authentication libraries the client needs to obtain access tokens from your Application Default Credentials (set up in the previous lesson). Without it, importing the Vertex client fails even though the base SDK installed fine — a confusing error the first time you meet it.

The version pin matters for this course: keep the package below version 1 and keep the course's model for the whole sequence. Newer SDK/model combinations reject some settings that later lessons teach deliberately — `temperature` and prefilled assistant messages are the examples to watch. When you move to your own projects, use current versions and check which parameters your chosen model accepts; while following the course, match its pins so every example behaves as shown.

## Step 2: Create the Vertex client

The client class for Google Cloud is `AnthropicVertex`. It takes the two pieces of routing information Vertex needs — where your project lives and which region should serve the request:

```python
import os
from anthropic import AnthropicVertex

client = AnthropicVertex(
    region="global",
    project_id=os.environ["GOOGLE_CLOUD_PROJECT"],
)

model = "CLD-haiku-4-5@20251001"
```

Points to notice:

- **No credentials in code.** The client discovers Application Default Credentials from the environment, exactly as set up with `gcloud auth application-default login`. Nothing secret appears in the source file.
- **`project_id`** must be your real Google Cloud project ID — the one where you enabled the model in Model Garden. You can read it from the console's project selector. Reading it from an environment variable, as above, keeps environment-specific values out of code you might share.
- **`region`** selects where requests are served. The course uses `"global"`, which lets Google route to available capacity; production systems often pin a specific region for latency or data-residency reasons, in which case the model must be enabled and quota available there.
- **Model ID format.** Vertex model IDs carry a version suffix after `@` (for example `CLD-haiku-4-5@20251001`). This differs from the bare model names used with the Anthropic API, and using the wrong format is a common first-request error. Storing the model in a variable keeps it consistent across a notebook or codebase and makes swapping models a one-line change.

Create the client once and reuse it; it manages authentication tokens and connection pooling for you.

## Step 3: The `create` call and its three required parameters

All conversation with CLD goes through `client.messages.create`. Three parameters are required:

- **`model`** — which CLD model should answer.
- **`max_tokens`** — a ceiling on the length of the reply, in tokens. Treat it as a budget, not a target: CLD writes as much as the answer needs and stops naturally if that is less than the budget; it simply will not exceed it. Set it generously enough that real answers are not cut off mid-sentence, but remember it also bounds your worst-case cost and latency per call.
- **`messages`** — the conversation so far, as a list of message dictionaries.

Everything else you will meet in this section — system prompts, temperature, stop sequences, streaming — is an optional parameter layered on top of these three.

## Messages: roles and content

A conversation is a list of turns. Each turn is a dictionary with a `role` and `content`:

- **`user`** messages are input from the human side — questions, instructions, documents to work on.
- **`assistant`** messages are CLD's previous replies, included so the model can see what it already said.

For a first request there is a single user turn:

```python
message = client.messages.create(
    model=model,
    max_tokens=1000,
    messages=[
        {
            "role": "user",
            "content": "What is quantum computing? Answer in one sentence.",
        }
    ],
)
```

The API is stateless: Vertex does not remember earlier calls. Whatever context CLD needs must be in the `messages` list you send, which is the subject of the next lesson. Note also the instruction embedded in the prompt — "Answer in one sentence" — a first taste of steering output length and shape through the prompt itself, before the dedicated control parameters arrive later in the section.

## Reading the response

The call returns a message object, not a plain string. It contains the generated content as a list of **content blocks**, plus metadata: the model that answered, the stop reason, and token usage. For a simple text reply, the first block holds the text:

```python
print(message.content[0].text)
```

That `content[0].text` pattern is the one you will use constantly in the early lessons. Two habits to build now, even before they become necessary:

1. **Check `message.stop_reason`.** If it reports that generation hit `max_tokens`, the text may be truncated and you should raise the budget or shorten the requested output. A natural finish reports differently, and the distinction is invisible if you only look at the text.
2. **Glance at `message.usage`.** Input and output token counts are how you understand cost and how close you are to context limits. Printing them during development builds intuition fast.

Content is a list of blocks rather than a single string because replies can contain more than text — tool calls being the big example later in the course. Code that assumes `content[0]` is always text will need revisiting then; for now, it is the right simple pattern.

## If the first call fails

The failure modes map cleanly onto the setup steps: an import error for the Vertex client means the `[vertex]` extra is missing; a credentials error means ADC was not created; a permission or not-found error usually means the model is not enabled in the named project, the project ID is wrong, or the model ID format is off; a region error means the model is not served where you asked. Fix the layer the error points at rather than changing code at random.

## Key takeaways

- Install with the extra: `pip install "anthropic[vertex]<1"` for this course, and keep the course model so later lessons' settings work.
- `AnthropicVertex(region=..., project_id=...)` authenticates via ADC — no keys in code.
- `messages.create` requires `model`, `max_tokens` (a ceiling, not a goal), and `messages`.
- Messages are role/content dictionaries; `user` is human input, `assistant` is CLD's prior output.
- Extract text with `message.content[0].text`, and check `stop_reason` and `usage` as a habit.

---

**Previous:** [Lesson 2: Vertex Al setup](../02-vertex-al-setup/README.md) · **Next:** [Lesson 4: Multi-turn conversations](../04-multi-turn-conversations/README.md) · [Back to Module 12 index](../../README.md)
