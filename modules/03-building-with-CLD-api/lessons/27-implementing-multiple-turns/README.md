# Implementing Multiple Turns

> **Source:** [Implementing multiple turns on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/implementing-multiple-turns) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Use the response's `stop_reason` to decide whether CLD wants a tool run or has finished answering.
- Implement the conversation loop that alternates between calling CLD and executing requested tools.
- Process every tool use block in a response, including responses that request several tools at once.
- Build a correctly shaped tool result block for each request, matched by identifier.
- Report tool failures back to CLD as error results instead of letting exceptions break the conversation.
- Route tool names to their Python implementations through a single dispatch function that is easy to extend.

## The signal that drives the loop

The previous lesson sketched a loop with a placeholder test: continue while CLD is asking for a tool, stop when it is not. This lesson replaces the placeholder with the real mechanism, and it turns out to be a single field on the response message. Every message CLD returns carries a `stop_reason` explaining why generation ended. When CLD ends its turn in order to hand control to a tool, that field holds the string `"tool_use"`. When it ends because it has said what it wanted to say, the field holds something else.

That gives you a clean, unambiguous branch:

```python
if response.stop_reason != "tool_use":
    break
```

## The loop, fully assembled

With the exit test settled, the conversation function can be written for real. It takes the message history, and on each pass it calls the chat helper with the history and the list of tool schemas CLD may use, records the reply, shows any accompanying text, checks the stop reason, and — if a tool was requested — executes it and appends the results before looping.

```python
def run_conversation(messages):
    while True:
        response = chat(messages, tools=[get_current_datetime_schema])
        add_assistant_message(messages, response)
        print(text_from_message(response))

        if response.stop_reason != "tool_use":
            break

        tool_results = run_tools(response)
        add_user_message(messages, tool_results)

    return messages
```

Note also what the loop does not contain: no round counter, no list of expected tools, no branching on the question's content. It is deliberately generic. The same function drives a one-call lookup and a five-call chain, because the decision to continue lives in CLD's replies. Returning the full history at the end, rather than just the final text, leaves the caller free to extract the answer, inspect the tool traffic, or continue the conversation with a follow-up question appended to the same list.

## Several requests in one reply

A single response may contain more than one tool use block. If a user asks two independent things together — say, two separate arithmetic questions — CLD can request both calculations in the same message rather than waiting for the first result before asking for the second. The content list then holds some mixture of text blocks and multiple tool use blocks, each block carrying its own identifier, tool name, and input dictionary.

Your execution code must therefore treat the response as a collection to be filtered, not a single request to be found. The pattern is a list comprehension that keeps only blocks whose type is `tool_use`, followed by a loop over those blocks:

```python
def run_tools(message):
    requests = [block for block in message.content
                if block.type == "tool_use"]
    results = []
    for request in requests:
        # execute one request, build its result block,
        # and append that block to results
        ...
    return results
```

Filtering by type, rather than assuming positions, is the same defensive habit used throughout this section. Text may precede, follow, or sit between tool requests, and the count of requests varies. The comprehension expresses exactly what you mean — every tool request in this message — and the loop guarantees each one gets processed. Skipping one is not a harmless omission: CLD expects a result for every request it made, matched by identifier, and a missing result leaves the history malformed for the next call.

## Anatomy of a tool result block

Each executed request is answered with a tool result block, a plain dictionary with four fields. The `type` is the literal string `"tool_result"`, which is how CLD recognises the block's purpose inside a user message. The `tool_use_id` copies the `id` of the request being answered; this is the link that pairs result to request, and it is what makes ordering flexible, since CLD matches by identifier rather than position. The `content` holds the tool's output serialised as a string — for structured outputs, JSON encoding via `json.dumps` is the natural choice, because it preserves types and nesting in a form CLD reads easily. Finally, `is_error` is a boolean declaring whether execution succeeded.

```python
block = {
    "type": "tool_result",
    "tool_use_id": request.id,
    "content": json.dumps(output),
    "is_error": False,
}
```

## Failures are results too

Tools fail. Inputs arrive malformed, files are missing, networks time out, and occasionally CLD itself supplies an argument of the wrong shape. The design question is what your code does at that moment. Letting the exception propagate would crash the conversation and waste everything CLD had done so far. The better behaviour, and the one the API is built for, is to catch the failure and report it as a tool result with `is_error` set to true and the error message as the content. CLD then sees what went wrong in the next turn and can react — correcting its arguments, choosing a different tool, or explaining the problem to the user.

```python
import json

def run_tools(message):
    requests = [b for b in message.content if b.type == "tool_use"]
    results = []

    for request in requests:
        try:
            output = run_tool(request.name, request.input)
            results.append({
                "type": "tool_result",
                "tool_use_id": request.id,
                "content": json.dumps(output),
                "is_error": False,
            })
        except Exception as exc:
            results.append({
                "type": "tool_result",
                "tool_use_id": request.id,
                "content": f"Error: {exc}",
                "is_error": True,
            })

    return results
```

Observe that both branches append exactly one block per request, with the same identifier. That symmetry is the invariant CLD depends on: every request is answered exactly once, success or failure. The error text itself deserves care. A message that names the problem concretely — which argument was invalid, what values are acceptable — gives CLD something actionable, which is why the earlier lesson on tool functions stressed raising descriptive errors. Vague failures produce vague retries; specific failures often produce a corrected call on the very next turn, with no human involvement. This self-repair loop is one of the quiet strengths of the tool use design, and it only works if your code faithfully delivers the bad news instead of swallowing it or crashing.

## Routing names to functions

One piece remains: turning a tool name and an input dictionary into an actual function call. CLD refers to tools by the names declared in their schemas, so your code needs a dispatch step that maps each name to the Python function implementing it, unpacking the input dictionary into keyword arguments.

```python
def run_tool(tool_name, tool_input):
    if tool_name == "get_current_datetime":
        return get_current_datetime(**tool_input)
    elif tool_name == "another_tool":
        return another_tool(**tool_input)
    raise ValueError(f"Unknown tool: {tool_name}")
```

Keeping this routing in one small function, separate from the loop and from the result-packaging code, is what makes the system grow gracefully. The loop never changes when tools are added; `run_tools` never changes either, because it delegates by name. Adding a capability means writing the function, writing its schema, listing the schema among those passed to `chat`, and adding one branch here. Raising on an unrecognised name, rather than silently returning nothing, is also deliberate: an unknown name indicates a mismatch between schemas and implementations, and surfacing it through the error-result path tells CLD something went wrong instead of feeding it an empty success.

## The complete rhythm

Step back and the whole mechanism is a short cycle repeated until CLD is satisfied. You send the history plus schemas. CLD replies with text, tool requests, or both. You record the reply, run every requested tool, package each outcome — success or failure — as a result block stamped with the matching identifier, and append those blocks as a user message. Then you send the enlarged history again. Each cycle, CLD builds on everything before it: the original question, its own earlier requests, and the results you returned. When a reply arrives whose stop reason is not `"tool_use"`, the cycle ends and that reply is the answer.

## Key takeaways

- `response.stop_reason == "tool_use"` is the signal to execute tools and continue; any other value means CLD's reply is final.
- The loop sends history and schemas, records the reply, checks the stop reason, runs requested tools, appends results as a user message, and repeats.
- A response can contain several tool use blocks; filter `message.content` by block type and process every request.
- Each tool result block carries `type`, a `tool_use_id` matching the request, string `content` (JSON for structured output), and an `is_error` flag.
- Catch tool exceptions and return them as error results with descriptive messages, so CLD can correct itself instead of the conversation crashing.
- A single `run_tool` dispatch function maps tool names to implementations and unpacks inputs with `**`, keeping the loop unchanged as tools are added.

---

[← Previous: Multi-turn conversations with tools](../26-multi-turn-conversations-with-tools/README.md) · [Back to module index](../../README.md) · [Next: Using multiple tools](../28-using-multiple-tools/README.md)
