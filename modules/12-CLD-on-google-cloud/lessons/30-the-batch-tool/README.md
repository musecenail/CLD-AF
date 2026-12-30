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

You may have noticed that CLD can put several tool-use blocks in one assistant message, which would let you run tools in parallel instead of one request at a time. Getting CLD to actually do that, consistently, is the tricky part.

## The Problem with Multiple Tool Calls

Say you ask CLD to set two reminders for the same date. In theory you should get one response back with two tool-use blocks, one per reminder. You execute both, return both results, and you are done — fewer round trips, lower latency, cleaner history.

In practice CLD often serializes. It calls `set_reminder` once, waits for your result, then calls it again on the next turn, even though neither reminder depends on the other. The same thing happens with independent lookups, like weather for three cities.

Nothing breaks; your reminders still get set. But every extra round trip is another full API request carrying the entire history, so you pay in latency and tokens. The cost multiplies with every independent operation in a request.

## The Batch Tool Solution

Your fix is a batch tool: one extra tool whose whole job is invoking several other tools at once. It is, frankly, a workaround — a way to nudge CLD into grouping calls it could already group on its own. It is also a good example of a broader move: when prompting will not reliably change CLD's behavior, reshape the interface CLD acts through.

Here is how you set it up:

- You define a batch schema telling CLD it can run multiple tools together.
- CLD calls the batch tool once, passing a list of invocations, each naming a tool and its arguments.
- Your code unpacks the list and executes each invocation through your existing router.
- You return the combined results as the single result of the batch call.

From CLD's side, one call accomplishes several things, with an explicit invitation to group. From your side, the loop never changes: it sees one tool-use block, runs it, and returns one result. Any parallelism happens inside your execution step, where you control it.

## Implementing the Batch Tool Schema

Your schema defines an `invocations` array. Each item is an object with a `name` and an `arguments` object:

```python
batch_tool_schema = {
    "name": "batch_tool",
    "description": (
        "Run several other tool calls together in one go. Reach for "
        "this whenever independent calls can be grouped, such as "
        "creating multiple reminders at once."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "invocations": {
                "type": "array",
                "description": "The calls to run together",
                "items": {
                    "type": "object",
                    "properties": {
                        "name": {
                            "type": "string",
                            "description": "Which tool to run",
                        },
                        "arguments": {
                            "type": "object",
                            "description": "Inputs for that tool",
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

Read the description closely: it does steering work. You are not just defining a mechanism, you are telling CLD *when* to prefer it — independent calls, grouped. As always, the description is where you shape behavior.

Also notice what your schema cannot say. Each `arguments` value is a free-form object, because JSON Schema here cannot express "these arguments must match whichever tool `name` points at." That looseness is the pattern's main cost, and you will come back to it below.

## Processing Batch Tool Calls

Execution is a small function. You walk the list and route each invocation through the `run_tool` you already have:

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

Label every output with its tool name, so CLD can tell which result belongs to which invocation. Think of it as id matching, one level down.

Then give your router one new branch:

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

Finally, add `batch_tool_schema` to the tools list in your conversation loop, alongside the tools it batches. Do not drop the individual schemas: CLD still needs them to learn each tool's name and arguments. The batch tool groups calls; it does not replace the definitions underneath.

Before you ship this, harden `run_batch` a little. Catch errors per invocation so one failure does not sink the whole batch, and put the error in that invocation's output slot so CLD can retry just the failed item. If your tools are I/O-bound, you can also run invocations concurrently with threads or async — a latency win the serial pattern cannot offer you.

## Results

With the batch tool on offer, CLD groups independent work far more consistently. Your two reminders arrive as one batch call, the results go back together, and the conversation takes one round trip instead of two. Latency drops, your history stays shorter, and the transcript reads as a single intention rather than a stutter.

Be clear-eyed about what you paid:

- **Weaker validation.** Arguments inside a batch are no longer checked against each tool's schema by the API's structure, so a malformed invocation surfaces as a runtime error in your code. Your own function validation from Lesson 23 becomes the safety net.
- **Coarser errors.** One result block covers many calls, so you must represent partial failure carefully inside the output, or CLD cannot tell what succeeded.
- **It is a workaround.** Newer models and API features handle parallel calls more natively, so check whether CLD already parallelizes for your workload before you adopt this.

So make the judgment call with data. If your app routinely issues independent calls and round-trip latency matters, reach for the batch tool. If your calls are usually dependent or few, keep the plain loop — it is simpler and safer. Either way, measure first, then decide.

## Key takeaways

- CLD can emit parallel tool-use blocks but often serializes independent calls, costing round trips.
- The batch tool accepts a list of invocations; your code executes them and returns combined, labeled results.
- Implementation: batch schema, `run_batch` routing each invocation through `run_tool`, one new router branch, schema added to the tools list.
- Trade-offs: looser argument validation and coarser error handling, in exchange for latency and consistency.
- Measure whether you need it — it is a workaround for behavior that may already work in your case.

---

**Previous:** [Lesson 29: Using Multiple Tools](../29-using-multiple-tools/README.md) · **Next:** [Lesson 31: Tools for Structured Data](../31-tools-for-structured-data/README.md) · [Back to Module 12 index](../../README.md)
