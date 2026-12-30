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

Now it's time to get hands-on. In this lesson you will use the Anthropic Python SDK to make your first request to CLD through Vertex Al.

There are three steps: install the SDK, create a client, and make the call.

## Installing the Anthropic Python SDK

First, install the Anthropic SDK with Vertex Al support. In a Jupyter notebook, run the `%pip` magic command:

```bash
%pip install "anthropic[vertex]<1"
```

In a terminal, plain `pip` is equivalent. Either way, the `[vertex]` part matters: it pulls in the Google authentication libraries the client needs to obtain access tokens from your Application Default Credentials, which you set up in the previous lesson.

Skip the extra and you get a confusing failure — the base SDK installs fine, but importing the Vertex client does not.

Keep this package version, and the model below, for the whole course. Newer SDK and model combinations reject some settings that later lessons teach deliberately — `temperature` and prefilled assistant messages are the examples to watch.

When you move on to your own projects, use current versions and check which parameters your chosen model accepts. While you follow the course, match its pins so every example behaves as shown.

## Creating an API Client

Next, import the client class built for Vertex Al and create an instance:

```python
import os
from anthropic import AnthropicVertex

client = AnthropicVertex(
    region="global",
    project_id=os.environ["GOOGLE_CLOUD_PROJECT"],
)

model = "CLD-haiku-4-5@20251001"
```

A few things to notice in this short block:

- **No credentials in code.** The client discovers Application Default Credentials from the environment, exactly as set up with `gcloud auth application-default login`. Nothing secret appears in the source file.
- **`project_id`** must be your real Google Cloud project ID — the one where you enabled the model in Model Garden. You can find it in the console's project selector. Reading it from an environment variable, as above, keeps environment-specific values out of code you might share; in a notebook you can also paste the ID in directly.
- **`region`** selects where requests are served. The course uses `"global"`, which lets Google route to available capacity. Production systems often pin a specific region for latency or data-residency reasons, in which case the model must be enabled, and quota available, there.
- **Model ID format.** Vertex model IDs carry a version suffix after `@`, as in `CLD-haiku-4-5@20251001`. That differs from the bare model names used with the Anthropic API, and using the wrong format is a common first-request error.

Storing the model in a variable saves you from retyping it throughout your notebooks, keeps it consistent across a codebase, and makes swapping models a one-line change.

Create the client once and reuse it. It manages authentication tokens and connection pooling for you.

## Understanding the Create Function

Every conversation with CLD goes through `client.messages.create`. The call requires three parameters:

- **`model`** — which CLD model should answer.
- **`max_tokens`** — a ceiling on the length of the reply, in tokens.
- **`messages`** — the conversation so far, as a list of message dictionaries.

Think of `max_tokens` as a budget rather than a goal. Set it to 1000 and CLD writes as much as the answer needs, stopping naturally if that is less; it simply will not exceed the budget.

So set it generously enough that real answers are not cut off mid-sentence. At the same time, remember that it bounds your worst-case cost and latency per call.

Everything else you will meet in this section — system prompts, temperature, stop sequences, streaming — is an optional parameter layered on top of these three.

## Understanding Messages

Messages are the back-and-forth of a conversation, just as in a chat application. There are two kinds:

- **User messages** — content from the human side: questions, instructions, documents to work on.
- **Assistant messages** — content CLD generated and sent back to you, included so the model can see what it already said.

Each message is a dictionary with a `role` (`"user"` or `"assistant"`) and `content` (the actual text).

## Making Your First Request

For a first request there is a single user turn. Here is how you structure it:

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

Notice the instruction tucked into the prompt: "Answer in one sentence." That is a first taste of steering output length and shape through the prompt itself, before the dedicated control parameters arrive later in the section.

Also remember that the API is stateless. Vertex does not remember earlier calls, so whatever context CLD needs must be in the `messages` list you send. That becomes the subject of the next lesson.

If this first call fails, the error usually maps cleanly onto a setup step. An import error for the Vertex client means the `[vertex]` extra is missing. A credentials error means ADC was not created. A permission or not-found error usually means the model is not enabled in the named project, the project ID is wrong, or the model ID format is off. A region error means the model is not served where you asked.

Fix the layer the error points at rather than changing code at random.

## Extracting the Response

The call returns a message object, not a plain string. It holds the generated content as a list of **content blocks**, plus metadata: the model that answered, the stop reason, and token usage.

To get just the text CLD generated, reach into the first block:

```python
print(message.content[0].text)
```

That gives you clean, readable output instead of the full response object with all its technical details. You will use this `content[0].text` pattern constantly in the early lessons.

Build two habits now, even before they become necessary:

1. **Check `message.stop_reason`.** If it reports that generation hit `max_tokens`, the text may be truncated, and you should raise the budget or shorten the requested output. A natural finish reports differently — and the distinction is invisible if you only look at the text.
2. **Glance at `message.usage`.** Input and output token counts tell you what a call costs and how close you are to context limits. Printing them during development builds intuition fast.

Content is a list of blocks rather than a single string because replies can contain more than text — tool calls being the big example later in the course. Code that assumes `content[0]` is always text will need revisiting then. For now, it is the right simple pattern.

## Key takeaways

- Install with the extra: `pip install "anthropic[vertex]<1"` for this course, and keep the course model so later lessons' settings work.
- `AnthropicVertex(region=..., project_id=...)` authenticates via ADC — no keys in code.
- `messages.create` requires `model`, `max_tokens` (a ceiling, not a goal), and `messages`.
- Messages are role/content dictionaries; `user` is human input, `assistant` is CLD's prior output.
- Extract text with `message.content[0].text`, and check `stop_reason` and `usage` as a habit.

---

**Previous:** [Lesson 2: Vertex Al setup](../02-vertex-al-setup/README.md) · **Next:** [Lesson 4: Multi-turn conversations](../04-multi-turn-conversations/README.md) · [Back to Module 12 index](../../README.md)
