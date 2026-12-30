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

## Completing the toolset

The reminder project needs three capabilities, and so far only the first is wired up:

- **Get current date/time** — so CLD knows when "now" is. Done in earlier lessons.
- **Add duration to a datetime** — because CLD's date arithmetic is unreliable, especially far from today.
- **Set a reminder** — because CLD has no mechanism to act on the future by itself.

The encouraging news of this lesson: with the loop, routing, and result handling already built, adding the other two tools is routine. The infrastructure was the hard part; tools plug into it.

The two new functions are ordinary Python. `add_duration_to_datetime` accepts a starting datetime and a duration expressed in units from seconds through months, and returns a formatted datetime string — delegating the calendar math to Python, which handles month lengths and leap years correctly. `set_reminder` takes the reminder content and a timestamp; in the course it is a placeholder that prints its confirmation details rather than integrating with a real notification system. That placeholder is a deliberate scoping choice: the lesson is about tool orchestration, and a print statement proves the call happened with the right arguments. In production, this is where you would write to a database, enqueue a job, or call a scheduling service — the tool interface CLD sees would not change.

Each function also needs its schema, written to the standard from Lesson 24: a description saying what it does and when to use it, and typed, described arguments. The duration tool's schema, for instance, must make the accepted units and the expected datetime format unambiguous, because CLD will construct those arguments from the description alone.

## The three-step pattern

Adding a tool to the running system is always the same three moves:

**1. Add the schema to the tools list** in the conversation loop, so CLD knows the tool exists:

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

**2. Add a branch to the router**, so requests dispatch to the right function:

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

**3. Implement the function** itself, with validation and clear error messages, per Lesson 23.

Nothing else changes. The loop, block processing, id matching, and error handling from the previous lessons absorb the new tools without modification. That stability is the payoff of separating mechanism (loop and routing) from capability (functions and schemas): the system grows by addition, not by surgery.

## A chained request, traced

Test the full toolset with a request designed to force chaining: "Set a reminder for my doctor's appointment. It's 177 days after January 1st, 2050."

CLD cannot answer this in one step. It must first compute the date — 177 days past a fixed future date is exactly the arithmetic it should not do in its head — and only then set the reminder. The conversation unfolds as:

1. CLD replies with a text block explaining its plan, plus a tool-use block calling `add_duration_to_datetime` with January 1st, 2050 and 177 days.
2. Your code executes it and returns the result: Monday, June 27, 2050.
3. CLD replies again — text plus a tool-use block calling `set_reminder` with the appointment content and the computed timestamp.
4. Your code executes it; the placeholder prints its confirmation for 2050-06-27.
5. CLD, with `stop_reason` no longer `"tool_use"`, gives the final answer confirming the reminder.

Note what CLD did not need here: the current datetime tool. The request was anchored to an explicit date, so "now" was irrelevant, and CLD correctly skipped that tool. Tool selection is contextual — offering three tools does not mean all three fire. That discretion is driven by the schema descriptions and the request's content, which is why description quality keeps mattering as toolsets grow: with three tools the choice is easy, but with thirty, overlapping descriptions produce misrouted calls.

## Reading the history

Inspecting the `messages` list after such a run is instructive. You see the alternation plainly: user request; assistant message with text and a tool-use block; user message with the tool result; assistant message with text and the next tool-use block; user message with that result; final assistant text. Every tool result answers the call before it, ids matching, and CLD's reasoning at each step is visible in its preamble text.

That transcript is also your debugging surface. When a chained request goes wrong — wrong date, reminder set for the wrong thing — the history shows exactly where: which tool CLD chose, what arguments it passed, what your function returned. Most multi-tool bugs are visible in one read of the transcript, usually as a description problem (CLD chose poorly) or an argument-format problem (CLD passed something your function misread). Log transcripts in development; you will read them often.

## Scaling the pattern

Three tools or thirty, the architecture holds: schemas advertised in one list, routing in one function, execution isolated per tool, errors returned as results, history preserved verbatim. The challenges that arrive with scale are not mechanical but editorial — keeping descriptions distinct so CLD routes correctly, and keeping the tool list focused, since every schema rides along on every request, costing tokens and attention. Offer the tools the task needs, describe each one sharply, and let the loop do the rest.

## Key takeaways

- Adding a tool is three steps: schema into the tools list, branch into `run_tool`, function implemented. The loop needs no changes.
- `add_duration_to_datetime` delegates calendar math to Python; `set_reminder` is a printing placeholder standing in for real scheduling.
- Chained requests unfold as alternating tool-use and tool-result messages; CLD picks only the tools the request needs.
- The conversation transcript is the primary debugging surface for multi-tool behavior.
- As toolsets grow, description quality — not machinery — becomes the limiting factor.

---

**Previous:** [Lesson 28: Implementing Multiple Turns](../28-implementing-multiple-turns/README.md) · **Next:** [Lesson 30: The Batch Tool](../30-the-batch-tool/README.md) · [Back to Module 12 index](../../README.md)
