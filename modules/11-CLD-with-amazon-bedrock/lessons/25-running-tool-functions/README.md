# Lesson 25: Running tool functions

**Source:** [Running tool functions — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/running-tool-functions)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Extract every tool request from a multi-part assistant message.
- Route requests to functions by name and unpack their arguments.
- Format results as `toolResult` parts with matching IDs and status.
- Handle tool errors so CLD can recover instead of the conversation dying.

CLD has asked for a tool. Now your server has to actually run it and send the results back. That means extracting the tool use parts from CLD's response, executing the right functions, and formatting the results properly — the step you build in this lesson.

## Handling Multiple Tool Requests

The previous lesson produced a single tool request. Do not write production code that assumes you will always get exactly one. CLD can send multiple tool use parts in a single response — a text part followed by two, three, or more `toolUse` parts, parallel requests for independent information. Handle that possibility defensively: write your execution layer for the plural case from the start. Extract *all* the requests, run *each* one, and produce *one result part per request*. The single-request case then falls out naturally.

This defensive posture is the difference between a demo and a system. Code that handles only `parts[1]` works until the day CLD parallelizes, and then it silently drops requests — the worst kind of bug, because the conversation continues with CLD waiting for results that never arrive.

## Extracting Tool Use Parts

Start with a function that processes all the parts returned from a chat request:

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

That comprehension keeps only dictionaries containing a `toolUse` key. Skipping text for execution is right — it was for the human — but it still belongs in your stored history.

## Running the Actual Tools

Next, write a helper that executes the requested tool by routing on its name:

```python
def run_tool(tool_name, tool_input):
    if tool_name == "get_current_datetime":
        return get_current_datetime(**tool_input)
    raise Exception(f"Unknown tool name: {tool_name}")
```

Two details matter. First, `**tool_input` splats CLD's argument dictionary into keyword arguments — CLD always returns arguments as a dictionary, so you unpack it — which is why parameter names in your function and property names in your schema must match exactly. Second, the unknown-name branch raises rather than returning something bland. An unrecognized name means your schema and dispatcher have drifted apart, a bug you want loud in your logs and visible to CLD as an error it can react to, not a silent empty result.

As tools multiply, this chain grows (Lesson 28 adds the other reminder tools); a name-to-function dictionary is an equivalent alternative. Either way, keep one obvious place where names meet functions — your audit point for what the model can cause your server to do.

## Creating Tool Result Parts

After you run a tool, format its output as a tool result part. Each one requires three key properties:

```json
{
  "toolResult": {
    "toolUseId": "tooluse_abc123",
    "content": [{"text": "\"2025-04-03 12:54:00\""}],
    "status": "success"
  }
}
```

- **`toolUseId`** must match the original tool use part's ID exactly.
- **`content`** carries the output, serialized as a string. JSON-encoding the return value handles strings, numbers, lists, and dicts uniformly.
- **`status`** is `"success"` or `"error"`, telling CLD how to interpret the content.

## Understanding Tool Use IDs

The ID system earns its keep when CLD requests multiple tools in parallel. Suppose CLD wants to run a calculator tool twice in one message — 10 + 10 and 30 + 30 — as two requests with different IDs, say "ab3" and "po9". Your server runs both and returns two results. Without IDs, CLD would see two numbers, 20 and 60, with no reliable way to know which answers which question; order is not a contract, especially if you execute concurrently and finish out of order. The `toolUseId` is the correlation key that makes parallel tool use safe. Echo it faithfully, never invent your own, and never reuse one across requests.

## Error Handling

Wrap your tool execution in try/except and convert exceptions into error result parts — a `toolResult` with the same ID, the error text as content, and `"status": "error"`, as you will see in the complete implementation below. CLD is intelligent about tool errors: return proper error information and it might adjust its approach.

This is where Lesson 22's advice pays off. Because your functions validate inputs and raise specific errors, the error text reaching CLD explains what to fix, and CLD commonly retries with corrected arguments on the next turn. Your conversation self-heals instead of crashing. Contrast the alternatives: let the exception propagate and you kill the request entirely; swallow it into a fake success and you teach CLD to trust fabricated data.

Two refinements for real systems. First, distinguish error kinds in the message — validation errors CLD can fix by retrying, versus downstream outages where retrying immediately is pointless. Saying which is which helps CLD choose between retrying and informing your user. Second, log the full exception server-side while sending CLD a sanitized message; stack traces and internal hostnames are debugging gold for you and information leakage for everyone else.

Also note the serialization choice: `json.dumps(tool_output)` works for any JSON-shaped return. If your tool returns a large document, ask whether CLD needs all of it. Tool results consume context window, and a 50 KB dump per call adds up across a long conversation. Summarize or truncate at the tool boundary when the full payload is not decision-relevant.

## Complete Implementation

Here is the full function that processes tool requests and returns formatted results:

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
            tool_result_part = {
                "toolResult": {
                    "toolUseId": tool_use_id,
                    "content": [{"text": json.dumps(tool_output)}],
                    "status": "success",
                }
            }
        except Exception as e:
            tool_result_part = {
                "toolResult": {
                    "toolUseId": tool_use_id,
                    "content": [{"text": f"Error: {e}"}],
                    "status": "error",
                }
            }

        tool_result_parts.append(tool_result_part)

    return tool_result_parts
```

You now have an executor that converts an assistant message into a list of result parts, handling multiplicity, routing, correlation IDs, and errors. Once you have those parts, you send them back to CLD in your next chat request, completing the tool use cycle. That delivery step is the next lesson.

## Key takeaways

- Write execution for the plural case: extract all requests, return one result each.
- Route by name in one dispatcher; splat `**tool_input` into the function.
- `toolResult` parts carry matching `toolUseId`, serialized content, and success/error status.
- IDs make parallel calls unambiguous; echo them exactly.
- Convert exceptions into specific error results CLD can retry from; never fake success.

---

[← Previous: Handling tool use responses](../24-handling-tool-use-responses/README.md) · [Module index](../../README.md) · [Next: Sending tool results →](../26-sending-tool-results/README.md)
