# Lesson 25: Running tool functions

**Source:** [Running tool functions — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/running-tool-functions)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Extract every tool request from a multi-part assistant message.
- Route requests to functions by name and unpack their arguments.
- Format results as `toolResult` parts with matching IDs and status.
- Handle tool errors so CLD can recover instead of the conversation dying.

## Assume more than one request

The previous lesson produced a single tool request. Production code cannot assume that. CLD may return a text part followed by two, three, or more `toolUse` parts in one message — parallel requests for independent information. Your execution layer should therefore be written for the plural case from the start: extract *all* requests, run *each*, and produce *one result part per request*. The single-request case then falls out naturally.

This defensive posture is the difference between a demo and a system. Code that handles only `parts[1]` works until the day CLD parallelizes, and then it silently drops requests — the worst kind of bug, because the conversation continues with CLD waiting for results that never arrive.

## Extracting the requests

Filtering the parts list is one comprehension:

```python
def run_tools(parts):
    tool_requests = [part for part in parts if "toolUse" in part]
    tool_result_parts = []

    for tool_request in tool_requests:
        tool_use_id = tool_request["toolUse"]["toolUseId"]
        tool_name = tool_request["toolUse"]["name"]
        tool_input = tool_request["toolUse"]["input"]
        # execute and build a result part (below)

    return tool_result_parts
```

Text parts are skipped for execution purposes — they were for the human — but remember they still belong in the stored history. Extraction is about acting, not about editing the record.

## Routing by name

Execution needs a dispatcher that maps the requested name to your function:

```python
def run_tool(tool_name, tool_input):
    if tool_name == "get_current_datetime":
        return get_current_datetime(**tool_input)
    raise Exception(f"Unknown tool name: {tool_name}")
```

Two details matter. First, `**tool_input` splats CLD's argument dictionary into keyword arguments, which is why parameter names in your function and property names in your schema must match exactly. Second, the unknown-name branch raises rather than returning something bland. An unrecognized name means schema and dispatcher have drifted apart — a bug you want loud in logs and visible to CLD as an error it can react to, not a silent empty result.

As tools multiply, this if/elif chain grows; Lesson 28 adds the other two reminder tools to it. A dictionary mapping names to functions is an equivalent structure some codebases prefer. Either way, keep one obvious place where names meet functions, because that place is your audit point for "what can the model cause my server to do?"

## Formatting the result

Each executed request becomes a `toolResult` part with three fields:

```json
{
  "toolResult": {
    "toolUseId": "tooluse_abc123",
    "content": [{"text": "\"2025-04-03 12:54:00\""}],
    "status": "success"
  }
}
```

- **`toolUseId`** must match the request's ID exactly.
- **`content`** carries the output, serialized as text. JSON-encoding the return value handles strings, numbers, lists, and dicts uniformly.
- **`status`** is `"success"` or `"error"`, telling CLD how to interpret the content.

## Why IDs matter: parallel calls

Suppose CLD requests the same calculator tool twice in one message — 10 + 10 and 30 + 30 — as two requests with different IDs. Your server runs both and returns two results. Without IDs, CLD would see two numbers, 20 and 60, with no reliable way to know which answers which question; order is not a contract, especially if you execute concurrently and finish out of order. The `toolUseId` is the correlation key that makes parallel tool use safe. Echo it faithfully, never invent your own, and never reuse one across requests.

## Errors are results too

Wrap execution in try/except and convert exceptions into error result parts:

```python
import json

def run_tools(parts):
    tool_requests = [part for part in parts if "toolUse" in part]
    tool_result_parts = []

    for tool_request in tool_requests:
        tool_use_id = tool_request["toolUse"]["toolUseId"]
        tool_name = tool_request["toolUse"]["name"]
        tool_input = tool_request["toolUse"]["input"]

        try:
            tool_output = run_tool(tool_name, tool_input)
            result = {
                "toolResult": {
                    "toolUseId": tool_use_id,
                    "content": [{"text": json.dumps(tool_output)}],
                    "status": "success",
                }
            }
        except Exception as e:
            result = {
                "toolResult": {
                    "toolUseId": tool_use_id,
                    "content": [{"text": f"Error: {e}"}],
                    "status": "error",
                }
            }

        tool_result_parts.append(result)

    return tool_result_parts
```

This is where Lesson 22's advice pays off. Because your functions validate inputs and raise specific errors, the error text reaching CLD explains what to fix, and CLD commonly retries with corrected arguments on the next turn. The conversation self-heals instead of crashing. Contrast the alternatives: letting the exception propagate kills the request entirely, and swallowing it into a fake success teaches CLD to trust fabricated data.

Two refinements for real systems. First, distinguish error kinds in the message — validation errors CLD can fix by retrying, versus downstream outages where retrying immediately is pointless; saying which is which helps CLD choose between retrying and informing the user. Second, log the full exception server-side while sending CLD a sanitized message; stack traces and internal hostnames are debugging gold for you and information leakage for everyone else.

Also note the serialization choice: `json.dumps(tool_output)` works for any JSON-shaped return. If your tool returns a large document, consider whether CLD needs all of it — tool results consume context window, and a 50 KB dump per call adds up across a long conversation. Summarize or truncate at the tool boundary when the full payload is not decision-relevant.

## What you have now

`run_tools(parts)` converts an assistant message into a list of result parts, handling multiplicity, routing, correlation IDs, and errors. The remaining step is delivery: packaging those parts into the conversation and calling CLD again so it can produce the final answer. That is the next lesson.

## Key takeaways

- Write execution for the plural case: extract all requests, return one result each.
- Route by name in one dispatcher; splat `**tool_input` into the function.
- `toolResult` parts carry matching `toolUseId`, serialized content, and success/error status.
- IDs make parallel calls unambiguous; echo them exactly.
- Convert exceptions into specific error results CLD can retry from; never fake success.

---

[← Previous: Handling tool use responses](../24-handling-tool-use-responses/README.md) · [Module index](../../README.md) · [Next: Sending tool results →](../26-sending-tool-results/README.md)
