# Lesson 24: Handling tool use responses

**Source:** [Handling tool use responses — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/handling-tool-use-responses)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Control tool invocation with the `toolChoice` setting: auto, any, or a named tool.
- Parse a multi-part assistant message containing text and tool requests.
- Extract `toolUseId`, `name`, and `input` from a tool request part.
- Upgrade the message and chat helpers to carry multi-part content and tools.

## Controlling whether CLD calls a tool

By default CLD decides for itself whether a tool is needed. Sometimes you want to override that judgment, and Bedrock's `toolChoice` setting gives you three modes:

| Mode | Behavior | Typical use |
|------|----------|-------------|
| `auto` | CLD decides whether to call a tool | Normal conversation (the default) |
| `any` | CLD must call some tool, its choice which | Forcing action while keeping flexibility |
| Named tool | CLD must call that specific tool | Testing, and structured extraction (Lesson 30) |

Forcing a named tool is especially useful while developing: it removes "will CLD even call it?" from your debugging, so you can verify your handling code against a guaranteed tool request. In production, `auto` is the norm for chat, while forced modes belong to extraction pipelines where a tool call *is* the desired output.

## Assistant messages become multi-part

Until now, assistant replies were a single text part. A tool-using reply is a list of content parts, typically:

- a **text part** (optional) — a human-readable preamble like "Let me check the current time for you," and
- one or more **toolUse parts** — structured requests your server must execute.

Code that assumes `content[0]["text"]` breaks here, in two ways: the first part might be a tool request with no text, and text might be split across parts. The robust habit, used throughout this section, is to treat content as a list and filter by part type: collect all `text` parts for display, collect all `toolUse` parts for execution, ignore nothing silently.

## Anatomy of a toolUse part

Each tool request part carries three fields:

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

Notice what CLD did with the datetime tool: asked "What time is it?", it requested a time-only format. That is the schema description and parameter working as intended — CLD tailored the argument to the question.

## The conversation must stay complete

Tool use is a conversation, and Bedrock is stateless, so your message history has to contain the whole exchange: the original user message, the assistant message with its tool request parts, then a user message carrying the tool results, and so on. Dropping the assistant's tool request from history — a tempting shortcut if you only saved the text — leaves CLD looking at a tool result answering a request it cannot see. Preserve parts exactly as received; do not reconstruct or summarize them.

## Upgrading the helpers

Two helper upgrades make this manageable. First, the message-appending functions accept either a plain string (wrapped into a text part) or a ready-made parts list (stored as-is):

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

Second, `chat` learns to send tools and to return the full parts list alongside the joined text:

```python
import boto3

client = boto3.client("bedrock-runtime", region_name="us-east-1")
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

    response = client.converse(**params)
    parts = response["output"]["message"]["content"]
    text = "\n".join(p["text"] for p in parts if "text" in p)
    return text, parts
```

Returning both is deliberate. The text is for humans and logs; the parts are the machine-readable truth your tool machinery consumes and your history must store. Collapsing the response to text alone throws away the tool requests.

## Making the first tool-enabled call

With helpers upgraded, asking a question that needs the tool is short:

```python
messages = []
add_user_message(messages, "What time is it?")
text, parts = chat(messages, tools=[get_current_datetime_schema])
print(text)   # preamble, if CLD sent one
print(parts)  # includes the toolUse part to execute
```

## Detecting tool use: stopReason

The response envelope also carries a top-level `stopReason`. When it equals `"tool_use"`, CLD stopped because it wants a tool executed — your signal to extract and run the requests. Other values (`end_turn`, `max_tokens`, `stop_sequence`) mean different handling, detailed in Lesson 27.

The `chat` helper above does not surface `stopReason` yet, so for now detection means scanning the parts list for a `toolUse` key. That works, but it conflates "CLD requested a tool" with "a tool part exists," and it discards information the API already computed. A later lesson refactors `chat` to return the stop reason directly; when you write your own version, return it from the start.

## Key takeaways

- `toolChoice` offers auto, any, or a forced named tool; forcing is great for testing and extraction.
- Tool-using replies are multi-part: optional text plus one or more `toolUse` parts.
- Each request carries `toolUseId`, `name`, and `input` — preserve all three.
- History must contain the assistant's tool request parts verbatim.
- Helpers should accept strings or parts, send `toolConfig`, and return text plus parts (and ideally `stopReason`).

---

[← Previous: JSON schema for tools](../23-json-schema-for-tools/README.md) · [Module index](../../README.md) · [Next: Running tool functions →](../25-running-tool-functions/README.md)
