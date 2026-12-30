# Using Multiple Tools

> **Source:** [Using multiple tools on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/using-multiple-tools) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Assemble a small set of complementary tools that together support one realistic task.
- Register several tool schemas with a conversation so CLD can choose among them on each turn.
- Extend the tool router with a branch per tool, following the established dispatch pattern.
- Test the system with a request that forces CLD to chain tools in sequence.
- Read a completed conversation history and recognise how text blocks, tool use blocks, and tool result blocks interleave.
- State the repeatable recipe for adding any new tool to an existing tool-using application.

## From one tool to a toolbox

The previous lessons built the machinery: a loop that keeps exchanging messages until CLD stops requesting tools, code that executes every request in a reply, result blocks matched by identifier, error reporting, and a router that maps names to functions. That machinery was exercised with a single tool, the current date-time lookup. This lesson shows what happens when CLD is given a choice among several tools — and the headline is that almost nothing about the machinery changes. The interesting work moves from plumbing to composition: picking tools whose capabilities combine into something useful.

The example task is a reminder system, and it needs three capabilities. First, CLD needs to know the current date and time, because reminders are often expressed relative to now. That is the tool already built. Second, it needs reliable date arithmetic: adding a span of days, hours, or minutes to a starting moment is exactly the kind of calculation language models can fumble, so a dedicated function that adds a duration to a date-time earns its place. Third, it needs a way to actually record the reminder once the target moment is known — a set-reminder function that accepts the computed time and a description of what to be reminded about.

## Registering the schemas

The first integration step happens where the conversation loop calls the chat helper. Previously the tools argument held a one-element list. Now it holds all three schemas:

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

That list is CLD's menu for the entire conversation. On every turn it can pick any item on the menu, pick several, or pick none and answer directly. Because the schemas are resent with each request, CLD always knows the full set of capabilities and the exact argument shapes each one expects, including for interpreting tool blocks already present in the history. Forgetting to add a schema here is a classic integration slip: the function and router branch may exist, but if the schema is not in this list, CLD has never been told the tool exists and will never request it. When a tool mysteriously goes unused, this list is the first place to check.

## Extending the router

The second integration step is the mirror image of the first. The router function, which maps a requested tool name to the Python function that implements it, gains one branch per new tool:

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

The pattern is intentionally boring: compare the name, unpack the input dictionary into keyword arguments, return whatever the function returns. Boring is good here. The surrounding code — the loop, the filtering of tool use blocks, the packaging of results, the error handling — is completely untouched, because it was written against the abstraction of "a tool" rather than against any particular tool. That separation is the payoff for the design choices in the previous lessons.

## A test that forces chaining

To see the toolbox work, you need a request that cannot be satisfied by one call or by CLD's unaided reasoning. The lesson's test asks for a reminder for a doctor's appointment falling a hundred and seventy-seven days after the first of January, 2050. That phrasing is chosen carefully. The starting date is explicit, so the current-time tool is not needed, which tests whether CLD can refrain from using an irrelevant tool. The offset is large and awkward, so computing the target date by mental arithmetic is error-prone, which pushes CLD toward the duration tool. And the request is ultimately to set a reminder, so after computing, CLD still has a second action to take with the computed value.

The exchange unfolds in the now-familiar rhythm. CLD explains its plan in text and issues a tool use block for the duration function, supplying the starting date and the offset. Your code runs it and returns the resulting date — the twenty-seventh of June, 2050 — as a tool result. CLD then issues a second request, this time to set the reminder, using that returned date and a description of the appointment. The reminder function confirms by printing the moment and description it recorded. Finally, with both steps complete, CLD replies in plain text summarising what was done, and the loop ends because the stop reason is no longer `"tool_use"`.

Two things are worth noticing. First, the value flowing between the tools travelled through CLD: it read the date from the tool result and placed it into the next request's arguments. Your code never wired the functions together directly. Second, CLD's explanatory text accompanied its requests, so a user watching the exchange sees narration alongside action rather than silent machinery. Both behaviours emerge from the loop and schemas you already have; no new code produced them.

## Reading the finished history

After the run, inspecting the message list is instructive. It contains the original user request; an assistant message combining a text block with a tool use block; a user message carrying the tool result; a further assistant message, again pairing text with a tool request; another result; and the closing assistant message of pure text. In other words, a single assistant message routinely holds multiple blocks of different types, and the conversation is a sequence of such bundles rather than a sequence of strings.

This is why the helpers from the multi-turn lesson were refactored to store complete content lists. Had the history kept only extracted text, the tool requests and their identifiers would have been lost, and CLD would have no coherent record of what it had asked or received. It is also why filtering blocks by type, rather than assuming positions, is the reliable way to process a reply. The history is not a transcript for humans that happens to be sent to the API; it is the API's working state, and its block structure is the substance.

## The recipe for adding a tool

The lesson distils tool addition into a four-step pattern that you will reuse for the rest of the course. First, write the function that implements the capability, with clear parameters, sensible defaults, and descriptive errors. Second, define its schema: a name, a description that tells CLD when and how to use it, and an input schema describing each argument. Third, add the schema to the tools list passed when calling CLD. Fourth, add a branch for its name in the router.

Everything else — looping, executing multiple requests, matching results to requests, reporting errors, deciding when the conversation is finished — is already handled by infrastructure that does not care how many tools exist. That is the real lesson beneath the reminder example. The hard part of tool use was never any individual tool; it was building the general exchange once, correctly. After that, growing an assistant's abilities is an additive, low-risk activity: one function, one schema, one list entry, one router branch at a time.

## Key takeaways

- A useful assistant combines narrow tools — current time, date arithmetic, setting a reminder — and lets CLD plan how to sequence them.
- Register every tool's schema in the `tools` list passed to CLD; a tool whose schema is not offered will never be requested.
- Add one router branch per tool, unpacking the input dictionary into the implementing function; the loop and result handling stay unchanged.
- Keep the schema list and router in sync: a schema without a branch fails at execution, a branch without a schema is unreachable.
- A well-chosen test request forces chaining: compute a date a set number of days after a given start, then set a reminder using the computed value, which flows through CLD between calls.
- Assistant messages commonly mix text and tool use blocks, so histories must preserve full block lists and code must filter blocks by type.
- Adding a tool is a four-step recipe: implement the function, define the schema, list the schema, and add the router branch.

---

[← Previous: Implementing multiple turns](../27-implementing-multiple-turns/README.md) · [Back to module index](../../README.md) · [Next: Fine-grained tool calling](../29-fine-grained-tool-calling/README.md)
