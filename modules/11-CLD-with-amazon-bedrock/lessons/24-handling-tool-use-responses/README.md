# Lesson 24: Handling tool use responses

**Source:** [Handling tool use responses — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/handling-tool-use-responses)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Control tool invocation with the `toolChoice` setting: auto, any, or a named tool.
- Parse a multi-part assistant message containing text and tool requests.
- Extract `toolUseId`, `name`, and `input` from a tool request part.
- Upgrade the message and chat helpers to carry multi-part content and tools.

When CLD decides to use a tool, it hands you back a response structure unlike the plain text replies you have handled so far. In this lesson you learn to read that structure and to manage the conversation around it, which is what makes tool-enabled applications robust.

## Tool Choice Configuration

Before you look at responses, decide how much control you want over whether CLD uses tools at all. Bedrock's `toolChoice` parameter gives you three options:

| Mode | Behavior | Typical use |
|------|----------|-------------|
| `auto` | CLD decides whether to call a tool | Normal conversation (the default) |
| `any` | CLD must call some tool, its choice which | Forcing action while keeping flexibility |
| Named tool | CLD must call that specific tool | Testing, and structured extraction (Lesson 30) |

Forcing a named tool is especially useful while you develop: it removes "will CLD even call it?" from your debugging, so you can verify your handling code against a guaranteed tool request. In production, `auto` is the norm for chat, while the forced modes belong to extraction pipelines where a tool call *is* the output you want.

## Multi-Part Message Structure

Until now, assistant replies were a single text part. When CLD wants to use a tool, expect a list of content parts instead, typically:

- a **text part** (not always present) — a human-readable preamble like "Let me check the current time for you," and
- one or more **toolUse parts** — structured requests your server must execute.

Code that assumes `content[0]["text"]` breaks here, in two ways: the first part might be a tool request with no text, and text might be split across parts. Build the robust habit now and use it throughout this section: treat content as a list and filter by part type. Collect all `text` parts for display, collect all `toolUse` parts for execution, and ignore nothing silently.

## Understanding the ToolUse Part

Each tool request part carries three key pieces of information:

```json
{
  "toolUse": {
    "toolUseId": "tooluse_abc123",
    "name": "get_current_datetime",
    "input": {"date_format": "%H:%M:%S"}
  }
}
```

- **`toolUseId`** — a unique identifier for this specific request. You must echo it back with the result so CLD can match results to requests, which becomes essential when several tools run in parallel.
- **`name`** — the tool name exactly as declared in your schema. This is your routing key.
- **`input`** — a dictionary of arguments CLD chose, shaped by your input schema. It maps directly onto your function's parameters.

Notice what CLD did with the datetime tool: asked "What time is it?", it requested a time-only format. That is your schema description and parameter working as intended — CLD tailored the argument to the question.

## Conversation Flow with Tools

Tool use is a conversation, and Bedrock is stateless, so your message history has to contain the whole exchange. When you receive a tool use request, you need to:

1. Extract the tool information from the toolUse part.
2. Run your actual tool function.
3. Send back a tool result message along with the complete conversation history.
4. Include the original user message and the assistant's tool use message in your next request.

Do not drop the assistant's tool request from history — a tempting shortcut if you only saved the text. That leaves CLD looking at a tool result answering a request it cannot see. Preserve parts exactly as you received them; do not reconstruct or summarize them.

## Updating Helper Functions

Two helper upgrades make this manageable. First, make your message-appending functions flexible enough to accept either a plain string, which you wrap into a text part, or a ready-made parts list, which you store as-is:

```python
def add_user_message(messages, content):
    if isinstance(content, str):
        content = [{"text": content}]
    messages.append({"role": "user", "content": content})

def add_assistant_message(messages, content):
    if isinstance(content, str):
        content = [{"text": content}]
    messages.append({"role": "assistant", "content": content})
```

Second, teach your `chat` function to send tools to CLD, and have it return both the text and the full parts list:

```python
import boto3

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")
MODEL_ID = "anthropic.CLD-sonnet-4-5-20250929-v1:0"  # pin your version

def chat(messages, system=None, temperature=1.0, stop_sequences=None, tools=None):
    params = {
        "modelId": MODEL_ID,
        "messages": messages,
        "inferenceConfig": {"temperature": temperature, "maxTokens": 2048},
    }
    if system:
        params["system"] = [{"text": system}]
    if stop_sequences:
        params["inferenceConfig"]["stopSequences"] = stop_sequences
    if tools:
        params["toolConfig"] = {"tools": tools}

    reply = bedrock.converse(**params)
    parts = reply["output"]["message"]["content"]
    text = "\n".join(p["text"] for p in parts if "text" in p)
    return text, parts
```

Returning both is deliberate. The text is for humans and logs; the parts are the machine-readable truth your tool machinery consumes and your history must store. Collapse the response to text alone and you throw away the tool requests.

Now ask a question that needs your tool:

```python
messages = []
add_user_message(messages, "What time is it?")
text, parts = chat(messages, tools=[get_current_datetime_schema])
print(text)   # preamble, if CLD sent one
print(parts)  # includes the toolUse part to execute
```

## Checking the Stop Reason

CLD's response envelope also carries a top-level `stopReason` field. When it equals `"tool_use"`, CLD stopped because it wants a tool executed rather than providing a text response — that is your signal to extract the tool information and run the requested function. Other values (`end_turn`, `max_tokens`, `stop_sequence`) call for different handling, which you will meet in Lesson 27.

Your `chat` helper does not surface this field yet, so for now you detect tool use by scanning the returned parts list for an entry with a `toolUse` key. That works, but it conflates "CLD requested a tool" with "a tool part exists," and it discards information the API already computed. You will extend `chat` to return `stopReason` directly in a later lesson; when you write your own version, return it from the start.

With these patterns in place, you are ready to handle CLD's tool use requests and maintain proper conversation flow through multi-turn tool interactions.

## Key takeaways

- `toolChoice` offers auto, any, or a forced named tool; forcing is great for testing and extraction.
- Tool-using replies are multi-part: optional text plus one or more `toolUse` parts.
- Each request carries `toolUseId`, `name`, and `input` — preserve all three.
- History must contain the assistant's tool request parts verbatim.
- Helpers should accept strings or parts, send `toolConfig`, and return text plus parts (and ideally `stopReason`).

---

[← Previous: JSON schema for tools](../23-json-schema-for-tools/README.md) · [Module index](../../README.md) · [Next: Running tool functions →](../25-running-tool-functions/README.md)
