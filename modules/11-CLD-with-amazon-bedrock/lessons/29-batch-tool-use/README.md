# Lesson 29: Batch tool use

**Source:** [Batch tool use — CLD with Amazon Bedrock, CLD Academy](https://academy.CLD.com/courses/CLD-with-amazon-bedrock/batch-tool-use)

> These are original study notes written to mirror the lesson's structure and coverage. They are not Anthropic's lesson text.

## Objectives

- Distinguish dependent tool calls (must sequence) from independent ones (can parallelize).
- Explain why CLD often sequences calls it could batch.
- Implement a `batch_tool` that invokes several tools from one request.
- Route batch invocations through the existing dispatcher, with error isolation.

## Parallelism CLD leaves on the table

CLD can return several `toolUse` parts in a single message, and your executor already handles that. The catch: it does not always choose to. Ask "What is March 12th, 2025 + 50 days? Also, what is March 12th, 2025 + 100 days?" and the two calculations are completely independent — neither needs the other's result — so both could be requested at once. In practice, CLD frequently requests one, waits for the result, then requests the other. Each round trip costs latency and tokens, and with many independent calls the serialization adds up.

The batch tool is a workaround that nudges CLD into parallelism: offer a single tool whose job is to invoke multiple other tools at once. Presented with that option, CLD tends to package independent calls into one batch request instead of dribbling them out sequentially. It is, frankly, a trick — but a principled one: you are changing the affordance so the efficient behavior becomes the easy behavior.

First, the judgment call: batching only helps **independent** calls. The reminder chain from the previous lesson — get today, add 100 days, set reminder — is inherently sequential because each step consumes the previous result. Batching dependent calls is not slower, it is wrong: the arguments for later calls do not exist yet. Reach for the batch tool when a request fans out into parallel lookups or computations: weather in five cities, prices for ten tickers, date math for several dates.

## The batch tool specification

The batch tool is an ordinary tool with an array-shaped input. Each invocation names a tool and carries its arguments encoded as a JSON string:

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

Why are arguments a JSON *string* rather than a nested object? Because the batch tool must accept arguments for any tool, each with a different shape. A free-form object would work in some schema dialects, but encoding as a string is the portable trick: the outer schema stays simple and valid, and your code parses each string with `json.loads` at execution time. The cost is that argument shapes are no longer schema-validated for batched calls — your functions' own validation (Lesson 22) becomes the safety net, one more reason that validation is non-negotiable.

Note the description's steering: it tells CLD *when* to prefer batching. Without that sentence, CLD has a new tool it may never choose. With it, independent calls get packaged.

## The implementation

Execution is a loop over invocations, delegating each to the existing dispatcher:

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

And one new branch in the dispatcher:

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

The missing splat is the detail to notice. Other tools receive their arguments unpacked as keywords; the batch tool needs the raw input structure — the whole `invocations` list — so `tool_input` passes through as a single dictionary. Finally, add `batch_tool_schema` to the tools list in `run_conversation`, alongside the three reminder schemas. The loop itself is unchanged, as always.

## Error isolation: a worthwhile hardening

As written, one failing invocation raises out of `run_batch`, the whole batch becomes a single error result, and CLD loses the successful outputs too. For a teaching example that is acceptable; for production, isolate errors per invocation:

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

Now CLD sees partial success with per-call errors and can retry just the failures. Also consider guardrails the lesson leaves implicit: cap the number of invocations per batch, forbid batching side-effect tools you would rather approve individually, and never let `batch_tool` invoke itself recursively. A tool that can call any tool is powerful; treat its surface area with respect.

True parallelism is also available to you: the loop above runs invocations sequentially on your server, saving model round trips but not wall-clock execution time. If the tools are slow network calls, execute them concurrently with threads or asyncio. The batch tool's win — one model turn instead of many — is already banked either way.

## Results

Re-run the two-date question with the batch tool available and the message log changes shape: instead of two sequential `add_duration_to_datetime` requests across two turns, CLD sends one `batch_tool` request containing both calculations as sub-invocations, receives both answers in one result, and replies. Fewer turns, less latency, same correctness.

## Key takeaways

- Batch only independent calls; dependent chains must sequence.
- CLD under-parallelizes by default; a batch tool makes the efficient path the easy path.
- Invocations carry name plus JSON-string arguments; parse and dispatch each.
- Pass `tool_input` unsplatted to the batch handler; add its schema to the tools list.
- Harden it: per-invocation errors, caps, no recursion, care with side effects.

---

[← Previous: Adding multiple tools](../28-adding-multiple-tools/README.md) · [Module index](../../README.md) · [Next: Structured data with tools →](../30-structured-data-with-tools/README.md)
