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

When you start working with CLD's tool functionality, you meet a new response structure. It looks different from the simple text responses you have seen so far.

Instead of a single text block, CLD can now return a multi-block message holding both text and tool usage information.

## Making Tool-Enabled API Calls

You have a function and a schema. Now you offer the tool to CLD.

The mechanism is one extra parameter on your Messages API call: `tools`. To enable CLD to use tools, you include that parameter and pass it a list of your schemas:

```python
from anthropic import AnthropicVertex

client = AnthropicVertex(project_id="my-gcp-project", region="us-east5")
MODEL = "CLD-sonnet-4-5@20250929"  # illustrative Vertex model ID

messages = []
messages.append({
    "role": "user",
    "content": "What is the exact time, formatted as HH:MM:SS?",
})

response = client.messages.create(
    model=MODEL,
    max_tokens=1000,
    messages=messages,
    tools=[get_current_datetime_schema],
)
```

Everything else about the request is what you already know from earlier in the course. The `tools` parameter takes a list of JSON schemas describing the functions CLD can call.

Treat that list as a menu, not a command. Including a schema makes the tool available; CLD decides whether your request calls for it.

Ask about the time and CLD reaches for the datetime tool. Ask for a poem and it simply writes one, tools notwithstanding. That discretion is why your schema descriptions matter so much: they are what CLD consults when it decides.

## Understanding Multi-Block Messages

Until now, your responses were simple. `response.content` held a text block, and extracting the answer meant reading its text.

Tool use changes the shape. When CLD decides to use a tool, it returns an assistant message with multiple blocks in the content list. Those blocks are sometimes called parts.

A multi-block message typically contains:

- **Text Block** — human-readable text explaining what CLD is doing, such as offering to look up the current time for you. This text is for the user. It is not the final answer.
- **ToolUse Block** — instructions for your code about which tool to call and what parameters to use.

The ToolUse block includes:

- `id` — a unique identifier for tracking this specific tool call, which you must echo back with the result.
- `name` — the function to call, such as `get_current_datetime`.
- `input` — the parameters CLD chose, formatted according to your JSON schema. Here you would expect something like `{"date_format": "%H:%M:%S"}`, because the user asked for HH:MM:SS.
- `type` — the designation `"tool_use"`, identifying the block kind.

Notice how the argument reflects the conversation. The user specified a format, and CLD translated that into the `strftime` code your schema described. That translation, from natural-language intent into typed arguments, is the model's side of the contract working as designed.

Do not assume a fixed layout. CLD may include preamble text or go straight to the tool block, and with multiple tools it may emit several tool-use blocks.

Code that reaches for `response.content[1]` by position is fragile. Iterate the blocks and select by `type` instead. You will apply that habit in the next lesson when you extract the call.

## Handling Message History with Multi-Block Content

Here is the critical part. CLD does not store conversation history, so you manage it manually.

The API is stateless: CLD remembers nothing between requests, so your application resends the history each time. With tool use, what you append to that history matters enormously.

You need to preserve the entire content structure, including all blocks. Instead of extracting just the text, append the complete response content:

```python
messages.append({
    "role": "assistant",
    "content": response.content,
})
```

This preserves both the text block and the tool use block, keeping the full conversation context for your future API calls.

Resist the temptation to keep only the text, as your earlier helper code did. The tool-use block in history is what your upcoming tool result refers to.

Without it, the result you send next points at a call CLD cannot see in the conversation, and your request fails or confuses. Appending `response.content` verbatim keeps the record exact: what CLD said, what it requested, and the id that ties the result to the request.

The same principle governs the user turns you construct with tool results, and any other block types you meet later in the course, such as citations, thinking, or images. History is a transcript, and you do not edit transcripts.

## The Complete Flow

The tool usage process follows this pattern:

1. Send the user message with the tool schema to CLD.
2. Receive a multi-block assistant message (text + tool use).
3. Extract the tool call information and execute the function.
4. Send the tool result back to CLD with the complete message history.
5. Receive the final response from CLD.

Tool-enabled conversations involve more complex message formats, but the principle stays the same: you maintain complete message history.

Steps 1 and 2 are this lesson, along with preserving the reply. The remaining steps, execution, result blocks, and id matching, come next and complete the first working tool call in your project.

## Updating Helper Functions

If you have been using helper functions like `add_user_message` and `add_assistant_message`, you need to update them to handle multi-block content.

Your current versions likely assume content is a plain string, supporting only single text blocks. Tool use breaks that assumption in both directions:

- Assistant messages may carry a list of blocks, the response content, rather than a string.
- User messages may carry tool-result blocks, not just text.

So make your helpers accept either shape: a string for ordinary text, or a list of blocks passed through untouched. A minimal evolution looks like this:

```python
def add_user_message(messages, content):
    messages.append({"role": "user", "content": content})


def add_assistant_message(messages, content):
    # content may be a string or the full block list from response.content
    messages.append({"role": "assistant", "content": content})
```

Your `chat` helper similarly grows a `tools` parameter, which it forwards to `messages.create` when you provide one.

None of this is deep, but plumbing left un-updated produces confusing errors far from their cause. When the message format grows, grow your helpers with it.

## Key takeaways

- Offer tools via the `tools` parameter: a list of schemas CLD may choose from.
- Tool-calling responses are multi-block: text blocks for the user, tool-use blocks (id, name, input, type) for your code.
- Select blocks by `type`, never by position; layout varies.
- Append `response.content` to history verbatim — the tool-use block is what your result will reference.
- Update message helpers to accept block lists as well as strings.

---

**Previous:** [Lesson 24: Tool Schemas](../24-tool-schemas/README.md) · **Next:** [Lesson 26: Sending Tool Results](../26-sending-tool-results/README.md) · [Back to Module 12 index](../../README.md)
