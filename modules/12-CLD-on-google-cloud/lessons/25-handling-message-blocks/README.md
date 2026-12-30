# Lesson 25: Handling Message Blocks

> **Source:** [Handling message blocks — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/handling-message-blocks)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Send a tool-enabled request by passing schemas in the `tools` parameter.
- Describe the multi-block structure of a tool-use response: text blocks and tool-use blocks.
- Read the fields of a tool-use block: id, name, input, type.
- Preserve complete response content in conversation history, and update helper functions to match.

## Offering the tool

Function written, schema written — now offer the tool to CLD. The mechanism is one additional parameter on the Messages API call: `tools`, a list of tool schemas. Everything else about the request is what you already know from earlier in the course.

```python
from anthropic import AnthropicVertex

client = AnthropicVertex(project_id="my-gcp-project", region="us-east5")
MODEL = "CLD-sonnet-4-5@20250929"  # illustrative Vertex model ID

messages = [
    {"role": "user", "content": "What is the exact time, formatted as HH:MM:SS?"}
]

response = client.messages.create(
    model=MODEL,
    max_tokens=1000,
    messages=messages,
    tools=[get_current_datetime_schema],
)
```

The `tools` list is a menu, not a command. Including a schema makes the tool *available*; CLD decides whether the request calls for it. Ask about the time and it will reach for the datetime tool. Ask for a poem and it will simply write one, tools notwithstanding. That discretion is why schema descriptions matter so much — they are what CLD consults when deciding.

## Responses become multi-block

Until now, responses were simple: `response.content` held a text block, and extracting the answer meant reading its text. Tool use changes the shape. When CLD decides to call a tool, the assistant message contains multiple blocks — sometimes called parts — in its content list. A typical tool-calling response contains:

- **A text block**: human-readable prose, often a brief preamble explaining what CLD is about to do — something like an offer to look up the current time. This text is for the user; it is not the final answer.
- **A tool-use block**: the structured request for your code. It carries:
  - `type`: the string `"tool_use"`, identifying the block kind.
  - `id`: a unique identifier for this specific call, which you must echo back with the result.
  - `name`: which tool to run, e.g. `get_current_datetime`.
  - `input`: the arguments CLD chose, as a dictionary matching your schema — here, something like `{"date_format": "%H:%M:%S"}`, because the user asked for HH:MM:SS.

Note how the argument reflects the conversation: the user specified a format, and CLD translated that into the `strftime` code your schema described. That translation — natural language intent into typed arguments — is the model's side of the contract working as designed.

Do not assume a fixed layout. CLD may include preamble text or go straight to the tool block; with multiple tools it may emit several tool-use blocks. Code that reaches for `response.content[1]` by position is fragile. Iterate the blocks and select by `type` — a habit the next lesson applies when extracting the call.

## History must preserve every block

The API is stateless: CLD remembers nothing between requests, so your application resends the conversation history each time. With tool use, what you append to history matters enormously. The assistant's turn must go back *complete* — text block and tool-use block together:

```python
messages.append({"role": "assistant", "content": response.content})
```

The temptation is to extract just the text, as earlier helper code did. Resist it. The tool-use block in history is what the upcoming tool result refers to; without it, the result you send next points at a call CLD cannot see in the conversation, and the request fails or confuses. Preserving `response.content` verbatim keeps the record exact: what CLD said, what it requested, and the id that ties the result to the request.

The same principle governs user turns you construct with tool results, and any other block types you meet later in the course — citations, thinking, images. History is a transcript, and transcripts are not edited.

## Updating the helper functions

Earlier lessons built small helpers — `add_user_message`, `add_assistant_message`, and a `chat` wrapper — that assumed content was a plain string. Tool use breaks that assumption in both directions:

- Assistant messages may carry a list of blocks (the response content), not a string.
- User messages may carry tool-result blocks, not just text.

The helpers need to accept either shape: a string for ordinary text, or a list of blocks passed through untouched. A minimal evolution:

```python
def add_user_message(messages, content):
    messages.append({"role": "user", "content": content})


def add_assistant_message(messages, content):
    # content may be a string or the full block list from response.content
    messages.append({"role": "assistant", "content": content})
```

The `chat` helper similarly grows a `tools` parameter that it forwards to `messages.create` when provided. None of this is deep, but it is the kind of plumbing that, left un-updated, produces confusing errors far from their cause. When the message format grows, grow the helpers with it.

## The flow, assembled

With the pieces in place, one tool cycle looks like this:

1. Send the user message plus tool schemas.
2. Receive a multi-block assistant message: preamble text and a tool-use block.
3. Append the complete content to history.
4. Extract the tool call and execute the function. *(Next lesson.)*
5. Append the tool result and send the follow-up request.
6. Receive the final answer, now grounded in the tool's output.

Steps 1–3 are this lesson. The remaining steps — execution, result blocks, id matching — are next, and they complete the first working tool call in the project.

## Key takeaways

- Offer tools via the `tools` parameter: a list of schemas CLD may choose from.
- Tool-calling responses are multi-block: text blocks for the user, tool-use blocks (id, name, input, type) for your code.
- Select blocks by `type`, never by position; layout varies.
- Append `response.content` to history verbatim — the tool-use block is what your result will reference.
- Update message helpers to accept block lists as well as strings.

---

**Previous:** [Lesson 24: Tool Schemas](../24-tool-schemas/README.md) · **Next:** [Lesson 26: Sending Tool Results](../26-sending-tool-results/README.md) · [Back to Module 12 index](../../README.md)
