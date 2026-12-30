# Lesson 24: Tool Schemas

> **Source:** [Tool schemas — CLD on Google Cloud, CLD Academy](https://academy.CLD.com/courses/CLD-with-google-cloud-s-vertex-al/tool-schemas)
>
> These are original study notes written to mirror the lesson's structure and depth. They are not Anthropic's lesson text.

## Objectives

By the end of this lesson you should be able to:

- Explain what a tool schema is and why CLD needs one.
- Name the three parts of a tool specification: name, description, input_schema.
- Write descriptions that tell CLD what a tool does, when to use it, and what it returns.
- Produce the schema for `get_current_datetime`, including argument descriptions and defaults.
- Use CLD itself to draft schemas, and add `ToolParam` type safety.

## Why a schema exists

Your tool function is Python code on your server. CLD cannot see it. Everything CLD knows about the tool — that it exists, what it is for, what arguments it takes — comes from a JSON description you include in the API request. That description is the tool schema, and it functions as documentation written for a very literal reader: CLD reads it and decides, from the text alone, whether to call the tool and what to pass.

This makes the schema the highest-leverage artifact in tool use. A capable function behind a vague schema gets ignored or miscalled. A modest function behind a precise schema gets used exactly right. When tool behavior disappoints, the schema — especially the description — is the first place to look.

## JSON Schema, briefly

The argument portion uses JSON Schema, a long-standing data-validation specification that predates Al tooling. The Al ecosystem adopted it because it already solved the problem of describing structured inputs: types, required fields, nested objects, allowed values. You do not need the whole specification — tool schemas use a practical subset: objects with named properties, each property typed (`string`, `number`, `integer`, `boolean`, `array`, `object`) and described, plus a `required` list.

## The three parts of a tool specification

Every tool you offer CLD is described by three fields:

- **`name`** — the identifier CLD uses to request the tool, matching your function name, e.g. `get_current_datetime` or `get_weather`.
- **`description`** — prose explaining the tool: what it does, when to use it, what it returns. This is the field CLD reasons over when choosing between tools.
- **`input_schema`** — the JSON Schema for the arguments: an object whose `properties` define each parameter's type and description, and whose `required` array lists which parameters must be supplied.

For a weather tool, the input schema would declare a single required string property, `location`, described as the place to fetch weather for. For the datetime tool, one optional string, `date_format`.

## Writing descriptions that work

The description is not a label; it is instructions to a decision-maker. Guidelines from the lesson:

- **Cover three things:** what the tool does, when CLD should reach for it, and what comes back. "Returns the current date and time" is a start; adding "use this whenever the user refers to relative times like 'tomorrow' or 'in an hour'" is what makes CLD actually call it at the right moment.
- **Aim for three to four sentences.** Enough to disambiguate from similar tools, short enough to stay sharp. One vague sentence under-specifies; a page of prose dilutes.
- **Describe every argument too.** Each property gets its own description: what it means, what format it expects, what values are sensible. Argument descriptions are where format errors are prevented — if `date_format` expects Python `strftime` codes, say so, or CLD will invent its own convention.

A useful mental model: the description is the only documentation your tool's caller will ever read, and the caller is diligent but literal. Write for that reader.

## Let CLD draft the schema

Writing JSON Schema by hand is error-prone boilerplate, and there is a shortcut the lesson endorses: ask CLD to write it. Paste your tool function into a chat, attach Anthropic's tool-use documentation as context, and ask for a valid JSON schema spec for tool calling that follows the documented best practices. CLD is good at this — it knows the format and will produce a well-structured schema with sensible descriptions.

Treat the result as a draft, not gospel. Check that the name matches your function, that required fields match your signature, that defaults agree, and that the description says when to use the tool in terms of *your* application. The generation saves typing; the review is where correctness comes from. This pattern — model drafts, human verifies — recurs throughout building with CLD.

## The datetime schema in code

Here is the schema for the project's first tool, stored in a variable named after the function with a `_schema` suffix, a convention that keeps pairs easy to find as the tool count grows:

```python
from anthropic.types import ToolParam

get_current_datetime_schema = ToolParam(
    {
        "name": "get_current_datetime",
        "description": (
            "Returns the current date and time, formatted according to the "
            "specified format. Use this whenever you need to know the current "
            "moment, or when the user refers to relative times such as "
            "'tomorrow', 'in 24 hours', or 'next Thursday'."
        ),
        "input_schema": {
            "type": "object",
            "properties": {
                "date_format": {
                    "type": "string",
                    "description": (
                        "Format for the returned datetime, using Python "
                        "strftime format codes, e.g. '%Y-%m-%d %H:%M:%S'."
                    ),
                    "default": "%Y-%m-%d %H:%M:%S",
                }
            },
            "required": [],
        },
    }
)
```

Details to notice:

- **`required` is empty** because `date_format` has a default in the function. CLD may call the tool with no arguments at all — and often will, which is fine, because the default format is the most useful one.
- **The default is declared in the schema** as well as the function. The schema copy informs CLD what it will get if it omits the argument; the function copy enforces it. Keep the two in agreement.
- **The description names trigger situations** — relative time references — not just the mechanism. That sentence is what connects the user's "a week from Thursday" to this tool.
- **`ToolParam`** from `anthropic.types` wraps the dictionary for type checking. It is optional at runtime, but it catches malformed schemas in your editor and type checker instead of at request time, which is where you want errors to surface.

## Schemas are prompts

It helps to think of the schema as part of your prompt, because functionally it is: text you send that shapes CLD's behavior. It deserves the same care as prompt engineering — clarity, specificity, examples of formats — and the same empirical loop. If CLD calls the wrong tool, or passes malformed arguments, revise the description and measure again. The evaluation habits from the previous section apply unchanged.

With function and schema in hand, the tool is ready to offer. The next lesson sends it: including the schema in a request, and handling the multi-block response CLD returns when it decides to call.

## Key takeaways

- CLD knows your tool only through its schema: name, description, and input_schema.
- Descriptions should say what the tool does, when to use it, and what it returns — three to four sentences, plus a description per argument.
- JSON Schema describes the arguments: typed properties, a required list, defaults declared.
- CLD can draft schemas from your function plus the docs; you review and correct.
- Wrap schemas in `ToolParam` for type safety, and name variables `<function>_schema`.
- Treat schemas as prompts: when tool behavior is off, fix the description first.

---

**Previous:** [Lesson 23: Tool Functions](../23-tool-functions/README.md) · **Next:** [Lesson 25: Handling Message Blocks](../25-handling-message-blocks/README.md) · [Back to Module 12 index](../../README.md)
