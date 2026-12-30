# Tool Schemas

> **Source:** [Tool schemas on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/tool-schemas) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain why a tool function needs a JSON schema: it is the description CLD reads to decide when and how to call the tool.
- Identify the three parts of a tool specification — `name`, `description`, and `input_schema` — and what belongs in each.
- Write descriptions that actually help the model: a few sentences covering purpose, when to use the tool, what it returns, and a description for every argument.
- Use CLD itself, supplied with the tool-use documentation, to draft a schema from your function code, then review and adopt it.
- Organise code with a `function_name` / `function_name_schema` pairing and add type safety with `ToolParam` from the Anthropic library.

You've written your tool function. Now you need to tell CLD about it.

Your next step is a JSON schema that says what arguments your function expects and how CLD should use it. Think of it as documentation written for a very capable reader who starts out knowing nothing about your code.

That framing matters. CLD can't browse your codebase, inspect your signatures, or infer intent from your variable names at runtime.

Everything it knows about your tools is what you send it, in each request, in the format the API defines. If your schema is vague, CLD's tool calls will be vague in exactly the same places.

It will call the tool at the wrong moments, leave out arguments it should have supplied, or format values in ways your function can't use. Make the schema precise, and the calls tend to be precise too.

## Understanding JSON Schema

First, a bit of background so the format doesn't feel mysterious. JSON Schema isn't specific to Al or to tool calling.

It's a widely used specification for describing and validating the shape of JSON data, and it's been around for years. The Al community adopted it because it's a convenient, standard way to describe function parameters.

You don't need to master the whole specification. For tool work you need a small, recurring subset.

You need objects with named properties. You need a type for each property, such as `string`. You need a human-readable `description` for each one, and a `required` list naming the properties that must be present.

Picture a weather tool. Its input schema is an object with a single property for the location, typed as a string.

That property is listed as required, because a weather lookup without a place is meaningless. Your schema should say so before your function ever runs. Your date format, by contrast, has a default, so it won't be required — the `required` list is where you communicate that choice.

Whatever the tool, the complete specification you send has three main parts:

- **`name`** — a clear, descriptive name for your tool, like `get_weather` or `get_current_datetime`.

Use the same name as the function it stands for. That's the name CLD puts in its tool request, and the name your code matches on to decide which function to run.

- **`description`** — what the tool does, when CLD should use it, and what it returns.

This is the single most influential field for correct tool selection. The next section is devoted to writing it well.

- **`input_schema`** — the actual JSON schema describing your function's arguments.

It's an object whose `properties` describe each parameter and whose `required` list says which are mandatory. Each property carries its own type and description, and a default where one applies.

## Writing Effective Descriptions

Your description is what helps CLD decide when to reach for your function. Write it like instructions to a colleague who will act on them without asking follow-up questions.

Follow these best practices:

- **Aim for 3-4 sentences** explaining what the tool does. One terse line rarely covers purpose, timing, and return value. A page of prose buries the signal, and you re-send it with every request.
- **Describe when CLD should use it.** The triggering conditions are what let CLD choose this tool over answering directly or picking a different tool. If there are situations where it shouldn't be used, that boundary is worth a clause too.
- **Explain what kind of data it returns,** including the format. CLD needs to plan how it will use the result — for instance, whether a timestamp comes back in a layout a later tool call can consume.
- **Provide detailed descriptions for each argument,** not just for the tool as a whole. Say what each value means, what format it takes, and any constraints, such as which format codes are understood.

Describe the outcome, not the implementation. CLD doesn't need to know which library you call inside the function.

It needs to know what question the tool answers, when to ask it, and what will come back. Leave nothing to inference that you could simply state.

## The Easy Way to Generate Schemas

You could write all of this JSON by hand. It's error-prone in the small ways: a missing comma, a misplaced `required` list, a property described at the wrong level.

Instead, use CLD itself to generate the schema. Here's the process:

1. Copy your tool function code.
2. Open a chat with CLD and ask it to write a JSON schema for tool calling for that function.
3. Include Anthropic's documentation on tool use as context, so it follows the documented best practices instead of improvising a format.
4. Let CLD generate a properly formatted schema, then review it before you adopt it.

Your prompt can be simple. Ask for a valid JSON schema specification for tool calling for the given function, following the best practices in the attached documentation.

Then do your part. Read the draft against your function and check that the name, arguments, defaults, and required list all match the code you actually wrote.

## Implementing the Schema in Code

Once you're happy with the schema, copy it into your code file, right beside the function it describes. Here's an equivalent pairing for your date and time tool:

```python
from datetime import datetime


def get_current_datetime(date_format="%Y-%m-%d %H:%M:%S"):
    if not date_format:
        raise ValueError("date_format cannot be empty")
    return datetime.now().strftime(date_format)


get_current_datetime_schema = {
    "name": "get_current_datetime",
    "description": (
        "Returns the current date and time, formatted as requested. "
        "Use this whenever you need the exact current moment, for "
        "example before computing a future time or answering a "
        "question about the present time."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "date_format": {
                "type": "string",
                "description": (
                    "Format string for the returned datetime, using "
                    "Python strftime codes such as %Y-%m-%d for the "
                    "date and %H:%M:%S for the time."
                ),
                "default": "%Y-%m-%d %H:%M:%S",
            }
        },
        "required": [],
    },
}
```

Read the schema against the function and check how each element mirrors a fact about your code. The name matches the function name.

The description states the outcome and the situations that call for it. The single property is a string, matching the parameter type.

Its description explains the `strftime` convention, so CLD can construct formats deliberately rather than guessing. Its default repeats your function's default.

And `required` is an empty list, because the parameter has a default and CLD may legitimately omit it. That's the schema-level expression of the same choice you made in the function signature.

If the parameter had no default, it would belong in `required`, the way a weather location does.

Keep this naming pattern as you add tools: `function_name` followed by `function_name_schema`. Your schemas stay organised and easy to match with their corresponding functions.

## Adding Type Safety

A plain dictionary works, but nothing checks its shape until the API rejects a malformed request. You can catch those problems earlier.

For better type checking, import the `ToolParam` type from the Anthropic library and wrap your schema in it:

```python
from anthropic.types import ToolParam

get_current_datetime_schema = ToolParam(
    {
        "name": "get_current_datetime",
        "description": (
            "Returns the current date and time, formatted as requested."
        ),
        "input_schema": {
            "type": "object",
            "properties": {
                "date_format": {
                    "type": "string",
                    "description": "Python strftime format string for the result.",
                    "default": "%Y-%m-%d %H:%M:%S",
                }
            },
            "required": [],
        },
    }
)
```

What it buys you is earlier, clearer feedback while you write code, instead of a rejected request later. That prevents type errors when you use the schema with CLD's API and makes your code more robust.

## Key takeaways

- CLD cannot see your code; the JSON schema is the documentation it reads to decide when and how to call each tool, so schema quality directly determines call quality.
- A tool specification has three parts: a descriptive `name`, a prose `description`, and an `input_schema` in JSON Schema describing the arguments.
- JSON Schema is a general data-validation standard adopted for tool calling; you mainly need objects, typed properties with descriptions, and a `required` list.
- Write descriptions of about three to four sentences covering what the tool does, when to use it, and what it returns, plus a description for every argument.
- CLD can draft a schema from your function code when given the tool-use documentation as context; review the draft against the function before adopting it.
- Keep each schema beside its function using the `function_name` / `function_name_schema` pairing, mirror defaults and required-ness faithfully, and optionally wrap it in `ToolParam` for type safety.

---

[← Previous: Tool functions](../22-tool-functions/README.md) · [Back to module index](../../README.md) · [Next: Handling message blocks](../24-handling-message-blocks/README.md)
