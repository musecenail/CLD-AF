# Lesson 29: Using Multiple Tools

> **Source:** [Using multiple tools — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/using-multiple-tools)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Add the remaining project tools — add duration, set reminder — to the conversation.
- Follow the three-step pattern for adding any tool: schema in the list, branch in the router, function implemented.
- Trace a chained request where CLD calculates a date, then sets a reminder for it.
- Read conversation history to see how multi-tool chaining actually unfolds.

Once your core tool handling works, giving CLD more tools is mostly routine. In this lesson you plug two more capabilities into the reminder project and watch CLD chain them together.

## The Tools We're Adding

Your reminder system needs three things:

- **Get current date time** — CLD needs to know what "now" means. You built this earlier.
- **Add duration to date time** — CLD's own date arithmetic is shaky, especially for dates far from today.
- **Set a reminder** — CLD cannot act on the future by itself, so it needs a way to record one.

The good news: the loop, the routing, and the result handling are already in place. What remains is the two new functions and their schemas.

`add_duration_to_datetime` takes a starting datetime plus a duration in units from seconds through months, and hands back a formatted datetime string. You let Python do the calendar math, so month lengths and leap years come out right.

`set_reminder` takes the reminder content and a timestamp. For now it simply prints its confirmation details instead of reaching a real notification system.

That placeholder is deliberate. You are learning tool orchestration here, and a print statement proves the call arrived with the right arguments. In production you would swap the body for a database write, a queued job, or a scheduling service — and CLD would never see the difference, because the interface stays the same.

Each function also needs a schema written to the standard from Lesson 24: say what the tool does, say when to use it, and describe every argument with its type. For the duration tool, spell out the accepted units and the datetime format you expect. CLD builds its arguments from your description alone, so leave nothing ambiguous.

## Adding Tools to the Conversation

Start by updating `run_conversation` so CLD hears about all three tools:

```python
response = chat(
    messages,
    tools=[
        get_current_datetime_schema,
        add_duration_to_datetime_schema,
        set_reminder_schema,
    ],
)
```

That one list is the whole advertisement. If a schema is not in it, CLD cannot call that tool, no matter how good your function is.

## Handling Tool Execution

Next, teach `run_tool` to dispatch the new names:

```python
def run_tool(tool_name, tool_input):
    if tool_name == "get_current_datetime":
        return get_current_datetime(**tool_input)
    elif tool_name == "add_duration_to_datetime":
        return add_duration_to_datetime(**tool_input)
    elif tool_name == "set_reminder":
        return set_reminder(**tool_input)
    raise ValueError(f"Unknown tool: {tool_name}")
```

Notice the rhythm: match the name, call the matching function with the input CLD supplied, return whatever it gives you. Then implement the function itself, with the validation and clear error messages from Lesson 23.

That is the full pattern, and nothing else changes. Your loop, block handling, id matching, and error reporting absorb the new tools untouched. You separated mechanism — loop and routing — from capability — functions and schemas — so the system grows by addition rather than surgery.

## Testing Multiple Tool Usage

Now try a request that forces CLD to chain tools: "Please set a reminder for my doctor's appointment — it falls 177 days after January 1st, 2050."

CLD cannot finish this in one step. It has to:

1. Work out the date 177 days past January 1st, 2050.
2. Set the reminder for the date it computed.

So it first explains its plan in a text block, then calls `add_duration_to_datetime`. Your code runs it and returns Monday, June 27, 2050. CLD replies with more text and a `set_reminder` call carrying the appointment and that timestamp. Your placeholder prints its confirmation for 2050-06-27, and CLD closes with a final answer once `stop_reason` is no longer `"tool_use"`.

Watch what CLD leaves out: the current-datetime tool. Your request was anchored to an explicit date, so "now" did not matter, and CLD skipped it. Offering three tools does not mean all three fire — CLD picks based on the request and your descriptions. With three tools that choice is easy. With thirty, overlapping descriptions start producing misrouted calls, which is why description quality matters more as your toolset grows.

## Understanding the Message Flow

Print the `messages` list after a run like this and read it top to bottom. You will see the alternation plainly: your request; an assistant message holding text plus a tool-use block; a user message carrying the tool result; another assistant message with text and the next tool-use block; its result; then the final assistant text.

Every result answers the call before it, ids matching, and CLD's preamble text shows its reasoning at each step.

Treat that transcript as your debugging surface. When a chained request goes wrong — wrong date, reminder for the wrong thing — the history shows exactly where: which tool CLD chose, what arguments it passed, what your function returned. Most multi-tool bugs are visible in one read, usually as a description problem, where CLD chose poorly, or an argument-format problem, where CLD passed something your function misread. Log transcripts while you develop; you will read them often.

The same shape scales. Three tools or thirty, you keep schemas in one list, routing in one function, execution isolated per tool, errors returned as results, and history preserved verbatim. What gets harder is editorial, not mechanical: keeping descriptions distinct, and keeping the list focused, since every schema rides along on every request and costs you tokens and CLD's attention.

## Key takeaways

- Adding a tool is three steps: schema into the tools list, branch into `run_tool`, function implemented. The loop needs no changes.
- `add_duration_to_datetime` delegates calendar math to Python; `set_reminder` is a printing placeholder standing in for real scheduling.
- Chained requests unfold as alternating tool-use and tool-result messages; CLD picks only the tools the request needs.
- The conversation transcript is the primary debugging surface for multi-tool behavior.
- As toolsets grow, description quality — not machinery — becomes the limiting factor.

---

**Previous:** [Lesson 28: Implementing Multiple Turns](../28-implementing-multiple-turns/README.md) · **Next:** [Lesson 30: The Batch Tool](../30-the-batch-tool/README.md) · [Back to Module 12 index](../../README.md)
