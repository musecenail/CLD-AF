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

If you are following along in the notebook, download `notebooks.zip` from the Downloads section at the end of the lesson and unzip it. Put `001_tools_009.ipynb` in the same folder as your `.env` file.

The notebook needs an older version of the Anthropic Python SDK. Run `%pip install "anthropic<1" python-dotenv` in a new cell, then restart the notebook's kernel.

You already have the core tool-handling machinery in place: a loop, code that runs every request in a reply, result blocks matched by id, error reporting, and a router.

Once that infrastructure exists, giving CLD several tools to choose from is straightforward. In this lesson, you will add tools by following a simple pattern, and you will see how little of your existing code has to change.

## The Tools We're Adding

Your example is a reminder system. It needs three capabilities:

- **Get current date time** — CLD needs to know what the current date and time are, since reminders are often expressed relative to now.
- **Add duration to date time** — CLD is not perfectly reliable at date and time addition, so you give it a function that does that arithmetic properly.
- **Set a reminder** — you need a way to actually record the reminder once the target moment is known.

The good news is that most of the implementation work is already done for you. The `add_duration_to_datetime` function and the `set_reminder` function are provided, along with their schemas.

## Adding Tools to the Conversation

First, update `run_conversation` so that it passes all three schemas to CLD. You do that in the `tools` list:

```python
response = chat(messages, tools=[
    get_current_datetime_schema,
    add_duration_to_datetime_schema,
    set_reminder_schema,
])
```

That list is CLD's menu for the whole conversation. On every turn, CLD can pick any item on it, pick several, or pick none and answer directly.

Because you resend the schemas with each request, CLD always knows the full set of capabilities available to it. It also knows the exact argument shapes each tool expects, including when it reads tool blocks already sitting in the history.

Watch out for one classic slip. If you forget to add a schema to this list, CLD has never been told the tool exists, so it will never request it — even if your function and router branch are sitting there ready.

So when a tool mysteriously goes unused, check this list first.

## Updating the Tool Router

Next, teach your `run_tool` function about the new tools. Add an `elif` case for each one:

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

The pattern stays deliberately simple. You check the tool name, call the matching function with the input unpacked into keyword arguments, and return the result.

Notice what you did not touch. Your loop is unchanged, and so are your block filtering, your result packaging, and your error handling.

That is the payoff for building the earlier code against the general idea of "a tool" rather than against any one particular tool. New tools slot in without restructuring anything.

Keep the schema list and the router in sync, though. A schema with no router branch will fail when CLD tries to use it, and a router branch with no schema can never be reached.

## Testing Multiple Tool Usage

Now test your system with a request that needs more than one tool:

> "Set a reminder for my doctors appointment. Its 177 days after Jan 1st, 2050."

This request forces CLD to do two things, in order:

1. Calculate the target date, using `add_duration_to_datetime`.
2. Set the reminder, using `set_reminder`.

The wording is chosen carefully. The starting date is given explicitly, so CLD does not need the current-time tool — which tests whether it can leave an irrelevant tool alone.

The offset is large and awkward, so working out the date unaided would be error-prone. That pushes CLD toward the duration tool, where the arithmetic is reliable.

And the request is ultimately to set a reminder, so after computing the date, CLD still has a second action to take with the value it computed.

Watch how the exchange unfolds. CLD first explains what it needs to do, then makes its tool calls in sequence.

It calculates June 27, 2050 as the target date. Your code runs the duration function and returns that date as a tool result.

CLD then asks you to set the reminder for that date, and the reminder function prints what it recorded: a doctor's appointment at `2050-06-27T00:00:00`.

Finally, with both steps done, CLD replies in plain text and summarises what it did. The loop ends, because the stop reason is no longer `"tool_use"`.

Two things are worth noticing. First, the value flowing between the tools travelled through CLD: it read the date out of the tool result and placed it into the next request's arguments.

You never wired the two functions together directly. CLD did the sequencing.

Second, CLD's explanatory text arrived alongside its requests. A user watching the exchange sees narration next to the action, not silent machinery.

Neither behaviour needed new code from you. Both fall out of the loop and the schemas you already have.

## Understanding the Message Flow

When you examine the conversation history afterwards, you can see the complete message structure:

- Your user message with the original request.
- An assistant message containing both text and tool use blocks.
- Tool result messages, sent back as user messages.
- Follow-up assistant messages, again pairing text with a tool request, and finally a closing message of pure text.

This shows you something important. CLD can include several blocks in a single message, combining explanatory text with tool usage requests.

In other words, your conversation is a sequence of bundles, not a sequence of strings. A single assistant message routinely holds blocks of different types.

That is why your helpers store complete content lists. If your history kept only the extracted text, the tool requests and their ids would be lost, and CLD would have no coherent record of what it asked for or received.

It is also why you filter blocks by type instead of assuming positions. The history is not a human transcript that happens to be sent to the API; it is the API's working state, and its block structure is the substance.

## The Simple Pattern for Adding Tools

Once your core tool infrastructure is in place, adding a new tool always follows the same four steps:

1. Create the tool function implementation, with clear parameters, sensible defaults, and descriptive errors.
2. Define the tool schema: a name, a description that tells CLD when and how to use it, and an input schema for each argument.
3. Add the schema to the `tools` list in `run_conversation`.
4. Add a case for the tool in `run_tool`.

Everything else is already handled for you. Looping, executing several requests at once, matching results to requests, reporting errors, and deciding when the conversation is finished do not care how many tools exist.

## Downloads

The lesson's `notebooks.zip` includes `001_tools_009.ipynb`, the completed notebook for this lesson.

## Key takeaways

- A useful assistant combines narrow tools — current time, date arithmetic, setting a reminder — and lets CLD plan how to sequence them.
- Register every tool's schema in the `tools` list you pass to CLD; a tool whose schema you never offer will never be requested.
- Add one router branch per tool, unpacking the input dictionary into the implementing function, and leave your loop and result handling unchanged.
- Keep your schema list and router in sync: a schema without a branch fails at execution, and a branch without a schema is unreachable.
- A well-chosen test request forces chaining: compute a date a set number of days after a given start, then set a reminder using the computed value, which flows through CLD between calls.
- Assistant messages commonly mix text and tool use blocks, so preserve full block lists in your history and filter blocks by type.
- Adding a tool is a four-step recipe: implement the function, define the schema, list the schema, and add the router branch.

---

[← Previous: Implementing multiple turns](../27-implementing-multiple-turns/README.md) · [Back to module index](../../README.md) · [Next: Fine-grained tool calling](../29-fine-grained-tool-calling/README.md)
