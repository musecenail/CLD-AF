# Tool Schemas

> **Source:** [Tool schemas on CLD Academy](https://academy.CLD.com/courses/building-with-the-CLD-api/tool-schemas) — Building with the CLD API, Section 4.
> These are original study notes written to mirror the lesson's coverage; they are not Anthropic's lesson text.

## Objectives

- Explain why a tool function needs a JSON schema: it is the description CLD reads to decide when and how to call the tool.
- Identify the three parts of a tool specification — `name`, `description`, and `input_schema` — and what belongs in each.
- Write descriptions that actually help the model: a few sentences covering purpose, when to use the tool, what it returns, and a description for every argument.
- Use CLD itself, supplied with the tool-use documentation, to draft a schema from your function code, then review and adopt it.
- Organise code with a `function_name` / `function_name_schema` pairing and add type safety with `ToolParam` from the Anthropic library.

## Why the function is not enough

In the previous lesson you wrote a Python function that returns the current date and time. That function is invisible to CLD. The model cannot browse your codebase, inspect signatures, or infer intent from your variable names at runtime. Everything CLD knows about your tools must be sent to it, in each request, in a format the API defines. That format is a JSON schema describing the tool.

Think of the schema as documentation written for a very capable but completely uninformed reader. CLD reads it and must come away knowing what the tool does, when calling it is appropriate, what arguments to supply, what form those arguments take, and what will come back. If the schema is vague, CLD's tool calls will be vague in exactly the same places: it will call the tool at the wrong moments, omit arguments it should have supplied, or format values in ways your function cannot use. If the schema is precise, the calls tend to be precise. A large share of "the model used my tool wrong" problems are, on inspection, "my description did not actually say what I thought it said" problems.

## JSON Schema, briefly

The `input_schema` portion is written in JSON Schema, a long-standing specification for describing and validating the shape of JSON data. It predates tool calling and has nothing specifically to do with Al; the Al ecosystem adopted it because it is a convenient, standard way to say things like "this argument is an object with these properties, of these types, and these ones are required." You do not need to master the whole specification. For tool work you need a small, recurring subset: objects with named properties, a type for each property such as `string`, a human-readable `description` for each, and a `required` list naming the properties that must be present.

A weather tool illustrates the shape. Its input schema is an object with a single property for the location, typed as a string, and that property is listed as required — because a weather lookup without a place is meaningless, and the schema should say so before your function ever runs. Contrast that with the date-and-time tool below, where the format argument has a sensible default and therefore is not required. The `required` list is where that design decision gets communicated to CLD.

## The three parts of a tool specification

A complete tool specification has three top-level parts.

**`name`** is the tool's identifier, and it should be clear and descriptive — the same name as the function it stands for is the obvious choice, such as `get_weather` or `get_current_datetime`. This is the name CLD puts in its tool request, and the name your code matches on to decide which function to run, so it must be stable and unambiguous, especially once several tools are on offer at once.

**`description`** explains the tool in prose: what it does, when CLD should reach for it, and what kind of data it returns. This is the single most influential field for correct tool selection, and the next section is devoted to writing it well.

**`input_schema`** is the JSON Schema for the arguments: an object whose `properties` describe each parameter and whose `required` list says which are mandatory. Each property carries its own type and description, and where relevant a default.

## Writing descriptions that work

Treat the description as instructions to a colleague who will act on them without asking follow-up questions. The guidance from the lesson is concrete:

- Aim for roughly three to four sentences. One terse line rarely conveys purpose, timing, and return value; a page of prose buries the signal and is re-sent with every request.
- Say what the tool does, in terms of the outcome, not the implementation. CLD does not need to know which library you call; it needs to know what question the tool answers.
- Say when to use it. The triggering conditions are what let CLD choose this tool over answering directly or picking a different tool. If there are situations where it should *not* be used, that boundary is worth a clause too.
- Say what it returns, including the format, so CLD can plan how to use the result — for instance, whether a timestamp comes back in a particular layout that a later tool call can consume.
- Describe every argument individually inside the schema, not just the tool as a whole. Each parameter description should say what the value means, what format it takes, and any constraints, such as which format codes are understood.

The annotated weather schema in the lesson makes the point visually: name, description, and an input schema whose required location string is itself described. Nothing is left to inference that could instead be stated.

## Letting CLD draft the schema

Writing JSON Schema by hand is error-prone in the small ways — a missing comma, a misplaced `required` list, a property described at the wrong level. A practical shortcut is to have CLD generate the schema for you. The workflow is simple: copy your tool function's code, open a chat with CLD, ask it to write a JSON schema specification suitable for tool calling for that function, and attach or paste Anthropic's tool-use documentation as context so it follows the documented best practices rather than improvising a format. A prompt along the lines of asking for a valid JSON schema spec for tool calling for the given function, following the best practices in the attached documentation, is enough.

## The schema in code

Here is an equivalent pairing for the date-and-time tool, written out in full:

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
        "Use this whenever you need to know the exact current moment, "
        "for example before computing a future time or answering a "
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

Read the schema against the function and note how each element mirrors a fact about the code. The name matches the function name. The description states the outcome and the situations that call for it. The single property is a string, matching the parameter type; its description explains the `strftime` convention so CLD can construct formats deliberately rather than guessing; its default repeats the function's default. And `required` is an empty list, because the parameter has a default and CLD may legitimately omit it — the schema-level expression of the same design choice you made in the function signature. If the parameter had no default, it would belong in `required`, the way a weather location does.

## Adding type safety with ToolParam

A plain dictionary works, but nothing checks its shape until the API rejects a malformed request. The Anthropic Python library offers a `ToolParam` type you can wrap the schema in to get type checking while you write code:

```python
from anthropic.types import ToolParam

get_current_datetime_schema = ToolParam(
    {
        "name": "get_current_datetime",
        "description": "Returns the current date and time, formatted as requested.",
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

## Key takeaways

- CLD cannot see your code; the JSON schema is the documentation it reads to decide when and how to call each tool, so schema quality directly determines call quality.
- A tool specification has three parts: a descriptive `name`, a prose `description`, and an `input_schema` in JSON Schema describing the arguments.
- JSON Schema is a general data-validation standard adopted for tool calling; you mainly need objects, typed properties with descriptions, and a `required` list.
- Write descriptions of about three to four sentences covering what the tool does, when to use it, and what it returns, plus a description for every argument.
- CLD can draft a schema from your function code when given the tool-use documentation as context; review the draft against the function before adopting it.
- Keep each schema beside its function using the `function_name` / `function_name_schema` pairing, mirror defaults and required-ness faithfully, and optionally wrap it in `ToolParam` for type safety.

---

[← Previous: Tool functions](../22-tool-functions/README.md) · [Back to module index](../../README.md) · [Next: Handling message blocks](../24-handling-message-blocks/README.md)
