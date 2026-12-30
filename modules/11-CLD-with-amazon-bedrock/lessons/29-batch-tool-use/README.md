# Lesson 29: Batch tool use

**Source:** [Batch tool use — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/batch-tool-use)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Distinguish dependent tool calls (must sequence) from independent ones (can parallelize).
- Explain why CLD often sequences calls it could batch.
- Implement a `batch_tool` that invokes several tools from one request.
- Route batch invocations through the existing dispatcher, with error isolation.

CLD can natively run several tools at the same time, but some versions do not take advantage of that as much as you might wish. By implementing a batch tool, you greatly increase the chances that CLD makes multiple tool calls in a single message.

When CLD sends tool-use parts back to you, one message can carry more than one request. Ask "What is March 12th, 2025 + 50 days? Also, what is March 12th, 2025 + 100 days?" and CLD could, in theory, return two `toolUse` parts — one per calculation. Those operations are completely parallelizable, because neither depends on the other, and your executor already handles several parts at once.

In practice, CLD often does not parallelize as much as you would expect. Instead of making both calls simultaneously, it makes one, waits for your result, then makes the other. Each extra round trip costs you latency and tokens, and with many independent calls the serialization adds up.

Before you reach for a fix, make the judgment call: batching only helps **independent** calls. Your reminder chain — get today, add 100 days, set the reminder — is inherently sequential, because each step consumes the previous result. Batching dependent calls is not merely slower, it is wrong: the arguments for the later calls do not exist yet. Reach for the batch tool when a request fans out into parallel lookups or computations: weather in five cities, prices for ten tickers, date math for several dates.

## How the Batch Tool Works

You implement the batch tool just like any other tool: you write a tool specification, and you write a function to handle it when CLD calls it. The key idea is a tool whose job is to invoke multiple other tools simultaneously. Presented with that option, CLD tends to package independent calls into one batch request instead of dribbling them out one at a time. It is, frankly, a trick — but a principled one: you change the affordance so the efficient behavior becomes the easy behavior.

Here is the structure of the specification. The tool takes a list of invocations, and each invocation names a tool and carries its arguments encoded as a JSON string:

```python
batch_tool_schema = {
    "toolSpec": {
        "name": "batch_tool",
        "description": (
            "Invoke multiple other tool calls simultaneously. Use this whenever "
            "you need several independent tool calls whose arguments do not "
            "depend on each other's results, instead of calling them one at a time."
        ),
        "inputSchema": {"json": {
            "type": "object",
            "properties": {
                "invocations": {
                    "type": "array",
                    "description": "The tool calls to invoke.",
                    "items": {
                        "type": "object",
                        "properties": {
                            "name": {
                                "type": "string",
                                "description": "The name of the tool to invoke.",
                            },
                            "arguments": {
                                "type": "string",
                                "description": "The arguments to the tool, encoded as a JSON string.",
                            },
                        },
                        "required": ["name", "arguments"],
                    },
                }
            },
            "required": ["invocations"],
        }},
    }
}
```

Why do you encode the arguments as a JSON *string* rather than a nested object? Because your batch tool must accept arguments for any tool, and each tool has a different shape. A free-form object works in some schema dialects, but the string is the portable trick: your outer schema stays simple and valid, and you parse each string with `json.loads` when you execute it. The cost is that batched arguments are no longer schema-validated, so your functions' own validation becomes the safety net — one more reason that validation is non-negotiable.

Note, too, how the description steers CLD: it says *when* to prefer batching. Without that guidance, you have given CLD a new tool it may never choose. With it, independent calls get packaged.

## Implementation

Your implementation has two main pieces.

### The run_batch Function

```python
import json

def run_batch(tool_input):
    batch_output = []
    for invocation in tool_input["invocations"]:
        tool_name = invocation["name"]
        args = json.loads(invocation["arguments"])
        tool_output = run_tool(tool_name, args)
        batch_output.append({"tool_name": tool_name, "output": tool_output})
    return batch_output
```

You loop through the invocations, extract each tool name and its arguments, call the right tool through your existing `run_tool`, and collect every result into one list, which becomes the batch tool's result.

### Adding to run_tool

You also add a case to your main `run_tool` function:

```python
def run_tool(tool_name, tool_input):
    if tool_name == "get_current_datetime":
        return get_current_datetime(**tool_input)
    elif tool_name == "add_duration_to_datetime":
        return add_duration_to_datetime(**tool_input)
    elif tool_name == "set_reminder":
        return set_reminder(**tool_input)
    elif tool_name == "batch_tool":
        return run_batch(tool_input)   # note: no ** splat here
    raise Exception(f"Unknown tool name: {tool_name}")
```

Notice the missing splat. Your other tools receive their arguments unpacked as keywords, but the batch tool needs the raw input structure — the whole `invocations` list — so you pass `tool_input` directly, as a single dictionary. Finally, add `batch_tool_schema` to the tools list in `run_conversation`, alongside your three reminder schemas. As always, the loop itself does not change.

### Error isolation: a worthwhile hardening

As written above, one failing invocation raises out of `run_batch`, the whole batch becomes a single error result, and CLD loses your successful outputs too. That is acceptable in a teaching example; in production, isolate errors per invocation:

```python
def run_batch(tool_input):
    batch_output = []
    for invocation in tool_input["invocations"]:
        tool_name = invocation["name"]
        try:
            args = json.loads(invocation["arguments"])
            output = run_tool(tool_name, args)
            batch_output.append({"tool_name": tool_name, "output": output})
        except Exception as e:
            batch_output.append({"tool_name": tool_name, "error": str(e)})
    return batch_output
```

Now CLD sees partial success with per-call errors and can retry just the failures. Add guardrails the basic version leaves implicit: cap how many invocations one batch may contain, forbid batching side-effect tools you would rather approve individually, and never let `batch_tool` invoke itself recursively. A tool that can call any tool is powerful; treat its surface area with respect.

True parallelism is also available to you. The loop above runs invocations sequentially on your server, which saves model round trips but not wall-clock execution time. If your tools are slow network calls, run them concurrently with threads or asyncio. Either way, you have already banked the batch tool's main win: one model turn instead of many.

## Results

Run the same two-date question again with the batch tool available, and watch your message log change shape. Instead of two separate `add_duration_to_datetime` calls across two turns, you see a single call to `batch_tool` containing both calculations as sub-invocations, and CLD receives both answers in one result before replying. Fewer turns, less latency, same correctness.

Reach for this pattern whenever you have multiple independent operations that can execute simultaneously. By "tricking" CLD into batching, you significantly improve the efficiency of your tool-calling workflows.

## Key takeaways

- Batch only independent calls; dependent chains must sequence.
- CLD under-parallelizes by default; a batch tool makes the efficient path the easy path.
- Invocations carry name plus JSON-string arguments; parse and dispatch each.
- Pass `tool_input` unsplatted to the batch handler; add its schema to the tools list.
- Harden it: per-invocation errors, caps, no recursion, care with side effects.

---

[← Previous: Adding multiple tools](../28-adding-multiple-tools/README.md) · [Module index](../../README.md) · [Next: Structured data with tools →](../30-structured-data-with-tools/README.md)
