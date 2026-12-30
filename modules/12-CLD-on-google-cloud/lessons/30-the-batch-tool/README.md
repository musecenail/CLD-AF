# Lesson 30: The Batch Tool

> **Source:** [The batch tool — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/the-batch-tool)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain the difference between sequential tool calls and parallel calls in one response.
- Describe why CLD often serializes independent calls, and what that costs.
- Implement a batch tool: schema, invocation processing, and router integration.
- Judge when the batch pattern is worth its trade-offs.

## Parallel in theory, serial in practice

CLD's message format allows several tool-use blocks in a single assistant response. When calls are independent — setting two reminders for the same date, fetching weather for three cities — the ideal exchange is one response containing all the calls, your code executing them (potentially concurrently), and one follow-up returning all the results. Fewer round trips, lower latency, cleaner history.

In practice, CLD frequently does not cooperate. Asked to set two reminders, it often calls `set_reminder` once, waits for the result, then calls it again in the next turn — serializing work that had no dependency between steps. Nothing breaks; the reminders get set. But each extra round trip is another full API request carrying the entire history, adding latency and token cost, and the effect multiplies with every independent operation in a request.

The batch tool is a workaround for this behavior. It is worth understanding both as a practical technique and as an example of a broader genre: shaping the tool interface to steer model behavior that prompting alone does not reliably produce.

## The idea: a tool that calls tools

Define one additional tool, `batch_tool`, whose job is to invoke several other tools at once. Instead of calling `set_reminder` twice across two turns, CLD calls `batch_tool` once, passing a list of invocations — each naming a tool and its arguments. Your code unpacks the list, executes each invocation through the existing router, and returns the combined results as the batch call's single tool result.

From CLD's perspective, this is attractive: one call that accomplishes several things, with an explicit invitation to group. From your perspective, the loop is unchanged — it sees one tool-use block, executes it, returns one result. The parallelism happens inside your execution step, where you control it.

## The batch schema

The schema defines an `invocations` array; each item is an object with a `name` and an `arguments` object:

```python
batch_tool_schema = {
    "name": "batch_tool",
    "description": (
        "Invoke multiple other tool calls simultaneously. Use this when "
        "several independent tool calls can be made at once, such as "
        "setting multiple reminders."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "invocations": {
                "type": "array",
                "description": "The tool calls to invoke",
                "items": {
                    "type": "object",
                    "properties": {
                        "name": {
                            "type": "string",
                            "description": "The name of the tool to invoke",
                        },
                        "arguments": {
                            "type": "object",
                            "description": "The arguments to pass to the tool",
                        },
                    },
                    "required": ["name", "arguments"],
                },
            }
        },
        "required": ["invocations"],
    },
}
```

Note the description does steering work: it does not merely define the mechanism, it tells CLD *when* to prefer it — independent calls, grouped. As with every tool, the description is where behavior is shaped. Also note what the schema cannot express: the arguments for each named tool are a free-form object, because JSON Schema here cannot say "arguments must match whichever tool `name` refers to." That looseness is the pattern's main cost, discussed below.

## Processing invocations

Execution is a small function that walks the list and routes each invocation through the existing `run_tool`:

```python
def run_batch(invocations):
    batch_output = []
    for invocation in invocations:
        name = invocation["name"]
        args = invocation["arguments"]
        tool_output = run_tool(name, args)
        batch_output.append({"tool_name": name, "output": tool_output})
    return batch_output
```

Each output is labeled with its tool name so CLD can tell which result belongs to which invocation — the batch-level echo of id matching. The router gains one branch:

```python
def run_tool(tool_name, tool_input):
    if tool_name == "get_current_datetime":
        return get_current_datetime(**tool_input)
    elif tool_name == "add_duration_to_datetime":
        return add_duration_to_datetime(**tool_input)
    elif tool_name == "set_reminder":
        return set_reminder(**tool_input)
    elif tool_name == "batch_tool":
        return run_batch(**tool_input)
    raise ValueError(f"Unknown tool: {tool_name}")
```

And `batch_tool_schema` joins the tools list in the conversation loop, alongside the tools it batches. That last point matters: CLD still needs the individual schemas to know what each tool is called and what arguments it takes. The batch tool is an additional grouping mechanism, not a replacement for the underlying definitions.

In production code, harden `run_batch` beyond the course version: catch per-invocation errors so one failure does not sink the batch, and return the error in that invocation's output slot. CLD can then retry just the failed item. Executing invocations concurrently with threads or async is also possible when the tools are I/O-bound — another latency win the serial pattern cannot offer.

## Results and trade-offs

With the batch tool available, CLD groups independent operations far more consistently: two reminders arrive as one batch call, results return together, and the conversation takes one round trip instead of two. Latency drops, history stays shorter, and the transcript reads as a single intention rather than a stutter.

Be clear-eyed about the costs, though:

- **Weaker validation.** Individual tool arguments are no longer checked against their schemas by the API's structure; a malformed invocation surfaces as a runtime error in your code. Your functions' own validation (Lesson 23) becomes the safety net.
- **Error granularity.** One result block covers many calls, so partial failure must be represented inside the output, carefully, or CLD cannot tell what succeeded.
- **It is a workaround.** Newer models and API features handle parallel tool calls more natively. Before adopting the batch pattern, check whether CLD already parallelizes for your workload; measure first, then decide.

The judgment call: if your application routinely issues independent calls and round-trip latency matters, the batch tool is a proven lever. If calls are usually dependent or few, the plain loop is simpler and safer. Either way, understanding the pattern teaches the deeper lesson — when model behavior will not bend to prompting, reshape the interface it acts through.

## Key takeaways

- CLD can emit parallel tool-use blocks but often serializes independent calls, costing round trips.
- The batch tool accepts a list of invocations; your code executes them and returns combined, labeled results.
- Implementation: batch schema, `run_batch` routing each invocation through `run_tool`, one new router branch, schema added to the tools list.
- Trade-offs: looser argument validation and coarser error handling, in exchange for latency and consistency.
- Measure whether you need it — it is a workaround for behavior that may already work in your case.

---

**Previous:** [Lesson 29: Using Multiple Tools](../29-using-multiple-tools/README.md) · **Next:** [Lesson 31: Tools for Structured Data](../31-tools-for-structured-data/README.md) · [Back to Module 12 index](../../README.md)
