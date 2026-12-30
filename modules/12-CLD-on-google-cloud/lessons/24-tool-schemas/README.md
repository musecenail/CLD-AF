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

You have written your tool function. Your next step is to describe it to CLD.

You do that with a JSON schema. It tells CLD what arguments your function expects and how to use it, and it acts as documentation CLD reads to decide when and how to call your tools.

That makes the schema the highest-leverage artifact in tool use. Your function is Python on your server, and CLD cannot see it. Everything CLD knows about the tool comes from this description.

A capable function behind a vague schema gets ignored or miscalled. A modest function behind a precise schema gets used exactly right. When tool behavior disappoints you, look at the schema first, and at the description in particular.

## Understanding JSON Schema

JSON Schema is not specific to Al or to tool calling. It is a widely used data-validation specification that has been around for years.

The Al community adopted it because it already solved your problem: describing structured inputs. Types, required fields, nested objects, allowed values, all in a standard format.

You do not need the whole specification. Tool schemas use a practical subset: objects with named properties, each property typed and described, plus a `required` list.

The property types you will reach for are `string`, `number`, `integer`, `boolean`, `array`, and `object`.

Picture the schema for a weather tool. Its `input_schema` is an object with one required string property, `location`, described as the place to fetch weather for. Your datetime tool is similar, with one optional string, `date_format`.

Every complete tool specification has three main parts:

- **`name`** — the identifier CLD uses to request the tool, matching your function name, such as `get_weather` or `get_current_datetime`.
- **`description`** — prose explaining what the tool does and when to use it. This is the field CLD reasons over when it chooses between tools.
- **`input_schema`** — the JSON Schema for the arguments: an object whose `properties` define each parameter's type and description, and whose `required` array lists which parameters you must supply.

## Writing Effective Descriptions

The description field is where you help CLD most, so treat it as instructions to a decision-maker rather than as a label. Follow these best practices:

- **Explain three things:** what the tool does, when CLD should reach for it, and what it returns. Saying it returns the current date and time is a start. Adding that CLD should use it whenever the user refers to relative times like "tomorrow" or "in an hour" is what gets it called at the right moment.
- **Aim for 3–4 sentences.** That is enough to separate your tool from similar ones and short enough to stay sharp. One vague sentence under-specifies; a page of prose dilutes.
- **Describe each argument in detail too.** Every property gets its own description: what it means, what format it expects, what values are sensible.

That last point is where you prevent format errors. If your `date_format` expects Python `strftime` codes, say so in its description. Otherwise CLD will invent its own convention.

The `input_schema` section then carries those parameters in standard JSON Schema form, with type information and a detailed description for each argument.

Use this mental model: the description is the only documentation your tool's caller will ever read, and that caller is diligent but literal. Write for that reader.

## The Easy Way: Let CLD Write Your Schema

You do not have to write JSON Schema from scratch. Writing it by hand is error-prone boilerplate, and you can use CLD itself to generate it. Here is the process:

1. Copy your tool function.
2. Go to CLD and ask it to write a JSON schema for tool calling.
3. Include Anthropic's documentation on tool use as context.
4. Let CLD generate a properly formatted schema that follows the documented best practices.

Your prompt can be as direct as asking CLD to write a valid JSON schema spec for tool calling for this function, following the best practices in the attached documentation. CLD knows the format and will hand you a well-structured schema with sensible descriptions.

Treat what you get back as a draft, not gospel. Check that the name matches your function, that the required fields match your signature, and that the defaults agree.

Check, too, that the description says when to use the tool in terms of your application, not in generic terms. The generation saves you typing; your review is where correctness comes from.

You will see that pattern again and again as you build with CLD: the model drafts, you verify.

## Implementing the Schema in Code

Once you have your schema, copy it into your code file. Use a consistent naming pattern, the function name with a `_schema` suffix, so pairs stay easy to find as your tool count grows:

```python
get_current_datetime_schema = {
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
```

Notice a few details as you read it.

`required` is empty, because `date_format` has a default in your function. CLD may call the tool with no arguments at all, and often will. That is fine, because your default format is the most useful one.

You declare the default in the schema as well as in the function. The schema copy tells CLD what it will get if it omits the argument; the function copy enforces it. Keep the two in agreement.

Your description names trigger situations, relative time references, and not just the mechanism. That sentence is what connects a user's "a week from Thursday" to this tool.

## Adding Type Safety

For better type checking, import the `ToolParam` type from the Anthropic library and wrap your dictionary in it:

```python
from anthropic.types import ToolParam

get_current_datetime_schema = ToolParam({
    # your schema dictionary here
})
```

This is not strictly necessary for functionality. Your tool works without it.

What it buys you is earlier errors. A malformed schema surfaces in your editor and your type checker instead of at request time, which is where you want errors to appear.

Step back and see what you now have. A well-written tool function plus a detailed JSON schema gives CLD everything it needs to understand and properly use your tools in conversation.

It also helps you to think of the schema as part of your prompt, because functionally it is: text you send that shapes CLD's behavior. Give it the same care you give prompt engineering, and the same empirical loop.

If CLD calls the wrong tool, or passes malformed arguments, revise the description and measure again. The evaluation habits from earlier in the course apply unchanged.

With function and schema in hand, your tool is ready to offer. Next you send it: you include the schema in a request, and you handle the multi-block response CLD returns when it decides to call.

## Key takeaways

- CLD knows your tool only through its schema: name, description, and input_schema.
- Descriptions should say what the tool does, when to use it, and what it returns — three to four sentences, plus a description per argument.
- JSON Schema describes the arguments: typed properties, a required list, defaults declared.
- CLD can draft schemas from your function plus the docs; you review and correct.
- Wrap schemas in `ToolParam` for type safety, and name variables `<function>_schema`.
- Treat schemas as prompts: when tool behavior is off, fix the description first.

---

**Previous:** [Lesson 23: Tool Functions](../23-tool-functions/README.md) · **Next:** [Lesson 25: Handling Message Blocks](../25-handling-message-blocks/README.md) · [Back to Module 12 index](../../README.md)
